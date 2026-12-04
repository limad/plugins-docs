---
layout: default
title: helloWatt changelog
lang: fr_FR
pluginId: helloWatt
---
# Changelog

>**IMPORTANT**
>
>Pour rappel s'il n'y a pas d'information sur la mise à jour, c'est que celle-ci concerne probablement la mise à jour de documentation, de bugs mineurs ou alors j'ai pas le temps !!!.

# 04/12/2026
- **AI assistant**: with the **MCP Server** plugin, an AI assistant can read your electricity and gas consumption (per day, month or year, in kWh and €), compare it with the previous year and give today's and tomorrow's Tempo colour. Read-only; no login or meter number is sent. See the "AI assistant" section of the documentation

# 16/11/2026
- Lighter plugin icon, so Jeedom's Plugins menu shows up faster (same look).

# 06/11/2026
- Generic types: daily consumption and production as "daily consumption / production", no type on monthly and yearly totals; temperature in °C, weather type; no "Electricity" family on gas meters
- A type or unit chosen by hand is no longer overwritten. Fixed automatically on update

# 08/04/2026
- Correction du cron qui ne fonctionnait qu'une heure sur deux au lieu d'alterner correctement
- Correction du widget custom qui ne s'affichait pas (dead code)
- Sécurisation du mot de passe (chiffrement automatique en base)
- Amélioration des performances de synchronisation (réduction significative des requêtes SQL)
- Reconnexion automatique en cas d'expiration de session Hello Watt
- Ajout de la protection contre la suppression accidentelle des commandes
- Ajout de nouveaux endpoints API (contrats, ecowatt, analyse tarifaire)
- Gestion automatique du fuseau horaire Europe/Paris pour les requêtes API
- Définitions des commandes externalisées dans `helloWatt.commands.json` avec templates iso-widget
- Compatibilité Jeedom 4.4+ : migration complète jQuery vers vanilla JS (domUtils, jeedomUtils, Sortable.js)
- Nettoyage du code : suppression des commentaires obsolètes, console.log, code mort
- Nettoyage automatique des données à la désinstallation du plugin
- Nombreuses corrections de bugs et optimisations

# 11/03/2024
- Optimisations diverses.

# 21/02/2023
- Mise à disposition du plugin en version beta
