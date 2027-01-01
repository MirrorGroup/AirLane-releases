# Airlane v1.0.13 Beta

[简体中文](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.13-beta) · [English](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.13/en.md) · [Русский](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.13/ru.md) · [فارسی](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.13/fa.md) · [Español](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.13/es.md) · [Français](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.13/fr.md) · **Português**

**Conheça o AirLane, um cliente proxy com roteamento seletivo para todas as plataformas**: Android, iOS, Windows, macOS, Linux e roteadores OpenWrt.

Celular, computador e roteador costumam exigir clientes proxy diferentes, com funções e qualidade desiguais e uma configuração trabalhosa que se repete em cada dispositivo. O AirLane quer resolver isso: um único cliente completo para todas as plataformas, com experiência consistente e configuração sincronizada na nuvem.

- **Igual em todo lugar**: as mesmas funções de roteamento nas seis plataformas; aprendeu uma, sabe usar todas
- **Configuração sincronizada na nuvem**: configure um dispositivo, faça o backup na nuvem e restaure nos outros com a mesma conta
- **Sem escrever arquivos de configuração**: importe uma assinatura e escolha na interface a rota para IA, streaming ou jogos
- **Ferramentas incluídas**: seleção automática de rota, failover, rastreamento de rota, teste de desbloqueio, teste de vazamento e diagnóstico de rede

