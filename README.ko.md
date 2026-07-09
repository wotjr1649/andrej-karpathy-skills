# Karpathy-Inspired Codex Skills

[English](./README.md) | 한국어

이 포크는 Andrej Karpathy 스타일의 코딩 에이전트 지침을 Codex에서 바로 사용할 수 있도록 정리한 저장소입니다. 핵심 목표는 명확합니다. 코딩 전에 멈춰 생각하고, 추측성 추상화를 줄이고, 필요한 부분만 수정하며, 검증 없이 완료를 주장하지 않게 만드는 것입니다.

## 포함된 구성

- `AGENTS.md`: Codex가 저장소 단위로 읽을 프로젝트 지침입니다.
- `skills/karpathy-guidelines/SKILL.md`: Codex 호환 skill로 재사용할 수 있는 지침입니다.
- `.codex-plugin/plugin.json`: skill 디렉터리를 노출하는 Codex 플러그인 매니페스트입니다.
- `CLAUDE.md`, `.claude-plugin/`: Claude 사용자를 위해 유지합니다.

이 포크는 의도적으로 hooks, MCP 서버, 백그라운드 프로세스, credential 흐름, 설치 스크립트, telemetry, data collection을 추가하지 않습니다. 플러그인을 더 쉽게 검토할 수 있고 보안 표면도 작게 유지됩니다.

이 저장소는 비공식 커뮤니티 포크입니다. Andrej Karpathy, OpenAI, Anthropic, 또는 업스트림 유지보수자가 공식 승인하거나 보증한 프로젝트가 아닙니다.

## Codex 설치 방법

### 옵션 A: 저장소 지침

Codex가 이 지침을 따르길 원하는 저장소 루트에 `AGENTS.md`를 두면 됩니다. Codex는 저장소 범위의 `AGENTS.md`를 프로젝트 지침으로 읽습니다.

### 옵션 B: Skill 디렉터리

`skills/karpathy-guidelines/SKILL.md`를 직접 사용하거나 `karpathy-guidelines` 디렉터리를 Codex skill 경로로 복사합니다.

- 전역: `$HOME/.agents/skills/karpathy-guidelines`
- 저장소 범위: `.agents/skills/karpathy-guidelines`

### 옵션 C: 로컬 Codex 플러그인 개발

플러그인 매니페스트는 `.codex-plugin/plugin.json`에 있습니다. 로컬 플러그인 개발 시 `skills` 필드는 `./skills/`를 가리키도록 유지합니다.

### 옵션 D: Codex Git 마켓플레이스

이 저장소에는 최소 Codex 마켓플레이스 catalog인 `.agents/plugins/marketplace.json`이 포함되어 있습니다. Git 기반 설치에서 Codex는 이 저장소를 marketplace source로 clone하고, catalog entry를 marketplace root 기준으로 해석합니다. 플러그인 매니페스트가 저장소 루트의 `.codex-plugin/plugin.json`에 있으므로 catalog는 `source.path: "./"`로 저장소 루트를 가리킵니다.

권장 릴리스 흐름:

```text
git tag andrej-karpathy-skills--v1.0.0
git push origin andrej-karpathy-skills--v1.0.0
codex plugin marketplace add wotjr1649/andrej-karpathy-skills --ref andrej-karpathy-skills--v1.0.0
codex plugin add andrej-karpathy-skills@karpathy-skills
```

이 저장소에서 sparse checkout을 쓰려면 `.agents/plugins`, `.codex-plugin`, `skills`가 모두 포함되어야 합니다. 플러그인 source가 저장소 루트이기 때문입니다. 공개 설치 안내에는 tag 또는 고정 commit을 사용하세요. 사용자가 모든 future change를 자동으로 받는 것이 의도된 경우가 아니라면 `main`을 권장 설치 ref로 안내하지 않는 편이 안전합니다.

### 옵션 E: Claude Git 마켓플레이스

Claude Code는 `.claude-plugin/marketplace.json`이 있는 GitHub 저장소를 marketplace로 추가할 수 있습니다.

```text
claude plugin marketplace add wotjr1649/andrej-karpathy-skills@andrej-karpathy-skills--v1.0.0
claude plugin install andrej-karpathy-skills@karpathy-skills
```

