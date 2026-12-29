# Airlane v1.0.11 Beta

[简体中文](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.11-beta) · [English](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/en.md) · [Русский](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/ru.md) · [فارسی](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/fa.md) · [Español](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/es.md) · **Français** · [Português](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/pt.md)

**Découvrez AirLane, un client proxy à routage sélectif pour toutes les plateformes** : Android, iOS, Windows, macOS, Linux et routeurs OpenWrt.

Téléphone, ordinateur et routeur demandent souvent des clients proxy différents, aux fonctions et à la qualité inégales, avec une configuration fastidieuse à refaire sur chaque appareil. AirLane veut régler ce problème : un seul client complet pour toutes les plateformes, une expérience cohérente et une configuration synchronisée dans le cloud.

- **Identique partout** : les mêmes fonctions de routage sur les six plateformes ; en apprendre une, c'est les connaître toutes
- **Configuration synchronisée dans le cloud** : configurez un appareil, sauvegardez dans le cloud, puis restaurez sur les autres avec le même compte
- **Aucun fichier de configuration à écrire** : importez un abonnement, puis choisissez dans l'interface la route pour l'IA, le streaming ou les jeux
- **Outils intégrés** : choix automatique de la route, bascule en cas de panne, traçage de route, test de déblocage, test de fuite et diagnostic réseau

> **Bienvenue dans la bêta.** Nous avons testé et essayé les fonctions principales sur toutes les plateformes. Vos questions et suggestions sont les bienvenues : [ouvrez un ticket sur GitHub](https://github.com/MirrorGroup/AirLane-releases/issues) ou rejoignez notre [groupe Telegram](https://t.me/airlanecloud).

Site officiel : [airlane.cloud](https://www.airlane.cloud/en) · Page de téléchargement officielle : [airlane.cloud/download](https://www.airlane.cloud/en/download)

## Téléchargement

| Plateforme | Fichier |
| --- | --- |
| Windows 10/11 (64-bit), 1.0.10 | [.exe (recommandé)](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_x64-setup.exe) · [.msi](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_x64_en-US.msi) |
| macOS 10.15+ (Intel / Apple silicon) | [.dmg](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_universal.dmg) |
| Android 8.0+ (64-bit), 1.0.10 | [.apk](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_android_arm64.apk) |
| Ubuntu 22.04+ / Debian 12+ | [.deb x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_amd64.deb) · [.deb ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_arm64.deb) |
| Fedora | [.rpm x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane-1.0.11-1.x86_64.rpm) · [.rpm ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane-1.0.11-1.aarch64.rpm) |
| OpenWrt 22.03 ~ 24.10 | .ipk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_x86_64.ipk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_aarch64.ipk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_armv7.ipk) |
| OpenWrt 25.12+ | .apk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_x86_64.apk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_aarch64.apk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_armv7.apk) |
| iPhone / iPad | En bêta sur TestFlight, pas encore publique |

Windows et Android restent pour l'instant en 1.0.10.

Les fichiers `.apk` pour OpenWrt sont destinés aux routeurs, pas aux téléphones Android.

## Nouveautés depuis la 1.0.10

- **Usage réel sur l'accueil** : connexions et trafic sont comptés selon la sortie réellement utilisée, conservés après la fermeture d'une connexion et mis à jour pendant les longues sessions
- **Sortie visible en mode direct et global** : le mode direct affiche l'adresse publique et les adresses locales ; le mode global, le nœud actuel et son adresse publique, avec changement en un clic
- **Page des ensembles de règles repensée** : chaque liste indique son contenu, la route du trafic et la date de mise à jour, et peut servir à créer une classe de trafic
- **Menus mieux rangés** : instantanés, partage, chaîne de routage et simulation sont dans Outils ; l'analyse des correspondances est dans Analyses
- **Stratégies plus claires** : une stratégie avec groupe de sortie n'affiche que les nœuds réellement utilisés
- **macOS** : correction de l'erreur « noyau introuvable » en mode TUN et du proxy système ; nouvelle interface, comme sur Linux et OpenWrt
- **Statistiques plus justes** : le trafic direct sans règle n'est plus compté comme passant par le proxy

Les changements de la 1.0.10 sont sur la [page de la version précédente](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.10-beta).

## Installation

- Windows : lancez `Airlane_1.0.10_x64-setup.exe` ; la bêta n'est pas signée, cliquez sur « Exécuter quand même » si SmartScreen la bloque
- macOS : ouvrez le DMG et glissez Airlane dans Applications
- Ubuntu / Debian : `sudo apt install ./Airlane_1.0.11_amd64.deb`
- Fedora : `sudo dnf install ./Airlane-1.0.11-1.x86_64.rpm`
- OpenWrt : copiez d'abord le fichier dans `/tmp` ; `uname -m` indique le processeur
  - 22.03 – 24.10 : `opkg update && opkg install /tmp/airlane_1.0.11_openwrt_x86_64.ipk`
  - 25.12+ : `apk update && apk add --allow-untrusted /tmp/airlane_1.0.11_openwrt_x86_64.apk`
  - puis ouvrez Services → AirLane dans LuCI
- Android : téléchargez et installez le `.apk` ; si la signature ne correspond pas à la version installée, désinstallez-la d'abord

## Limites connues

- La version Windows n'est pas signée et l'APK Android utilise un certificat de débogage
- L'installation du `.rpm` ARM n'a pas été testée ; les versions OpenWrt aarch64 et armv7 n'ont été démarrées qu'en émulation, pas sur de vrais routeurs
- OpenWrt : si le noyau plante, le réseau local repasse en connexion directe et le proxy ne se reconnecte pas tout seul

Les captures d'écran et les sommes SHA-256 sont sur la [page de la version](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.11-beta).
