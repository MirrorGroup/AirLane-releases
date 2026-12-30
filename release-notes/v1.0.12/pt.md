# Airlane v1.0.12 Beta

[简体中文](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.12-beta) · [English](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/en.md) · [Русский](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/ru.md) · [فارسی](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/fa.md) · [Español](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/es.md) · [Français](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/fr.md) · **Português**

**Conheça o AirLane, um cliente proxy com roteamento seletivo para todas as plataformas**: Android, iOS, Windows, macOS, Linux e roteadores OpenWrt.

Celular, computador e roteador costumam exigir clientes proxy diferentes, com funções e qualidade desiguais e uma configuração trabalhosa que se repete em cada dispositivo. O AirLane quer resolver isso: um único cliente completo para todas as plataformas, com experiência consistente e configuração sincronizada na nuvem.

- **Igual em todo lugar**: as mesmas funções de roteamento nas seis plataformas; aprendeu uma, sabe usar todas
- **Configuração sincronizada na nuvem**: configure um dispositivo, faça o backup na nuvem e restaure nos outros com a mesma conta
- **Sem escrever arquivos de configuração**: importe uma assinatura e escolha na interface a rota para IA, streaming ou jogos
- **Ferramentas incluídas**: seleção automática de rota, failover, rastreamento de rota, teste de desbloqueio, teste de vazamento e diagnóstico de rede

