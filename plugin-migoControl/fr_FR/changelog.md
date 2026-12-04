---
layout: default
title: Migo Control — Changelog
lang: fr_FR
pluginId: migoControl
---

# Changelog Migo Control

## Version en cours de développement

### 04/12/2026

- **Assistant IA** : avec le plugin **MCP Server**, un assistant IA peut consulter le suivi du chauffage en lecture seule (pièces, temps de chauffe par jour ou par mois, détail d'une journée, statistiques de température), sans appel au cloud Migo ; voir la section « Assistant IA » de la documentation

### 16/11/2026

- **Divers** : icône du plugin allégée, le menu Plugins de Jeedom s'affiche plus vite (rendu identique).

### 09/11/2026

- **Sécurité et fiabilité** : le pack de widgets n'est installé que s'il correspond exactement à la version attendue ; plus aucun téléchargement s'il est déjà à jour.

### 08/11/2026

- **Sécurité et fiabilité** : installation du pack de widgets plus fiable lors d'une mise à jour de plusieurs plugins ; vos widgets personnalisés ne sont jamais écrasés.

### 06/11/2026

- **Nouveautés et corrections** : le choix de mode d'une pièce propose désormais Home, Hors-gel et Max (l'ancienne option ne fonctionnait pas) ; ce mode peut être piloté depuis l'application mobile et les assistants vocaux ; batterie affichée en % (0 à 100).
- **Sécurité et fiabilité** : la synchronisation n'écrase plus vos réglages de type générique, d'unité ou de bornes sur les commandes.

### 29/10/2026

- **Nouveautés et corrections** : affichage plus sûr des messages d'erreur sur la tuile ; titre de la page du plugin harmonisé.

### 28/10/2026

- **Nouveautés et corrections** : fin des erreurs d'historique sur les commandes contenant de longs textes (listes de plannings, de profils, de modules).

### 23/10/2026

- **Nouveautés et corrections** : bouton pour afficher ou masquer le mot de passe Migo ; traductions mises à jour.

### 19/10/2026

- **Nouveautés et corrections** : corrections d'affichage des tuiles (heure de fin, coins arrondis, position de la consigne) ; le sélecteur de date et d'heure s'ouvre correctement ; la tuile n'altère plus l'affichage du plugin Netatmo Energie.

### 17/10/2026

- **Nouveautés et corrections** : tuiles dashboard et mobile plus fiables.

### 16/10/2026

- **Sécurité et fiabilité** : connexion plus robuste quand la session Migo est refusée après renouvellement.

### 15/10/2026

- **Nouveautés et corrections** : nouveaux widgets appliqués aux commandes, avec le bouton « Défaut config » pour les remettre ; confirmation de « Supprimer tous » dans une fenêtre Jeedom.

### 14/10/2026

- **Nouveautés et corrections** : la page de statistiques (annuelles, mensuelles, détail) fonctionne de nouveau ; passage du plugin en bêta.
- **Sécurité et fiabilité** : les jetons de connexion ne sont plus écrits dans les logs ; le panneau n'affiche que les équipements que l'utilisateur a le droit de voir.

### 13/10/2026

- **Nouveautés et corrections** : panneau : la navigation par jour met à jour le graphique, dates au format jour/mois/année ; panneaux accessibles aux utilisateurs non administrateurs ; les actions répondent plus vite (relecture de l'équipement en arrière-plan) ; statistiques calculées une fois par jour ; icônes de la tuile visibles aussi depuis l'extérieur.
- **Sécurité et fiabilité** : mots de passe et secrets retirés des logs ; connexions sécurisées toujours vérifiées ; une mise à jour du plugin n'échoue plus si le compte Migo n'est pas configuré.

### 07/10/2026

- **Nouveautés et corrections** : correction d'une erreur de connexion dans certains cas.

### 25/09/2026

- **Sécurité et fiabilité** : connexion au service Migo plus fiable.

### 20/09/2026

- **Nouveautés et corrections** : les mises à jour du plugin échouaient : corrigé ; licence AGPL-3.0.
- **Sécurité et fiabilité** : mot de passe enregistré chiffré ; plusieurs failles de sécurité corrigées.

### 28/09/2025

- **Nouveautés et corrections** : première version du plugin Migo Control.
