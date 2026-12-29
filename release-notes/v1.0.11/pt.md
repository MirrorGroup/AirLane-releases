# Airlane v1.0.11 Beta

[简体中文](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.11-beta) · [English](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/en.md) · [Русский](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/ru.md) · [فارسی](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/fa.md) · [Español](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/es.md) · [Français](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/fr.md) · **Português**

**Conheça o AirLane, um cliente proxy com roteamento seletivo para todas as plataformas**: Android, iOS, Windows, macOS, Linux e roteadores OpenWrt.

Celular, computador e roteador costumam exigir clientes proxy diferentes, com funções e qualidade desiguais e uma configuração trabalhosa que se repete em cada dispositivo. O AirLane quer resolver isso: um único cliente completo para todas as plataformas, com experiência consistente e configuração sincronizada na nuvem.

- **Igual em todo lugar**: as mesmas funções de roteamento nas seis plataformas; aprendeu uma, sabe usar todas
- **Configuração sincronizada na nuvem**: configure um dispositivo, faça o backup na nuvem e restaure nos outros com a mesma conta
- **Sem escrever arquivos de configuração**: importe uma assinatura e escolha na interface a rota para IA, streaming ou jogos
- **Ferramentas incluídas**: seleção automática de rota, failover, rastreamento de rota, teste de desbloqueio, teste de vazamento e diagnóstico de rede

> **O AirLane 1.0.11 Beta foi lançado oficialmente**, com todas as plataformas na mesma versão. Se você já tinha instalado a 1.0.11, baixe e instale de novo: o número da versão é o mesmo e o aplicativo não vai avisar. Testamos e experimentamos as funções principais em todas as plataformas. Perguntas e sugestões são bem-vindas: [abra uma issue no GitHub](https://github.com/MirrorGroup/AirLane-releases/issues) ou entre no nosso [grupo no Telegram](https://t.me/airlanecloud).

Site oficial: [airlane.cloud](https://www.airlane.cloud/en) · Página oficial de download: [airlane.cloud/download](https://www.airlane.cloud/en/download)

## Download

| Plataforma | Arquivo |
| --- | --- |
| Windows 10/11 (64-bit) | [.exe (recomendado)](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_x64-setup.exe) · [.msi](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_x64_en-US.msi) |
| macOS 10.15+ (Intel / Apple silicon) | [.dmg](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_universal.dmg) |
| Android 8.0+ (64-bit) | [.apk](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_android_arm64.apk) |
| Ubuntu 22.04+ / Debian 12+ | [.deb x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_amd64.deb) · [.deb ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_arm64.deb) |
| Fedora | [.rpm x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane-1.0.11-1.x86_64.rpm) · [.rpm ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane-1.0.11-1.aarch64.rpm) |
| OpenWrt 22.03 ~ 24.10 | .ipk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_x86_64.ipk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_aarch64.ipk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_armv7.ipk) |
| OpenWrt 25.12+ | .apk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_x86_64.apk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_aarch64.apk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_armv7.apk) |
| iPhone / iPad | Em beta no TestFlight, ainda não é pública |

Os arquivos `.apk` do OpenWrt são para roteadores, não para celulares Android.

## Novidades em relação à 1.0.10

### Interface e aparência

- **Nova interface para desktop**: layout, tipografia e cartões redesenhados. Chega ao macOS e melhora no Linux e no OpenWrt
- **Mudanças direto do início**: modo de regras, global ou direto, proxy do sistema e TUN valem na hora, sem reconectar
- **Aparência do seu jeito**: cores de tema ou uma cor própria, quatro estilos (suave, ambiente, vivo, mono) e modo preto puro para OLED
- **Guia de boas-vindas**: aparece uma vez após instalar cada nova versão e explica como o tráfego é classificado e encaminhado; no primeiro uso também ajuda a adicionar uma assinatura ou restaurar um backup
- **Cores de latência ajustáveis**: você define o que é verde, amarelo e vermelho

### Dados da página inicial

