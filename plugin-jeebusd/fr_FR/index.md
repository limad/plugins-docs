---
layout: default
title: Plugin Ebusd
lang: fr_FR
pluginId: jeebusd
---

# Description

Le plugin **Ebusd** permet de piloter dans Jeedom les équipements de chauffage reliés au bus eBUS (chaudières, régulateurs…).

Il s'appuie sur le logiciel `ebusd` et sait découvrir automatiquement les équipements présents sur le bus.

# Prérequis

- Un adaptateur eBUS dédié (eBUS adapter v3 ou plus récent, adaptateur Shield/ESP32…).
- Cet adaptateur peut être :
  - branché en USB ou en série sur la box ;
  - accessible sur le réseau ;
  - un adaptateur avec micro-ebusd embarqué (API HTTP).

Les adaptateurs récents utilisent le protocole « enhanced » : le module `ttyebus` des anciens montages sur GPIO n'est plus pris en charge.

# Installation

1. Installez et activez le plugin.
2. Lancez l'installation des dépendances. Elle installe le paquet `ebusd` correspondant à l'architecture et à la version de Debian de la box.
3. Choisissez l'emplacement de l'adaptateur dans la configuration du plugin, puis sauvegardez.
4. Démarrez le démon.

La version d'ebusd installée s'affiche en haut de la page de configuration (« Non installé » si le paquet est absent).

En mode **micro-ebusd**, aucun démon ebusd local n'est utilisé : Jeedom interroge directement l'adaptateur.

# Configuration du plugin

## Général

- **Emplacement gateway eBus** : comment Jeedom accède au bus.
  - *Réseau* : démon ebusd local et adaptateur distant.
  - *micro-ebusd (API HTTP)* : API embarquée sur l'adaptateur.
  - un port série ou USB local, *Auto* ou *Perso*.
- **Adresse du gateway** (mode Réseau) : adresse IP et port de l'adaptateur.
- **Adresse micro-ebusd** (mode micro-ebusd) : adresse IP et port de l'API HTTP. Le bouton **Scanner micro-ebusd** crée les équipements.
- **Emplacement Config** : dossier des définitions eBUS. Le plugin propose ses propres dossiers (définitions officielles complétées par les registres décodés par le plugin) ; *Auto* utilise la configuration officielle ebusd en ligne.
- **Mode avancé (ens)** : protocole « enhanced », requis pour les adaptateurs récents dans ce mode.
- **Latence du gateway (ms)** : 0 pour un adaptateur USB local, 10 pour un adaptateur réseau.

## Démon ebusd

- **Port du Serveur HTTP** (défaut 8878) et **Port du Serveur TCP** (défaut 8888).
- **Intervalle de scrutation** (secondes, défaut 30).
- **Timeout de réception (ms)** (défaut 1000).
- **Lecture seule** : le démon n'écrit jamais sur le bus. Aucune commande de contrôle possible.
- **Ignorer le test du périphérique** : ne vérifie pas que le port est bien un adaptateur eBUS.
- **Niveau de log du démon** : zone (Main, Network, Bus, Update, All) et niveau (Error, Notice, Info, Debug). Option **Log données brutes**.

## MQTT

Optionnel : le démon ebusd publie aussi les valeurs vers un broker MQTT externe.

- **Activer Mqtt**, **Hôte Mqtt**, **Port broker** (défaut 1883).
- **Utilisateur Mqtt** et **Mot de passe Mqtt** (stocké chiffré).

## Actions avancées

- **Synchroniser** : scanne le bus et crée ou met à jour les équipements (modes Réseau et série).

## Fonctionnement du démon

- ebusd tourne sous le contrôle du plugin ; ses messages sont repris dans le log `jeebusd_daemon`, au format Jeedom.
- Un **listener** suit le bus en continu et met à jour les commandes dès qu'une valeur change (log `jeebusd_listener`). Il attend ebusd au démarrage, se reconnecte seul après une coupure et est relancé automatiquement s'il s'arrête.
- Les lectures périodiques passent par une tâche dédiée. Si le gateway ne répond plus deux fois de suite, les lectures sont suspendues jusqu'à son retour, pour ne pas encombrer le bus.

