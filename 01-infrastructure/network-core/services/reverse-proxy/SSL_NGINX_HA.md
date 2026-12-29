<h6 align="right">Read this page in <a href="https://github.com/kevindexter22/Dr-Hardware-Autonet/blob/main/01-infrastructure/network-core/services/reverse-proxy/SSL_NGINX_HA.en.md" target="_blank" rel="noopener noreferrer">🇬🇧 English</a></h6>

# Nginx HA: SSL/TLS, Let's Encrypt e sincronização de certificados

![Status](https://img.shields.io/badge/Status-OPERACIONAL-green) ![Rocky
Linux](https://img.shields.io/badge/Rocky_Linux-9-red) ![Raspberry Pi
OS](https://img.shields.io/badge/Raspberry_Pi_OS-Lite_64--bit-green)
![Let's Encrypt](https://img.shields.io/badge/Let's_Encrypt-ACME-orange)
![DNS-01](https://img.shields.io/badge/Validation-DNS--01-blue)

## 📋 Descrição

Este documento descreve a configuração SSL/TLS com Let's Encrypt e
`acme.sh`, usando validação DNS-01 pelo DuckDNS, e a sincronização
controlada entre dois servidores Nginx.

-   **Nó principal:** Rocky Linux 9 em um container LXC no Proxmox VE.
-   **Nó secundário:** Raspberry Pi OS Lite 64-bit.
-   **ACME:** `acme.sh` no nó principal.
-   **Validação:** DNS-01 com DuckDNS e CNAME de validação.
-   **Certificado:** EC-384, domínio principal e wildcard.
-   **Sincronização:** SSH e rsync, iniciada pelo nó principal.
-   **Aplicação remota:** script com sudo limitado no Raspberry Pi.
-   **Reconciliação:** comparação SHA-256 a cada 15 minutos.
-   **Proteção:** backup, validação Nginx, rollback e `flock`.

O Rocky Linux é a fonte oficial dos certificados e dos quatro arquivos
Nginx compartilhados. O Raspberry Pi recebe os arquivos e aplica as
alterações depois de validar o certificado, a chave privada e a
configuração Nginx.

> **Privacidade:** este README usa valores genéricos. Antes de publicar
> no GitHub, substitua `SEU_DOMINIO`, `IP_ROCKY` e `IP_RASPBERRY` pelos
> valores apropriados apenas na sua cópia privada. Nunca publique tokens
> DuckDNS, senhas, chaves privadas, arquivos de credenciais, IPs reais
> ou hostnames internos.

## 🗺️ Visão geral

``` text
                  Let's Encrypt
                       |
                  ACME / DNS-01
                       |
                  DuckDNS API
                       |
             acme.sh no Rocky Linux
                       |
          Certificado e chave EC-384
                       |
              /etc/ssl/drhardwarenetwork
                       |
             sync-nginx-ha.sh
                       |
                SSH + rsync
                       |
              Raspberry Pi OS
                       |
        apply-nginx-ha-sync.sh (sudo)
                       |
       Backup -> validação -> instalação
                       |
                 nginx -t
                       |
                 reload Nginx

      Reconciliação a cada 15 minutos
       Rocky compara seis hashes SHA-256
          | iguais             | diferentes
          |                    |
        termina        executa sincronização
```

## 🧾 1. Informações do ambiente

  Item                        Configuração
  --------------------------- ------------------------------
  Virtualização               Proxmox VE
  Nó principal                `nginxrp1`
  Sistema principal           Rocky Linux 9
  Container                   LXC 100
  Nó secundário               `nginxrp2`
  Sistema secundário          Raspberry Pi OS Lite 64-bit
  Usuário de sincronização    `certsync`
  Porta SSH do Raspberry      `10022`
  Domínio                     `SEU_DOMINIO`
  Validação ACME              DNS-01 / DuckDNS
  Tipo de chave               EC-384
  Certificado                 Domínio principal + wildcard
  Diretório de certificados   `/etc/ssl/drhardwarenetwork`
  Staging remoto              `/var/lib/nginx-ha-sync`
  Backups remotos             `/var/backups/nginx-ha-sync`

### 1.1. Arquivos do certificado

Nos dois nós:

``` text
/etc/ssl/drhardwarenetwork/
├── fullchain.pem
└── privkey.pem
```

Permissões esperadas:

  Caminho                             Proprietário     Permissão
  ----------------------------------- -------------- -----------
  `/etc/ssl/drhardwarenetwork`        `root:root`          `700`
  `fullchain.pem`                     `root:root`          `644`
  `privkey.pem`                       `root:root`          `600`
  `/root/.acme-secrets/duckdns.env`   `root:root`          `600`

A chave privada nunca deve ser publicada ou enviada para um repositório.

## ⚠️ 2. Requisitos e cuidados

1.  O Rocky Linux deve acessar a API DuckDNS e os serviços ACME pela
    Internet.
2.  O Raspberry Pi deve aceitar SSH do Rocky na porta configurada.
3.  O usuário `certsync` deve usar autenticação SSH por chave pública.
4.  A chave privada de automação no Rocky deve funcionar sem interação,
    pois o cron não pode pedir uma senha.
5.  O sudo do usuário `certsync` deve permitir somente os scripts
    necessários.
6.  O token DuckDNS deve ficar em arquivo protegido, fora do
    repositório.
7.  O certificado e a chave privada devem corresponder.
8.  A sincronização não deve copiar `/etc/nginx` inteiro nem
    sobrescrever `sites-enabled`.
9.  Os arquivos locais exclusivos do Raspberry devem ser preservados.
10. O relógio e o fuso horário dos servidores devem estar corretos.

## 🔐 Fase 1: Configurar DNS-01 com DuckDNS

A validação DNS-01 confirma o controle do domínio por meio de um
registro DNS. Ela não precisa de uma porta HTTP aberta para a validação
do certificado.

### 1.1. Criar o CNAME de validação

No provedor DNS do domínio, crie o CNAME de validação:

  --------------------------------------------------------------------------------------------------------
  Tipo                    Nome                            Destino
  ----------------------- ------------------------------- ------------------------------------------------
  CNAME                   `_acme-challenge.SEU_DOMINIO`   `_acme-challenge.SEU_NOME_DUCKDNS.duckdns.org`

  --------------------------------------------------------------------------------------------------------

Use o nome DuckDNS configurado para a validação. Confirme a propagação
DNS antes de emitir o certificado.

### 1.2. Criar o arquivo de credenciais DuckDNS

No Rocky Linux:

``` bash
install -d -o root -g root -m 700 /root/.acme-secrets
nano /root/.acme-secrets/duckdns.env
```

Conteúdo:

``` bash
DuckDNS_Token='COLOQUE_O_TOKEN_DUCKDNS_AQUI'
```

Proteja o arquivo:

``` bash
chown root:root /root/.acme-secrets/duckdns.env
chmod 600 /root/.acme-secrets/duckdns.env
```

Não inclua esse arquivo no Git.

Carregue as credenciais no ambiente antes de executar comandos ACME:

``` bash
set -a
source /root/.acme-secrets/duckdns.env
set +a
```

## 🪪 Fase 2: Instalar e emitir o certificado com acme.sh

### 2.1. Verificar o acme.sh

O caminho usado neste projeto é:

``` bash
/root/.acme.sh/acme.sh
```

Confira:

``` bash
/root/.acme.sh/acme.sh --version
```

Se o `acme.sh` ainda não estiver instalado, siga a documentação oficial
do projeto antes de continuar.

### 2.2. Emitir o certificado

O certificado usado neste projeto tem chave EC-384 e inclui o domínio
principal e o wildcard.

Exemplo de comando, depois de carregar o token:

``` bash
/root/.acme.sh/acme.sh --issue \
  --dns dns_duckdns \
  --keylength ec-384 \
  -d SEU_DOMINIO \
  -d '*.SEU_DOMINIO'
```

Ajuste o domínio e confirme o nome do plugin DNS usado pela versão
instalada do `acme.sh`.

> A emissão inicial já foi realizada neste ambiente. Não execute
> `--force` em uma renovação normal. Use `--force` somente quando houver
> uma razão clara para emitir novamente.

### 2.3. Conferir o certificado

``` bash
/root/.acme.sh/acme.sh --list

openssl x509 \
  -in /etc/ssl/drhardwarenetwork/fullchain.pem \
  -noout -subject -issuer -dates -ext subjectAltName
```

Confirme o domínio principal, o wildcard e as datas de validade.

## 📁 Fase 3: Instalar o certificado nos caminhos usados pelo Nginx

O certificado e a chave privada são instalados em:

``` text
/etc/ssl/drhardwarenetwork/fullchain.pem
/etc/ssl/drhardwarenetwork/privkey.pem
```

O `acme.sh` usa `--ecc`, pois a chave é EC-384.

Exemplo:

``` bash
/root/.acme.sh/acme.sh --install-cert \
  --ecc \
  -d SEU_DOMINIO \
  --key-file /etc/ssl/drhardwarenetwork/privkey.pem \
  --fullchain-file /etc/ssl/drhardwarenetwork/fullchain.pem \
  --reloadcmd "/usr/local/sbin/sync-nginx-ha.sh"
```

O comando registra os caminhos de instalação e a sincronização a
executar após uma renovação bem-sucedida.

Confira as configurações salvas:

``` bash
grep -nE 'Le_DeployHook|Le_ReloadCmd|Le_RealFullChainPath|Le_RealKeyPath' \
  /root/.acme.sh/SEU_DOMINIO_ecc/SEU_DOMINIO.conf
```

O `acme.sh` pode guardar o comando de reload em formato codificado. Isso
é normal.

## 🔑 Fase 4: Configurar SSH entre os nós

A sincronização é iniciada pelo Rocky e acessa o Raspberry como
`certsync`.

### 4.1. Criar uma chave de automação no Rocky

A chave usada pelo cron deve permitir autenticação sem interação.

Exemplo:

``` bash
ssh-keygen -t ed25519 \
  -f /root/.ssh/id_ed25519_nginx_ha_auto \
  -N ''
```

Proteja a chave:

``` bash
chmod 700 /root/.ssh
chmod 600 /root/.ssh/id_ed25519_nginx_ha_auto
chmod 644 /root/.ssh/id_ed25519_nginx_ha_auto.pub
```

Instale a chave pública no `authorized_keys` do usuário `certsync` no
Raspberry.

No Raspberry:

``` bash
install -d -o certsync -g certsync -m 700 /home/certsync/.ssh
chown certsync:certsync /home/certsync/.ssh/authorized_keys
chmod 600 /home/certsync/.ssh/authorized_keys
```

O arquivo `authorized_keys` deve conter a chave pública do Rocky.

### 4.2. Criar o alias SSH no Rocky

Edite:

``` bash
nano /root/.ssh/config
```

Exemplo:

``` sshconfig
Host nginxrp2
    HostName IP_RASPBERRY
    User certsync
    Port 10022
    IdentityFile /root/.ssh/id_ed25519_nginx_ha_auto
    IdentitiesOnly yes
    StrictHostKeyChecking yes
    BatchMode yes
```

Proteja o arquivo:

``` bash
chmod 600 /root/.ssh/config
```

Na primeira conexão, confirme a chave do servidor por um canal confiável
antes de aceitá-la.

### 4.3. Testar SSH

No Rocky:

``` bash
ssh -o BatchMode=yes nginxrp2 'hostname && id'
```

O teste não deve pedir senha ou passphrase.

## 📦 Fase 5: Preparar os arquivos de sincronização

### 5.1. Arquivos compartilhados

Somente estes quatro arquivos Nginx são enviados:

``` text
/etc/nginx/conf.d/health.conf
/etc/nginx/sites-available/casaos.conf
/etc/nginx/sites-available/gestao_servidores.conf
/etc/nginx/proxy_params.d/proxy-headers.conf
```

Estes itens do Raspberry são preservados e não são sincronizados:

-   `/etc/nginx/sites-available/default`
-   `/etc/nginx/sites-available/casaos.conf.bkp`
-   `/etc/nginx/sites-available/reverse-proxy-template.conf.example`
-   Os links já existentes em `/etc/nginx/sites-enabled/`

Não use `rsync --delete` neste fluxo.

### 5.2. Diretórios de staging no Raspberry

O usuário `certsync` recebe os arquivos em:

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

O staging é uma área temporária. Os arquivos só são instalados depois da
validação pelo script remoto.

## 🛡️ Fase 6: Aplicação segura no Raspberry Pi

### 6.1. Script de aplicação

Arquivo:

``` text
/usr/local/sbin/apply-nginx-ha-sync.sh
```

O script:

1.  Confirma que está sendo executado como root.
2.  Verifica se o certificado e a chave existem.
3.  Valida o certificado e a chave com OpenSSL.
4.  Verifica se o certificado ainda está válido.
5.  Compara as chaves públicas derivadas do certificado e da chave
    privada.
6.  Confirma que os quatro arquivos de configuração estão presentes.
7.  Cria backup dos arquivos que serão alterados.
8.  Instala somente os dois arquivos de certificado e os quatro arquivos
    Nginx autorizados.
9.  Executa `nginx -t`.
10. Recarrega o Nginx.
11. Restaura os arquivos anteriores se uma etapa de aplicação falhar.

Permissões:

``` bash
chown root:root /usr/local/sbin/apply-nginx-ha-sync.sh
chmod 750 /usr/local/sbin/apply-nginx-ha-sync.sh
bash -n /usr/local/sbin/apply-nginx-ha-sync.sh
```

### 6.2. Diretório de backup

Os backups ficam em:

``` text
/var/backups/nginx-ha-sync/
```

Cada execução cria uma pasta com data e hora. Os backups permitem
restaurar os arquivos anteriores quando a aplicação falha.

### 6.3. Autorizar sudo limitado

No Raspberry:

``` bash
visudo -f /etc/sudoers.d/certsync
```

A regra de aplicação:

``` sudoers
certsync ALL=(root) NOPASSWD: /usr/local/sbin/apply-nginx-ha-sync.sh
```

Valide:

``` bash
visudo -c
```

Não conceda ao usuário `certsync` acesso geral ao sudo.

## 🔄 Fase 7: Sincronização iniciada pelo Rocky

### 7.1. Script principal

Arquivo:

``` text
/usr/local/sbin/sync-nginx-ha.sh
```

O script:

1.  Confirma que está rodando como root.
2.  Verifica SSH e rsync.
3.  Confirma a presença dos dois arquivos de certificado no Rocky.
4.  Cria os diretórios de staging no Raspberry.
5.  Envia `fullchain.pem` e `privkey.pem`.
6.  Envia os quatro arquivos Nginx autorizados.
7.  Executa o script remoto com `sudo -n`.
8.  Registra o resultado em log.

Permissões:

``` bash
chown root:root /usr/local/sbin/sync-nginx-ha.sh
chmod 750 /usr/local/sbin/sync-nginx-ha.sh
bash -n /usr/local/sbin/sync-nginx-ha.sh
```

### 7.2. Proteção contra execuções simultâneas

O script principal usa `flock`:

``` bash
exec 8>/run/lock/nginx-ha-sync.lock
flock 8
```

Isso impede que duas sincronizações sejam aplicadas ao mesmo tempo.

### 7.3. Teste manual

No Rocky:

``` bash
/usr/local/sbin/sync-nginx-ha.sh
```

No Raspberry:

``` bash
nginx -t
systemctl is-active nginx
```

Confira o certificado:

``` bash
openssl x509 \
  -in /etc/ssl/drhardwarenetwork/fullchain.pem \
  -noout -subject -issuer -dates -ext subjectAltName
```

## 🔎 Fase 8: Reconciliação automática por SHA-256

A reconciliação compara seis arquivos: certificado, chave privada e
quatro configurações Nginx.

### 8.1. Verificador remoto

No Raspberry:

``` text
/usr/local/sbin/check-nginx-ha-sync.sh
```

O script lê os seis arquivos e retorna seus hashes SHA-256. Ele não
altera os arquivos.

Permissões:

``` bash
chown root:root /usr/local/sbin/check-nginx-ha-sync.sh
chmod 750 /usr/local/sbin/check-nginx-ha-sync.sh
bash -n /usr/local/sbin/check-nginx-ha-sync.sh
```

Acrescente ao `/etc/sudoers.d/certsync`:

``` sudoers
certsync ALL=(root) NOPASSWD: /usr/local/sbin/check-nginx-ha-sync.sh
```

Valide:

``` bash
visudo -c
```

Teste:

``` bash
sudo -u certsync sudo -n /usr/local/sbin/check-nginx-ha-sync.sh
```

O resultado deve mostrar seis linhas, cada uma com o nome do arquivo e
seu hash.

### 8.2. Script de reconciliação no Rocky

Arquivo:

``` text
/usr/local/sbin/reconcile-nginx-ha.sh
```

O script:

-   Calcula os hashes locais.
-   Consulta os hashes remotos via SSH.
-   Compara os seis arquivos.
-   Termina sem alterar nada quando os hashes são iguais.
-   Executa `sync-nginx-ha.sh` quando encontra diferenças.
-   Registra falhas para uma nova tentativa no próximo ciclo.
-   Usa `flock` para impedir duas reconciliações simultâneas.

Permissões:

``` bash
chown root:root /usr/local/sbin/reconcile-nginx-ha.sh
chmod 700 /usr/local/sbin/reconcile-nginx-ha.sh
bash -n /usr/local/sbin/reconcile-nginx-ha.sh
```

Teste:

``` bash
/usr/local/sbin/reconcile-nginx-ha.sh
```

Resultado esperado quando os arquivos são iguais:

``` text
Integridade confirmada. Os seis arquivos estão sincronizados.
```

## ⏱️ Fase 9: Renovação automática e cron

### 9.1. Wrapper ACME

Arquivo:

``` text
/usr/local/sbin/renew-acme-nginx.sh
```

O wrapper:

1.  Verifica se está rodando como root.
2.  Carrega `/root/.acme-secrets/duckdns.env`.
3.  Confirma que `DuckDNS_Token` foi carregado.
4.  Executa `acme.sh --cron`.
5.  Permite que o comando de deploy registrado pelo `--install-cert`
    execute a sincronização após uma renovação bem-sucedida.

Permissões:

``` bash
chown root:root /usr/local/sbin/renew-acme-nginx.sh
chmod 700 /usr/local/sbin/renew-acme-nginx.sh
bash -n /usr/local/sbin/renew-acme-nginx.sh
```

Teste:

``` bash
/usr/local/sbin/renew-acme-nginx.sh
```

A mensagem `Skipping. Next renewal time is ...` é normal quando o
certificado ainda não precisa ser renovado.

Não use `--force` no cron.

### 9.2. Agendamento atual

No Rocky:

``` bash
crontab -e
```

Configuração:

``` cron
# ACME - Certificate renewal verification
58 0,6,12,18 * * * /usr/local/sbin/renew-acme-nginx.sh >> /var/log/acme-renew.log 2>&1

# NGINX HA - Integrity reconciliation every 15 minutes
*/15 * * * * /usr/local/sbin/reconcile-nginx-ha.sh
```

Os horários do cron seguem o fuso horário configurado no Rocky. Confira:

``` bash
timedatectl
systemctl is-active crond
crontab -l
```

## 📊 Fase 10: Logs e diagnóstico

### 10.1. Logs principais

  -----------------------------------------------------------------------
  Arquivo                             Finalidade
  ----------------------------------- -----------------------------------
  `/var/log/acme-renew.log`           Verificações e renovações ACME

  `/var/log/nginx-ha-sync.log`        Sincronizações iniciadas pelo Rocky

  `/var/log/nginx-ha-reconcile.log`   Comparações e correções de
                                      integridade

  Logs systemd no Raspberry           Aplicação remota e estado dos
                                      serviços
  -----------------------------------------------------------------------

Consulte:

``` bash
tail -n 50 /var/log/acme-renew.log
tail -n 50 /var/log/nginx-ha-sync.log
tail -n 50 /var/log/nginx-ha-reconcile.log
```

### 10.2. Verificar os serviços

No Rocky:

``` bash
systemctl is-active crond
systemctl is-active nginx
nginx -t
```

No Raspberry:

``` bash
systemctl is-active nginx
nginx -t
```

### 10.3. Verificar certificados

Em cada nó:

``` bash
openssl x509 \
  -in /etc/ssl/drhardwarenetwork/fullchain.pem \
  -noout -subject -issuer -dates -ext subjectAltName
```

### 10.4. Problemas comuns

  -----------------------------------------------------------------------
  Mensagem ou problema                Causa possível
  ----------------------------------- -----------------------------------
  `Permission denied` no SSH          Chave, permissões ou
                                      `authorized_keys` incorretos

  `set: Illegal option -o pipefail`   Shebang ausente ou não está na
                                      primeira linha; confirme
                                      `#!/bin/bash`

  `Fullchain ausente`                 Arquivo não chegou ao staging

  Chave não corresponde ao            Par de arquivos incorreto
  certificado                         

  `nginx -t` falha                    Configuração inválida ou arquivo
                                      incluído ausente

  Aplicação remota falha              SSH, sudoers, staging ou validação

  Hash diferente                      Arquivo alterado em um dos nós

  Raspberry indisponível              A reconciliação registra a falha e
                                      tenta novamente no próximo ciclo
  -----------------------------------------------------------------------

## 🔒 Fase 11: Segurança e manutenção

-   Nunca publique `duckdns.env`, tokens ou chaves privadas.
-   Mantenha `/root/.acme-secrets/duckdns.env` com permissão `600`.
-   Proteja a chave SSH privada.
-   Mantenha `certsync` com sudo limitado aos scripts necessários.
-   Não sincronize `/etc/nginx` inteiro.
-   Não sincronize `sites-enabled`.
-   Preserve os arquivos exclusivos do Raspberry.
-   Mantenha backups antes de alterações importantes.
-   Não use `--force` em renovações normais.
-   Revise os logs e teste HTTPS depois de uma renovação.
-   Teste a recuperação se o Raspberry ficar indisponível.
-   Faça cópias seguras dos scripts e configurações, sem incluir
    segredos.

## 📌 Fase 12: Estado e limites da implementação

### Implementado e validado

-   Certificado Let's Encrypt EC-384 com domínio principal e wildcard.
-   Validação DNS-01 via DuckDNS.
-   Instalação do certificado no Rocky.
-   Autenticação SSH por chave.
-   Transferência de certificados e quatro arquivos Nginx.
-   Aplicação remota com validação OpenSSL e `nginx -t`.
-   Backup e rollback no Raspberry.
-   Reconciliação SHA-256 dos seis arquivos.
-   Agendamento ACME e reconciliação via cron.
-   Bloqueio `flock` no script principal de sincronização.

### Ainda não incluído

-   Health check completo dos dois nós.
-   Monitoramento do serviço e do tráfego com alertas.
-   Integração de alertas com Zabbix.
-   Verificação automática de acesso HTTPS externo.
-   Política automática de retenção e limpeza dos backups antigos.

A reconciliação atual verifica a igualdade dos seis arquivos. Ela não
confirma, sozinha, que o Nginx está atendendo tráfego ou que cada
backend está saudável.



## 🌐 Fase 13: Cloudflare Tunnel com HTTPS até o Nginx

Esta seção documenta a publicação dos serviços pelo Cloudflare Tunnel,
mantendo HTTPS entre o navegador, a Cloudflare, o Tunnel e o Nginx
Reverse Proxy.

### 13.1. Fluxo de acesso

```text
Navegador
   |
   | HTTPS
   v
Cloudflare
   |
   | Cloudflare Tunnel
   | HTTPS até a origem
   v
Nginx Reverse Proxy (porta 443)
   |
   | Protocolo definido por serviço
   v
Serviço interno
```

O registro DNS público do CasaOS é um CNAME para o endereço
`*.cfargotunnel.com`, com proxy Cloudflare ativado. O tráfego é
encaminhado pelo túnel; o registro não aponta diretamente para o IP do
Nginx.

### 13.2. Configuração do serviço público no Tunnel

Para o hostname `casaos.SEU_DOMINIO`, configure o serviço de origem como:

```text
https://IP_DO_NGINX:443
```

Em **Additional application settings > TLS**:

| Campo | Valor |
|---|---|
| Origin Server Name | `casaos.SEU_DOMINIO` |
| CA Pool | Vazio, para certificado público Let's Encrypt |
| TLS Timeout | Padrão |
| No TLS Verify | Desativado |

O campo **Origin Server Name** define o SNI enviado durante o handshake
TLS e o nome usado na validação do certificado. O certificado instalado
no Nginx deve conter o hostname público acessado. Como o certificado
usado neste projeto contém o domínio principal e o wildcard, o hostname
`casaos.SEU_DOMINIO` está coberto.

Não habilite **No TLS Verify** para contornar erros de certificado.
Corrija o certificado, o nome de origem ou a cadeia de confiança.

### 13.3. Configuração Nginx para HTTP e HTTPS público

O Nginx pode manter a porta 80 apenas para redirecionar acessos HTTP
diretos para HTTPS. O Tunnel deve apontar para a porta 443, evitando
que o redirecionamento da porta 80 seja repetido a cada requisição do
Tunnel.

Exemplo de configuração:

```nginx
server {
    listen 80;
    server_name casaos.SEU_DOMINIO;

    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name casaos.SEU_DOMINIO;

    ssl_certificate     /etc/ssl/drhardwarenetwork/fullchain.pem;
    ssl_certificate_key /etc/ssl/drhardwarenetwork/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;

    location / {
        proxy_pass http://IP_DO_CASAOS:8080;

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

**Importante:** neste exemplo, o acesso público e a conexão Tunnel-Nginx
usam HTTPS. O trecho Nginx-CasaOS continua usando HTTP porque o backend
foi configurado como `http://IP_DO_CASAOS:8080`. Para criptografar também
esse trecho, o CasaOS/backend precisa oferecer HTTPS ou deve existir um
componente TLS apropriado entre o Nginx e o serviço.

### 13.4. Testes

No nó Nginx principal:

```bash
nginx -t
systemctl reload nginx
```

Teste o TLS localmente, sem passar pelo Tunnel:

```bash
curl -v \
  --resolve casaos.SEU_DOMINIO:443:127.0.0.1 \
  https://casaos.SEU_DOMINIO/
```

Depois teste o endereço público:

```bash
curl -IL --max-redirs 10 https://casaos.SEU_DOMINIO/
```

A resposta não deve apresentar um ciclo repetido de redirecionamentos.

### 13.5. Efeito no nó secundário (nginxrp2)

O arquivo `sites-available/casaos.conf` faz parte da lista de arquivos
compartilhados pelo mecanismo HA. Depois de validar a configuração no
`nginxrp1`, execute no Rocky:

```bash
/usr/local/sbin/sync-nginx-ha.sh
```

O script envia os arquivos aprovados e os certificados ao Raspberry,
onde o script remoto faz backup, valida os arquivos, executa `nginx -t`
e aplica a configuração. Não edite manualmente o arquivo sincronizado
no `nginxrp2`, pois a próxima reconciliação pode sobrescrever a cópia.

Confirme a integridade depois da sincronização:

```bash
/usr/local/sbin/reconcile-nginx-ha.sh
```

**Limite importante:** sincronizar a configuração não altera, por si só,
o destino do Cloudflare Tunnel. Se o Tunnel estiver apontando para o IP
fixo do `nginxrp1`, o `nginxrp2` não receberá tráfego automaticamente
quando o principal falhar. Para failover, o serviço de origem do Tunnel
deve apontar para um endereço virtual/estável que seja assumido pelo
Keepalived, ou deve existir outra estratégia de failover configurada e
testada. Não substitua o destino por um IP virtual sem confirmar qual é
o VIP real e se ele está disponível nos dois nós.

## 14. Adicionar novos arquivos à sincronização Nginx HA

Quando um novo serviço exigir um arquivo Nginx compartilhado entre `nginxrp1` e `nginxrp2`, o arquivo deve ser incluído manualmente nas listas de sincronização, reconciliação, aplicação e verificação. **Não basta adicioná-lo somente ao script de sincronização.**

Exemplo: novo arquivo `sites-available/grafana.conf`.

### 14.1. No Rocky Linux 9 (`nginxrp1`)

Edite os dois scripts abaixo:

1. `/usr/local/sbin/sync-nginx-ha.sh` — inclua `sites-available/grafana.conf` na lista de arquivos que o `rsync` envia ao Raspberry Pi.
2. `/usr/local/sbin/reconcile-nginx-ha.sh` — inclua o mesmo caminho na lista de arquivos cujo hash SHA-256 é comparado entre os nós.

### 14.2. No Raspberry Pi (`nginxrp2`)

Edite os dois scripts abaixo:

3. `/usr/local/sbin/apply-nginx-ha-sync.sh` — inclua o caminho na lista de arquivos permitidos para receber, validar, fazer backup, aplicar e restaurar em caso de rollback.
4. `/usr/local/sbin/check-nginx-ha-sync.sh` — inclua o mesmo caminho na lista de arquivos cujo hash SHA-256 é retornado para a reconciliação.

Use exatamente o mesmo caminho relativo nos quatro scripts. Para o exemplo, o valor é:

```text
sites-available/grafana.conf
```

Adicione apenas arquivos que realmente devam ser idênticos nos dois proxies. Não inclua diretórios inteiros, não sincronize `sites-enabled` e não use `rsync --delete`. Preserve os arquivos locais e os links simbólicos existentes no Raspberry Pi.

### 14.3. Validar e sincronizar

Depois de editar os quatro scripts, valide a sintaxe. No `nginxrp1` (Rocky Linux):

```bash
bash -n /usr/local/sbin/sync-nginx-ha.sh
bash -n /usr/local/sbin/reconcile-nginx-ha.sh
```

No `nginxrp2` (Raspberry Pi):

```bash
sudo bash -n /usr/local/sbin/apply-nginx-ha-sync.sh
sudo bash -n /usr/local/sbin/check-nginx-ha-sync.sh
```

Depois de criar e testar a configuração Nginx no nó principal, execute no `nginxrp1`:

```bash
sudo nginx -t
sudo systemctl reload nginx
sudo /usr/local/sbin/sync-nginx-ha.sh
sudo /usr/local/sbin/reconcile-nginx-ha.sh
```

A reconciliação deve confirmar que os arquivos monitorados estão sincronizados. O teste `nginx -t` no nó secundário é realizado pelo fluxo de aplicação remota; se a sincronização falhar, consulte os logs antes de repetir a operação.

### 14.4. Checklist para cada novo arquivo

- [ ] Adicionar o caminho à lista de envio em `sync-nginx-ha.sh`.
- [ ] Adicionar o caminho à lista de hashes em `reconcile-nginx-ha.sh`.
- [ ] Adicionar o caminho à lista permitida de aplicação/backup/rollback em `apply-nginx-ha-sync.sh`.
- [ ] Adicionar o caminho à lista de hashes em `check-nginx-ha-sync.sh`.
- [ ] Validar a sintaxe dos quatro scripts com `bash -n`.
- [ ] Testar a configuração com `nginx -t` no nó principal.
- [ ] Executar a sincronização e depois a reconciliação.

**Manutenção:** a lista é intencionalmente explícita e mantida manualmente. Ao adicionar um arquivo, atualize os quatro scripts na mesma mudança. Não é necessário alterar o mecanismo atual, criar um manifesto ou refatorar os scripts.

## 📚 Referências oficiais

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

###### ℹ️ Parte do projeto Dr. Hardware Autonet - Licenciado sob a licença MIT.
