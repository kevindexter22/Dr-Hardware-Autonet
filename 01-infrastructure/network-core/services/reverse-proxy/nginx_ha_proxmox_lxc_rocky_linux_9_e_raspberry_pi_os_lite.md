<h6 align="right">Read this page in <a href="https://github.com/kevindexter22/Dr-Hardware-Autonet/blob/main/01-infrastructure/network-core/services/reverse-proxy/nginx_ha_proxmox_lxc_rocky_linux_9_e_raspberry_pi_os_lite.en.md" target="_blank" rel="noopener noreferrer">🇬🇧 English</a></h6>


# Nginx HA: Proxmox LXC Rocky Linux 9 + Raspberry Pi OS Lite

![Status](https://img.shields.io/badge/Status-OPERACIONAL-green)
![Rocky Linux](https://img.shields.io/badge/Rocky_Linux-9-red)
![Raspberry Pi OS](https://img.shields.io/badge/Raspberry_Pi_OS-Lite_64--bit-green)
![Cloudflare](https://img.shields.io/badge/Cloudflare-Tunnel-orange)

## 📋 Descrição

Este documento descreve a instalação de dois servidores Nginx com alta disponibilidade (HA), usando Keepalived, VRRP unicast e um endereço IP virtual (VIP).

- Nó principal: Rocky Linux 9 em um container LXC no Proxmox VE.
- Nó secundário: Raspberry Pi 3B com Raspberry Pi OS Lite 64-bit.
- Alta disponibilidade: Keepalived nos dois nós.
- Publicação externa: Cloudflare Tunnel com dois conectores do mesmo Tunnel.
- Contingência opcional: DuckDNS e redirecionamento TCP 80/443 no roteador.

O Cloudflare Access não é utilizado. Cada aplicação mantém sua própria autenticação.

```text
                         Internet
                            |
                    Cloudflare Tunnel
                    /                \
           cloudflared              cloudflared
             no LXC                  na Pi 3B
                \                    /
                 \                  /
                  VIP: 192.0.2.15
                         |
                 Keepalived / VRRP
                    /          \
             Nginx principal  Nginx reserva
              LXC Rocky 9    Raspberry Pi OS
              192.0.2.13      192.0.2.14
                    \          /
                     Aplicações internas
```

> **Privacidade:** este documento usa nomes e endereços de exemplo. Os IPs `192.0.2.0/24`, `198.51.100.0/24` e `203.0.113.0/24` são reservados para documentação. Substitua-os somente na sua cópia privada.
>
> Nunca publique tokens, senhas, chaves privadas, IPs reais, hostnames internos ou detalhes que identifiquem sua infraestrutura.

## 🧾 1. Informações do ambiente

| Item | Valor de exemplo |
|---|---|
| Virtualização | Proxmox VE |
| Container | 100 |
| Sistema do LXC | Rocky Linux 9 |
| IP físico do LXC | `192.0.2.13/24` |
| Raspberry Pi | Modelo 3B |
| Sistema da Raspberry | Raspberry Pi OS Lite 64-bit |
| Hostname da Raspberry | `nginxrp2` |
| IP físico da Raspberry | `192.0.2.14/24` |
| VIP | `192.0.2.15/24` |
| Gateway | `192.0.2.1` |
| DNS | `192.0.2.53` |
| Interface | `eth0` (confirmar em cada sistema) |
| VRID | `52` (exemplo; deve ser exclusivo na LAN) |
| Tunnel | `meu-tunnel` |
| Hostname de exemplo | `casaos.seudominio.com` |
| Backend de exemplo | `192.0.2.6:8080` |

Cada nó mantém seu IP físico. O VIP é compartilhado e deve estar ativo em apenas um nó por vez.

| Equipamento | IP físico | VIP em operação normal |
|---|---:|---:|
| LXC principal | `192.0.2.13` | `192.0.2.15` |
| Raspberry reserva | `192.0.2.14` | Não possui o VIP |

Quando o LXC falha, a Raspberry assume o VIP. Quando o LXC retorna, sua prioridade maior permite reassumir o VIP.

## ⚠️ 2. Requisitos importantes

1. Os dois nós devem estar na mesma LAN/VLAN, com comunicação de camada 2.
2. Reserve os IPs físicos e o VIP no DHCP ou exclua-os da faixa dinâmica.
3. Confirme que o VIP está livre.
4. Escolha um `virtual_router_id` não utilizado por outro Keepalived na mesma rede.
5. VRRP usa **protocolo IP 112**. Não é uma porta TCP ou UDP.
6. Um LXC não privilegiado pode bloquear a atribuição do VIP. Faça o teste antes de iniciar o Keepalived.
7. Keepalived protege o IP do proxy. Não replica aplicações, bancos de dados, certificados ou arquivos.
8. Os dois conectores Cloudflare precisam alcançar o VIP.
9. Cloudflare Tunnel usa conexões de saída. Não precisa abrir portas de entrada no roteador.
10. O firewall do Proxmox é separado do firewall dentro do container.

## 🧱 Fase 1: Preparar o LXC no Proxmox

### 1.1. Fazer backup

No host Proxmox:

```bash
cp /etc/pve/lxc/100.conf \
  /root/100.conf.backup-$(date +%F-%H%M%S)

pct config 100
pct status 100
```

Confirme o ID, IP, gateway, bridge e `unprivileged: 1`. Preserve o container atual.

### 1.2. Entrar no container

```bash
pct enter 100
ip -br addr
ip route
```

Confirme o IP e a interface. Os exemplos usam `eth0`.

### 1.3. Testar a atribuição do VIP

Primeiro, confirme no roteador e na tabela ARP que `192.0.2.15` está livre. Se `arping` estiver instalado:

```bash
arping -D -I eth0 -c 3 192.0.2.15
```

Depois de confirmar que está livre:

```bash
ip addr add 192.0.2.15/24 dev eth0
ip -4 addr show dev eth0
ip addr del 192.0.2.15/24 dev eth0
```

Se aparecer `Operation not permitted`, o LXC bloqueia a operação com as permissões atuais. Não transforme o container em privilegiado nem conceda permissões amplas sem avaliar a segurança. Pare e considere uma VM ou outra arquitetura para o nó principal.

Saia do container:

```bash
exit
```

## 🐧 Fase 2: Instalar Nginx no Rocky Linux 9

Entre no LXC:

```bash
pct enter 100
```

Atualize e instale:

```bash
dnf update -y
dnf install -y nginx curl wget nano iproute iputils
systemctl enable --now nginx
```

Confira:

```bash
nginx -v
nginx -t
systemctl status nginx --no-pager
```

### 2.1. Criar diretórios

```bash
mkdir -p /etc/nginx/sites-available
mkdir -p /etc/nginx/sites-enabled
mkdir -p /etc/nginx/proxy_params.d
mkdir -p /var/www/portfolio
mkdir -p /var/www/health
```

Confira a inclusão de `sites-enabled`:

```bash
grep -n "sites-enabled" /etc/nginx/nginx.conf
```

Se não existir, adicione dentro de `http {}`:

```nginx
include /etc/nginx/sites-enabled/*.conf;
```

Não duplique uma inclusão existente.

### 2.2. Criar endpoint de saúde

```bash
echo "nginx-ok" > /var/www/health/index.html
nano /etc/nginx/conf.d/health.conf
```

Conteúdo:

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

Teste:

```bash
nginx -t
systemctl reload nginx
curl -fsS http://127.0.0.1:8081/health
```

Resultado: `nginx-ok`.

### 2.3. Criar script de saúde

```bash
nano /usr/local/sbin/check-nginx.sh
```

Conteúdo:

```bash
#!/bin/bash

systemctl is-active --quiet nginx || exit 1
nginx -t >/dev/null 2>&1 || exit 1

curl -fsS --max-time 3 \
  http://127.0.0.1:8081/health \
  | grep -qx "nginx-ok" || exit 1

exit 0
```

Permissões e teste:

```bash
chmod 750 /usr/local/sbin/check-nginx.sh
chown root:root /usr/local/sbin/check-nginx.sh
/usr/local/sbin/check-nginx.sh
echo $?
```

Resultado esperado: `0`.

## 🔁 Fase 3: Instalar e configurar Keepalived no Rocky

Instale e faça backup:

```bash
dnf install -y keepalived
keepalived --version

cp /etc/keepalived/keepalived.conf \
  /etc/keepalived/keepalived.conf.backup
```

Edite:

```bash
nano /etc/keepalived/keepalived.conf
```

Configuração do nó principal:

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

O VRID deve ser igual nos dois nós e exclusivo na LAN. Ajuste IPs e interface.

Valide:

```bash
keepalived -t -f /etc/keepalived/keepalived.conf
```

Não inicie ainda.

## 🍓 Fase 4: Instalar Raspberry Pi OS Lite 64-bit

### 4.1. Gravar o sistema

Baixe o [Raspberry Pi Imager](https://www.raspberrypi.com/software/).

Selecione Raspberry Pi 3, Raspberry Pi OS Lite (64-bit) e o cartão microSD.

Configurações sugeridas:

| Item | Exemplo |
|---|---|
| Hostname | `nginxrp2` |
| Usuário | Usuário administrativo próprio |
| SSH | Habilitado |
| Rede | Ethernet recomendada |
| Timezone | `America/Sao_Paulo` |
| Teclado | Conforme o equipamento |

Conecte a Raspberry à mesma rede do LXC por Ethernet.

### 4.2. Primeiro acesso e atualização

```bash
ssh usuario@IP_DHCP_DA_RASPBERRY
```

Confira:

```bash
cat /etc/os-release
uname -m
dpkg --print-architecture
```

Esperado: `aarch64` e `arm64`.

Atualize:

```bash
sudo apt update
sudo apt full-upgrade -y
sudo reboot
```

Depois do reinício:

```bash
sudo hostnamectl set-hostname nginxrp2
sudo timedatectl set-timezone America/Sao_Paulo
```

### 4.3. Configurar IP fixo

Recomendação: crie uma reserva DHCP no roteador, associando o MAC Ethernet da Raspberry ao IP `192.0.2.14`.

Identifique a interface e o MAC:

```bash
ip -br link
ip -br addr
ip route
```

A interface Ethernet costuma ser `eth0`, mas confirme.

Depois da reserva DHCP, reinicie e confira:

```bash
sudo reboot
ip -br addr
ip route
```

Teste:

```bash
ping -c 4 192.0.2.1
ping -c 4 192.0.2.13
```

## 🌐 Fase 5: Instalar Nginx na Raspberry Pi OS

Instale:

```bash
sudo apt update
sudo apt install -y nginx curl wget nano iproute2 iputils-ping arping
sudo systemctl enable --now nginx
```

Confira:

```bash
nginx -v
sudo nginx -t
```

Crie os diretórios:

```bash
sudo mkdir -p /etc/nginx/sites-available
sudo mkdir -p /etc/nginx/sites-enabled
sudo mkdir -p /etc/nginx/proxy_params.d
sudo mkdir -p /var/www/portfolio
sudo mkdir -p /var/www/health
```

Confira se `sites-enabled` já está incluído em `/etc/nginx/nginx.conf`. Se necessário, adicione dentro de `http {}`:

```nginx
include /etc/nginx/sites-enabled/*.conf;
```

### 5.1. Criar endpoint de saúde

```bash
echo "nginx-ok" | sudo tee /var/www/health/index.html
sudo nano /etc/nginx/conf.d/health.conf
```

Conteúdo:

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

Teste:

```bash
sudo nginx -t
sudo systemctl reload nginx
curl -fsS http://127.0.0.1:8081/health
```

### 5.2. Criar script de saúde

```bash
sudo nano /usr/local/sbin/check-nginx.sh
```

Conteúdo:

```bash
#!/bin/bash

systemctl is-active --quiet nginx || exit 1
nginx -t >/dev/null 2>&1 || exit 1

curl -fsS --max-time 3 \
  http://127.0.0.1:8081/health \
  | grep -qx "nginx-ok" || exit 1

exit 0
```

Permissões e teste:

```bash
sudo chmod 750 /usr/local/sbin/check-nginx.sh
sudo chown root:root /usr/local/sbin/check-nginx.sh
sudo /usr/local/sbin/check-nginx.sh
echo $?
```

Resultado esperado: `0`.

### 5.3. Copiar os Virtual Hosts

No LXC, liste os arquivos:

```bash
find /etc/nginx/sites-available \
  /etc/nginx/proxy_params.d -maxdepth 2 -type f -print
```

Transfira os arquivos necessários. Exemplo:

```bash
scp /etc/nginx/sites-available/casaos.conf \
  usuario@192.0.2.14:/tmp/
```

Na Raspberry:

```bash
sudo cp /tmp/casaos.conf /etc/nginx/sites-available/
```

Copie também os arquivos de cabeçalhos e parâmetros de proxy usados pelo Virtual Host.

Habilite o site:

```bash
sudo ln -s /etc/nginx/sites-available/casaos.conf \
  /etc/nginx/sites-enabled/casaos.conf
```

Se o link já existir, não o crie novamente.

Teste:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Os dois Nginx devem ter Virtual Hosts equivalentes. O backend de exemplo do CasaOS permanece em `192.0.2.6:8080`.

Mantenha o arquivo local `health.conf` nos dois nós. Não o substitua ao copiar outros arquivos.

## 🔁 Fase 6: Configurar Keepalived na Raspberry

Instale e faça backup:

```bash
sudo apt install -y keepalived
keepalived --version

sudo cp /etc/keepalived/keepalived.conf \
  /etc/keepalived/keepalived.conf.backup
```

Edite:

```bash
sudo nano /etc/keepalived/keepalived.conf
```

Configuração do nó reserva:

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

Valide:

```bash
sudo keepalived -t -f /etc/keepalived/keepalived.conf
```

Não inicie ainda.

## 🛡️ Fase 7: Firewall opcional

O firewall é opcional. Se ativar, libere primeiro os acessos administrativos necessários.

### 7.1. LXC: usar o firewall do Proxmox

`firewall-cmd` faz parte do firewalld e pode não existir dentro do LXC. Neste projeto, a opção recomendada é controlar o tráfego pelo firewall do Proxmox, sem instalar outro firewall dentro do container.

No host Proxmox:

```bash
pct config 100 | grep -E 'net0|firewall'
pve-firewall status
```

No painel, abra **CT-EXAMPLE → Firewall** e revise as regras existentes.

Se usar uma política de entrada restritiva, crie regras adequadas à sua rede. Exemplos:

| Direção | Protocolo | Origem | Finalidade |
|---|---|---|---|
| IN | TCP 22 | Rede administrativa | SSH, se utilizado |
| IN | TCP 80 | Rede necessária | HTTP Nginx |
| IN | TCP 443 | Rede necessária | HTTPS Nginx |
| IN | IP 112 | Raspberry `192.0.2.14` | VRRP unicast |

VRRP é IP protocol 112. Não use TCP/112 nem UDP/112. A interface do Proxmox pode mostrar `112` ou `vrrp`, conforme a versão.

Não desative o firewall inteiro para testar. Não instale firewalld apenas para usar `firewall-cmd`.

### 7.2. Raspberry: instalar UFW

Confira:

```bash
sudo ufw status verbose
```

Instale:

```bash
sudo apt update
sudo apt install -y ufw
```

Defina políticas:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Antes de ativar, permita SSH da rede administrativa:

```bash
sudo ufw allow from 192.0.2.0/24 to any port 22 proto tcp
```

Se a administração vier de outra rede, permita a origem correta antes de ativar.

Permita HTTP e HTTPS da LAN, se necessários:

```bash
sudo ufw allow from 192.0.2.0/24 to any port 80 proto tcp
sudo ufw allow from 192.0.2.0/24 to any port 443 proto tcp
```

#### Permitir VRRP (IP protocol 112)

Faça backup:

```bash
sudo cp /etc/ufw/before.rules \
  /etc/ufw/before.rules.backup
```

Edite:

```bash
sudo nano /etc/ufw/before.rules
```

Dentro da seção `*filter`, localize:

```text
:ufw-before-input - [0:0]
```

Adicione logo abaixo:

```text
-A ufw-before-input -s 192.0.2.13 -p 112 -j ACCEPT
```

A regra permite anúncios VRRP recebidos do LXC. Mantenha-a dentro da seção `*filter`. Não duplique a regra.

A saída já é permitida pela política padrão deste exemplo.

Ative e confira:

```bash
sudo ufw enable
sudo ufw status numbered
sudo grep -n '192.0.2.13.*112' /etc/ufw/before.rules
```

Para desativar:

```bash
sudo ufw disable
```

> Se o UFW já tiver regras personalizadas, revise-as antes. Não use `ufw reset` sem backup.

## ☁️ Fase 8: Instalar cloudflared na Raspberry Pi OS Lite

O Tunnel já existe e está conectado pelo LXC. A Raspberry será uma segunda réplica do **mesmo Tunnel**. Não crie outro Tunnel.

### 8.1. Confirmar arquitetura

```bash
uname -m
dpkg --print-architecture
```

Esperado:

```text
aarch64
arm64
```

### 8.2. Instalar dependências

```bash
sudo apt update
sudo apt install -y curl ca-certificates
```

### 8.3. Adicionar repositório oficial

```bash
sudo mkdir -p --mode=0755 /usr/share/keyrings

curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg \
  | sudo tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null

echo "deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared any main" \
  | sudo tee /etc/apt/sources.list.d/cloudflared.list

sudo apt update
sudo apt install -y cloudflared
```

Confira:

```bash
cloudflared --version
command -v cloudflared
```

### 8.4. Obter o token do Tunnel existente

No Cloudflare Dashboard:

1. Abra **Networks → Tunnels**.
2. Selecione o Tunnel existente.
3. Abra **Overview**.
4. Clique em **Add a replica**.
5. Escolha Linux e ARM64, se disponível.
6. Copie o comando apresentado.

O token é secreto. Não o publique no GitHub, em prints ou mensagens.

- **Tunnel ID:** identifica o Tunnel.
- **Tunnel Token:** autentica o conector.

Use o token do Tunnel existente.

### 8.5. Instalar o serviço com o mesmo token

O comando padrão para instalar um Tunnel gerenciado remotamente no Linux é:

```bash
sudo cloudflared service install SEU_TOKEN
```

Para evitar gravar o token diretamente no histórico do shell:

```bash
read -rsp "Cole o token do Tunnel: " CF_TOKEN
echo
sudo cloudflared service install "$CF_TOKEN"
unset CF_TOKEN
```

Se a página **Add a replica** mostrar um comando específico, siga o comando apresentado no painel.

Não instale o serviço novamente se ele já estiver instalado e conectado.

### 8.6. Habilitar e verificar

```bash
sudo systemctl enable cloudflared
sudo systemctl restart cloudflared
sudo systemctl status cloudflared --no-pager
```

Logs:

```bash
sudo journalctl -u cloudflared -n 50 --no-pager
```

Logs em tempo real:

```bash
sudo journalctl -u cloudflared -f
```

Se houver erro:

```bash
sudo systemctl cat cloudflared
sudo journalctl -u cloudflared -n 100 --no-pager
```

Não crie outra unidade systemd antes de entender o erro.

### 8.7. Confirmar a segunda réplica

No Cloudflare Dashboard, abra:

**Tunnels → Tunnel existente → Overview → Replicas**

Resultado esperado:

| Conector | Hostname | IP privado |
|---|---|---|
| 1 | `nginxrp1` | `192.0.2.13` |
| 2 | `nginxrp2` | `192.0.2.14` |

O IP privado identifica a máquina do conector. Não é o destino da aplicação.

## 🌍 Fase 9: Configurar a rota Cloudflare para o VIP

Depois de validar o VIP localmente:

1. Abra **Tunnels → Tunnel existente → Routes**.
2. Edite a rota publicada da aplicação.
3. Configure o destino:

```text
http://192.0.2.15:80
```

Não use `.13` ou `.14` como destino da aplicação. Não crie duas rotas para o mesmo hostname. As réplicas compartilham as rotas do mesmo Tunnel.

Fluxo:

```text
Navegador
   |
Cloudflare
   |
Um conector do Tunnel
   |
VIP 192.0.2.15:80
   |
Nginx ativo (LXC ou Raspberry)
   |
Aplicação interna
```

Os dois conectores precisam alcançar o VIP. A Cloudflare pode usar qualquer conector conectado. Keepalived controla qual Nginx possui o VIP.

## 🚀 Fase 10: Iniciar Keepalived e testar HA

### 10.1. Revisar antes de iniciar

Confirme:

- VIP livre.
- VRID exclusivo.
- IPs e interfaces corretos.
- Os dois scripts de saúde retornam `0`.
- Os dois arquivos Keepalived passam no teste.
- Firewall permite IP protocol 112, se estiver ativo.
- O LXC passou no teste de atribuição do VIP.

No LXC:

```bash
keepalived -t -f /etc/keepalived/keepalived.conf
/usr/local/sbin/check-nginx.sh
```

Na Raspberry:

```bash
sudo keepalived -t -f /etc/keepalived/keepalived.conf
sudo /usr/local/sbin/check-nginx.sh
```

### 10.2. Iniciar primeiro na Raspberry

```bash
sudo systemctl enable keepalived
sudo systemctl start keepalived
sudo systemctl status keepalived --no-pager
```

### 10.3. Iniciar no LXC

```bash
systemctl enable keepalived
systemctl start keepalived
systemctl status keepalived --no-pager
```

### 10.4. Conferir o VIP

No LXC:

```bash
ip -4 addr show dev eth0
```

Na Raspberry:

```bash
ip -4 addr show dev eth0
```

Em operação normal, o LXC deve ter o VIP `192.0.2.15`. A Raspberry deve manter somente seu IP físico.

Teste o serviço pelo VIP:

```bash
curl -I -H "Host: casaos.example.com" \
  http://192.0.2.15/
```

O endpoint de saúde escuta somente em `127.0.0.1:8081`. Teste localmente em cada nó:

```bash
curl http://127.0.0.1:8081/health
```

Não teste essa rota pelo VIP.

### 10.5. Testar failover

**Teste A — parar Keepalived no LXC:**

```bash
systemctl stop keepalived
```

Na Raspberry, confira se o VIP foi assumido:

```bash
ip -4 addr show dev eth0
```

Teste o serviço pelo VIP. Depois, restaure:

```bash
systemctl start keepalived
```

**Teste B — parar Nginx no LXC:**

```bash
systemctl stop nginx
```

Aguarde a verificação do script e confira se a Raspberry assumiu o VIP. Depois:

```bash
systemctl start nginx
```

**Teste C — parar o container:**

Faça este teste somente depois dos anteriores. A Raspberry deve assumir o VIP se a rede continuar disponível.

Acompanhe os logs:

```bash
journalctl -u keepalived -f
```

Na Raspberry:

```bash
sudo journalctl -u keepalived -f
```

## 🌐 Fase 11: DuckDNS como contingência opcional

DuckDNS aponta para o IP público do roteador, não para os IPs físicos dos servidores nem para o VIP.

Se usar acesso direto pelo DuckDNS, configure no roteador:

| Protocolo | Porta externa | Destino interno |
|---|---:|---|
| TCP | 80 | `192.0.2.15:80` |
| TCP | 443 | `192.0.2.15:443` |

Não direcione as portas para apenas um nó.

Para HTTPS direto, os dois Nginx precisam apresentar um certificado confiável para o hostname. Let's Encrypt com validação DNS-01 é uma opção. Um certificado Cloudflare Origin CA não é confiável diretamente pelos navegadores fora da Cloudflare.

O acesso direto depende de o provedor permitir conexões de entrada. Com CGNAT, o redirecionamento pode não funcionar.

## 🧪 Fase 12: Testes e diagnóstico

### 12.1. Verificar Nginx

Rocky:

```bash
systemctl status nginx --no-pager
nginx -t
```

Raspberry:

```bash
sudo systemctl status nginx --no-pager
sudo nginx -t
```

### 12.2. Verificar Keepalived

Rocky:

```bash
systemctl status keepalived --no-pager
journalctl -u keepalived -n 100 --no-pager
```

Raspberry:

```bash
sudo systemctl status keepalived --no-pager
sudo journalctl -u keepalived -n 100 --no-pager
```

### 12.3. Verificar cloudflared

Nos dois nós:

```bash
systemctl status cloudflared --no-pager
```

Na Raspberry, use `sudo`.

### 12.4. Erros comuns

| Erro | Causa possível |
|---|---|
| `Operation not permitted` ao adicionar VIP | Restrição de permissões do LXC |
| VIP não muda de nó | VRRP bloqueado, peer incorreto ou script com falha |
| Os dois nós têm VIP | Anúncios VRRP não chegam ou VRID/configuração incorretos |
| Tunnel conectado, aplicação fora do ar | Conector não alcança VIP ou Nginx/backend |
| Réplica não aparece | Token incorreto, serviço parado ou problema de rede |
| Cloudflare `502` | Serviço de origem não pode ser alcançado |
| SSH perdido após UFW | Regra SSH ausente ou origem administrativa incorreta |
| `firewall-cmd: command not found` no LXC | firewalld não está instalado; use o firewall do Proxmox |

## 📌 Fase 13: Operação e manutenção

- Mantenha Rocky Linux e Raspberry Pi OS atualizados.
- Faça backup dos arquivos Nginx e Keepalived.
- Mantenha os mesmos Virtual Hosts nos dois nós.
- Proteja o Tunnel Token.
- Não publique IPs, hostnames, tokens ou certificados reais.
- Verifique os dois conectores regularmente.
- Teste o failover após mudanças importantes.
- Mantenha aplicações externas, como Grafana e Zabbix, em seus destinos próprios.
- Lembre-se: HA do proxy não replica os serviços backend.
- O firewall do Proxmox e o UFW da Raspberry são controles separados.

## 📚 Referências oficiais

- [Proxmox VE documentation](https://pve.proxmox.com/pve-docs/)
- [Keepalived documentation](https://www.keepalived.org/manpage.html)
- [Raspberry Pi OS downloads](https://www.raspberrypi.com/software/operating-systems/)
- [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
- [Cloudflare Tunnel documentation](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
- [Cloudflare cloudflared downloads](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/)
- [Cloudflare Linux packages](https://pkg.cloudflare.com/)
- [UFW guide](https://help.ubuntu.com/community/UFW)

---

###### ℹ️ Parte do projeto Dr. Hardware Autonet - Licenciado sob a licença MIT.
