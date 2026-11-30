# 5sh-tp4 — Documenter PocketBase

Ce dépôt documente PocketBase 0.40.6 pour le prêt d'équipement du laboratoire. PocketBase est un serveur d'application livré en un seul fichier exécutable, contenant une base de données SQLite, une API REST et une console d'administration Web.

## Badges

[![Qualité de la documentation](https://github.com/Samuel202430155/5sh-tp4/actions/workflows/qualite.yml/badge.svg)](https://github.com/Samuel202430155/5sh-tp4/actions/workflows/qualite.yml)
[![Build and Deploy](https://github.com/Samuel202430155/5sh-tp4/actions/workflows/pages-deploy.yml/badge.svg)](https://github.com/Samuel202430155/5sh-tp4/actions/workflows/pages-deploy.yml)

## Liens

- [Blogue](https://Samuel202430155.github.io/5sh-tp4/)
- [Wiki](https://github.com/Samuel202430155/5sh-tp4/wiki)

## Sommaire

- [Prérequis](#prérequis)
- [Démarrage rapide](#démarrage-rapide)
- [Structure du dépôt](#structure-du-dépôt)
- [Publication du blogue](#publication-du-blogue)
- [Personnalisation du thème](#personnalisation-du-thème)
- [Contrôle qualité](#contrôle-qualité)
- [Fonctionnement](#fonctionnement)
- [Licences et crédits](#licences-et-crédits)
- [Utilisation de l'IA](#utilisation-de-lia)
- [Sources](#sources)

## Prérequis

| Outil | Version | Rôle |
|---|---|---|
| Système | Windows 11, macOS ou Linux | — |
| PowerShell | 7+ | Commandes |
| Git | 2.40+ | Versionnement |
| PocketBase | 0.40.6 | Serveur d'application |
| Ruby | 3.4 | Aperçu local du blogue (facultatif) |

## Démarrage rapide

1. Cloner le dépôt :

   ```powershell
   git clone https://github.com/Samuel202430155/5sh-tp4.git
   ```

2. Télécharger PocketBase 0.40.6 depuis la page des releases GitHub et l'extraire dans `pocketbase/`.

3. Créer le super-utilisateur :

   ```powershell
   cd pocketbase
   .\pocketbase.exe superuser upsert admin@test.com <MOT_DE_PASSE>
   ```

4. Démarrer le serveur :

   ```powershell
   .\pocketbase.exe serve
   ```

5. Ouvrir la console à <http://127.0.0.1:8090/_/> et vérifier que les collections `equipment` et `loans` sont présentes.

Voir le [tutoriel du wiki](https://github.com/Samuel202430155/5sh-tp4/wiki/Premiers-pas) pour les détails.

## Structure du dépôt

```text
5sh-tp4/
├── .github/workflows/qualite.yml
├── _config.yml
├── _posts/
├── _tabs/
├── assets/
│   ├── css/jekyll-theme-chirpy.scss
│   └── img/posts/
├── pocketbase/
│   └── pb_migrations/
├── .gitignore
└── README.md
```

## Publication du blogue

Du `push` sur la branche principale à la mise en ligne : construction avec Jekyll, vérification avec HTML-Proofer, puis déploiement sur GitHub Pages. L'aperçu sur le poste (`bundle exec jekyll serve`) est facultatif.

## Personnalisation du thème

Les couleurs et les polices sont modifiées dans `assets/css/jekyll-theme-chirpy.scss`. Le rapport de contraste est vérifié avec l'outil WebAIM Contrast Checker.

## Contrôle qualité

Deux workflows vérifient le dépôt à chaque `push` :

- **Build and Deploy** (`pages-deploy.yml`) : construction du blogue et vérification des liens internes avec HTML-Proofer.
- **Qualité de la documentation** (`qualite.yml`) : syntaxe avec markdownlint et liens avec lychee (README, articles, wiki).

Le wiki étant un dépôt distinct, la vérification peut être relancée manuellement via **Actions → Run workflow** après une modification du wiki.

## Fonctionnement

```mermaid
flowchart LR
    accTitle: Fonctionnement du dépôt
    accDescr: Le dépôt produit le blogue via GitHub Actions et se relie au wiki.
    depot["Dépôt 5sh-tp4"] --> build["Build and Deploy"] --> blogue["Blogue"]
    depot --> pageDepot["Page du dépôt : README"]
    depot --> qualite["Qualité de la documentation"]
    depot --> wiki["Wiki"]
```

## Licences et crédits

- PocketBase — licence MIT.
- Chirpy (jekyll-theme-chirpy) — licence MIT.

## Utilisation de l'IA

Aucune utilisation d'outils d'IA générative pour la rédaction du contenu. Les outils ont été utilisés uniquement pour comprendre des messages d'erreur et corriger l'orthographe.

## Sources

- [PocketBase — Documentation](https://pocketbase.io/docs/)
- [PocketBase — Release v0.40.6](https://github.com/pocketbase/pocketbase/releases/tag/v0.40.6)
- [Chirpy — Getting Started](https://github.com/cotes2020/jekyll-theme-chirpy/blob/master/_posts/2019-08-09-getting-started.md)
- [GitHub — About wikis](https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis)
