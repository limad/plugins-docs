# Configuration

## Configuration des équipements

Préalable : vous avez déjà renseigné les paramètres d'authentification et synchronisé le plugin avec les serveurs Netatmo. (Voir section 2 "Comment installer ce plugin ?")

La configuration des équipements Netatmo Energie est accessible à partir du menu Plugin => Confort => naEnergie :

![configuration3](https://limad.github.io/plugins-docs/plugin-naEnergie/images/naEnergie_screenshot4.PNG)

Une fois que vous cliquez sur un équipement, vous obtenez :

Vous retrouvez ici toute la configuration de votre équipement :

- **Nom de l'équipement** : nom de votre équipement (vous pouvez le modifier librement).
- **Objet parent** : objet parent auquel appartient l’équipement; c'est là que la tuile apparait.
- **Activer** : active l'équipement et synchronise ses informations périodiquement.
- **Visible** : rend l'équipement visible sur le dashboard.
- **Identifiant** : identifiant unique de l'équipement.
- **Type** : type d'équipement (Thermostat pour pièces avec thermostat / Valve pour vannes seulement).

![configuration3](https://limad.github.io/plugins-docs/plugin-naEnergie/images/naEnergie_doc4.PNG)

## Configuration des commandes infos et actions

Les commandes disponibles pour votre équipement sont accessibles depuis l'onglet **Commandes**. Elles sont classées par type : infos ou actions.

![configuration3](https://limad.github.io/plugins-docs/plugin-naEnergie/images/naEnergie_doc3.PNG)

- **Afficher** : active l’affichage de la commande sélectionnée (uniquement pour tuiles core).
- **Historiser** : historise la donnée de la commande info sélectionnée.
- Configuration avancée (petite roue crantée) : affiche la configuration avancée de la commande (méthode d’historisation, widget…)
- **Evaluer** : retourne la valeur de la commande info sélectionnée.
- **Tester** : teste la commande action sélectionnée.

Ce paramètre est disponible dans la page de l'équipement "Type de la tuile" :
- Default : le plugin utilise la tuile personnalisée (conseillé).
- Core : la tuile est gérée par le core Jeedom.

## Assistant IA (plugin MCP Server)

Si le plugin **MCP Server** (`mcp_jeedom`) est installé et actif, Netatmo-Energie lui fournit automatiquement quatre outils en lecture seule, sans configuration :

- `ext__naEnergie__get_rooms` : synthèse des pièces et de la maison (température, consigne, mode, profil suivant, chauffe en cours et temps de chauffe du jour, de la veille et du mois, batterie, signal, fenêtre ouverte, chaudière, température extérieure) ;
- `ext__naEnergie__get_heating_time` : temps de chauffe en heures par jour (92 jours au plus) ou par mois, par pièce et pour la chaudière ;
- `ext__naEnergie__get_day_detail` : une journée heure par heure (plages de chauffe, minutes de chauffe, températures et consignes moyennes) ;
- `ext__naEnergie__get_temperature_stats` : statistiques déjà stockées par le panel (températures, consigne moyenne, durée et taux de chauffe), par jour ou par mois.

Les outils ne lisent que les données de Jeedom : aucun appel à Netatmo, donc aucun effet sur le quota d'appels. Ne sont pas exposés : le pilotage (passer par les commandes), la météo (déjà lisible par les commandes), les jetons, identifiants de compte et ids de maison ou de modules.
