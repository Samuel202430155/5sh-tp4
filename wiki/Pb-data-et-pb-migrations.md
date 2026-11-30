Cette page explique ce que contiennent `pb_data` et `pb_migrations`, et pourquoi un seul est versionné.

## pb_data et pb_migrations

- `pb_data/` contient la base de données SQLite, les fichiers déposés, les sauvegardes et les journaux. On ne le versionne jamais.
- `pb_migrations/` contient les scripts de migration de schéma. On le versionne pour rendre le projet reproductible.

Voir [Rendre le projet reproductible](Rendre-le-projet-reproductible).
