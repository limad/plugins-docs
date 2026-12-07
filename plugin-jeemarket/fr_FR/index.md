---
layout: default
title: Documentation JeeMarket
lang: fr_FR
pluginId: jeemarket
---

# JeeMarket

#### 1 - Description
JeeMarket se connecte à votre compte **développeur** du Market Jeedom et remonte dans Jeedom :
 - le **solde** (versé / en cours) ;
 - vos **gains** (part développeur) du jour, des 7 derniers jours, du mois et de l'année, au total et **par plugin** ;
 - la liste de vos plugins avec les **dates des versions bêta et stable**, le nombre d'installations, d'achats et de téléchargements, et la note ;
 - des **alertes** lorsque le solde évolue ou lorsqu'un paiement Jeedom est détecté.

Le Market n'ayant pas d'API publique pour ces données, le plugin lit les pages du Market avec votre compte (comme votre navigateur). Si le Market modifie ses pages, le plugin signale l'erreur dans son log.

#### 2 - Configuration du plugin
Installer et activer le plugin. Le compte Market et, en option, GitHub se configurent ici ; les commandes de notification se choisissent sur l'équipement (sections *Alertes* et *Annonce quotidienne*).

#### 3 - Équipements
Dans la **configuration du plugin**, renseigner l'**email** et le **mot de passe** du Market puis cliquer sur **Enregistrer et tester le compte** (l'œil affiche le mot de passe saisi). Les deux sont enregistrés **chiffrés pour cette box** (voir *Données et confidentialité*) ; le mot de passe n'est plus jamais réaffiché : laissez le champ vide pour conserver celui enregistré. Le plugin se connecte au Market et vérifie qu'il s'agit bien d'un **compte développeur** (un simple utilisateur est refusé) : seulement dans ce cas, deux équipements sont créés (pas de bouton Ajouter ni Dupliquer) :

 - **JeeMarket Finances** : soldes, versements, gains par période et par plugin, alertes et annonce quotidienne ;
 - **JeeMarket Technique** : fiches de vos plugins sur le Market, nombre d'installations par plugin, branches, GitHub et boxs.

Chacun interroge le Market de son côté : si vous ne publiez que des **plugins gratuits**, désactivez simplement l'équipement **Finances**, l'équipement Technique continue seul (les gains disparaissent alors des modales, du panel et du panneau mobile). À la mise à jour du plugin, l'équipement existant devient l'équipement Finances (commandes, historiques et réglages inchangés) et l'équipement Technique est créé dans le même objet ; les commandes d'installations y sont déplacées avec leur historique. Les comptes avec **code à 2 facteurs** ne sont pas gérés. À la mise à jour, les identifiants des anciens équipements sont repris dans la configuration du plugin.

Cases d'alerte (équipement Finances) :
 - être alerté lorsque le solde non payé évolue ;
 - être alerté lorsque le paiement est détecté : nouvelle ligne dans l'historique **Mes versements** du Market, avec le montant, la date et le mode de versement (sans cet historique, quand le solde non payé repasse à 0).

Choisir la **commande** (type message) qui enverra ces alertes ; vide = aucune alerte envoyée.

#### 4 - Commandes
| Équipement | Commande | Contenu |
|---|---|---|
| Finances | Solde total | Montant déjà versé |
| Finances | Solde non payé | Montant en cours (non encore reversé) |
| Finances | Gain du jour / 7 derniers jours / du mois / de l'année | Somme de la part développeur des ventes de la période |
| Finances | Gains cumulés | Somme de la part développeur de toutes les ventes (total gagné) |
| Finances | Gain mois - *plugin* / Gain année - *plugin* | Mêmes gains pour chaque plugin vendu dans l'année |
| Technique | Installations - *plugin* | Nombre d'installations de chaque plugin publié (historisé) |
| Les deux | Rafraichir | Lance une actualisation immédiate de l'équipement |

Les commandes utilisent les widgets **iso** (installés avec le plugin). Le bouton **Défaut config** de l'équipement recrée les commandes de base manquantes et réapplique ces widgets, sans écraser un autre widget choisi. Le **mode édition** (icône crayon) du tableau des commandes permet d'ajuster nom, unité, min/max, visibilité et historisation.

