<h6 align="right">Leia esta página em <a href="https://github.com/kevindexter22/Dr-Hardware-Autonet/blob/main/01-infrastructure/network-core/services/reverse-proxy/SSL_NGINX_HA.md" target="_blank" rel="noopener noreferrer">🇧🇷 Português</a></h6>

# Nginx HA: SSL/TLS, Let's Encrypt and Certificate Sync

![Status](https://img.shields.io/badge/Status-OPERATIONAL-green) ![Rocky
Linux](https://img.shields.io/badge/Rocky_Linux-9-red) ![Raspberry Pi
OS](https://img.shields.io/badge/Raspberry_Pi_OS-Lite_64--bit-green)
![Let's Encrypt](https://img.shields.io/badge/Let's_Encrypt-ACME-orange)
![DNS-01](https://img.shields.io/badge/Validation-DNS--01-blue)

## 📋 Description

This document explains how to use Let's Encrypt and `acme.sh` for
SSL/TLS certificates. It also explains how to sync certificates and
Nginx files between two servers.

-   **Main node:** Rocky Linux 9 in a Proxmox VE LXC container.
-   **Backup node:** Raspberry Pi OS Lite 64-bit.
-   **ACME tool:** `acme.sh` on the main node.
-   **Validation:** DNS-01 with DuckDNS and a CNAME record.
-   **Certificate:** EC-384, main domain and wildcard.
-   **Sync:** SSH and rsync.
-   **Remote apply:** a script with limited sudo access.
-   **Reconciliation:** SHA-256 check every 15 minutes.
-   **Safety:** backup, Nginx test, rollback and `flock`.

Rocky Linux is the main source for certificates and four shared Nginx
files. The Raspberry Pi receives these files. It checks them before it
installs them.

> **Privacy:** this README uses example values. Before you publish it on
> GitHub, replace `YOUR_DOMAIN`, `ROCKY_IP` and `RASPBERRY_IP` in your
> private copy. Never publish DuckDNS tokens, passwords, private keys,
> secret files, real IPs or internal hostnames.

## 🗺️ Overview

``` text
                  Let's Encrypt
                       |
                  ACME / DNS-01
                       |
                  DuckDNS API
                       |
               acme.sh on Rocky
                       |
              EC-384 certificate
                       |
              sync-nginx-ha.sh
                       |
                  SSH + rsync
                       |
                Raspberry Pi OS
                       |
          apply-nginx-ha-sync.sh
                       |
              Backup and checks
                       |
                    nginx -t
                       |
                 Nginx reload

          Check every 15 minutes
           Rocky checks six hashes
             | same          | different
             |               |
            stop       run sync script
```

## 🧾 1. Environment

  Item                    Configuration
  ----------------------- ------------------------------
  Virtualization          Proxmox VE
  Main node               `nginxrp1`
  Main system             Rocky Linux 9
  Container               LXC 100
  Backup node             `nginxrp2`
  Backup system           Raspberry Pi OS Lite 64-bit
  Sync user               `certsync`
  Raspberry SSH port      `10022`
  Domain                  `YOUR_DOMAIN`
  ACME check              DNS-01 / DuckDNS
  Key type                EC-384
  Certificate             Main domain + wildcard
  Certificate folder      `/etc/ssl/drhardwarenetwork`
  Remote staging folder   `/var/lib/nginx-ha-sync`
  Remote backup folder    `/var/backups/nginx-ha-sync`

### 1.1. Certificate files

On both nodes:

``` text
/etc/ssl/drhardwarenetwork/
├── fullchain.pem
└── privkey.pem
```

Expected permissions:

  Path                                Owner            Mode
  ----------------------------------- ------------- -------
  `/etc/ssl/drhardwarenetwork`        `root:root`     `700`
  `fullchain.pem`                     `root:root`     `644`
  `privkey.pem`                       `root:root`     `600`
  `/root/.acme-secrets/duckdns.env`   `root:root`     `600`

Never publish the private key.

## ⚠️ 2. Requirements and safety

1.  Rocky Linux needs Internet access for DuckDNS and ACME.
2.  The Raspberry Pi must accept SSH from Rocky.
3.  The `certsync` user must use an SSH public key.
4.  The automation key on Rocky must work without user input.
5.  Sudo for `certsync` must allow only the required scripts.
6.  Keep the DuckDNS token in a protected file.
7.  The certificate and private key must match.
8.  Do not copy all of `/etc/nginx`.
9.  Do not replace `sites-enabled`.
10. Keep the server time correct.

## 🔐 Phase 1: Set up DNS-01 with DuckDNS

DNS-01 checks domain control with a DNS record. It does not need an open
HTTP port for the certificate check.

### 1.1. Create the validation CNAME

In your domain DNS provider, create this CNAME:

  ---------------------------------------------------------------------------------------------------------
  Type                    Name                            Target
  ----------------------- ------------------------------- -------------------------------------------------
  CNAME                   `_acme-challenge.YOUR_DOMAIN`   `_acme-challenge.YOUR_DUCKDNS_NAME.duckdns.org`

  ---------------------------------------------------------------------------------------------------------

Use the DuckDNS name for this project. Check DNS before you issue the
certificate.

### 1.2. Create the DuckDNS secret file

On Rocky Linux:

``` bash
install -d -o root -g root -m 700 /root/.acme-secrets
nano /root/.acme-secrets/duckdns.env
```

Content:

``` bash
DuckDNS_Token='PUT_YOUR_DUCKDNS_TOKEN_HERE'
```

Set safe permissions:

``` bash
chown root:root /root/.acme-secrets/duckdns.env
chmod 600 /root/.acme-secrets/duckdns.env
```

Do not add this file to Git.

Load the token before ACME commands:

``` bash
set -a
source /root/.acme-secrets/duckdns.env
set +a
```

## 🪪 Phase 2: Install and issue the certificate with acme.sh

### 2.1. Check acme.sh

This project uses:

``` bash
/root/.acme.sh/acme.sh
```

Check it:

``` bash
/root/.acme.sh/acme.sh --version
```

If it is not installed, follow the official acme.sh guide first.

### 2.2. Issue the certificate

This project uses an EC-384 key. The certificate has the main domain and
the wildcard.

Example command, after loading the token:

``` bash
/root/.acme.sh/acme.sh --issue \
  --dns dns_duckdns \
  --keylength ec-384 \
  -d YOUR_DOMAIN \
  -d '*.YOUR_DOMAIN'
```

Use your domain in your private setup. Check the DNS plugin name for
your acme.sh version.

> The first certificate was already issued in this environment. Do not
> use `--force` for normal renewal. Use it only when you have a clear
> reason.

### 2.3. Check the certificate

``` bash
/root/.acme.sh/acme.sh --list

openssl x509 \
  -in /etc/ssl/drhardwarenetwork/fullchain.pem \
  -noout -subject -issuer -dates -ext subjectAltName
```

Check the main domain, wildcard and dates.

## 📁 Phase 3: Install the certificate for Nginx

The certificate and key are stored here:

``` text
/etc/ssl/drhardwarenetwork/fullchain.pem
/etc/ssl/drhardwarenetwork/privkey.pem
```

The `acme.sh` install command uses `--ecc` because the key is EC-384.

Example:

``` bash
/root/.acme.sh/acme.sh --install-cert \
  --ecc \
  -d YOUR_DOMAIN \
  --key-file /etc/ssl/drhardwarenetwork/privkey.pem \
  --fullchain-file /etc/ssl/drhardwarenetwork/fullchain.pem \
  --reloadcmd "/usr/local/sbin/sync-nginx-ha.sh"
```

This command saves the certificate paths and the sync command. The
command runs after a successful renewal.

Check the saved settings:

``` bash
grep -nE 'Le_DeployHook|Le_ReloadCmd|Le_RealFullChainPath|Le_RealKeyPath' \
  /root/.acme.sh/YOUR_DOMAIN_ecc/YOUR_DOMAIN.conf
```

The `acme.sh` file may show the reload command in encoded form. This is
normal.

## 🔑 Phase 4: Set up SSH between the nodes

Rocky starts the sync. It connects to the Raspberry as `certsync`.

### 4.1. Create an automation key on Rocky

The key must work without user input.

Example:

``` bash
ssh-keygen -t ed25519 \
  -f /root/.ssh/id_ed25519_nginx_ha_auto \
  -N ''
```

Set permissions:

``` bash
chmod 700 /root/.ssh
chmod 600 /root/.ssh/id_ed25519_nginx_ha_auto
chmod 644 /root/.ssh/id_ed25519_nginx_ha_auto.pub
```

Add the public key to the `authorized_keys` file for `certsync` on the
Raspberry Pi.

On the Raspberry Pi:

``` bash
install -d -o certsync -g certsync -m 700 /home/certsync/.ssh
chown certsync:certsync /home/certsync/.ssh/authorized_keys
chmod 600 /home/certsync/.ssh/authorized_keys
```

The `authorized_keys` file must have the Rocky public key.

### 4.2. Add the SSH alias on Rocky

Edit:

``` bash
nano /root/.ssh/config
```

Example:

``` sshconfig
Host nginxrp2
    HostName RASPBERRY_IP
    User certsync
    Port 10022
    IdentityFile /root/.ssh/id_ed25519_nginx_ha_auto
    IdentitiesOnly yes
    StrictHostKeyChecking yes
    BatchMode yes
```

Set permissions:

``` bash
chmod 600 /root/.ssh/config
```

On the first connection, check the server key in a safe way before you
accept it.

### 4.3. Test SSH

On Rocky:

``` bash
ssh -o BatchMode=yes nginxrp2 'hostname && id'
```

It must not ask for a password or passphrase.

## 📦 Phase 5: Prepare the sync files

### 5.1. Shared files

The sync sends only these four Nginx files:

``` text
/etc/nginx/conf.d/health.conf
/etc/nginx/sites-available/casaos.conf
/etc/nginx/sites-available/gestao_servidores.conf
/etc/nginx/proxy_params.d/proxy-headers.conf
```

These Raspberry files stay local:

-   `/etc/nginx/sites-available/default`
-   `/etc/nginx/sites-available/casaos.conf.bkp`
-   `/etc/nginx/sites-available/reverse-proxy-template.conf.example`
-   Existing links in `/etc/nginx/sites-enabled/`

Do not use `rsync --delete` in this setup.

### 5.2. Remote staging folders

The `certsync` user receives files here:

``` text
/var/lib/nginx-ha-sync/
├── cert/
│   ├── fullchain.pem
│   └── privkey.pem
└── nginx/
    ├── conf.d/
    │   └── health.conf
    ├── sites-available/
    │   ├── casaos.conf
    │   └── gestao_servidores.conf
    └── proxy_params.d/
        └── proxy-headers.conf
```

This is a temporary area. The remote script checks the files before it
installs them.

## 🛡️ Phase 6: Safe apply on the Raspberry Pi

### 6.1. Apply script

File:

``` text
/usr/local/sbin/apply-nginx-ha-sync.sh
```

The script:

1.  Checks that it runs as root.
2.  Checks the certificate and private key.
3.  Checks the certificate with OpenSSL.
4.  Checks that the certificate is not expired.
5.  Checks that the certificate and key match.
6.  Checks that the four Nginx files exist.
7.  Makes a backup of the files that will change.
8.  Installs only the certificate and four approved Nginx files.
9.  Runs `nginx -t`.
10. Reloads Nginx.
11. Restores old files if an apply step fails.

Set permissions:

``` bash
chown root:root /usr/local/sbin/apply-nginx-ha-sync.sh
chmod 750 /usr/local/sbin/apply-nginx-ha-sync.sh
bash -n /usr/local/sbin/apply-nginx-ha-sync.sh
```

### 6.2. Backup folder

Backups are stored here:

``` text
/var/backups/nginx-ha-sync/
```

Each run creates a folder with the date and time. The backup can restore
old files after a failed apply.

### 6.3. Set limited sudo access

On the Raspberry Pi:

``` bash
visudo -f /etc/sudoers.d/certsync
```

Add this rule:

``` sudoers
certsync ALL=(root) NOPASSWD: /usr/local/sbin/apply-nginx-ha-sync.sh
```

Check the file:

``` bash
visudo -c
```

Do not give `certsync` full sudo access.

## 🔄 Phase 7: Sync from Rocky

### 7.1. Main sync script

File:

``` text
/usr/local/sbin/sync-nginx-ha.sh
```

The script:

1.  Checks that it runs as root.
2.  Checks SSH and rsync.
3.  Checks the two certificate files on Rocky.
4.  Creates staging folders on the Raspberry.
5.  Sends `fullchain.pem` and `privkey.pem`.
6.  Sends the four approved Nginx files.
7.  Runs the remote script with `sudo -n`.
8.  Writes the result to a log.

Set permissions:

``` bash
chown root:root /usr/local/sbin/sync-nginx-ha.sh
chmod 750 /usr/local/sbin/sync-nginx-ha.sh
bash -n /usr/local/sbin/sync-nginx-ha.sh
```

### 7.2. Stop two sync jobs at the same time

The main script uses `flock`:

``` bash
exec 8>/run/lock/nginx-ha-sync.lock
flock 8
```

This stops two sync jobs from running at the same time.

### 7.3. Manual test

On Rocky:

``` bash
/usr/local/sbin/sync-nginx-ha.sh
```

On the Raspberry Pi:

``` bash
nginx -t
systemctl is-active nginx
```

Check the certificate:

``` bash
openssl x509 \
  -in /etc/ssl/drhardwarenetwork/fullchain.pem \
  -noout -subject -issuer -dates -ext subjectAltName
```

## 🔎 Phase 8: Automatic SHA-256 check

The check compares six files: the certificate, the private key and four
Nginx files.

### 8.1. Remote check script

On the Raspberry Pi:

``` text
/usr/local/sbin/check-nginx-ha-sync.sh
```

The script reads the six files and returns their SHA-256 hashes. It does
not change the files.

Set permissions:

``` bash
chown root:root /usr/local/sbin/check-nginx-ha-sync.sh
chmod 750 /usr/local/sbin/check-nginx-ha-sync.sh
bash -n /usr/local/sbin/check-nginx-ha-sync.sh
```

Add this rule to `/etc/sudoers.d/certsync`:

``` sudoers
certsync ALL=(root) NOPASSWD: /usr/local/sbin/check-nginx-ha-sync.sh
```

Check sudo:

``` bash
visudo -c
```

Test:

``` bash
sudo -u certsync sudo -n /usr/local/sbin/check-nginx-ha-sync.sh
```

The result must show six lines. Each line has a file name and its hash.

### 8.2. Reconciliation script on Rocky

File:

``` text
/usr/local/sbin/reconcile-nginx-ha.sh
```

The script:

-   Gets local hashes.
-   Gets remote hashes by SSH.
-   Compares the six files.
-   Stops when all hashes are the same.
-   Runs `sync-nginx-ha.sh` when it finds a difference.
-   Writes errors to a log. It tries again in the next run.
-   Uses `flock` to stop two reconciliation jobs at the same time.

Set permissions:

``` bash
chown root:root /usr/local/sbin/reconcile-nginx-ha.sh
chmod 700 /usr/local/sbin/reconcile-nginx-ha.sh
bash -n /usr/local/sbin/reconcile-nginx-ha.sh
```

Test:

``` bash
/usr/local/sbin/reconcile-nginx-ha.sh
```

Expected result when all files are the same:

``` text
Integridade confirmada. Os seis arquivos estão sincronizados.
```

## ⏱️ Phase 9: Automatic renewal and cron

### 9.1. ACME wrapper

File:

``` text
/usr/local/sbin/renew-acme-nginx.sh
```

The wrapper:

1.  Checks that it runs as root.
2.  Loads `/root/.acme-secrets/duckdns.env`.
3.  Checks that `DuckDNS_Token` is set.
4.  Runs `acme.sh --cron`.
5.  Lets the saved install command run the sync after a good renewal.

Set permissions:

``` bash
chown root:root /usr/local/sbin/renew-acme-nginx.sh
chmod 700 /usr/local/sbin/renew-acme-nginx.sh
bash -n /usr/local/sbin/renew-acme-nginx.sh
```

Test:

``` bash
/usr/local/sbin/renew-acme-nginx.sh
```

The message `Skipping. Next renewal time is ...` is normal when the
certificate does not need renewal.

Do not use `--force` in cron.

### 9.2. Current schedule

On Rocky:

``` bash
crontab -e
```

Use:

``` cron
# ACME - Certificate renewal check
58 0,6,12,18 * * * /usr/local/sbin/renew-acme-nginx.sh >> /var/log/acme-renew.log 2>&1

# NGINX HA - Check files every 15 minutes
*/15 * * * * /usr/local/sbin/reconcile-nginx-ha.sh
```

Cron uses the time zone set on Rocky. Check it:

``` bash
timedatectl
systemctl is-active crond
crontab -l
```

## 📊 Phase 10: Logs and checks

### 10.1. Main logs

  File                                Use
  ----------------------------------- --------------------------------
  `/var/log/acme-renew.log`           ACME checks and renewals
  `/var/log/nginx-ha-sync.log`        Sync runs from Rocky
  `/var/log/nginx-ha-reconcile.log`   File checks and fixes
  Raspberry systemd logs              Remote apply and service state

Read the logs:

``` bash
tail -n 50 /var/log/acme-renew.log
tail -n 50 /var/log/nginx-ha-sync.log
tail -n 50 /var/log/nginx-ha-reconcile.log
```

### 10.2. Check services

On Rocky:

``` bash
systemctl is-active crond
systemctl is-active nginx
nginx -t
```

On the Raspberry Pi:

``` bash
systemctl is-active nginx
nginx -t
```

### 10.3. Check the certificate

On each node:

``` bash
openssl x509 \
  -in /etc/ssl/drhardwarenetwork/fullchain.pem \
  -noout -subject -issuer -dates -ext subjectAltName
```

### 10.4. Common problems

  -----------------------------------------------------------------------
  Message or problem                  Possible cause
  ----------------------------------- -----------------------------------
  `Permission denied` in SSH          Wrong key, permissions or
                                      `authorized_keys`

  `set: Illegal option -o pipefail`   The shebang is missing or not on
                                      the first line; check `#!/bin/bash`

  `Fullchain ausente`                 The file is not in staging

  Key does not match certificate      Wrong certificate or key file

  `nginx -t` fails                    Bad Nginx config or missing
                                      included file

  Remote apply fails                  SSH, sudoers, staging or file check

  Different hash                      A file changed on one node

  Raspberry is offline                Reconciliation logs the error and
                                      tries again in the next run
  -----------------------------------------------------------------------

## 🔒 Phase 11: Security and maintenance

-   Never publish `duckdns.env`, tokens or private keys.
-   Keep `/root/.acme-secrets/duckdns.env` at mode `600`.
-   Keep the SSH private key safe.
-   Give `certsync` only the sudo access it needs.
-   Do not sync all of `/etc/nginx`.
-   Do not sync `sites-enabled`.
-   Keep Raspberry-only files.
-   Make backups before important changes.
-   Do not use `--force` for normal renewals.
-   Check logs and test HTTPS after a renewal.
-   Test recovery when the Raspberry is offline.
-   Keep safe copies of scripts and configs. Do not include secrets.

## 📌 Phase 12: Current status and limits

### Done and tested

-   Let's Encrypt EC-384 certificate with main domain and wildcard.
-   DNS-01 check with DuckDNS.
-   Certificate install on Rocky.
-   SSH key login.
-   Sync of certificates and four Nginx files.
-   Remote apply with OpenSSL and `nginx -t` checks.
-   Backup and rollback on Raspberry.
-   SHA-256 check of six files.
-   ACME and reconciliation cron jobs.
-   `flock` lock in the main sync script.

### Not included yet

-   Full health check for both nodes.
-   Service and traffic monitoring with alerts.
-   Zabbix alerts.
-   Automatic external HTTPS check.
-   Automatic cleanup and retention for old backups.

The current reconciliation checks if the six files are the same. It does
not prove that Nginx is serving traffic or that each application backend
is healthy.



## 🌐 Phase 13: Cloudflare Tunnel with HTTPS to Nginx

This section explains how to publish services with Cloudflare Tunnel.
HTTPS is used between the browser, Cloudflare, the Tunnel and Nginx.

### 13.1. Request path

```text
Browser
   |
   | HTTPS
   v
Cloudflare
   |
   | Cloudflare Tunnel
   | HTTPS to the origin
   v
Nginx Reverse Proxy (port 443)
   |
   | Protocol set for each service
   v
Internal service
```

The public CasaOS DNS record is a CNAME to a `*.cfargotunnel.com`
address. Cloudflare proxy is enabled. The record does not point directly
to the Nginx IP address.

### 13.2. Public hostname settings in the Tunnel

For the hostname `casaos.YOUR_DOMAIN`, set the origin service to:

```text
https://NGINX_IP:443
```

In **Additional application settings > TLS**:

| Field | Value |
|---|---|
| Origin Server Name | `casaos.YOUR_DOMAIN` |
| CA Pool | Empty for a public Let's Encrypt certificate |
| TLS Timeout | Default |
| No TLS Verify | Disabled |

**Origin Server Name** sets the SNI name and the name used to check the
origin certificate. The Nginx certificate must include the public
hostname. The certificate in this project has the main domain and a
wildcard, so `casaos.YOUR_DOMAIN` is covered.

Do not enable **No TLS Verify** to hide a certificate problem. Fix the
certificate, origin name or certificate chain.

### 13.3. Nginx settings for public HTTP and HTTPS

Nginx can keep port 80 only to redirect direct HTTP requests to HTTPS.
The Tunnel must use port 443. This avoids a redirect loop through port
80.

Example:

```nginx
server {
    listen 80;
    server_name casaos.YOUR_DOMAIN;

    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name casaos.YOUR_DOMAIN;

    ssl_certificate     /etc/ssl/drhardwarenetwork/fullchain.pem;
    ssl_certificate_key /etc/ssl/drhardwarenetwork/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;

    location / {
        proxy_pass http://CASAOS_IP:8080;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

**Important:** public access and the Tunnel-to-Nginx connection use
HTTPS in this example. The Nginx-to-CasaOS connection still uses HTTP
because the backend URL is `http://CASAOS_IP:8080`. To encrypt this
connection too, the CasaOS backend must support HTTPS, or a suitable
TLS component must be placed between Nginx and the service.

### 13.4. Tests

On the main Nginx node:

```bash
nginx -t
systemctl reload nginx
```

Test TLS on the local Nginx, without the Tunnel:

```bash
curl -v \
  --resolve casaos.YOUR_DOMAIN:443:127.0.0.1 \
  https://casaos.YOUR_DOMAIN/
```

Then test the public address:

```bash
curl -IL --max-redirs 10 https://casaos.YOUR_DOMAIN/
```

The response must not show a repeated redirect loop.

### 13.5. Effect on the backup node (nginxrp2)

The `sites-available/casaos.conf` file is part of the HA sync file
list. After the configuration is tested on `nginxrp1`, run this on
Rocky:

```bash
/usr/local/sbin/sync-nginx-ha.sh
```

The script sends the approved files and certificates to the Raspberry
Pi. The remote script makes a backup, checks the files, runs
`nginx -t` and applies the configuration. Do not edit the synced file
manually on `nginxrp2`. A later sync can replace that copy.

Check file integrity after the sync:

```bash
/usr/local/sbin/reconcile-nginx-ha.sh
```

**Important limit:** syncing the Nginx configuration does not change
the Cloudflare Tunnel origin by itself. If the Tunnel points to the
fixed IP of `nginxrp1`, `nginxrp2` will not receive traffic
automatically when the main node fails. For failover, the Tunnel origin
must use a stable virtual IP that Keepalived can move between nodes, or
another tested failover design. Do not use a virtual IP before you
confirm the real VIP and check that it works on both nodes.

## 14. Add new files to Nginx HA synchronization

When a new service needs an Nginx configuration file shared by `nginxrp1` and `nginxrp2`, add the file manually to the synchronization, reconciliation, apply, and verification lists. **Adding it only to the sync script is not enough.**

Example: a new file named `sites-available/grafana.conf`.

### 14.1. On Rocky Linux 9 (`nginxrp1`)

Edit these two scripts:

1. `/usr/local/sbin/sync-nginx-ha.sh` — add `sites-available/grafana.conf` to the list of files sent to the Raspberry Pi by `rsync`.
2. `/usr/local/sbin/reconcile-nginx-ha.sh` — add the same path to the list of files checked by SHA-256 hash comparison between the nodes.

### 14.2. On the Raspberry Pi (`nginxrp2`)

Edit these two scripts:

3. `/usr/local/sbin/apply-nginx-ha-sync.sh` — add the path to the list of files allowed for transfer, validation, backup, apply, and rollback.
4. `/usr/local/sbin/check-nginx-ha-sync.sh` — add the same path to the list of files whose SHA-256 hashes are returned for reconciliation.

Use exactly the same relative path in all four scripts. For this example:

```text
sites-available/grafana.conf
```

Only add files that must be the same on both proxies. Do not sync whole directories, do not sync `sites-enabled`, and do not use `rsync --delete`. Keep the Raspberry Pi's local files and existing symbolic links.

### 14.3. Validate and sync

After editing the four scripts, check their syntax. On `nginxrp1` (Rocky Linux):

```bash
bash -n /usr/local/sbin/sync-nginx-ha.sh
bash -n /usr/local/sbin/reconcile-nginx-ha.sh
```

On `nginxrp2` (Raspberry Pi):

```bash
sudo bash -n /usr/local/sbin/apply-nginx-ha-sync.sh
sudo bash -n /usr/local/sbin/check-nginx-ha-sync.sh
```

After creating and testing the Nginx configuration on the main node, run these commands on `nginxrp1`:

```bash
sudo nginx -t
sudo systemctl reload nginx
sudo /usr/local/sbin/sync-nginx-ha.sh
sudo /usr/local/sbin/reconcile-nginx-ha.sh
```

Reconciliation should confirm that all monitored files are synchronized. The remote apply process runs `nginx -t` on the secondary node. If synchronization fails, check the logs before trying again.

### 14.4. Checklist for each new file

- [ ] Add the path to the transfer list in `sync-nginx-ha.sh`.
- [ ] Add the path to the hash list in `reconcile-nginx-ha.sh`.
- [ ] Add the path to the apply/backup/rollback allowlist in `apply-nginx-ha-sync.sh`.
- [ ] Add the path to the hash list in `check-nginx-ha-sync.sh`.
- [ ] Check all four scripts with `bash -n`.
- [ ] Test the configuration with `nginx -t` on the main node.
- [ ] Run synchronization and then reconciliation.

**Maintenance:** the list is intentionally explicit and manually maintained. When you add a file, update all four scripts in the same change. There is no need to change the current mechanism, create a manifest, or refactor the scripts.

## 📚 Official references

-   [Let's Encrypt](https://letsencrypt.org/docs/)
-   [acme.sh](https://github.com/acmesh-official/acme.sh)
-   [DuckDNS](https://www.duckdns.org/)
-   [OpenSSL](https://www.openssl.org/docs/)
-   [OpenSSH](https://www.openssh.com/manual.html)
-   [rsync](https://rsync.samba.org/documentation.html)
-   [Nginx documentation](https://nginx.org/en/docs/)
-   [Bash Reference Manual](https://www.gnu.org/software/bash/manual/)
-   [util-linux ---
    flock](https://man7.org/linux/man-pages/man1/flock.1.html)

------------------------------------------------------------------------

###### ℹ️ Part of the Dr. Hardware Autonet project - Licensed under the MIT license.
