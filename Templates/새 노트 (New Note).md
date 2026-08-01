<%*
let mf = app.vault.getFolderByPath("Maps");
let maps = mf ? mf.children.filter(f => f.extension === "md").map(f => f.basename) : [];
let parent = maps.length > 0 ? await tp.system.suggester(maps, maps, false, "상위 주제 선택 (Esc = 미분류)") : null;
if (!parent) parent = "Inbox";
let title = tp.file.title;
if (title.startsWith("Untitled") || title.startsWith("무제")) {
	title = await tp.system.prompt("노트 제목", parent + " " + tp.date.now("YYYY-MM-DD")) || title;
}
-%>
---
type: note
up:
  - "[[<% parent %>]]"
tags:
status: seed
created: <% tp.file.creation_date("YYYY-MM-DD") %>
---
# <% title %>

## 핵심 키워드


## 내용


## 정리

<%* await tp.file.move("/Notes/" + title); -%>
