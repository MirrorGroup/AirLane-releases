# Airlane v1.0.10 Beta

[简体中文](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.10-beta) · [English](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/en.md) · [Русский](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/ru.md) · [فارسی](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/fa.md) · [Español](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/es.md) · [Français](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/fr.md) · **Português**

**Conheça o AirLane, um cliente proxy com roteamento seletivo para todas as plataformas**: Android, iOS, Windows, macOS, Linux e roteadores OpenWrt.

Celular, computador e roteador costumam exigir clientes proxy diferentes, com funções e qualidade desiguais e uma configuração trabalhosa que se repete em cada dispositivo. O AirLane quer resolver isso: um único cliente completo para todas as plataformas, com experiência consistente e configuração sincronizada na nuvem.

- **Igual em todo lugar**: as mesmas funções de roteamento nas seis plataformas; aprendeu uma, sabe usar todas
- **Configuração sincronizada na nuvem**: configure um dispositivo, faça o backup na nuvem e restaure nos outros com a mesma conta
- **Sem escrever arquivos de configuração**: importe uma assinatura e escolha na interface a rota para IA, streaming ou jogos
- **Ferramentas incluídas**: seleção automática de rota, failover, rastreamento de rota, teste de desbloqueio, teste de vazamento e diagnóstico de rede

> **Boas-vindas à versão beta.** Testamos e experimentamos as funções principais em todas as plataformas. Perguntas e sugestões são bem-vindas: [abra uma issue no GitHub](https://github.com/MirrorGroup/AirLane-releases/issues) ou entre no nosso [grupo no Telegram](https://t.me/airlanecloud).

Site oficial: [airlane.cloud](https://www.airlane.cloud/en) · Página oficial de download: [airlane.cloud/download](https://www.airlane.cloud/en/download)

## Download

| Plataforma | Arquivo |
| --- | --- |
| Windows 10/11 (64-bit) | [.exe (recomendado)](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_x64-setup.exe) · [.msi](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_x64_en-US.msi) |
| macOS 10.15+ (Intel / Apple silicon) | [.dmg](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_universal.dmg) |
| Android 8.0+ (64-bit) | [.apk](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_android_arm64.apk) |
| Ubuntu 22.04+ / Debian 12+ | [.deb x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_amd64.deb) · [.deb ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_arm64.deb) |
| Fedora | [.rpm x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane-1.0.10-1.x86_64.rpm) · [.rpm ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane-1.0.10-1.aarch64.rpm) |
| OpenWrt 22.03 ~ 24.10 | .ipk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_x86_64.ipk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_aarch64.ipk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_armv7.ipk) |
| OpenWrt 25.12+ | .apk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_x86_64.apk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_aarch64.apk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_armv7.apk) |
| iPhone / iPad | Em beta no TestFlight, ainda não é pública |

Os arquivos `.apk` do OpenWrt são para roteadores, não para celulares Android.

## Novidades em relação à 1.0.8

- **Nova interface** nos aplicativos de desktop e na página de controle do roteador, utilizável também em janelas estreitas e no navegador do celular
- **Sete idiomas**: chinês, inglês, russo, persa, espanhol, francês e português
- **Regras de automação**: alternam a conexão, o modo de proxy e o modelo de políticas conforme o Wi-Fi, o tipo de rede e o horário (Pro)
- **Importação de modelos refeita**: as políticas da prévia são as mesmas que são importadas
- **Backup na nuvem mais completo**: restaura nós, políticas, conjuntos de regras e modelos, inclusive em outra plataforma
- **Senha de backup**: criptografe os backups na nuvem e WebDAV com sua própria senha; nem nós conseguimos lê-los. Uma senha esquecida não pode ser recuperada e, por enquanto, esses backups só são restaurados com os novos pacotes de iOS, macOS, Linux e OpenWrt
- **Erros mais claros**: o aplicativo explica por que o TUN ou o proxy do sistema falhou, e o diagnóstico de rede dá dicas para cada plataforma
- **macOS**: o serviço do núcleo em segundo plano se atualiza sozinho, sem reiniciar
- **Mais tolerante com nós imperfeitos**: um nó com configuração incomum ou inválida é corrigido ou ignorado isoladamente, sem impedir o início de toda a conexão; há suporte aos plugins de ofuscação do Shadowsocks (obfs, v2ray-plugin) e à troca de portas do Hysteria2 (incluído nos pacotes iOS, macOS, Linux e OpenWrt)
- Exclua a sua conta pelo próprio aplicativo; o núcleo é o sing-box 1.14.11

## Instalação

- Windows: execute `Airlane_1.0.10_x64-setup.exe`; a beta não tem assinatura de código, então clique em "Executar assim mesmo" se o SmartScreen bloquear
- macOS: abra o DMG e arraste o Airlane para Aplicativos
- Ubuntu / Debian: `sudo apt install ./Airlane_1.0.10_amd64.deb`
- Fedora: `sudo dnf install ./Airlane-1.0.10-1.x86_64.rpm`
- OpenWrt: copie antes o arquivo para `/tmp`; `uname -m` mostra a CPU
  - 22.03 – 24.10: `opkg update && opkg install /tmp/airlane_1.0.10_openwrt_x86_64.ipk`
  - 25.12+: `apk update && apk add --allow-untrusted /tmp/airlane_1.0.10_openwrt_x86_64.apk`
  - depois abra Services → AirLane no LuCI
- Android: baixe e instale o `.apk`; se a assinatura não coincidir com a versão instalada, desinstale-a primeiro

## Limitações conhecidas

- A versão para Windows não tem assinatura de código e o APK do Android usa um certificado de depuração
- A instalação do `.rpm` para ARM não foi testada; as versões aarch64 e armv7 do OpenWrt só foram iniciadas em emulação, não em roteadores reais
- OpenWrt: se o núcleo falhar, a rede local volta à conexão direta e o proxy não se reconecta sozinho

As capturas de tela e os hashes SHA-256 estão na [página da versão](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.10-beta).
