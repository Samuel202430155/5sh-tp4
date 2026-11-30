---
title: "PocketBase : retour d'expérience"
date: 2026-11-18 10:00:00 -0500
categories: [Retour d'expérience, PocketBase]
tags: [pocketbase, installation, sqlite]
description: "Comment se sont passés l'installation et les premiers pas avec PocketBase, un serveur d'application en un seul fichier."
---

PocketBase est un serveur d'application livré en un seul fichier exécutable. Il contient une base de données SQLite, une API REST et une console d'administration Web. On l'utilise comme dorsale pour une application Web ou mobile, sans écrire de code serveur. Ce retour d'expérience porte sur la prise en main de PocketBase 0.40.6 dans le contexte du prêt d'équipement du laboratoire.

## Le contexte de test

Essais réalisés en novembre 2026 avec PocketBase 0.40.6 sur Windows 11, PowerShell 7.4. Le serveur a été démarré localement, sans conteneur ni service externe.

## L'installation

L'installation a été simple : un seul fichier exécutable, pas de dépendances à installer, pas de base de données à configurer. Le démarrage a créé automatiquement le dossier `pb_data/` contenant la base SQLite et les fichiers de configuration.

```powershell
.\pocketbase.exe superuser upsert admin@test.com <MOT_DE_PASSE>
.\pocketbase.exe serve
```

La console d'administration s'ouvre à l'adresse <http://127.0.0.1:8090/_/>. La connexion avec le super-utilisateur fonctionne immédiatement.

![Console d'administration de PocketBase affichant les collections](assets/img/posts/retour-experience/console-premier-lancement.png)

## La création des collections

La création des collections `equipment` et `loans` s'est faite dans la console, sans écrire de code. Les champs ont été ajoutés un par un via l'interface. La relation entre `loans` et `equipment` a été configurée en choisissant la collection cible dans le champ de type Relation.

## L'erreur la plus instructive

Lors de la création d'un second compte utilisateur dans la collection `users`, la connexion a échoué avec le message suivant :

```text
Invalid login credentials.
```

**Cause :** PocketBase exige par défaut que le compte soit vérifié (`verified = true`) avant de permettre la connexion. Le compte créé manuellement n'avait pas la case **Verified** cochée.

**Solution :** cocher manuellement la case **Verified** dans la console, ou désactiver **Require email verification** dans les options de la collection `users`.

Cette erreur est documentée dans la page de dépannage du wiki : [Erreurs connues](https://github.com/Samuel202430155/5sh-tp4/wiki/Depannage).

## Ce qui a fonctionné

- Démarrage en moins de deux secondes.
- Console d'administration intuitive et réactive.
- Création de collections sans code.
- API REST automatique pour chaque collection.

## Ce qui a bloqué

- La vérification par courriel par défaut, non documentée clairement pour un débutant.
- L'absence de commande CLI pour créer des collections (tout passe par l'interface ou l'API).

## Renvoi au tutoriel

Les étapes détaillées d'installation et de création des collections sont dans le tutoriel du wiki : [Premiers pas](https://github.com/Samuel202430155/5sh-tp4/wiki/Premiers-pas). Ce retour d'expérience ne les recopie pas.

## Conclusion

PocketBase offre une expérience de prise en main remarquablement simple. La console d'administration permet de créer un backend fonctionnel en quelques minutes. Le seul point de friction est la vérification par courriel, facilement contournable pour les tests. L'avis est fondé sur l'expérience documentée dans le wiki.

## Sources

- [PocketBase — Release v0.40.6](https://github.com/pocketbase/pocketbase/releases/tag/v0.40.6)
- [PocketBase — API Records](https://pocketbase.io/docs/api-records/)
