# Karpathy-Inspired Agent Guidelines

[English](./README.md) | 한국어

이 저장소는 upstream의 Claude 중심 guideline 프로젝트를 비공식으로 fork한 커뮤니티 프로젝트입니다. fork의 목적은 Claude Code 지원을 유지하면서, upstream에 부족했던 Codex 배포 경로를 보강하는 것입니다.

내용 자체는 가볍고 실용적인 코딩 에이전트 행동 지침입니다. 에이전트가 추측을 드러내고, 추상화를 과하게 만들지 않고, 필요한 부분만 수정하며, 검증 없이 완료를 주장하지 않도록 돕습니다.

이 저장소는 Andrej Karpathy, OpenAI, Anthropic, 또는 upstream 유지보수자가 공식 승인하거나 보증한 프로젝트가 아닙니다.

## 이 Fork의 이유

upstream 저장소는 주로 Claude Code 기준으로 설명되어 있습니다. `CLAUDE.md`, Claude plugin 설치 경로, Cursor rule이 핵심입니다. 유용하지만 Codex 사용자를 위한 first-class 설치 표면은 부족합니다.

이 fork는 그 빠진 Codex 경로를 추가합니다.

- Codex 저장소 지침용 `AGENTS.md`
- Codex plugin packaging용 `.codex-plugin/plugin.json`
- GitHub 저장소를 Codex marketplace로 추가할 수 있게 하는 `.agents/plugins/marketplace.json`
- Codex와 Claude 설치 방법을 정리한 영어/한국어 README

Claude 지원도 유지합니다.

- Claude Code project memory용 `CLAUDE.md`
- Claude plugin 설치용 `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`

hooks, MCP 서버, 설치 스크립트, credential 흐름, telemetry, data collection은 포함하지 않습니다.

## Codex 설치

### Git Marketplace 설치

안정적이고 재현 가능한 설치를 위해 release tag를 사용하세요. 아래 예시는 `andrej-karpathy-skills--v1.0.1` tag가 remote에 push된 뒤에 유효합니다. 유지보수자는 release PR을 merge한 뒤 그 merge commit에 tag를 만들고 Git marketplace 설치를 테스트하거나 공지해야 합니다.

```text
codex plugin marketplace add wotjr1649/andrej-karpathy-skills --ref andrej-karpathy-skills--v1.0.1
codex plugin add andrej-karpathy-skills@karpathy-skills
```

plugin 설치 또는 업데이트 후에는 새 Codex thread를 시작해야 새 plugin metadata와 skill이 반영됩니다.

### 저장소 지침으로 사용

특정 저장소에서 항상 이 지침이 적용되길 원하면 `AGENTS.md`를 그 저장소 루트에 복사하세요. Codex는 해당 저장소에서 작업을 시작하기 전에 repo-scoped `AGENTS.md`를 읽습니다.

항상 적용되는 Codex 프로젝트 동작이 필요하면 이 경로를 쓰는 것이 맞습니다.

## Claude Code 설치

### Git Marketplace 설치

Claude Code도 같은 release tag를 사용합니다. 아래 명령 역시 `andrej-karpathy-skills--v1.0.1` tag가 remote에 존재한다고 가정합니다.

```text
claude plugin marketplace add wotjr1649/andrej-karpathy-skills@andrej-karpathy-skills--v1.0.1
claude plugin install andrej-karpathy-skills@karpathy-skills
```

설치 후 Claude Code를 재시작하거나 활성 세션에서 `/reload-plugins`를 실행하세요.

### Project Memory로 사용

특정 Claude Code 프로젝트에서 항상 이 지침이 적용되길 원하면 `CLAUDE.md`를 그 저장소 루트에 복사하세요. Claude Code는 session startup 때 project `CLAUDE.md`를 읽습니다.

항상 적용되는 Claude 프로젝트 동작이 필요하면 이 경로를 쓰는 것이 맞습니다.

## 로딩 방식

두 가지 동작을 구분해야 합니다.

