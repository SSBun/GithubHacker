<div align="center">

<img src="../../../assets/images/ghacker-logo.svg" width="176" height="176" alt="ghacker ASCII octopus logo">

# ghacker

**Una terminal para tus cuentas de GitHub.**

Una CLI para desarrolladores con varias identidades de GitHub. Guarda alias, consulta el estado de repositorios y elige la cuenta para cada operación.

[![CI](https://github.com/SSBun/GithubHacker/actions/workflows/ci.yml/badge.svg)](https://github.com/SSBun/GithubHacker/actions/workflows/ci.yml) [![PyPI](https://img.shields.io/pypi/v/github-hacker?color=8b5cf6)](https://pypi.org/project/github-hacker/) [![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-38bdf8)](#install) [![MIT](https://img.shields.io/badge/License-MIT-38bdf8)](../../../LICENSE) [![README views](https://komarev.com/ghpvc/?username=SSBun-GithubHacker&label=README+views&color=0891b2&style=flat)](https://github.com/antonkomarev/github-profile-views-counter)

[Instalación](#install) · [Inicio rápido](#quick-start) · [Comandos](#commands) · [Informar de un problema](https://github.com/SSBun/GithubHacker/issues)

[English](../../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](../zh-TW/README.md) · [日本語](../ja/README.md) · [한국어](../ko/README.md) · [Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](README.md) · [Português (Brasil)](../pt-BR/README.md) · [Русский](../ru/README.md)

</div>

<p align="center">
  <img src="../../../assets/images/account-demo.svg" width="880" alt="Demostración local">
</p>

<a id="install"></a>

## Instalación

El código actual requiere Git y Python 3.10 o posterior. Instálalo en un entorno virtual; no modifica los archivos de inicio del shell.

### Desde el código

```bash
git clone https://github.com/SSBun/GithubHacker.git
cd GithubHacker
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
ghacker --help
```

En Windows PowerShell, crea el entorno con `python -m venv .venv` y actívalo con `.venv\Scripts\Activate.ps1`.

### Paquete publicado

```bash
python -m pip install github-hacker==0.3.0
github-hacker --help
```

El paquete sigue llamándose `github-hacker`. PyPI 0.3.0 ofrece `github-hacker`; el código actual ofrece `ghacker`. Las fórmulas antiguas de Homebrew y los scripts usan el comando anterior y no sirven para instalar el código actual.
<a id="quick-start"></a>

## Inicio rápido

Crea un token personal de GitHub con solo los permisos necesarios para tu operación y repositorio. El inicio de sesión lo verifica antes de guardarlo. Un alias es un nombre local, no una cuenta nueva de GitHub.

[GitHub personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)

```bash
ghacker login personal YOUR_GITHUB_TOKEN
ghacker config list
ghacker status owner/repo
ghacker star owner/repo --account personal
```

`config list` lee alias locales sin contactar GitHub. `status` consulta todas las cuentas guardadas. Star, Unstar, Watch y Unwatch cambian el estado de GitHub. Omite `--account` solo si quieres usar todas las cuentas.
<a id="demo"></a>

## Demostración local

Esta es una salida real de la CLI con datos de ejemplo aislados: muestra dos alias, elimina uno local y muestra el restante. No llama a la API de GitHub, no usa credenciales reales ni revoca tokens. Hay una transcripción accesible.

[Transcripción](../../../assets/images/account-demo.txt) · [ghacker --help](../../../assets/images/terminal-help.svg)

<a id="commands"></a>

## Comandos

Acepta `owner/repo` o una URL de repositorio de GitHub. `-a` abrevia `--account`. Consulta las opciones con `ghacker <command> --help`.

| Comando | Comportamiento |
| --- | --- |
| `ghacker / ghacker --help` | Ayuda principal y pulpo ASCII; admite `NO_COLOR=1` |
| `ghacker --version` | Versión instalada |
| `ghacker login <name> <token>` | Verificar y añadir o sustituir un alias local |
| `ghacker logout <name>` | Eliminar alias local sin revocar el token |
| `ghacker config list` | Listar alias sin API |
| `ghacker config whoami` | Consultar todas las cuentas guardadas |
| `ghacker config validate` | Validar autenticación de todos los tokens |
| `ghacker config import <file>` | Importar JSON; sustituir con `--force` |
| `ghacker config export <file>` | Exportar registros y tokens; sobrescribe el destino |
| `ghacker star <repo> [-a <name>]` | Añadir Star; todas las cuentas por defecto |
| `ghacker unstar <repo> [-a <name>]` | Quitar Star; todas las cuentas por defecto |
| `ghacker watch <repo> [-a <name>]` | Suscribirse a notificaciones; todas por defecto |
| `ghacker unwatch <repo> [-a <name>]` | Cancelar suscripción; todas por defecto |
| `ghacker status <repo>` | Consultar Star y Watch de todas las cuentas |
| `ghacker fork <repo>` | Fork con todas las cuentas; opción individual defectuosa |
| `ghacker info <repo> [-a <name>]` | Resumen del repositorio; primera cuenta por defecto |

```bash
ghacker config import --help
ghacker star --help
```

<a id="configuration"></a>

## Configuración y tokens

Las cuentas y tokens en texto plano se guardan en `~/.githubhacker/accounts.json`. No hay integración con llaveros, cifrado ni permisos de archivo restrictivos explícitos. La exportación incluye todos los tokens y sobrescribe el destino. La importación verifica tokens y solo sustituye alias existentes con `--force`.

Los tokens en argumentos pueden aparecer en el historial y en la lista de procesos. No subas la configuración ni las exportaciones al repositorio. `logout` solo elimina el registro local; revoca los tokens en GitHub. El JSON siguiente usa valores de ejemplo.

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

## Límites y versiones

- Las operaciones por lotes son secuenciales y no atómicas. Revisa el resultado de cada cuenta; el código de salida no demuestra que todas hayan tenido éxito.
- `fork --account` no funciona por una incompatibilidad de argumentos. Usa `fork` sin esa opción solo si quieres crear un Fork con todas las cuentas.
- La autenticación correcta no garantiza permisos suficientes. Los repositorios privados, las políticas de organización y los límites de la API pueden impedir operaciones. El código actual requiere Python 3.10+; PyPI 0.3.0 aún declara 3.9+.
- Los mensajes de la CLI siguen en inglés. Traducir el README no localiza la aplicación. Las insignias de paquetes y CI indican su estado remoto, no una nueva versión ni una verificación funcional completa de este código.

<a id="documentation"></a>

## Documentación

- [Documentación del código actual](../../../README.md)
- [Recursos de marca](../../../assets/images/README.md)
- [Sitio del proyecto](https://ssbun.github.io/GithubHacker/)
- [Informar de un problema](https://github.com/SSBun/GithubHacker/issues)
- [CI](../../../.github/workflows/ci.yml)

Diagnóstico: comprueba comando y versión, usa `config validate` para la autenticación y revisa errores de permisos o límites. No incluyas tokens en los informes.

README views cuenta solicitudes de imágenes, no visitantes únicos; la caché y las repeticiones afectan al total.
<a id="development"></a>

## Desarrollo y verificación

Instala desde el código como se indica arriba. Incluye versión de Python, comando, salida sin datos privados y pasos de reproducción al informar de problemas. Excluye tokens, correos y rutas privadas.

```bash
python -m pip install -e .
ghacker --help
ghacker --version
ghacker config --help
git diff --check
```

Esta actualización verificó ayuda, gestión local aislada, enlaces, recursos y vistas renderizadas en macOS / Python 3.14. No ejecutó pruebas unitarias ni Star, Watch o Fork remotos. No se afirma verificación en otras plataformas. CI instala el paquete y ejecuta solo la ayuda.
<a id="license"></a>

## Licencia y marca

[MIT](../../../LICENSE)

La declaración MIT existente ahora incluye el texto LICENSE completo. Las ilustraciones propias del pulpo y la documentación usan esa licencia. Fuentes, iconos y servicios externos mantienen sus condiciones; no se otorgan respaldo ni derechos exclusivos de marca.
