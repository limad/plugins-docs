---
layout: default
title: Changelog naEnergie
lang: fr_FR
pluginId: naEnergie
---

# Changelog
---

<img align="right" src="../images/naEnergie_icon.png" width="100">

## Netatmo-Energie - Plugin pour Jeedom (Intégration des thermostats et vannes NETATMO).

---

* Installation du plugin [Netatmo-Energie.](https://limad.github.io/plugin-naEnergie/fr_FR/#tocAnchor-1-3)
* Topic dédié au plugin [Topic community.](https://community.jeedom.com/t/re-plugin-tiers-netatmo-energie/38002/)
* [Documentation du plugin.](https://community.jeedom.com/t/re-plugin-tiers-netatmo-energie/38002/)

### Liste des évolutions majeures de la version courante :
>*Liste non exhaustive. Les changements mineurs et/ou corrections de bugs ne figurent pas forcément ici.*
>

### Version 04/12/2026

* **Assistant IA (plugin MCP Server)** : avec le plugin MCP Server (`mcp_jeedom`) actif, un assistant IA peut consulter le suivi du chauffage, en lecture seule. Quatre outils, lus uniquement dans Jeedom (aucun appel Netatmo, donc aucun effet sur le quota d'API) :
  - `get_rooms` : synthèse des pièces et de la maison (température, consigne, mode, profil suivant, chauffe en cours et temps de chauffe du jour, de la veille et du mois, batterie, signal, fenêtre ouverte, chaudière, température extérieure) et alertes connues du plugin (module hors ligne, batterie faible, fenêtre ouverte, relevé ancien) ;
  - `get_heating_time` : temps de chauffe en heures par jour (92 jours au plus) ou par mois, par pièce et pour la chaudière, depuis l'historique de la commande « actif » ;
  - `get_day_detail` : une journée heure par heure (plages de chauffe, minutes de chauffe, températures et consignes moyennes) ;
  - `get_temperature_stats` : statistiques Netatmo déjà stockées par le panel (températures min/max/moyenne, consigne moyenne, durée et taux de chauffe), par jour ou par mois.

  Les pièces sont désignées par leur nom ou leur id Jeedom. Ne sont pas exposés : le pilotage (consignes, modes, plannings : passer par les commandes), la météo (déjà lisible par les commandes), les jetons, identifiants de compte, ids de maison ou de modules et l'adresse.

### Version 16/11/2026

* Icône du plugin allégée, le menu Plugins de Jeedom s'affiche plus vite (rendu identique).

### Version 06/11/2026

#### Types génériques
* Température des pièces en `THERMOSTAT_TEMPERATURE` (clé en double dans la configuration), `TEMPERATURE` pour les modules météo.
* Prévisions : symbole météo courant en `WEATHER_CONDITION`, J+1 à J+4 en `WEATHER_TEMPERATURE_MIN_n` / `_MAX_n` / `WEATHER_CONDITION_n` ; plus de type sur les autres prévisions J+1 à J+6 (doublons), ni sur la durée d'ensoleillement (`WEATHER_SUN` et `WEATHER_SYMBOL` n'existent pas dans le core).
* Plus de type sur « Réglage Consigne » (message), « Set-Mode Absent » / « Set-Mode Hors-gel » (message), « Allumer Ecs » et « Write data ».
* Les types choisis à la main ne sont plus écrasés à chaque synchronisation ; migration automatique des anciennes valeurs posées par le plugin à la mise à jour.
* Famille d'équipement : « Weather » pour les modules météo et les prévisions ; la mise à jour du plugin ne remet plus tout en « Thermostat ».
* Pièces : « Fenetre ouverte » en `OPENING_WINDOW`, « Set-RoomMode » (Home / Hors-gel / Max) en `THERMOSTAT_SET_MODE` (le mode hors-gel devient pilotable par Alexa / Matter), humidité des climatiseurs et thermostats Smarther en `THERMOSTAT_HUMIDITY`.
* Consigne : bornes 7-30 °C (au lieu de 0 et sans maximum).
* Station météo : pression en `hPa` (au lieu de `Pa`, la valeur Netatmo étant en millibars), sonomètre en `dB`.
* Pluviomètre : pluie courante en `RAIN_CURRENT` ; prévision du jour : cumul de pluie en `RAIN_TOTAL` (les deux étaient inversés).
* Prévisions : rafale courante en `WIND_SPEED`, plus de type sur la vitesse du vent du jour (doublon), ni sur le lever / coucher du soleil (texte `H:i`, le core attend un nombre), ni sur le polluant principal et le statut AQI (texte).
* Unités et bornes corrigées sur les commandes existantes seulement si elles avaient encore la valeur posée par le plugin.

### Version 01/11/2026

#### Corrections
* Réglage de consigne ou de mode lancé sans valeur (depuis un scénario ou un assistant IA) : la commande plantait sur une erreur interne. Elle s'arrête maintenant avec un message clair (« indiquez une température ou une durée ») et n'envoie rien au thermostat.

### Version 29/03/2026 (Beta)

#### Architecture/Fiabilité
* Réécriture complète du code
* Extraction de `class naEnergieCmd` dans `naEnergieCmd.php`
* Découpage de `naEnergie` : `naEnergieTherm` (actions thermostat) et `naEnergieSync` (cron/webhook/sync)
*...

#### Webhook
* Correction bug critique `wbhook_last` qui cassait silencieusement la chaîne.
* Nouvel événement `boiler_status` : mise à jour directe de la commande sans refresh complet.
* Événement `schedule` : mise à jour directe de `nowplanid`/`nowplanning` sans attendre le refresh.

#### Gestion des erreurs & logs
* Nouveau helper `naEnergie::logErr()` : bascule les logs `error` en `warning` selon la config.
* Option "Logs discrets" (`log_error_as_warning`) dans la page de configuration.
* Compteur `naEnergie_nbRequest` : incrémenté dans `NA_ApiClient::api()`, alerte à 50 req, reset en `cronDaily`.
* Correction initialisation manquante de `$eqErr_Ar` dans `errMgmt()`.
* Logs warning exhaustifs dans `NA_ApiClient::wRequest()` avec trace de l'appelant.

#### Sécurité
* `naEnergie.ajax.php` : validation du paramètre `type` avant construction du chemin de fichier (prévention path traversal).

#### API Client
* Correction de bugs divers.

#### Frontend
* `naEnergie.js` : remplacement total de jQuery par vanilla JS + `domUtils.ajax` / `jeedomUtils.showAlert`.

---

### Version 25/02/2024 (Beta)
* Ajout des thermostats (Smarther with Netatmo)
* Améliorations de la page de configuration des équipements
* ...

### Version 21/08/2023  (Beta/Stable)
* Améliorations des widgets Météo
* Améliorations de la gestion/déclaration des erreurs liées aux équipements Météo
* Améliorations des alertes (Batterie) liées aux équipements
* Bug-Fix Divers.
* ...

### Version 14/08/2023  (Beta/Stable)
* Intégration Prévisions météo "partie Météo"
* Bug-Fix Divers.

### Version 06/08/2023  (Beta/Stable)
* Bug-Fix Divers sur la partie Météo.

### Version 05/08/2023  (Stable)
* Passage de Beta en Stable (voir 03/08/2023).

### Version 03/08/2023  (Beta)
* Bug-Fix modules « Commande Intelligente de Climatiseur ».
* Widgets personnalisés et personnalisables (isoTile, isoLine) pour les équipements Météo
* ...

### Version 15/07/2023  (Beta)
* Mise à jour majeure.
* Prise en charge des nouveaux modules « Commande Intelligente de Climatiseur ».
* Prise en charge des modules « Netatmo-Météo ».
* ...

### Version 23/12/2022
* Bug-Fix Perte Auto-Adapt.
* Bug-Fix Disparition des tuiles Custom suite à une mise à jour.
* ...

### Version 23/10/2022
* Amélioration du protocole AuthFlow pour pallier aux manquements des utilisateurs
* Conformité de la présentation des commandes pour Jeedom v4.3 (Affichage des valeurs)

### Version 23/09/2022
* Amélioration du protocole AuthFlow pour une meilleure interactivité

### Version 17/09/2022
* Prise en charge du protocole AuthFlow pour l'authentification (nécessite d'obtenir une autorisation depuis le site Netatmo)

### Version 20/10/2021 (Beta)
* !!!! Mise à jour majeure !!!!
* Intégration des thermostats intelligents (Netatmo OpenTherm) y compris gestion ECS
* Importantes modifications dans le code du plugin
* Optimisations globales du traitement des données API
* Optimisations de la gestion des erreurs
* Optimisations des tuiles (dashboard)
* Panel (en version beta)

### Version 01/12/2020
* Optimisations diverses (error logs,...)
* Correction et amélioration des tuiles (dashboard, mobile)
* Modification commande action "consigne" de type slider à type message avec endtime
* Amélioration de la prise en charge de la commande "endtime" saisie en minutes/format date/timestamp

### Version 09/10/2020
* Arrêt du support pour le plugin en Jeedom V3. Donc pour Jeedom V4:
  - Optimisations diverses (error logs,...)
  - Mise à jour des commandes (Type Generic)
  - Compatibilité avec l'app mobile Jeedom
  - Prise en charge des retours Webhook
  - ...

### Version 1.0 27/04/2020
* Correction et amélioration mineures des tuiles (dashboard, mobile)
  - Signalement et affichage des alertes "error" sur la tuile.

### Version 25/03/2020
* Installation de plugins
* Mise à jour de plugins
