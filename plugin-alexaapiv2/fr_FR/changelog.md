[Limad44 Domotique Jeedom](https://limad.github.io/plugins-docs)

Changelog Plugins-Alexa
=======================

![alexaapiv2 icon](https://market.jeedom.com/filestore/market/plugin/images/alexaapiv2_icon.png)

*   [Présentation](https://limad.github.io/plugins-docs/plugin-alexaapiv2#presentation)
*   [Documentation](https://limad.github.io/plugins-docs/plugin-alexaapiv2#documentation)
*   Changelog
*   [Forum dédié](https://community.jeedom.com/tags/plugin-alexaapiv2)


Changelog Alexa-Premium
---------------------
<a href="https://limad.github.io/plugins-docs/plugin-alexaapiv2"><img src="https://market.jeedom.com/filestore/market/plugin/images/alexaapiv2_icon.png" alt="alexaapiv2 icon" width="150px"></a>

## Version en cours de développement

### 04/12/2026

*   **Nouveautés et corrections** : avec le plugin **MCP Server**, un assistant IA peut consulter les alarmes, rappels et minuteurs à venir de chaque Echo et la liste de vos routines Alexa ; voir la section « Assistant IA » de la documentation des skills

### 02/12/2026

*   **Nouveautés et corrections** : nouvelle option « Exclure du cron SmartHome » dans la fiche d'un équipement SmartHome : l'équipement n'est plus actualisé automatiquement mais reçoit toujours ses états en temps réel, et sa commande Rafraîchir reste utilisable (par exemple depuis un scénario)

### 30/11/2026

*   **Nouveautés et corrections** : le skill Frida s'appelle désormais Nova partout dans le plugin ; nouvelle option « Écran après une réponse » (onglet Skills et IA) pour choisir ce qu'affiche un Echo Show après une réponse de Nova : l'écran du skill, la page qui était ouverte, ou rien (redéployer Nova pour l'appliquer) ; le redéploiement retrouve le skill existant au lieu d'en créer un second ; le widget « Transcrire » prend le style des widgets iso

## Version stable

### 29/11/2026

*   **Nouveautés et corrections** : nouvelle option « Forcer la lecture directe » dans la configuration d'un équipement SmartHome, pour les capteurs dont la valeur n'arrive dans Jeedom que quand l'app Alexa affiche l'appareil (ex. thermomètre Govee) ; plus lente, à réserver aux appareils qui en ont besoin ; le réglage « Auto-actualisation » par équipement, qui n'était plus pris en compte, est retiré : seule la fréquence définie dans la configuration du plugin s'applique ; la fiche d'un équipement SmartHome affiche de nouveau son fabricant, sa catégorie et ses dates (ajout à Alexa, dernier scan)

### 25/11/2026

*   **Nouveautés** : nouvelle commande « Transcrire » sur Alexa System : un court fichier audio (moins de 8 secondes) est converti en texte par Alexa, sans rien déclencher dans la maison ; le texte arrive dans la commande « Transcription » (nécessite le skill Frida) ; un bouton micro sur le widget permet aussi de dicter directement (micro du navigateur en HTTPS, sinon choix d'un fichier audio)
*   **Skill Frida** : Frida s'appelle désormais « assistant nova » (« Alexa, ouvre assistant nova », « Alexa, demande à assistant nova … »), un nom mieux reconnu par Alexa ; redéployer Frida depuis la page du plugin pour en profiter
*   **Corrections** : un Echo relié à un client ai_assistant (MCP) connaît maintenant la date et l'heure (« Quelle heure est-il ? » répondait qu'aucune horloge n'était disponible)

### 23/11/2026

*   **Alexa+** : dans « Discuter avec Alexa », envoi de documents PDF et Word et de fichiers texte en plus des images ; après l'envoi d'un fichier, les questions suivantes en tiennent compte ; nouvelle fenêtre « Fichiers Alexa+ » pour revoir et supprimer les fichiers envoyés à Alexa+ ; nouvelle fenêtre « Historique Alexa+ » pour relire en entier les conversations des 30 derniers jours (app, site web, plugin)
*   **Divers** : nouvelles fenêtres traduites dans toutes les langues du plugin

### 22/11/2026

*   **Alexa+** : détection automatique d'Alexa+ sur le compte ; modes du domicile (Présence, Absence, Nuit) consultables et réglables depuis Jeedom, une fois créés dans l’app Alexa ; nouvelle fenêtre « Discuter avec Alexa » pour poser des questions écrites et lire ou écouter les réponses ; envoi d'une image à Alexa+ pour la faire décrire ; nouvelle commande « Analyser une image » (caméra, adresse web ou fichier) dont la réponse arrive dans une commande info
*   **Corrections** : la commande « Réponse Chat » reçoit la réponse complète d'Alexa+ (et plus seulement la première phrase) ; les widgets iso se mettent à jour selon la date du pack installé

### 21/11/2026

*   **JeeViewer** : l'application homeDash peut s'ouvrir sur les écrans Echo (maison entière, écran de veille ou une pièce) ; la fenêtre de déploiement affiche l'adresse réellement envoyée

### 18/11/2026

*   **Corrections** : les réponses uniquement audio des skills tierces apparaissent dans le chat Alexa ; le daemon démarre avec toutes les versions de Node 22 et redémarre sans perdre la connexion Amazon ; messages d'erreur plus clairs quand Amazon refuse l'authentification ; traductions mises à jour

### 16/11/2026

*   **Divers** : icônes du plugin allégées, le menu Plugins de Jeedom s'affiche plus vite (rendu identique).

### 12/11/2026

*   **Nouveautés et corrections** : les nouveaux appareils Echo sont reconnus avec leur nom et leur photo (Echo Dot Max, Echo Dot, Echo Time, Echo Studio, Echo Studio avec caméra, Echo Show 8, 11, 15 et 21, Echo Hub…) ainsi que de nombreux Fire TV, tablettes Fire, barres de son et téléviseurs compatibles Alexa ; les appareils Alexa affichent une photo réaliste et les appareils maison connectée une icône homogène

### 10/11/2026

*   **Corrections** : la génération du cookie Amazon ne s'interrompt plus sur une redirection invalide d'Amazon
*   **Sécurité et fiabilité** : les autres appareils du réseau local ne peuvent plus piloter le plugin ni lire votre connexion Amazon sans la clé API du plugin ; identifiants et jetons Amazon masqués dans les journaux ; les dépendances sont installées par Jeedom lui-même, sans téléchargement depuis un dépôt tiers

### 09/11/2026

*   **Corrections** : les appels et messages Alexa utilisent automatiquement un profil du foyer où Alexa Communication est active ; les commandes info liées à une commande action conservent leur valeur
*   **Sécurité et fiabilité** : le pack de widgets iso est vérifié avant d'être installé

### 08/11/2026

*   **Nouveautés** : onglet Réparations, fenêtre « Anciennes connexions Amazon » pour retrouver les connexions laissées sur le compte par les authentifications successives, les renommer, les désenregistrer et supprimer les équipements correspondants
*   **Corrections** : test du skill vocal plus fiable ; la liste de vos skills suit le pays du compte ; l'état (en ligne, dernière communication) des équipements désactivés est mis à jour
*   **Sécurité et fiabilité** : installation des widgets iso plus fiable

### 07/11/2026

*   **Skills Alexa** : la fenêtre de déploiement (skill vocal, JeeViewer, Frida) n'annonce plus la réussite avant la fin réelle du déploiement chez Amazon ; le déploiement et la gestion des skills ne s'arrêtent plus sur une erreur d'autorisation Amazon (« Unauthorized ») rencontrée chez certains comptes
*   **Connexion à Amazon** : la génération du cookie ne déconnecte plus Jeedom ; l'onglet d'authentification affiche un décompte avant de se fermer
*   **Sécurité et fiabilité** : journaux de déploiement plus légers ; la liste des skills est lue moins souvent, ce qui limite les refus d'Amazon

### 06/11/2026

*   **Types génériques** : prises et interrupteurs reconnus comme des prises (et non plus des lampes) par les applications et les ponts Matter / Alexa ; thermostats : marche / arrêt du chauffage ; états marche / arrêt et détections (mouvement, fumée, bris de verre, présence) en 0 / 1, température et consigne numériques en °C ; « Définir Couleur » devient un sélecteur de couleur ; « Connecté » et « Réglage Volume » utilisent les types de Jeedom, et les types propres au plugin sont proposés dans la configuration des commandes ; un type choisi à la main n'est plus écrasé à la synchronisation. Migration automatique à la mise à jour

### 01/11/2026

*   **Nouveautés et corrections** : page de configuration du plugin réorganisée en onglets (Général, Skills et IA, SmartHome, Réparations) ; volets, stores, Velux et lampes à modes : les commandes de position et de mode fonctionnent et ne provoquent plus d'erreur à la création ; l'assistant IA règle de nouveau le volume des Echo ; délai de désactivation des équipements injoignables prérempli à 7 jours sur une nouvelle installation
*   **Skills Alexa** : le déploiement installe la langue de votre Jeedom (et ses variantes) ; un skill supprimé dans la console Amazon est recréé au lieu d'un déploiement annoncé réussi à tort ; Frida : un Echo peut être désactivé (Frida refuse alors ses demandes) ; section « Account Linking » retirée de la configuration
*   **Sécurité et fiabilité** : journaux plus légers (une erreur SmartHome répétée n'est signalée qu'une fois)

### 31/10/2026

*   **Skill JeeViewer (écran Echo Show)** : l'écran affiche de nouveau le tableau de bord Jeedom (il s'arrêtait sur une alerte) ; nouveau réglage « Page affichée par défaut » dans la configuration du plugin pour choisir le tableau de bord d'un objet, une vue ou un design ouvert par « Alexa, ouvre afficheur jeedom »

### 30/10/2026

*   **Skill Alexa (contrôle vocal)** : en français, la skill s'appelle désormais « ma jeebox » (« Alexa, demande à ma jeebox… ») ; les questions libres sont bien mieux comprises et transmises à l'IA, y compris les questions d'heure ou de durée ; réponses dans la langue de l'Echo (français, anglais, espagnol) ; quand Alexa n'est pas sûre de la commande comprise, elle demande confirmation avant d'agir (« Veux-tu dire… ? ») ; une commande n'est plus exécutée deux fois quand Jeedom répond lentement ; réponses des interactions Jeedom plus lisibles. Redéployez la skill depuis le plugin pour en profiter
*   **Sécurité et fiabilité** : l'IA n'est plus mise de côté à tort après une réponse un peu lente ; clé API masquée dans les journaux des commandes

### 28/10/2026

*   **Nouveautés et corrections** : les commandes « Exécuter la scène » et « Arrêter la scène » des scènes Alexa déclenchent de nouveau réellement la scène (elles pouvaient indiquer un succès sans effet) ; en cas d'échec, une erreur est désormais signalée ; l'historique vocal est récupéré de façon fiable (il échouait une fois sur deux)

### 16/10/2026

*   **Nouveautés et corrections** : « Dernier dialogue » et « Dernière réponse » se mettent de nouveau à jour après chaque échange avec Alexa (ils pouvaient rester figés) ; la fenêtre Historique affiche maintenant la réponse d'Alexa, et une réponse manquante est récupérée automatiquement quand Amazon l'a enregistrée

### 15/10/2026

*   **Nouveautés et corrections** : états SmartHome (prises, lumières, capteurs, thermostats) mis à jour en temps réel en quelques secondes ; connexion Alexa plus stable (les coupures sont rattrapées automatiquement) ; historique vocal : moins de phrases manquantes ; fenêtre Historique sans doublons et jusqu'à 80 entrées affichées (au lieu de 10) ; fin des alertes répétées quand les playlists Amazon Music sont indisponibles
*   **Sécurité et fiabilité** : équipements injoignables désactivés automatiquement après 7 jours sans réponse (réglable, 7 minimum) et réactivés dès qu'ils répondent de nouveau

### 14/10/2026

*   **Voice Query (IA)** : nouvelle fenêtre « Choisir les équipements » pour décider ce que l'IA peut voir et piloter ; nombre de commandes et taille du contexte réglables pour les grosses installations ; alarme, serrure, portail, garage et sirène jamais pilotables par l'IA ; réponses fidèles (une action qui échoue n'est plus confirmée) ; sans équipement sélectionné, Voice Query n'agit pas et vous prévient dans le centre de messages
*   **Nouveautés et corrections** : scènes tierces (TaHoma, Somfy…) et scènes désactivées correctement affichées ; fonctionnement sur les installations Jeedom sans jQuery (Account Linking, gestion de la skill, assistant d'interactions, widgets) ; traductions complétées (anglais, allemand, espagnol, italien, portugais)
*   **Sécurité et fiabilité** : authentification renouvelée plus sûrement (moins de coupures et d'erreurs « 429 ») ; bouton « Parler » plus fiable ; erreur « Vendor ID is required » corrigée ; plus de fausses alertes au redémarrage *(merci Neurall)* ; clé API et cookies de session masqués dans les journaux

### 06/06/2026

*   Amélioration du flow ASK : état des questions isolé par appareil Echo pour éviter les collisions multi-équipements.
*   Ajout de protections anti-réponses tardives : une réponse ASK est ignorée si elle ne correspond plus à l'événement ou à l'appareil attendu.
*   Ajout de la commande `alexaAskSilent` pour enchaîner des dialogues ASK multi-tours sans relancer une annonce vocale.
*   Nettoyage des anciens chemins `reponseASK` et suppression du code legacy divergent.
*   Correction du modèle Skill ASK sur le slot `VoiceQuery` et amélioration des tests associés.
*   Amélioration de l'internationalisation des templates HTML de scénarios et widgets, avec déclenchement du workflow de traduction sur les fichiers `.html`.
*   Documentation du fonctionnement interne du flow ASK et ajout de tests unitaires sur l'état ASK.

### 30/05/2026

*   Ajout du déploiement automatisé du Skill ASK Alexa Premium depuis Jeedom.
*   Ajout du Skill JeeViewer pour afficher Jeedom sur les écrans Alexa compatibles.
*   Ajout d'un assistant de création d'interactions vocales.
*   Ajout du mode VoiceQuery pour interroger Jeedom en langage naturel.
*   Ajout d'un panneau de santé du Skill Alexa.
*   Ajout d'un écran de gestion des Skills Alexa.
*   Ajout du support OAuth pour le lien de compte Alexa / Jeedom.
*   Amélioration de l'authentification Amazon / Alexa.
*   Amélioration de la gestion des appareils, routines, rappels, alarmes et notifications.
*   Amélioration du scan SmartHome et des commandes GraphQL.
*   Amélioration des fenêtres de gestion : rappels, routines, historique, santé, requêtes et speak.
*   Amélioration des traductions multilingues.
*   Corrections sur les commandes Alexa, les interactions vocales et les retours SmartHome.
*   Corrections de sécurité sur les logs et la protection des informations sensibles.
*   Nettoyage interne du plugin et suppression de fichiers obsolètes.

## Avril 2026 — Refonte majeure

> Cette version représente une réécriture profonde du plugin (~80% du code). Elle pose de nouvelles bases plus stables, plus sûres et mieux adaptées aux évolutions d'Amazon.

### Authentification

*   **Nouvelle méthode d'authentification sans proxy** : la connexion à Amazon ne passe plus par un proxy intermédiaire — l'authentification est désormais directe et indépendante du daemon
*   **Double profil** : un second profil d'authentification peut être créé, offrant une meilleure résilience en cas de limitation Amazon (erreur 429)
*   Le daemon n'est plus sollicité que pour certaines informations d'authentification ; son code est maintenant indépendant des librairies externes habituelles
*   Support de **19 pays Amazon** détecté automatiquement (fr, de, uk, it, es, jp, com…) — plus aucune valeur codée en dur

### SmartHome

*   **Migration complète vers les nouveaux endpoints Amazon** (API GraphQL) : meilleure fiabilité et conformité avec l'infrastructure actuelle d'Amazon
*   **Actualisation groupée** : plusieurs appareils sont mis à jour en une seule requête (4× moins d'appels Amazon, réduction du risque de limitation)
*   Nouveau : support des **robots aspirateurs** — actions Dock, Nettoyage, sélection de pièces
*   Nouveau : support des **interrupteurs à instance** (ToggleController)
*   Scan enrichi : les modes, plages de valeurs et états supportés sont détectés et configurés automatiquement
*   Correction d'une erreur lors du scan d'appareils avec contrôleur de mode (lave-linge, climatiseur…)

### Historique vocal

*   L'acquisition de l'historique est désormais **désactivée par défaut** — il est fortement conseillé de la laisser désactivée si vous n'en avez pas d'usage régulier (impact notable sur les performances)

### Interface

*   **Refonte complète des modales** : Alarmes, Routines, Historique, Speak, Rappels — chacune entièrement réécrite
*   Suppression de jQuery : toute l'interface passe en JavaScript natif (Jeedom 4.4+)
*   Modale Routines : tableau redimensionnable, colonnes réorganisées, bouton de configuration par routine
*   Modale Rappels/Alarmes : filtre par appareil, bouton d'édition, navigation par onglets
*   Modale Historique : types de commandes vocales traduits, affichage optimisé
*   Modale Speak : barre de test fixe, 40+ exemples SSML, copie par double-clic
*   Thème sombre amélioré (variables CSS Jeedom natives)
*   Page de configuration : sélecteur de pays Amazon remplace le champ texte libre

### Sécurité

*   Les logs ne contiennent plus aucun token, cookie ou mot de passe en clair
*   Protection CSRF, correction de failles XSS, durcissement des appels système

### Optimisation

*   Nettoyage massif du code : suppression de fichiers de dev, de dead code, de données de runtime committées par erreur
*   Audit complet PHP, JS et daemon : 80+ bugs corrigés
*   Format de réponse du daemon standardisé sur toutes les routes


Changelog AmazonMusic/Deezer/Spotify/FireTv
---------------------

<a href="http://jeedom.sigalou-domotique.fr/alexa-amazon-music-documentation"><img src="https://market.jeedom.com/filestore/market/plugin/images/alexaamazonmusic_icon.png" alt="alexaamazonmusic icon" width="100px"></a>
<a href="http://jeedom.sigalou-domotique.fr/alexa-deezer-documentation"><img src="https://market.jeedom.com/filestore/market/plugin/images/alexaspotify_icon.png" alt="alexa-deezer icon" width="100px"></a>
<a href="http://jeedom.sigalou-domotique.fr/alexafiretv-documentation"><img src="https://market.jeedom.com/filestore/market/plugin/images/alexafiretv_icon.png" alt="alexafiretv icon" width="100px"></a>

**Evolutions**
