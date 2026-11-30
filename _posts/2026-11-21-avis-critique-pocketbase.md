---
title: "PocketBase : avis critique"
date: 2026-11-21 10:00:00 -0500
categories: [Avis critique, PocketBase]
tags: [pocketbase, avis, backend]
description: "PocketBase convient-il à un petit projet d'équipe ? Forces, faiblesses et cas d'usage."
---

Après plusieurs semaines d'expérimentation avec PocketBase 0.40.6 dans le contexte du prêt d'équipement du laboratoire, voici un avis critique sur sa pertinence pour un petit projet d'équipe.

## Forces observées

- **Déploiement trivial** : un seul fichier exécutable, aucune dépendance, démarrage en moins de deux secondes.
- **Console d'administration complète** : création de collections, gestion des enregistrements, règles d'accès, le tout sans écrire de code.
- **API REST automatique** : chaque collection expose automatiquement des endpoints CRUD.
- **Règles d'accès granulaires** : expressions évaluées à chaque requête, avec trois niveaux (verrouillé, authentifié, conditionnel).
- **Mode hors ligne** : SQLite local, pas besoin de serveur externe.
- **Sauvegarde simple** : copier le dossier `pb_data/`.

## Faiblesses observées

- **SQLite limite la montée en charge** : pas adapté à une application à fort trafic ou à plusieurs utilisateurs simultanés.
- **Vérification par courriel par défaut** : point de friction pour les tests, nécessite une configuration SMTP pour la production.
- **Absence de CLI pour les collections** : tout passe par l'interface Web ou l'API REST.
- **Écosystème moins vaste** que Firebase ou Supabase (pas de SDK mobile, pas de temps réel).
- **Pas de réplication** : pas de haute disponibilité intégrée.

## Cas d'usage recommandés

- Prototypes et MVP.
- Petits projets d'équipe (jusqu'à une dizaine d'utilisateurs).
- Applications internes avec des données non critiques.
- Outils de laboratoire ou de bureau.

## Cas d'usage déconseillés

- Applications à fort trafic.
- Applications mobiles nécessitant un SDK dédié.
- Systèmes nécessitant une haute disponibilité.
- Projets nécessitant PostgreSQL ou des requêtes complexes.

## Avis

PocketBase convient à un petit projet d'équipe. Sa simplicité de déploiement et sa console d'administration en font un outil remarquable pour prototyper rapidement. Les faiblesses observées (SQLite, écosystème limité) sont acceptables pour le contexte visé, mais deviennent bloquantes à grande échelle.

L'avis est fondé sur l'expérience documentée dans le [wiki](https://github.com/Samuel202430155/5sh-tp4/wiki) et dans l'article de retour d'expérience. Les limites de ce test (durée courte, un seul poste, pas de charge réelle) sont à garder en tête.

## Sources

- [PocketBase — Documentation](https://pocketbase.io/docs/)
- [Wiki — Glossaire](https://github.com/Samuel202430155/5sh-tp4/wiki/Glossaire)
