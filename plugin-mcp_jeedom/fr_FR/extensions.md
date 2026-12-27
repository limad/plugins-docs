---
layout: default
title: Guide développeur — Extensions MCP
lang: fr_FR
pluginId: mcp_jeedom
---

# Guide développeur — exposer les outils MCP d'un plugin Jeedom

Un plugin Jeedom peut fournir ses propres outils au serveur MCP de `mcp_jeedom`, sans toucher à `mcp_jeedom`.
Exemple complet : le plugin `alexaapiv2`, qui expose des outils de lecture (`list_devices`, `get_routines`…) et d'écriture (`speak`, `announce`…).

Retour à la [documentation du plugin](index.md#extensions-mcp-de-plugins-tiers).

---

## 1. Principe

Deux fichiers dans le plugin :

```
plugins/<plugin>/plugin_info/mcp_extension/mcp_tools.json    ← définitions des outils
plugins/<plugin>/plugin_info/mcp_extension/McpExtension.php  ← code (classe McpExtension)
```

- Chaque outil apparaît sous le nom **`ext__<plugin>__<outil>`**, description préfixée par `[<plugin>]`.
- Seuls les plugins **actifs** sont lus (`plugin::listPlugin(true)`). Aucun redémarrage du daemon n'est nécessaire.
- Prise en compte d'un ajout ou d'une modification : **5 min** au plus (cache des extensions ; 30 s si aucun outil n'avait été trouvé). Un outil appelé mais absent du cache provoque une relecture immédiate.

Chaîne d'appel : client MCP → daemon Python (contrôle du rôle, `mcp_tools_ext.py`) → requête HTTP vers `core/api/McpJeedomHelper.php` (clé API, contrôle de la lecture seule) → `McpJeedomHelper::callExtensionTool()` → `require_once McpExtension.php` → `McpExtension::callTool($outil, $args)`.

---

## 2. `mcp_tools.json`

Une **liste** d'outils :

```json
[
  {
    "name": "get_status",
    "description": "État des équipements MonPlugin : actif, état courant.",
    "readOnlyHint": true,
    "inputSchema": {
      "type": "object",
      "properties": {
        "id": { "type": "integer", "description": "Id de l'équipement ; omis = tous" }
      }
    }
  },
  {
    "name": "set_mode",
    "description": "Change le mode de l'équipement MonPlugin.",
    "readOnlyHint": false,
    "destructiveHint": false,
    "inputSchema": {
      "type": "object",
      "properties": {
        "mode": { "type": "string", "enum": ["eco", "confort", "off"] }
      },
      "required": ["mode"]
    }
  }
]
```

| Champ | Requis | Règle (vérifiée par le daemon) |
|---|---|---|
| `name` | oui | `[A-Za-z0-9_-]`, **sans `__`**, 64 caractères max. Sinon l'outil est ignoré. |
| `description` | conseillé | Chaîne non vide ; sinon remplacée par « Outil X du plugin Y. » |
| `inputSchema` | conseillé | Objet JSON Schema, `type` forcé à `object`. `properties` doit être un objet (`{}`, pas `[]`) ; `required` une liste de chaînes, sinon retiré. |
| `readOnlyHint` | conseillé | **Booléen `true`** pour un outil de lecture. Toute autre valeur (absente, `"true"` en chaîne, `1`) = **écriture**. |
| `destructiveHint` | non | `true` = action irréversible (indication pour le client). |

- **Nom complet ≤ 64 caractères** : `ext__` + id du plugin + `__` + nom. Plusieurs clients IA refusent les noms d'outils plus longs ; le daemon ne contrôle que les deux parties séparément.
- `openWorldHint` est toujours envoyé à `false`.
- **Descriptions courtes** : `tools/list` est transmis à chaque session et payé en jetons par chaque client. Une à deux phrases : ce que fait l'outil et quand l'utiliser. Ne pas répéter le nom du plugin (préfixe automatique). Une `description` par propriété utile, avec ses bornes et sa valeur par défaut.
- Un nom en double dans le même plugin : seul le premier est gardé.

---

## 3. Droits : ce que `readOnlyHint` décide

| | Outil de lecture (`readOnlyHint: true`) | Outil d'écriture (tout le reste) |
|---|---|---|
| Rôles autorisés | **Tous**, y compris « Utilisateur limité » (`readonly`) | Administrateur et superadmin seulement |
| Mode lecture seule de `mcp_jeedom` | Autorisé | Refusé (daemon **et** PHP) |
| Liste blanche des équipements | Non appliquée | Non appliquée |

Conséquences :
- Un outil de lecture est accessible à **tout token**, et la liste blanche ne le filtre pas : il ne doit renvoyer que ce que n'importe quel utilisateur MCP peut voir.
- Il n'y a **pas de session utilisateur Jeedom** pendant l'appel (requête authentifiée par la clé API) : `user::isAdmin()`, `isConnect()` ou `$_SESSION` ne disent rien sur l'appelant. Les droits passent par `readOnlyHint`, pas par le code.
- Inutile de relire `config::byKey('read_only', 'mcp_jeedom')` : un outil d'écriture n'est jamais exécuté en lecture seule.
- Un outil qui regroupe des sous-actions par un paramètre `action` n'a qu'un seul `readOnlyHint` : s'il mélange lecture et écriture, il doit être déclaré en écriture et devient réservé à l'administrateur. **Séparer les outils de lecture et d'écriture.**

---

## 4. `McpExtension.php`

```php
<?php
// plugins/monplugin/plugin_info/mcp_extension/McpExtension.php
class McpExtension {

   public static function callTool(string $tool, array $args) {
      try {
         switch ($tool) {
            case 'get_status':
               return self::getStatus(isset($args['id']) && is_numeric($args['id']) ? (int) $args['id'] : 0);
            case 'set_mode':
               return self::setMode(is_string($args['mode'] ?? null) ? $args['mode'] : '');
            default:
               return "[ERROR] Outil inconnu : '" . $tool . "'";
         }
      } catch (\Throwable $e) {
         return '[ERROR] ' . $e->getMessage();
      }
   }

   private static function getStatus(int $id): array {
      $list = array();
      foreach (eqLogic::byType('monplugin') as $eq) {
         if ($id > 0 && (int) $eq->getId() !== $id) {
            continue;
         }
         $cmd = $eq->getCmd('info', 'etat');
         $list[] = array(
            'id' => (int) $eq->getId(),
            'nom' => $eq->getName(),
            'actif' => (bool) $eq->getIsEnable(),
            'etat' => is_object($cmd) ? $cmd->execCmd() : null,
         );
      }
      return $list;
   }

   private static function setMode(string $mode): string {
      if (!in_array($mode, array('eco', 'confort', 'off'), true)) {
         return "[ERROR] Mode invalide : 'eco', 'confort' ou 'off'.";
      }
      $eqs = eqLogic::byType('monplugin');
      $cmd = count($eqs) ? $eqs[0]->getCmd('action', 'mode_' . $mode) : null;
      if (!is_object($cmd)) {
         return '[ERROR] Commande de mode introuvable.';
      }
      $cmd->execCmd();
      return 'Mode ' . $mode . ' appliqué.';
   }
}
```

### Contrat

- Classe **`McpExtension`**, sans namespace, méthode publique statique **`callTool(string $tool, array $args)`**. Le type de retour `: mixed` est facultatif (PHP ≥ 8.0 ; le core Jeedom accepte encore PHP 7.4).
- Le core Jeedom est chargé et les classes du plugin sont disponibles par l'autoload (`eqLogic::byType('monplugin')`, `monplugin::maMethode()`).
- **Retour** : chaîne, ou tableau (envoyé en JSON). Pas d'image.
- **Erreur** : chaîne commençant par `[ERROR] ` → le client reçoit `isError: true`. Une exception non attrapée devient aussi une erreur, mais avec un message générique préfixé : mieux vaut l'attraper et renvoyer un message utile.
- **Pièges** :
  - une chaîne de **succès** qui commence par `Erreur`, `Error` ou `❌` est traitée comme une erreur ; une chaîne vide aussi ;
  - tout `echo` / `print` / avertissement PHP affiché casse la réponse JSON du helper ;
  - chaque plugin déclare une classe nommée `McpExtension` : ne jamais inclure le fichier d'un autre plugin, et garder les fonctions utilitaires en méthodes privées de la classe (pas de fonction ni de classe globale).
- **Arguments** : entrée non fiable. Vérifier le type de chaque valeur (`is_string`, `is_numeric`), borner les nombres, valider les énumérations. `$args` vaut `[]` si le client n'envoie rien.
- **Durée** : l'appel est coupé au bout de **30 s**. Pour une donnée lente à obtenir (service distant, scan), lire un cache tenu par le cron du plugin plutôt que lancer la requête dans l'outil.
- **Données sensibles** : jamais de mot de passe, jeton, clé API, identifiant de compte ni configuration secrète dans une réponse (elle part chez le fournisseur d'IA du client).

---

## 5. Réponses : courtes et utiles

Chaque réponse est lue par l'IA et payée en jetons.
- Renvoyer les champs utiles, pas l'objet complet (`getConfiguration()` entier, HTML, logs bruts).
- Arrondir les nombres, dater en `Y-m-d H:i:s`, préciser l'unité ou la devise une fois.
- Filtrer côté PHP (paramètre `id`, `plugin`, `days`…) plutôt que tout renvoyer.
- Listes longues : `limit` borné et indication de la suite, par ex. `['items' => [...], 'total' => 150, 'next_offset' => 50]`.

---

## 6. Tester

1. Syntaxe :
   ```bash
   php -l plugin_info/mcp_extension/McpExtension.php
   python3 -m json.tool plugin_info/mcp_extension/mcp_tools.json > /dev/null
   ```
2. Appel direct par le code de `mcp_jeedom`, sans client IA : script temporaire `_test_mcp.php` dans le dossier du plugin (lisible par `www-data`), supprimé ensuite.
   ```php
   <?php
   require_once '/var/www/html/core/php/core.inc.php';
   require_once '/var/www/html/plugins/mcp_jeedom/core/php/McpJeedomHelper.class.php';
   $tools = array_filter(McpJeedomHelper::getExtensionTools(), function ($t) { return $t['_plugin'] === 'monplugin'; });
   echo implode(', ', array_column($tools, 'name')), "\n";
   var_dump(McpJeedomHelper::isExtensionToolReadOnly('monplugin', 'get_status')); // true attendu
   echo json_encode(McpJeedomHelper::callExtensionTool('monplugin', 'get_status', []), JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE), "\n";
   ```
   ```bash
   sudo -u www-data php _test_mcp.php; rm _test_mcp.php
   ```
3. **Auto-diagnostic** de `mcp_jeedom` (fenêtre Santé, ou action `system` → `selftest` avec un token Administrateur) : outils valides de chaque plugin, anomalies de déclaration, plugin dont les outils ne sont pas chargés (plugin inactif).
4. Bout en bout : depuis un client IA connecté avec un token, vérifier que `ext__monplugin__*` apparaît (5 min au plus) et qu'un outil d'écriture est refusé à un token non administrateur.

---

## 7. Check-list

- [ ] Les deux fichiers sont dans `plugin_info/mcp_extension/`, le plugin est actif.
- [ ] `ext__<plugin>__<outil>` ≤ 64 caractères, sans `__` dans les parties.
- [ ] `readOnlyHint: true` (booléen) sur chaque outil de lecture, et seulement sur eux.
- [ ] Aucun outil de lecture ne renvoie une donnée qu'un token « Utilisateur limité » ne doit pas voir.
- [ ] Aucune donnée secrète dans les réponses ; arguments validés.
- [ ] Erreurs en `[ERROR] …` ; aucun texte de succès commençant par « Erreur » ; aucun `echo`.
- [ ] Appel < 30 s ; réponses compactes.
- [ ] Testé par l'appel direct et l'auto-diagnostic.
