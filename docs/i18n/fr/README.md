<div align="center">

<img src="../../../assets/images/ghacker-logo.svg" width="176" height="176" alt="ghacker ASCII octopus logo">

# ghacker

**Un terminal pour vos comptes GitHub.**

Une CLI pour les développeurs qui utilisent plusieurs identités GitHub. Enregistrez des alias, consultez les dépôts et choisissez le compte utilisé pour chaque opération.

[![CI](https://github.com/SSBun/GithubHacker/actions/workflows/ci.yml/badge.svg)](https://github.com/SSBun/GithubHacker/actions/workflows/ci.yml) [![PyPI](https://img.shields.io/pypi/v/github-hacker?color=8b5cf6)](https://pypi.org/project/github-hacker/) [![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-38bdf8)](#install) [![MIT](https://img.shields.io/badge/License-MIT-38bdf8)](../../../LICENSE) [![README views](https://komarev.com/ghpvc/?username=SSBun-GithubHacker&label=README+views&color=0891b2&style=flat)](https://github.com/antonkomarev/github-profile-views-counter)

[Installation](#install) · [Démarrage rapide](#quick-start) · [Commandes](#commands) · [Signaler un problème](https://github.com/SSBun/GithubHacker/issues)

[English](../../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](../zh-TW/README.md) · [日本語](../ja/README.md) · [한국어](../ko/README.md) · [Deutsch](../de/README.md) · [Français](README.md) · [Español](../es/README.md) · [Português (Brasil)](../pt-BR/README.md) · [Русский](../ru/README.md)

</div>

<p align="center">
  <img src="../../../assets/images/account-demo.svg" width="880" alt="Démonstration locale">
</p>

<a id="install"></a>

## Installation

Le code actuel nécessite Git et Python 3.10 ou ultérieur. Installez-le dans un environnement virtuel ; les fichiers de démarrage du shell ne sont pas modifiés.

### Depuis les sources

```bash
git clone https://github.com/SSBun/GithubHacker.git
cd GithubHacker
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
ghacker --help
```

Sous Windows PowerShell, créez cet environnement avec `python -m venv .venv`, puis activez-le avec `.venv\Scripts\Activate.ps1`.

### Paquet publié

```bash
python -m pip install github-hacker==0.3.0
github-hacker --help
```

Le paquet reste nommé `github-hacker`. La version PyPI 0.3.0 fournit `github-hacker` ; le code actuel fournit `ghacker`. Les anciennes formules Homebrew et scripts ciblent l’ancienne commande et ne conviennent pas au code actuel.
<a id="quick-start"></a>

## Démarrage rapide

Créez un jeton personnel GitHub avec les seules permissions nécessaires à votre opération et au dépôt. La connexion vérifie le jeton avant de le stocker. Un alias est un nom local, pas un nouveau compte GitHub.

[GitHub personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)

```bash
ghacker login personal YOUR_GITHUB_TOKEN
ghacker config list
ghacker status owner/repo
ghacker star owner/repo --account personal
```

`config list` lit les alias locaux sans contacter GitHub. `status` interroge tous les comptes enregistrés. Star, Unstar, Watch et Unwatch modifient GitHub. Omettez `--account` uniquement pour utiliser tous les comptes.
<a id="demo"></a>

## Démonstration locale

Cette sortie réelle de la CLI utilise des données d’exemple isolées : deux alias sont affichés, un alias local est supprimé, puis le dernier est affiché. Aucun appel à l’API GitHub, aucun identifiant réel et aucune révocation de jeton. Une transcription est disponible.

[Transcription](../../../assets/images/account-demo.txt) · [ghacker --help](../../../assets/images/terminal-help.svg)

<a id="commands"></a>

## Commandes

Accepte `owner/repo` ou une URL de dépôt GitHub. `-a` abrège `--account`. Consultez les options avec `ghacker <command> --help`.

| Commande | Comportement |
| --- | --- |
| `ghacker / ghacker --help` | Aide principale et pieuvre ASCII ; accepte `NO_COLOR=1` |
| `ghacker --version` | Version installée |
| `ghacker login <name> <token>` | Vérifier puis ajouter ou remplacer un alias local |
| `ghacker logout <name>` | Supprimer un alias local sans révoquer le jeton |
| `ghacker config list` | Lister les alias sans API |
| `ghacker config whoami` | Interroger tous les comptes enregistrés |
| `ghacker config validate` | Vérifier l’authentification de tous les jetons |
| `ghacker config import <file>` | Importer le JSON ; remplacement avec `--force` |
| `ghacker config export <file>` | Exporter toutes les entrées et jetons ; écrase la cible |
| `ghacker star <repo> [-a <name>]` | Ajouter une étoile ; tous les comptes par défaut |
| `ghacker unstar <repo> [-a <name>]` | Retirer une étoile ; tous les comptes par défaut |
| `ghacker watch <repo> [-a <name>]` | S’abonner aux notifications ; tous les comptes par défaut |
| `ghacker unwatch <repo> [-a <name>]` | Se désabonner ; tous les comptes par défaut |
| `ghacker status <repo>` | Consulter Star et Watch pour tous les comptes |
| `ghacker fork <repo>` | Fork pour tous les comptes ; option individuelle défectueuse |
| `ghacker info <repo> [-a <name>]` | Résumé du dépôt ; premier compte par défaut |

```bash
ghacker config import --help
ghacker star --help
```

<a id="configuration"></a>

## Configuration et jetons

Les comptes et jetons en clair sont stockés dans `~/.githubhacker/accounts.json`. Il n’y a ni trousseau, ni chiffrement, ni permissions de fichier strictes définies explicitement. L’export inclut tous les jetons et écrase le fichier cible. L’import vérifie les jetons et ne remplace les alias existants qu’avec `--force`.

Les jetons passés en argument peuvent apparaître dans l’historique du shell et la liste des processus. Ne commitez ni configuration ni export. `logout` supprime seulement l’entrée locale ; révoquez le jeton dans GitHub. Le JSON ci-dessous contient des valeurs fictives.

```json
{
  "personal": {
    "token": "YOUR_GITHUB_TOKEN",
    "username": "YOUR_GITHUB_USERNAME"
  }
}
```

```bash
ghacker config export accounts.json
ghacker config import accounts.json
```

<a id="limits"></a>

## Limites et versions

- Les opérations groupées sont séquentielles et non atomiques. Vérifiez chaque résultat ; le code de sortie ne garantit pas la réussite de tous les comptes.
- `fork --account` est inutilisable à cause d’une incompatibilité d’arguments. Utilisez `fork` sans cette option uniquement pour créer un Fork avec tous les comptes.
- Une authentification réussie ne prouve pas des permissions suffisantes. Les dépôts privés, règles d’organisation et limites d’API peuvent bloquer une opération. Le code actuel exige Python 3.10+, alors que PyPI 0.3.0 déclare toujours 3.9+.
- Les messages CLI restent en anglais. Traduire le README ne traduit pas l’application. Les badges du paquet et de CI reflètent leur état distant, pas une nouvelle publication ni une vérification fonctionnelle complète de ce code.

<a id="documentation"></a>

## Documentation

- [Documentation du code actuel](../../../README.md)
- [Éléments de marque](../../../assets/images/README.md)
- [Site du projet](https://ssbun.github.io/GithubHacker/)
- [Signaler un problème](https://github.com/SSBun/GithubHacker/issues)
- [CI](../../../.github/workflows/ci.yml)

Dépannage : vérifiez la commande et la version, utilisez `config validate` pour l’authentification et examinez les erreurs de permissions ou de quota. N’ajoutez jamais de jeton à un ticket.

README views compte les requêtes d’image, pas les visiteurs uniques ; cache et répétitions influencent le total.
<a id="development"></a>

## Développement et vérification

Installez depuis les sources comme ci-dessus. Signalez les problèmes avec la version de Python, la commande, une sortie expurgée et les étapes de reproduction, sans jeton, adresse électronique ni chemin privé.

```bash
python -m pip install -e .
ghacker --help
ghacker --version
ghacker config --help
git diff --check
```

Cette mise à jour a vérifié sous macOS / Python 3.14 l’aide, la gestion locale isolée, les liens, les images et les aperçus rendus. Aucun test unitaire ni Star, Watch ou Fork distant n’a été exécuté. Les autres plateformes ne sont pas déclarées vérifiées. CI installe le paquet et lance seulement l’aide.
<a id="license"></a>

## Licence et marque

[MIT](../../../LICENSE)

La déclaration MIT existante est désormais accompagnée du texte LICENSE complet. Les illustrations de pieuvre et la documentation propres au dépôt suivent cette licence. Polices, icônes et services tiers gardent leurs conditions ; aucun soutien ni droit exclusif de marque n’est accordé.