> **O AirLane 1.0.13 Beta está disponível.** O balanceamento de carga usa vários nós ao mesmo tempo, as saídas mostram a reputação do IP e assinaturas com mais de 1.000 nós não travam mais o aplicativo. Perguntas e sugestões são bem-vindas: [abra uma issue no GitHub](https://github.com/MirrorGroup/AirLane-releases/issues) ou entre no nosso [grupo no Telegram](https://t.me/airlanecloud).

Site oficial: [airlane.cloud](https://www.airlane.cloud/en) · Página oficial de download: [airlane.cloud/download](https://www.airlane.cloud/en/download)

## Download

| Plataforma | Arquivo |
| --- | --- |
| Windows 10/11 (64-bit) | [.exe (recomendado)](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane_1.0.13_x64-setup.exe) · [.msi](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane_1.0.13_x64_en-US.msi) |
| macOS 10.15+ (Intel / Apple silicon) | [.dmg](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane_1.0.13_universal.dmg) |
| Android 8.0+ (64-bit) | [.apk](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_android_arm64.apk) |
| Ubuntu 22.04+ / Debian 12+ | [.deb x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane_1.0.13_amd64.deb) · [.deb ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane_1.0.13_arm64.deb) |
| Fedora | [.rpm x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane-1.0.13-1.x86_64.rpm) · [.rpm ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane-1.0.13-1.aarch64.rpm) |
| OpenWrt 22.03 ~ 24.10 | .ipk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_openwrt_x86_64.ipk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_openwrt_aarch64.ipk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_openwrt_armv7.ipk) |
| OpenWrt 25.12+ | .apk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_openwrt_x86_64.apk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_openwrt_aarch64.apk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_openwrt_armv7.apk) |
| iPhone / iPad (iOS 16+) | [Beta pública no TestFlight](https://testflight.apple.com/join/8zT3f2ps) · agora 1.0.12 (40), mesmos recursos |

Os arquivos `.apk` do OpenWrt são para roteadores, não para celulares Android.

## Novidades em relação à 1.0.12

### Balanceamento de carga (Pro)

- **Vários nós ao mesmo tempo**: as políticas e os grupos de saídas têm o novo modo “Balanceamento de carga”, que divide as conexões igualmente entre 2, 4 ou 8 nós (4 por padrão), bom para downloads e vídeo
- **Só o nó com falha é trocado**: se um parar de funcionar, os outros continuam em uso
- **Dá para ver aonde vai cada conexão**: a página inicial mostra quantos nós estão em uso; selecione a saída para ver as conexões e a latência de cada um
- **Quando usar**: as conexões com um mesmo site saem por IPs diferentes, por isso não é indicado para IA, bancos e outros sites com login; uma única conexão não fica mais rápida. As rotações já configuradas continuam iguais

### Nós, grupos e testes de velocidade

- **Sem travamentos com mais de 1.000 nós**: a interface continua respondendo depois de importar uma assinatura grande e as listas rolam melhor
- **Tabela de nós no celular**: país, nome, protocolo, latência, reputação e qualidade; toque em um título para ordenar
- **Progresso do teste no celular**: o botão do raio mostra o andamento e permite parar; no fim, você vê quantos nós foram testados, funcionam ou expiraram. Cada grupo pode ser testado separadamente
- **O iPhone testa todos os nós**: o teste roda dentro do aplicativo e nenhum nó é pulado por falta de memória da VPN
- **Intervalo de teste por grupo de saídas**: cada grupo pode ter o seu ou seguir o geral
- **Escolher nós por condições (Pro)**: região, nome, assinatura, protocolo, latência e reputação do IP; os membros acompanham a assinatura. Também disponível ao editar uma política
- **Grupos grandes mais leves**: cada grupo de teste automático usa no máximo 100 candidatos, priorizando os de menor latência

### Reputação do IP e página inicial

- **“Saúde da saída” agora é “Reputação do IP”**: veja a nota do IP de saída atual e abra o relatório completo
- **Reputação nas listas de nós**: após um teste manual, os nós são consultados um a um em segundo plano e o resultado vale por uma semana
- **Você escolhe o que consultar**: na economia de energia, selecione todos os nós, só os que estão em uso ou nenhum. A consulta passa pelo próprio nó até `ip.airlane.cloud`
- **IP de saída e tempo de uso**: a página inicial mostra o IP público de cada rota e há quanto tempo está em uso
- **Clique em uma saída na página inicial do computador**: primeiro seleciona e mostra a reputação e a qualidade; outro clique abre os detalhes

### Políticas e classes de tráfego

- **Ordenar arrastando no celular**: toque em “Ordenar” na página de políticas e arraste; no computador, as setas também funcionam com prioridades iguais
- **Salve seus modelos**: guarde as classes e políticas atuais como modelo (1 no plano gratuito, ilimitado no Pro); modelos importados e próprios podem ser renomeados
- **“Todos” nos conjuntos de regras online**: tudo em uma única lista, separado por categoria
- **Classes prontas em políticas de terceiros**: políticas que vêm com a assinatura também podem usar as classes do AirLane e as mantêm quando o modelo é atualizado
- **Download mais confiável dos conjuntos de regras**: outras fontes são tentadas quando uma não responde; conjuntos incompatíveis ou sem uso são identificados, em vez de aparecer sempre como falha
- **Editor de políticas mais claro**: a mesma ordem em todas as plataformas: nome, prioridade, classe, ação, modo de seleção de saída, saída
- **Veja os recursos Pro antes**: o plano gratuito pode abrir e ajustar; o upgrade só é pedido ao salvar

### Assinaturas e importação

- **Pausar uma assinatura**: seus nós ficam fora das conexões, dos testes e da seleção automática, e ela não é atualizada; ao retomar, tudo volta como antes
- **Editar uma assinatura**: nome, link e intervalo de atualização; se o novo link falhar, os nós existentes são mantidos
- **Importar QR code do álbum (celular)**: a imagem é lida no aparelho, sem acesso à câmera
- **Portas lidas corretamente**: portas entre aspas são reconhecidas; nós com porta inválida são pulados com aviso, em vez de virarem 443 sem avisar
- **“Adicionar assinatura” agora fica acima da lista (celular)**: não é mais preciso rolar até o fim

### DNS

- **O DNS para a China pode seguir o sistema**: domínios chineses usam o DNS da rede atual e acompanham a troca de rede
- **Domínios da rede interna**: sites da empresa ou da universidade usam o DNS da rede atual e conexão direta; escreva `domínio=endereço DNS` para definir um específico. Funciona em todos os modos de roteamento
- **DNS reserva para os nós**: quando o DNS para a China segue o sistema, os domínios dos nós são buscados primeiro em um DNS público e, após 2 segundos, no da rede atual

### Backup e compartilhamento

- **Backups completos em WebDAV e arquivo**: incluem políticas, classes, grupos e configurações; o WebDAV guarda as últimas 10 cópias de cada aparelho e backups antigos ainda podem ser restaurados
- **WebDAV e arquivo no celular**: sem precisar de conta AirLane
- **Compartilhamento de nós refeito**: os links usam formatos comuns a outros clientes; corrigidos o erro ao gerar e os QR codes que não apareciam

### Interface

- **Computador mais enxuto**: saíram as barras de estatísticas das páginas de proxies e políticas, a verificação de configuração e a rede Mesh; os modelos foram para a página de políticas; os campos de texto têm novas cores
- **Celular**: as abas inferiores sempre abrem a página principal da seção; os títulos do editor de políticas ficaram mais visíveis

### Correções

- Conexões diretas a um IP apareciam vazias ou como “?”; agora mostram o IP de destino e o tráfego é contado separadamente
- O núcleo não iniciava com intervalo de teste acima de 30 minutos
- O núcleo não iniciava quando a saída padrão usava failover ou balanceamento de carga
- As páginas de políticas e de saídas mostravam modos de seleção diferentes
- No iPhone, o tempo de conexão zerava ao reabrir o aplicativo

### Atualização

- **Como atualizar**: instale por cima da versão antiga; a configuração é mantida. A busca por atualizações na 1.0.12 encontra a nova versão
- **Não volte para uma versão antiga**: as senhas dos nós agora são criptografadas de outra forma e convertidas na primeira execução; a 1.0.12 e anteriores não conseguem lê-las, e seria preciso atualizar as assinaturas de novo
- **iPhone / iPad**: a 1.0.13 aguarda a análise da Apple; o TestFlight oferece agora a 1.0.12 (40), com os mesmos recursos

As mudanças da 1.0.12 estão na [versão anterior](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.12-beta).

## Instalação

- Windows: execute `Airlane_1.0.13_x64-setup.exe`; o instalador não tem assinatura de código, então clique em "Executar assim mesmo" se o SmartScreen bloquear
- macOS: abra o DMG e arraste o Airlane para Aplicativos
- Ubuntu / Debian: `sudo apt install ./Airlane_1.0.13_amd64.deb`
- Fedora: `sudo dnf install ./Airlane-1.0.13-1.x86_64.rpm`
- OpenWrt: copie antes o arquivo para `/tmp`; `uname -m` mostra a CPU
  - 22.03 – 24.10: `opkg update && opkg install /tmp/airlane_1.0.13_openwrt_x86_64.ipk`
  - 25.12+: `apk update && apk add --allow-untrusted /tmp/airlane_1.0.13_openwrt_x86_64.apk`
  - depois abra Services → AirLane no LuCI
- Android: baixe e instale o `.apk`; se a assinatura não coincidir com a versão instalada, desinstale-a primeiro
- iPhone / iPad: instale o app [TestFlight](https://apps.apple.com/app/testflight/id899247664) da Apple, abra o [link do beta](https://testflight.apple.com/join/8zT3f2ps) no aparelho e toque em Aceitar e Instalar

## Limitações conhecidas

- A versão para Windows não tem assinatura de código e o APK do Android usa um certificado de depuração
- A instalação do `.rpm` para ARM não foi testada; as versões aarch64 e armv7 do OpenWrt só foram iniciadas em emulação, não em roteadores reais
- OpenWrt: se o núcleo falhar, a rede local volta à conexão direta e o proxy não se reconecta sozinho

As capturas de tela e os hashes SHA-256 estão na [página da versão](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.13-beta).
