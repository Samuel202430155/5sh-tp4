Cette page explique comment publier le tableau de bord de PocketBase sur un autre port que le port 8090.

## Changer le port

1. Arrêter le serveur.
2. Relancer avec l'option `--http` :

   ```powershell
   .\pocketbase.exe serve --http=0.0.0.0:8091
   ```

3. Ouvrir la console à l'adresse <http://127.0.0.1:8091/_/>.

   ![Console d'administration de PocketBase sur le port 8091](images/console-port-8091.png)

Voir la [référence des commandes](Reference-des-commandes#serve).
