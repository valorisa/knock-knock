# Knock-Knock : regardez les bots tenter de s'introduire !

> Traduction française du [README.md](README.md) d'origine.
> Guides en français : [ajouter un protocole local](docs/LOCAL_EXTENSIONS_fr.md) · [utilisation sur Termux (Android)](docs/TERMUX_fr.md)

![Démo de Knock-Knock](static/demo.gif)

[![Démo en direct](https://img.shields.io/badge/LIVE-DEMO-brightgreen?style=for-the-badge)](https://knock-knock.net)

**Démo en direct :** https://knock-knock.net &nbsp;|&nbsp; **Tutoriel en direct :** https://knock-knock.net/summary

Knock-Knock est un honeypot multi-protocoles doté d'un tableau de bord d'attaques animé en direct, d'une prise en charge intégrée des principaux protocoles Internet, d'une architecture extensible pour ajouter les vôtres, et d'une base de renseignement sur les menaces qui alimente un flux public de liste de blocage d'IP.

_**Observez** les bots qui tentent de pénétrer des serveurs Internet non protégés, dans ce tableau de bord riche en informations ! **Découvrez** les pays d'origine les plus fréquents ! **Soyez choqué** par les noms d'utilisateur et mots de passe les plus courants ! **Moquez-vous** des pires FAI et adresses IP ! **Découvrez** pourquoi les bots choisissent ces noms d'utilisateur et mots de passe !_

_**Admirez** les globes en rotation ! Attendez, l'un de ces globes est aussi une carte de chaleur, comment est-ce possible ? **Cliquez** sur l'icône du haut-parleur pour entendre un compteur Geiger virtuel mesurer ce que l'on appelle **le rayonnement de fond d'Internet !**_

_**Consultez** les tentatives d'intrusion en cours et des statistiques historiques fascinantes, dans une série de panneaux dynamiques, instructifs et attrayants ! **Observez** des bots attaquer via SSH, Telnet, FTP, RDP, SMB, SIP, HTTP et SMTP. **Tant, tant de protocoles !** Quoi ? Vous voulez aussi plus de serveurs ? **Recevez** les attaques de plusieurs serveurs, et les données arriveront si vite que la tête vous tournera, comme le globe !_

Rendez-vous sur https://knock-knock.net, ou installez-le sur votre propre serveur. Ne vous inquiétez pas : ces bots peuvent frapper, mais ils ne peuvent pas entrer !

## Captures d'écran

**Ordinateur**

<p align="center">
  <img src="pix/DesktopView.jpg" alt="Tableau de bord Knock-Knock sur ordinateur" width="900" />
</p>

**Mobile (panneaux en carrousel)**

<p align="center">
  <img src="pix/Mobile_Feed.png" alt="Flux mobile" width="210" />
  <img src="pix/Mobile_Globe.png" alt="Globe mobile" width="210" />
  <img src="pix/Mobile_User.png" alt="Noms d'utilisateur mobile" width="210" />
</p>
<p align="center">
  <img src="pix/Mobile_Passwd.png" alt="Mots de passe mobile" width="210" />
  <img src="pix/Mobile_Stats.png" alt="Statistiques mobile" width="210" />
  <img src="pix/Mobile_Trivia.png" alt="Anecdotes mobile" width="210" />
</p>

## Fonctionnalités

- **Multi-protocoles :** consultez les attaques sur tous les protocoles (SSH, Telnet, FTP, RDP, SMB, SIP, HTTP, SMTP), ou sélectionnez un protocole précis.
- **Extensible :** chaque protocole est un module autonome, de sorte que de nouveaux honeypots s'intègrent directement au tableau de bord. MQTT, Node-RED, Modbus, S7 et SNMP sont déjà fournis en plus des huit protocoles de base, et vous pouvez définir et ajouter les vôtres.
- **Flux en direct :** un flux en temps réel des bots qui attaquent le serveur (les « knocks »). Il indique la localisation, le nom d'utilisateur, le mot de passe, le FAI, l'IP et le protocole.
- **Vue globe :** un globe 3D montrant la localisation du dernier knock. Six styles de globe sont disponibles, dont une carte de chaleur en relief des pays les plus offensifs.
- **Localisation :** les pays ayant le plus grand nombre de knocks.
- **Utilisateur :** les noms d'utilisateur les plus populaires essayés par les bots.
- **Mot de passe :** les mots de passe les plus courants essayés.
- **FAI :** le mur de la honte des FAI.
- **IP :** les adresses IP les plus offensives.
- **Dernier :** compteurs et classements du pays, de l'utilisateur, du mot de passe, du FAI et de l'IP du dernier knock.
- **Statistiques :** la fréquence relative des protocoles et, en cas d'agrégation, la fréquence des knocks provenant des serveurs participants.
- **Anecdotes :** découvrez pourquoi un nom d'utilisateur ou un mot de passe a pu être choisi.
- **Blagues :** quelques très mauvaises blagues « toc toc ».
- **Liste de blocage d'IP :** un [flux public de menaces](https://knock-knock.net/blocklist) d'IP d'attaquants, régénéré toutes les heures, avec des recettes prêtes à l'emploi pour CSF / CrowdSec / ipset / nftables / pfSense.

## Fonctionnement

- Écoute sur les ports des protocoles et capture tout le trafic non sollicité.
- Enrichit les IP des attaquants avec la géolocalisation (ville, pays, FAI, ASN).
- Diffuse les événements en direct vers le tableau de bord via WebSockets.
- Peut transmettre les knocks de plusieurs serveurs honeypot vers un tableau de bord agrégateur unique.
- Tient à jour des classements et des statistiques (principaux pays, utilisateurs, mots de passe, FAI).
- Fonctionne bien sur ordinateur et sur mobile, avec un carrousel que l'on fait glisser.

## Comment fonctionne le site public

Le site [knock-knock.net](https://knock-knock.net) est une instance publique de Knock-Knock : un tableau de bord qui affiche en direct ce que reçoivent des serveurs honeypot volontairement exposés sur Internet.

### Principe

Des serveurs laissés sans protection écoutent sur les ports de plusieurs protocoles (SSH, Telnet, FTP, RDP, SMB, SIP, HTTP, SMTP). Des bots automatiques les trouvent et tentent de s'y connecter avec des noms d'utilisateur et des mots de passe courants. Ils n'entrent jamais : le honeypot simule un service, enregistre la tentative, puis la refuse. Chaque tentative enregistrée s'appelle un « knock ».

### Plusieurs serveurs, un seul tableau de bord

Le site public ne repose pas sur une seule machine. Plusieurs serveurs honeypot, placés dans différentes villes du monde, transmettent leurs knocks à un tableau de bord central qui les agrège. Chaque knock du flux indique le serveur qui l'a reçu (« reported by »), et le panneau Statistiques montre la part de chaque serveur source. Une installation personnelle, comme celle décrite dans [docs/TERMUX_fr.md](docs/TERMUX_fr.md), fonctionne avec un seul serveur, mais peut aussi transmettre ses knocks à un tableau de bord agrégateur.

### Rôle de chaque panneau

- **Flux en direct :** chaque knock au moment où il arrive, avec le lieu, le protocole, l'identifiant et le mot de passe essayés, le FAI, l'IP et le serveur qui l'a reçu.
- **Globe :** localise le dernier knock sur un globe 3D que l'on fait tourner à la souris, avec plusieurs styles de rendu.
- **Localisation :** classement des pays d'où viennent le plus de knocks.
- **Utilisateur :** classement des noms d'utilisateur les plus essayés.
- **Mot de passe :** classement des mots de passe les plus essayés.
- **FAI :** classement des fournisseurs d'accès et hébergeurs d'où partent les attaques.
- **IP :** classement des adresses IP les plus actives.
- **Dernier knock :** le rang et le nombre d'occurrences du pays, de l'utilisateur, du mot de passe, du FAI et de l'IP du dernier knock reçu.
- **Statistiques :** la répartition des knocks par protocole et par serveur source.
- **Anecdotes :** une explication de la raison pour laquelle un identifiant ou un mot de passe a pu être choisi par les bots.
- **Blagues :** quelques blagues « toc toc ».

### Pour aller plus loin

Le site propose aussi des listes de blocage des IP d'attaquants, utilisables avec CSF, CrowdSec et d'autres outils, ainsi qu'une API pour vérifier si l'une de vos machines apparaît comme source d'attaques. Les chiffres affichés par le site évoluent en permanence : consultez directement [knock-knock.net](https://knock-knock.net) pour les valeurs actuelles.

## Installation

Knock-Knock propose trois méthodes d'installation, Docker étant la plus simple. Les instructions complètes se trouvent dans [INSTALL.md](INSTALL.md).

- **Docker (le plus simple et universel)**
- **Ubuntu/Debian sans Docker**
- **RHEL/CentOS/Fedora sans Docker**

Pour une installation sur Android avec Termux, voir [docs/TERMUX_fr.md](docs/TERMUX_fr.md).

## Architecture (en un souffle)

```
Attaquant
  ↓
honeypots propres à chaque protocole (SSH, Telnet, FTP, RDP, SMB, SIP, HTTP, SMTP, etc.)
  ↓
monitor.py (recherche GeoIP)
  ↓
SQLite + Redis pub/sub
  ↓
main.py (FastAPI + WebSocket)
  ↓
Tableau de bord web en direct
```

## Licence

MIT
