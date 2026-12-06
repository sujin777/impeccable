<div align="center">

# Impeccable (한국어판)

**AI 에이전트로 개발할 때 결과물의 디자인·UX 완성도를 끌어올리는 공식 스킬 & 감지기(Detector)**

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/Version-4.13.1-black.svg)](package.json)
[![Repository](https://img.shields.io/badge/GitHub-sujin777%2Fimpeccable-181717?logo=github)](https://github.com/sujin777/impeccable)

[빠른 시작](#-빠른-시작) · [24개 명령어](#-24개-명령어) · [감지기(Detector)](#-감지기detector-실행-방법) · [설치 가이드](#-설치-방법) · [공식 문서](https://impeccable.style/docs)

</div>

---

AI 코딩 에이전트 내부에서 **Impeccable**은 흔한 AI 스타일의 템플릿(slop)을 제거하고, 기존 UI를 개선하며, 새로운 화면을 설계하고, `critique`와 `audit`으로 결과를 검증합니다.

> [!TIP]
> **지원 도구**: Claude Code, Cursor, Codex CLI, GitHub Copilot, Devin, Replit Agent, Gemini CLI, Grok Build, OpenCode, **Google Antigravity**, Kiro, Trae, Rovo Dev, Qoder, Mistral Vibe, Pi, Hermes Agent, DeepSeek Harness, Veto, Muse

---

## ✨ 왜 Impeccable인가요?

별도 가이드 없이 AI 에이전트에게 화면을 요청하면 항상 비슷한 결과물이 나옵니다 — *어디에나 쓰이는 Inter 폰트, 보라색-파란색 그라데이션, 카드 안에 또 카드를 넣는 구조, 컬러 배경 위의 회색 텍스트, 모든 제목 위의 둥근 아이콘 타일.*

| Impeccable 미적용 | Impeccable 적용 |
|---|---|
| ![Impeccable 미적용 예시](https://github.com/pbakaus/impeccable/raw/main/docs/images/readme-without.webp) | ![Impeccable 적용 예시](https://github.com/pbakaus/impeccable/raw/main/docs/images/readme-with.webp) |

- **🎯 정확한 방향 지시**: 모호한 요청 대신 `/impeccable bolder the pricing cards`처럼 구체적인 플레이북을 특정 대상에 적용합니다.
- **📊 점수 기반 리뷰어**: `critique`는 사용성 휴리스틱으로 디자인을 채점하고, `audit`은 접근성·성능·테마·반응형을 P0(차단)~P3(다듬기)로 진단합니다.
- **🔍 62개 정적 슬롭 감지기**: LLM이나 API 키 없이도 과용된 패턴, 좁은 패딩, 건너뛴 제목 계층 등을 자동으로 잡아냅니다.

---

## 🚀 빠른 시작

프로젝트 루트에서 아래 명령어를 실행하세요:

```bash
npx impeccable install
```

사용 중인 코딩 도구에 필요한 스킬과 훅을 자동으로 설치합니다. 별도 계정이 필요하지 않습니다.

설치 후 사용 중인 코딩 도구를 다시 불러온 다음, 에이전트 채팅창에서 아래 명령어로 프로젝트 컨텍스트를 초기화하세요:

```text
/impeccable init
```

> [!NOTE]
> Codex에서는 `/impeccable init` 대신 `$impeccable init`을 사용하세요.

---

## 🛠 동작 방식

1. **초기화 (`/impeccable init`)**: 코드를 분석하고 꼭 필요한 질문만 거쳐 `PRODUCT.md`를 생성합니다. 이후 모든 명령어가 이 파일을 기준으로 동작합니다.
2. **디자인 시스템 문서화 (`/impeccable document`)**: 기존 UI 토큰과 스타일을 `DESIGN.md`로 정리합니다.
3. **명령어 + 대상 지정**: 전체 페이지보다 특정 섹션을 좁혀서 요청할수록 품질이 높아집니다.

```text
/impeccable critique the onboarding flow
/impeccable quieter the landing page
/impeccable polish settings
/impeccable harden checkout
```

자주 쓰는 명령어는 `/impeccable pin audit`으로 고정해 `/audit` 단축키로 바로 실행할 수 있습니다.

### 📋 24개 명령어

| 분류 | 명령어 |
|---|---|
| **방향 조정 (Steer)** | `bolder` 안전한 디자인을 대담하게 · `quieter` 과한 디자인을 차분하게 · `distill` 불필요한 요소 제거 · `colorize` 무채색 UI에 색감 부여 · `typeset` 폰트/계층/크기 정리 · `layout` 여백과 리듬 정렬 · `animate` 전환/인터랙션 피드백 추가 · `delight` 개성 추가 · `overdrive` 셰이더·스프링 물리·스크롤 효과 적용 |
| **검토 (Review)** | `critique` 점수 기반 UX 리뷰 · `audit` 기술적 품질 리포트 |
| **마무리 (Finish)** | `polish` 출시 전 최종 다듬기 · `harden` 오류·다국어·오버플로·엣지케이스 보강 · `clarify` 불명확한 문구 개선 · `adapt` 화면 크기 및 기기 대응 · `optimize` 로딩·렌더링 성능 개선 · `onboard` 첫 실행 흐름 및 빈 상태 디자인 |
| **실시간 반복 (Iterate live)** | `live` 브라우저에서 요소를 선택해 변형안 실시간 교체 · `generate` 수동 선택 없이 지정 요소의 변형안 생성 |
| **기획 및 설정 (Plan & Setup)** | `shape` 코딩 전 UX 설계 · `init` `PRODUCT.md` 생성 · `document` `DESIGN.md` 생성 · `extract` 반복 패턴을 디자인 시스템으로 추출 |

> [!IMPORTANT]
> **라이브 모드 (`/impeccable live`)**: 로컬 개발 서버(Vite, Next.js, SvelteKit, Astro, Nuxt, HTML)에 오버레이를 띄워 요소를 클릭하고 변형안을 실시간 교체·반영할 수 있습니다. 반드시 로컬 환경에서만 사용하세요.

---

## 🔍 감지기(Detector) 실행 방법

### 1. 에이전트 내부 디자인 훅
에이전트가 UI 파일을 수정할 때마다 자동으로 스캔하여 작업 완료 전 피드백을 전달합니다. (지원: Claude Code, Cursor, Codex, GitHub Copilot, Grok Build, Hermes Agent)

### 2. CLI / CI 파이프라인
```bash
npx impeccable detect src/                         # 소스 디렉토리 스캔
npx impeccable detect https://example.com          # 렌더링된 페이지 스캔 (Chrome/Edge)
npx impeccable detect --json .                     # JSON 리포트 출력
npx impeccable detect --github src/                # GitHub Actions 어노테이션
npx impeccable detect --sarif src/                 # SARIF 2.1.0 코드 스캔 업로드용
npx impeccable detect --list-rules                 # 전체 62개 규칙 목록 확인
npx impeccable detect --report-unused-ignores src/ # 불필요한 예외 주석 탐지
```

- 종료 코드 `2`: 위반 사항 발견 / `1`: 스캔 실패 / `0`: 통과
- 특정 파일 예외: `<!-- impeccable-disable overused-font: exported brand doc -->`

### 3. Chrome 확장 프로그램
[Impeccable Chrome Extension](https://chromewebstore.google.com/detail/impeccable/bdkgmiklpdmaojlpflclinlofgjfpabf)으로 실행 중인 웹페이지 위에 결과를 바로 오버레이할 수 있습니다.

---

## 📦 설치 방법

```bash
npx impeccable install
```

설치 프로그램이 사용 중인 코딩 도구를 자동으로 감지하고, 프로젝트 단위 또는 전역 설치 여부와 디자인 훅(Design Hook) 설치 여부를 묻습니다. 훅 설치를 수락한 뒤 도구를 재실행하세요. 기존 설치를 업데이트할 때는 `npx impeccable update`를 실행합니다.

스크립트 자동화 시에는 옵션을 직접 지정할 수 있습니다:

```bash
# 특정 도구 및 범위 지정 설치
npx impeccable install --providers=claude,codex,cursor --scope=project

# 전역(사용자 레벨) 설치
npx impeccable install -y --global
```

> [!NOTE]
> `npx` 실행에만 Node가 필요하며, 실제 스킬 엔진 바이너리는 `~/.impeccable/bin/`에 자동으로 준비됩니다.

<details>
<summary><b>플러그인 방식 설치 (Claude Code / VS Code Copilot / Grok Build)</b></summary>

- **Claude Code**: `/plugin marketplace add pbakaus/impeccable` 실행 후 `/plugin`에서 설치
- **VS Code Copilot**: [Marketplace](https://marketplace.visualstudio.com/items?itemName=renaissance-geek.impeccable) 또는 `code --install-extension renaissance-geek.impeccable` (훅 미포함)
- **Grok Build**: `grok plugin install pbakaus/impeccable#plugin --trust`

</details>

<details>
<summary><b>Git 서브모듈로 팀 버전 고정</b></summary>

```bash
git submodule add https://github.com/pbakaus/impeccable vendor/impeccable
npx impeccable link --source=vendor/impeccable --providers=claude,cursor
```

</details>

<details>
<summary><b>Node 없이 수동 복사 설치 (도구별 경로 표)</b></summary>

| 도구 | 저장소 내 폴더 | 전역 스킬 폴더 |
|---|---|---|
| Claude Code | `.claude/` | `~/.claude/skills/` |
| Cursor | `.cursor/` | |
| Codex CLI, Replit Agent | `.agents/` | `~/.agents/skills/` |
| Devin | `.devin/` | `${XDG_CONFIG_HOME:-$HOME/.config}/devin/skills/` |
| GitHub Copilot | `.github/` | |
| Gemini CLI | `.gemini/` | |
| Google Antigravity | `.agent/` | `~/.gemini/config/skills/` |
| OpenCode | `.opencode/` | |
| Grok Build | `.grok/` | `~/.grok/skills/` |
| Hermes Agent | `.hermes/` | `${HERMES_HOME:-$HOME/.hermes}/skills/` |
| DeepSeek Harness | `.dsh/` | `${DSH_HOME:-$HOME/.dsh}/skills/` |
| Pi | `.pi/` | |
| Qoder | `.qoder/` | `~/.qoder/skills/` |
| Rovo Dev | `.rovodev/` | `~/.rovodev/skills/` |
| Mistral Vibe | `.vibe/` | `~/.vibe/skills/` |
| Trae / Trae China | `.trae/` / `.trae-cn/` | `~/.trae/skills/` / `~/.trae-cn/skills/` |
| Muse | `workspace/` | `~/workspace/custom-skills/` |

</details>

---

## 📁 프로젝트 파일 및 `.gitignore`

`PRODUCT.md`, `DESIGN.md`, `.impeccable/config.json`, `.impeccable/design.json`, `.impeccable/surfaces/*.md`, `.impeccable/critique/ignore.md`는 팀 공유를 위해 Git에 커밋하고, 임시 상태 파일은 제외하세요.

<details>
<summary><b><code>.gitignore</code> 권장 설정 펼치기</b></summary>

```gitignore
# impeccable-ignore-start
**/.impeccable/config.local.json
**/.impeccable/hook.cache.json
**/.impeccable/hook.pending.json
**/.impeccable/*.png
**/.impeccable/review/
**/.impeccable/questions/
**/.impeccable/live/server.json
**/.impeccable/live/sessions/
**/.impeccable/live/previews/
**/.impeccable/live/annotations/
**/.impeccable/live/cache/
**/.impeccable/live/manual-edit-apply-transaction.json
**/.impeccable/live/manual-edit-events.jsonl
**/.impeccable/live/manual-edit-evidence/
**/.impeccable/live/pending-manual-edits.json
**/.impeccable/live/deferred-svelte-component-accepts.json
**/.impeccable/live/*.png
# impeccable-ignore-end
```

</details>

---

## 📄 라이선스 및 출처

- **라이선스**: Apache 2.0 ([LICENSE](LICENSE))
- **원격 저장소**: `https://github.com/sujin777/impeccable.git` (Upstream: [pbakaus/impeccable](https://github.com/pbakaus/impeccable))
- **문제 해결**: 설정 점검이 필요할 때 `/impeccable doctor` 실행
- **원격 분석 비활성화**: `npx impeccable telemetry off` 또는 `DO_NOT_TRACK=1`

---

<div align="center">
Created by <a href="https://www.paulbakaus.com">Paul Bakaus</a> · Maintained at <a href="https://github.com/sujin777/impeccable">sujin777/impeccable</a>
</div>
