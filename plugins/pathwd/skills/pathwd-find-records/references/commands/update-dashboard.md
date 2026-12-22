# update-dashboard

Runs with: path_manage_folders_reports(command: "update-dashboard", args: "<flags>") (change).

```
Usage: update-dashboard [options] <dashboard>

Change a dashboard's name, context, title, icon, icon color, child-account
sharing, layout, widgets or data sources (Edit permission on it; not an
inherited one). A layout is sent whole and checked first against every layout
rule (rows 1-6 high with 1-4 panels whose widths add up to 12, each at least 2;
tabs left out or 2-5; a panel's "background": false = Show Background off).
Widgets and data sources are sent as whole lists, checked first with the widget
and data-source rules (every widget in a slot of the layout, its sources fit
and define its values). For one change at a time use update-dashboard-panel,
add-/update-/move-/remove-dashboard-widget and
add-/update-/remove-dashboard-data-source. Saved over the revision it was read
at: if someone else saved since, nothing is saved. Only in accounts with
Dashboards turned on

Arguments:
  dashboard                       Dashboard id or name

Options:
  --name <name>                   New name (unique in the account)
  --context <text>                New context ("" clears it)
  --context-file <path>           Read the new context from a text or markdown
                                  file (instead of --context)
  --show-title                    Store Show Title on (the web app always shows
                                  the dashboard's title and icon; only older
                                  apps read it)
  --no-show-title                 Store Show Title off (older apps then start
                                  with the first row; the web app still shows
                                  the title)
  --icon <name>                   Its icon in the side menu and page title: a
                                  Font Awesome icon name without the fa-
                                  prefix, e.g. chart-line ("" goes back to the
                                  default, grid-2)
  --icon-color <#hex>             Its icon color, #RRGGBB, e.g. #0D47A1 (""
                                  goes back to the account primary color)
  --share-with-child-accounts     Share it with the account's child accounts
                                  (ignored when you can't share)
  --no-share-with-child-accounts  Stop sharing it with the account's child
                                  accounts
  --layout <json>                 The whole new layout, e.g.
                                  {"rows":[{"height":3,"panels":[{"id":"p1","title":"Won","width":6},{"id":"p2","title":null,"width":6,"tabs":[{"id":"t1","title":"Rep"},{"id":"t2","title":"Month"}]}]}]}.
                                  Ids are yours (1-32 letters, digits, - or _),
                                  unique in the dashboard; keep an existing
                                  panel's or tab's id (its widget stays with
                                  it; a widget whose panel or tab is gone is
                                  removed). A tab (or a panel without tabs)
                                  with several widgets has "slots" (their ids,
                                  in order; keep them, or those widgets are
                                  removed) and may have "stack": "horizontal"
                                  (default vertical). One row may have "fill":
                                  true (Fill Available Space: on desktops it
                                  grows to fill the room left below the rows,
                                  never shorter than its height). get-dashboard
                                  --layout-json gives the current one
  --layout-file <path>            Read the whole new layout JSON from a file
                                  (instead of --layout)
  --widgets <json>                The whole new widget list: [{slot_id, name?,
                                  widget_type, config, sources?}], one per
                                  filled slot of the layout (the new one when
                                  --layout is given too). A widget left out is
                                  removed; a sources left out is filled in by
                                  the save (a Folder or Report widget gets a
                                  source of its folder or report).
                                  get-dashboard --widgets-json gives the
                                  current one; add-dashboard-widget /
                                  update-dashboard-widget change one widget
  --widgets-file <path>           Read the whole new widget list JSON from a
                                  file (instead of --widgets)
  --data-sources <json>           The whole new data-source list: [{id, kind
                                  (folder | report_full | report_summary |
                                  custom), name, origin (settings | widget),
                                  config}]. A source left out is removed
                                  (refused while a widget uses it).
                                  get-dashboard --data-sources-json gives the
                                  current one; add-dashboard-data-source /
                                  update-dashboard-data-source change one
  --data-sources-file <path>      Read the whole new data-source list JSON from
                                  a file (instead of --data-sources)
```

## Notes

Changes a dashboard's name, context, title, child-account sharing, layout, or its whole widget and data-source lists. Only what is given changes. For one widget, panel or data source at a time, use `update-dashboard-panel`, `add-/update-/move-/remove-dashboard-widget` and `add-/update-/remove-dashboard-data-source`. Needs Edit on the dashboard (its owner has it), and never works on a dashboard inherited from the parent account.

**Examples**

```
update-dashboard 12 --name "Sales board" --context "For the Monday sales meeting."
update-dashboard 12 --no-show-title
update-dashboard 12 --layout '{"rows":[{"height":1,"panels":[{"id":"p1","title":"Jobs won","width":6},{"id":"p2","title":"Pipeline value","width":6}]},{"height":5,"panels":[{"id":"p3","title":"Pipeline","width":8,"tabs":[{"id":"t1","title":"By milestone"},{"id":"t2","title":"By salesperson"}]},{"id":"p4","title":null,"width":4}]}]}'
update-dashboard Sales --layout-file layout.json
update-dashboard 12 --widgets-file widgets.json --data-sources-file sources.json
```

