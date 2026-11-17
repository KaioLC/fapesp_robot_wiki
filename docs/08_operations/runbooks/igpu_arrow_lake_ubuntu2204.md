# Resolução para iGPU Intel `8086:7d67` no Ubuntu 22.04

> Kernel mais novo (mainline 6.14), flags do `i915` no GRUB e correção do `monitors.xml`.

---

## 1. Problema

- **`8086:7d67`** é uma iGPU **Intel Arrow Lake-S (Xe-LPG)**, geração Core Ultra Série 2. A tabela oficial da Intel lista o ID `7D67` como Arrow Lake-S [1].
- O suporte a Arrow Lake entrou no kernel em 2024: o `i915` ganhou os PCI IDs do Arrow Lake no Linux 6.9, e o driver `xe` também recebeu suporte.
- O Ubuntu 22.04 sai com kernel 5.15, e o HWE chega ao **6.8**. O kernel 6.8 é anterior ao suporte completo, o que explica o problema da tela preta.
- Há relatos públicos do mesmo ID sem vídeo mesmo em kernel 6.16, então o suporte também depende de firmware, Mesa e do driver em uso.

### Identificar o driver de vídeo: `i915` ou `xe`

A Intel adota o driver `xe` como principal nas plataformas novas, enquanto o `i915` foi o driver de produção até Meteor Lake. A flag `i915.enable_psr=0` só tem efeito se o `i915` for o driver ligado à GPU. Verifique com:

```bash
lspci -nn -k | grep -A3 -i vga
# Esperado: "Kernel driver in use: i915" (ou "xe")
```

Se aparecer `xe`, as flags `i915.*` não estão fazendo nada. Nesse caso, ou você força o `i915` (via `i915.force_probe=7d67` e `xe.force_probe=!7d67`) ou procura os parâmetros equivalentes do `xe`.

---

## 2. Passo a passo

### 2.1 Diagnóstico inicial

```bash
uname -r
lspci -nn | grep -i vga
lspci -nn -k | grep -A3 -i vga
journalctl -k -b | grep -i -E "i915|xe |drm|guc|huc"
```

### 2.2 Instalar um kernel mais novo (mainline 6.14)

