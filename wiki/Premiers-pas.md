Ce tutoriel guide de l'installation de PocketBase au premier équipement créé dans la console d'administration. Version documentée : PocketBase 0.40.6.

## Installation

1. Télécharger PocketBase 0.40.6 depuis la page des releases GitHub.
2. Extraire l'archive dans le dossier `pocketbase/`.
3. Lancer l'exécutable pour créer le super-utilisateur :

   ```powershell
   .\pocketbase.exe superuser upsert admin@example.com <MOT_DE_PASSE>
   ```

4. Démarrer le serveur :

   ```powershell
   .\pocketbase.exe serve
   ```

5. Ouvrir la console d'administration à l'adresse <http://127.0.0.1:8090/_/>.

   ![Console d'administration de PocketBase](images/console-administration.png)

## Créer les collections

### Collection `equipment`

6. Aller dans **Collections** → **+ New collection**, nommer `equipment`, type **Base**.
7. Ajouter les champs : `name` (Text, requis), `category` (Text), `status` (Text).
8. Définir les règles d'accès (voir [Règles d'accès](Regles-dacces)).
9. Cliquer sur **Save**.

   ![Collection equipment créée](images/collection-equipment.png)

### Collection `loans`

10. Aller dans **Collections** → **+ New collection**, nommer `loans`, type **Base**.
11. Ajouter les champs : `equipment` (Relation → equipment, requis), `borrower` (Text, requis), `returned` (Bool).
12. Définir les règles d'accès.
13. Cliquer sur **Save**.

   ![Collection loans créée](images/collection-loans.png)

### Créer le premier équipement

14. Dans `equipment`, cliquer sur **+ New record**.
15. Remplir : `name` = « Ordinateur portable Dell », `category` = « Informatique », `status` = « disponible ».
16. Cliquer sur **Save**.

   ![Premier équipement créé](images/premier-equipement.png)

### Créer le premier prêt

17. Dans `loans`, cliquer sur **+ New record**.
18. Choisir l'équipement, remplir `borrower` = « Jean Tremblay », `returned` = faux.
19. Cliquer sur **Save**.

   ![Premier prêt créé](images/premier-pret.png)

## Vérification

Les deux collections et leurs enregistrements apparaissent dans la console. Voir la [référence des commandes](Reference-des-commandes) pour les options disponibles.