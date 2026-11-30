Cette page liste les erreurs réellement rencontrées.

## Identifiants de connexion invalides

```text
Invalid login credentials.
```

**Cause :** le compte `users` n'est pas vérifié (vérification par courriel activée par défaut), ou le mot de passe n'a pas été correctement enregistré.

**Solution :** cocher manuellement la case **Verified** dans la console, ou désactiver **Require email verification** dans les options de la collection `users`.

**Capture** : non disponible (erreur observée dans la console).

## Le serveur ne démarre pas

```text
Error: listen tcp 0.0.0.0:8090: bind: address already in use
```

**Cause :** un autre processus utilise déjà le port 8090.

**Solution :** changer le port avec `--http`.

## La console est inaccessible

**Cause :** URL incorrecte ou serveur arrêté.

**Solution :** vérifier l'adresse <http://127.0.0.1:8090/_/> et que le serveur tourne.

## Aucune donnée retournée

**Cause :** règle d'accès trop restrictive (règle vide = accès refusé).

**Solution :** vérifier la règle dans la [référence des règles](Regles-dacces).

## Erreur 403 lors de la création

```text
<MESSAGE_COMPLET>
```

**Cause :** la règle `createRule` est vide (accès refusé pour tous).

**Solution :** définir la règle `@request.auth.id != ""` dans l'onglet **API Rules** de la collection.

**Capture** : ![Erreur 403 affichée dans la console](images/equipement-list.png)
