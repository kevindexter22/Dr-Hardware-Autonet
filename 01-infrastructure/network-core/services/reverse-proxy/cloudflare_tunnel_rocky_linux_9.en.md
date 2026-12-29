<h6 align="right">Leia esta página em <a href="https://github.com/kevindexter22/Dr-Hardware-Autonet/blob/main/01-infrastructure/network-core/services/reverse-proxy/cloudflare_tunnel_rocky_linux_9.md" target="_blank" rel="noopener noreferrer">🇧🇷 Português</a></h6>

# Cloudflare: DNS Migration, Tunnel, and `cloudflared` on Rocky Linux 9

![Status](https://img.shields.io/badge/Status-OPERATIONAL-green)

## 📋 Description

This guide explains how to move the DNS of `seudominio.com` to
Cloudflare, create a Cloudflare Tunnel, and install `cloudflared` on a
Rocky Linux 9 LXC container in Proxmox VE.

The goal is to publish internal apps through Cloudflare and send
requests to the Nginx Reverse Proxy. No incoming router ports are needed
for the Tunnel.

``` text
Internet
   |
Cloudflare DNS / Proxy
   |
Cloudflare Tunnel
   |
cloudflared (Rocky Linux 9 - CT-EXEMPLO)
   |
Nginx Reverse Proxy (192.0.2.13:80)
   |
Internal applications
```

Cloudflare Access is not used. Each app must use its own login.

> **Privacy:** this file uses example names, IP addresses, and IDs. Replace them only in your private copy. Never publish tokens, passwords, real IP addresses, internal hostnames, or details that identify your infrastructure.

> The IP addresses in this document are reserved for documentation (TEST-NET). They are not real server addresses.

## 🧾 1. Environment

  Item                 Value
  -------------------- ----------------------------------
  Domain               `seudominio.com`
  Registrar            Domain registrar (example)
  DNS provider         Cloudflare
  Plan                 Free
  Tunnel               `meu-tunnel`
  Tunnel server        Proxmox LXC CT-EXEMPLO
  Operating system     Rocky Linux 9.4
  Container IP         `192.0.2.13`
  Reverse Proxy        Nginx
  Example hostname     `casaos.seudominio.com`
  CasaOS destination   `192.0.2.6:8080`

> `192.0.2.13` is the private IP of Nginx. The public IP belongs to
> the router/Internet provider. Do not use the public IP as the
> container IP.

## 🌐 Phase 1: Move domain DNS to Cloudflare

The domain stays registered at Domain registrar (example). Only the DNS provider changes
to Cloudflare.

### 1.1. Add the domain

1.  Open the [Cloudflare Dashboard](https://dash.cloudflare.com/).
2.  Select **Onboard a domain** or **Add a site**.
3.  Enter `seudominio.com`.
4.  Select the **Free** plan.
5.  Let Cloudflare scan the current DNS records.

### 1.2. Review DNS records

Check all records before changing nameservers. The automatic scan may
miss some records.

Known records in this setup:

  Type    Name        Content                     First proxy status
  ------- ----------- --------------------------- --------------------
  A       `@`         `203.0.113.10`                DNS Only
  CNAME   `www`       `seudominio.com`   DNS Only
  A       `grafana`   `198.51.100.20`            DNS Only
  A       `zabbix`    `198.51.100.20`            DNS Only

The IP `203.0.113.10` is an old destination. Keep it only while it is
still needed. Do not replace it before the new root domain destination
is ready and tested.

Grafana and Zabbix stay in Oracle Cloud, on another network. Do not move
their DNS records to the Proxmox Tunnel.

**Email:** before changing nameservers, check MX, SPF, DKIM, DMARC, and
other email records if they exist. This setup had no email service at
the time of writing. Do not add email records before choosing an email
provider.

### 1.3. Check DNSSEC

If DNSSEC is active at the registrar, turn it off before changing
nameservers. After the Cloudflare zone is active, you can set up DNSSEC
again by following Cloudflare instructions.

### 1.4. Change nameservers at Domain registrar (example)

1.  Sign in to Domain registrar (example).
2.  Open the settings for `seudominio.com`.
3.  Find the nameserver settings.
4.  Remove the old Domain registrar (example) nameservers.
5.  Enter the two nameservers shown in your Cloudflare zone.

Known nameservers for this domain:

``` text
xxxx.ns.cloudflare.com
yyyy.ns.cloudflare.com
```

Always use the nameservers shown in your own Cloudflare **Overview**
page.

### 1.5. Check activation

In Cloudflare, open **Overview** and wait for the status **Active**.

Windows:

``` powershell
nslookup -type=ns seudominio.com 1.1.1.1
```

Linux:

``` bash
dig NS seudominio.com
```

The answer should show the Cloudflare nameservers.

## ☁️ Phase 2: Create the Cloudflare Tunnel

1.  Open the [Cloudflare Dashboard](https://dash.cloudflare.com/).
2.  Go to **Networking → Tunnels**.
3.  Select **Create Tunnel**.
4.  Choose **Cloudflared**.
5.  Enter this name:

``` text
meu-tunnel
```

6.  Create the Tunnel.

One Tunnel can publish many hostnames for different services.

### 2.1. Get the token

On the install page, select a Linux option to see the commands. This
selection only shows instructions. It does not change the server
operating system.

Find the command with this format:

``` bash
cloudflared service install <TUNNEL_TOKEN>
```

Copy the token and keep it secret.

-   **Tunnel ID:** the unique ID of the Tunnel.
-   **Tunnel Token:** the secret key used by the connector.

Do not put the token in public repositories, screenshots, messages, or
README files. If it is exposed, rotate it in Cloudflare.

## 🐧 Phase 3: Install `cloudflared` on Rocky Linux 9

Run these commands inside Proxmox LXC CT-EXEMPLO as `root`.

### 3.1. Update the system

``` bash
dnf update -y
dnf install -y curl ca-certificates
```

### 3.2. Add the official Cloudflare RPM repository

``` bash
curl -fsSL https://pkg.cloudflare.com/cloudflared.repo \
  -o /etc/yum.repos.d/cloudflared.repo
```

Update package information:

``` bash
dnf makecache
```

Install:

``` bash
dnf install -y cloudflared
```

Check the version:

``` bash
cloudflared --version
```

> The `cloudflared.repo` file is the Cloudflare RPM repository for
> RHEL-family systems. Do not run `apt` or Debian commands on Rocky
> Linux.

## 🔐 Phase 4: Connect Rocky Linux to the Tunnel

Run this command inside CT-EXEMPLO. Replace the text with the token from
Cloudflare:

``` bash
cloudflared service install <TUNNEL_TOKEN>
```

The command installs the systemd service and sets up the connector.

Enable and start the service if needed:

``` bash
systemctl enable --now cloudflared
```

Check the service:

``` bash
systemctl status cloudflared --no-pager
```

Check the logs:

``` bash
journalctl -u cloudflared -n 50 --no-pager
```

In Cloudflare, open **Networking → Tunnels** and check that
`meu-tunnel` is **Healthy**.

> Healthy means the connector is connected to Cloudflare. It does not
> prove that every internal app is working.

### 4.1. Protect the token

The token is a secret key. Do not put it in shared scripts or this
README.

If the service is already installed and connected, do not run
`cloudflared service install` again without a reason. Use the existing
Tunnel for more apps instead of installing a service for each app.

## 🔀 Phase 5: Publish an app through the Tunnel

Example: publish CasaOS through the Nginx Reverse Proxy.

### 5.1. Prepare the Nginx destination

Nginx must have a Virtual Host for:

``` text
casaos.seudominio.com
```

Nginx sends requests to CasaOS:

``` text
http://192.0.2.6:8080
```

Nginx listens on the private network at `192.0.2.13:80`.

### 5.2. Add the published route

In Cloudflare:

1.  Open **Networking → Tunnels**.
2.  Select `meu-tunnel`.
3.  Open **Routes**.
4.  Select **Add route → Published application**.
5.  Enter:

  Field          Value
  -------------- ---------------------------
  Subdomain      `casaos`
  Domain         `seudominio.com`
  Path           Empty
  Service Type   HTTP
  Service URL    `http://192.0.2.13:80`

6.  Save the route.

The route sends the public hostname to Nginx. Nginx selects the correct
Virtual Host and sends the request to CasaOS.

Cloudflare creates the DNS record for the published Tunnel hostname. Do
not create another A record for the same hostname. If a record already
exists, review it before saving the route.

### 5.3. Full request path

``` text
Browser
   |
https://casaos.seudominio.com
   |
Cloudflare DNS / Proxy
   |
Cloudflare Tunnel
   |
cloudflared on CT-EXEMPLO
   |
Nginx 192.0.2.13:80
   |
CasaOS 192.0.2.6:8080
```

### 5.4. Publish more apps

Add new routes to the same Tunnel, one for each hostname. First, prepare
and test the matching Nginx Virtual Host.

Do not create a new Tunnel for every app unless there is a special need.

## 🛡️ Phase 6: Cloudflare Proxy and domain protection

### 6.1. Proxy status

On **DNS → Records**:

-   **Proxied (orange cloud):** HTTP/HTTPS traffic goes through
    Cloudflare.
-   **DNS Only (gray cloud):** Cloudflare answers DNS, but does not
    proxy HTTP/HTTPS traffic for that record.

Tunnel records published by the dashboard should be linked to the Tunnel
and use the proxy.

### 6.2. Records in this environment

  Record      Destination                     Setting
  ----------- ------------------------------- -------------------------------
  `casaos`    Tunnel `meu-tunnel`     Proxied
  `grafana`   Oracle Cloud `198.51.100.20`   DNS Only, keep
  `zabbix`    Oracle Cloud `198.51.100.20`   DNS Only, keep
  `@`         `203.0.113.10`                    DNS Only until site migration
  `www`       Root domain                     DNS Only until site migration

Grafana and Zabbix stay in Oracle Cloud, on another network. They are
not part of the Proxmox Tunnel.

### 6.3. Proxy benefits

When a web record is Proxied, Cloudflare can provide:

-   DDoS protection from the Cloudflare network;
-   reverse proxy and hiding of the origin IP in DNS answers;
-   WAF rules available on the plan;
-   cache and performance options.

The proxy does not replace application login, updates, firewall rules,
or server security. A known origin IP can still be reached directly if
the firewall allows it.

## 🔒 Phase 7: Access, SSL/TLS, and ports

### Cloudflare Access

This project does **not** use Cloudflare Access. Do not create
Self-hosted applications or One-Time PIN policies for these services.

Each app must use its own login.

### SSL/TLS

Public access must use HTTPS:

``` text
https://casaos.seudominio.com
```

In this setup, the Tunnel sends HTTP to Nginx over the private network:

``` text
http://192.0.2.13:80
```

If an origin later needs HTTPS, check the protocol, certificate, and
origin validation settings before changing the route.

Do not change the zone-wide SSL/TLS mode without checking all current
services and DNS records.

### Router ports

Cloudflare Tunnel makes outgoing connections from the server to
Cloudflare. You do not need incoming HTTP/HTTPS router ports for apps
published through this Tunnel.

Allow the connector to reach Cloudflare, including port `7844`, based on
the connection protocol.

## 🧪 Phase 8: Tests and troubleshooting

### 8.1. Check the service

On Rocky Linux:

``` bash
systemctl is-active cloudflared
systemctl status cloudflared --no-pager
```

### 8.2. Check logs

``` bash
journalctl -u cloudflared -n 100 --no-pager
```

### 8.3. Test the internal app

For CasaOS:

``` bash
curl -I http://192.0.2.6:8080/
```

### 8.4. Test Nginx

``` bash
curl -sS -D - -o /dev/null \
  -H "Host: casaos.seudominio.com" \
  http://192.0.2.13/
```

### 8.5. Test the public domain

``` bash
curl -sS -D - -o /dev/null \
  https://casaos.seudominio.com/
```

HTTP 200 means the endpoint answered. Also check that the page content
belongs to the correct app. A Healthy Tunnel alone does not prove that
the origin is correct.

### 8.6. Common errors

  -----------------------------------------------------------------------
  Error                               Possible cause
  ----------------------------------- -----------------------------------
  `1016`                              DNS hostname points to a missing or
                                      wrong Tunnel

  `502`                               Tunnel is connected, but cannot
                                      reach the origin service

  Nginx default page                  Virtual Host does not match the
                                      hostname or is not loaded

  `404`                               Route or path was not found

  Access login                        A Cloudflare Access application or
                                      policy protects the hostname

  Timeout                             Origin service, firewall, or
                                      network route does not answer
  -----------------------------------------------------------------------

## 📌 Phase 9: Operation and maintenance

-   Keep Rocky Linux updated.
-   Keep the `cloudflared` systemd service enabled.
-   Never share the Tunnel Token.
-   Back up Nginx configuration and important service data.
-   Add new apps to the existing Tunnel when possible.
-   Review DNS records before changing proxy status.
-   Do not change Grafana and Zabbix records while they stay in Oracle
    Cloud outside the Proxmox Tunnel.

## 📚 Official references

-   [Cloudflare --- Onboard a
    domain](https://developers.cloudflare.com/fundamentals/manage-domains/add-site/)
-   [Cloudflare --- Change
    nameservers](https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/)
-   [Cloudflare --- Create a Tunnel and publish an
    application](https://developers.cloudflare.com/tunnel/get-started/)
-   [Cloudflare ---
    Routing](https://developers.cloudflare.com/tunnel/concepts/routing/)
-   [Cloudflare --- Proxy
    status](https://developers.cloudflare.com/dns/proxy-status/)
-   [Cloudflare --- Packages / cloudflared
    RPM](https://pkg.cloudflare.com/)

------------------------------------------------------------------------

###### ℹ️ Part of the Dr. Hardware Autonet project - Licensed under the MIT license.
