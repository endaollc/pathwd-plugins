# update-dashboard-panel

Runs with: path_manage_folders_reports(command: "update-dashboard-panel", args: "<flags>") (change).

```
Usage: update-dashboard-panel [options] <dashboard> <panel-or-tab-id>

Change one panel or tab, as the builder's panel controls: its title (Show
Title; a tab has one in any case), Show Background (off: no white card, its
widgets sit on the dashboard's gray) and how its widgets stack. Rows, widths,
tabs and ids change with update-dashboard --layout. Only in accounts with
Dashboards turned on

Arguments:
  dashboard            Dashboard id or name
  panel-or-tab-id      The panel id, or a tab id (get-dashboard --layout-json
                       shows them)

Options:
  --title <text>       Panel or tab title (a panel title shows its title row)
  --no-title           Panel: no title (Show Title off)
  --background         Panel: Show Background on (the white card; the default)
  --no-background      Panel: Show Background off (widgets on the dashboard
                       gray)
  --stack <direction>  How the panel's (or tab's) widgets stack: vertical |
                       horizontal
```

## Notes

Changes one panel or tab of a dashboard, as the builder's panel controls: its title, Show Background, and how the widgets stacked in it line up. Needs Edit on the dashboard.

**Examples**

```
update-dashboard-panel 12 p2 --title "Pipeline"
update-dashboard-panel 12 p2 --no-title
update-dashboard-panel 12 p2 --no-background
update-dashboard-panel 12 t1 --stack horizontal
```

- The dashboard (id or name) and the panel or tab id (in brackets on `get-dashboard`'s layout and widget lines) are positional.
- `--title <text>` / `--no-title`: the panel's title (Show Title). A tab keeps a title in any case.
- `--background` / `--no-background`: Show Background, a panel's only (give the panel id, not a tab's). Off: no white card; its widgets sit on the dashboard's gray.
- `--stack vertical|horizontal`: how the widgets stacked in the panel or tab line up.
- Everything else of the layout is sent as stored, over the revision read.

**Output:** `Updated panel p2: title "Pipeline", background hidden on dashboard 12 "Sales"; now revision 6`

**Common errors**

- `Show Background is the panel's: give the panel id (p1)`.
- `No panel or tab "x" on dashboard 12. Ids: k1, k2, p1, t1, t2, p2`.
- `Nothing to change: give --title / --no-title, --background / --no-background or --stack`.

**Related:** `get-dashboard`, `update-dashboard`, `add-dashboard-widget`.

Related commands: [`create-folder`](create-folder.md), [`update-folder`](update-folder.md), [`create-report`](create-report.md), [`update-report`](update-report.md), [`create-dashboard`](create-dashboard.md), [`update-dashboard`](update-dashboard.md), [`add-dashboard-widget`](add-dashboard-widget.md), [`update-dashboard-widget`](update-dashboard-widget.md), [`move-dashboard-widget`](move-dashboard-widget.md), [`add-sheet-column`](add-sheet-column.md), [`update-sheet-column`](update-sheet-column.md), [`move-sheet-column`](move-sheet-column.md), [`add-dashboard-data-source`](add-dashboard-data-source.md), [`update-dashboard-data-source`](update-dashboard-data-source.md), [`set-filter`](set-filter.md), [`create-folder-sticker`](create-folder-sticker.md), [`update-folder-sticker`](update-folder-sticker.md), [`hide-folder-sticker`](hide-folder-sticker.md), [`show-folder-sticker`](show-folder-sticker.md), [`create-custom-field`](create-custom-field.md), [`update-custom-field`](update-custom-field.md), [`delete-folder-sticker`](delete-folder-sticker.md), [`reset-folder-stickers`](reset-folder-stickers.md), [`delete-custom-field`](delete-custom-field.md), [`delete-dashboard`](delete-dashboard.md), [`remove-dashboard-widget`](remove-dashboard-widget.md), [`remove-sheet-column`](remove-sheet-column.md), [`remove-dashboard-data-source`](remove-dashboard-data-source.md).
