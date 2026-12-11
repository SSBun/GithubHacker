<div align="center">

<img src="../../../assets/images/ghacker-logo.svg" width="176" height="176" alt="ghacker ASCII octopus logo">

# ghacker

**Ein Terminal für deine GitHub-Konten.**

Eine CLI für Entwickler mit mehreren GitHub-Identitäten. Speichere Konten unter Aliasnamen, prüfe Repository-Zustände und wähle das Konto für eine Aktion.

[![CI](https://github.com/SSBun/GithubHacker/actions/workflows/ci.yml/badge.svg)](https://github.com/SSBun/GithubHacker/actions/workflows/ci.yml) [![PyPI](https://img.shields.io/pypi/v/github-hacker?color=8b5cf6)](https://pypi.org/project/github-hacker/) [![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-38bdf8)](#install) [![MIT](https://img.shields.io/badge/License-MIT-38bdf8)](../../../LICENSE) [![README views](https://komarev.com/ghpvc/?username=SSBun-GithubHacker&label=README+views&color=0891b2&style=flat)](https://github.com/antonkomarev/github-profile-views-counter)

[Installation](#install) · [Schnellstart](#quick-start) · [Befehle](#commands) · [Fehler melden](https://github.com/SSBun/GithubHacker/issues)

[English](../../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](../zh-TW/README.md) · [日本語](../ja/README.md) · [한국어](../ko/README.md) · [Deutsch](README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (Brasil)](../pt-BR/README.md) · [Русский](../ru/README.md)

</div>

<p align="center">
  <img src="../../../assets/images/account-demo.svg" width="880" alt="Lokale Konten im Beispiel">
</p>

<a id="install"></a>

## Installation

Der aktuelle Quellcode benötigt Git und Python ab 3.10. Installiere ihn in einer virtuellen Umgebung. Shell-Startdateien werden nicht geändert.

### Aus dem Quellcode

```bash
git clone https://github.com/SSBun/GithubHacker.git
cd GithubHacker
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
ghacker --help
```

Unter Windows PowerShell: Umgebung mit `python -m venv .venv` erstellen und mit `.venv\Scripts\Activate.ps1` aktivieren.

### Veröffentlichtes Paket

```bash
python -m pip install github-hacker==0.3.0
github-hacker --help
```

Das Paket heißt weiterhin `github-hacker`. PyPI 0.3.0 bietet den Befehl `github-hacker`, der aktuelle Quellcode `ghacker`. Ältere Homebrew-Formeln und Installationsskripte verwenden den alten Befehl und sind nicht für den aktuellen Quellcode bestimmt.
<a id="quick-start"></a>

## Schnellstart

Erstelle ein persönliches GitHub-Zugriffstoken mit den für Aktion und Repository nötigen Rechten. Die Anmeldung prüft es vor dem Speichern. Der Alias ist ein lokaler Name und erstellt kein GitHub-Konto.

[GitHub personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)

```bash
ghacker login personal YOUR_GITHUB_TOKEN
ghacker config list
ghacker status owner/repo
ghacker star owner/repo --account personal
```

`config list` liest lokale Aliase ohne GitHub-Zugriff. `status` fragt alle gespeicherten Konten ab. Star, Unstar, Watch und Unwatch ändern den GitHub-Zustand. Lass `--account` nur weg, wenn alle Konten verwendet werden sollen.
<a id="demo"></a>

## Lokale Konten im Beispiel

Die Abbildung zeigt echte CLI-Ausgabe mit isolierten Beispieldaten: zwei Aliase auflisten, einen lokalen Alias entfernen und den verbleibenden auflisten. Keine GitHub-API-Aufrufe, echten Zugangsdaten oder Token-Widerrufe. Eine Textfassung ist verfügbar.

[Textfassung](../../../assets/images/account-demo.txt) · [ghacker --help](../../../assets/images/terminal-help.svg)

<a id="commands"></a>

## Befehle

Akzeptiert `owner/repo` oder eine GitHub-Repository-URL. `-a` steht für `--account`. Optionen: `ghacker <command> --help`.

| Befehl | Verhalten |
| --- | --- |
| `ghacker / ghacker --help` | Haupthilfe und ASCII-Oktopus; unterstützt `NO_COLOR=1` |
| `ghacker --version` | Installierte Version |
| `ghacker login <name> <token>` | Token prüfen, lokalen Alias hinzufügen oder ersetzen |
| `ghacker logout <name>` | Lokalen Alias löschen, Token bleibt gültig |
| `ghacker config list` | Lokale Aliase auflisten, ohne API |
| `ghacker config whoami` | Alle gespeicherten Konten abfragen |
| `ghacker config validate` | Anmeldung aller Tokens prüfen |
| `ghacker config import <file>` | JSON importieren; überschreiben nur mit `--force` |
| `ghacker config export <file>` | Alle Einträge und Tokens exportieren; Ziel überschreiben |
| `ghacker star <repo> [-a <name>]` | Star setzen; standardmäßig alle Konten |
| `ghacker unstar <repo> [-a <name>]` | Star entfernen; standardmäßig alle Konten |
| `ghacker watch <repo> [-a <name>]` | Benachrichtigungen abonnieren; alle Konten als Standard |
| `ghacker unwatch <repo> [-a <name>]` | Abonnement beenden; alle Konten als Standard |
| `ghacker status <repo>` | Star- und Watch-Zustand aller Konten |
| `ghacker fork <repo>` | Fork für alle Konten; Einzelkonto-Option defekt |
| `ghacker info <repo> [-a <name>]` | Repository-Übersicht; standardmäßig erstes Konto |

```bash
ghacker config import --help
ghacker star --help
```

<a id="configuration"></a>

## Konfiguration und Tokens

Konten und Tokens stehen im Klartext in `~/.githubhacker/accounts.json`. Es gibt keine Schlüsselbundintegration, Verschlüsselung oder explizit restriktive Dateirechte. Der Export enthält alle Tokens und überschreibt die Zieldatei. Der Import prüft Tokens und überschreibt bestehende Aliase nur mit `--force`.

Tokens als Argumente können im Shell-Verlauf und in Prozesslisten erscheinen. Konfiguration und Exporte nicht committen. `logout` löscht nur den lokalen Eintrag; Tokens in GitHub widerrufen. Die JSON-Werte unten sind Platzhalter.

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

## Grenzen und Veröffentlichungen

- Stapelaktionen laufen nacheinander und sind nicht atomar. Prüfe die Ergebnisse pro Konto; der Exitcode beweist keinen vollständigen Erfolg.
- `fork --account` ist wegen nicht passender Argumente derzeit unbrauchbar. Verwende `fork` ohne diese Option nur, wenn alle Konten einen Fork erstellen sollen.
- Erfolgreiche Anmeldung beweist keine ausreichenden Repository-Rechte. Private Repositories, Organisationsregeln und API-Limits können Aktionen blockieren. Der aktuelle Quellcode benötigt Python 3.10+, PyPI 0.3.0 deklariert weiterhin 3.9+.
- Die CLI bleibt englisch. README-Übersetzungen bedeuten keine übersetzte Anwendung. Paket- und CI-Badges zeigen ihren jeweiligen Remote-Stand, keine neue Veröffentlichung oder vollständige Funktionsprüfung dieses Quellcodes.

<a id="documentation"></a>

## Dokumentation

- [Dokumentation des aktuellen Quellcodes](../../../README.md)
- [Markenmaterial](../../../assets/images/README.md)
- [Projektwebsite](https://ssbun.github.io/GithubHacker/)
- [Fehler melden](https://github.com/SSBun/GithubHacker/issues)
- [CI](../../../.github/workflows/ci.yml)

Fehlersuche: Befehl und Version prüfen, mit `config validate` die Anmeldung testen und Aktionsergebnisse auf Rechte- oder API-Limitfehler prüfen. Keine Tokens in Issues veröffentlichen.

README views zählt Bildabrufe, nicht einzelne Besucher. Cache und wiederholte Anfragen beeinflussen den Wert.
<a id="development"></a>

## Entwicklung und Prüfung

Wie oben aus dem Quellcode installieren. Fehlerberichte sollen Python-Version, Befehl, bereinigte Ausgabe und Reproduktionsschritte enthalten, aber keine Tokens, E-Mail-Adressen oder privaten Pfade.

```bash
python -m pip install -e .
ghacker --help
ghacker --version
ghacker config --help
git diff --check
```

Für diese Dokumentation wurden unter macOS / Python 3.14 Hilfe, isolierte lokale Kontenverwaltung, Links, Grafiken und gerenderte Vorschauen geprüft. Keine Unit-Tests oder entfernten Star-, Watch- oder Fork-Aktionen. Andere Plattformen gelten nicht als geprüft. CI installiert das Paket und führt nur die Hilfe aus.
<a id="license"></a>

## Lizenz und Marke

[MIT](../../../LICENSE)

Die bestehende MIT-Angabe liegt nun als vollständige LICENSE vor. Eigene Oktopusgrafiken und Dokumentation verwenden dieselbe Lizenz. Fremde Schriften, Symbole und Dienste behalten ihre Bedingungen; dies gewährt keine Empfehlung oder exklusiven Markenrechte.
