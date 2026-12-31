# README

[![Release](https://img.shields.io/docker/v/jcpd/dknr-unifi?sort=semver)](https://img.shields.io/docker/v/jcpd/dknr-unifi?sort=semver)
[![Pull](https://img.shields.io/docker/pulls/jcpd/dknr-unifi)](https://img.shields.io/docker/pulls/jcpd/dknr-unifi)
[![Issue](https://img.shields.io/github/issues/dknr-domotic/dknr-unifi)](https://img.shields.io/github/issues/dknr-domotic/dknr-unifi)
[![License](https://img.shields.io/github/license/dknr-domotic/dknr-unifi)](https://github.com/dknr-domotic/dknr-unifi/blob/master/LICENSE)


## A propos

**dknr-unifi** est un projet consacré à la récupération et à l'exploitation de l'état d'un réseau UniFi : console UniFi OS (UDM-Pro par exemple) avec UniFi Network et UniFi Protect, et NAS UniFi (UniFi Drive). Tout se fait en local, sans passer par le cloud Ubiquiti.

Toutes les informations sont regroupées sur votre serveur MQTT, dans la même arborescence que les autres projets DKNR.

Ce projet n'est ni édité ni soutenu par Ubiquiti. Il utilise l'API interne des consoles (celle de leur interface web), qui n'est pas publique et peut changer à chaque mise à jour. Seules les photos des caméras peuvent passer par l'API officielle de Protect, si une clé d'API est donnée.

La documentation détaillée est sur [dknr-domotic.github.io](https://dknr-domotic.github.io/sources/unifi/).


## Fonctionnalités

- **Lecture seule** : un compte local dédié, en lecture, suffit sur la console UniFi OS.
- **Certificat épinglé** : l'empreinte SHA-256 du certificat de chaque console est vérifiée avant tout envoi, rien n'est envoyé à une console qui présente un autre certificat.
- **Echange de clés post-quantique** : le groupe hybride X25519MLKEM768 est proposé en premier quand Node.js le permet. Une connexion de test, qui n'autorise que ce groupe, vérifie que chaque console l'accepte (au démarrage, à chaque changement de certificat et une fois par jour) ; le résultat est affiché dans la page **Etat**.
- **Internet** : état de la connexion internet et latence vues par la passerelle.
- **Appareils réseau** : passerelle, switchs et bornes Wi-Fi connectés, mise à jour disponible, température.
- **Présence des téléphones** sur le Wi-Fi, avec délai de départ réglable et réaction immédiate grâce aux événements de la console.
- **Caméras UniFi Protect** en temps réel : connexion, mouvement, détections intelligentes (personne, véhicule, animal) quand la caméra les fournit.
- **Photos des caméras** à la demande (une image JPEG, pas de flux vidéo), pour l'afficher dans votre domotique.
- **NAS UniFi Drive** : température, mise à jour disponible, occupation, état des espaces de stockage et des disques.
- **Défaut par console** (réseau, Protect, NAS) pour servir d'alerte dans votre domotique.
- **Support Home-Assistant Discovery**.


## Matériel requis

* une console UniFi OS (UDM-Pro, UDM SE, UCG, Cloud Key...) avec UniFi Network et/ou UniFi Protect.
* en option, un NAS UniFi (UNAS) avec UniFi Drive.
* une machine exécutant le logiciel docker sur le même réseau local.


## Installation

### Comptes UniFi

Créez sur chaque console un compte réservé à ce projet, avec **Restreindre à l'accès local** coché et un mot de passe long et aléatoire :

* **console UniFi OS** : UniFi Network en *Lecture seule* (View Only), UniFi Protect en *Lecture seule*.
* **NAS** : UniFi Drive ne propose pas de niveau en lecture seule, donnez le rôle le plus faible qui permet de voir le stockage. Le projet ne fait que des lectures.

N'utilisez pas un compte d'un autre outil : chaque outil garde son propre compte, que vous pouvez désactiver sans toucher aux autres.

### Clé d'API Protect (facultative)

Elle sert uniquement à obtenir les [photos des caméras](#photos-des-caméras) en haute qualité. Créez-la sur la console UniFi OS, dans **Paramètres** › **Plan de contrôle** › **Intégrations** (*Settings › Control Plane › Integrations*, selon la version aussi dans les paramètres de UniFi Protect), en choisissant UniFi Protect si la console le demande : une clé réservée à ce projet, nommée par exemple `dknr-unifi`, que vous pouvez révoquer sans toucher aux autres outils. Le compte qui crée la clé doit avoir le droit de voir les caméras dans Protect ; la photo est la seule demande faite avec cette clé.

La clé n'est affichée qu'une fois par la console : donnez-la dans la variable `DKNR_UNIFI_API_KEY`. Elle n'est ni enregistrée, ni affichée (la page **Etat** indique seulement si elle est donnée), ni écrite dans le journal.

### Empreinte des certificats

Les consoles UniFi ont un certificat auto-signé. Son empreinte SHA-256 doit être donnée dans les variables `DKNR_UNIFI_FINGERPRINT` et `DKNR_NAS_FINGERPRINT`, par exemple avec :

```
openssl s_client -connect <ip de la console>:443 </dev/null 2>/dev/null | openssl x509 -noout -fingerprint -sha256
```

Sans empreinte, ou avec une autre empreinte, le projet ne se connecte pas : la page **Etat** affiche alors le certificat vu, à vérifier puis à recopier dans la variable. Une mise à jour de la console peut changer son certificat, la page **Etat** le signale de la même façon.

### Docker

Des images Docker prêtes à l'emploi sont disponibles. 
Utilisez le fichier docker-compose.yaml à la racine du dépôt en fournissant les variables d'environnement suivantes :

* **DKNR_USERNAME** : login de l'interface node-red.
* **DKNR_PASSWORD** : mot de passe de l'interface node-red.
* **DKNR_SECRET**   : un mot secret pour encrypter les credits.
* **DKNR_UNIFI_HOST** : adresse IP de la console UniFi OS (`ip` ou `ip:port`).
* **DKNR_UNIFI_USERNAME** et **DKNR_UNIFI_PASSWORD** : compte local de la console.
* **DKNR_UNIFI_FINGERPRINT** : empreinte SHA-256 du certificat de la console (avec ou sans `:`).
* **DKNR_UNIFI_SITE** : site UniFi Network, `default` si absent.
* **DKNR_NAS_HOST**, **DKNR_NAS_USERNAME**, **DKNR_NAS_PASSWORD**, **DKNR_NAS_FINGERPRINT** : la même chose pour le NAS. Sans `DKNR_NAS_HOST`, le NAS n'est pas lu.
* **DKNR_UNIFI_API_KEY** (optionnelle) : clé d'API Protect de la console, voir [Clé d'API Protect](#clé-dapi-protect-facultative).
* **DKNR_PUBLIC_URL** et **DKNR_SNAPSHOT_TOKEN** (optionnelles) : voir [Photos des caméras](#photos-des-caméras).

Le tableau de bord est disponible sur `http://<ip du serveur docker>:<port>/` et l'éditeur Node-RED sur `http://<ip du serveur docker>:<port>/admin`, `<port>` étant le port publié du conteneur (`1880` dans le docker-compose.yaml fourni, à adapter si vous le publiez sur un autre port, `80` par exemple).

### Connexion au broker MQTT

La connexion se règle dans la page **Configurer** du tableau de bord. Elle peut aussi venir de la stack, avec ces variables facultatives :

| Variable | Rôle |
|---|---|
| **DKNR_MQTT_HOST** | adresse du broker |
| **DKNR_MQTT_PORT** | port du broker |
| **DKNR_MQTT_USERNAME** | utilisateur |
| **DKNR_MQTT_PASSWORD** | mot de passe |

* Une variable renseignée remplace, à chaque démarrage, la valeur de la page **Configurer**, qui indique alors ce qui vient de la stack. Une variable vide ou absente ne change rien.
* Sur une installation neuve, **DKNR_MQTT_HOST** suffit à activer la connexion. Sinon, la case **Activation** de la page **Configurer** garde la main.
* Si une variable est retirée, la dernière valeur reste enregistrée.


## Configuration

### Etat

La page **Etat** montre pour chaque console la connexion, l'empreinte du certificat vu, l'échange de clés utilisé et la dernière lecture, puis chaque appareil lu avec ses valeurs et son identifiant MQTT.

### Présence

Dans la page **Présence**, choisissez un appareil parmi ceux connectés, donnez-lui un nom puis cliquez sur **Suivre**. Il devient une entité `presence`, à `1` tant qu'il est actif sur le réseau et pendant le **délai de départ** qui suit sa dernière activité (600 secondes par défaut, 60 au minimum, page **Configurer**) : un téléphone en veille coupe souvent son Wi-Fi quelques minutes.

Un téléphone suivi doit garder la même adresse MAC : sur iPhone, réglez **Adresse Wi-Fi privée** sur *Fixe* (et non *Rotative*) pour votre réseau, sur Android gardez une adresse MAC aléatoire par réseau, pas changeante.

**Ne plus suivre** efface aussi ses topics MQTT et son entité Home Assistant.

### Intervalles de lecture

Dans la page **Configurer** :

* **Intervalle de lecture du réseau** : 30 secondes par défaut, 10 au minimum. Une connexion ou une déconnexion d'un téléphone suivi déclenche en plus une lecture immédiate.
* **Intervalle de lecture du NAS** : 300 secondes par défaut, 60 au minimum.

UniFi Protect n'est pas lu à intervalle : ses changements arrivent en temps réel, et l'état complet est relu toutes les 5 minutes.

### Photos des caméras

La photo actuelle d'une caméra est disponible sur `http://<ip du serveur docker>:<port>/snapshot/cam_<mac>` (`<port>` : le port publié du conteneur), en image JPEG. C'est UniFi Protect qui la fournit, demandée avec le même certificat épinglé et le même échange de clés que les lectures. Il n'y a ni flux vidéo, ni image dans MQTT.

* **API officielle** (avec `DKNR_UNIFI_API_KEY`) : la photo est demandée à l'API officielle de Protect avec la clé, sans la session du compte local. Avec `?w=` au-dessus de 640 (c'est le cas par défaut), elle est en haute qualité, à la pleine résolution de la caméra ; avec `?w=` de 640 ou moins, c'est la petite image de Protect. Elle n'est pas redimensionnée à la largeur demandée. Si l'API officielle refuse la clé ou ne connaît pas la caméra (`401`, `403`, `404`), la photo est demandée à l'API interne et l'erreur est écrite une fois dans le journal.
* **API interne** (sans clé) : la photo est demandée avec la session du compte local. Protect ignore la largeur demandée et rend sa petite image (640 × 360 environ pour une caméra 16/9).
* **Largeur** : `?w=` de 320 à 1920, 640 par défaut.
* **Cache** : une photo est gardée 3 secondes par caméra et par largeur, et une seule demande à la fois part vers Protect pour une caméra : la rafraîchir plus souvent ne sert à rien.
* **DKNR_PUBLIC_URL** : adresse de ce serveur vue par votre domotique, avec le port publié du conteneur et sans `/` final (par exemple `http://192.168.1.10:1880`, ou `http://192.168.1.10` sur le port 80). Si elle est donnée, chaque entité de chaque caméra contient le champ `snapshot` avec l'adresse complète de sa photo dans la discovery DKNR (pas dans celle de Home Assistant).
* **DKNR_SNAPSHOT_TOKEN** : si elle est donnée, la photo n'est rendue qu'avec l'en-tête `Authorization: Bearer <jeton>`, sinon la réponse est `401`. Sans jeton, toute machine du réseau local qui connaît l'adresse peut voir la photo.
* **Réponses** : `404` pour une caméra inconnue, `503` quand Protect n'est pas encore lu, est en défaut ou refuse la photo (caméra déconnectée par exemple).
* **Droits** : la photo demande à Protect le droit de voir les images de la caméra, au compte local pour l'API interne, au compte qui a créé la clé pour l'API officielle. Le rôle *Lecture seule* de Protect permet de voir les caméras en direct dans son interface et devrait suffire ; si la réponse est toujours `503` avec une erreur `HTTP 403` dans le journal, ce droit manque au compte.
* **Caméras tierces** : pour une caméra ONVIF ajoutée à Protect (Reolink par exemple), la photo dépend de ce que Protect sait en tirer ; si Protect n'en donne pas, la réponse est `503`.

La page **Etat** indique si les photos sont annoncées (`DKNR_PUBLIC_URL` donnée), protégées par jeton et demandées à l'API officielle (`DKNR_UNIFI_API_KEY` donnée, jamais la clé elle-même). Le statut du nœud `snapshot` dans l'éditeur montre la taille de la dernière photo et l'API qui l'a fournie.


## MQTT

Avec le topic `dknr` par défaut :

* `dknr/get/unifi/<id>/<entité>` : valeurs publiées (retenues) à chaque changement.
* `dknr/set/unifi/<id>/refresh` : demande une lecture immédiate du réseau et du NAS (une lecture par 20 secondes au plus). Une commande retenue (retain) est ignorée.
* `dknr/discovery/unifi/<id>/<entité>` : description des entités.
* `homeassistant/<type>/unifi/<id>_<entité>/config` : Home Assistant Discovery.

Les entités binaires valent `1` pour vrai (défaut, connecté, mise à jour disponible, alerte, détection, présence) et `0` sinon.

| Identifiant | Appareil | Entités |
|---|---|---|
| `network` | UniFi Network de la console | `fault`, `internet`, `latency` (ms), `clients` |
| `<mac>` | passerelle, switch, borne Wi-Fi | `connected`, `update`, `temperature` (°C, si l'appareil la donne) |
| `phone_<mac>` | téléphone suivi | `presence` |
| `protect` | UniFi Protect de la console | `fault`, `disk` (alerte disque), `usage` (% du stockage vidéo) |
| `cam_<mac>` | caméra | `connected`, `motion`, `person`, `vehicle`, `animal` |
| `nas` | NAS UniFi Drive | `fault`, `temperature`, `update`, `usage` (%) |
| `pool<n>` | espace de stockage du NAS | `problem`, `usage` (%) |
| `disk<baie>` | disque du NAS | `problem`, `temperature` (°C) |

* `fault` : `1` quand la console n'est pas configurée, que son certificat ne correspond pas à l'empreinte, que la connexion est refusée ou qu'aucune lecture valide n'a abouti depuis 3 intervalles (2 minutes au minimum pour le réseau, 15 minutes pour le NAS). Pour Protect, aussi quand le temps réel est coupé depuis plus de 2 minutes. Si la console change le format de ses réponses après une mise à jour, le défaut est levé plutôt que de publier des valeurs fausses.
* `person`, `vehicle`, `animal` : publiées seulement pour les caméras qui fournissent ces détections. Les caméras tierces (ONVIF) ajoutées à Protect ne donnent que le mouvement.
* `problem` d'un espace de stockage : `1` quand il n'est pas pleinement opérationnel ou qu'il protège moins de disques que prévu (reconstruction, disque manquant). `problem` d'un disque : `1` quand UniFi Drive ne le voit pas optimal ou signale un risque.
* `update` du NAS : mise à jour disponible d'UniFi OS ou d'UniFi Drive.

Seules les entités réellement fournies par les consoles sont publiées.


## Sécurité

* Le projet ne fait que des lectures et n'ouvre aucun port vers les consoles.
* Les mots de passe des comptes UniFi et la clé d'API Protect ne sont lus que dans les variables d'environnement, ils ne sont jamais enregistrés ni affichés. La session (cookie) reste en mémoire.
* La clé d'API Protect est une clé fixe, valable jusqu'à sa révocation dans Protect : réservez-la à ce projet et révoquez-la si elle a pu être vue.
* Une connexion refusée met en pause les suivantes (1 minute, doublée à chaque refus jusqu'à 15 minutes), pour ne pas faire bloquer le compte par la console.
* L'échange de clés hybride X25519MLKEM768 protège la session contre un déchiffrement futur par un ordinateur quantique, si la console l'accepte. Les certificats des consoles restent signés de façon classique ; l'épinglage de l'empreinte évite de dépendre d'une autorité de certification.
* Le tableau de bord de ce projet n'est pas protégé par mot de passe : ne l'exposez pas en dehors de votre réseau local.
* Les photos des caméras passent en HTTP non chiffré entre ce serveur et votre domotique, jeton compris : il protège d'un accès par erreur sur le réseau local, pas d'une écoute de ce réseau.


## A faire

* Sonnette UniFi Protect (appui).
* Lecture des détections propres aux caméras Reolink, que Protect ne transmet pas.


## Contribuer

Ce projet est **open-source**, vous pouvez participer en créant des [tickets](https://github.com/dknr-domotic/dknr-unifi/issues) ou en proposant de [requêtes](https://github.com/dknr-domotic/dknr-unifi/pulls) sur le dépôt github du projet.


## Voir aussi

- [DKNR Teleinfo](https://github.com/dknr-domotic/dknr-teleinfo)
- [DKNR APSystems](https://github.com/dknr-domotic/dknr-apsystems)
- [DKNR Daikin](https://github.com/dknr-domotic/dknr-daikin)
- [DKNR Zendure](https://github.com/dknr-domotic/dknr-zendure)
- [DKNR RFXCom](https://github.com/dknr-domotic/dknr-rfxcom)
- [DKNR Nuki](https://github.com/dknr-domotic/dknr-nuki)
- [DKNR Verisure](https://github.com/dknr-domotic/dknr-verisure)
- [DKNR Toshiba](https://github.com/dknr-domotic/dknr-toshiba)
- [unifi-mcp](https://github.com/sirkirby/unifi-mcp) et [uiprotect](https://github.com/uilibs/uiprotect), dont la connaissance de l'API interne des consoles est reprise ici.