- The dashboard is a positional argument: its id or name.
- `--show-title` / `--no-show-title`: the stored `show_title`. The web app always shows the dashboard's title and icon (since 2026-12-12), so only older apps read it.
- `--share-with-child-accounts` / `--no-share-with-child-accounts`: whether child accounts get it (ignored when the user can't share).
- `--context ""` clears the context.
- `--layout` / `--layout-file` replace the **whole** layout. Start from `get-dashboard <id> --layout-json`, change it, and send all of it back. The rules, checked before anything is sent:
  - `rows` in display order; each row's `height` is 1 to 6 units: the height of the row's widgets (a unit is 8.25rem on a desktop, so about 4 to 8 units fit on a screen; panel titles and tab bars add to it).
  - Each row has 1 to 4 `panels`; each panel's `width` is at least 2 and a row's widths add up to exactly 12 (6+6, 4+4+4, 3+3+3+3, 8+4, …).
  - A panel's `title` is text or `null` (no title).
  - A panel may have `"background": false` (Show Background off: no white card, its widgets sit on the dashboard's gray); left out = on.
  - A tab (or a panel without tabs) holding several widgets has `slots` (their ids, in stack order) and may have `"stack": "horizontal"` (default vertical).
  - `tabs` is left out (the panel holds one widget) or has 2 to 5 tabs, each with a `title`.
  - Every panel and tab has an `id` (1 to 32 letters, digits, `-` or `_`), unique in the dashboard. Keep an existing panel's or tab's id when it stays; give new ones new ids.
- Widgets stay with their panel or tab id: a layout that keeps the id keeps the widget, and one that drops it removes the widget (the output says how many). A kept widget keeps its settings and data sources; a data source that only a removed widget used goes with it, unless it was added in the dashboard settings.
- `--widgets` / `--widgets-file` and `--data-sources` / `--data-sources-file` replace the **whole** list. Start from `get-dashboard <id> --widgets-json --data-sources-json`, change it, send all of it back. Each widget is `{slot_id, name?, widget_type, config_version?, config, sources?}` in a filled slot of the layout (the new one when `--layout` is given too); each data source is `{id, kind, name, origin, config_version?, config}`. Before sending, the CLI checks the result as the save does: every widget's config, its sources fit its type and define the values it reads, no source left out that a widget uses. A widget left out is removed; `sources` left out is filled by the save (a Folder or Report widget gets a source of its folder or report).
- The save names the revision the command read. If someone saved the dashboard in between (the web app's builder Save, a widget or data source saved from it, which save at once, or another command), nothing is saved and the command says so: look at `get-dashboard` again, then run it again.

**Output:** `Updated dashboard 12 "Sales": title hidden, layout (2 rows), widgets (6), data sources (4); now revision 5` (with `, 1 widget removed with its panel or tab` when the new layout dropped a widget's panel or tab).

**Common errors**

- `--layout: row 1: panel widths must add up to 12 (they add up to 14). Nothing was saved.` (and the other layout rules).
- `widget 1: slot "zz" is not a panel or tab of the layout. Nothing was saved.` (and the other widget and data-source rules).
- `Someone else changed dashboard 12 "Sales" after it was read (revision 4), so nothing was saved. …`
- `Dashboard "X" (30) is inherited from the parent account (…) and can't be changed here; change it in the parent account.`
- `<user> can't change dashboard 12 "Sales" — they don't have Edit permission on it, as in the web app.`
- `… has layout version 3; this PATH CLI only writes up to version 2. …`: the layout was saved by a newer PATH; the other settings can still change.
- `Nothing to change: give --name, …`.

**Related:** `get-dashboard`, `update-dashboard-panel`, `add-dashboard-widget`, `add-dashboard-data-source`, `create-dashboard`, `list-dashboards`.

Related commands: [`create-folder`](create-folder.md), [`update-folder`](update-folder.md), [`create-report`](create-report.md), [`update-report`](update-report.md), [`create-dashboard`](create-dashboard.md), [`update-dashboard-panel`](update-dashboard-panel.md), [`add-dashboard-widget`](add-dashboard-widget.md), [`update-dashboard-widget`](update-dashboard-widget.md), [`move-dashboard-widget`](move-dashboard-widget.md), [`add-sheet-column`](add-sheet-column.md), [`update-sheet-column`](update-sheet-column.md), [`move-sheet-column`](move-sheet-column.md), [`add-dashboard-data-source`](add-dashboard-data-source.md), [`update-dashboard-data-source`](update-dashboard-data-source.md), [`set-filter`](set-filter.md), [`create-folder-sticker`](create-folder-sticker.md), [`update-folder-sticker`](update-folder-sticker.md), [`hide-folder-sticker`](hide-folder-sticker.md), [`show-folder-sticker`](show-folder-sticker.md), [`create-custom-field`](create-custom-field.md), [`update-custom-field`](update-custom-field.md), [`delete-folder-sticker`](delete-folder-sticker.md), [`reset-folder-stickers`](reset-folder-stickers.md), [`delete-custom-field`](delete-custom-field.md), [`delete-dashboard`](delete-dashboard.md), [`remove-dashboard-widget`](remove-dashboard-widget.md), [`remove-sheet-column`](remove-sheet-column.md), [`remove-dashboard-data-source`](remove-dashboard-data-source.md).
