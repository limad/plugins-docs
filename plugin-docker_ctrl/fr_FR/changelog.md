---
layout: default
title: Docker Ctrl — Changelog
lang: fr_FR
pluginId: docker_ctrl
icon: /plugin-docker_ctrl/images/docker_ctrl_icon.png
---

# Changelog Docker management

>**IMPORTANT**
>
>Pour rappel s'il n'y a pas d'information sur la mise à jour, c'est que celle-ci concerne uniquement de la mise à jour de documentation, de traduction ou de texte.


# 04/12/2026

- Assistant IA : avec le plugin MCP Server, deux outils de lecture (conteneurs, mises à jour connues), sans logs, variables d'environnement ni configuration des hôtes

# 13/10/2026

- Statistiques conteneurs récupérées en parallèle (≈10× plus rapide : 19 s → 2 s pour 10 conteneurs)
- Débits réseau/disque calculés sur les octets exacts (plus d'arrondi à 0,1 Go)
- Une action (démarrer/arrêter/redémarrer) qui dépasse 15 s n'est plus rejouée en double via le CLI
- Vérification des mises à jour : le résultat n'est plus effacé au second passage
- Sauvegarde/restauration : une erreur de `tar` est désormais remontée (plus de faux succès)
- « Tout ajouter » (découverte) : une seule synchronisation par hôte au lieu d'une par conteneur
- Lien d'accès du panel Zoo : remplacement de `#internal#` insensible à la casse
- Fichier compose temporaire créé en 0600

# 16/02/2026

- Correction de bugs

# 01/09/2024

- Amélioration de la fonction de backup
- Correction d'un soucis sur le lien d'accès (non remplacement de #internal#)

# 06/05/2022

- Correction d'un problème d'installation sur Raspberry Pi
- Ajout de la compatibilité Smart
