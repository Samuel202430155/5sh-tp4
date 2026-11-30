---
title: "PocketBase : les règles d'accès"
date: 2026-11-19 10:00:00 -0500
categories: [Analyse, PocketBase]
tags: [pocketbase, sécurité, règles, api]
description: "Comment les règles d'accès protègent les données dans PocketBase, testées avec deux comptes distincts."
render_with_liquid: false
---

Les règles d'accès de PocketBase contrôlent qui peut lire, créer, modifier ou supprimer un enregistrement. Elles s'écrivent sous forme d'expressions évaluées à chaque requête. Ce billet analyse leur fonctionnement à partir de tests réels effectués avec deux comptes distincts.

## Le contexte de test

Essais réalisés en novembre 2026 avec PocketBase 0.40.6 sur Windows 11. Deux comptes ont été utilisés : le super-utilisateur (`admin@test.com`) et un utilisateur normal (`test@example.com`). Les collections `equipment` et `loans` ont été créées avec les règles documentées dans la [référence des règles](https://github.com/Samuel202430155/5sh-tp4/wiki/Regles-dacces).

## Les trois niveaux de règle

PocketBase distingue trois comportements selon la valeur de la règle :

| Règle | Effet |
|---|---|
| *(vide)* | Accès refusé pour tous (règle verrouillée) |
| `@request.auth.id != ""` | Accès réservé aux utilisateurs authentifiés |
| Expression (ex. `@request.auth.id = borrower`) | Accès conditionnel selon le contexte |

## Vérification 1 — Règle authentifiée (succès)

Avec la règle `createRule = "@request.auth.id != ''"` sur la collection `equipment`, la connexion avec le compte `test@example.com` a permis de créer un nouvel équipement. La requête a retourné un code 200 et l'enregistrement a été créé.

## Vérification 2 — Règle vide (échec)

La règle `createRule` de `equipment` a été vidée (suppression du texte) puis sauvegardée. La reconnexion avec `test@example.com` et la tentative de création ont produit l'erreur suivante :

```text
403 Forbidden
```

La règle vide refuse l'accès à tous, y compris aux utilisateurs authentifiés. C'est le comportement attendu : une règle vide est une règle verrouillée.

![Erreur 403 affichée dans la console lors d'une création refusée](assets/img/posts/regles-acces/erreur-403.png)

## Traitement d'une requête

```mermaid
flowchart TD
    accTitle: Traitement d'une requête par PocketBase
    accDescr: PocketBase évalue la règle d'accès associée à l'opération. Si la règle est vide, l'accès est refusé. Si elle exige l'authentification, le jeton est vérifié. Sinon, l'expression est évaluée.
    req([Requête API]) --> rule{Règle d'accès}
    rule -->|vide| deny([403 Forbidden])
    rule -->|@request.auth.id != ""| auth{Utilisateur authentifié ?}
    auth -->|non| deny
    auth -->|oui| db[("Base de données")]
    rule -->|expression| expr{Expression vraie ?}
    expr -->|non| deny
    expr -->|oui| db
```

## La vérification par courriel

Par défaut, PocketBase exige que le compte soit vérifié (`verified = true`) avant de permettre la connexion. Lors des tests, le compte `test@example.com` a d'abord échoué avec `Invalid login credentials.` parce que la case **Verified** n'était pas cochée. La solution a été de cocher manuellement cette case dans la console.

Cette vérification n'est pas obligatoire pour le TP, mais il faut la documenter si on la désactive.

## Conclusion

Les règles d'accès de PocketBase sont puissantes et granulaires. Une règle vide verrouille l'accès, une règle authentifiée le réserve aux utilisateurs connectés, et une expression permet un contrôle fin. La vérification par courriel est un point de friction pour les tests, facilement contournable. L'avis est fondé sur les tests documentés dans le wiki.

## Sources

- [PocketBase — API Rules and Filters](https://pocketbase.io/docs/api-rules-and-filters/)
- [Wiki — Règles d'accès](https://github.com/Samuel202430155/5sh-tp4/wiki/Regles-dacces)
