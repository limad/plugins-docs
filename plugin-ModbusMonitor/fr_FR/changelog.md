---
layout: default
title: Modbus Monitor — Changelog
lang: fr_FR
pluginId: ModbusMonitor
---

# Changelog Modbus Monitor

## Version en cours de développement

### 09/12/2026

- **Sécurité et fiabilité** : un registre refusé par l'appareil ne fait plus perdre toute la lecture, seule la commande concernée reste sans nouvelle valeur ; une réponse incomplète est rejetée au lieu de donner une valeur fausse ; une commande mal réglée (aucun registre, fonction inconnue) est ignorée avec un message dans le log ; la connexion à la passerelle reste ouverte entre deux lectures.
- **Nouveautés et corrections** : les textes s'affichent sans caractères parasites et respectent l'inversion des octets ; les entrées tout-ou-rien (fonctions 01 et 02) valent 0 ou 1 ; la lecture des registres d'entrée (fonction 04) fonctionne avec tous les appareils ; le lissage « Aucun » choisi sur un index d'énergie est conservé.

### 07/12/2026

- **Nouveautés et corrections** : traductions mises à jour.

### 05/12/2026

- **Sécurité et fiabilité** : le daemon ne se bloque plus quand la passerelle coupe la connexion (redémarrage, inactivité), il se reconnecte seul ; une passerelle injoignable ne bloque plus la lecture pendant deux minutes ; une coupure passagère de la base de données n'arrête plus le daemon ; moins de requêtes par cycle, les registres voisins étant lus ensemble quel que soit leur format.
- **Énergie** : consommations arrondies à 0,1 kWh ; l'historique des index garde la valeur maximale au lieu d'une moyenne par heure.
- **Interface** : une seule table de commandes, titrée avec le nom de l'équipement ; infobulles sur les boutons des commandes et de la barre d'outils ; ligne de résumé retirée, mise en page plus claire.

### 04/12/2026

- **Sécurité et fiabilité** : le daemon de lecture démarre vraiment et repart après un redémarrage de Jeedom ; le cycle de lecture réglé sur l'équipement est respecté (la lecture se faisait sinon toutes les minutes).

### 03/12/2026

- **Énergie** : nouvelle case « Index d'énergie » sur une commande info numérique ; le plugin crée les consommations du jour, de la veille, du mois, du mois précédent et de l'année, calculées à partir de l'index et de son historique, et les supprime quand la case est décochée.
- **Interface** : table de commandes revue : Afficher, Historiser et Inverser visibles en mode compact, boutons regroupés, réglages Modbus en mode édition.

### 22/11/2026

- **Nouveautés et corrections** : les widgets iso se mettent à jour dès qu'un nouveau pack est publié, sans attendre une nouvelle version du plugin.

### 16/11/2026

- **Divers** : icône du plugin allégée, le menu Plugins de Jeedom s'affiche plus vite (rendu identique).

### 09/11/2026

- **Sécurité et fiabilité** : les widgets installés avec le plugin proviennent d'une version figée et sont vérifiés avant installation.

### 08/11/2026

- **Sécurité et fiabilité** : les widgets ne sont téléchargés que s'ils ont changé ; vos widgets personnalisés ne sont jamais écrasés ; message plus clair dans le log en cas d'échec du téléchargement.

### 29/10/2026

- **Interface** : titre « Gestion - Modbus Monitor » sur la page du plugin ; tuiles Documentation et Community placées en dernier.

### 23/10/2026

- **Nouveautés et corrections** : traductions mises à jour.

### 17/10/2026

- **Sécurité et fiabilité** : la page du plugin fonctionne avec les protections renforcées du navigateur.

### 15/10/2026

- **Nouveautés et corrections** : widget par défaut appliqué aux nouvelles commandes ; bouton « Défaut config » pour le réappliquer à toutes les commandes d'un équipement.

### 20/09/2026

- **Nouveautés et corrections** : cycle de lecture réglable par équipement (30 s à 5 min) ; import et export d'un équipement complet (configuration et commandes) ; bouton « Informations brutes » ; tableau des commandes compact avec mode édition ; fenêtres Scan et Testeur revues, avec création d'une commande depuis le testeur ; registres voisins lus en une seule requête.
- **Sécurité et fiabilité** : l'import et l'export ne concernent que les équipements Modbus Monitor ; les fichiers importés sont supprimés après import ; une commande d'écriture affiche une erreur au lieu d'un faux succès.

## Versions précédentes

### 27/02/2023

- **Nouveautés et corrections** : première version du plugin.

[Voir la documentation](./)
