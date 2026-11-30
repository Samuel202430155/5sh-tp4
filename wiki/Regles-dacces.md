Cette page liste les règles d'accès de chaque collection. Version documentée : PocketBase 0.40.6.

## Règles d'accès

### Collection `equipment`

| Règle | Valeur | Effet |
|---|---|---|
| List | *(vide)* | Lecture publique |
| View | *(vide)* | Lecture publique |
| Create | `@request.auth.id != ""` | Seuls les utilisateurs connectés créent |
| Update | `@request.auth.id != ""` | Seuls les utilisateurs connectés modifient |
| Delete | `@request.auth.id != ""` | Seuls les utilisateurs connectés suppriment |

### Collection `loans`

| Règle | Valeur | Effet |
|---|---|---|
| List | `@request.auth.id != ""` | Seuls les utilisateurs connectés listent |
| View | `@request.auth.id != ""` | Seuls les utilisateurs connectés voient |
| Create | `@request.auth.id != ""` | Seuls les utilisateurs connectés créent |
| Update | `@request.auth.id = borrower` | Seul l'emprunteur modifie |
| Delete | `@request.auth.id != ""` | Seuls les utilisateurs connectés suppriment |

### Expressions courantes

- `@request.auth.id != ""` : exige un utilisateur authentifié.
- `@request.auth.id = borrower` : l'utilisateur connecté doit être l'emprunteur.
- *(vide)* : accès refusé pour tous (règle verrouillée).

Voir l'[explication du fonctionnement](Fonctionnement-des-regles-dacces).
