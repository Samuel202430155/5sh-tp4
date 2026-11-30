Cette page liste les commandes PocketBase et leurs options. Version documentée : PocketBase 0.40.6.

## Commandes

### serve

Démarre le serveur HTTP.

```powershell
.\pocketbase.exe serve
```

Options :

- `--http=0.0.0.0:8090` : changer le port d'écoute (défaut : 8090).
- `--dir=./pb_data` : spécifier le dossier de données.
- `--migrationsDir=./pb_migrations` : spécifier le dossier des migrations.

```powershell
.\pocketbase.exe serve --http=0.0.0.0:8091
```

### superuser upsert

Crée ou met à jour un super-utilisateur.

```powershell
.\pocketbase.exe superuser upsert admin@test.com <MOT_DE_PASSE>
```

### superuser list

Liste les super-utilisateurs existants.

```powershell
.\pocketbase.exe superuser list
```

Voir la [référence officielle](https://pocketbase.io/docs/).