Les gains sont historisés. Le rafraîchissement automatique a lieu toutes les heures pour l'équipement Finances et toutes les 6 heures pour l'équipement Technique (détail des plugins) ; le bouton « Actualiser » force une mise à jour immédiate.

Le bouton **Historique** de la barre de l'équipement Finances reconstitue l'**historique mensuel des gains** à partir de **toutes les ventes du Market** : un point par mois pour le gain du mois, le gain de l'année (remis à zéro chaque janvier), le cumul total (commande **Gains cumulés**) et, pour les plugins dont la commande par plugin existe déjà (vendus dans l'année), le gain du mois et de l'année. Les points déjà présents sur la période (depuis le 1er du premier mois) sont remplacés en une seule opération : ré-exécutable sans doublon, et l'ancien historique est conservé si l'opération échoue. Si le tableau « Mes ventes » du Market est introuvable ou illisible, rien n'est modifié. La purge d'historique est désactivée sur ces commandes pour que les points anciens ne soient pas effacés par le nettoyage de Jeedom.

#### 5 - Modale « Gains et plugins »
Bouton **Gains et plugins** de la page du plugin (ou icône € de la barre de l'équipement). Affiche les gains par période, le **dernier versement** reçu (montant, date, mode, nombre et total des versements), puis un tableau de vos plugins (installations, achats, téléchargements, note, gains du mois, de l'année et total). Les données viennent du cache ; le bouton **Actualiser depuis le Market** force une mise à jour complète. L'option **Plugins exclus des gains** (page de l'équipement) écarte les ventes de plugins repris d'un autre développeur.

