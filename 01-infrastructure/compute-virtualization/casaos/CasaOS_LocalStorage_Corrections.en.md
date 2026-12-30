# 🛠️ CasaOS Local Storage --- Fixes and Improvements

![Status](https://img.shields.io/badge/Status-CORRECTIONS_VALIDATED-green)

### 📝 Scope

This document lists the fixes made to **CasaOS Local Storage v0.4.4** on
a Raspberry Pi with Ubuntu 24.04 LTS (ARM64).

The goal was to fix SMART data handling, skip SMART checks that do not
work with the microSD card, improve test isolation, and fix USB status
notifications.

The UI message `NaN / NaN undefined` is not part of these fixes. It was
left for later work because it does not stop the current system from
working.

### 🖥️ Environment

  Item                   Value
  ---------------------- -----------------------------------------
  System                 Ubuntu 24.04.5 LTS
  Architecture           ARM64 (`aarch64`)
  CasaOS                 v0.4.15
  CasaOS Local Storage   v0.4.4
  Go                     1.22.2
  Repository             `/opt/casaos-build/CasaOS-LocalStorage`
  Service                `casaos-local-storage.service`

### 🔧 Applied Fixes

#### 1. SMART output handling

**Files:** - `pkg/utils/command/command_helper.go` - `service/disk.go` -
`pkg/utils/command/command_helper_test.go`

**Problem**

`smartctl` can return a non-zero exit code even when it gives valid JSON
data. If every non-zero code is treated as a failure, valid SMART data
cannot be used.

**Fix**

The function `ExecSmartCTLByPath(path string)` now returns
`([]byte, error)`. It keeps valid JSON output even when `smartctl`
returns a non-zero code. It also checks the JSON data and handles empty
output and command errors.

**New tests**

-   Valid JSON with exit code `0`;
-   Valid JSON with exit codes `1` and `64`;
-   Invalid JSON;
-   Empty output.

This allows the service to read valid SMART data and still report real
command errors or bad data.

#### 2. Skip SMART checks on microSD devices

**File:** `service/disk.go`

**Problem**

The Raspberry Pi microSD card appears as an `mmcblk` device. This device
type does not use the ATA SMART interface in the current code. A SMART
check is not suitable for it.

**Fix**

A new function was added:

``` go
func shouldSkipSMART(path string) bool {
    return strings.HasPrefix(filepath.Base(path), "mmcblk")
}
```

The `ExecEnabledSMART` check is now skipped for device names that start
with `mmcblk`. Other devices keep the normal check.

**New tests**

The `TestShouldSkipSMART` test checks these cases:

  Device             Expected result
  ------------------ -----------------
  `/dev/mmcblk0`     Skip SMART
  `/dev/mmcblk0p1`   Skip SMART
  `/dev/mmcblk1`     Skip SMART
  `/dev/sda`         Run SMART check
  `/dev/sdb`         Run SMART check
  `/dev/nvme0n1`     Run SMART check

#### 3. FSTab test isolation

**File:** `pkg/fstab/fstab_test.go`

**Problem**

The test used the fixed path `/tmp/fstab`. A fixed path can cause
problems when tests run at the same time. It can also leave shared test
files.

**Fix**

The test now uses `t.TempDir()` and `filepath.Join()`:

``` go
fstab := &FStab{
    path: filepath.Join(t.TempDir(), "fstab"),
}
```

Each test run now has its own temporary folder. Go removes this folder
when the test ends.

#### 4. USB status notification fix

**File:** `route/v1/usb.go`

**Problem**

The `PutSystemUSBAutoMount` and `GetSystemUSBAutoMount` functions sent
`sys_usb` as a Message Bus event with `Notify().SendNotify(...)`.

This path returned HTTP 404 errors:

``` text
POST /v2/message_bus/event/local-storage/sys_usb
```

The `sys_usb` event is not registered on this endpoint.

**Fix**

Both functions now send a map with the `sys_usb` key through the system
status notification service:

``` go
message := map[string]interface{}{
    "sys_usb": service.MyService.Disk().GetUSBDriveStatusList(),
}

if err := service.MyService.NotifySystem().SendSystemStatusNotify(message); err != nil {
    logger.Error("failed to send notify",
        zap.Any("message", message),
        zap.Error(err))
}
```

The `SendSystemStatusNotify` method in CasaOS Common v0.4.4-alpha4 sends
the data to:

``` text
/v1/notify/system_status
```

The old `messagePathSysUSB` constant was removed from `route/v1/usb.go`.

**Note**

The HTTP 404 records in the Message Bus logs were from before the fix
was installed. An HTTP 200 response from the status endpoint means that
the service accepted the request. It does not prove that the UI showed
the notification. A full UI test is still needed when this flow must be
checked.

### 🧪 Tests and Build

These checks were run in the repository:

``` bash
gofmt -w route/v1/usb.go
go test -count=1 ./...
go vet ./...
git diff --check
```

**Result:** tests, code checks, and diff checks finished without errors.

The binary was built for Linux ARM64:

``` bash
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 \
go build \
-tags "musl netgo osusergo" \
-trimpath \
-o /opt/casaos-build/build/casaos-local-storage-final \
.
```

**SHA256 of the built binary:**

``` text
c7dfca48ccd62d8bce6ec6225e834950514c5d1c9655026c9d739644616f876b
```

The installed file at `/usr/bin/casaos-local-storage` was checked
against the built file. Both hashes were the same.

### 💾 Backup and Restore

A backup was made before the binary was replaced:

``` text
/opt/casaos-build/backup-final/casaos-local-storage.before-final
```

A second backup from before the USB fix was also kept:

``` text
/opt/casaos-build/backup-final/casaos-local-storage.before-usb-fix
```

To restore the original binary, first check the service and the backup
file. Then restore it during a maintenance window:

``` bash
sudo systemctl stop casaos-local-storage

sudo cp \
  /opt/casaos-build/backup-final/casaos-local-storage.before-final \
  /usr/bin/casaos-local-storage

sudo chown root:root /usr/bin/casaos-local-storage
sudo chmod 755 /usr/bin/casaos-local-storage

sudo systemctl start casaos-local-storage
sudo systemctl status casaos-local-storage --no-pager
```

Choose the backup that matches the version you want to restore. Do not
restore a file before you check which version you need.

### 📌 Notes and Limits

-   The fixes in this document were made to CasaOS Local Storage.
-   The normal disk mount flow was not replaced by the microSD SMART
    rule.
-   The Message Bus `common.EventTypes` was not changed.
-   The general notification service was not changed.
-   The old `casaos-local-storage-first.service` unit was disabled, but
    its file was kept. It is not part of the code fixes in this
    document.
-   The `NaN / NaN undefined` message was not changed because it does
    not affect current use. It can be checked later if it causes a
    problem.
-   A full UI test of the USB notification still needs a real test in
    the UI.

### ✅ Result

The code fixes were built and checked with automated tests, `go vet`,
and `git diff --check`. The ARM64 binary was installed and its hash was
checked.

This document lists only the changes that were made and the known
limits. It does not say that every UI action was fully tested.

------------------------------------------------------------------------

###### ℹ️ Part of the Dr. Hardware Autonet project --- Licensed under the MIT license.
