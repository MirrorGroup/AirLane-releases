# Airlane v1.0.10 Beta

[简体中文](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.10-beta) · [English](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/en.md) · [Русский](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/ru.md) · [فارسی](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/fa.md) · [Español](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/es.md) · **Français** · [Português](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/pt.md)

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
| Windows 10/11 (64-bit) | [.exe (recommandé)](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_x64-setup.exe) · [.msi](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_x64_en-US.msi) |
| macOS 10.15+ (Intel / Apple silicon) | [.dmg](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_universal.dmg) |
| Android 8.0+ (64-bit) | [.apk](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_android_arm64.apk) |
| Ubuntu 22.04+ / Debian 12+ | [.deb x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_amd64.deb) · [.deb ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_arm64.deb) |
| Fedora | [.rpm x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane-1.0.10-1.x86_64.rpm) · [.rpm ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane-1.0.10-1.aarch64.rpm) |
| OpenWrt 22.03 ~ 24.10 | .ipk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_x86_64.ipk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_aarch64.ipk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_armv7.ipk) |
| OpenWrt 25.12+ | .apk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_x86_64.apk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_aarch64.apk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_armv7.apk) |
| iPhone / iPad | En bêta sur TestFlight, pas encore publique |

Les fichiers `.apk` pour OpenWrt sont destinés aux routeurs, pas aux téléphones Android.

## Nouveautés depuis la 1.0.8

- **Nouvelle interface** pour les applications de bureau et la page de contrôle du routeur, utilisable aussi dans une fenêtre étroite ou le navigateur d'un téléphone
- **Sept langues** : chinois, anglais, russe, persan, espagnol, français et portugais
- **Règles d'automatisation** : changent la connexion, le mode proxy et le modèle de politiques selon le Wi-Fi, le type de réseau et l'heure (Pro)
- **Import des modèles refait** : les politiques de l'aperçu sont bien celles importées
- **Sauvegarde cloud plus complète** : restaure les nœuds, politiques, jeux de règles et modèles, y compris sur une autre plateforme
- **Mot de passe des sauvegardes** : chiffrez les sauvegardes cloud et WebDAV avec votre propre mot de passe, même nous ne pouvons pas les lire. Un mot de passe oublié est irrécupérable et, pour l'instant, ces sauvegardes ne se restaurent qu'avec les nouveaux paquets iOS, macOS, Linux et OpenWrt
- **Erreurs plus claires** : l'application explique pourquoi TUN ou le proxy système a échoué, et le diagnostic réseau donne des conseils par plateforme
- **macOS** : le service du noyau en arrière-plan se met à jour tout seul, sans redémarrage
- **Plus tolérant avec les nœuds imparfaits** : un nœud aux réglages inhabituels ou invalides est corrigé ou ignoré individuellement, sans empêcher toute la connexion de démarrer ; les plugins d'obfuscation Shadowsocks (obfs, v2ray-plugin) et le saut de ports Hysteria2 sont pris en charge (inclus dans les paquets iOS, macOS, Linux et OpenWrt)
- Suppression du compte depuis l'application ; le noyau est sing-box 1.14.11

## Installation

- Windows : lancez `Airlane_1.0.10_x64-setup.exe` ; la bêta n'est pas signée, cliquez sur « Exécuter quand même » si SmartScreen la bloque
- macOS : ouvrez le DMG et glissez Airlane dans Applications
- Ubuntu / Debian : `sudo apt install ./Airlane_1.0.10_amd64.deb`
- Fedora : `sudo dnf install ./Airlane-1.0.10-1.x86_64.rpm`
- OpenWrt : copiez d'abord le fichier dans `/tmp` ; `uname -m` indique le processeur
  - 22.03 – 24.10 : `opkg update && opkg install /tmp/airlane_1.0.10_openwrt_x86_64.ipk`
  - 25.12+ : `apk update && apk add --allow-untrusted /tmp/airlane_1.0.10_openwrt_x86_64.apk`
  - puis ouvrez Services → AirLane dans LuCI
- Android : téléchargez et installez le `.apk` ; si la signature ne correspond pas à la version installée, désinstallez-la d'abord

## Limites connues

- La version Windows n'est pas signée et l'APK Android utilise un certificat de débogage
- L'installation du `.rpm` ARM n'a pas été testée ; les versions OpenWrt aarch64 et armv7 n'ont été démarrées qu'en émulation, pas sur de vrais routeurs
- OpenWrt : si le noyau plante, le réseau local repasse en connexion directe et le proxy ne se reconnecte pas tout seul

Les captures d'écran et les sommes SHA-256 sont sur la [page de la version](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.10-beta).