- **Uso exato por rota**: conexões e tráfego são contados pela saída real; rotas ativas não mostram mais 0
- **O tráfego continua contado após a conexão fechar** e segue atualizando em sessões longas; conexões ativas não param mais em 200
- **O modo direto** mostra IP público, local, provedor e endereços locais
- **O modo global** mostra o nó atual, IP público, latência e tráfego; clique em um nó para trocar
- **Seu endereço aparece primeiro como IPv4**, e não como uma longa sequência IPv6; redes somente IPv6 continuam mostrando IPv6

### Assinaturas e saídas

- **Atualizar uma assinatura sincroniza de verdade**: nós novos, alterados e removidos, com a contagem
- **Seus ajustes são mantidos**: saídas escolhidas, grupos e cadeias continuam valendo, e os grupos regionais mantêm modo e seleção
- **Os nós atuais são protegidos** se o provedor devolver uma assinatura vazia
- **Saídas de outras assinaturas**: os nós aparecem por origem e podem ser escolhidos direto

### Políticas e conjuntos de regras

- **Nova página de conjuntos de regras**: agrupados por origem, com conteúdo, rota das correspondências e última atualização
- **Três formas de adicionar**: prontos, por URL (.list / .txt / .srs, atualização diária) ou seus; vários de uma vez, ou para criar uma classe de tráfego
- **Se a atualização falhar**, o efeito e a solução são explicados; antes de excluir, você vê onde a lista é usada
- **As políticas mostram só os nós que valem**: o grupo de saída tem prioridade, e mudanças que afetam outras políticas pedem confirmação

### Ferramentas e análises

- **Página Ferramentas redesenhada**: 13 ferramentas em três cartões (roteamento, testes, configuração), cada uma com ícone e breve descrição; troque entre as do mesmo grupo sem voltar
- Instantâneos, compartilhamento e exportação, cadeia de rotas, simulação e caminho de encaminhamento ficam em Ferramentas; a análise de acertos, em Análises
- As abas de Políticas e Proxies seguem a ordem de uso

### Correções

- macOS: o modo TUN não iniciava com o erro “núcleo não encontrado”
- macOS: o proxy do sistema parava ao trocar entre Wi-Fi e cabo; agora acompanha a rede e avisa sobre falhas
- Adicionar um conjunto de regras sempre falhava
- O modo global continuava direto com alguns modelos importados
- Tráfego direto sem regra contava como proxy, e Análises podia contar tráfego duas vezes
- Texto sobreposto no cartão de tráfego em janelas estreitas

As mudanças da 1.0.10 estão na [versão anterior](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.10-beta).

## Instalação

- Windows: execute `Airlane_1.0.11_x64-setup.exe`; o instalador não tem assinatura de código, então clique em "Executar assim mesmo" se o SmartScreen bloquear
- macOS: abra o DMG e arraste o Airlane para Aplicativos
- Ubuntu / Debian: `sudo apt install ./Airlane_1.0.11_amd64.deb`
- Fedora: `sudo dnf install ./Airlane-1.0.11-1.x86_64.rpm`
- OpenWrt: copie antes o arquivo para `/tmp`; `uname -m` mostra a CPU
  - 22.03 – 24.10: `opkg update && opkg install /tmp/airlane_1.0.11_openwrt_x86_64.ipk`
  - 25.12+: `apk update && apk add --allow-untrusted /tmp/airlane_1.0.11_openwrt_x86_64.apk`
  - depois abra Services → AirLane no LuCI
- Android: baixe e instale o `.apk`; se a assinatura não coincidir com a versão instalada, desinstale-a primeiro

## Limitações conhecidas

- A versão para Windows não tem assinatura de código e o APK do Android usa um certificado de depuração
- A instalação do `.rpm` para ARM não foi testada; as versões aarch64 e armv7 do OpenWrt só foram iniciadas em emulação, não em roteadores reais
- OpenWrt: se o núcleo falhar, a rede local volta à conexão direta e o proxy não se reconecta sozinho

As capturas de tela e os hashes SHA-256 estão na [página da versão](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.11-beta).
