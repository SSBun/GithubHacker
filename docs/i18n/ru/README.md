<div align="center">

<img src="../../../assets/images/ghacker-logo.svg" width="176" height="176" alt="ghacker ASCII octopus logo">

# ghacker

**Один терминал для ваших аккаунтов GitHub.**

CLI для разработчиков с несколькими аккаунтами GitHub. Сохраняйте псевдонимы, проверяйте состояние репозиториев и выбирайте аккаунт для операции.

[![CI](https://github.com/SSBun/GithubHacker/actions/workflows/ci.yml/badge.svg)](https://github.com/SSBun/GithubHacker/actions/workflows/ci.yml) [![PyPI](https://img.shields.io/pypi/v/github-hacker?color=8b5cf6)](https://pypi.org/project/github-hacker/) [![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-38bdf8)](#install) [![MIT](https://img.shields.io/badge/License-MIT-38bdf8)](../../../LICENSE) [![README views](https://komarev.com/ghpvc/?username=SSBun-GithubHacker&label=README+views&color=0891b2&style=flat)](https://github.com/antonkomarev/github-profile-views-counter)

[Установка](#install) · [Быстрый старт](#quick-start) · [Команды](#commands) · [Сообщить о проблеме](https://github.com/SSBun/GithubHacker/issues)

[English](../../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](../zh-TW/README.md) · [日本語](../ja/README.md) · [한국어](../ko/README.md) · [Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (Brasil)](../pt-BR/README.md) · [Русский](README.md)

</div>

<p align="center">
  <img src="../../../assets/images/account-demo.svg" width="880" alt="Локальная демонстрация">
</p>

<a id="install"></a>

## Установка

Текущий исходный код требует Git и Python 3.10 или новее. Устанавливайте в виртуальную среду; стартовые файлы оболочки не изменяются.

### Из исходников

```bash
git clone https://github.com/SSBun/GithubHacker.git
cd GithubHacker
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
ghacker --help
```

В Windows PowerShell создайте среду командой `python -m venv .venv` и активируйте через `.venv\Scripts\Activate.ps1`.

### Опубликованный пакет

```bash
python -m pip install github-hacker==0.3.0
github-hacker --help
```

Имя пакета остаётся `github-hacker`. Опубликованный PyPI 0.3.0 предоставляет команду `github-hacker`, текущий код — `ghacker`. Старые формулы Homebrew и скрипты используют прежнюю команду и не предназначены для текущего кода.
<a id="quick-start"></a>

## Быстрый старт

Создайте личный токен GitHub только с правами, нужными для операции и репозитория. При входе токен проверяется перед сохранением. Псевдоним — локальное имя, а не новый аккаунт GitHub.

[GitHub personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)

```bash
ghacker login personal YOUR_GITHUB_TOKEN
ghacker config list
ghacker status owner/repo
ghacker star owner/repo --account personal
```

`config list` читает локальные псевдонимы без обращения к GitHub. `status` проверяет все сохранённые аккаунты. Star, Unstar, Watch и Unwatch меняют состояние GitHub. Опускайте `--account` только для работы со всеми аккаунтами.
<a id="demo"></a>

## Локальная демонстрация

Это реальный вывод CLI на изолированных демонстрационных данных: список двух псевдонимов, удаление одного локального псевдонима и список оставшегося. Нет запросов к API GitHub, реальных учётных данных или отзыва токенов. Доступна текстовая версия.

[Текстовая версия](../../../assets/images/account-demo.txt) · [ghacker --help](../../../assets/images/terminal-help.svg)

<a id="commands"></a>

## Команды

Принимается `owner/repo` или URL репозитория GitHub. `-a` — сокращение `--account`. Параметры: `ghacker <command> --help`.

| Команда | Действие |
| --- | --- |
| `ghacker / ghacker --help` | Главная справка и ASCII-осьминог; есть `NO_COLOR=1` |
| `ghacker --version` | Установленная версия |
| `ghacker login <name> <token>` | Проверить и добавить либо заменить локальный псевдоним |
| `ghacker logout <name>` | Удалить локальную запись без отзыва токена |
| `ghacker config list` | Список псевдонимов без API |
| `ghacker config whoami` | Запросить все аккаунты |
| `ghacker config validate` | Проверить аутентификацию всех токенов |
| `ghacker config import <file>` | Импорт JSON; замена только с `--force` |
| `ghacker config export <file>` | Экспорт всех записей и токенов; файл перезаписывается |
| `ghacker star <repo> [-a <name>]` | Добавить Star; по умолчанию все аккаунты |
| `ghacker unstar <repo> [-a <name>]` | Убрать Star; по умолчанию все аккаунты |
| `ghacker watch <repo> [-a <name>]` | Подписаться на уведомления; все аккаунты по умолчанию |
| `ghacker unwatch <repo> [-a <name>]` | Отписаться; все аккаунты по умолчанию |
| `ghacker status <repo>` | Состояние Star и Watch всех аккаунтов |
| `ghacker fork <repo>` | Fork от всех аккаунтов; выбор одного не работает |
| `ghacker info <repo> [-a <name>]` | Сводка репозитория; по умолчанию первый аккаунт |

```bash
ghacker config import --help
ghacker star --help
```

<a id="configuration"></a>

## Настройки и токены

Аккаунты и открытые токены хранятся в `~/.githubhacker/accounts.json`. Нет интеграции со связкой ключей, шифрования и явной настройки строгих прав файла. Экспорт содержит все токены и перезаписывает файл. Импорт проверяет токены и заменяет существующие псевдонимы только с `--force`.

Токены в аргументах могут попасть в историю оболочки и список процессов. Не коммитьте настройки и экспорт. `logout` удаляет лишь локальную запись; токен отзывается в GitHub. JSON ниже содержит заглушки.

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

## Ограничения и версии

- Пакетные операции последовательны и не атомарны. Проверяйте результат каждого аккаунта: код выхода сам по себе не означает полный успех.
- `fork --account` не работает из-за несовпадения аргументов. Используйте `fork` без этого параметра, только если нужны Fork от всех аккаунтов.
- Успешная аутентификация не гарантирует достаточных прав. Приватные репозитории, политики организаций и лимиты API могут блокировать операции. Текущему коду нужен Python 3.10+, а метаданные PyPI 0.3.0 всё ещё указывают 3.9+.
- Сообщения CLI остаются английскими. Перевод README не означает локализацию приложения. Значки пакета и CI показывают своё удалённое состояние, а не новый выпуск или полную проверку этого кода.

<a id="documentation"></a>

## Документация

- [Документация текущего кода](../../../README.md)
- [Ресурсы бренда](../../../assets/images/README.md)
- [Сайт проекта](https://ssbun.github.io/GithubHacker/)
- [Сообщить о проблеме](https://github.com/SSBun/GithubHacker/issues)
- [CI](../../../.github/workflows/ci.yml)

Диагностика: проверьте команду и версию, запустите `config validate` для проверки аутентификации, изучите ошибки прав и лимитов. Не добавляйте токены в отчёты.

README views считает запросы изображений, а не уникальных посетителей; кэш и повторы влияют на число.
<a id="development"></a>

## Разработка и проверка

Установите из исходников по инструкции выше. В отчёте укажите Python, команду, очищенный вывод и шаги воспроизведения. Исключите токены, адреса почты и личные пути.

```bash
python -m pip install -e .
ghacker --help
ghacker --version
ghacker config --help
git diff --check
```

Для этого обновления документации на macOS / Python 3.14 проверены справка, изолированное локальное управление, ссылки, ресурсы и отображение. Модульные тесты и удалённые Star, Watch, Fork не запускались. Другие платформы не объявляются проверенными. CI только устанавливает пакет и запускает справку.
<a id="license"></a>

## Лицензия и бренд

[MIT](../../../LICENSE)

Существующее заявление MIT дополнено полным текстом LICENSE. Собственные изображения осьминога и документация используют ту же лицензию. Сторонние шрифты, значки и сервисы сохраняют свои условия; одобрение или исключительные права на товарный знак не предоставляются.