| 표면 | 세션 시작 시 자동 로드? | 용도 |
|---|---:|---|
| `AGENTS.md` | 예. Codex가 repo path에 있는 파일을 읽음 | 항상 적용되는 Codex 프로젝트 지침 |
| `CLAUDE.md` | 예. Claude Code가 repo path에 있는 파일을 읽음 | 항상 적용되는 Claude 프로젝트 지침 |
| Codex plugin skill | 전체 skill은 아님. Codex가 skill metadata를 보고 필요할 때 선택 가능 | 여러 repo에서 재사용하는 workflow/guidance |
| Claude plugin skill | 전체 skill은 아님. Claude가 skill metadata를 보고 관련 있을 때 자동 로드 가능 | 여러 repo에서 재사용하는 workflow/guidance |

즉 plugin 설치가 매 turn마다 전체 지침을 강제로 주입하는 persistent mode는 아닙니다. plugin은 skill을 사용 가능하게 만들고, 모델이 task와 맞다고 판단하면 skill을 호출할 수 있게 합니다. 결정적으로 항상 적용되는 동작이 필요하면 Codex는 `AGENTS.md`, Claude Code는 `CLAUDE.md`를 사용하세요.

## 사용 방법

이 plugin은 일반적인 코딩 요청 중 지침이 관련 있을 때 자동으로 선택되는 것을 목표로 합니다. 특히 코드 작성, 리뷰, 리팩터링, 검증 품질 확인에 적합합니다.

좋은 요청 예시:

```text
Review this diff for overengineering and unnecessary edits.
Implement this change with minimal unrelated edits.
Check whether the verification story is strong enough.
```

일반 사용에서 사용자가 직접 skill을 로드할 필요는 없습니다. 기대한 상황에서 지침이 적용되지 않는다면 요청을 더 구체적으로 쓰거나, project-level `AGENTS.md` / `CLAUDE.md` 경로를 사용하세요.

## 유지보수 메모

지침 동작이 바뀌면 다음 파일을 함께 맞춥니다.

- `AGENTS.md`
- `CLAUDE.md`
- `skills/karpathy-guidelines/SKILL.md`
- `.codex-plugin/plugin.json`
- `.claude-plugin/plugin.json`
- `.claude-plugin/marketplace.json`
- `.agents/plugins/marketplace.json`
- `.agents/plugins/marketplace.json`

Claude는 명시적 plugin version을 `.claude-plugin/plugin.json`에만 둡니다. Claude marketplace entry에서는 `version`을 의도적으로 생략해서 `plugin.json`을 단일 version source로 유지합니다.

릴리스마다 tag를 만듭니다.

```text
git tag andrej-karpathy-skills--v1.0.1
git push origin andrej-karpathy-skills--v1.0.1
```

그 다음 Git 기반 설치 경로를 smoke-test합니다.

```text
codex plugin marketplace add wotjr1649/andrej-karpathy-skills --ref andrej-karpathy-skills--v1.0.1 --json
codex plugin list --available --json
codex plugin add andrej-karpathy-skills@karpathy-skills --json
claude plugin marketplace add wotjr1649/andrej-karpathy-skills@andrej-karpathy-skills--v1.0.1
claude plugin install andrej-karpathy-skills@karpathy-skills
```

이 명령들은 로컬 plugin config를 변경하므로, 테스트 프로필에서 실행하거나 이 Git marketplace를 로컬에 추가하기로 결정한 뒤 실행하세요.

## 출처

- Fork: https://github.com/wotjr1649/andrej-karpathy-skills
- Upstream: https://github.com/multica-ai/andrej-karpathy-skills
- Codex customization: https://developers.openai.com/codex/concepts/customization
- Codex plugin structure: https://developers.openai.com/codex/plugins/build
- Claude Code skills: https://code.claude.com/docs/en/skills
- Claude Code memory: https://code.claude.com/docs/en/memory
- Claude plugin marketplaces: https://code.claude.com/docs/en/plugin-marketplaces

## 라이선스

MIT
