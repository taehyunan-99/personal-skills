# Personal Skills

## 관리 중인 스킬

- [intent](#intent)
- [explain](#explain)
- [explain-visual](#explain-visual)

Node.js 22.20 이상과 Git이 설치된 터미널에서 원하는 스킬과 도구의 명령을 실행하세요. 사용자 계정에 설치되어 모든 프로젝트에서 사용할 수 있습니다. [설치 도구 문서](https://github.com/vercel-labs/skills#install-a-skill)

## [intent](skills/intent/SKILL.md)

구현 전에 사용자가 기대하는 동작을 정리하고, 합의한 내용을 검증 가능한 사례로 남깁니다.

### 설치

**Codex**

```sh
npx --yes skills add taehyunan-99/personal-skills --skill intent --agent codex -g -y
```

**Claude Code**

```sh
npx --yes skills add taehyunan-99/personal-skills --skill intent --agent claude-code -g -y
```

## [explain](skills/explain/SKILL.md)

PR·코드·문서의 핵심을 한 사례의 입력부터 결과까지 따라가며 설명합니다. 특정 수식이나 코드의 동작을 시각적으로 살펴보려면 아래의 `explain-visual`도 설치하세요.

### 설치

**Codex**

```sh
npx --yes skills add taehyunan-99/personal-skills --skill explain --agent codex -g -y
```

**Claude Code**

```sh
npx --yes skills add taehyunan-99/personal-skills --skill explain --agent claude-code -g -y
```

## [explain-visual](skills/explain-visual/SKILL.md)

수식의 입력값을 바꾸거나 코드를 한 줄씩 따라가며 결과를 확인하는 시각 자료를 만듭니다. Claude Code에서는 독립 HTML 파일로 요청할 수 있습니다.

### 설치

**Codex**

```sh
npx --yes skills add taehyunan-99/personal-skills --skill explain-visual --agent codex -g -y
```

**Claude Code**

```sh
npx --yes skills add taehyunan-99/personal-skills --skill explain-visual --agent claude-code -g -y
```
