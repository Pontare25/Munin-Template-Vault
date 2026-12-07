<%*
// A meeting series: one note for a recurring meeting (a weekly sync, a steering
// group). Its meetings point up: at it; it points up: at one project or Area.
const byName = (a, b) => a.basename.localeCompare(b.basename);
const parents = app.vault.getMarkdownFiles()
  .filter(f => f.path.startsWith("Efforts/"))
  .filter(f => {
    const fm = app.metadataCache.getFileCache(f)?.frontmatter;
    return (fm?.type === "project" && ["backlog", "active", "waiting"].includes(fm?.status))
      || (fm?.type === "area" && fm?.status !== "dropped");
  })
  .sort(byName);
const kindOf = (f) => app.metadataCache.getFileCache(f)?.frontmatter?.type === "area" ? "Area: " : "Project: ";
const upName = await tp.system.suggester(
  parents.map(f => kindOf(f) + f.basename), parents.map(f => f.basename), false,
  "Which project or Area does this series belong to?"
);
const base = tp.file.title.replace(/^MS - /, "");
const name = "MS - " + base;
await tp.file.move("Calendar/Meetings/Meeting series/" + name);
-%>
---
type: meeting-series
date_created: <% tp.date.now("YYYY-MM-DDTHH:mm") %>
date_modified:
up:<% upName ? "\n  - \"[[" + upName + "]]\"" : "" %>
people:
related:
aliases:
  - <% base %>
summary:
---
# <% name %>

Summary: `INPUT[textArea:summary]`

## Purpose

<% tp.file.cursor() %>

%% What the series is for, who attends and how often it meets. %%

## Meetings

%% Every meeting in this series, newest first. A new meeting joins the series when you pick it in the meeting template's series prompt. %%
![[Meetings.base#Project meetings detailed]]

## Log
<% tp.file.include("[[Advanced log template]]") %>
