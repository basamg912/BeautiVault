---
type: map
up:
  - "[[Home]]"
tags:
---
# Vault 사용 설명서

시작점은 **[[Home]]** 입니다.

## 구조 원칙
폴더는 **주제가 아니라 노트의 성격**만 구분합니다. 주제 계층은 `up` 속성으로 만듭니다.

| 폴더 | 용도 |
|---|---|
| `Home.md` | 최상위 대시보드 |
| `Maps/` | 주제 허브(MOC). `up` 으로 서로 연결되어 트리를 이룸 |
| `Notes/` | 모든 개별 노트 (평평하게 한 폴더) |
| `Inbox/` | 분류 전 임시 캡처 |
| `Journal/` | 데일리 노트 |
| `Templates/` | Templater 템플릿 |
| `Bases/` | `Vault.base` — 모든 목록/표 뷰의 단일 출처 |
| `Attachments/` | 이미지·PDF 등 첨부 |
| `Flashcards/` | Spaced Repetition 카드 |
| `Boards/` | Kanban 보드 |
| `Excalidraw/`, `Archive/` | 그림 / 보관 |

## 속성(Property) 스키마
```yaml
type: map | note | source | problem | journal
up:   ["[[상위 주제]]"]      # 계층의 유일한 연결선
tags: []
status: seed | growing | done
created: YYYY-MM-DD
```
선택 속성: `week`, `citekey`/`year`/`authors`(논문), `platform`/`difficulty`/`solved`(문제풀이), `desc`/`icon`(주제 허브)

## 새 노트 만들기
Templater 템플릿을 고르면 → 상위 주제를 고르는 창이 뜨고 → 제목/속성이 채워진 뒤 → 알맞은 폴더로 **자동 이동**합니다.

- `새 노트 (New Note)` · `새 논문 (New Paper)` · `새 문제풀이 (New Problem)` → `Notes/`
- `새 주제 (New Map)` → `Maps/`
- 데일리 노트는 `Journal/` 에서 자동 적용

## 탐색
모든 허브 노트는 `![[Vault.base#하위 주제]]` 와 `![[Vault.base#하위 노트]]` 두 줄만 embed 합니다.
쿼리를 고치고 싶으면 **`Bases/Vault.base` 한 곳만** 수정하면 모든 허브에 반영됩니다.