Utilizando o kernel mainline da Canonical, disponível em [`kernel.ubuntu.com/~kernel-ppa/mainline/`](https://kernel.ubuntu.com/mainline/). Baixe os 4 pacotes `amd64` da versão desejada e instale:

> **Obs.:** É possível que versões recentes de kernel tenham problemas de dependências no Ubuntu 22.04 LTS (como `libc6 >= 2.38` e libs `t64`). Para esse caso, instale apenas os pacotes `linux-image-unsigned` e `linux-modules`.

```bash
mkdir ~/kernel-614 && cd ~/kernel-614
# Baixe (wget) os .deb da página da versão v6.14.x:
#   linux-headers-*_all.deb
#   linux-headers-*-generic_*_amd64.deb
#   linux-modules-*-generic_*_amd64.deb
#   linux-image-unsigned-*-generic_*_amd64.deb
sudo apt install ./linux-*.deb
sudo reboot
```

Verifique depois do boot:

```bash
uname -r
```

### 2.3 Adicionar as flags no GRUB

Faça um backup do arquivo antes de mudar os parâmetros de inicialização:

```bash
sudo cp /etc/default/grub /etc/default/grub.bak
sudo nano /etc/default/grub
```

Edite a linha `GRUB_CMDLINE_LINUX_DEFAULT`, mantendo o que já existir entre aspas:

```ini
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash i915.enable_psr=0 i915.enable_fbc=0"
```

Aplique e reinicie:

```bash
sudo update-grub
sudo reboot
```

Confirme que as flags entraram:

```bash
cat /proc/cmdline
cat /sys/module/i915/parameters/enable_psr             # esperado: 0
cat /sys/module/i915/parameters/enable_fbc             # esperado: 0
```

### 2.4 Corrigir o segundo monitor (`monitors.xml`)

O GNOME guarda em `~/.config/monitors.xml` o layout dos monitores. Ele pode ficar com dados antigos que deixam de bater com o que o novo kernel/driver enxerga. Foi identificado que o arquivo `monitors.xml` corrompido estava causando congelamentos no boot a frio.

```bash
# 1) Backup
cp ~/.config/monitors.xml ~/.config/monitors.xml.bak

# 2) Veja o conteúdo e os conectores atuais
cat ~/.config/monitors.xml
# (X11) xrandr --query   |   (Wayland) Configurações > Telas

# 3) Apagar e reconfigurar pela interface
rm ~/.config/monitors.xml
# Saia da sessão, entre de novo e ajuste em Configurações > Telas
# (o GNOME gera um monitors.xml novo e correto)
```

Se editar à mão, confira que `<connector>` (ex.: `DP-1`, `HDMI-A-1`), `<vendor>`, `<product>`, `<serial>`, `<width>`, `<height>`, `<rate>`, `<x>`, `<y>` e `<primary>yes</primary>` correspondem ao hardware atual.

**Tela de login (GDM) mostrando o monitor errado:** o GDM usa uma cópia própria do arquivo:

```bash
sudo cp ~/.config/monitors.xml /var/lib/gdm3/.config/monitors.xml
sudo chown gdm:gdm /var/lib/gdm3/.config/monitors.xml
```

---

## 3. Cada flag usada na inicialização do GRUB

- **`i915.enable_psr=0`** *(desativa Panel Self Refresh)*: o PSR deixa o painel repetir a última imagem sozinho para economizar energia. Em hardware novo, bugs de firmware do painel ou do driver podem causar tela congelada, flicker ou travamentos. É um parâmetro inteiro do módulo; `0` desativa.
- **`i915.enable_fbc=0`** *(desativa Frame Buffer Compression)*: o FBC comprime o framebuffer para reduzir tráfego de memória e economizar energia; em alguns casos gera artefatos ou tearing. A descrição no código é *"enable frame buffer compression for power savings"*, com padrão `-1` (decisão por chip); `0` desativa.

Ambas são medidas de estabilidade em troca de energia: não corrigem a causa raiz, apenas desligam os recursos suspeitos.

---

## 4. Pontos negativos e cuidados ao longo do tempo

### Kernel mainline no 22.04
- Os pacotes mainline são para teste e **não são oficialmente suportados em produção**. Não recebem atualizações de segurança pelo `apt`.
- **Firmware:** Arrow Lake precisa de `linux-firmware` recente (GuC/HuC/DMC). Firmware antigo causa travamentos mesmo com kernel novo.

### Flags no GRUB
- Sem PSR/FBC o consumo de energia é maior.
- É apenas uma contenção de danos para o bug real: o ideal é verificar futuramente se a versão nativa do kernel recebeu atualização referente à GPU e retirar as flags.
- Atualizações do pacote do GRUB ou reinstalação podem sobrescrever o `/etc/default/grub`.

### `monitors.xml`
- O arquivo é regravado pelo GNOME sempre que mudar as telas pela interface; ajustes manuais podem se perder.
- Nomes de conectores (`DP-1`, `HDMI-A-1`, `DP-2`...) podem mudar com outro kernel, driver, cabo, dock ou porta USB-C; se mudarem, o arquivo deixa de casar com o monitor.

---

## 5. Fontes

1. Intel — Hardware suportado (`7D67` = Arrow Lake-S, Xe-LPG): https://dgpu-docs.intel.com/devices/hardware-table.html
2. Intel — GPUs do driver `i915`: https://dgpu-docs.intel.com/overview/supported-hardware/i915-driver-gpus.html
3. Código do kernel (`i915_params.c` — `enable_psr` e `enable_fbc`; árvore antiga): https://elixir.bootlin.com/linux/v4.14.70/source/drivers/gpu/drm/i915/i915_params.c
4. Instalação de kernel mainline no Ubuntu:
   - https://kernel.ubuntu.com/mainline/
   - Versão usada: https://kernel.ubuntu.com/mainline/v6.14/
5. Mutter issue 549 (`monitors.xml` não aplicado após unplug/replug): https://gitlab.gnome.org/GNOME/mutter/-/issues/549
6. Launchpad 1820423 (`monitors.xml` não aplicado no login/reboot — GDM): https://bugs.launchpad.net/bugs/1820423
