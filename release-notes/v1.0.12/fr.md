# Airlane v1.0.12 Beta

[简体中文](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.12-beta) · [English](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/en.md) · [Русский](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/ru.md) · [فارسی](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/fa.md) · [Español](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/es.md) · **Français** · [Português](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/pt.md)

**Découvrez AirLane, un client proxy à routage sélectif pour toutes les plateformes** : Android, iOS, Windows, macOS, Linux et routeurs OpenWrt.

Téléphone, ordinateur et routeur demandent souvent des clients proxy différents, aux fonctions et à la qualité inégales, avec une configuration fastidieuse à refaire sur chaque appareil. AirLane veut régler ce problème : un seul client complet pour toutes les plateformes, une expérience cohérente et une configuration synchronisée dans le cloud.

- **Identique partout** : les mêmes fonctions de routage sur les six plateformes ; en apprendre une, c'est les connaître toutes
- **Configuration synchronisée dans le cloud** : configurez un appareil, sauvegardez dans le cloud, puis restaurez sur les autres avec le même compte
- **Aucun fichier de configuration à écrire** : importez un abonnement, puis choisissez dans l'interface la route pour l'IA, le streaming ou les jeux
- **Outils intégrés** : choix automatique de la route, bascule en cas de panne, traçage de route, test de déblocage, test de fuite et diagnostic réseau

