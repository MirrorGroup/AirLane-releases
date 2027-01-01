# Airlane v1.0.13 Beta

[简体中文](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.13-beta) · [English](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.13/en.md) · [Русский](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.13/ru.md) · [فارسی](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.13/fa.md) · [Español](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.13/es.md) · **Français** · [Português](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.13/pt.md)

**Découvrez AirLane, un client proxy à routage sélectif pour toutes les plateformes** : Android, iOS, Windows, macOS, Linux et routeurs OpenWrt.

Téléphone, ordinateur et routeur demandent souvent des clients proxy différents, aux fonctions et à la qualité inégales, avec une configuration fastidieuse à refaire sur chaque appareil. AirLane veut régler ce problème : un seul client complet pour toutes les plateformes, une expérience cohérente et une configuration synchronisée dans le cloud.

- **Identique partout** : les mêmes fonctions de routage sur les six plateformes ; en apprendre une, c'est les connaître toutes
- **Configuration synchronisée dans le cloud** : configurez un appareil, sauvegardez dans le cloud, puis restaurez sur les autres avec le même compte
- **Aucun fichier de configuration à écrire** : importez un abonnement, puis choisissez dans l'interface la route pour l'IA, le streaming ou les jeux
- **Outils intégrés** : choix automatique de la route, bascule en cas de panne, traçage de route, test de déblocage, test de fuite et diagnostic réseau

> **AirLane 1.0.13 Beta est disponible.** La répartition de charge utilise plusieurs nœuds à la fois, les sorties affichent la réputation de leur IP et les abonnements de plus de 1 000 nœuds ne figent plus l'application. Vos questions et suggestions sont les bienvenues : [ouvrez un ticket sur GitHub](https://github.com/MirrorGroup/AirLane-releases/issues) ou rejoignez notre [groupe Telegram](https://t.me/airlanecloud).

