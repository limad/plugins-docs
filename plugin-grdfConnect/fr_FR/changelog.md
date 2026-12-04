---
layout: default
title: grdfConnect changelog
lang: fr_FR
pluginId: grdfConnect
---
# Changelog

>**IMPORTANT**
>
>Pour rappel s'il n'y a pas d'information sur la mise à jour, c'est que celle-ci concerne prbablement la mise à jour de documentation, de bugs mineur ou alors j'ai pas le temps !!!.

# 04/12/2026
- **Assistant IA** : avec le plugin **MCP Server**, un assistant IA peut consulter votre consommation de gaz (par jour, mois ou année, en kWh et en €) et la comparer à l'année précédente, y compris corrigée de la météo. Lecture seule ; aucun identifiant ni numéro PCE n'est transmis. Voir la section « Assistant IA » de la documentation

# 16/11/2026
- Icône du plugin allégée, le menu Plugins de Jeedom s'affiche plus vite (rendu identique).

# 06/11/2026
- Types génériques : la température extérieure est une température météo (le compteur n'apparaît plus comme une sonde de température dans Alexa ou Matter) ; consommation du jour en « consommation journalière », plus de type sur les autres consommations ; index en m³ ; plus de famille « Électricité » sur le compteur gaz
- Un type ou une unité choisis à la main ne sont plus écrasés. Correction automatique à la mise à jour

# 15-11-2024
- Remplacement de la class guzzle par une class interne
- Améliration de la compatibilité PHP8
- Rétablissement des commandes comparaisons
- Rétablissement des commandes seuils
- Optimisations diverses.

# 11/10/2023
- Mise à jour du code d'authentification.
# 25/02/2023
- Ajout d'une commande Info "DeltaT" (18 - température).
- Ajout d'une commande Info "Thermostabilité" kWh/°C DeltaT.
- Amélioration du bouton synchroniser l'historique (possibilité de réinitialiser l'historique).
- Améliorations sur le panel.
- Optimisations diverses.
# 21/01/2023
- Mise à disposition du plugin en version beta


0000|[2023-02-25 21:12:04][DEBUG] : Ajax::getCompare  --return: 
[
["eqId":"737","dataLogId":"conso_month1","name":"Conso mois - Period_1","eqName":"PCE Joss","unite":"kWh","date_start":"2022-01-31","date_end":"2023-01-01","sum_period":1700,"periodicity":"month","sum_cost":250,"nbDays":336,"nb_values":12,"avg":142,
"data":[[1643673600000,227],[1646092800000,140],[1648771200000,95],[1651363200000,28],[1654041600000,24],[1656633600000,15],[1659312000000,15],[1661990400000,33],[1664582400000,42],[1667260800000,120],[1669852800000,555],[1672531200000,406]]],

["eqId":"737","dataLogId":"conso_month2","name":"Conso mois - Period_2","eqName":"PCE Joss","unite":"kWh","date_start":"2021-01-31","date_end":"2022-01-01","sum_period":2024,"periodicity":"month","sum_cost":293,"nbDays":336,"nb_values":12,"avg":169,

"data":[[1612137600000,379],[1614556800000,237],[1617235200000,116],[1619827200000,29],[1622505600000,9],[1625097600000,28],[1627776000000,20],[1630454400000,22],[1633046400000,41],[1635724800000,382],[1638316800000,328],[1640995200000,433]]]
]