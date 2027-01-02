---
layout: default
title: Changelog MyVaillant
lang: fr_FR
pluginId: MyVaillant
---

# Changelog

<img align="right" src="../images/MyVaillant_icon.png" width="100" alt="Icône du plugin MyVaillant">

## MyVaillant - Plugin pour Jeedom (intégration des équipements Vaillant/Saunier-Duval pilotés par myVAILLANT ou MiGo Link)

* Installation du plugin [MyVaillant](https://limad.github.io/plugins-docs/plugin-MyVaillant/fr_FR/#tocAnchor-1-3).
* Topic dédié au plugin sur le [forum Jeedom](https://community.jeedom.com/search?q=MyVaillant&order=latest).
* [Documentation du plugin](https://limad.github.io/plugins-docs/plugin-MyVaillant/).

### Liste des évolutions majeures de la version courante

>*Liste non-exhaustive. Les changements mineurs et/ou corrections de bugs ne figurent pas forcément ici.*

### Version 02/01/2027 (bêta)

* **Jeedom 4.4 minimum** : le plugin demande maintenant Jeedom 4.4 ou plus récent.
* **Régulateurs VRC700** : la synchronisation fonctionne de nouveau, avec les commandes de zone ; mode « Confort » ajouté ; refroidissement réglable sur 1 à 99 jours ; consigne d'eau chaude au demi-degré. Vos retours sont les bienvenus sur ces régulateurs.
* **Pompes à chaleur** : le COP (chauffage et eau chaude) est calculé une fois par jour pour la veille ; une alerte de COP faible et son seuil se règlent dans la configuration du plugin ; la ventilation ne fausse plus le COP ; les installations à plusieurs pompes à chaleur sont prises en compte.
* **Énergie** : les jours manqués (box éteinte, service Vaillant indisponible) sont rattrapés sur une semaine ; le coût annuel porte sur 12 mois complets.
* **Plusieurs installations sur un même compte** : chacune garde ses équipements et son type de régulateur ; si l'une ne répond pas, les autres sont quand même synchronisées et le message indique laquelle manque.
* **Absence et dates** : l'absence est bien enregistrée par l'installation ; les heures de début et de fin (absence, refroidissement, dérogation) sont justes, été comme hiver.
* **Réglages respectés** : les minimum et maximum des curseurs que vous avez modifiés sont conservés à la synchronisation ; les durées par défaut de la page de l'équipement sont appliquées ; la virgule est acceptée dans les températures.
* **Valeurs affichées** : une mesure absente n'est plus enregistrée à 0 ; en mode Auto, la consigne affichée est la bonne en dehors des plages horaires ; une alarme en cours n'est plus effacée quand la lecture échoue.
* **Connexion** : moins de déconnexions, et une pause automatique si Vaillant refuse les identifiants.
* **Traductions** : textes manquants ajoutés et erreurs corrigées dans les 5 langues.

### Version 20/12/2026

* **EEBUS (avec le plugin eebus)** : le plugin eebus peut, grâce à MyVaillant, activer EEBUS sur la passerelle et approuver ou retirer Jeedom comme appareil de confiance, sans passer par l'application myVAILLANT ou MiGo Link.
* **Photovoltaïque** : nouvelles commandes en temps réel (production, soutirage, injection, charge de la batterie, autoconsommation, taux d'autoconsommation et d'autarcie), créées automatiquement sur l'équipement Home quand votre installation remonte ces données.
* **Corrections** : une zone sans nom reçoit un nom par défaut à sa création ; plus de faux avertissement dans le log après une action réussie.

### Version 04/12/2026

* **Assistant IA (plugin MCP Server)** : un assistant IA peut consulter les codes défaut, la synthèse par période, le bilan annuel et la tendance du COP, en lecture seule et sans appel au cloud myVAILLANT ; voir la section « Assistant IA » de la configuration.

### Version 16/11/2026

* **Divers** : icône du plugin allégée, le menu Plugins de Jeedom s'affiche plus vite (rendu identique).

### Version 06/11/2026

* **Types génériques** : la consigne pilotée par Alexa ou Matter est bien celle de la zone (et non plus la courbe de chauffe ou l'absence) ; la température extérieure n'est plus lue comme la température de la maison ; eau chaude : mode, consigne et température reconnus ; humidité et puissance reconnues ; bornes des consignes alignées sur les réglages ; le type générique se choisit dans une liste dans le tableau des commandes ; un choix manuel n'est plus écrasé à la synchronisation. Correction automatique à la mise à jour.

### Version 13/07/2026

* Nouvelle vue **Consommations** sur l'équipement Home : conso électrique/gaz/environnementale par usage, COP et tendance sur 12 mois, corrélation COP/température extérieure, codes défaut, téléchargement du rapport annuel.
* Suivi automatique du **COP glissant** (calcul horaire), avec modèle de scénario d'alerte fourni.
* Nouvelles actions selon votre matériel : boost/désactivation ventilation, courbe de chauffe et limites par circuit.
* Nouveau bouton **Synchroniser sans reconnexion**, plus fiable en cas de coupure temporaire (n'échoue plus en forçant une reconnexion complète risquée).
* Traduction complète du plugin en **anglais, allemand et espagnol** (en plus du français).
* Corrections de fiabilité de la synchronisation et de bugs d'affichage (mode chauffage/refroidissement, codes défaut désormais bien rattachés à l'équipement).
* Audit sécurité et qualité du code.

### Version 16/12/2023

* Bug-Fix Commandes "action".
* Bug-Fix Commandes "info" consommations.
* Optimisations diverses (erreurs, logs...).

### Version 09/04/2023

* Version Beta.
