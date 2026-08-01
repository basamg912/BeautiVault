<%*
let mf = app.vault.getFolderByPath("Maps");
let maps = mf ? mf.children.filter(f => f.extension === "md").map(f => f.basename) : [];
let defaultParent = maps.includes("Paper") ? "Paper" : null;
let parent = maps.length > 0 ? await tp.system.suggester(maps, maps, false, "상위 주제 선택 (Esc = 미분류)") : null;
if (!parent) parent = defaultParent || "Inbox";
-%>
---
type: source
up:
  - "[[<% parent %>]]"
tags:
status: seed
created: <% tp.file.creation_date("YYYY-MM-DD") %>
citekey:
year:
authors:
---
# <% tp.file.title %>

## 한 줄 요약


## 문제 정의


## 방법


## 실험 · 결과


## 내 생각 · 연결

<%* await tp.file.move("/Notes/" + tp.file.title); -%>
