# move-dashboard-widget

Runs with: path_manage_folders_reports(command: "move-dashboard-widget", args: "<flags>") (change).

```
Usage: move-dashboard-widget [options] <dashboard> <widget>

Move a widget within its panel's or tab's stack, or to another panel or tab, as
the builder's ◀ ▶ and drag: it keeps its name, settings and data sources. Only
in accounts with Dashboards turned on

Arguments:
  dashboard               Dashboard id or name
  widget                  The widget: its slot id or name

Options:
  --to <panel-or-tab-id>  The panel or tab it goes into (default: its own, to
                          reorder)
  --position <n>          Its place in that stack, 1 = first (default: last)
```

## Notes

Moves a widget within its panel's or tab's stack, or to another panel or tab, as the builder's arrows and drag. It keeps its name, settings and data sources. Needs Edit on the dashboard.

**Examples**

```
move-dashboard-widget 12 "Sales 30d" --position 1
move-dashboard-widget 12 w2 --to p2
move-dashboard-widget 12 w2 --to t1 --position 2
```

- `--to`: the panel (without tabs) or tab id; left out = its own. `--position n`: 1 = first; left out = last.
- Moved into an empty panel or tab, the widget takes that slot's id; otherwise a new slot id (the output names it).

**Output:** `Moved widget "Side 2" to k2, place 1 (now slot w2) on dashboard 12 "Sales"; now revision 9`

**Related:** `add-dashboard-widget`, `remove-dashboard-widget`, `get-dashboard`.

Related commands: [`create-folder`](create-folder.md), [`update-folder`](update-folder.md), [`create-report`](create-report.md), [`update-report`](update-report.md), [`create-dashboard`](create-dashboard.md), [`update-dashboard`](update-dashboard.md), [`update-dashboard-panel`](update-dashboard-panel.md), [`add-dashboard-widget`](add-dashboard-widget.md), [`update-dashboard-widget`](update-dashboard-widget.md), [`add-sheet-column`](add-sheet-column.md), [`update-sheet-column`](update-sheet-column.md), [`move-sheet-column`](move-sheet-column.md), [`add-dashboard-data-source`](add-dashboard-data-source.md), [`update-dashboard-data-source`](update-dashboard-data-source.md), [`set-filter`](set-filter.md), [`create-folder-sticker`](create-folder-sticker.md), [`update-folder-sticker`](update-folder-sticker.md), [`hide-folder-sticker`](hide-folder-sticker.md), [`show-folder-sticker`](show-folder-sticker.md), [`create-custom-field`](create-custom-field.md), [`update-custom-field`](update-custom-field.md), [`delete-folder-sticker`](delete-folder-sticker.md), [`reset-folder-stickers`](reset-folder-stickers.md), [`delete-custom-field`](delete-custom-field.md), [`delete-dashboard`](delete-dashboard.md), [`remove-dashboard-widget`](remove-dashboard-widget.md), [`remove-sheet-column`](remove-sheet-column.md), [`remove-dashboard-data-source`](remove-dashboard-data-source.md).