#### 5 bis - Modale « Market »
Bouton **Market** de la page du plugin (ou icône outils de la barre de l'équipement). Diagnostic côté Market, **sans aucune action sur GitHub**. Pour chaque plugin : badge **privé** (obtenu uniquement sur invitation/clé du développeur) ou **public**, date des versions **bêta** et **stable** connues du Market, et **écart** en jours entre elles (en orange si une branche est en retard), affiché seulement quand le Market indique une **stable différente de la bêta** (sa vue « Statut de mes plugins »). Les boutons de mise à jour forcée restent gris tant qu'aucun test n'a été fait, et ne se colorent (orange pour la bêta, vert pour la stable) que si le test montre une branche non reprise par le Market. Une **release en cours** sur le Market apparaît en badge à côté du nom. Le lien **À quoi sert cette fenêtre ?** en haut de la modale rappelle le rôle de chaque colonne et de chaque bouton.
- **Test GitHub** (bouton fiole, ou **Tout tester**) : vérifie le jeton GitHub (celui des fonctions GitHub de la configuration du plugin ; le Market ne transmet plus le jeton de la fiche, un dépôt privé demande donc ce jeton), l'accès au dépôt et l'existence des branches, et compare le dernier commit GitHub de chaque branche à la date à laquelle le Market l'a reprise : **GitHub repris** si le commit est antérieur, **non repris** (en orange) s'il est plus récent, ce qui signale une promotion que le Market n'a pas encore récupérée. Le survol du badge affiche les deux dates. Le Market ne fournit plus le commit qu'il a publié : la comparaison se fait sur les dates, et un commit fait avant un passage du Market mais poussé après serait compté à tort comme repris. Permet d'écarter un jeton expiré, un dépôt inaccessible ou une branche inexistante. Une branche laissée vide sur la fiche Market est signalée **non renseignée** (le Market ne publie pas cette version). Aucun jeton n'est affiché, stocké ni loggé.
- **Forcer MAJ** (boutons Bêta / Stable, **usage exceptionnel**) : demande au Market de relire GitHub immédiatement, sans attendre son scan quotidien. Les utilisateurs du plugin voient alors la mise à jour tout de suite, sans changelog : à réserver aux urgences. Un plugin et une branche à la fois, confirmation obligatoire, action tracée en `warning` dans le log.

#### 5 bis (suite) - Modale « GitHub » : branches et promotions (option)
Fonction **désactivée par défaut**. Une fois activée, le bouton **GitHub** apparaît sur la page du plugin (et dans la barre de l'équipement). Sa modale permet de suivre et de promouvoir vos plugins **de branche à branche**, sans ouvrir GitHub ni un terminal.

**Organisation des branches conseillée** (une branche par niveau de maturité, chacune alimentant la suivante) :

| Branche | Rôle | Lue par le Market |
|---|---|---|
| `alpha` | Développement : chaque modification y est poussée et testée sur votre box | Non |
| `beta` | Version bêta, proposée aux utilisateurs bêta-testeurs | Oui (branche bêta de la fiche) |
| `stable` | Version stable, proposée à tous les utilisateurs | Oui (branche stable de la fiche) |

Le code ne circule que dans un sens, **alpha → bêta → stable**, une étape à la fois, par **commit de merge** (jamais de rebase ni de push direct sur bêta ou stable). Un correctif urgent fait directement sur bêta ou stable doit ensuite être reporté sur alpha, sinon l'aperçu le signale à la promotion suivante.

Vos branches peuvent porter **d'autres noms** (`dev`, `develop`, `master`, `main`…) :
- les branches **bêta et stable** sont celles déclarées sur la **fiche Market** de chaque plugin (onglet GitHub de la fiche) : le plugin les lit automatiquement, plugin par plugin ; une branche laissée vide sur la fiche apparaît **non renseignée** et aucune promotion n'est possible vers elle ; un plugin jamais publié en stable affiche simplement **pas de stable**, sans avertissement ;
- la branche de **développement**, que le Market ne connaît pas, se règle une fois pour toutes dans la configuration du plugin (`alpha` par défaut). Si elle n'existe pas dans un dépôt, seule la promotion bêta → stable est utilisable pour ce plugin.

**Dépôts à 2 branches** (option de la configuration du plugin) : si vos dépôts n'ont que les branches bêta et stable de la fiche Market (par exemple `beta` et `master`), sans branche de développement, cochez **Dépôts à 2 branches**. Les modales **GitHub** et **Suivi GitHub** n'affichent alors plus la colonne développement, et la seule promotion proposée est **bêta → stable**.

**Mise en place** :
1. Sur GitHub : *Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token*. Choisir le propriétaire des dépôts, une date d'expiration, *Only select repositories* (vos dépôts de plugins) et la permission **Contents : Read and write** (Metadata en lecture est ajouté d'office). **Ne pas donner la permission Workflows** : GitHub refusera alors toute fusion qui modifierait `.github/workflows/`, ce qui protège vos branches bêta et stable des fichiers de CI.
2. Dans la configuration du plugin, section **GitHub** : cocher **Activer les fonctions GitHub**, coller le jeton, cliquer sur **Tester le jeton** puis sur **Enregistrer le jeton** (**Effacer** le supprime). Le jeton est stocké **chiffré pour cette box**, n'est jamais réaffiché et n'apparaît jamais dans les logs. C'est **votre** jeton, distinct de celui de la fiche Market (qui ne sert au Market qu'à lire vos dépôts et n'est jamais réutilisé pour écrire).

**Utilisation** : à l'ouverture, la modale **GitHub** analyse chaque plugin avec votre jeton (bouton **Analyser** pour recommencer). Colonnes : branche de développement, **bêta** et **stable** (dernier commit sur GitHub), et pour chaque branche le nombre de **commits à promouvoir** vers la suivante (**à jour** s'il n'y a rien à promouvoir). Le lien **À quoi sert cette fenêtre ?** rappelle le rôle de chaque élément.

Chaque plugin a deux boutons **→ bêta** et **→ stable** (au nom de vos branches), actifs seulement s'il y a des commits à promouvoir et un droit d'écriture. Un clic affiche d'abord un **aperçu** : nombre de commits et de fichiers, liste des commits, lien de comparaison GitHub et alertes (droit d'écriture manquant, branche protégée, commits présents sur la cible mais absents de la source, fichiers de workflow modifiés, **aucun changelog** modifié par les commits à promouvoir). Après confirmation, le plugin fusionne **exactement le commit affiché** dans la branche cible, après avoir vérifié qu'il appartient toujours à la branche source. Le passage en **stable** demande en plus de taper l'id du plugin (contrôlé aussi par Jeedom, pas seulement par la fenêtre).

