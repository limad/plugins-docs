# Configuration

## Activer le panel (vue Consommations)

En haut de la page de configuration du plugin, la section **Panel** propose une case **Afficher le panneau desktop** (élément standard Jeedom pour les plugins de type "panel"). Elle doit être cochée pour que la vue **Consommations** apparaisse comme une entrée dédiée dans le menu **Accueil** de Jeedom (Accueil => MyVaillant).

## Configuration des équipements

Préalable : les paramètres d'authentification sont renseignés et la synchronisation a été effectuée (voir la section "Comment installer ce plugin ?" ci-dessus).

La liste des équipements est accessible depuis le menu **Plugins => Confort => MyVaillant** :

![configuration3](https://limad.github.io/plugins-docs/plugin-MyVaillant/images/MyVaillant_doc3.PNG)

En cliquant sur un équipement, vous retrouvez sa configuration standard Jeedom :

- **Nom de l'équipement** : librement modifiable.
- **Objet parent** : l'objet Jeedom auquel appartient l'équipement (emplacement de la tuile).
- **Activer** : active l'équipement et la synchronisation périodique de ses informations.
- **Visible** : affiche l'équipement sur le dashboard.
- **Identifiant** : identifiant unique de l'équipement.
- **Type** : type de l'équipement (**Home**, **Zone** ou **ECS**).

![configuration3](https://limad.github.io/plugins-docs/plugin-MyVaillant/images/MyVaillant_doc4.PNG)

## Configuration des commandes (infos et actions)

Les commandes disponibles sont accessibles depuis l'onglet **Commandes** de l'équipement, classées en **infos** et **actions**.

- **Afficher** : affiche la commande sélectionnée (tuiles "core" uniquement).
- **Historiser** : conserve l'historique de la commande "info" sélectionnée.
- **Tester** : exécute la commande "action" sélectionnée.
- La roue crantée ouvre la configuration avancée de la commande (méthode d'historisation, widget...).

## Paramètres additionnels

- **Prix du kWh** : prix TTC de votre électricité, utilisé pour estimer le coût affiché dans la vue **Consommations** (laisser vide pour ne pas afficher de coût). Une alerte signale si ce prix n'a pas été mis à jour depuis plus d'un an.

## Alerte COP (scénario)

Le plugin calcule un **COP glissant** chaque heure (commande "COP live (chauffage + ECS)" sur l'équipement Home) — utile pour détecter un entartrage, un filtre encrassé ou du givre mal résorbé. Pour être notifié en cas de COP anormalement bas, importez le modèle de scénario fourni (menu **Scénarios**, bloc d'action "Code", coller le contenu de `core/config/scenario_cop_optimisation.php`) et adaptez-le à votre commande de notification.

## Assistant IA (plugin MCP Server)

Si le plugin **MCP Server** (`mcp_jeedom`) est installé et actif, MyVaillant lui fournit automatiquement quatre outils en lecture seule, sans configuration :

- `ext__MyVaillant__get_diagnostic_codes` : erreur en cours et derniers codes signalés par appareil (code, libellé), nombre de passages en erreur sur la période ;
- `ext__MyVaillant__get_period_summary` : énergie par usage sur une période (électricité, gaz, chaleur produite, énergie environnementale), COP pour une pompe à chaleur, coût estimé ;
- `ext__MyVaillant__get_yearly_report` : bilan d'une année (totaux, COP, coût, comparaison avec l'année précédente, détail mensuel) ;
- `ext__MyVaillant__get_cop_trend` : COP mois par mois (chauffage, eau chaude, froid), comparé à l'année précédente, et par tranche de température extérieure.

Les calculs reposent sur l'historique enregistré dans Jeedom : aucun appel au cloud myVAILLANT. Ne sont pas exposés : le pilotage (passer par les commandes), le rapport CSV du cloud, la synchronisation de l'historique et tout identifiant (compte, système, numéro de série complet).
