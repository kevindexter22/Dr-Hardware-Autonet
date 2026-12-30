<h6 align="right">Leia essa página em <a href="https://github.com/kevindexter22/Dr-Hardware-Autonet/blob/main/01-infrastructure/network-core/services/dns-stack/HA_nginx_proxy_keepalived_setup.en.md" target="_blank" rel="noopener noreferrer">🇬🇧 English</a></h6>

# 🌐 Alta Disponibilidade do DNS

![Status](https://img.shields.io/badge/Status-CONFIGURATION_VALIDATED-green)

### 📝 Descrição do Escopo

Este documento descreve uma arquitetura de alta disponibilidade (HA) para encaminhamento de consultas DNS em ambientes HomeLab ou corporativos. A solução utiliza Nginx com o módulo Stream (L4) e Keepalived com VRRP, combinando Docker no CasaOS/Raspberry Pi e um contêiner LXC no Proxmox.

O VIP é transferido entre os nós quando o Keepalived do nó ativo deixa de anunciar ou quando o monitoramento local do Nginx falha. O tempo de convergência depende da rede e dos parâmetros de detecção; não há garantia fixa de MTTR inferior a 2 segundos.

##

### 🏗️ Arquitetura Lógica

Os endereços abaixo são **exemplos fictícios para documentação**. Substitua-os pelos endereços da sua rede ao implantar a solução.

  * **Virtual IP (VIP):** `10.10.0.10` — endereço DNS utilizado pelos clientes.
  * **Node 1 (preferencial):** Raspberry Pi/CasaOS, IP `10.10.0.11`, prioridade VRRP `100`.
  * **Node 2 (backup):** LXC no Proxmox, IP `10.10.0.12`, prioridade VRRP `90`.
  * **DNS upstream:** Unbound executado no Node 1 e publicado no host pela porta `5353` (TCP e UDP). O Node 1 acessa-o por `127.0.0.1:5353`; o Node 2 acessa-o por `10.10.0.11:5353`.
  * **DNS upstream adicional:** opcional. Não configure um segundo upstream até que exista um servidor DNS adicional conhecido e validado.

##

### ⚠️ Pré-requisitos e Preparação

- Reserve o VIP fora do pool DHCP e confirme que nenhum outro equipamento o utiliza.
- Os dois nós devem ter conectividade L2 e permitir o tráfego VRRP (protocolo IP 112) entre os endereços unicast configurados.
- Confirme o nome da interface com `ip -br addr`. Os exemplos utilizam `eth0`.
- O Nginx escuta em `0.0.0.0:53`; portanto, não é necessário habilitar `net.ipv4.ip_nonlocal_bind` para esta arquitetura.
- No CasaOS, publique o Unbound como `5353:53` em TCP e UDP. O Nginx será o serviço que escuta na porta `53` do host.
- Use a mesma senha VRRP nos dois nós. `SENHA123` é apenas um exemplo de oito caracteres; substitua por outra senha e não publique uma senha real no repositório.
- Os dois blocos `vrrp_instance` usam `state BACKUP`. As prioridades `100` e `90` determinam o MASTER. Não use `nopreempt`, pois o Node 1 deve recuperar o VIP automaticamente quando retornar e estiver saudável.

**Limite do health check:** o teste abaixo verifica uma conexão TCP local na porta 53. Ele confirma que há um listener TCP, mas não valida uma resposta DNS nem testa UDP. O teste funcional de DNS deve ser feito separadamente por UDP e TCP, conforme a seção de validação.

##

### 🚀 Fase 1: Deploy do Node 1 (Raspberry Pi / CasaOS)

1. Acesse a Raspberry Pi via SSH e crie a estrutura do projeto:

```bash
mkdir -p /DATA/AppData/ha-dns-proxy/nginx
cd /DATA/AppData/ha-dns-proxy
```

2. Crie `/DATA/AppData/ha-dns-proxy/nginx/nginx.conf`:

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
        # Unbound no próprio host CasaOS, publicado em 5353:53 TCP/UDP.
        server 127.0.0.1:5353 max_fails=2 fail_timeout=5s;

        # Upstream adicional opcional: habilite somente após validar o servidor.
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

3. Crie `/DATA/AppData/ha-dns-proxy/keepalived.conf`:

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

4. Crie `/DATA/AppData/ha-dns-proxy/docker-compose.yml`:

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

**Importante:** o volume do Keepalived deve apontar para `/etc/keepalived/keepalived.conf`, que é o caminho de configuração efetivamente utilizado pela imagem neste deployment. Não utilize o caminho antigo `/container/service/keepalived/assets/keepalived.conf`.

Valide e inicie a stack:

```bash
 docker compose config
 docker compose up -d
```

##

### 🛠️ Fase 2: Deploy do Node 2 (BACKUP - Proxmox LXC)

Crie um LXC Ubuntu 22.04. A alocação de recursos deve ser dimensionada conforme a carga e os serviços instalados; 512 MB é apenas um ponto de partida, não uma garantia para todos os cenários.

1. Instale os pacotes, incluindo o cliente `nc` usado pelo health check:

```bash
apt update
apt install -y nginx libnginx-mod-stream keepalived netcat-openbsd
```

2. Verifique se algum serviço ocupa a porta 53:

```bash
ss -lntup | grep ':53 '
```

Se o `systemd-resolved` estiver ocupando a porta 53, desative apenas o stub listener. Preserve o arquivo `/etc/resolv.conf` funcional e confirme que ele aponta para um DNS alcançável; não o substitua por um endereço de exemplo sem validar a conectividade.

```bash
mkdir -p /etc/systemd/resolved.conf.d
printf '[Resolve]\nDNSStubListener=no\n' > /etc/systemd/resolved.conf.d/disable-stub.conf
systemctl restart systemd-resolved
```

3. Mantenha o `/etc/nginx/nginx.conf` padrão do Ubuntu. Crie o diretório de includes:

```bash
mkdir -p /etc/nginx/stream.conf.d
```

Adicione `include /etc/nginx/stream.conf.d/*.conf;` no contexto principal do `/etc/nginx/nginx.conf`, fora do bloco `http {}`. Não substitua todo o arquivo padrão por apenas essa linha: o arquivo principal também precisa das diretivas globais e do bloco `events`.

4. Crie `/etc/nginx/stream.conf.d/dns.conf`:

```nginx
stream {
    upstream dns_servers {
        # Unbound publicado no host do Node 1, porta 5353 TCP/UDP.
        server 10.10.0.11:5353 max_fails=2 fail_timeout=5s;

        # Upstream adicional opcional; habilite somente após validação.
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

5. Crie `/etc/keepalived/keepalived.conf`:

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

6. Valide a configuração e habilite os serviços:

```bash
nginx -t
keepalived --config-test
systemctl enable nginx keepalived
systemctl restart nginx keepalived
```

##

### 🧪 Validação e Produção (Go-Live)

1. Verifique se o VIP está no nó MASTER e se o Nginx escuta em TCP e UDP:

```bash
ip -4 addr show dev eth0
ss -lntup | grep ':53 '
```

2. Teste consultas DNS pela VIP, tanto em UDP (padrão) quanto em TCP:

```bash
dig @10.10.0.10 example.com A +time=2 +tries=1
dig @10.10.0.10 example.com A +tcp +time=2 +tries=1
```

3. Teste de failover:

- Mantenha um ping para `10.10.0.10` e acompanhe os logs do Keepalived no Node 2.
- No Node 1, pare somente o Keepalived: `docker stop keepalived-dns`.
- Confirme que o Node 2 entrou em MASTER e recebeu `10.10.0.10/32` na `eth0`.
- **Enquanto o Node 2 estiver em MASTER**, execute novamente os testes DNS UDP e TCP contra `10.10.0.10`. Assim você comprova que o nó de backup também encaminha consultas.
- Restaure o Node 1: `docker start keepalived-dns`. Como o preempt não foi desabilitado, o Node 1, com prioridade 100, deve recuperar o VIP. Confirme que o Node 2 voltou a BACKUP e removeu o VIP.

A perda de pacotes e o tempo de convergência variam conforme a rede e não devem ser apresentados como um valor garantido.

4. Go-Live: configure `10.10.0.10` como DNS primário no DHCP/roteador somente depois de validar os dois nós e os caminhos UDP/TCP. Configure um DNS secundário para os clientes apenas se houver outro resolvedor independente e operacional.

##

###### ℹ️ Parte do projeto Dr. Hardware Autonet - Licenciado sob a licença MIT.
