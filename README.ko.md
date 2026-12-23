<div align="center">

# agents-md-memory

### AI 도구를 바꿔도 프로젝트를 다시 설명하지 않아요

Claude Code, Codex, Antigravity가 프로젝트 기억을 함께 쓰게 하는 `AGENTS.md` 한 장입니다.<br>
마크다운과 `grep`만 씁니다. 설치도, 서버도, 벡터 DB도 없습니다.

![Markdown](https://img.shields.io/badge/형식-Markdown-2f6bff?style=for-the-badge&logo=markdown&logoColor=white)
![설치](https://img.shields.io/badge/설치-없음-12935b?style=for-the-badge)
![검색](https://img.shields.io/badge/검색-grep-ef6617?style=for-the-badge)
![언어](https://img.shields.io/badge/언어-EN%20%7C%20KO-654ff0?style=for-the-badge)

[English](README.md) · **한국어**

[작동 방식](#작동-방식) · [시작하기](#시작하기) · [실제 모습](#실제-모습) · [설계 원칙](#설계-원칙) · [한계](#한계)

</div>

## 왜 만들었나요

Claude Code로 하던 일을 Codex로 이어서 하면, 새 도구는 무엇을 했고 무엇을 정했고 무엇이 실패했는지 모릅니다. 그래서 처음부터 다시 설명하거나, 같은 실수를 또 보게 됩니다.

이 지침은 어떤 도구든 같은 방식으로 세션을 시작하고 끝내게 합니다. 기록은 특정 도구 안이 아니라 프로젝트 폴더에 남습니다.

| 없을 때 | 있을 때 |
| --- | --- |
| 도구마다 자기만 아는 메모리를 따로 가집니다 | 모든 도구가 같은 `memory/` 폴더를 읽습니다 |
| 새 세션마다 상황을 다시 설명합니다 | AI가 지난 세션부터 보고합니다 |
| 이미 정한 일을 또 논의합니다 | 결정이 번호, 이유, 버린 대안과 함께 남습니다 |
| "완료"가 테스트도 안 한 상태일 수 있습니다 | 확인된 것과 미확인을 나눠 적습니다 |

## 작동 방식

```mermaid
flowchart LR
    A[Claude Code] --> M
    B[Codex] --> M
    C[Antigravity] --> M
    M[("memory/")] --> S[STATUS.md]
    M --> D[decisions.md]
    M --> H[history.md]
```

| 파일 | 담는 내용 | 쓰는 방식 |
| --- | --- | --- |
| `STATUS.md` | 현재 상태, 남은 일, 막힌 곳 | 저장할 때마다 새로 씁니다 |
| `decisions.md` | 확정된 결정과 이유, 버린 대안 | `D-001`, `D-002` 순으로 끝에만 추가합니다 |
| `history.md` | Git 기록만으로 알기 어려운 작업 결과 | 한 항목에 한 줄씩 끝에만 추가합니다 |

1. **시작:** AI가 `STATUS.md`를 읽고 실제 파일, Git 상태와 비교한 뒤, 다른 일보다 먼저 보고합니다.
2. **작업:** 예전 기록은 태그, 경로, 오류 코드로 검색해서 최근 몇 개만 읽습니다.
3. **종료:** 바뀐 내용만 저장합니다. 바뀐 게 없으면 아무것도 쓰지 않습니다.

`memory/` 폴더는 AI가 처음 기록할 때 만듭니다.

## 시작하기

**1. 프로젝트 루트에 파일 두 개를 복사합니다.** 이미 `AGENTS.md`나 `CLAUDE.md`가 있다면 아래 명령이 덮어쓰므로 실행하지 말고, 내용을 직접 합치세요.

PowerShell

```powershell
$base = 'https://raw.githubusercontent.com/kr-arba-ai/agents-md-memory/main/template/ko'
Invoke-WebRequest -UseBasicParsing "$base/AGENTS.md" -OutFile AGENTS.md
Invoke-WebRequest -UseBasicParsing "$base/CLAUDE.md" -OutFile CLAUDE.md
```

Bash

```bash
base=https://raw.githubusercontent.com/kr-arba-ai/agents-md-memory/main/template/ko
curl -fsSL "$base/AGENTS.md" -o AGENTS.md
curl -fsSL "$base/CLAUDE.md" -o CLAUDE.md
```

**2. `AGENTS.md` 위쪽의 프로젝트 설정을 채웁니다.**

```markdown
- 저장소 종류: 공개
- 빌드·테스트·실행 명령: cargo build / cargo test / cargo run
- 건드리지 말 것: .env, 배포 설정
- 구조 문서: docs/ARCHITECTURE.md
```

템플릿의 이 줄들에 있는 괄호 안 설명은 지우지 마세요. 그 설명도 AI에게 주는 규칙입니다.

**3. 그 폴더에서 AI 도구를 열고** 작은 작업을 하나 시켜 봅니다. 지난 세션, 지금 상태, 남은 일을 먼저 보고하면 제대로 적용된 것입니다.

| 도구 | 지침을 읽는 방법 |
| --- | --- |
| Codex, Antigravity | `AGENTS.md`를 바로 읽습니다 |
| Claude Code | `CLAUDE.md`를 읽고, 그 안의 `@AGENTS.md` 한 줄로 지침을 불러옵니다 |
| 로컬 모델 | `AGENTS.md`를 읽는 에이전트 도구로 실행할 때만 적용됩니다 |

## 실제 모습

세션을 시작할 때 나오는 보고:

```text
지난 세션: src/session.rs의 세션 만료 처리 수정 (Codex)
지금 상태: 단위 테스트 3개 통과. 재접속 시 세션 복원은 미확인
남은 일: tests/session.rs에 재접속 테스트 추가
막힌 곳: 없음
```

결정 기록:

```markdown
## D-002 | 2026-12-23 | #storage #db | 저장소를 PostgreSQL 하나로 통일
- 이유: 데이터베이스가 하나면 백업과 운영이 쉽다
- 버린 대안: SQLite와 별도 벡터 DB. 관리할 저장소가 둘이 된다
- 대체: D-001
```

작업 이력:

```text
2026-12-23 14:30 KST / Codex | #redis #session | 세션 만료 처리 수정 | src/session.rs | 단위 테스트 3개 통과 | 미확인: 재접속 시 세션 복원
```

## 설계 원칙

- **텍스트 파일만 씁니다.** 모든 기록을 편집기에서 읽고, 고치고, 지울 수 있습니다. 따로 실행하거나 옮길 것이 없습니다.
- **조금만 읽습니다.** 첫 조회는 파일마다 최근 5개까지입니다. 이력이 길어져도 컨텍스트를 채우지 않습니다.
- **기록은 명령이 아닙니다.** 파일에 남은 일이 있어도 사용자가 요청하지 않으면 실행하지 않습니다.
- **메모보다 실제 파일이 우선입니다.** 기록과 실제가 다르면 차이를 보고하고, 기록에 맞추려고 파일을 되돌리지 않습니다.
- **한 번에 한 도구만 씁니다.** 병렬로 도는 도구, 서브에이전트, 연결된 worktree는 읽기만 합니다.
- **"멈춰"는 바로 멈추라는 뜻입니다.** 마지막 저장도 하지 않고 즉시 멈춥니다.
- **공개 저장소를 고려했습니다.** 첫 저장 전에 Git이 `memory/`를 제외하는지 확인합니다. 이미 추적 중이면 멈추고 알립니다.
- **윈도우에서도 씁니다.** UTF-8, BOM, PowerShell의 `Select-String` 사용법까지 담았습니다.

## 한계

- 지침일 뿐 강제 장치가 아닙니다. 도구가 규칙을 놓칠 수 있으니 기록을 확인하세요.
- 한 도구만 쓰는 규칙은 충돌을 대부분 막지만, 파일 잠금은 아닙니다.
- 공개 저장소에서는 `memory/`가 Git에 올라가지 않습니다. 백업되거나 다른 PC와 공유되지 않으니 직접 복사해야 합니다.
- 한 프로젝트에서는 한 언어판만 쓰세요. 두 판은 검색 패턴과 시각 표기가 다릅니다. 한국어판은 한국 시각(KST)으로, 영어판은 PC 시각과 UTC 차이로 적습니다.
- Bash 검색 예시는 실행해서 확인했습니다. PowerShell 예시는 아직 확인하지 못했습니다.

## 저장소 구조

```text
agents-md-memory/
├── README.md
├── README.ko.md
├── LICENSE
└── template/
    ├── en/
    │   ├── AGENTS.md
    │   └── CLAUDE.md
    └── ko/
        ├── AGENTS.md
        └── CLAUDE.md
```

지침이 이 저장소 자체에 적용되지 않도록 `template/` 아래에 두었습니다.

## 라이선스

[MIT](LICENSE)
