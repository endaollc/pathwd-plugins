# move-sheet-column

Runs with: path_manage_folders_reports(command: "move-sheet-column", args: "<flags>") (change).

```
Usage: move-sheet-column [options] <dashboard> <widget> <column>

Move a column of a dashboard Sheet widget to another place in its column list,
as dragging it in the Sheet settings (sorted columns sort in column order).
Only in accounts with Dashboards turned on

Arguments:
  dashboard       Dashboard id or name
  widget          The Sheet: its slot id or name
  column          The column: its key or title

Options:
  --position <n>  Its new place, 1 = first
```

## Notes

Moves a column of a dashboard Sheet widget to another place in its column list, as dragging it in the Sheet's settings. Sorted columns sort in column order, so moving a sorted column can change the row order. Needs Edit on the dashboard.

**Examples**

```
move-sheet-column 12 "Job sheet" "Sell Price" --position 1
move-sheet-column 12 p2 c3 --position 2
```

- Positionals: the dashboard, the Sheet (slot id or name), the column (key or title). `--position n`: 1 = first; past the end = last.

**Output:** `Moved column c3 to place 2 of 5 in Sheet "Job sheet" [p2] on dashboard 12 "Sales"; now revision 11`

**Related:** `add-sheet-column`, `update-sheet-column`, `remove-sheet-column`, `get-dashboard`.

Related commands: [`create-folder`](create-folder.md), [`update-folder`](update-folder.md), [`create-report`](create-report.md), [`update-report`](update-report.md), [`create-dashboard`](create-dashboard.md), [`update-dashboard`](update-dashboard.md), [`update-dashboard-panel`](update-dashboard-panel.md), [`add-dashboard-widget`](add-dashboard-widget.md), [`update-dashboard-widget`](update-dashboard-widget.md), [`move-dashboard-widget`](move-dashboard-widget.md), [`add-sheet-column`](add-sheet-column.md), [`update-sheet-column`](update-sheet-column.md), [`add-dashboard-data-source`](add-dashboard-data-source.md), [`update-dashboard-data-source`](update-dashboard-data-source.md), [`set-filter`](set-filter.md), [`create-folder-sticker`](create-folder-sticker.md), [`update-folder-sticker`](update-folder-sticker.md), [`hide-folder-sticker`](hide-folder-sticker.md), [`show-folder-sticker`](show-folder-sticker.md), [`create-custom-field`](create-custom-field.md), [`update-custom-field`](update-custom-field.md), [`delete-folder-sticker`](delete-folder-sticker.md), [`reset-folder-stickers`](reset-folder-stickers.md), [`delete-custom-field`](delete-custom-field.md), [`delete-dashboard`](delete-dashboard.md), [`remove-dashboard-widget`](remove-dashboard-widget.md), [`remove-sheet-column`](remove-sheet-column.md), [`remove-dashboard-data-source`](remove-dashboard-data-source.md).
