---
layout: default
title: Changelog Ebusd
lang: fr_FR
pluginId: jeebusd
---

# Changelog

### 11/12/2026
- **Sécurité et fiabilité** : le listener attend ebusd au démarrage, se reconnecte seul après une coupure et est relancé automatiquement s'il s'arrête (log `jeebusd_listener`) ; l'arrêt du démon ne touche plus d'autres processus dont le nom contient « ebusd ».
- **Nouveautés et corrections** : définitions eBUS réorganisées (valeurs décodées, copies et registres bruts séparés) ; nouveaux registres décodés (compteur de mises sous tension, entrées de sonde) ; boutons **Import JSON** et **Exporter des commandes…**, installation `ttyebus` et sauvegardes retirés ; ménage dans le code et les fichiers du plugin.

### 10/12/2026
- **Nouveautés et corrections** : **Testeur** avec tableau triable et relevés avant/après par lecture directe sur le bus ; **Scan** en lecture seule, erreurs signalées ; console **Sys** réparée, avec des scripts ebusd en lecture seule ; nombre exact de démarrages brûleur et vitesse moyenne du ventilateur, en chauffage et en eau chaude ; réception des valeurs envoyées par un adaptateur à firmware ebus-v5.
- **Sécurité et fiabilité** : retrait d'une lecture qui effaçait des compteurs de maintenance de la chaudière ; l'âge maximal des valeurs relues suit l'intervalle d'actualisation.

### 09/12/2026
- **Régulateur de chauffage intégré** (facultatif) : loi d'eau et correction par la température intérieure, en simulation par défaut.
- **Énergie** : compteurs de gaz et d'électricité de la chaudière (jour, mois, année, total ; chauffage et eau chaude), synchronisation de son horloge.
- **Nouveautés et corrections** : définitions eBUS officielles à jour, complétées par les registres décodés du plugin ; port HTTP d'ebusd par défaut 8878 ; intervalle d'actualisation affiché en vue tableau ; une valeur absente (`-`) n'écrase plus une commande numérique ; moins de trafic sur le bus.

### 08/12/2026
- **Sécurité et fiabilité** : les lectures périodiques tournent dans une tâche dédiée et sont suspendues quand le gateway ne répond plus ; ebusd est rechargé si des circuits manquent après le démarrage ; les commandes ne sont plus supprimées quand ebusd ne les renvoie pas ; clé API masquée dans les logs.
- **Nouveautés et corrections** : logs d'ebusd et du listener au format Jeedom ; nombreux registres de la chaudière décodés (états, actionneurs, phases de cycle) ; écriture de la consigne d'eau chaude et de la courbe de chauffe ; énergie brûleur calculée (chauffage et eau chaude) ; indicateur d'encrassement de l'échangeur eau chaude ; accents corrigés.

### 07/12/2026
- **Nouveautés et corrections** : les outils **Testeur**, **Scan** et **Decode** s'ouvrent dans de vraies fenêtres ; ebusd ne s'arrête plus avec la tâche cron qui l'a lancé ; corrections de définitions eBUS Vaillant.

### 22/11/2026
- **Nouveautés et corrections** : mise à jour des widgets « iso » selon la date du pack.

### 20/11/2026
- **Sécurité et fiabilité** : ports et chemins USB vérifiés avant usage.

### 16/11/2026
- **Nouveautés et corrections** : widgets « iso » mis à jour.

### 14/11/2026
- **Nouveautés et corrections** : les widgets « iso » ne forcent plus de retour à la ligne.

### 09/11/2026
- **Nouveautés et corrections** : installation des widgets plus sûre (version figée et vérifiée).

### 08/11/2026
- **Nouveautés et corrections** : vérification des widgets avant leur téléchargement ; passage en bêta privée.

### 29/10/2026
- **Nouveautés et corrections** : titre de la page de gestion ; tuiles Documentation et Community placées en dernier.

### 23/10/2026
- **Nouveautés et corrections** : mise à jour des traductions.

### 17/10/2026
- **Nouveautés et corrections** : correction du tri des tableaux.

### 15/10/2026
- **Nouveautés et corrections** : widgets « iso » appliqués aux commandes.

### 14/10/2026
- **Nouveautés et corrections** : refonte des fenêtres et des vues ; données du plugin protégées contre un accès sans authentification ; passage en bêta.

### 13/10/2026
- **Nouveautés et corrections** : accès au port série plus sûr.

### 03/10/2026
- **Nouveautés et corrections** : correction du port HTTP proposé par défaut.

### 20/09/2026
- **Nouveautés et corrections** : mise à jour générale du plugin.

### 17/12/2023
- **Nouveautés et corrections** : première version.
