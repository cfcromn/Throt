<div align="center">

# Throt

**머신을 녹이지 않고 더 많은 코딩 에이전트를 돌린다.**

로컬 AI 코딩 에이전트를 위한 리소스 인식 스케줄러와 터미널 UI.

[![CI](https://github.com/cfcromn/Throt/actions/workflows/ci.yml/badge.svg)](https://github.com/cfcromn/Throt/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/cfcromn/Throt?include_prereleases&sort=semver)](https://github.com/cfcromn/Throt/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[English](README.md) | **한국어**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/tui-dark.png">
  <img alt="throt 터미널 UI: 상태 패널, 5분 차트, 소유자별 메모리, 에이전트와 무거운 작업 표, 이벤트" src="docs/images/tui-light.png" width="900">
</picture>

</div>

## 왜 필요한가

코딩 에이전트는 대부분의 시간을 모델 응답을 기다리며 보낸다. 하지만 에이전트가 띄운 프로세스는 기다리지 않는다. Gradle, Maven, Go, npm 빌드, Docker 빌드, 테스트 스위트, 언어 서버가 모두 같은 CPU와 메모리를 놓고 다툰다. 에이전트 몇 개만 동시에 돌려도 swap이 늘고, 빌드가 느려지고, 에디터가 버벅인다.

Throt는 에이전트마다 프로세스 트리를 지켜보면서 무거운 작업(빌드, 테스트, 컨테이너 빌드)을 찾아내고, 어느 에이전트가 시작했는지 알려 준다. 스케줄러를 켜면 동시에 도는 무거운 작업 수를 제한하고 그 작업들을 백그라운드 우선순위로 돌린다. 빌드가 모든 코어를 쓰는 동안에도 내가 쓰는 앱은 잘 반응한다.

## 기능

- **누가 머신을 쓰고 있는지 본다.** 압력(pressure), CPU, 메모리, swap, 지연 시간을 보여 주고, 무거운 작업마다 그 작업을 시작한 에이전트를 붙여 준다. 터미널 UI나 일반 텍스트로 볼 수 있다.
- **무거운 작업 수를 제한한다.** 한도를 넘는 새 빌드는 대기열에 넣었다가 슬롯이 비면 재개한다. 한도는 머신 상태에 맞춰 늘거나 줄 수 있다.
- **시작하기 전에 기다린다.** `throt run -- CMD`와 Claude Code 훅은 빌드를 시작한 뒤에 멈추는 대신, 메모리를 잡기 전에 붙잡아 둔다.
- **쓰던 에이전트와 그대로 동작한다.** Claude Code, Codex, OpenCode, Gemini, Aider, Cursor Agent, Goose, Amp, GitHub Copilot CLI, Orca를 기본 지원하고, 다른 에이전트는 규칙 한 줄로 추가한다. 에이전트가 읽기 전용 MCP 서버로 Throt에 직접 물어볼 수도 있다.
- **토큰과 시간을 집계한다.** `throt usage`는 Claude Code와 Codex 로그에서 세션, 프로젝트, 시간대별 토큰과 활동 시간을 합산한다.
- **기본값이 안전하다.** 직접 켜기 전까지 스케줄러는 꺼져 있고, Throt는 프로세스를 죽이지 않는다. [아래 참고](#안전성).

## 빠른 시작

macOS나 Linux, amd64나 arm64를 지원한다. `darwin_arm64`는 자기 플랫폼에 맞게 바꾼다.

```bash
# 1. GitHub CLI로 설치하고 체크섬을 검증한다
V=$(gh release list -R cfcromn/Throt -L 1 --json tagName -q '.[0].tagName')
gh release download "$V" -R cfcromn/Throt -p 'throt_*_darwin_arm64.tar.gz' -p checksums.txt
shasum -a 256 --ignore-missing -c checksums.txt &&   # Linux: sha256sum
  tar -xzf throt_*_darwin_arm64.tar.gz throt throtd &&
  mkdir -p ~/.local/bin && mv throt throtd ~/.local/bin/   # PATH에 있어야 한다

# 2. 별도 터미널에서 데몬을 시작한다. 지금은 관찰만 한다.
throtd

# 3. 다른 터미널에서 상황을 살펴본다
throt           # 터미널 UI, q로 종료
throt status    # 같은 내용을 텍스트로
throt doctor    # 진단
```

그다음 스케줄러를 한 단계씩 켠다.

```bash
mkdir -p ~/.config/throt
# 새 파일을 만든다. 이미 파일이 있으면 그 안의 scheduler.mode만 바꾼다
[ -e ~/.config/throt/config.json ] || echo '{"scheduler": {"mode": "observe"}}' > ~/.config/throt/config.json
throt reload     # observe: 할 일을 기록만 하고 실제로는 아무것도 하지 않는다
throt events -f  # 에이전트 빌드끼리 슬롯을 다툴 때 내리는 결정을 지켜본다
```

결정이 적절해 보이면 `"mode": "enforce"`로 바꾸고 `throt reload`를 다시 실행한다. 이제 한도를 넘는 무거운 작업은 슬롯이 빌 때까지 일시 정지된다. `throtd`를 멈추면 일시 정지한 작업을 모두 재개한다.

로그인할 때 `throtd`를 자동으로 띄우려면 [로그인 시 자동 실행](https://github.com/cfcromn/Throt/blob/main/docs/GUIDE.ko.md#로그인-시-자동-실행)을, 다른 설치 방법과 `throt update`는 [설치와 업데이트](https://github.com/cfcromn/Throt/blob/main/docs/GUIDE.ko.md#설치와-업데이트)를 본다.

## 에이전트 연결

```bash
throt setup claude-code --write   # Claude Code: 빈 슬롯을 기다리는 훅과 MCP 서버
throt setup codex --write         # Codex: MCP 서버와 AGENTS.md 안내문
```

둘 다 설정에 내용을 추가하기만 하고, 바꾸는 파일마다 `.throt-backup`을 남긴다. `--write`를 빼면 붙여 넣을 내용만 출력한다. 다른 에이전트라면 무거운 명령 앞에 `throt run --`을 붙인다.

```bash
throt run -- ./gradlew test   # 슬롯이 빌 때까지 기다렸다가 명령을 그대로 실행한다
```

자세한 내용: [Claude Code 훅과 MCP](https://github.com/cfcromn/Throt/blob/main/docs/GUIDE.ko.md#코딩-에이전트-mcp-claude-code-훅-codex), [`throt run`](https://github.com/cfcromn/Throt/blob/main/docs/GUIDE.ko.md#시작-전에-기다리기-throt-run), [Gradle, Maven, Docker](https://github.com/cfcromn/Throt/blob/main/docs/GUIDE.ko.md#gradle-maven-docker).

## 명령어

| 명령어 | 하는 일 |
|---|---|
| `throt` | 터미널 UI. `throt -ko`는 한국어로 보여 준다. |
| `throt status` | 압력, 리소스, 에이전트, 무거운 작업, 스케줄러 상태. |
| `throt status PID` | 무거운 작업이 실행 중인지, 일시 정지됐는지, 대기 중인지와 그 이유. |
| `throt status --stats` | 에이전트별 CPU 시간, 최대 메모리, 무거운 작업 수, 기다린 시간. |
| `throt status --idle` | 메모리 순으로 정렬한 에이전트 세션과 유휴로 보이는 세션. |
| `throt usage` | 에이전트 세션, 프로젝트, 시간대별 토큰과 활동 시간. |
| `throt events [-f]` | 최근 데몬 이벤트. `-f`는 새 이벤트를 계속 보여 준다. |
| `throt pause PID` / `throt resume PID` | 내 에이전트의 무거운 작업을 일시 정지하거나 재개한다. |
| `throt run -- CMD` | 무거운 작업 슬롯이 빌 때까지 기다렸다가 `CMD`를 실행한다. |
| `throt config check` / `show` / `reload` | 설정 파일을 검사하거나, 보여 주거나, 적용한다. |
| `throt doctor` | 버그 리포트에 그대로 붙여도 되는 진단 정보. |
| `throt update` | 더 새로운(또는 이전) 릴리스를 설치한다. |

모든 명령어, 플래그, 종료 코드는 [가이드](https://github.com/cfcromn/Throt/blob/main/docs/GUIDE.ko.md#명령어)에 있다.

## 설정

설정 파일은 없어도 된다. 위치는 `~/.config/throt/config.json`이다.

```json
{
  "profile": "balanced",
  "scheduler": { "mode": "enforce", "heavy_limit": 3, "adaptive": false, "per_agent_limit": 1 }
}
```

| `scheduler.mode` | 동작 |
|---|---|
| `off` (기본값) | 관찰만 한다. |
| `observe` | 할 일을 기록만 하고 실제로는 아무것도 하지 않는다. |
| `enforce` | 한도를 넘는 새 무거운 작업을 일시 정지하고, 슬롯이 비면 재개한다. |

| 프로필 | 무거운 작업 한도 |
|---|---|
| `performance` | CPU 수/2로 고정. |
| `balanced` (기본값) | CPU 수/4에서 시작해, 머신이 버티는 동안 늘어난다. |
| `cool` | 1. 위험(critical) 압력에서는 작업 하나를 일시 정지할 수 있다. |

`throt config check`로 파일을 검사하고, `throt reload`로 재시작 없이 적용한다. 전체 설정 키: [설정](https://github.com/cfcromn/Throt/blob/main/docs/GUIDE.ko.md#설정).

## 안전성

- **제어하기 전에 관찰한다.** 스케줄러는 기본적으로 꺼져 있다. 처음에는 `observe` 모드로 켠다.
- **죽이지 않는다.** Throt는 프로세스를 일시 정지하고 재개할 뿐이다. 대상도 내 에이전트의 무거운 작업뿐이고, 매번 PID, 시작 시각, 소유자를 확인한 뒤에 손댄다.
- **실패해도 막지 않는다(fail open).** `throtd`가 멈추거나 죽어도 에이전트는 계속 돈다. 정상적으로 멈추면 일시 정지한 작업을 모두 재개한다. 비정상 종료했을 때는 일시 정지된 작업이 `throtd`를 다시 시작할 때까지 멈춰 있다가, 디스크에 남긴 기록을 보고 재개된다.
- **이유를 남긴다.** 대기열에 넣거나, 일시 정지하거나, 재개할 때마다 이유가 담긴 이벤트가 남는다. `throt status PID`로 확인할 수 있다.
- **로컬에서만 동작한다.** 텔레메트리는 없다. 네트워크에 접근하는 것은 사용자가 직접 실행한 `throt update`뿐이다. 실행 파일 이름만 읽고 프로세스 인자는 읽지 않으며, `throt usage`도 에이전트 로그에서 토큰 수와 시각만 가져간다.

Throt는 코딩 에이전트도, 컨테이너 오케스트레이터도, 클라우드 스케줄러도 아니다. Docker VM 안의 컨테이너처럼 Throt가 볼 수 없는 것은 [알려진 제약](https://github.com/cfcromn/Throt/blob/main/docs/GUIDE.ko.md#알려진-제약)에 정리돼 있다.

## 문서

- [가이드](https://github.com/cfcromn/Throt/blob/main/docs/GUIDE.ko.md): 설치와 업데이트, 모든 명령어, 터미널 UI, 설정, [문제 해결](https://github.com/cfcromn/Throt/blob/main/docs/GUIDE.ko.md#문제-해결)
- [아키텍처](https://github.com/cfcromn/Throt/blob/main/docs/ARCHITECTURE.md): 스케줄러, 프로세스 제어, 벤치마크, [호환성 정책](https://github.com/cfcromn/Throt/blob/main/docs/ARCHITECTURE.md#compatibility) (영문)
- [보안과 개인정보](SECURITY.md) · [기여하기](CONTRIBUTING.md) · [변경 기록](CHANGELOG.md) (영문)

**상태: 1.0 릴리스 후보**(v1.0.0-rc.2). macOS와 Linux를 지원한다. 문서화된 동작은 1.x 안에서 깨지지 않는다.

## 라이선스

[MIT](LICENSE)
