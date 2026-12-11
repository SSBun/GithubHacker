<div align="center">

<img src="../../../assets/images/ghacker-logo.svg" width="176" height="176" alt="ghacker ASCII octopus logo">

# ghacker

**여러 GitHub 계정을 하나의 터미널에서 관리하세요.**

여러 GitHub ID를 사용하는 개발자를 위한 CLI입니다. 계정 별칭을 저장하고 저장소 상태를 조회하며 작업에 사용할 계정을 선택합니다.

[![CI](https://github.com/SSBun/GithubHacker/actions/workflows/ci.yml/badge.svg)](https://github.com/SSBun/GithubHacker/actions/workflows/ci.yml) [![PyPI](https://img.shields.io/pypi/v/github-hacker?color=8b5cf6)](https://pypi.org/project/github-hacker/) [![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-38bdf8)](#install) [![MIT](https://img.shields.io/badge/License-MIT-38bdf8)](../../../LICENSE) [![README views](https://komarev.com/ghpvc/?username=SSBun-GithubHacker&label=README+views&color=0891b2&style=flat)](https://github.com/antonkomarev/github-profile-views-counter)

[설치](#install) · [빠른 시작](#quick-start) · [명령어](#commands) · [문제 보고](https://github.com/SSBun/GithubHacker/issues)

[English](../../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](../zh-TW/README.md) · [日本語](../ja/README.md) · [한국어](README.md) · [Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (Brasil)](../pt-BR/README.md) · [Русский](../ru/README.md)

</div>

<p align="center">
  <img src="../../../assets/images/account-demo.svg" width="880" alt="로컬 계정 데모">
</p>

<a id="install"></a>

## 설치

현재 소스에는 Git과 Python 3.10 이상이 필요합니다. 가상 환경에 설치하며 셸 시작 파일은 수정하지 않습니다.

### 소스 설치

```bash
git clone https://github.com/SSBun/GithubHacker.git
cd GithubHacker
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
ghacker --help
```

Windows PowerShell에서는 `python -m venv .venv`로 환경을 만들고 `.venv\Scripts\Activate.ps1`로 활성화합니다.

### 배포 패키지

```bash
python -m pip install github-hacker==0.3.0
github-hacker --help
```

패키지 이름은 `github-hacker`입니다. 배포된 PyPI 0.3.0은 `github-hacker` 명령을, 현재 소스는 `ghacker`를 제공합니다. 이전 Homebrew 수식과 설치 스크립트는 기존 명령용이므로 현재 소스 설치에 사용하지 마세요.
<a id="quick-start"></a>

## 빠른 시작

작업과 저장소에 필요한 최소 권한으로 GitHub 개인용 액세스 토큰을 만드세요. 로그인은 토큰을 검증한 뒤 저장합니다. 별칭은 로컬 이름이며 새 GitHub 계정을 만들지 않습니다.

[GitHub personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)

```bash
ghacker login personal YOUR_GITHUB_TOKEN
ghacker config list
ghacker status owner/repo
ghacker star owner/repo --account personal
```

`config list`는 GitHub에 연결하지 않고 로컬 별칭을 읽습니다. `status`는 저장된 모든 계정을 조회합니다. Star, Unstar, Watch, Unwatch는 GitHub 상태를 바꿉니다. 모든 계정을 사용할 때만 `--account`를 생략하세요.
<a id="demo"></a>

## 로컬 계정 데모

격리된 예시 계정 데이터로 실행한 실제 CLI 출력입니다. 두 별칭을 표시하고 하나를 로컬에서 지운 뒤 남은 계정을 표시합니다. GitHub API 호출, 실제 자격 증명 사용 또는 토큰 취소는 없습니다. 텍스트 기록도 제공합니다.

[텍스트 기록](../../../assets/images/account-demo.txt) · [ghacker --help](../../../assets/images/terminal-help.svg)

<a id="commands"></a>

## 명령어

`owner/repo` 또는 GitHub 저장소 URL을 받습니다. `-a`는 `--account`의 줄임말입니다. 옵션은 `ghacker <command> --help`로 확인하세요.

| 명령어 | 동작 |
| --- | --- |
| `ghacker / ghacker --help` | 최상위 도움말과 ASCII 문어. `NO_COLOR=1` 지원 |
| `ghacker --version` | 설치 버전 |
| `ghacker login <name> <token>` | 검증 후 로컬 별칭 추가 또는 덮어쓰기 |
| `ghacker logout <name>` | 로컬 별칭 삭제. 토큰은 유지 |
| `ghacker config list` | 로컬 별칭 조회. API 호출 없음 |
| `ghacker config whoami` | 모든 저장 계정 조회 |
| `ghacker config validate` | 모든 토큰의 인증 확인 |
| `ghacker config import <file>` | JSON 가져오기. `--force`일 때만 기존 별칭 덮어쓰기 |
| `ghacker config export <file>` | 모든 기록과 토큰 내보내기. 대상 파일 덮어쓰기 |
| `ghacker star <repo> [-a <name>]` | Star. 기본값은 모든 계정 |
| `ghacker unstar <repo> [-a <name>]` | Star 취소. 기본값은 모든 계정 |
| `ghacker watch <repo> [-a <name>]` | 알림 구독. 기본값은 모든 계정 |
| `ghacker unwatch <repo> [-a <name>]` | 구독 취소. 기본값은 모든 계정 |
| `ghacker status <repo>` | 모든 계정의 Star와 Watch 상태 조회 |
| `ghacker fork <repo>` | 모든 계정으로 Fork. 단일 계정 옵션은 오류 있음 |
| `ghacker info <repo> [-a <name>]` | 저장소 요약. 기본값은 첫 계정 |

```bash
ghacker config import --help
ghacker star --help
```

<a id="configuration"></a>

## 설정과 토큰

계정과 평문 토큰은 `~/.githubhacker/accounts.json`에 저장됩니다. 키체인 연동, 암호화, 명시적인 엄격한 파일 권한 설정은 없습니다. 내보내기는 모든 토큰을 포함하고 기존 파일을 덮어씁니다. 가져오기는 토큰을 검증하며 `--force`를 지정해야 기존 별칭을 덮어씁니다.

명령 인수의 토큰은 셸 기록과 프로세스 목록에 노출될 수 있습니다. 설정 및 내보낸 파일을 커밋하지 마세요. `logout`은 로컬 기록만 삭제합니다. 토큰 취소는 GitHub 설정에서 수행하세요. 아래 JSON은 자리표시자입니다.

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

## 제한 및 릴리스 상태

- 일괄 작업은 순차 실행하며 원자성을 보장하지 않습니다. 종료 코드만 보지 말고 계정별 결과를 확인하세요.
- `fork --account`에는 인수 불일치 문제가 있어 사용할 수 없습니다. 모든 계정으로 Fork하려는 경우에만 옵션 없는 `fork`를 사용하세요.
- 인증 성공은 충분한 저장소 권한을 뜻하지 않습니다. 비공개 저장소, 조직 정책 및 API 속도 제한이 작업을 막을 수 있습니다. 현재 소스는 Python 3.10+를 요구하지만 PyPI 0.3.0 메타데이터는 여전히 3.9+입니다.
- CLI 메시지는 영어입니다. README 번역은 앱 현지화를 뜻하지 않습니다. 패키지와 CI 배지는 각각의 원격 상태를 나타내며 현재 소스의 배포나 전체 기능 검증을 보장하지 않습니다.

<a id="documentation"></a>

## 문서

- [현재 소스 문서](../../../README.md)
- [브랜드 자료](../../../assets/images/README.md)
- [프로젝트 웹사이트](https://ssbun.github.io/GithubHacker/)
- [문제 보고](https://github.com/SSBun/GithubHacker/issues)
- [CI](../../../.github/workflows/ci.yml)

문제 해결: 설치된 명령과 버전을 확인하고 `config validate`로 인증을 검사한 뒤 권한 및 속도 제한 오류를 확인하세요. 이슈에 토큰을 첨부하지 마세요.

README views는 순 방문자가 아닌 이미지 요청 수입니다. 캐시와 반복 요청의 영향을 받습니다.
<a id="development"></a>

## 개발 및 검증

위 절차대로 소스에서 설치하세요. 문제 보고에는 Python 버전, 명령, 민감 정보를 제거한 출력과 재현 절차를 포함하세요. 토큰, 이메일, 개인 경로는 제외하세요.

```bash
python -m pip install -e .
ghacker --help
ghacker --version
ghacker config --help
git diff --check
```

이번 문서 갱신은 macOS / Python 3.14에서 도움말, 격리된 예시 계정 관리, 링크, 이미지 및 렌더링 미리보기를 확인했습니다. 단위 테스트나 원격 Star, Watch, Fork는 실행하지 않았습니다. 다른 플랫폼은 검증했다고 주장하지 않습니다. CI는 설치와 도움말 실행만 수행합니다.
<a id="license"></a>

## 라이선스와 브랜드

[MIT](../../../LICENSE)

기존 MIT 선언에 맞는 LICENSE 전문을 제공합니다. 저장소 자체 제작 문서와 문어 그림에도 같은 라이선스를 적용합니다. 타사 글꼴, 아이콘, 서비스는 별도 약관을 따르며 보증이나 독점 상표권을 뜻하지 않습니다.
