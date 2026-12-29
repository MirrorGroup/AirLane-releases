# Airlane v1.0.11 Beta

[简体中文](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.11-beta) · [English](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/en.md) · [Русский](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/ru.md) · [فارسی](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/fa.md) · [Español](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/es.md) · **Français** · [Português](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/pt.md)

**Découvrez AirLane, un client proxy à routage sélectif pour toutes les plateformes** : Android, iOS, Windows, macOS, Linux et routeurs OpenWrt.

Téléphone, ordinateur et routeur demandent souvent des clients proxy différents, aux fonctions et à la qualité inégales, avec une configuration fastidieuse à refaire sur chaque appareil. AirLane veut régler ce problème : un seul client complet pour toutes les plateformes, une expérience cohérente et une configuration synchronisée dans le cloud.

- **Identique partout** : les mêmes fonctions de routage sur les six plateformes ; en apprendre une, c'est les connaître toutes
- **Configuration synchronisée dans le cloud** : configurez un appareil, sauvegardez dans le cloud, puis restaurez sur les autres avec le même compte
- **Aucun fichier de configuration à écrire** : importez un abonnement, puis choisissez dans l'interface la route pour l'IA, le streaming ou les jeux
- **Outils intégrés** : choix automatique de la route, bascule en cas de panne, traçage de route, test de déblocage, test de fuite et diagnostic réseau

> **AirLane 1.0.11 Beta est officiellement disponible**, avec toutes les plateformes sur la même version. Si vous aviez déjà installé la 1.0.11, téléchargez-la et réinstallez-la : le numéro de version est identique, l'application ne vous préviendra pas. Nous avons testé et essayé les fonctions principales sur toutes les plateformes. Vos questions et suggestions sont les bienvenues : [ouvrez un ticket sur GitHub](https://github.com/MirrorGroup/AirLane-releases/issues) ou rejoignez notre [groupe Telegram](https://t.me/airlanecloud).

Site officiel : [airlane.cloud](https://www.airlane.cloud/en) · Page de téléchargement officielle : [airlane.cloud/download](https://www.airlane.cloud/en/download)

## Téléchargement

| Plateforme | Fichier |
| --- | --- |
| Windows 10/11 (64-bit) | [.exe (recommandé)](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_x64-setup.exe) · [.msi](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_x64_en-US.msi) |
| macOS 10.15+ (Intel / Apple silicon) | [.dmg](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_universal.dmg) |
| Android 8.0+ (64-bit) | [.apk](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_android_arm64.apk) |
| Ubuntu 22.04+ / Debian 12+ | [.deb x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_amd64.deb) · [.deb ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_arm64.deb) |
| Fedora | [.rpm x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane-1.0.11-1.x86_64.rpm) · [.rpm ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane-1.0.11-1.aarch64.rpm) |
| OpenWrt 22.03 ~ 24.10 | .ipk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_x86_64.ipk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_aarch64.ipk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_armv7.ipk) |
| OpenWrt 25.12+ | .apk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_x86_64.apk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_aarch64.apk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_armv7.apk) |
| iPhone / iPad | En bêta sur TestFlight, pas encore publique |

Les fichiers `.apk` pour OpenWrt sont destinés aux routeurs, pas aux téléphones Android.

## Nouveautés depuis la 1.0.10

### Interface et apparence

- **Nouvelle interface de bureau** : mise en page, typographie et cartes repensées. Elle arrive sur macOS et s'améliore sur Linux et OpenWrt
- **Réglages dès l'accueil** : mode règles, global ou direct, proxy système et TUN s'appliquent aussitôt, sans reconnexion
- **Apparence personnalisable** : couleurs de thème ou couleur libre, quatre styles (doux, ambiant, vif, mono) et mode noir pur pour écrans OLED
- **Guide de bienvenue** : affiché une fois après l'installation de chaque nouvelle version, il explique le tri et la route du trafic ; à la première utilisation, il aide aussi à ajouter un abonnement ou à restaurer une sauvegarde
- **Couleurs de latence réglables** : à vous de fixer les seuils vert, jaune et rouge

### Données de l'accueil

- **Usage exact par route** : connexions et trafic sont comptés selon la sortie réelle ; une route active n'affiche plus 0
- **Le trafic reste compté après la fermeture d'une connexion** et se met à jour pendant les longues sessions ; les connexions actives ne sont plus plafonnées à 200
- **Le mode direct** affiche l'adresse publique, le lieu, le fournisseur et les adresses locales
- **Le mode global** affiche le nœud actuel, son adresse publique, la latence et le trafic ; cliquez sur un nœud pour changer
- **Votre adresse s'affiche d'abord en IPv4**, et non sous forme de longue chaîne IPv6 ; les réseaux uniquement IPv6 affichent toujours l'IPv6

### Abonnements et sorties

- **La mise à jour d'un abonnement le synchronise vraiment** : nœuds ajoutés, modifiés et retirés, avec leur nombre
- **Vos réglages sont conservés** : sorties choisies, groupes et chaînes restent valides, les groupes régionaux gardent mode et sélection
- **Les nœuds existants sont protégés** si le fournisseur renvoie un abonnement vide
- **Sorties d'autres abonnements** : leurs nœuds sont classés par source et sélectionnables directement

### Stratégies et ensembles de règles

- **Page des ensembles de règles repensée** : classement par source, contenu, route des correspondances et date de mise à jour
- **Trois façons d'en ajouter** : prêts à l'emploi, par URL (.list / .txt / .srs, mise à jour quotidienne) ou les vôtres ; plusieurs à la fois, ou pour créer une classe de trafic
- **En cas d'échec de mise à jour**, l'effet et la solution sont expliqués ; avant suppression, vous voyez où la liste sert
- **Les stratégies n'affichent que les nœuds réellement utilisés** : le groupe de sortie prime, et les changements touchant d'autres stratégies sont à confirmer

### Outils et analyses

- **Page Outils repensée** : 13 outils en trois cartes (routage, tests, configuration), chacun avec une icône et une courte description ; on passe d'un outil à l'autre du même groupe sans revenir en arrière
- Instantanés, partage et export, chaîne de routage, simulation et chemin de transfert sont dans Outils ; l'analyse des correspondances est dans Analyses
- Les onglets Stratégies et Proxys suivent l'ordre d'utilisation

### Corrections

- macOS : le mode TUN ne démarrait pas (« noyau introuvable »)
- macOS : le proxy système cessait de fonctionner en passant du Wi-Fi au câble ; il suit maintenant le réseau et signale les échecs
- L'ajout d'un ensemble de règles échouait toujours
- Le mode global restait en direct avec certains modèles importés
- Le trafic direct sans règle était compté comme proxy et Analyses pouvait compter le trafic deux fois
- Texte superposé dans la carte de trafic en fenêtre étroite

Les changements de la 1.0.10 sont sur la [page de la version précédente](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.10-beta).

## Installation

- Windows : lancez `Airlane_1.0.11_x64-setup.exe` ; l'installateur n'est pas signé, cliquez sur « Exécuter quand même » si SmartScreen le bloque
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
