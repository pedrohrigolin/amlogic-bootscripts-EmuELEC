# Scripts de Boot do Amlogic para EmuELEC (`android-friendly`)

**Language / Idioma:** [🟢 Português](README.md) | [English](README.en.md)

## Índice
- [Visão Geral](#visão-geral)
- [Configuração](#configuração)
- [Dispositivos Suportados](#dispositivos-suportados)
- [Solução de Problemas — Executando o `aml_autoscript` Manualmente](#solução-de-problemas--executando-o-aml_autoscript-manualmente)
- [Como Funciona Internamente](#como-funciona-internamente)

---

## Visão Geral

Este projeto é uma **fusão dos scripts do [amlogic-bootscripts-Armbian (`android-friendly`)](https://github.com/pedrohrigolin/amlogic-bootscripts-Armbian/tree/android-friendly) com o script de boot do EmuELEC**. Ele dá boot em EmuELEC a partir de um pendrive, usando o u-boot de fábrica da box, mantendo o boot de Linux mainline que usa autoscripts e **preservando o boot do Android na eMMC**. Também deve funcionar com derivados do CoreELEC, mas **só foi testado em EmuELEC**.

O código é derivado do trabalho do devmfc, das alterações do `amlogic-bootscripts-Armbian` e do código original do EmuELEC.

**Por que ele existe**

O script de boot original do EmuELEC começa com `defenv`, que reseta todas as variáveis do u-boot para o padrão de fábrica. Isso apaga as variáveis `start_autoscript`, `start_mmc_autoscript`, `start_usb_autoscript` e `start_emmc_autoscript`, justamente as que um Linux mainline (como o Armbian) usa para ser encontrado pelo bootloader.

O resultado: **mesmo sem instalar o EmuELEC, apenas bootando pelo pendrive para testar**, a box perde a capacidade de iniciar o Linux mainline via autoscripts.

Os scripts deste projeto são uma customização do bootscript do EmuELEC que, depois do `defenv`, recria essas variáveis e preserva o `bootcmd` original do fabricante em `bootcmd_orig`. Assim o EmuELEC inicia normalmente, o mainline continua funcionando e o Android continua iniciando pela eMMC.

**Diferenças em relação ao projeto do Armbian (`android-friendly`)**

| | Armbian (`android-friendly`) | EmuELEC (`android-friendly`) |
|---|---|---|
| Sistema que inicializa | Armbian (mainline) | EmuELEC |
| Reset de variáveis (`defenv`) | Não executa | Executa `defenv` + `env default -a` (padrão do EmuELEC) e salva o `bootcmd` de fábrica em `bootcmd_orig` |
| Funcionamento | Escreve a rota de boot e inicia o Armbian | Roda **uma única vez**; os três scripts são **aliases** (veja [Como Funciona Internamente](#como-funciona-internamente)) |

> **Pré-requisito:** o u-boot do fabricante deve estar rodando na eMMC. Se sua box foi reflashada com outro bootloader, restaure a imagem Android original com a ferramenta [Amlogic USB Burning Tool](https://androidmtk.com/download-amlogic-usb-burning-tool) antes de continuar.

> **Branch `android-friendly`:** esta versão foi feita para **manter o suporte ao Android**, preservando-o capaz de iniciar normalmente pela eMMC. O script executa o reset padrão do EmuELEC (`defenv` e `env default -a`), mas não remove variáveis do Android, salva o `bootcmd` original de fábrica em `bootcmd_orig` e **não inclui suporte a bootlogo customizado**.
>
> 💡 **Vai usar somente EmuELEC e/ou Linux mainline na box?** É altamente recomendado usar a branch [`main`](https://github.com/pedrohrigolin/amlogic-bootscripts-EmuELEC/tree/main), voltada para uso sem Android (ambiente U-Boot limpo, suporte a bootlogo customizado e ajustes de saída HDMI/CVBS).

---

## Configuração

### Passo 1 — Baixe a imagem do EmuELEC

Baixe a imagem do EmuELEC para a sua box na [página de releases](https://github.com/EmuELEC/EmuELEC/releases). Os scripts foram testados na versão 4.8, mas provavelmente funcionam em qualquer versão.

---

### Passo 2 — Prepare a mídia de instalação

Grave a imagem no pendrive usando o **[balenaEtcher](https://etcher.balena.io/)** — a opção mais simples — ou via linha de comando:

```bash
sudo dd if=EmuELEC_*.img of=/dev/sdX bs=4M status=progress conv=fsync
```

> ⚠️ Substitua `/dev/sdX` pelo seu pendrive. Use `lsblk` ou `fdisk -l` para confirmar o dispositivo correto. Com `dd`, gravar no dispositivo errado apaga os dados sem confirmação.

Monte a partição `EMUELEC` do pendrive (FAT32, geralmente a primeira) e copie os três scripts, sobrescrevendo os existentes:

- **[aml_autoscript](https://github.com/pedrohrigolin/amlogic-bootscripts-EmuELEC/blob/android-friendly/aml_autoscript)**
- **[s905_autoscript](https://github.com/pedrohrigolin/amlogic-bootscripts-EmuELEC/blob/android-friendly/s905_autoscript)**
- **[emmc_autoscript](https://github.com/pedrohrigolin/amlogic-bootscripts-EmuELEC/blob/android-friendly/emmc_autoscript)**

> Os três arquivos são **idênticos**, com nomes diferentes. Você precisa copiar os três: cada nome cobre uma situação diferente do u-boot da box (veja [Como Funciona Internamente](#como-funciona-internamente)).

```bash
git clone -b android-friendly https://github.com/pedrohrigolin/amlogic-bootscripts-EmuELEC.git

# Ajuste /dev/sdX1 conforme necessário (use lsblk para achar a partição EMUELEC)
sudo mount /dev/sdX1 /mnt/emuelec

sudo cp amlogic-bootscripts-EmuELEC/aml_autoscript /mnt/emuelec/
sudo cp amlogic-bootscripts-EmuELEC/s905_autoscript /mnt/emuelec/
sudo cp amlogic-bootscripts-EmuELEC/emmc_autoscript /mnt/emuelec/

sudo umount /mnt/emuelec
```

> **Preparando múltiplos pendrives ou distribuindo imagens próprias?** É possível modificar a imagem `.img` diretamente antes de gravar, com `losetup`:
>
> ```bash
> sudo losetup -fP EmuELEC_*.img
> lsblk | grep loop          # identifique a partição FAT32 (geralmente loop0p1)
> sudo mkdir -p /mnt/emuelec
> sudo mount /dev/loop0p1 /mnt/emuelec
> ```
>
> Copie os três scripts normalmente para `/mnt/emuelec/` e, só ao final, desmonte e grave:
>
> ```bash
> sudo umount /mnt/emuelec
> sudo losetup -d /dev/loop0
> sudo dd if=EmuELEC_*.img of=/dev/sdX bs=4M status=progress conv=fsync
> ```

---

### Passo 3 — Inicialize pelo pendrive

1. Desligue a box.
2. Insira o pendrive USB.
3. Ligue a box. Dependendo do u-boot que ela tem hoje, o script é encontrado de um jeito diferente:
   - **Box com u-boot de fábrica:** pressione e **mantenha pressionado** o botão reset, ligue a box e continue segurando por aproximadamente **7 segundos**. Isso executa o `aml_autoscript`.
   - **Box que já tem Linux mainline com autoscripts:** não precisa do reset. O u-boot já procura o `s905_autoscript` (no pendrive ou SD) e o `emmc_autoscript` (na eMMC), e o script roda sozinho.
4. O script grava as variáveis (`saveenv`) e já inicia o EmuELEC.

> Se a box não iniciar o EmuELEC automaticamente, tente com o botão reset pressionado: alguns firmwares exigem isso para dar boot por USB. Se o reset não surtir efeito, veja [Solução de Problemas](#solução-de-problemas--executando-o-aml_autoscript-manualmente).

---

### Passo 4 — Próximos boots

O script **roda uma única vez**: o EmuELEC não usa autoscripts para iniciar. Depois que as variáveis ficam gravadas, o `bootcmd` salvo no u-boot segue esta ordem automaticamente, sem precisar do botão reset:

- **Com o pendrive EmuELEC conectado:** a box inicia o EmuELEC.
- **Sem o pendrive EmuELEC:** a box tenta o EmuELEC no SD e na eMMC; se não encontrar, segue para o `start_autoscript`, que procura um Linux mainline (como o Armbian) em SD, USB e eMMC; se também não encontrar nenhum sistema mainline, executa o `bootcmd_orig` e **inicia o Android normalmente pela eMMC**.
- **Usando "Reboot to NAND" no EmuELEC (`bootfromnand = 1`):** pula o EmuELEC e o `start_autoscript` e vai direto para o Android (`bootcmd_orig`).

---

## Dispositivos Suportados

**✅ Testado e Funcionando:**
- S905X4 (HTV H8), S905X3, com EmuELEC 4.8

**❓ Não Testado:**
- Demais SoCs Amlogic, outras versões do EmuELEC (provavelmente compatíveis) e derivados do CoreELEC

**Sistemas preservados:** Android na eMMC e Linux mainline (Armbian ou qualquer versão com bootscripts compatíveis).

Todos os arquivos e fontes estão disponíveis no [Github](https://github.com/pedrohrigolin/amlogic-bootscripts-EmuELEC/tree/android-friendly).

---

## Solução de Problemas — Executando o `aml_autoscript` Manualmente

> ⚠️ **Esta seção é para o caso em que segurar o botão reset não executa o `aml_autoscript`.** Se o método principal funcionou, você não precisa disso.
>
> Não é mais necessário digitar variáveis do U-Boot à mão: o `aml_autoscript` já faz toda a configuração. A única coisa que resta é executá-lo manualmente, interrompendo o U-Boot pelo console serial.

### Pré-requisitos

- **Adaptador Serial TTL (3.3V UART):** ⚠️ **Use apenas 3.3V. 5V danificará o dispositivo.** Requer solda nos pads TX/RX/GND da placa.
- **Software de terminal serial:** PuTTY, Minicom ou picocom.
- **Um pendrive formatado em FAT32** com o arquivo `aml_autoscript` na raiz.

### 🔒 Faça Backup da eMMC Antes de Qualquer Coisa

Mesmo preservando as variáveis e o boot do Android nesta branch, se quiser se precaver antes de alterar a box, faça o backup da eMMC (com um sistema ARM Linux rodando pelo pendrive):

```bash
# Backup com compressão (um backup de 16GB vira 2-4GB)
sudo dd if=/dev/mmcblkX bs=1M status=progress | gzip -c > backup_emmc_full.img.gz

# Para restaurar:
# gunzip -c backup_emmc_full.img.gz | sudo dd of=/dev/mmcblkX bs=1M status=progress
```

### Passo 1 — Conectar o cabo serial

Solde TX, RX e GND nos pads UART do dispositivo e conecte ao PC.

### Passo 2 — Abrir o console serial

```bash
ls -la /dev/ttyUSB*

picocom -b 115200 /dev/ttyUSB0
# ou:
minicom -D /dev/ttyUSB0 -b 115200
```

> 💡 Como alternativa mais prática no Linux, você também pode usar o [picocom-launcher](https://github.com/pedrohrigolin/picocom-launcher), um wrapper para o `picocom`.

### Passo 3 — Interromper o U-Boot

Com o pendrive conectado, ligue o dispositivo e pressione rapidamente `Ctrl+C` ou `Enter` para interromper o U-Boot antes de ele inicializar.

### Passo 4 — Executar o `aml_autoscript`

No console do U-Boot, execute:

```bash
usb start
fatload usb 0 $loadaddr aml_autoscript
autoscr $loadaddr
```

> ⚠️ **Mantenha apenas 1 pendrive conectado** durante este procedimento. O comando acima lê o primeiro dispositivo USB (`0`).

O script grava as variáveis, executa o `saveenv` e em seguida tenta iniciar o EmuELEC (e depois o `start_autoscript`). Nas próximas vezes, não será mais necessário usar o console serial nem o botão reset — e, sem pendrive ou SD bootável, a box voltará a iniciar o Android automaticamente via `bootcmd_orig`.

---

## Como Funciona Internamente

Para quem quer entender o que acontece por baixo dos panos.

### Os três arquivos são aliases

No conceito original dos autoscripts, como no projeto do Armbian, esses três arquivos **não** são iguais: o `aml_autoscript` instala a nova rota de boot uma vez, o `s905_autoscript` carrega o sistema do pendrive ou SD e o `emmc_autoscript` carrega o da eMMC.

**No EmuELEC isso muda**, porque ele não usa autoscripts para iniciar o sistema. Por isso `aml_autoscript`, `s905_autoscript` e `emmc_autoscript` são aqui **o mesmo arquivo**, com nomes diferentes: são aliases. Cada nome existe só para que o script seja encontrado, já que um u-boot diferente procura um nome diferente:

- **`aml_autoscript`** — carregado pelo u-boot de fábrica quando você segura o botão reset ao ligar a box.
- **`s905_autoscript`** — procurado no pendrive e no SD por um u-boot que já foi customizado para dar boot em mainline com autoscripts.
- **`emmc_autoscript`** — procurado na eMMC por esse mesmo tipo de u-boot.

Assim o script roda independentemente do u-boot que a box tem hoje. Como o script roda uma única vez e grava as variáveis, depois disso o `bootcmd` carrega o EmuELEC antes de qualquer autoscript. Como são cópias, **qualquer alteração precisa ser feita nos três**.

### O que o script faz

Executado **uma única vez**. Como as variáveis são gravadas com `saveenv`, o resultado persiste nos boots seguintes. Nesta branch (`android-friendly`), ele mantém as variáveis do Android intactas e, em ordem:

1. **Restaura o ambiente de fábrica** (`defenv`, `env default -a` e `saveenv`), partindo de uma base limpa (mantendo todas as variáveis originais do Android, incluindo o `bootcmd` de fábrica). É esse o passo que, no script original do EmuELEC, apagava as variáveis do mainline.
2. **Define as variáveis do EmuELEC**: `cfgloadsd`, `cfgloadusb` e `cfgloademmc` procuram o arquivo `cfgload` no SD, no USB e nas partições da eMMC; `bootfromsd`, `bootfromusb` e `bootfromemmc` carregam o `kernel.img` e o `dtb.img` (com fallback para o dtb da própria box via `store dtb read`) e iniciam com `bootm`.
3. **Recria a rota de boot do Linux mainline** (`start_autoscript`): SD card → USB → eMMC, procurando o `s905_autoscript` e o `emmc_autoscript` do Armbian. **Esta é a correção** que impede o EmuELEC de deixar a box sem conseguir iniciar o mainline.
4. **Preserva o `bootcmd` original do fabricante em `bootcmd_orig`** e define o novo `bootcmd`: tenta o EmuELEC (SD → USB → eMMC), depois o `start_autoscript` (Linux mainline) e, se nenhum iniciar, executa `run bootcmd_orig` (Android). Quando `bootfromnand = 1`, reseta a flag e vai direto para o `bootcmd_orig`.
5. **Define `bootdelay 1` e `upgrade_step 2`**, grava tudo com `saveenv` e já inicia o boot na hora (`bootfromsd`, `bootfromusb`, `bootfromemmc`, `start_autoscript`).

Esta versão não inclui suporte a bootlogo customizado. Para recompilar após qualquer edição em `aml_autoscript.command` (lembrando de gerar os três aliases):

```bash
sudo apt install u-boot-tools   # fornece o mkimage (Debian/Ubuntu)
mkimage -C none -A arm -T script -d aml_autoscript.command aml_autoscript
mkimage -C none -A arm -T script -d s905_autoscript.command s905_autoscript
mkimage -C none -A arm -T script -d emmc_autoscript.command emmc_autoscript
```

---

## Licença

Copyright (C) 2026 Pedro Rigolin

Distribuído sob a licença **GNU General Public License v2.0 (GPL-2.0)**. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

Feito com 🐧 no IFSP Salto · Tecnologia a serviço da educação pública
