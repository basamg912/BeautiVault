<%*
let mf = app.vault.getFolderByPath("Maps");
let maps = mf ? mf.children.filter(f => f.extension === "md").map(f => f.basename) : [];
let choices = ["Home", ...maps];
let parent = maps.length > 0 ? await tp.system.suggester(choices, choices, false, "상위 주제 선택") : "Home";
if (!parent) parent = "Home";
-%>
---
type: map
up:
  - "[[<% parent %>]]"
tags:
desc:
icon:
cssclasses:
  - hide_properties
created: <% tp.file.creation_date("YYYY-MM-DD") %>
---
### ⬆ 상위 : [[<% parent %>]]

## 하위 주제 (Sub-topics)
![[Vault.base#하위 주제]]

## 노트 (Notes)
![[Vault.base#하위 노트]]

## 할 일 (Tasks)
```tasks
not done
path does not include Templates
description includes [[template - daily notes]]
hide backlink button
```

<%* await tp.file.move("/Maps/" + tp.file.title); -%>
