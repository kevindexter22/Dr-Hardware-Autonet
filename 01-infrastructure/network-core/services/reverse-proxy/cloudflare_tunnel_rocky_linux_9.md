<h6 align="right">Read this page in <a href="https://github.com/kevindexter22/Dr-Hardware-Autonet/blob/main/01-infrastructure/network-core/services/reverse-proxy/cloudflare_tunnel_rocky_linux_9.en.md" target="_blank" rel="noopener noreferrer">🇬🇧 English</a></h6>

# Cloudflare: Migração de DNS, Tunnel e `cloudflared` no Rocky Linux 9

![Status](https://img.shields.io/badge/Status-OPERACIONAL-green)

## 📋 Descrição

Este procedimento documenta a migração do DNS de
`seudominio.com` para a Cloudflare, a criação de um Cloudflare
Tunnel e a instalação do `cloudflared` em um container LXC Rocky Linux 9
no Proxmox VE.

Objetivo: publicar aplicações internas pela Cloudflare e encaminhar as
requisições ao Nginx Reverse Proxy, sem abrir portas de entrada no
roteador.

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
Aplicações internas
```

O Cloudflare Access não é utilizado. Cada aplicação mantém sua própria
autenticação.

> **Privacidade:** este arquivo usa nomes, endereços IP e identificadores de exemplo. Substitua os valores de exemplo apenas na sua cópia privada. Nunca publique tokens, credenciais, IPs reais, hostnames internos ou detalhes que identifiquem sua infraestrutura.

> Os endereços IP usados neste documento são reservados para documentação (TEST-NET) e não representam servidores reais.

## 🧾 1. Informações do ambiente

  Item                  Valor
  --------------------- ----------------------------------
  Domínio               `seudominio.com`
  Registradora          registrador de domínio
  DNS autoritativo      Cloudflare
  Plano                 Free
  Tunnel                `meu-tunnel`
  Servidor do Tunnel    Proxmox LXC CT-EXEMPLO
  Sistema               Rocky Linux 9.4
  IP do container       `192.0.2.13`
  Reverse Proxy         Nginx
  Hostname de exemplo   `casaos.seudominio.com`
  Destino CasaOS        `192.0.2.6:8080`

> `192.0.2.13` é o IP privado do Nginx. O IP público pertence ao
> roteador/ISP e não deve ser configurado como IP do container.

## 🌐 Fase 1: Migração do DNS para a Cloudflare

O domínio permanece registrado na registrador de domínio. Apenas o DNS autoritativo
passa a ser gerenciado pela Cloudflare.

### 1.1. Adicionar o domínio

1.  Acesse [Cloudflare Dashboard](https://dash.cloudflare.com/).
2.  Selecione **Onboard a domain** ou **Add a site**.
3.  Informe `seudominio.com`.
4.  Selecione o plano **Free**.
5.  Solicite a leitura/importação dos registros DNS existentes.

### 1.2. Revisar os registros DNS

Antes de trocar os nameservers, confira os registros. A importação
automática pode não encontrar todos eles.

Registros conhecidos deste ambiente:

  Tipo    Nome        Conteúdo                    Proxy inicial
  ------- ----------- --------------------------- ---------------
  A       `@`         `203.0.113.10`                DNS Only
  CNAME   `www`       `seudominio.com`   DNS Only
  A       `grafana`   `198.51.100.20`            DNS Only
  A       `zabbix`    `198.51.100.20`            DNS Only

O IP `203.0.113.10` é um destino antigo. Mantenha-o somente enquanto ainda
for necessário. Não o substitua antes de preparar e testar o destino
definitivo do domínio raiz.

Grafana e Zabbix permanecem na Oracle Cloud, em outra rede. Seus
registros não devem ser migrados para o Tunnel do Proxmox.

**E-mail:** antes de trocar nameservers, revise MX, SPF, DKIM, DMARC e
outros registros de e-mail, se existirem. Neste ambiente, não havia
serviço de e-mail configurado no momento desta documentação. Não crie
registros de e-mail sem definir o provedor.

### 1.3. Conferir DNSSEC

Se DNSSEC estiver ativo no registrador, desative-o antes da troca de
nameservers. Depois que a zona estiver ativa na Cloudflare, o DNSSEC
poderá ser configurado novamente seguindo as instruções da Cloudflare.

### 1.4. Trocar os nameservers na registrador de domínio

1.  Acesse a conta registrador de domínio.
2.  Abra o gerenciamento de `seudominio.com`.
3.  Localize a opção de nameservers.
4.  Remova os nameservers antigos da registrador de domínio.
5.  Informe exatamente os dois nameservers atribuídos pela Cloudflare.

Nameservers conhecidos deste domínio:

``` text
xxxx.ns.cloudflare.com
yyyy.ns.cloudflare.com
```

Use sempre os nameservers exibidos na página **Overview** da sua própria
zona Cloudflare.

### 1.5. Confirmar a ativação

No Cloudflare Dashboard, abra **Overview** e aguarde o status
**Active**.

Windows:

``` powershell
nslookup -type=ns seudominio.com 1.1.1.1
```

Linux:

``` bash
dig NS seudominio.com
```

A resposta deve mostrar os nameservers atribuídos pela Cloudflare.

## ☁️ Fase 2: Criar o Cloudflare Tunnel

1.  Acesse [Cloudflare Dashboard](https://dash.cloudflare.com/).
2.  Abra **Networking → Tunnels**.
3.  Selecione **Create Tunnel**.
4.  Escolha **Cloudflared**.
5.  Informe o nome:

``` text
meu-tunnel
```

6.  Crie o Tunnel.

Um único Tunnel pode publicar vários hostnames para diferentes serviços.

### 2.1. Obter o token

Na tela de instalação, selecione uma opção Linux para visualizar as
instruções. A seleção serve para mostrar comandos; ela não muda o
sistema operacional do servidor.

Localize o comando com este formato:

``` bash
cloudflared service install <TUNNEL_TOKEN>
```

Copie o token com segurança.

-   **Tunnel ID:** identificador único do Tunnel.
-   **Tunnel Token:** credencial secreta usada pelo conector para
    autenticar.

Não publique o token em repositórios, prints, mensagens ou arquivos
README. Se ele for exposto, faça a rotação da credencial no painel
Cloudflare.

## 🐧 Fase 3: Instalar `cloudflared` no Rocky Linux 9

Execute os comandos dentro do container LXC CT-EXEMPLO como `root`.

### 3.1. Atualizar o sistema e instalar dependências

``` bash
dnf update -y
dnf install -y curl ca-certificates
```

### 3.2. Adicionar o repositório RPM oficial da Cloudflare

``` bash
curl -fsSL https://pkg.cloudflare.com/cloudflared.repo \
  -o /etc/yum.repos.d/cloudflared.repo
```

Atualize os metadados:

``` bash
dnf makecache
```

Instale:

``` bash
dnf install -y cloudflared
```

Confira a versão:

``` bash
cloudflared --version
```

> O repositório `cloudflared.repo` é o repositório RPM publicado pela
> Cloudflare para distribuições da família RHEL. Não execute comandos
> `apt` ou instruções Debian no Rocky Linux.

## 🔐 Fase 4: Conectar o Rocky Linux ao Tunnel

Execute no CT-EXEMPLO. Substitua o marcador pelo token obtido no painel:

``` bash
cloudflared service install <TUNNEL_TOKEN>
```

O comando instala o serviço systemd e configura o conector.

Habilite e inicie o serviço, se necessário:

``` bash
systemctl enable --now cloudflared
```

Consulte o estado:

``` bash
systemctl status cloudflared --no-pager
```

Consulte os logs:

``` bash
journalctl -u cloudflared -n 50 --no-pager
```

No painel Cloudflare, abra **Networking → Tunnels** e confirme que
`meu-tunnel` aparece como **Healthy**.

> Healthy confirma a conexão do conector com a Cloudflare. Não garante,
> sozinho, que cada aplicação de destino esteja respondendo.

### 4.1. Segurança do token

O token é uma credencial secreta. Não o coloque em scripts
compartilhados ou neste README.

Se o serviço já estiver instalado e conectado, não execute novamente
`cloudflared service install` sem necessidade. Utilize o Tunnel
existente para novas aplicações em vez de instalar um serviço para cada
aplicação.

## 🔀 Fase 5: Publicar uma aplicação pelo Tunnel

Exemplo: publicar o CasaOS pelo Nginx Reverse Proxy.

### 5.1. Preparar o destino no Nginx

O Nginx deve possuir um Virtual Host para:

``` text
casaos.seudominio.com
```

O Nginx encaminha para o CasaOS:

``` text
http://192.0.2.6:8080
```

O Nginx escuta na rede interna em `192.0.2.13:80`.

### 5.2. Criar a rota publicada

No Cloudflare Dashboard:

1.  Acesse **Networking → Tunnels**.
2.  Abra `meu-tunnel`.
3.  Entre em **Routes**.
4.  Selecione **Add route → Published application**.
5.  Preencha:

  Campo          Valor
  -------------- ---------------------------
  Subdomain      `casaos`
  Domain         `seudominio.com`
  Path           Vazio
  Service Type   HTTP
  Service URL    `http://192.0.2.13:80`

6.  Salve a rota.

A rota direciona o hostname público ao Nginx. O Nginx seleciona o
Virtual Host pelo nome do domínio e encaminha a requisição ao CasaOS.

A Cloudflare cria o registro DNS do Tunnel para o hostname publicado.
Não crie um registro A adicional para o mesmo hostname. Se já existir um
registro conflitante, revise-o antes de salvar a rota.

### 5.3. Fluxo completo

``` text
Navegador
   |
https://casaos.seudominio.com
   |
Cloudflare DNS / Proxy
   |
Cloudflare Tunnel
   |
cloudflared no CT-EXEMPLO
   |
Nginx 192.0.2.13:80
   |
CasaOS 192.0.2.6:8080
```

### 5.4. Publicar outras aplicações

Adicione novas rotas ao mesmo Tunnel, uma para cada hostname. Antes de
criar a rota, prepare e teste o Virtual Host correspondente no Nginx.

Não crie um Tunnel separado para cada aplicação sem uma necessidade
específica.

## 🛡️ Fase 6: Proxy Cloudflare e proteção dos domínios

### 6.1. Status do proxy

Na página **DNS → Records**:

-   **Proxied (nuvem laranja):** tráfego HTTP/HTTPS passa pela rede
    Cloudflare.
-   **DNS Only (nuvem cinza):** a Cloudflare responde DNS, mas não atua
    como proxy HTTP/HTTPS para aquele registro.

Registros de Tunnel publicados pelo painel devem aparecer associados ao
Tunnel e com proxy ativo.

### 6.2. Registros deste ambiente

  Registro    Destino                         Configuração
  ----------- ------------------------------- ---------------------------------------
  `casaos`    Tunnel `meu-tunnel`     Proxied
  `grafana`   Oracle Cloud `198.51.100.20`   DNS Only, manter
  `zabbix`    Oracle Cloud `198.51.100.20`   DNS Only, manter
  `@`         `203.0.113.10`                    DNS Only, manter até migração do site
  `www`       Domínio raiz                    DNS Only, manter até migração do site

Grafana e Zabbix permanecem na Oracle Cloud, em outra rede. Eles não
fazem parte do Tunnel do Proxmox.

### 6.3. Benefícios do proxy

Quando um registro web está Proxied, a Cloudflare pode fornecer:

-   proteção DDoS da rede Cloudflare;
-   proxy reverso e ocultação do IP de origem nas respostas DNS;
-   regras WAF disponíveis no plano;
-   opções de cache e otimização.

O proxy não substitui autenticação, atualizações, firewall ou segurança
do servidor de origem. Um IP de origem conhecido ainda pode ser acessado
diretamente se o firewall permitir.

## 🔒 Fase 7: Access, SSL/TLS e portas

### Cloudflare Access

Este projeto **não utiliza Cloudflare Access**. Não crie aplicações
Self-hosted ou políticas One-Time PIN para os serviços.

Cada aplicação deve utilizar sua própria autenticação.

### SSL/TLS

O acesso público às aplicações deve utilizar HTTPS:

``` text
https://casaos.seudominio.com
```

Neste procedimento, o Tunnel encaminha HTTP ao Nginx pela rede privada:

``` text
http://192.0.2.13:80
```

Se uma origem passar a exigir HTTPS, revise o protocolo, o certificado e
as opções de validação antes de alterar a rota.

Não altere o modo SSL/TLS global da zona sem revisar todos os serviços e
registros existentes.

### Portas do roteador

O Cloudflare Tunnel estabelece conexões de saída do servidor para a
Cloudflare. Não é necessário abrir portas de entrada HTTP/HTTPS no
roteador para publicar aplicações por esse Tunnel.

Permita a saída do conector para a rede Cloudflare, incluindo a porta
`7844`, conforme o protocolo utilizado.

## 🧪 Fase 8: Testes e diagnóstico

### 8.1. Verificar o serviço

No Rocky Linux:

``` bash
systemctl is-active cloudflared
systemctl status cloudflared --no-pager
```

### 8.2. Verificar logs

``` bash
journalctl -u cloudflared -n 100 --no-pager
```

### 8.3. Testar o destino interno

Para o CasaOS:

``` bash
curl -I http://192.0.2.6:8080/
```

### 8.4. Testar o Nginx

``` bash
curl -sS -D - -o /dev/null \
  -H "Host: casaos.seudominio.com" \
  http://192.0.2.13/
```

### 8.5. Testar o domínio público

``` bash
curl -sS -D - -o /dev/null \
  https://casaos.seudominio.com/
```

HTTP 200 significa que o endpoint respondeu. Também confirme que o
conteúdo pertence à aplicação esperada. Um Tunnel Healthy não garante
que a origem esteja correta.

### 8.6. Erros comuns

  -----------------------------------------------------------------------
  Erro                                Possível causa
  ----------------------------------- -----------------------------------
  `1016`                              DNS do hostname aponta para Tunnel
                                      inexistente ou incorreto

  `502`                               Tunnel conectado, mas não alcança o
                                      serviço de origem

  Página padrão do Nginx              Virtual Host não corresponde ao
                                      hostname ou não está carregado

  `404`                               Rota ou caminho não encontrado

  Tela de Access                      Existe uma aplicação/política
                                      Cloudflare Access protegendo o
                                      hostname

  Timeout                             Serviço de origem, firewall ou rota
                                      de rede não responde
  -----------------------------------------------------------------------

## 📌 Fase 9: Operação e manutenção

-   Mantenha Rocky Linux atualizado.
-   Mantenha o serviço `cloudflared` habilitado no systemd.
-   Nunca compartilhe o Tunnel Token.
-   Faça backup da configuração do Nginx e dos dados necessários.
-   Adicione novas aplicações ao Tunnel existente quando apropriado.
-   Revise os registros DNS antes de mudar o status do proxy.
-   Não altere os registros de Grafana e Zabbix enquanto permanecerem na
    Oracle Cloud e fora do Tunnel do Proxmox.

## 📚 Referências oficiais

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

###### ℹ️ Parte do projeto Dr. Hardware Autonet - Licenciado sob a licença MIT.