> **O AirLane 1.0.12 Beta está disponível.** As assinaturas aceitam mais protocolos e você pode escolher uma região para cada política. macOS, Linux, OpenWrt, Windows e Android estão todos atualizados. Perguntas e sugestões são bem-vindas: [abra uma issue no GitHub](https://github.com/MirrorGroup/AirLane-releases/issues) ou entre no nosso [grupo no Telegram](https://t.me/airlanecloud).

Site oficial: [airlane.cloud](https://www.airlane.cloud/en) · Página oficial de download: [airlane.cloud/download](https://www.airlane.cloud/en/download)

## Download

| Plataforma | Arquivo |
| --- | --- |
| Windows 10/11 (64-bit) | [.exe (recomendado)](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_x64-setup.exe) · [.msi](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_x64_en-US.msi) |
| macOS 10.15+ (Intel / Apple silicon) | [.dmg](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_universal.dmg) |
| Android 8.0+ (64-bit) | [.apk](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_android_arm64.apk) |
| Ubuntu 22.04+ / Debian 12+ | [.deb x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_amd64.deb) · [.deb ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_arm64.deb) |
| Fedora | [.rpm x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane-1.0.12-1.x86_64.rpm) · [.rpm ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane-1.0.12-1.aarch64.rpm) |
| OpenWrt 22.03 ~ 24.10 | .ipk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_x86_64.ipk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_aarch64.ipk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_armv7.ipk) |
| OpenWrt 25.12+ | .apk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_x86_64.apk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_aarch64.apk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_armv7.apk) |
| iPhone / iPad (iOS 16+) | [Beta pública no TestFlight](https://testflight.apple.com/join/8zT3f2ps) |

Os arquivos `.apk` do OpenWrt são para roteadores, não para celulares Android.

## Novidades em relação à 1.0.11

### Última atualização: edição de nós, mais conjuntos de regras, menos quedas

Todos os pacotes foram recompilados novamente e continuam na versão 1.0.12.

- **Edite os nós que você adicionou**: altere nome, servidor, porta, credenciais, transporte e TLS dos nós adicionados por link, QR code, proxy web ou WireGuard, e exclua nós individuais no celular; nós de assinaturas não podem ser editados
- **Mais conjuntos de regras prontos, atualizados online**: novos conjuntos para Google, Microsoft, Apple, Irã, Rússia e outros; no celular já dá para buscar e adicionar vários de uma vez
- **As políticas internas continuam em uso após importar**: as políticas da assinatura são salvas como modelo para você ativar quando quiser; a importação mostra quantas regras ela tem e quantas funcionam
- **Conversão mais completa de conjuntos de regras do Clash**: mais formatos são aceitos e o número de entradas ignoradas é exibido
- **Links de assinatura incompletos são reconhecidos**: um link sem https:// não gera mais um erro confuso
- **Os serviços do Google passam pelo proxy**: Google Play, a busca e outros domínios do Google não saem mais direto como se fossem sites chineses; os conjuntos de regras incluídos são os de 30 de dezembro e buscam atualizações logo após a instalação
- **Latência dos nós mais precisa (iPhone, Android)**: as páginas inicial, de políticas e de proxy usam os mesmos resultados, então menos nós aparecem como não testados por engano; após redefinir as políticas, os conjuntos de regras não aparecem mais como não baixados
- **Conjuntos de regras agora ficam nas classes de tráfego**: as predefinidas, as suas e as de assinaturas estão em uma só lista, usada também pelas políticas; as entradas da página Políticas no celular ocupam toda a largura
- **As dicas de segundo plano no Android seguem a marca do celular**; os ícones do GitHub, X e Telegram em Ferramentas agora abrem no iPhone
- **Android**: menos quedas em segundo plano, sem falso “não conectado” nem rede errada ao trocar de rede, e um guia de configurações de segundo plano
- **Windows**: corrigidas as conexões em tempo real que falhavam em alguns sites com o proxy do sistema ligado
- **OpenWrt**: ao conectar e no diagnóstico de rede, há um aviso se um plugin de proxy desativado ainda disputa o tráfego
- **iPhone / iPad**: corrigida a queda da VPN ao testar muitos nós; é possível salvar até 1000 nós. Disponível na nova versão do TestFlight

**Se você já tem a 1.0.12**, não verá aviso de atualização: baixe e instale de novo. No Windows, execute o instalador; no macOS e no Android, instale por cima da versão anterior; no OpenWrt, os passos abaixo fazem a atualização; no Ubuntu / Debian use `sudo apt install --reinstall ./Airlane_1.0.12_amd64.deb` e no Fedora `sudo dnf reinstall ./Airlane-1.0.12-1.x86_64.rpm`. Relate qualquer problema.

### Atualização de 30 de dezembro (Windows, macOS, Linux, OpenWrt, Android)

Todos os pacotes foram recompilados e continuam na versão 1.0.12.

- **O IPv6 pode ser bloqueado, e vem bloqueado por padrão**: seu endereço IPv6 real não contorna o proxy e nós sem IPv6 não atrapalham. Altere em Configurações → Rede (no Android: Ferramentas → Configurações → Proteção contra vazamentos). Após atualizar, o IPv6 fica bloqueado, a menos que você tenha escolhido capturá-lo
- **Portas ocupadas são trocadas automaticamente**: se outro programa usar 7890, 9090 ou outra porta necessária, o AirLane escolhe uma livre e avisa. A porta da API do núcleo agora pode ser alterada nas configurações
- **Tráfego diário mais preciso**: o cálculo usa os totais do núcleo, e conexões muito curtas não se perdem
- **Contagem de correspondências mais precisa**: cada política conta as suas por dia; o botão de limpeza não apaga mais classes com várias condições em uso e pede confirmação
- **O Android também conta em segundo plano**: o tráfego usado em segundo plano é somado e o tempo de conexão não zera se o sistema fechar o app
- **OpenWrt**: configurações de DNS deixadas por outro plugin de proxy não impedem mais a resolução de nomes

### Importação de assinaturas

- **Suporte a AnyTLS**: importe de links, Base64, Clash, sing-box e Surge
- **Mais protocolos**: WireGuard, Snell (v4 / v5 / v6), SSH, proxy HTTPS, Shadowsocks + ShadowTLS e Tailscale de assinaturas sing-box
- **Nomes de usuário preservados**: nós HTTP, SOCKS5 e semelhantes com conta em assinaturas Clash e sing-box são importados por completo
- **Nós ignorados são explicados**: você vê quantos nós incompatíveis ou incompletos foram ignorados e qual é o protocolo
- **Nomes de nós mais claros**: assinaturas sing-box mostram o nome dado pelo provedor em vez de “endereço:porta”

### Políticas e saídas

- **Região por política**: escolha Hong Kong, Japão, EUA e outros grupos de saída na página de proxies, sem editar a política
- **Lista de saídas mais clara**: só aparecem os grupos que têm efeito; o “nó padrão” fica oculto e o modo global mostra a “saída global”

### Correções

- A política de reserva ignorava o grupo de saída, e o tráfego sem regra continuava pela saída anterior
- No celular, as chaves de Fake-IP e DNS nacional/estrangeiro não respondiam

As mudanças da 1.0.11 estão na [versão anterior](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.11-beta).

## Instalação

- Windows: execute `Airlane_1.0.12_x64-setup.exe`; o instalador não tem assinatura de código, então clique em "Executar assim mesmo" se o SmartScreen bloquear
- macOS: abra o DMG e arraste o Airlane para Aplicativos
- Ubuntu / Debian: `sudo apt install ./Airlane_1.0.12_amd64.deb`
- Fedora: `sudo dnf install ./Airlane-1.0.12-1.x86_64.rpm`
- OpenWrt: copie antes o arquivo para `/tmp`; `uname -m` mostra a CPU
  - 22.03 – 24.10: `opkg update && opkg install /tmp/airlane_1.0.12_openwrt_x86_64.ipk`
  - 25.12+: `apk update && apk add --allow-untrusted /tmp/airlane_1.0.12_openwrt_x86_64.apk`
  - depois abra Services → AirLane no LuCI
- Android: baixe e instale o `.apk`; se a assinatura não coincidir com a versão instalada, desinstale-a primeiro
- iPhone / iPad: instale o app [TestFlight](https://apps.apple.com/app/testflight/id899247664) da Apple, abra o [link do beta](https://testflight.apple.com/join/8zT3f2ps) no aparelho e toque em Aceitar e Instalar

## Limitações conhecidas

- A versão para Windows não tem assinatura de código e o APK do Android usa um certificado de depuração
- A instalação do `.rpm` para ARM não foi testada; as versões aarch64 e armv7 do OpenWrt só foram iniciadas em emulação, não em roteadores reais
- OpenWrt: se o núcleo falhar, a rede local volta à conexão direta e o proxy não se reconecta sozinho

As capturas de tela e os hashes SHA-256 estão na [página da versão](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.12-beta).
