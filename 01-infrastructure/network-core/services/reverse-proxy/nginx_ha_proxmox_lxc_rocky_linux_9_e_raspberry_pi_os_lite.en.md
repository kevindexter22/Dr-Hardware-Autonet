<h6 align="right">Leia esta página em <a href="https://github.com/kevindexter22/Dr-Hardware-Autonet/blob/main/01-infrastructure/network-core/services/reverse-proxy/nginx_ha_proxmox_lxc_rocky_linux_9_e_raspberry_pi_os_lite.md" target="_blank" rel="noopener noreferrer">🇧🇷 Português</a></h6>

# Nginx HA: Proxmox LXC Rocky Linux 9 + Raspberry Pi OS Lite

![Status](https://img.shields.io/badge/Status-OPERATIONAL-green)
![Rocky Linux](https://img.shields.io/badge/Rocky_Linux-9-red)
![Raspberry Pi OS](https://img.shields.io/badge/Raspberry_Pi_OS-Lite_64--bit-green)
![Cloudflare](https://img.shields.io/badge/Cloudflare-Tunnel-orange)

## 📋 Description

This guide explains how to install two Nginx servers with high availability (HA). It uses Keepalived, VRRP unicast, and one virtual IP address (VIP).

- Main node: Rocky Linux 9 in a Proxmox LXC container.
- Backup node: Raspberry Pi 3B with Raspberry Pi OS Lite 64-bit.
- HA service: Keepalived on both nodes.
- Public access: Cloudflare Tunnel with two connectors.
- Optional backup access: DuckDNS and router forwarding for TCP 80/443.

Cloudflare Access is not used. Each application keeps its own login system.

```text
                         Internet
                            |
                    Cloudflare Tunnel
                    /                \
           cloudflared              cloudflared
             on LXC                 on Raspberry Pi
                \                    /
                 \                  /
                  VIP: 192.0.2.15
                         |
                 Keepalived / VRRP
                    /          \
              Main Nginx     Backup Nginx
              Rocky Linux    Raspberry Pi OS
              192.0.2.13      192.0.2.14
                    \          /
                   Internal apps
```

> **Privacy:** this guide uses example names and IP addresses. The IP ranges `192.0.2.0/24`, `198.51.100.0/24`, and `203.0.113.0/24` are for documentation. Use real values only in your private copy.
>
> Never publish tokens, passwords, private keys, real IPs, internal hostnames, or private network details.

## 🧾 1. Environment information

| Item | Example value |
|---|---|
| Virtualization | Proxmox VE |
| Container | 100 |
| LXC system | Rocky Linux 9 |
| LXC IP | `192.0.2.13/24` |
| Raspberry Pi | Model 3B |
| Raspberry system | Raspberry Pi OS Lite 64-bit |
| Raspberry hostname | `nginxrp2` |
| Raspberry IP | `192.0.2.14/24` |
| VIP | `192.0.2.15/24` |
| Gateway | `192.0.2.1` |
| DNS | `192.0.2.53` |
| Network interface | `eth0` (check on each system) |
| VRID | `52` (example; must be unique on the LAN) |
| Tunnel | `my-tunnel` |
| Example hostname | `casaos.example.com` |
| Example backend | `192.0.2.6:8080` |

Each node keeps its own fixed IP. The VIP is shared and must be active on only one node at a time.

| Device | Fixed IP | VIP in normal operation |
|---|---:|---:|
| Main LXC | `192.0.2.13` | `192.0.2.15` |
| Backup Raspberry Pi | `192.0.2.14` | No VIP |

If the LXC fails, the Raspberry Pi takes the VIP. When the LXC returns, its higher priority can take the VIP again.

## ⚠️ 2. Important requirements

1. Both nodes must be on the same LAN/VLAN with Layer 2 communication.
2. Reserve the server IPs and VIP in DHCP, or remove them from the DHCP range.
3. Check that the VIP is free.
4. Choose a `virtual_router_id` not used by another Keepalived service on the same network.
5. VRRP uses **IP protocol 112**. It is not a TCP or UDP port.
6. An unprivileged LXC may block the VIP operation. Test it before starting Keepalived.
7. Keepalived protects the proxy IP. It does not copy applications, databases, certificates, or files.
8. Both Cloudflare connectors must reach the VIP.
9. Cloudflare Tunnel uses outgoing connections. You do not need incoming router ports for the Tunnel.
10. The Proxmox firewall and the firewall inside the container are separate controls.

## 🧱 Phase 1: Prepare the LXC on Proxmox

### 1.1. Back up the configuration

Run on the Proxmox host:

```bash
cp /etc/pve/lxc/100.conf \
  /root/100.conf.backup-$(date +%F-%H%M%S)

pct config 100
pct status 100
```

Check the container ID, IP, gateway, bridge, and `unprivileged: 1`. Keep the current container.

### 1.2. Enter the container

```bash
pct enter 100
ip -br addr
ip route
```

Check the IP and interface. This guide uses `eth0`.

### 1.3. Test the VIP

First, check that `192.0.2.15` is free in your router and ARP table. If `arping` is installed:

```bash
arping -D -I eth0 -c 3 192.0.2.15
```

After you confirm that it is free:

```bash
ip addr add 192.0.2.15/24 dev eth0
ip -4 addr show dev eth0
ip addr del 192.0.2.15/24 dev eth0
```

If you see `Operation not permitted`, the LXC blocks this operation. Do not change the container to privileged mode or add wide permissions without a security review. Stop and consider a VM or another design for the main node.

Exit the container:

```bash
exit
```

## 🐧 Phase 2: Install Nginx on Rocky Linux 9

Enter the LXC:

```bash
pct enter 100
```

Update and install:

```bash
dnf update -y
dnf install -y nginx curl wget nano iproute iputils
systemctl enable --now nginx
```

Check:

```bash
nginx -v
nginx -t
systemctl status nginx --no-pager
```

### 2.1. Create folders

```bash
mkdir -p /etc/nginx/sites-available
mkdir -p /etc/nginx/sites-enabled
mkdir -p /etc/nginx/proxy_params.d
mkdir -p /var/www/portfolio
mkdir -p /var/www/health
```

Check if `sites-enabled` is included:

```bash
grep -n "sites-enabled" /etc/nginx/nginx.conf
```

If it is missing, add this line inside `http {}`:

```nginx
include /etc/nginx/sites-enabled/*.conf;
```

Do not add it twice.

### 2.2. Create a health endpoint

```bash
echo "nginx-ok" > /var/www/health/index.html
nano /etc/nginx/conf.d/health.conf
```

Content:

```nginx
server {
    listen 127.0.0.1:8081;
    server_name localhost;

    location = /health {
        root /var/www/health;
        default_type text/plain;
        try_files /index.html =404;
    }
}
```

Test:

```bash
nginx -t
systemctl reload nginx
curl -fsS http://127.0.0.1:8081/health
```

Expected result: `nginx-ok`.

### 2.3. Create the health script

```bash
nano /usr/local/sbin/check-nginx.sh
```

Content:

```bash
#!/bin/bash

systemctl is-active --quiet nginx || exit 1
nginx -t >/dev/null 2>&1 || exit 1

curl -fsS --max-time 3 \
  http://127.0.0.1:8081/health \
  | grep -qx "nginx-ok" || exit 1

exit 0
```

Set permissions and test:

```bash
chmod 750 /usr/local/sbin/check-nginx.sh
chown root:root /usr/local/sbin/check-nginx.sh
/usr/local/sbin/check-nginx.sh
echo $?
```

Expected result: `0`.

## 🔁 Phase 3: Install and configure Keepalived on Rocky

Install and back up:

```bash
dnf install -y keepalived
keepalived --version

cp /etc/keepalived/keepalived.conf \
  /etc/keepalived/keepalived.conf.backup
```

Edit:

```bash
nano /etc/keepalived/keepalived.conf
```

Main node configuration:

```conf
global_defs {
    router_id NGINX_PROXMOX
    enable_script_security
    script_user root
}

vrrp_script chk_nginx {
    script "/usr/local/sbin/check-nginx.sh"
    interval 3
    timeout 2
    fall 2
    rise 2
    weight 0
}

vrrp_instance VI_NGINX {
    state MASTER
    interface eth0

    virtual_router_id 52
    priority 150
    advert_int 1
    version 2

    unicast_src_ip 192.0.2.13

    unicast_peer {
        192.0.2.14
    }

    virtual_ipaddress {
        192.0.2.15/24 dev eth0
    }

    track_script {
        chk_nginx
    }
}
```

The VRID must be the same on both nodes and unique on the LAN. Change the IPs and interface.

Test:

```bash
keepalived -t -f /etc/keepalived/keepalived.conf
```

Do not start the service yet.

## 🍓 Phase 4: Install Raspberry Pi OS Lite 64-bit

### 4.1. Write the system image

Download [Raspberry Pi Imager](https://www.raspberrypi.com/software/).

Select Raspberry Pi 3, Raspberry Pi OS Lite (64-bit), and the microSD card.

Suggested settings:

| Item | Example |
|---|---|
| Hostname | `nginxrp2` |
| User | Your own admin user |
| SSH | Enabled |
| Network | Ethernet recommended |
| Time zone | `America/Sao_Paulo` |
| Keyboard | Your keyboard layout |

Connect the Raspberry Pi to the same network as the LXC with Ethernet.

### 4.2. First login and update

```bash
ssh user@RASPBERRY_DHCP_IP
```

Check:

```bash
cat /etc/os-release
uname -m
dpkg --print-architecture
```

Expected: `aarch64` and `arm64`.

Update:

```bash
sudo apt update
sudo apt full-upgrade -y
sudo reboot
```

After reboot:

```bash
sudo hostnamectl set-hostname nginxrp2
sudo timedatectl set-timezone America/Sao_Paulo
```

### 4.3. Set a fixed IP

Recommended: create a DHCP reservation on the router. Link the Raspberry Ethernet MAC address to `192.0.2.14`.

Find the interface and MAC address:

```bash
ip -br link
ip -br addr
ip route
```

The Ethernet interface is often `eth0`, but check it.

After the DHCP reservation, reboot and check:

```bash
sudo reboot
ip -br addr
ip route
```

Test:

```bash
ping -c 4 192.0.2.1
ping -c 4 192.0.2.13
```

## 🌐 Phase 5: Install Nginx on Raspberry Pi OS

Install:

```bash
sudo apt update
sudo apt install -y nginx curl wget nano iproute2 iputils-ping arping
sudo systemctl enable --now nginx
```

Check:

```bash
nginx -v
sudo nginx -t
```

Create folders:

```bash
sudo mkdir -p /etc/nginx/sites-available
sudo mkdir -p /etc/nginx/sites-enabled
sudo mkdir -p /etc/nginx/proxy_params.d
sudo mkdir -p /var/www/portfolio
sudo mkdir -p /var/www/health
```

Check if `sites-enabled` is included in `/etc/nginx/nginx.conf`. If needed, add this line inside `http {}`:

```nginx
include /etc/nginx/sites-enabled/*.conf;
```

### 5.1. Create a health endpoint

```bash
echo "nginx-ok" | sudo tee /var/www/health/index.html
sudo nano /etc/nginx/conf.d/health.conf
```

Content:

```nginx
server {
    listen 127.0.0.1:8081;
    server_name localhost;

    location = /health {
        root /var/www/health;
        default_type text/plain;
        try_files /index.html =404;
    }
}
```

Test:

```bash
sudo nginx -t
sudo systemctl reload nginx
curl -fsS http://127.0.0.1:8081/health
```

### 5.2. Create the health script

```bash
sudo nano /usr/local/sbin/check-nginx.sh
```

Content:

```bash
#!/bin/bash

systemctl is-active --quiet nginx || exit 1
nginx -t >/dev/null 2>&1 || exit 1

curl -fsS --max-time 3 \
  http://127.0.0.1:8081/health \
  | grep -qx "nginx-ok" || exit 1

exit 0
```

Set permissions and test:

```bash
sudo chmod 750 /usr/local/sbin/check-nginx.sh
sudo chown root:root /usr/local/sbin/check-nginx.sh
sudo /usr/local/sbin/check-nginx.sh
echo $?
```

Expected result: `0`.

### 5.3. Copy the Virtual Hosts

On the LXC, list the files:

```bash
find /etc/nginx/sites-available \
  /etc/nginx/proxy_params.d -maxdepth 2 -type f -print
```

Copy the required files. Example:

```bash
scp /etc/nginx/sites-available/casaos.conf \
  user@192.0.2.14:/tmp/
```

On the Raspberry Pi:

```bash
sudo cp /tmp/casaos.conf /etc/nginx/sites-available/
```

Also copy the proxy header and parameter files used by the Virtual Host.

Enable the site:

```bash
sudo ln -s /etc/nginx/sites-available/casaos.conf \
  /etc/nginx/sites-enabled/casaos.conf
```

If the link already exists, do not create it again.

Test:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Both Nginx servers must have matching Virtual Hosts. The example CasaOS backend stays at `192.0.2.6:8080`.

Keep the local `health.conf` file on both nodes. Do not replace it when copying other files.

## 🔁 Phase 6: Configure Keepalived on Raspberry Pi

Install and back up:

```bash
sudo apt install -y keepalived
keepalived --version

sudo cp /etc/keepalived/keepalived.conf \
  /etc/keepalived/keepalived.conf.backup
```

Edit:

```bash
sudo nano /etc/keepalived/keepalived.conf
```

Backup node configuration:

```conf
global_defs {
    router_id NGINX_RASPBERRY
    enable_script_security
    script_user root
}

vrrp_script chk_nginx {
    script "/usr/local/sbin/check-nginx.sh"
    interval 3
    timeout 2
    fall 2
    rise 2
    weight 0
}

vrrp_instance VI_NGINX {
    state BACKUP
    interface eth0

    virtual_router_id 52
    priority 100
    advert_int 1
    version 2

    unicast_src_ip 192.0.2.14

    unicast_peer {
        192.0.2.13
    }

    virtual_ipaddress {
        192.0.2.15/24 dev eth0
    }

    track_script {
        chk_nginx
    }
}
```

Test:

```bash
sudo keepalived -t -f /etc/keepalived/keepalived.conf
```

Do not start it yet.

## 🛡️ Phase 7: Optional firewall

A firewall is optional. If you enable it, allow the required admin access first.

### 7.1. LXC: use the Proxmox firewall

`firewall-cmd` is part of firewalld. It may not be installed inside the LXC. For this project, use the Proxmox firewall. Do not install another firewall inside the container only to get `firewall-cmd`.

On the Proxmox host:

```bash
pct config 100 | grep -E 'net0|firewall'
pve-firewall status
```

In the web panel, open **100 → Firewall** and review the current rules.

If you use a restrictive input policy, add rules for the traffic needed by your network. Examples:

| Direction | Protocol | Source | Purpose |
|---|---|---|---|
| IN | TCP 22 | Admin network | SSH, if used |
| IN | TCP 80 | Required network | Nginx HTTP |
| IN | TCP 443 | Required network | Nginx HTTPS |
| IN | IP 112 | Raspberry `192.0.2.14` | VRRP unicast |

VRRP is IP protocol 112. It is not TCP/112 or UDP/112. The Proxmox interface may show `112` or `vrrp`, depending on the version.

Do not disable the full firewall to test. Do not install firewalld only to use `firewall-cmd`.

### 7.2. Raspberry Pi: install UFW

Check:

```bash
sudo ufw status verbose
```

Install:

```bash
sudo apt update
sudo apt install -y ufw
```

Set default policies:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Before enabling UFW, allow SSH from the admin network:

```bash
sudo ufw allow from 192.0.2.0/24 to any port 22 proto tcp
```

If you use another admin network, allow its correct source before enabling UFW.

Allow HTTP and HTTPS from the LAN, if needed:

```bash
sudo ufw allow from 192.0.2.0/24 to any port 80 proto tcp
sudo ufw allow from 192.0.2.0/24 to any port 443 proto tcp
```

#### Allow VRRP (IP protocol 112)

Back up the file:

```bash
sudo cp /etc/ufw/before.rules \
  /etc/ufw/before.rules.backup
```

Edit:

```bash
sudo nano /etc/ufw/before.rules
```

Inside the `*filter` section, find:

```text
:ufw-before-input - [0:0]
```

Add this line below it:

```text
-A ufw-before-input -s 192.0.2.13 -p 112 -j ACCEPT
```

This rule allows VRRP packets from the LXC. Keep it inside the `*filter` section. Do not add it twice.

Outgoing traffic is already allowed by the default policy in this example.

Enable and check:

```bash
sudo ufw enable
sudo ufw status numbered
sudo grep -n '192.0.2.13.*112' /etc/ufw/before.rules
```

To disable:

```bash
sudo ufw disable
```

> If UFW already has custom rules, review them first. Do not run `ufw reset` without a backup.

## ☁️ Phase 8: Install cloudflared on Raspberry Pi OS Lite

The Tunnel already exists and works with the LXC. The Raspberry Pi will be a second connector for the **same Tunnel**. Do not create a new Tunnel.

### 8.1. Check the architecture

```bash
uname -m
dpkg --print-architecture
```

Expected:

```text
aarch64
arm64
```

### 8.2. Install packages

```bash
sudo apt update
sudo apt install -y curl ca-certificates
```

### 8.3. Add the official repository

```bash
sudo mkdir -p --mode=0755 /usr/share/keyrings

curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg \
  | sudo tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null

echo "deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared any main" \
  | sudo tee /etc/apt/sources.list.d/cloudflared.list

sudo apt update
sudo apt install -y cloudflared
```

Check:

```bash
cloudflared --version
command -v cloudflared
```

### 8.4. Get the token from the existing Tunnel

In Cloudflare Dashboard:

1. Open **Networks → Tunnels**.
2. Select the existing Tunnel.
3. Open **Overview**.
4. Click **Add a replica**.
5. Choose Linux and ARM64, if available.
6. Copy the command shown by the panel.

The token is secret. Do not publish it in GitHub, screenshots, or messages.

- **Tunnel ID:** identifies the Tunnel.
- **Tunnel Token:** authenticates the connector.

Use the token from the existing Tunnel.

### 8.5. Install the service with the same token

The standard command to install a remotely managed Tunnel service on Linux is:

```bash
sudo cloudflared service install YOUR_TOKEN
```

To avoid writing the token directly in shell history:

```bash
read -rsp "Paste the Tunnel token: " CF_TOKEN
echo
sudo cloudflared service install "$CF_TOKEN"
unset CF_TOKEN
```

If the **Add a replica** page shows a specific command, use the command from the panel.

Do not install the service again if it is already installed and connected.

### 8.6. Enable and check

```bash
sudo systemctl enable cloudflared
sudo systemctl restart cloudflared
sudo systemctl status cloudflared --no-pager
```

Logs:

```bash
sudo journalctl -u cloudflared -n 50 --no-pager
```

Live logs:

```bash
sudo journalctl -u cloudflared -f
```

If there is an error:

```bash
sudo systemctl cat cloudflared
sudo journalctl -u cloudflared -n 100 --no-pager
```

Do not create another systemd unit before you understand the error.

### 8.7. Check the second connector

In Cloudflare Dashboard, open:

**Tunnels → Existing Tunnel → Overview → Replicas**

Expected result:

| Connector | Hostname | Private IP |
|---|---|---|
| 1 | `nginxrp1` | `192.0.2.13` |
| 2 | `nginxrp2` | `192.0.2.14` |

The private IP shows the machine that runs the connector. It is not the application destination.

## 🌍 Phase 9: Set the Cloudflare route to the VIP

After the VIP works locally:

1. Open **Tunnels → Existing Tunnel → Routes**.
2. Edit the published application route.
3. Set the destination:

```text
http://192.0.2.15:80
```

Do not use `.13` or `.14` as the application destination. Do not create two routes for the same hostname. Connectors in the same Tunnel share the routes.

Flow:

```text
Browser
   |
Cloudflare
   |
One Tunnel connector
   |
VIP 192.0.2.15:80
   |
Active Nginx (LXC or Raspberry Pi)
   |
Internal application
```

Both connectors must reach the VIP. Cloudflare can use any connected connector. Keepalived controls which Nginx node owns the VIP.

## 🚀 Phase 10: Start Keepalived and test HA

### 10.1. Check before starting

Confirm:

- The VIP is free.
- The VRID is unique.
- IPs and interfaces are correct.
- Both health scripts return `0`.
- Both Keepalived files pass the test.
- The firewall allows IP protocol 112, if it is enabled.
- The LXC passed the VIP test.

On the LXC:

```bash
keepalived -t -f /etc/keepalived/keepalived.conf
/usr/local/sbin/check-nginx.sh
```

On the Raspberry Pi:

```bash
sudo keepalived -t -f /etc/keepalived/keepalived.conf
sudo /usr/local/sbin/check-nginx.sh
```

### 10.2. Start on the Raspberry Pi first

```bash
sudo systemctl enable keepalived
sudo systemctl start keepalived
sudo systemctl status keepalived --no-pager
```

### 10.3. Start on the LXC

```bash
systemctl enable keepalived
systemctl start keepalived
systemctl status keepalived --no-pager
```

### 10.4. Check the VIP

On the LXC:

```bash
ip -4 addr show dev eth0
```

On the Raspberry Pi:

```bash
ip -4 addr show dev eth0
```

In normal operation, the LXC should have VIP `192.0.2.15`. The Raspberry Pi should have only its fixed IP.

Test the service through the VIP:

```bash
curl -I -H "Host: casaos.example.com" \
  http://192.0.2.15/
```

The health endpoint listens only on `127.0.0.1:8081`. Test it locally on each node:

```bash
curl http://127.0.0.1:8081/health
```

Do not test this endpoint through the VIP.

### 10.5. Test failover

**Test A — stop Keepalived on the LXC:**

```bash
systemctl stop keepalived
```

On the Raspberry Pi, check if it has the VIP:

```bash
ip -4 addr show dev eth0
```

Test the service through the VIP. Then start Keepalived again:

```bash
systemctl start keepalived
```

**Test B — stop Nginx on the LXC:**

```bash
systemctl stop nginx
```

Wait for the health script. Check if the Raspberry Pi takes the VIP. Then:

```bash
systemctl start nginx
```

**Test C — stop the container:**

Do this only after the first tests work. The Raspberry Pi should take the VIP if the network is still available.

Watch the logs:

```bash
journalctl -u keepalived -f
```

On the Raspberry Pi:

```bash
sudo journalctl -u keepalived -f
```

## 🌐 Phase 11: Optional DuckDNS backup

DuckDNS points to the public IP of the router. It does not point to the server IPs or the VIP.

If you use direct DuckDNS access, set these router rules:

| Protocol | Public port | Internal destination |
|---|---:|---|
| TCP | 80 | `192.0.2.15:80` |
| TCP | 443 | `192.0.2.15:443` |

Do not forward ports to only one node.

For direct HTTPS, both Nginx servers need a trusted certificate for the hostname. Let's Encrypt with DNS-01 validation is one option. A Cloudflare Origin CA certificate is not trusted by browsers outside Cloudflare.

Direct access also needs your ISP to allow incoming connections. With CGNAT, port forwarding may not work.

## 🧪 Phase 12: Tests and troubleshooting

### 12.1. Check Nginx

Rocky:

```bash
systemctl status nginx --no-pager
nginx -t
```

Raspberry Pi:

```bash
sudo systemctl status nginx --no-pager
sudo nginx -t
```

### 12.2. Check Keepalived

Rocky:

```bash
systemctl status keepalived --no-pager
journalctl -u keepalived -n 100 --no-pager
```

Raspberry Pi:

```bash
sudo systemctl status keepalived --no-pager
sudo journalctl -u keepalived -n 100 --no-pager
```

### 12.3. Check cloudflared

On both nodes:

```bash
systemctl status cloudflared --no-pager
```

Use `sudo` on Raspberry Pi.

### 12.4. Common errors

| Error | Possible cause |
|---|---|
| `Operation not permitted` when adding VIP | LXC permission limit |
| VIP does not move | VRRP blocked, wrong peer, or failed health script |
| Both nodes have VIP | VRRP messages do not arrive or VRID/configuration is wrong |
| Tunnel connected, app not working | Connector cannot reach VIP or Nginx/backend |
| Connector does not appear | Wrong token, stopped service, or network problem |
| Cloudflare `502` | Origin service cannot be reached |
| SSH lost after UFW | SSH rule is missing or admin source is wrong |
| `firewall-cmd: command not found` in LXC | firewalld is not installed; use Proxmox firewall |

## 📌 Phase 13: Operation and maintenance

- Keep Rocky Linux and Raspberry Pi OS updated.
- Back up Nginx and Keepalived files.
- Keep the same Virtual Hosts on both nodes.
- Protect the Tunnel Token.
- Do not publish real IPs, hostnames, tokens, or certificates.
- Check both Tunnel connectors regularly.
- Test failover after important changes.
- Keep external applications, such as Grafana and Zabbix, on their own systems.
- Remember: proxy HA does not copy backend services.
- Proxmox firewall and Raspberry UFW are separate controls.

## 📚 Official references

- [Proxmox VE documentation](https://pve.proxmox.com/pve-docs/)
- [Keepalived documentation](https://www.keepalived.org/manpage.html)
- [Raspberry Pi OS downloads](https://www.raspberrypi.com/software/operating-systems/)
- [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
- [Cloudflare Tunnel documentation](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
- [Cloudflare cloudflared downloads](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/)
- [Cloudflare Linux packages](https://pkg.cloudflare.com/)
- [UFW guide](https://help.ubuntu.com/community/UFW)

---

###### ℹ️ Part of the Dr. Hardware Autonet project - Licensed under the MIT license.
