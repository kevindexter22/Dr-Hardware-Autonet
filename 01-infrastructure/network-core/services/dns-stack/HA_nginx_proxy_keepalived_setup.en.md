<h6 align="right">Read this page in <a href="https://github.com/kevindexter22/Dr-Hardware-Autonet/blob/main/01-infrastructure/network-core/services/dns-stack/HA_nginx_proxy_keepalived_setup.md" target="_blank" rel="noopener noreferrer">🇧🇷 Portuguese</a></h6>

# 🌐 High Availability DNS

![Status](https://img.shields.io/badge/Status-CONFIGURATION_VALIDATED-green)

### 📝 Scope

This document describes a high-availability (HA) DNS forwarding architecture for HomeLab and business networks. The solution uses Nginx with the Stream (L4) module and Keepalived with VRRP. It combines Docker on CasaOS/Raspberry Pi with an LXC container on Proxmox.

The VIP moves between nodes when the active node stops sending Keepalived advertisements or when its local Nginx health check fails. Convergence time depends on the network and detection settings. A fixed MTTR below 2 seconds is not guaranteed.

##

### 🏗️ Logical Architecture

The IP addresses below are **fictional documentation examples**. Replace them with your network addresses when you deploy the solution.

  * **Virtual IP (VIP):** `10.10.0.10` — DNS address used by clients.
  * **Node 1 (preferred):** Raspberry Pi/CasaOS, IP `10.10.0.11`, VRRP priority `100`.
  * **Node 2 (backup):** Proxmox LXC, IP `10.10.0.12`, VRRP priority `90`.
  * **DNS upstream:** Unbound runs on Node 1 and is published on the host at port `5353` (TCP and UDP). Node 1 uses `127.0.0.1:5353`; Node 2 uses `10.10.0.11:5353`.
  * **Extra DNS upstream:** optional. Do not add a second upstream until an additional DNS server is available and tested.

##

### ⚠️ Requirements and Preparation

- Reserve the VIP outside the DHCP pool and make sure no other device uses it.
- Both nodes must have Layer 2 connectivity and allow VRRP traffic (IP protocol 112) between the configured unicast addresses.
- Check the network interface with `ip -br addr`. The examples use `eth0`.
- Nginx listens on `0.0.0.0:53`. Therefore, this design does not need `net.ipv4.ip_nonlocal_bind`.
- On CasaOS, publish Unbound as `5353:53` for both TCP and UDP. Nginx owns host port `53`.
- Use the same VRRP password on both nodes. `SENHA123` is only an eight-character example. Replace it with your own password and do not publish a real password in the repository.
- Both `vrrp_instance` blocks use `state BACKUP`. Priorities `100` and `90` select the MASTER. Do not use `nopreempt`, because Node 1 must reclaim the VIP when it returns and is healthy.

**Health-check limit:** the check below tests a local TCP connection to port 53. It confirms that a TCP listener is available, but it does not validate a DNS response or test UDP. Test DNS separately over UDP and TCP, as shown in the validation section.

##

### 🚀 Phase 1: Deploy Node 1 (Raspberry Pi / CasaOS)

1. Connect to the Raspberry Pi over SSH and create the project folders:

```bash
mkdir -p /DATA/AppData/ha-dns-proxy/nginx
cd /DATA/AppData/ha-dns-proxy
```

2. Create `/DATA/AppData/ha-dns-proxy/nginx/nginx.conf`:

```nginx
user nginx;
worker_processes 1;
error_log /var/log/nginx/error.log warn;
pid /var/run/nginx.pid;

events {
    worker_connections 1024;
}

stream {
    upstream dns_servers {
        # Unbound on the CasaOS host, published as 5353:53 for TCP/UDP.
        server 127.0.0.1:5353 max_fails=2 fail_timeout=5s;

        # Optional extra upstream: enable only after testing the server.
        # server 10.10.0.14:53 backup max_fails=2 fail_timeout=5s;
    }

    server {
        listen 53 udp reuseport;
        proxy_pass dns_servers;
        proxy_timeout 5s;
    }

    server {
        listen 53 so_keepalive=on;
        tcp_nodelay on;
        proxy_pass dns_servers;
        proxy_timeout 5s;
    }
}
```

3. Create `/DATA/AppData/ha-dns-proxy/keepalived.conf`:

```conf
global_defs {
    router_id NGINX_DNS_MASTER
    script_user root
    enable_script_security
}

vrrp_script chk_dns {
    script "/bin/sh -c 'nc -z -w 2 127.0.0.1 53'"
    interval 3
    timeout 5
    weight -20
    fall 3
    rise 2
}

vrrp_instance VI_DNS {
    state BACKUP
    interface eth0
    virtual_router_id 53
    priority 100
    advert_int 1

    unicast_src_ip 10.10.0.11
    unicast_peer {
        10.10.0.12
    }

    authentication {
        auth_type PASS
        auth_pass SENHA123
    }

    virtual_ipaddress {
        10.10.0.10/32 dev eth0
    }

    track_script {
        chk_dns
    }
}
```

4. Create `/DATA/AppData/ha-dns-proxy/docker-compose.yml`:

```yaml
services:
  nginx-proxy:
    image: nginx:alpine
    container_name: nginx-dns
    hostname: nginx-dns
    network_mode: host
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "nc -z -w 2 127.0.0.1 53 || exit 1"]
      interval: 30s
      timeout: 5s
      retries: 3
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro

  keepalived-ha:
    image: osixia/keepalived:latest
    container_name: keepalived-dns
    network_mode: host
    cap_add:
      - NET_ADMIN
      - NET_BROADCAST
      - NET_RAW
    restart: unless-stopped
    volumes:
      - ./keepalived.conf:/etc/keepalived/keepalived.conf:ro

x-casaos:
  architectures:
    - amd64
    - arm64
  main: nginx-proxy
  title:
    en_US: DNS HA Proxy
  icon: https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/nginx-proxy-manager.png
```

**Important:** the Keepalived volume must point to `/etc/keepalived/keepalived.conf`, the configuration path actually used by the image in this deployment. Do not use the old path `/container/service/keepalived/assets/keepalived.conf`.

Validate and start the stack:

```bash
docker compose config
docker compose up -d
```

##

### 🛠️ Phase 2: Deploy Node 2 (BACKUP - Proxmox LXC)

Create an Ubuntu 22.04 LXC. Size its resources based on the workload and installed services. 512 MB is only a starting point, not a guarantee for every environment.

1. Install the packages, including `nc` for the health check:

```bash
apt update
apt install -y nginx libnginx-mod-stream keepalived netcat-openbsd
```

2. Check whether a service is using port 53:

```bash
ss -lntup | grep ':53 '
```

If `systemd-resolved` is using port 53, disable only its stub listener. Keep a working `/etc/resolv.conf` and make sure it points to a reachable DNS server. Do not replace it with an example address before checking connectivity.

```bash
mkdir -p /etc/systemd/resolved.conf.d
printf '[Resolve]\nDNSStubListener=no\n' > /etc/systemd/resolved.conf.d/disable-stub.conf
systemctl restart systemd-resolved
```

3. Keep the default Ubuntu `/etc/nginx/nginx.conf`. Create the include directory:

```bash
mkdir -p /etc/nginx/stream.conf.d
```

Add `include /etc/nginx/stream.conf.d/*.conf;` to the main context of `/etc/nginx/nginx.conf`, outside the `http {}` block. Do not replace the whole default file with this single line: the main file also needs its global directives and `events` block.

4. Create `/etc/nginx/stream.conf.d/dns.conf`:

```nginx
stream {
    upstream dns_servers {
        # Unbound published on the Node 1 host at port 5353 TCP/UDP.
        server 10.10.0.11:5353 max_fails=2 fail_timeout=5s;

        # Optional extra upstream; enable only after testing it.
        # server 10.10.0.14:53 backup max_fails=2 fail_timeout=5s;
    }

    server {
        listen 53 udp reuseport;
        proxy_pass dns_servers;
        proxy_timeout 5s;
    }

    server {
        listen 53 so_keepalive=on;
        tcp_nodelay on;
        proxy_pass dns_servers;
        proxy_timeout 5s;
    }
}
```

5. Create `/etc/keepalived/keepalived.conf`:

```conf
global_defs {
    router_id NGINX_DNS_BACKUP
    script_user root
    enable_script_security
}

vrrp_script chk_dns {
    script "/usr/bin/nc -z -w 2 127.0.0.1 53"
    interval 3
    timeout 5
    weight -20
    fall 3
    rise 2
}

vrrp_instance VI_DNS {
    state BACKUP
    interface eth0
    virtual_router_id 53
    priority 90
    advert_int 1

    unicast_src_ip 10.10.0.12
    unicast_peer {
        10.10.0.11
    }

    authentication {
        auth_type PASS
        auth_pass SENHA123
    }

    virtual_ipaddress {
        10.10.0.10/32 dev eth0
    }

    track_script {
        chk_dns
    }
}
```

6. Test the configuration and enable the services:

```bash
nginx -t
keepalived --config-test
systemctl enable nginx keepalived
systemctl restart nginx keepalived
```

##

### 🧪 Validation and Go-Live

1. Check that the VIP is on the MASTER node and that Nginx listens on TCP and UDP:

```bash
ip -4 addr show dev eth0
ss -lntup | grep ':53 '
```

2. Test DNS queries through the VIP over UDP (default) and TCP:

```bash
dig @10.10.0.10 example.com A +time=2 +tries=1
dig @10.10.0.10 example.com A +tcp +time=2 +tries=1
```

3. Failover test:

- Keep a ping running to `10.10.0.10` and watch Keepalived logs on Node 2.
- On Node 1, stop only Keepalived: `docker stop keepalived-dns`.
- Confirm that Node 2 enters MASTER and receives `10.10.0.10/32` on `eth0`.
- **While Node 2 is MASTER**, run the UDP and TCP DNS tests again against `10.10.0.10`. This confirms that the backup node also forwards DNS queries.
- Restore Node 1: `docker start keepalived-dns`. Since preemption is enabled, Node 1, with priority 100, should reclaim the VIP. Confirm that Node 2 returns to BACKUP and removes the VIP.

Packet loss and convergence time depend on the network. Do not present them as guaranteed values.

4. Go-live: set `10.10.0.10` as the primary DNS in DHCP/router settings only after both nodes and both UDP/TCP paths pass the tests. Configure a secondary DNS for clients only if another independent and working resolver is available.

##

###### ℹ️ Part of the Dr. Hardware Autonet project - Licensed under the MIT license.