> **AirLane 1.0.12 Beta est disponible.** Les abonnements acceptent davantage de protocoles et vous pouvez choisir une région pour chaque stratégie. macOS, Linux, OpenWrt, Windows et Android sont tous à jour. Vos questions et suggestions sont les bienvenues : [ouvrez un ticket sur GitHub](https://github.com/MirrorGroup/AirLane-releases/issues) ou rejoignez notre [groupe Telegram](https://t.me/airlanecloud).

Site officiel : [airlane.cloud](https://www.airlane.cloud/en) · Page de téléchargement officielle : [airlane.cloud/download](https://www.airlane.cloud/en/download)

## Téléchargement

| Plateforme | Fichier |
| --- | --- |
| Windows 10/11 (64-bit) | [.exe (recommandé)](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_x64-setup.exe) · [.msi](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_x64_en-US.msi) |
| macOS 10.15+ (Intel / Apple silicon) | [.dmg](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_universal.dmg) |
| Android 8.0+ (64-bit) | [.apk](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_android_arm64.apk) |
| Ubuntu 22.04+ / Debian 12+ | [.deb x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_amd64.deb) · [.deb ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_arm64.deb) |
| Fedora | [.rpm x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane-1.0.12-1.x86_64.rpm) · [.rpm ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane-1.0.12-1.aarch64.rpm) |
| OpenWrt 22.03 ~ 24.10 | .ipk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_x86_64.ipk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_aarch64.ipk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_armv7.ipk) |
| OpenWrt 25.12+ | .apk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_x86_64.apk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_aarch64.apk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_armv7.apk) |
| iPhone / iPad (iOS 16+) | [Bêta publique sur TestFlight](https://testflight.apple.com/join/8zT3f2ps) |

Les fichiers `.apk` pour OpenWrt sont destinés aux routeurs, pas aux téléphones Android.

## Nouveautés depuis la 1.0.11

### Dernière mise à jour : modification des nœuds, plus de jeux de règles, moins de coupures

Tous les paquets ont de nouveau été recompilés et restent en version 1.0.12.

- **Modifiez les nœuds ajoutés à la main** : nom, serveur, port, identifiants, transport et TLS des nœuds ajoutés par lien, code QR, proxy web ou WireGuard, et suppression à l'unité sur téléphone ; les nœuds d'un abonnement ne sont pas modifiables
- **Plus de jeux de règles prêts à l'emploi, mis à jour en ligne** : nouveaux jeux pour Google, Microsoft, Apple, l'Iran, la Russie et d'autres ; sur téléphone, on peut chercher et en ajouter plusieurs à la fois
- **Les stratégies intégrées restent actives après un import** : celles de l'abonnement sont enregistrées comme modèle à activer quand vous le souhaitez ; l'import indique combien de règles il contient et combien sont utilisables
- **Conversion plus complète des jeux de règles Clash** : davantage de formats sont pris en charge et le nombre d'entrées ignorées est affiché
- **Liens d'abonnement incomplets reconnus** : un lien sans https:// ne provoque plus d'erreur obscure
- **Les services Google passent par le proxy** : Google Play, la recherche et les autres domaines Google ne sont plus joints en direct comme des sites chinois ; les jeux de règles intégrés datent du 30 décembre et cherchent des mises à jour peu après l'installation
- **Latence des nœuds plus fiable (iPhone, Android)** : les pages d'accueil, de stratégies et de proxy partagent les mêmes résultats, moins de nœuds sont donc indiqués à tort comme non testés ; après une réinitialisation des stratégies, les jeux de règles ne sont plus indiqués comme non téléchargés
- **Les jeux de règles rejoignent les classes de trafic** : les classes prédéfinies, les vôtres et celles des abonnements sont dans une seule liste, où les stratégies puisent ; les entrées de la page Stratégies du téléphone occupent toute la largeur
- **Les conseils d’arrière-plan sur Android s’adaptent à la marque du téléphone** ; les icônes GitHub, X et Telegram des Outils s’ouvrent désormais sur iPhone
- **Android** : moins de coupures en arrière-plan, plus de faux « non connecté » ni de mauvais réseau après un changement, et un guide des réglages d'arrière-plan
- **Windows** : correction des connexions en temps réel qui échouaient sur certains sites avec le proxy système activé
- **OpenWrt** : à la connexion et dans le diagnostic réseau, un avertissement s'affiche si un plugin de proxy désactivé capte encore le trafic
- **iPhone / iPad** : correction de la coupure du VPN lors du test de nombreux nœuds ; jusqu'à 1000 nœuds peuvent être enregistrés. Disponible dans la nouvelle version TestFlight

**Si vous avez déjà la 1.0.12**, aucune notification n'apparaîtra : téléchargez et réinstallez. Sur Windows, lancez l'installateur ; sur macOS et Android, installez par-dessus l'ancienne version ; sur OpenWrt, les étapes ci-dessous la mettent à jour ; sur Ubuntu / Debian, utilisez `sudo apt install --reinstall ./Airlane_1.0.12_amd64.deb`, sur Fedora `sudo dnf reinstall ./Airlane-1.0.12-1.x86_64.rpm`. Signalez-nous tout problème.

### Mise à jour du 30 décembre (Windows, macOS, Linux, OpenWrt, Android)

Tous les paquets ont été recompilés et restent en version 1.0.12.

- **L'IPv6 peut être bloqué, et l'est par défaut** : votre adresse IPv6 réelle ne contourne pas le proxy et les nœuds sans IPv6 ne posent pas de problème. Réglable dans Réglages → Réseau (sur Android : Outils → Réglages → Protection contre les fuites). Après la mise à jour, l'IPv6 est bloqué sauf si vous aviez choisi de le capter
- **Les ports occupés sont remplacés automatiquement** : si un autre programme utilise 7890, 9090 ou un autre port nécessaire, AirLane en prend un libre et vous prévient. Le port de l'API du noyau est désormais modifiable dans les réglages
- **Trafic du jour plus précis** : le calcul suit les totaux du noyau, les connexions très courtes ne sont plus oubliées
- **Compteurs de correspondances plus précis** : chaque stratégie compte les siennes par jour ; le bouton de nettoyage ne supprime plus les classes à plusieurs conditions encore utilisées et demande confirmation
- **Android compte aussi en arrière-plan** : le trafic utilisé en arrière-plan est ajouté et la durée de connexion ne repart plus de zéro si le système ferme l'app
- **OpenWrt** : les réglages DNS laissés par un autre plugin de proxy n'empêchent plus la résolution des noms

### Import d'abonnements

- **Prise en charge d'AnyTLS** : import depuis les liens, Base64, Clash, sing-box et Surge
- **Davantage de protocoles** : WireGuard, Snell (v4 / v5 / v6), SSH, proxy HTTPS, Shadowsocks + ShadowTLS, et Tailscale depuis les abonnements sing-box
- **Noms d'utilisateur conservés** : les nœuds HTTP, SOCKS5 et similaires avec compte des abonnements Clash et sing-box sont importés en entier
- **Nœuds ignorés expliqués** : vous voyez combien de nœuds incompatibles ou incomplets ont été ignorés, et leur protocole
- **Noms de nœuds plus clairs** : les abonnements sing-box affichent le nom du fournisseur au lieu de « adresse:port »

### Stratégies et sorties

- **Une région par stratégie** : choisissez Hong Kong, le Japon, les États-Unis et d'autres groupes de sortie sur la page des proxys, sans modifier la stratégie
- **Liste des sorties plus claire** : seuls les groupes réellement utilisés sont affichés ; le « nœud par défaut » est masqué et le mode global affiche la « sortie globale »

### Corrections

- La stratégie de repli ignorait son groupe de sortie, et le trafic sans règle gardait l'ancienne sortie
- Sur téléphone, les interrupteurs Fake-IP et DNS national/étranger ne réagissaient pas

Les changements de la 1.0.11 sont sur la [page de la version précédente](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.11-beta).

## Installation

- Windows : lancez `Airlane_1.0.12_x64-setup.exe` ; l'installateur n'est pas signé, cliquez sur « Exécuter quand même » si SmartScreen le bloque
- macOS : ouvrez le DMG et glissez Airlane dans Applications
- Ubuntu / Debian : `sudo apt install ./Airlane_1.0.12_amd64.deb`
- Fedora : `sudo dnf install ./Airlane-1.0.12-1.x86_64.rpm`
- OpenWrt : copiez d'abord le fichier dans `/tmp` ; `uname -m` indique le processeur
  - 22.03 – 24.10 : `opkg update && opkg install /tmp/airlane_1.0.12_openwrt_x86_64.ipk`
  - 25.12+ : `apk update && apk add --allow-untrusted /tmp/airlane_1.0.12_openwrt_x86_64.apk`
  - puis ouvrez Services → AirLane dans LuCI
- Android : téléchargez et installez le `.apk` ; si la signature ne correspond pas à la version installée, désinstallez-la d'abord
- iPhone / iPad : installez l'app [TestFlight](https://apps.apple.com/app/testflight/id899247664) d'Apple, puis ouvrez le [lien de la bêta](https://testflight.apple.com/join/8zT3f2ps) sur l'appareil et touchez Accepter puis Installer

## Limites connues

- La version Windows n'est pas signée et l'APK Android utilise un certificat de débogage
- L'installation du `.rpm` ARM n'a pas été testée ; les versions OpenWrt aarch64 et armv7 n'ont été démarrées qu'en émulation, pas sur de vrais routeurs
- OpenWrt : si le noyau plante, le réseau local repasse en connexion directe et le proxy ne se reconnecte pas tout seul

Les captures d'écran et les sommes SHA-256 sont sur la [page de la version](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.12-beta).
