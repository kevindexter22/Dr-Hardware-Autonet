# 🛠️ CasaOS Local Storage --- Correções e Melhorias

![Status](https://img.shields.io/badge/Status-CORRECTIONS_VALIDATED-green)

### 📝 Escopo

Este documento registra as correções aplicadas ao **CasaOS Local Storage
v0.4.4** no ambiente Raspberry Pi com Ubuntu 24.04 LTS (ARM64).

O objetivo foi corrigir problemas no tratamento de dados SMART, evitar
verificações SMART incompatíveis com o microSD, melhorar o isolamento
dos testes e corrigir o envio da notificação de status dos dispositivos
USB.

A mensagem visual `NaN / NaN undefined` não faz parte deste conjunto de
correções. Ela foi deixada para uma investigação futura, pois não está
impedindo o funcionamento atual.

### 🖥️ Ambiente

  Item                   Valor
  ---------------------- -----------------------------------------
  Sistema                Ubuntu 24.04.5 LTS
  Arquitetura            ARM64 (`aarch64`)
  CasaOS                 v0.4.15
  CasaOS Local Storage   v0.4.4
  Go                     1.22.2
  Repositório            `/opt/casaos-build/CasaOS-LocalStorage`
  Serviço                `casaos-local-storage.service`

### 🔧 Correções aplicadas

#### 1. Tratamento da saída do SMART

**Arquivos:** - `pkg/utils/command/command_helper.go` -
`service/disk.go` - `pkg/utils/command/command_helper_test.go`

**Problema**

O `smartctl` pode retornar um código de saída diferente de zero mesmo
quando fornece um documento JSON válido. Tratar todo código diferente de
zero como falha impedia o processamento de dados SMART válidos.

**Correção**

A função `ExecSmartCTLByPath(path string)` passou a retornar
`([]byte, error)`. A implementação preserva a saída JSON válida mesmo
quando o `smartctl` retorna códigos diferentes de zero. Também valida o
JSON e trata saída vazia e erros de execução.

**Testes adicionados**

-   JSON válido com código de saída `0`;
-   JSON válido com códigos de saída `1` e `64`;
-   JSON inválido;
-   saída vazia.

Isso permite processar a resposta SMART sem ignorar erros reais de
execução ou dados inválidos.

#### 2. Ignorar SMART em dispositivos microSD

**Arquivo:** `service/disk.go`

**Problema**

O microSD do Raspberry Pi aparece como dispositivo `mmcblk`. Esse tipo
de dispositivo não oferece a interface ATA SMART usada pelo fluxo atual.
A tentativa de executar a verificação SMART nele não é adequada.

**Correção**

Foi adicionada a função:

``` go
func shouldSkipSMART(path string) bool {
    return strings.HasPrefix(filepath.Base(path), "mmcblk")
}
```

A verificação `ExecEnabledSMART` agora é ignorada para dispositivos cujo
nome começa com `mmcblk`. Os demais dispositivos continuam seguindo o
fluxo normal.

**Testes adicionados**

O teste `TestShouldSkipSMART` verifica os seguintes casos:

  Dispositivo        Resultado esperado
  ------------------ -----------------------------
  `/dev/mmcblk0`     Ignorar SMART
  `/dev/mmcblk0p1`   Ignorar SMART
  `/dev/mmcblk1`     Ignorar SMART
  `/dev/sda`         Verificar SMART normalmente
  `/dev/sdb`         Verificar SMART normalmente
  `/dev/nvme0n1`     Verificar SMART normalmente

#### 3. Isolamento do teste do FSTab

**Arquivo:** `pkg/fstab/fstab_test.go`

**Problema**

O teste usava o caminho fixo `/tmp/fstab`. Um caminho fixo pode causar
conflito entre execuções simultâneas ou deixar arquivos de teste
compartilhados.

**Correção**

O teste passou a usar `t.TempDir()` e `filepath.Join()`:

``` go
fstab := &FStab{
    path: filepath.Join(t.TempDir(), "fstab"),
}
```

Assim, cada execução recebe seu próprio diretório temporário. O Go
remove esse diretório ao final do teste.

#### 4. Correção da notificação de status USB

**Arquivo:** `route/v1/usb.go`

**Problema**

As funções `PutSystemUSBAutoMount` e `GetSystemUSBAutoMount` enviavam
`sys_usb` como um evento do Message Bus por meio de
`Notify().SendNotify(...)`.

Esse caminho gerava respostas HTTP 404:

``` text
POST /v2/message_bus/event/local-storage/sys_usb
```

O evento `sys_usb` não é um evento registrado nesse endpoint.

**Correção**

As duas funções passaram a enviar o mapa com a chave `sys_usb` pelo
serviço de notificação de status do sistema:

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

O método `SendSystemStatusNotify` da dependência CasaOS Common
v0.4.4-alpha4 envia os dados para:

``` text
/v1/notify/system_status
```

A constante antiga `messagePathSysUSB` foi removida de
`route/v1/usb.go`.

**Observação**

Os registros HTTP 404 encontrados no Message Bus eram anteriores à
instalação da correção. Respostas HTTP 200 no endpoint de status
confirmam que a requisição foi aceita pelo serviço, mas não provam,
sozinhas, que a interface exibiu a notificação. A validação visual ponta
a ponta deve ser feita quando houver necessidade de testar esse fluxo.

### 🧪 Validação e Build

As seguintes verificações foram executadas no repositório:

``` bash
gofmt -w route/v1/usb.go
go test -count=1 ./...
go vet ./...
git diff --check
```

**Resultado:** os testes, a análise estática e a verificação do diff
foram concluídos sem erros.

O binário foi compilado para Linux ARM64:

``` bash
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 \
go build \
-tags "musl netgo osusergo" \
-trimpath \
-o /opt/casaos-build/build/casaos-local-storage-final \
.
```

**SHA256 do binário compilado:**

``` text
c7dfca48ccd62d8bce6ec6225e834950514c5d1c9655026c9d739644616f876b
```

O binário instalado em `/usr/bin/casaos-local-storage` foi comparado com
o arquivo compilado. Os hashes foram iguais.

### 💾 Backup e Recuperação

Antes da substituição do binário, foi criado um backup:

``` text
/opt/casaos-build/backup-final/casaos-local-storage.before-final
```

Também foi mantido um backup anterior à correção USB:

``` text
/opt/casaos-build/backup-final/casaos-local-storage.before-usb-fix
```

Para recuperar o binário original, primeiro confirme o serviço e o
arquivo de backup. Depois, faça a restauração em uma janela de
manutenção:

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

Use o backup adequado ao ponto de restauração desejado. Não execute a
recuperação sem confirmar antes qual versão deve ser restaurada.

### 📌 Observações e Limites

-   As correções descritas neste documento foram aplicadas ao CasaOS
    Local Storage.
-   O fluxo normal de montagem dos discos não foi substituído pela regra
    de SMART do microSD.
-   Não foi feita alteração no `common.EventTypes` do Message Bus.
-   Não foi alterado o serviço geral de notificações.
-   A unidade antiga `casaos-local-storage-first.service` foi
    desabilitada, mas seu arquivo foi preservado. Ela não faz parte das
    correções de código descritas aqui.
-   A mensagem `NaN / NaN undefined` foi deixada sem alteração porque
    não está prejudicando o uso atual. Ela deve ser investigada
    separadamente se passar a causar impacto.
-   A validação visual completa da notificação USB ainda depende de um
    teste real na interface.

### ✅ Resultado

As correções de código foram compiladas e validadas com testes
automatizados, `go vet` e `git diff --check`. O binário ARM64 foi
instalado e seu hash foi conferido.

Este documento descreve somente as alterações realizadas e os limites
conhecidos. Ele não declara que todos os comportamentos da interface
foram validados de ponta a ponta.

------------------------------------------------------------------------

###### ℹ️ Parte do projeto Dr. Hardware Autonet --- Licenciado sob a licença MIT.
