<%*
// Give the note a timestamp name, but only if it's still unnamed
if (tp.file.title.startsWith("Untitled")) {
  await tp.file.rename("Fleeting-" + tp.date.now("YYYY-MM-DD HHmmss"));
}
-%>
---
tags:
  - fleeting
maturity: baby
status: active
created: <% tp.date.now("YYYY-MM-DDTHH:mm:ssZ") %>
updated_count: 0
updated: <% tp.date.now("YYYY-MM-DDTHH:mm:ssZ") %>
viewed: <% tp.date.now("YYYY-MM-DDTHH:mm:ssZ") %>
description: Quick capture note

---

