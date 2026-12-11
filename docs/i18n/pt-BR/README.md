<div align="center">

<img src="../../../assets/images/ghacker-logo.svg" width="176" height="176" alt="ghacker ASCII octopus logo">

# ghacker

**Um terminal para suas contas do GitHub.**

Uma CLI para quem desenvolve com várias identidades do GitHub. Salve aliases, consulte o estado de repositórios e escolha a conta de cada operação.

[![CI](https://github.com/SSBun/GithubHacker/actions/workflows/ci.yml/badge.svg)](https://github.com/SSBun/GithubHacker/actions/workflows/ci.yml) [![PyPI](https://img.shields.io/pypi/v/github-hacker?color=8b5cf6)](https://pypi.org/project/github-hacker/) [![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-38bdf8)](#install) [![MIT](https://img.shields.io/badge/License-MIT-38bdf8)](../../../LICENSE) [![README views](https://komarev.com/ghpvc/?username=SSBun-GithubHacker&label=README+views&color=0891b2&style=flat)](https://github.com/antonkomarev/github-profile-views-counter)

[Instalação](#install) · [Início rápido](#quick-start) · [Comandos](#commands) · [Relatar problema](https://github.com/SSBun/GithubHacker/issues)

[English](../../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](../zh-TW/README.md) · [日本語](../ja/README.md) · [한국어](../ko/README.md) · [Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (Brasil)](README.md) · [Русский](../ru/README.md)

</div>

<p align="center">
  <img src="../../../assets/images/account-demo.svg" width="880" alt="Demonstração local">
</p>

<a id="install"></a>

## Instalação

O código atual exige Git e Python 3.10 ou superior. Instale em um ambiente virtual; os arquivos de inicialização do shell não são alterados.

### Pelo código-fonte

```bash
git clone https://github.com/SSBun/GithubHacker.git
cd GithubHacker
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
ghacker --help
```

No Windows PowerShell, crie o ambiente com `python -m venv .venv` e ative com `.venv\Scripts\Activate.ps1`.

### Pacote publicado

```bash
python -m pip install github-hacker==0.3.0
github-hacker --help
```

O pacote continua sendo `github-hacker`. A versão PyPI 0.3.0 oferece `github-hacker`; o código atual oferece `ghacker`. As fórmulas antigas do Homebrew e os scripts usam o comando anterior e não instalam o código atual corretamente.
<a id="quick-start"></a>

## Início rápido

Crie um token pessoal do GitHub apenas com as permissões necessárias para a operação e o repositório. O login verifica antes de salvar. O alias é um nome local, não uma nova conta GitHub.

[GitHub personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)

```bash
ghacker login personal YOUR_GITHUB_TOKEN
ghacker config list
ghacker status owner/repo
ghacker star owner/repo --account personal
```

`config list` lê aliases locais sem acessar o GitHub. `status` consulta todas as contas salvas. Star, Unstar, Watch e Unwatch alteram o estado no GitHub. Omita `--account` somente para usar todas as contas.
<a id="demo"></a>

## Demonstração local

Esta é uma saída real da CLI com dados de exemplo isolados: lista dois aliases, remove um alias local e lista o restante. Não chama a API do GitHub, não usa credenciais reais nem revoga tokens. Há uma transcrição acessível.

[Transcrição](../../../assets/images/account-demo.txt) · [ghacker --help](../../../assets/images/terminal-help.svg)

<a id="commands"></a>

## Comandos

Aceita `owner/repo` ou URL de repositório GitHub. `-a` abrevia `--account`. Consulte opções com `ghacker <command> --help`.

| Comando | Comportamento |
| --- | --- |
| `ghacker / ghacker --help` | Ajuda principal e polvo ASCII; aceita `NO_COLOR=1` |
| `ghacker --version` | Versão instalada |
| `ghacker login <name> <token>` | Verifica e adiciona ou substitui alias local |
| `ghacker logout <name>` | Remove alias local sem revogar token |
| `ghacker config list` | Lista aliases sem API |
| `ghacker config whoami` | Consulta todas as contas salvas |
| `ghacker config validate` | Valida autenticação de todos os tokens |
| `ghacker config import <file>` | Importa JSON; substitui com `--force` |
| `ghacker config export <file>` | Exporta registros e tokens; sobrescreve destino |
| `ghacker star <repo> [-a <name>]` | Adiciona Star; todas as contas por padrão |
| `ghacker unstar <repo> [-a <name>]` | Remove Star; todas por padrão |
| `ghacker watch <repo> [-a <name>]` | Assina notificações; todas por padrão |
| `ghacker unwatch <repo> [-a <name>]` | Cancela assinatura; todas por padrão |
| `ghacker status <repo>` | Consulta Star e Watch de todas as contas |
| `ghacker fork <repo>` | Fork para todas as contas; opção individual com defeito |
| `ghacker info <repo> [-a <name>]` | Resumo do repositório; primeira conta por padrão |

```bash
ghacker config import --help
ghacker star --help
```

<a id="configuration"></a>

## Configuração e tokens

Contas e tokens em texto simples ficam em `~/.githubhacker/accounts.json`. Não há integração com chaveiro, criptografia ou permissões restritivas de arquivo explícitas. A exportação inclui todos os tokens e sobrescreve o destino. A importação verifica tokens e só substitui aliases existentes com `--force`.

Tokens em argumentos podem aparecer no histórico do shell e na lista de processos. Não faça commit da configuração nem de exportações. `logout` só remove o registro local; revogue tokens no GitHub. O JSON abaixo usa valores de exemplo.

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

## Limitações e versões

- Operações em lote são sequenciais e não atômicas. Confira cada resultado; o código de saída não comprova sucesso para todas as contas.
- `fork --account` não funciona por incompatibilidade de argumentos. Use `fork` sem essa opção apenas se quiser criar um Fork com todas as contas.
- Autenticação válida não garante permissões suficientes. Repositórios privados, políticas de organização e limites da API ainda podem bloquear ações. O código atual exige Python 3.10+; os metadados do PyPI 0.3.0 ainda declaram 3.9+.
- As mensagens da CLI continuam em inglês. Traduções do README não localizam o aplicativo. Os badges de pacote e CI mostram seus estados remotos, não uma nova publicação nem validação funcional completa deste código.

<a id="documentation"></a>

## Documentação

- [Documentação do código atual](../../../README.md)
- [Materiais da marca](../../../assets/images/README.md)
- [Site do projeto](https://ssbun.github.io/GithubHacker/)
- [Relatar problema](https://github.com/SSBun/GithubHacker/issues)
- [CI](../../../.github/workflows/ci.yml)

Diagnóstico: confira comando e versão, use `config validate` para autenticação e veja erros de permissão ou limite da API. Não inclua tokens em issues.

README views conta requisições de imagem, não visitantes únicos; cache e repetições alteram o valor.
<a id="development"></a>

## Desenvolvimento e verificação

Instale a partir do código como acima. Ao relatar problemas, inclua versão do Python, comando, saída sem dados sensíveis e passos de reprodução. Não envie tokens, e-mails ou caminhos privados.

```bash
python -m pip install -e .
ghacker --help
ghacker --version
ghacker config --help
git diff --check
```

Esta atualização verificou ajuda, gestão local isolada, links, imagens e prévias renderizadas em macOS / Python 3.14. Não executou testes unitários nem Star, Watch ou Fork remotos. Outras plataformas não são declaradas verificadas. CI instala e executa apenas a ajuda.
<a id="license"></a>

## Licença e marca

[MIT](../../../LICENSE)

A declaração MIT existente agora acompanha o texto LICENSE completo. A arte própria do polvo e a documentação seguem a mesma licença. Fontes, ícones e serviços de terceiros mantêm suas condições; não há endosso nem concessão de marca exclusiva.
