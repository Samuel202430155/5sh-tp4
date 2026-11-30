Cette page explique comment PocketBase applique une règle d'accès.

## Fonctionnement des règles d'accès

PocketBase évalue la règle associée à l'opération demandée. Une règle vide signifie « accès refusé pour tous ». Une règle `@request.auth.id != ""` exige un utilisateur authentifié. Une expression compare le champ de l'enregistrement au contexte de la requête.

### Vérification par courriel

Par défaut, PocketBase exige que le compte soit vérifié (`verified = true`) avant de permettre la connexion. Pour les tests en laboratoire, on peut :

- désactiver **Require email verification** dans les options de la collection `users`, ou
- cocher manuellement **Verified** lors de la création du compte.

Cette vérification n'est pas obligatoire pour le TP, mais il faut la documenter si on la désactive.

Voir la [référence des règles](Regles-dacces) et l'[explication de pb_data](Pb-data-et-pb-migrations).
