<%*
let mf = app.vault.getFolderByPath("Maps");
let maps = mf ? mf.children.filter(f => f.extension === "md").map(f => f.basename) : [];
let defaultParent = maps.includes("Coding Test") ? "Coding Test" : null;
let parent = maps.length > 0 ? await tp.system.suggester(maps, maps, false, "상위 주제 선택 (Esc = 미분류)") : null;
if (!parent) parent = defaultParent || "Inbox";
-%>
---
type: problem
up:
  - "[[<% parent %>]]"
tags:
status: seed
created: <% tp.file.creation_date("YYYY-MM-DD") %>
platform:
difficulty:
solved: false
---
# <% tp.file.title %>

## 문제


## 접근


## 코드
```python

```

## 회고

<%* await tp.file.move("/Notes/" + tp.file.title); -%>