설치 후 Claude Code를 재시작하거나 활성 세션에서 `/reload-plugins`를 실행하세요.

공식 참고 문서:

- Codex plugin structure: https://developers.openai.com/codex/plugins/build
- Codex skills: https://developers.openai.com/codex/concepts/customization#skills

## 사용 예시

Codex에게 코드 작성, 리뷰, 리팩터링 중 Karpathy guidelines를 사용하라고 요청하면 됩니다. 가장 좋은 요청은 좁고 검증 가능한 형태입니다.

```text
Use the Karpathy guidelines while implementing this change.
Review this diff for overengineering and unnecessary edits.
Check whether the success criteria and verification are strong enough.
```

## Cross-Agent 메모

`skills/karpathy-guidelines/SKILL.md`를 source of truth로 두고 플랫폼별 파일은 얇은 adapter로 유지합니다.

- Codex: `AGENTS.md`, `.codex-plugin/plugin.json`
- Claude: `CLAUDE.md`, `.claude-plugin/` metadata
- 다른 agent: 해당 agent가 이 파일 형식을 지원한다고 문서화한 경우에만 skill 또는 `AGENTS.md`를 재사용

같은 규칙을 서로 다르게 반복하는 always-on instruction 파일은 피합니다.

## 마켓플레이스 등록 메모

curated 또는 public listing을 먼저 노리기보다 repo 기반 marketplace 배포부터 검증합니다.

1. 플러그인은 instruction-only로 유지합니다. hooks, MCP 서버, 설치 스크립트, credential 흐름, telemetry, data collection을 추가하지 않습니다.
2. MIT 라이선스에 따라 `LICENSE`와 upstream attribution을 유지합니다.
3. 설치 안내에는 release tag를 사용하고, 동작이 바뀌면 plugin version을 올립니다.
4. 공유 전 로컬 manifest를 검증합니다.

```text
claude plugin validate .
```

5. release tag를 push한 뒤 disposable Codex/Claude profile 또는 본인 계정에서 Git 기반 설치 경로를 smoke-test합니다.

```text
codex plugin marketplace add wotjr1649/andrej-karpathy-skills --ref andrej-karpathy-skills--v1.0.0 --json
codex plugin list --available --json
codex plugin add andrej-karpathy-skills@karpathy-skills --json
claude plugin marketplace add wotjr1649/andrej-karpathy-skills@andrej-karpathy-skills--v1.0.0
claude plugin install andrej-karpathy-skills@karpathy-skills
```

이 명령들은 로컬 plugin config를 변경하므로, 테스트 프로필에서 실행하거나 이 Git marketplace를 로컬에 추가하기로 결정한 뒤 실행하세요.

## 유지보수 메모

지침이 바뀌면 다음 파일을 함께 맞춰야 합니다.

- `AGENTS.md`
- `CLAUDE.md`
- `skills/karpathy-guidelines/SKILL.md`
- `.codex-plugin/plugin.json`
- `.claude-plugin/plugin.json`

명확히 검토 가능한 필요가 생기기 전까지 자동화는 추가하지 않는 편이 낫습니다. hooks, MCP 서버, 외부 서비스가 필요해지면 trust boundary, 필요한 권한, 검증 절차를 문서화해야 합니다.

## 현재 개선 백로그

업스트림 저장소를 확인해 보니 Codex 지원, AGENTS 지침, self-checking behavior, multi-agent guidance에 대한 PR이 반복적으로 올라와 있습니다. 이 포크는 먼저 가장 낮은 위험의 기반 작업을 반영합니다.

- Codex 플러그인 메타데이터 추가
- Codex 저장소 지침용 `AGENTS.md` 추가
- Cursor 전용 파일을 Codex 중심 지침으로 교체
- 영어/한국어 README 제공
- hook 기반 강제 적용은 별도 보안 리뷰 전까지 제외

2026-07-09 리뷰 당시 포크에는 열린 GitHub issues 또는 pull requests가 없었습니다. 확인한 Codex/Cursor/plugin 검색어 기준으로 업스트림에는 열린 PR이 많고, 열린 non-PR issue는 없었습니다.

## 출처

Fork: https://github.com/wotjr1649/andrej-karpathy-skills

Upstream: https://github.com/multica-ai/andrej-karpathy-skills

## 라이선스

MIT