Site officiel : [airlane.cloud](https://www.airlane.cloud/en) · Page de téléchargement officielle : [airlane.cloud/download](https://www.airlane.cloud/en/download)

## Téléchargement

| Plateforme | Fichier |
| --- | --- |
| Windows 10/11 (64-bit) | [.exe (recommandé)](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane_1.0.13_x64-setup.exe) · [.msi](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane_1.0.13_x64_en-US.msi) |
| macOS 10.15+ (Intel / Apple silicon) | [.dmg](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane_1.0.13_universal.dmg) |
| Android 8.0+ (64-bit) | [.apk](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_android_arm64.apk) |
| Ubuntu 22.04+ / Debian 12+ | [.deb x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane_1.0.13_amd64.deb) · [.deb ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane_1.0.13_arm64.deb) |
| Fedora | [.rpm x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane-1.0.13-1.x86_64.rpm) · [.rpm ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane-1.0.13-1.aarch64.rpm) |
| OpenWrt 22.03 ~ 24.10 | .ipk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_openwrt_x86_64.ipk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_openwrt_aarch64.ipk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_openwrt_armv7.ipk) |
| OpenWrt 25.12+ | .apk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_openwrt_x86_64.apk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_openwrt_aarch64.apk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_openwrt_armv7.apk) |
| iPhone / iPad (iOS 16+) | [Bêta publique sur TestFlight](https://testflight.apple.com/join/8zT3f2ps) · actuellement 1.0.12 (40), mêmes fonctions |

Les fichiers `.apk` pour OpenWrt sont destinés aux routeurs, pas aux téléphones Android.

## Nouveautés depuis la 1.0.12

### Répartition de charge (Pro)

- **Plusieurs nœuds à la fois** : les stratégies et les pools de sorties ont un nouveau mode « Répartition de charge » qui répartit également les connexions sur 2, 4 ou 8 nœuds (4 par défaut), pratique pour les téléchargements et la vidéo
- **Seul le nœud en panne est remplacé** : les autres restent utilisés
- **On voit où vont les connexions** : l'accueil indique combien de nœuds sont utilisés ; sélectionnez la sortie pour voir les connexions et la latence de chacun
- **Quand l'utiliser** : les connexions à un même site sortent par des IP différentes, ce mode est donc déconseillé pour l'IA, les banques et les sites avec compte ; une connexion seule n'est pas plus rapide. Les rotations déjà configurées ne changent pas

### Nœuds, groupes et tests de vitesse

- **Plus de blocage avec plus de 1 000 nœuds** : l'interface reste réactive après l'import d'un gros abonnement et les listes défilent mieux
- **Tableau des nœuds sur téléphone** : pays, nom, protocole, latence, réputation et qualité ; touchez un en-tête pour trier
- **Progression du test sur téléphone** : le bouton éclair affiche l'avancement et permet d'arrêter ; à la fin, vous voyez combien de nœuds ont été testés, sont utilisables ou ont expiré. Chaque groupe peut être testé séparément
- **L'iPhone teste tous les nœuds** : le test s'effectue dans l'application, aucun nœud n'est plus ignoré faute de mémoire VPN
- **Intervalle de test par pool de sorties** : chaque groupe peut avoir le sien ou suivre le réglage global
- **Choix des nœuds par conditions (Pro)** : région, nom, abonnement, protocole, latence et réputation IP ; les membres suivent les mises à jour de l'abonnement. Possible aussi en modifiant une stratégie
- **Grands groupes plus légers** : chaque groupe de test automatique utilise au plus 100 candidats, en gardant d'abord les moins latents

### Réputation IP et accueil

- **« Santé de la sortie » devient « Réputation IP »** : consultez la note de l'IP de sortie actuelle et ouvrez le rapport complet
- **Réputation dans les listes de nœuds** : après un test manuel, les nœuds sont vérifiés un par un en arrière-plan et le résultat est conservé une semaine
- **Vous choisissez ce qui est vérifié** : dans l'économie d'énergie, tous les nœuds, seulement ceux utilisés, ou aucun. La requête passe par le nœud lui-même vers `ip.airlane.cloud`
- **IP de sortie et durée d'utilisation** : l'accueil affiche l'IP publique de chaque route et depuis combien de temps elle est utilisée
- **Clic sur une sortie à l'accueil (ordinateur)** : il la sélectionne et affiche sa réputation et sa qualité ; un second clic ouvre les détails

### Stratégies et classes de trafic

- **Tri par glisser sur téléphone** : touchez « Trier » dans la page des stratégies puis faites glisser ; sur ordinateur, les flèches fonctionnent aussi à priorité égale
- **Enregistrez vos modèles** : gardez les classes et stratégies actuelles comme modèle (1 dans l'offre gratuite, illimité avec Pro) ; les modèles importés et les vôtres peuvent être renommés
- **« Tous » dans les jeux de règles en ligne** : une seule liste, classée par catégorie
- **Classes prédéfinies dans les stratégies tierces** : les stratégies fournies par un abonnement peuvent aussi utiliser les classes d'AirLane et les conservent à la mise à jour du modèle
- **Téléchargement des jeux de règles plus fiable** : d'autres sources sont essayées si l'une est inaccessible ; les jeux non pris en charge ou inutilisés sont signalés au lieu d'apparaître toujours en échec
- **Éditeur de stratégie plus clair** : même ordre partout : nom, priorité, classe, action, mode de sélection de sortie, sortie
- **Découvrez les fonctions Pro** : l'offre gratuite permet de les ouvrir et de les régler ; la mise à niveau n'est proposée qu'à l'enregistrement

### Abonnements et import

- **Suspendre un abonnement** : ses nœuds ne participent plus aux connexions, aux tests ni au choix automatique, et il n'est plus mis à jour ; tout revient à la reprise
- **Modifier un abonnement** : nom, lien et fréquence de mise à jour ; si le nouveau lien échoue, les nœuds existants sont conservés
- **Importer un QR code depuis l'album (téléphone)** : l'image est lue sur l'appareil, sans accès à la caméra
- **Ports mieux lus** : les ports entre guillemets sont reconnus ; les nœuds au port invalide sont ignorés avec un message au lieu de passer discrètement à 443
- **« Ajouter un abonnement » est au-dessus de la liste (téléphone)** : plus besoin de défiler jusqu'en bas

### DNS

- **Le DNS pour la Chine peut suivre le système** : les domaines chinois utilisent le DNS du réseau actuel, y compris après un changement de réseau
- **Domaines du réseau interne** : les sites d'une entreprise ou d'une université utilisent le DNS du réseau actuel et une connexion directe ; écrivez `domaine=adresse DNS` pour en imposer un. Valable dans tous les modes de routage
- **DNS de secours pour les nœuds** : quand le DNS pour la Chine suit le système, les domaines des nœuds passent d'abord par un DNS public, puis par celui du réseau actuel après 2 secondes

### Sauvegarde et partage

- **Sauvegardes WebDAV et fichier complètes** : stratégies, classes, groupes et réglages ; WebDAV garde les 10 dernières copies par appareil et les anciennes sauvegardes restent utilisables
- **WebDAV et fichier sur téléphone** : sans compte AirLane
- **Partage de nœuds refait** : les liens suivent les formats courants des autres clients ; l'erreur de création et les QR codes absents sont corrigés

### Interface

- **Ordinateur plus épuré** : les barres de statistiques des pages proxys et stratégies, la vérification de configuration et le réseau Mesh ont disparu ; les modèles rejoignent la page des stratégies ; les champs de saisie ont de nouvelles couleurs
- **Téléphone** : les onglets du bas ouvrent toujours la page principale de leur section ; les titres de l'éditeur de stratégie ressortent mieux

### Corrections

- Les connexions directes à une IP s'affichaient vides ou « ? » ; elles montrent maintenant l'IP de destination et leur trafic est compté séparément
- Le noyau ne démarrait pas avec un intervalle de test supérieur à 30 minutes
- Le noyau ne démarrait pas si la sortie par défaut utilisait le basculement ou la répartition de charge
- Les pages des stratégies et des sorties affichaient des modes de sélection différents
- Sur iPhone, la durée de connexion revenait à zéro à la réouverture de l'application

### Mise à jour

- **Comment faire** : installez par-dessus l'ancienne version, la configuration est conservée. La recherche de mises à jour de la 1.0.12 trouve la nouvelle version
- **Ne revenez pas à une ancienne version** : les mots de passe des nœuds sont chiffrés autrement et convertis au premier démarrage ; la 1.0.12 et les versions antérieures ne peuvent pas les lire, il faudrait mettre à jour à nouveau les abonnements
- **iPhone / iPad** : la 1.0.13 attend la validation d'Apple ; TestFlight propose pour l'instant la 1.0.12 (40), avec les mêmes fonctions

Les changements de la 1.0.12 sont sur la [page de la version précédente](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.12-beta).

## Installation

- Windows : lancez `Airlane_1.0.13_x64-setup.exe` ; l'installateur n'est pas signé, cliquez sur « Exécuter quand même » si SmartScreen le bloque
- macOS : ouvrez le DMG et glissez Airlane dans Applications
- Ubuntu / Debian : `sudo apt install ./Airlane_1.0.13_amd64.deb`
- Fedora : `sudo dnf install ./Airlane-1.0.13-1.x86_64.rpm`
- OpenWrt : copiez d'abord le fichier dans `/tmp` ; `uname -m` indique le processeur
  - 22.03 – 24.10 : `opkg update && opkg install /tmp/airlane_1.0.13_openwrt_x86_64.ipk`
  - 25.12+ : `apk update && apk add --allow-untrusted /tmp/airlane_1.0.13_openwrt_x86_64.apk`
  - puis ouvrez Services → AirLane dans LuCI
- Android : téléchargez et installez le `.apk` ; si la signature ne correspond pas à la version installée, désinstallez-la d'abord
- iPhone / iPad : installez l'app [TestFlight](https://apps.apple.com/app/testflight/id899247664) d'Apple, puis ouvrez le [lien de la bêta](https://testflight.apple.com/join/8zT3f2ps) sur l'appareil et touchez Accepter puis Installer

## Limites connues

- La version Windows n'est pas signée et l'APK Android utilise un certificat de débogage
- L'installation du `.rpm` ARM n'a pas été testée ; les versions OpenWrt aarch64 et armv7 n'ont été démarrées qu'en émulation, pas sur de vrais routeurs
- OpenWrt : si le noyau plante, le réseau local repasse en connexion directe et le proxy ne se reconnecte pas tout seul

Les captures d'écran et les sommes SHA-256 sont sur la [page de la version](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.13-beta).