En cas de **conflit**, rien n'est modifié : fusionnez en local (`git merge`), résolvez le conflit et poussez. Le Market reprend la nouvelle version à son scan quotidien ; le bouton **Forcer MAJ** reste réservé aux urgences. Chaque promotion est tracée en `warning` dans le log `jeemarket`.

#### 5 bis (fin) - Modale « Suivi GitHub » (option)
Bouton **Suivi GitHub** de la page du plugin (ou icône presse-papiers coché de la barre de l'équipement), affiché seulement si les fonctions GitHub sont activées. Vue d'ensemble de tous vos dépôts, **en lecture seule** (rien n'est modifié sur GitHub), avec votre jeton : une requête GraphQL par lot de 10 plugins, analyse lancée à l'ouverture (bouton **Analyser** pour recommencer).

- **CI** des branches développement, bêta et stable : résultat des actions GitHub (et statuts externes) sur le dernier commit de chaque branche (**OK**, **échec**, **en cours**, **aucune CI**) avec le nombre de jobs réussis ; un clic sur le badge déplie la liste des jobs avec un lien vers chacun ;
- **Issues** et **PR** ouvertes (hors Dependabot), **Dependabot** : PR ouvertes par Dependabot / alertes de sécurité ouvertes ; chaque compteur ouvre la page GitHub correspondante ;
- **Dépôts de documentation** (option) : les dépôts GitHub de vos documentations, déclarés dans la configuration du plugin (champ **Dépôts de documentation**, `owner/depot` séparés par une virgule, 10 au plus), apparaissent en tête de la modale avec la CI de leur branche par défaut, leurs issues, PR et Dependabot. C'est souvent là que les utilisateurs signalent un problème ;
- champ **Rechercher** et case **Seulement les plugins à traiter** (CI en échec ou en cours, issue, PR, alerte, dépôt inaccessible).

Permissions du jeton (lecture) selon les informations voulues : **Commit statuses** et **Actions** (CI), **Issues**, **Pull requests**, **Dependabot alerts**. Une information refusée par le jeton s'affiche **n/d** sans bloquer les autres.

#### 5 ter - Modale « Mes boxs »
Boxs enregistrées sur votre compte Market (URL, IP, matériel, version, création et dernière synchronisation, à l'heure du Market, c'est-à-dire de Paris), service pack et état des services, et état public des services Jeedom (status.jeedom.com).

#### 5 quater - Annonce quotidienne
Sur la page de l'équipement, section **Annonce quotidienne** : cochez *Activer*, choisissez l'**heure**, la **commande** message qui lira ou enverra l'annonce (par exemple la commande « Speak » d'une enceinte Alexa ; vide = aucune annonce envoyée) le champ **titre** (son nom est lu sur la commande : « Volume » pour « Faire parler Alexa » ; vide = rien n'est transmis avec une commande dédiée) et, si besoin, le **texte**. Balises : `#gain_jour#`, `#gain_7j#`, `#gain_mois#`, `#gain_annee#`, `#solde_np#`, `#solde_total#`, `#name#` (montants en euros, virgule décimale). Texte par défaut : « Gains du jour : #gain_jour# euros. Solde en cours : #solde_np# euros. »

Chaque jour, à l'heure choisie (tolérance de 30 minutes si Jeedom était occupé), le plugin interroge d'abord le Market pour avoir des chiffres à jour, puis envoie l'annonce une seule fois. Si l'interrogation échoue, elle est retentée toutes les 5 minutes jusqu'à la fin de cette demi-heure ; au-delà, l'annonce du jour est abandonnée (voir le log `jeemarket`). Le bouton **Tester l'annonce** l'envoie immédiatement avec les valeurs déjà en mémoire, à partir de la configuration enregistrée.

#### 5 quinquies - Panneau mobile
Vue compacte pour téléphone, dans l'application mobile Jeedom (menu des panneaux de plugins). À activer dans la page du plugin : **Afficher le panneau mobile**. En lecture seule, depuis le cache (aucune requête au Market à l'ouverture) :
- soldes **En cours** et **Versé**, gains d'**aujourd'hui** (journée en cours), des **7 jours**, du **mois**, de l'**année**, **total**, et nombre total de **ventes** ;
- une carte par plugin : gains du **mois** et de l'**année** (si le plugin a des ventes), date des versions **bêta** et **stable** connues du Market, et écart entre elles (**bêta +N j** quand la stable est en retard, **stable ≠ bêta** quand le Market les donne différentes sans retard de date, **stable à jour** sinon) ;
- si les fonctions GitHub sont activées : dernier état GitHub connu de chaque plugin, à savoir badges **CI** par branche (réussie, en échec, en cours, branche absente ; aucun badge sans CI), commits **à promouvoir** (→ bêta, → stable), issues, PR, Dependabot et alertes de sécurité. Cet état est mis à jour par le bouton **GitHub** du panneau (lecture seule) et à chaque analyse des modales **GitHub** et **Suivi GitHub** ;
- recherche et tri (nom, gains du mois, dernière bêta, écart bêta / stable, **GitHub à traiter**) ; le bouton **Market** relit le Market comme la modale « Gains et plugins ».

Les soldes et les gains suivent le même réglage que le panel desktop (**Partie financière du panel** de l'équipement Finances) : masqués, ils ne sont pas envoyés au téléphone.

Les promotions GitHub et le **Forcer MAJ** du Market restent réservés à l'interface desktop.

#### 5 sexies - Panel « Statistiques » (desktop)
Page de synthèse des ventes, dans le menu **Accueil** de Jeedom. À activer dans la page du plugin : **Afficher le panneau desktop**. En lecture seule, depuis le cache rempli par le rafraîchissement horaire (aucune requête au Market à l'ouverture) ; le bouton **Actualiser** relit le Market tout de suite et le panel se met aussi à jour seul quand le rafraîchissement horaire change les gains ou les soldes.
- choix du **mois** (liste ou flèches, 12 mois d'historique plus le mois en cours) ;
- **chiffres clés** : gains du mois et évolution par rapport au mois précédent complet (pour le mois en cours : jours terminés comparés aux mêmes jours du mois précédent, la journée en cours étant incomplète), **projection** de fin de mois (gains du mois plus la moyenne des jours terminés sur les jours restants), nombre de **ventes** et gain moyen par vente, **moyenne par jour** (jours terminés) et jours avec ventes, **meilleur jour** (ex æquo signalés), **plugin n°1** et sa part, solde **en cours** / **versé** et dernier versement **reçu** ;
- **Gains par jour** : colonnes par jour, moyenne par jour (dans la légende), cumul du mois et cumul du mois précédent pour comparer ;
- **Gains par jour et par plugin** : colonnes empilées (les 6 premiers plugins du mois, les autres regroupés) ;
- **Répartition par plugin** du mois (montant et part) ;
- **Mois en cours et 12 précédents** : gains et nombre de ventes par mois ; un clic sur un mois l'affiche ;
- un mois sans vente affiche un simple message à la place des graphiques du mois ;
- onglet **Installations** : nombre d'installations actuel de chaque plugin avec sa variation sur 7 et 30 jours (dès que l'historique remonte assez loin), et son évolution : écart depuis le début de la période choisie (**7 j**, **30 j** par défaut, **3 mois**, **12 mois** ou **Tout**), pour les plugins dont le nombre a changé (8 au plus, bouton **Tous** pour les autres) ; glisser sur le graphique zoome sur une plage, **Annuler le zoom** revient à la période. Quand rien n'a changé sur la période, un message indique depuis quand l'historique existe.

Chaque plugin garde la même couleur dans tous les graphiques des deux onglets. Les axes suivent le thème clair ou sombre de Jeedom, et les boutons (onglets, mois, Actualiser) s'utilisent au clavier.

L'onglet des gains est masqué si l'équipement **Finances** est désactivé, ou si aucun plugin publié n'est payant (réglage **Partie financière du panel** de l'équipement Finances pour forcer l'affichage ou le masquage). Masquée, la partie financière n'est plus du tout envoyée au navigateur. Le même réglage masque les soldes et les gains des modales **Gains et plugins** et **Santé**.

Les montants sont la part développeur (« Solde dû ») et excluent les **plugins exclus des gains** de l'équipement.

#### 5 septies - Données et confidentialité
- **Identifiants** (email et mot de passe du Market, jeton GitHub) : chiffrés avec une **clé propre à cette box**, créée dans `/var/lib/jeemarket/` (lisible par Jeedom seul) et **absente des sauvegardes Jeedom**, puis chiffrés une seconde fois par Jeedom. Une sauvegarde volée ou envoyée au support ne permet donc pas de les lire. Ils ne sont jamais réaffichés dans la page de configuration ni écrits dans les logs.
- **Après une restauration sur une autre box** (ou une réinstallation du système), les identifiants ne peuvent plus être lus : le plugin s'arrête d'interroger le Market, un message s'affiche dans le centre de messages et la modale Santé l'indique. Ressaisissez-les dans la configuration du plugin. Une restauration sur la même box ne demande rien.
- **Serveurs contactés** par le plugin, et seulement eux : `market.jeedom.com` (votre compte développeur), `status.jeedom.com` et le tableau de bord Jeedom qu'il affiche (un sous-domaine de `jeedom.com`, statut public des services), `api.github.com` (fonctions GitHub, si activées) et `raw.githubusercontent.com` (pack de widgets, à l'installation et aux mises à jour). Aucune donnée n'est envoyée ailleurs, ni à l'auteur du plugin. Si vous utilisez le plugin **MCP Server**, les données que l'assistant IA demande (gains, plugins, versements) sont transmises au service d'IA que vous y avez connecté.
- **Limites** : la protection ne vaut pas contre un programme malveillant installé sur la box elle-même, ni pour une copie complète du disque ou de la carte SD. Les données affichées (gains, versements, liste de vos boxs) restent dans la sauvegarde Jeedom.

#### 5 octies - Assistant IA (plugin MCP Server)
Si le plugin **MCP Server** (`mcp_jeedom`) est installé et actif, JeeMarket lui fournit automatiquement des outils, sans configuration : un assistant IA connecté à Jeedom peut alors répondre à « combien ai-je gagné ce mois-ci ? », « quel plugin rapporte le plus cette année ? » ou « quand a eu lieu le dernier versement ? ».
- `ext__jeemarket__get_summary` : soldes en cours et versé, gains du jour, des 7 derniers jours, du mois, de l'année et au total, dernier versement, résultat du dernier rafraîchissement ;
- `ext__jeemarket__get_plugins` : vos plugins (gains, prix, installations, acheteurs, note, dates des versions bêta et stable, écart bêta / stable), tous ou un seul ;
- `ext__jeemarket__get_gains_history` : gains et ventes par jour ou par mois sur 12 mois au plus, au total ou pour un plugin ;
- `ext__jeemarket__get_payouts` : versements reçus (date, mode, montant) ;
- `ext__jeemarket__get_service_status` : état public des services Jeedom ;
- `ext__jeemarket__refresh` : relit le Market tout de suite (refusé si MCP Server est en lecture seule).

Les outils de lecture utilisent les données déjà en cache (aucune requête au Market). Aucun identifiant ni jeton n'est transmis, et les actions GitHub (promotions, Forcer MAJ) ne sont pas proposées à l'assistant.

#### 6 - Santé et liens
Sur la page du plugin : **Santé** affiche pour chaque équipement les contrôles (activation, identifiants, dernier refresh réussi, réussi avec avertissement (liste des plugins incomplète, tableau des ventes illisible) ou en échec, fraîcheur des données ; Finances : alertes et commande d'alerte), puis les soldes, gains en direct et gains par plugin (Finances) ou les installations par plugin (Technique), avec un bouton d'actualisation de l'équipement. **Liens** regroupe l'espace développeur du Market, la liste de vos plugins, la documentation, le changelog et la Community. **Assistance** ouvre une demande d'aide pré-remplie sur le forum.
