---
title: "PocketBase : présentation de la série"
date: 2026-11-17 10:00:00 -0500
categories: [Présentation, PocketBase]
tags: [pocketbase, backend, sqlite]
description: "Qu'est-ce que PocketBase, pour qui, et plan de la série d'articles."
pin: true
mermaid: true
---

PocketBase est un serveur d'application livré en un seul fichier exécutable. Il contient une base de données SQLite, une API REST et une console d'administration Web.

## Architecture

```mermaid
flowchart LR
    accTitle: Architecture de PocketBase
    accDescr: Le client accède à la console et à l'API. PocketBase gère la base SQLite et les fichiers.
    client([Client]) --> pb["PocketBase"]
    pb --> db[("SQLite")]
    pb --> files[("Fichiers")]
```

## Plan de la série

1. [Présentation]({{ site.baseurl }}/posts/presentation-pocketbase/) — cet article
2. [Retour d'expérience]({{ site.baseurl }}/posts/retour-experience-pocketbase/)
3. [Règles d'accès]({{ site.baseurl }}/posts/regles-acces-pocketbase/)
4. [Comparaison]({{ site.baseurl }}/posts/comparaison-pocketbase/)
5. [Avis critique]({{ site.baseurl }}/posts/avis-critique-pocketbase/)

Voir le [wiki](https://github.com/Samuel202430155/5sh-tp4/wiki) et le [README](https://github.com/Samuel202430155/5sh-tp4).
