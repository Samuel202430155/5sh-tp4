Cette page décrit le modèle de données avec un diagramme Mermaid. Version documentée : PocketBase 0.40.6.

## Modèle de données

```mermaid
erDiagram
    users ||--o{ loans : "emprunte"
    equipment ||--o{ loans : "concerné par"
    users {
        string id
        string email
        bool verified
    }
    equipment {
        string id
        string name
        string category
        string status
    }
    loans {
        string id
        relation equipment
        string borrower
        bool returned
    }
```

## Description des collections

### `equipment`

- `name` (texte, requis) : nom de l'équipement.
- `category` (texte) : catégorie (ex. Informatique, Audiovisuel).
- `status` (texte) : état (disponible, emprunté, maintenance).

### `loans`

- `equipment` (relation → equipment, requis) : équipement emprunté.
- `borrower` (texte, requis) : nom de l'emprunteur.
- `returned` (bool) : indique si l'équipement a été retourné.

### `users`

- Collection d'authentification intégrée à PocketBase.
- `email`, `password`, `verified`, `name`.

Voir la [référence des règles](Regles-dacces) et les [guides pratiques](Changer-le-port).