# Équipements

Les équipements sont créés automatiquement :

- par le bouton **Synchroniser** (démon démarré et bus détecté) ;
- ou par **Scanner micro-ebusd** en mode micro-ebusd.

Chaque circuit eBUS détecté devient un équipement.

La page d'accueil du plugin propose aussi : **Configuration**, **Santé**, **Supprimer tout**, la création du **régulateur de chauffage**, et les outils **Testeur**, **Scan**, **Decode** et **Sys** (réservés aux administrateurs) :

- **Testeur** : liste les commandes dont la valeur a changé et compare deux relevés pris avant et après une action ;
- **Scan** : balaie en lecture seule les registres d'un circuit ;
- **Decode** : décode ou encode une trame eBUS ;
- **Sys** : console de diagnostic et scripts ebusd en lecture seule.

Sur la page d'un équipement :

- paramètres Jeedom habituels : nom, objet parent, catégorie, activer, visible ;
- **Identifiant**, **Scan Id** et **Home** : informations en lecture seule issues du scan ;
- **Auto-actualisation (cron)** : expression cron de lecture des valeurs (toutes les 5 minutes par défaut). Décaler les circuits (ex. `3-59/10 * * * *`) évite de les interroger tous à la même minute. L'intervalle s'affiche aussi en vue tableau ;
- dates de **Création** et de dernière communication ;
- bouton **Défaut config**.

# Commandes

- **Commandes info** : les valeurs lues sur le bus (températures, états, identification de l'appareil…). Numériques ou texte selon la donnée.
- **Commandes action** : écriture d'une valeur sur le bus (curseur, liste ou valeur fixe), sauf en mode Lecture seule.
- **Rafraîchir** : relit les valeurs de l'équipement.

Les commandes utilisent par défaut les widgets du pack « iso » lorsqu'il est installé.

Une valeur absente renvoyée par ebusd (`-`) est ignorée : la commande garde sa dernière valeur. Les commandes ne sont jamais supprimées automatiquement quand ebusd ne les renvoie plus.

# Régulateur de chauffage intégré

Facultatif : le bouton **Ajouter un régulateur** crée un équipement qui calcule toutes les 60 s la température de départ à envoyer à la chaudière.

- **Loi d'eau** : départ = consigne + décalage + pente × (consigne − température extérieure), borné entre un départ minimal et maximal.
- **Correction** par la température intérieure (gain proportionnel et intégral bornés). Sans mesure récente, le régulateur suit la seule courbe.
- **Consignes** Confort, Eco et Hors-gel, hystérésis, coupure été, consigne d'eau chaude.

Il est créé en **simulation** : tout est calculé et historisé, rien n'est envoyé. Une fois **Piloter la chaudière** coché, il envoie sa consigne toutes les 10 s, et seulement si aucun autre régulateur (thermostat d'ambiance, MiGo…) n'écrit sur le bus. Si Jeedom cesse d'envoyer, la chaudière reprend ses propres réglages après environ 14 minutes.

# FAQ / Dépannage

**La synchronisation échoue avec « démon non démarré ».**
Démarrez le démon depuis la page de configuration et vérifiez l'emplacement de l'adaptateur.

**Message « Signal ebus not acquired ».**
Le démon tourne mais ne reçoit rien du bus. Vérifiez le câblage, l'adresse du gateway, le mode avancé (ens) et la latence.

**Aucune commande action ne fonctionne.**
Vérifiez que l'option **Lecture seule** est décochée.

**Où trouver plus de détails ?**
Activez le niveau Debug dans les logs Jeedom (log `jeebusd`) et, si besoin, le niveau de log du démon ebusd.
