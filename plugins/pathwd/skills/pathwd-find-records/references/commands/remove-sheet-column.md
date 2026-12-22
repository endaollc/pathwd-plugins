# remove-sheet-column

Runs with: path_delete_folder_report_items(command: "remove-sheet-column", args: "<flags>") (remove).

```
Usage: remove-sheet-column [options] <dashboard> <widget> <column>

Remove a column from a dashboard Sheet widget, as its row's remove button in
the Sheet settings. Its settings go with it (get-dashboard --widgets-json first
keeps a copy); no record data changes. A Sheet keeps at least one column. Only
in accounts with Dashboards turned on

Arguments:
  dashboard   Dashboard id or name
  widget      The Sheet: its slot id or name
  column      The column: its key or title

Options:
```

## Notes

Removes a column from a dashboard Sheet widget, as its row's remove button in the Sheet's settings. The column's settings go with it; no record data changes. A Sheet keeps at least one column. Needs Edit on the dashboard.

**Examples**

```
remove-sheet-column 12 "Job sheet" "Customer phone"
remove-sheet-column 12 p2 c3
```

- Positionals: the dashboard, the Sheet (slot id or name), the column (key or title).
- `get-dashboard 12 --widgets-json` first keeps a copy of the column's settings to add it back.

**Output:** `Removed column c3 "Customer phone": Related field 912 through relationship 77 from Sheet "Job sheet" [p2] on dashboard 12 "Sales" (4 left); now revision 12`

**Common errors**

- `No column "X" on this Sheet …`.
- `A Sheet needs at least one column (columns). Nothing was saved.`

**Related:** `add-sheet-column`, `update-sheet-column`, `get-dashboard`.

Related commands: [`delete-folder-sticker`](delete-folder-sticker.md), [`reset-folder-stickers`](reset-folder-stickers.md), [`delete-custom-field`](delete-custom-field.md), [`delete-dashboard`](delete-dashboard.md), [`remove-dashboard-widget`](remove-dashboard-widget.md), [`remove-dashboard-data-source`](remove-dashboard-data-source.md), [`create-folder`](create-folder.md), [`update-folder`](update-folder.md), [`create-report`](create-report.md), [`update-report`](update-report.md), [`create-dashboard`](create-dashboard.md), [`update-dashboard`](update-dashboard.md), [`update-dashboard-panel`](update-dashboard-panel.md), [`add-dashboard-widget`](add-dashboard-widget.md), [`update-dashboard-widget`](update-dashboard-widget.md), [`move-dashboard-widget`](move-dashboard-widget.md), [`add-sheet-column`](add-sheet-column.md), [`update-sheet-column`](update-sheet-column.md), [`move-sheet-column`](move-sheet-column.md), [`add-dashboard-data-source`](add-dashboard-data-source.md), [`update-dashboard-data-source`](update-dashboard-data-source.md), [`set-filter`](set-filter.md), [`create-folder-sticker`](create-folder-sticker.md), [`update-folder-sticker`](update-folder-sticker.md), [`hide-folder-sticker`](hide-folder-sticker.md), [`show-folder-sticker`](show-folder-sticker.md), [`create-custom-field`](create-custom-field.md), [`update-custom-field`](update-custom-field.md), [`get-dashboard`](get-dashboard.md).
