---
layout: default
title: Changelog JeeMarket
lang: fr_FR
pluginId: jeemarket
---

# Changelog plugin JeeMarket

>**IMPORTANT**
>
>Pour rappel s'il n'y a pas d'information sur la mise à jour, c'est que celle-ci concerne uniquement de la mise à jour de documentation, de traduction ou de texte.

# 18/12/2026

- Équipement **Technique**, Jeedom 4.7 : si votre box est connectée au Market avec **le même compte que le compte développeur** de JeeMarket, la liste de vos plugins est aussi lue par la nouvelle API REST du Market (dates des branches, état publié, installations, téléchargements, notes). Si la page « Mes plugins » ou des fiches deviennent illisibles, ces informations restent à jour par l'API (dépôt GitHub et différence stable/bêta d'avant conservés). Compte de la box différent, Jeedom antérieur à 4.7 ou box refusée par le Market : rien ne change, JeeMarket lit le Market comme avant. Les ventes, versements et boxs ne passent pas par l'API (le Market ne les ouvre pas à la session de la box)
- Fenêtre **Market** (branches, test GitHub) : tous les plugins sont testés dès l'ouverture, en 2 à 3 secondes au lieu d'environ 45 avec « Tout tester » (une seule requête GitHub pour tous les dépôts, dates des branches lues par l'API REST du Market quand elle est disponible). Les boutons Bêta et Stable sont donc grisés ou actifs selon l'état réel de chaque plugin, et non plus selon qu'il a été testé ou pas. Nécessite les fonctions GitHub activées dans la configuration du plugin ; sinon, rien ne change. Le bouton de ligne relance le test d'un seul plugin

# 07/12/2026

- **Deux équipements** : **JeeMarket Finances** (soldes, versements, gains, alertes, annonce quotidienne) et **JeeMarket Technique** (fiches des plugins, installations par plugin, branches, GitHub, boxs). Chacun se rafraîchit seul : avec des plugins uniquement gratuits, désactivez l'équipement Finances. À la mise à jour, l'équipement existant devient l'équipement Finances sans perte (commandes, historiques, scénarios) et l'équipement Technique est créé, avec les commandes d'installations et leur historique
- **Panel, nouvel onglet Installations** : nombre d'installations de chaque plugin publié et son évolution dans le temps (relevée à chaque actualisation de la liste des plugins)
- Si aucun de vos plugins publiés n'est payant, l'onglet **Gains** du panel est masqué automatiquement (réglage « Partie financière du panel » sur l'équipement pour forcer l'affichage ou le masquage)
- Configuration : l'email du compte développeur doit maintenant être une adresse valide (c'est l'email du compte, différent de votre identifiant Market)
- Modale **Market**, test GitHub : chaque branche est de nouveau comparée au Market, par date (le Market ne fournit plus le commit publié). **GitHub repris** ou **non repris** si GitHub a des commits plus récents que la dernière reprise par le Market
- Infobulles des boutons de la page de l'équipement et du tableau des commandes, qui ne s'affichaient plus
- Panel **Statistiques**, chiffres justes : un mois terminé est comparé au mois précédent **complet** (il ne l'était que sur le même nombre de jours) ; pour le mois en cours, la comparaison « à date », la moyenne par jour et la projection excluent la journée en cours, encore incomplète. Meilleur jour : ex æquo signalés
- Panel **Statistiques**, lisibilité : axes lisibles en thème sombre, étiquettes de la répartition toujours à côté des barres, moyenne par jour dans la légende, 12 couleurs bien distinctes et **une couleur par plugin, la même dans les onglets Gains et Installations** ; un mois sans vente affiche un message au lieu de graphiques vides
- Panel **Statistiques**, onglet Installations : l'évolution montre l'écart depuis le début de la période choisie (**7 j**, **30 j**, **3 mois**, **12 mois**, **Tout**) des plugins dont le nombre a changé, 8 au plus (bouton **Tous** pour les autres), avec zoom à la souris, et un message quand rien n'a changé sur la période ; nombre d'installations et variation sur 7 / 30 jours à côté de chaque barre
- Panel **Statistiques** : onglets, flèches du mois et Actualiser utilisables au clavier ; partie financière masquée = plus aucune donnée financière envoyée au navigateur
- Panel **Statistiques** : chiffres clés répartis en lignes égales quelle que soit la largeur, nom du plugin n°1 affiché en entier
- **Panneau mobile** : respecte le réglage « Partie financière du panel » (soldes et gains masqués comme sur le panel desktop), montants au format français (8 684,85 €), gains de chaque plugin nommés (mois, année), tuile « Aujourd'hui » et nombre total de ventes, badges CI seulement quand une CI existe
- Modales **Gains et plugins**, **Santé** et **Market** : montants et nombres au format français (tri des colonnes conservé), dates au format JJ/MM/AAAA, mêmes libellés que le panel (En cours, Versé, Aujourd'hui, Total), « - » au lieu de 0 pour un plugin sans vente ou sans avis, boutons utilisables au clavier
- Modale **Market** : les boutons **Forcer MAJ** ne sont plus mis en avant avant un test ; ils se colorent seulement quand le test montre une branche non reprise par le Market. Aide de la fenêtre mise à jour (comparaison par date)
- Panel **Statistiques** : un seul choix du mois (le second restait vide), onglet sélectionné bien visible, graphiques à la bonne largeur en changeant d'onglet, onglet Installations de nouveau utilisable sans recharger la page après une mise à jour du plugin
- Modale **Mes boxs** : dates de création et de dernière synchronisation justes (elles étaient décalées d'une heure, deux l'été : une box synchronisée il y a 53 min apparaissait « il y a 1 min »), au format JJ/MM/AAAA HH:MM
- Modales **GitHub** et **Suivi GitHub** : un plugin jamais publié en stable affiche **pas de stable** au lieu d'un avertissement « branche non renseignée » ; un dépôt sans CI est en gris (**Aucune CI**) et non plus en vert
- Modale **GitHub** : dates au format JJ/MM/AAAA (heure du commit en infobulle), colonne **Développement** nommée comme les autres ; boutons des modales **GitHub**, **Suivi GitHub** et **Mes boxs** utilisables au clavier
- Réglage **Partie financière du panel** : s'applique aussi aux modales **Gains et plugins** et **Santé** (soldes, gains et versements masqués, plus envoyés au navigateur)
- Modale **Market**, test GitHub : un plugin jamais publié en stable affiche **pas de stable** au lieu de « branche non renseignée »

# 04/12/2026

- **Assistant IA** : avec le plugin **MCP Server**, un assistant IA peut consulter vos soldes, gains (par période, par jour ou par mois, par plugin), plugins et versements, l'état des services Jeedom, et relancer une actualisation. Aucun identifiant n'est transmis ; voir la section « Assistant IA » de la documentation
- **Identifiants protégés** : l'email, le mot de passe du Market et le jeton GitHub sont chiffrés avec une clé propre à la box, absente des sauvegardes Jeedom. Une sauvegarde ne permet plus de les lire, et ils ne sont plus réaffichés dans la page de configuration (laisser le champ vide pour conserver la valeur enregistrée). Après une restauration sur une autre box, un message demande de les ressaisir. Nouvelle section « Données et confidentialité » dans la documentation (serveurs contactés, limites)
- Configuration : boutons **Enregistrer et tester le compte**, **Enregistrer le jeton** et **Effacer** (le jeton)
- JeeMarket n'est plus proposé pour les installations **Docker**
- **Gains plus fiables** : si le Market ajoute ou déplace une colonne dans « Mes ventes », les montants restent justes. Si la page change trop pour être lue, les gains ne sont plus remis à zéro : ils restent inchangés, la modale Santé le signale, et la reconstitution d'historique refuse de s'exécuter au lieu d'écrire des zéros
- **Historique** : la reconstitution remplace aussi les relevés du début du premier mois, et l'ancien historique est conservé si elle échoue
- **Paiements** : plus de fausse alerte de paiement si l'historique des versements du Market devient illisible
- Une vente datée du lendemain (décalage d'heure avec le Market) n'est plus comptée dans les gains du mois et de l'année avant son jour
- **Liste des plugins** : si quelques fiches du Market ne répondent pas, ces plugins gardent leurs informations précédentes au lieu de disparaître pendant 6 heures, et la liste est relue à l'actualisation suivante ; la modale Santé affiche « réussi avec avertissement »
- **Promotion GitHub** : Jeedom vérifie lui-même que le commit à fusionner vient bien de la branche source, et que l'id du plugin a été tapé pour un passage en stable
- Une commande d'alerte ou d'annonce en erreur n'interrompt plus l'actualisation ; deux actualisations ne peuvent plus tourner en même temps même si Jeedom ne peut pas créer son fichier de contrôle (erreur affichée)
- Modale Santé : le bouton « Actualiser » n'est plus bloqué si le rechargement échoue ; les boutons Historique, Défaut config et Configuration avancée ont un libellé lisible par les lecteurs d'écran
- Correction : **« Dépôt GitHub non renseigné ou invalide dans la fiche du plugin »** affiché pour tous les plugins. Le Market ne renvoie plus le dépôt ni les branches GitHub dans le détail d'un plugin ; JeeMarket les lit désormais comme la page d'édition de la fiche. Le Market ne fournit plus le commit publié par branche : le test des branches indique donc seulement que la branche existe sur GitHub, avec son dernier commit
- **Paiements** : JeeMarket lit le nouvel historique **Mes versements** du Market. Un paiement est détecté dès qu'une ligne apparaît (montant, date et mode dans l'alerte), même si de nouvelles ventes ont déjà fait remonter le solde en cours (l'ancienne règle « solde repassé à 0 » ratait alors le paiement ; elle reste en repli si l'historique est absent). Le dernier versement s'affiche dans la modale « Gains et plugins » et dans le panel Statistiques
- **Écart bêta / stable** : JeeMarket reprend la colonne « Différence stable/bêta » de la vue « Statut de mes plugins » du Market. L'écart de la modale Market et du panneau mobile ne s'affiche que si le Market donne la stable différente de la bêta, et la mise à jour forcée de la stable est grisée quand elles sont identiques
- Un plugin sans dépôt GitHub dans sa fiche affiche « Aucun dépôt GitHub renseigné dans la fiche Market » (et « Dépôt GitHub invalide » seulement s'il est mal saisi)
- Correction d'affichage : les colonnes chiffrées des modales Santé, Gains et Market sont de nouveau alignées sous leur en-tête
- Correction d'affichage : les montants de « Répartition par plugin » du panel Statistiques sont lisibles en thème sombre
- **Sécurité** : la page de configuration du plugin est réservée aux administrateurs ; les messages d'erreur (GitHub, Market) sont affichés comme du texte ; la page Market sauvegardée en cas d'échec de lecture ne contient plus les scripts ni le jeton de session, est créée lisible par Jeedom seul et est effacée au premier rafraîchissement réussi ; les actions qui modifient quelque chose sont bloquées en mode démo
- **Fiabilité** : deux rafraîchissements ne peuvent plus tourner en même temps (cron horaire, annonce quotidienne, bouton « Actualiser ») : fini les alertes en double. Si le Market est indisponible à l'heure de l'annonce quotidienne, elle est retentée toutes les 5 minutes pendant la demi-heure qui suit au lieu d'être perdue
- Les montants du Market sont lus quel que soit leur format (virgule, espaces de milliers, symbole €) et le tableau « Mes ventes » est reconnu même si le Market y ajoute des attributs HTML
- Un compte sans aucune vente (plugins gratuits) ou sans plugin publié n'est plus signalé en erreur chaque heure : gains à zéro et statistiques affichées
- Les alertes de paiement et d'évolution du solde utilisent de vrais émojis (⛏️, ✔️) au lieu d'entités HTML que Telegram, SMS ou les annonces vocales affichaient telles quelles
- Le détail des plugins (versions, différence stable/bêta) est relu toutes les 6 heures au lieu de toutes les heures (le Market ne relit GitHub qu'une fois par jour) ; le bouton « Actualiser » le relit immédiatement
- Corrections d'interface : la recherche de la modale Market accepte les espaces ; « Tout tester » n'apparaît plus sans liste de plugins ; les flèches de mois du panel ne provoquent plus d'erreur avant le premier rafraîchissement ; une CI en échec ne masque plus les compteurs d'un dépôt de documentation ; la modale Santé ne coupe plus la mise à jour en direct de la page ; plus de « il y a NaN j » dans « Mes boxs » ; message d'erreur au lieu d'un chargement sans fin quand une modale ou le panneau mobile ne peut pas lire les données

# 03/12/2026

- Correction : une **panne passagère du Market** (erreur 502/503/504) n'est plus signalée comme un changement de structure de la page : le message indique « Market indisponible » (avertissement), sans sauvegarde de la page d'erreur, et la validation du compte ne conclut plus à tort à un compte non développeur

# 30/11/2026

- Correction : l'**annonce quotidienne** était répétée chaque minute pendant 30 minutes après l'heure choisie (régression du 29/11/2026)

# 29/11/2026

- Nouveau **panel Statistiques** (menu Accueil, à activer avec **Afficher le panneau desktop** sur la page du plugin) : pour le mois choisi, chiffres clés (gains et évolution, projection de fin de mois, ventes, moyenne par jour, meilleur jour, plugin n°1, soldes) et graphiques des gains par jour, par jour et par plugin, répartition par plugin et 12 derniers mois
- **Panneau mobile** : avec les fonctions GitHub, chaque plugin affiche son dernier état GitHub connu (badges CI par branche, commits à promouvoir, issues, PR, Dependabot, alertes), un bouton **GitHub** relit tous les dépôts (lecture seule) et un tri **GitHub à traiter** les classe par urgence
- Modale **Suivi GitHub** : nouvelle option **Dépôts de documentation** (configuration du plugin) pour suivre aussi les dépôts de vos docs (CI, issues, PR, Dependabot). Suggestion de la communauté
- Nouveau **panneau mobile** (application Jeedom, à activer avec **Afficher le panneau mobile** sur la page du plugin) : soldes, gains par période et, pour chaque plugin, gains du mois / de l'année et versions **bêta** / **stable** avec l'écart entre elles. Recherche et tri, lecture seule. Suggestion de la communauté
- Nouvelle option **Dépôts à 2 branches** (configuration du plugin, section GitHub) pour les dépôts qui n'ont que les branches bêta et stable (ex. `beta` et `master`) : les modales **GitHub** et **Suivi GitHub** masquent la colonne développement et ne proposent que la promotion bêta → stable. Suggestion de la communauté

# 16/11/2026

- Nouvelle modale **Suivi GitHub** (option GitHub, lecture seule) : pour chaque plugin, résultat de la **CI** sur les branches développement, bêta et stable (détail des jobs), **issues** et **PR** ouvertes, **PR Dependabot** et **alertes de sécurité**, avec liens vers GitHub, recherche et filtre « à traiter ». Suggestion de la communauté
- Modale **GitHub** : l'aperçu de promotion signale quand **aucun changelog** n'est modifié par les commits à promouvoir
- Nouvelle icône du plugin (panier du Market, sans symbole monétaire)

# 12/11/2026

- Bouton **Historique** sur l'équipement : reconstitue l'**historique mensuel des gains** depuis toutes les ventes du Market (gain du mois, gain de l'année, cumul via la commande **Gains cumulés**, et par plugin). Un point par mois ; ré-exécutable sans doublon. La purge d'historique est désactivée sur ces commandes pour garder les points anciens
- La commande de notification n'est plus dans la configuration du plugin : elle se choisit désormais sur l'équipement, avec **deux commandes distinctes** — une pour les **Alertes**, une pour l'**Annonce quotidienne**. L'ancienne commande globale est reprise automatiquement dans ces deux champs à la mise à jour
- Branches GitHub **non renseignées** dans la fiche Market : elles ne sont plus remplacées par `beta` / `stable` par défaut. Les modales **Market** et **GitHub** les affichent « non renseignée », le bouton **Forcer MAJ** de la branche est grisé et la promotion vers une branche non renseignée est refusée avec un message clair (cas d'un plugin sans dépôt ni branche, ou bêta seule)

# 06/11/2026

- Modale **Technique** renommée **Market** : champ **Recherche** (nom, identifiant ou id Market), dates **Bêta / Stable** affichées en entier avec l'heure (dernière version connue du Market, ex. `2026-11-02 01:29:12`), boutons **Stable** en vert
- Modale **Market** : bouton **Rafraîchir** (à côté de **Tout tester**) qui relit la liste enregistrée sans interroger le Market et efface les résultats de test
- Modale **Market** : sablier Jeedom affiché pendant les tests GitHub (**Tout tester** et test d'un plugin)

# 26/10/2026

- Modale **Technique** : le test GitHub utilise le **jeton GitHub de la configuration du plugin** (si les fonctions GitHub sont activées) pour tous les plugins, au lieu du jeton de chaque fiche Market (souvent expiré : « Jeton GitHub refusé »). Boutons **Stable** en bleu, et grisés quand aucune mise à jour n'est nécessaire

# 25/10/2026

- **Fonctions GitHub (option, désactivées par défaut)** : dans la configuration du plugin, jeton GitHub personnel (chiffré, bouton **Tester**) et nom de la branche de développement (`alpha` par défaut). Nouvelle modale **GitHub** (bouton affiché seulement si l'option est active) : état des branches développement → bêta → stable sur GitHub (une seule requête GraphQL par lot de 10 plugins : quelques secondes pour tout le compte), commits à promouvoir, état du Market, bouton **Actualiser depuis le Market**, et **promotion de branche à branche** (boutons **→ bêta** / **→ stable**) : aperçu des commits et alertes, puis fusion par un commit de merge sur GitHub ; le passage en stable demande de taper l'id du plugin. Les branches bêta et stable sont celles déclarées sur la fiche Market de chaque plugin. Organisation des branches conseillée dans la documentation
- Modale **Technique** : aide intégrée (**À quoi sert cette fenêtre ?**), colonne **Bêta avant Stable**, nouvelle icône (outils) ; elle ne fait aucune action sur GitHub
- Modale **Technique** : les boutons **Forcer MAJ** envoyaient une branche vide (refusée) : corrigé
- **Compte Market dans la configuration du plugin** : l'email et le mot de passe ne sont plus portés par l'équipement ; bouton **Valider le compte** (ou simple enregistrement de la configuration)
- L'équipement n'est créé **que si l'identification Market réussit et que le compte est un compte développeur** (un simple utilisateur est refusé, avec message) ; **un seul équipement** : le bouton **Ajouter** et **Dupliquer** disparaissent et un second équipement est refusé
- À la mise à jour, les identifiants des équipements existants sont repris automatiquement dans la configuration du plugin (chiffrés par le core) puis retirés de l'équipement

# 24/10/2026 (7)

- Nouvelle modale **Technique** (bouton de la page du plugin et de la barre de l'équipement) : plugin privé ou public, branches stable/bêta et écart, **test GitHub** (jeton, dépôt, branches, commit GitHub comparé à celui du Market ; le jeton n'est ni affiché, ni stocké, ni loggé) et **Forcer MAJ** (déplacé depuis « Gains et plugins »)
- La modale **Gains et plugins** ne garde que les gains et les statistiques des plugins

# 24/10/2026 (6)

- Nouveau logo du plugin (309x309 px, fond transparent)

# 24/10/2026 (5)

- Nouveau : **Forcer MAJ** (modale « Technique ») : relecture GitHub côté Market d'un plugin et d'une branche (stable ou bêta) à la fois, sans attendre le scan quotidien du Market ; **usage exceptionnel** (urgence) : le Market propose alors la mise à jour aux utilisateurs, sans changelog ; confirmation obligatoire, action tracée en `warning` dans le log ; les détails des plugins sont relus ensuite

# 24/10/2026 (4)

- Nouvelle **annonce quotidienne** (équipement) : à l'heure choisie, le plugin relit le Market puis envoie sur une commande message (par exemple « Speak » d'Alexa) les gains du jour et le solde ; texte personnalisable par balises, option « titre » de la commande (ex. volume d'Alexa), bouton « Tester l'annonce »
- L'onglet « Gains et plugins » devient la modale **Gains et plugins** (bouton de la page du plugin et de la barre de l'équipement, tableau triable par colonne avec recherche, colonne « Écart (j) » triable : jours de retard de la stable sur la bêta, en orange) : la page du plugin n'effectue plus aucune lecture de données
- Nouvelle modale **Mes boxs** : boxs enregistrées sur le compte Market (URL, IP, version, dernière synchronisation), service pack et état des services (accès à distance, assistants vocaux, monitoring, sauvegardes cloud, SMS), et état public des services Jeedom (status.jeedom.com)
- Nouvelle option **Plugins exclus des gains** (équipement) : les ventes de plugins repris d'un autre développeur sont ignorées dans les gains par période et par plugin

# 24/10/2026 (3)

- Rafraîchissement automatique **toutes les heures** (au lieu de toutes les 5 minutes) : moins de charge sur le Market
- Sécurité : les fichiers PHP de `plugin_info/`, `core/class/` et `core/php/` ne sont plus accessibles en direct
- Installation du widget iso renforcée : archive vérifiée, seuls les fichiers de rendu sont copiés, nettoyage systématique
- Un équipement en erreur n'empêche plus le rafraîchissement des autres ; nettoyage des caches à la suppression d'un équipement

# 24/10/2026 (2)

- Commandes : widgets **iso** par défaut et bouton « Défaut config »
- Tableau des commandes compact avec mode édition (comme f2ban)
- Nouvelles modales **Santé** et **Liens**, boutons Assistance et Informations brutes
- Email et mot de passe Market stockés **chiffrés** (reprise automatique des anciens), affichage du mot de passe et bouton « Tester la connexion »

# 24/10/2026

- Nouvelle lecture des soldes, compatible avec la page actuelle du Market
- Gains du jour, des 7 derniers jours, du mois et de l'année, au total et par plugin
- Liste des plugins avec dates des versions, installations, achats, téléchargements et note (nouvel onglet)
- Erreurs explicites dans le log (connexion refusée, page du Market modifiée)

# 15/02/2021

- Création du plugin
