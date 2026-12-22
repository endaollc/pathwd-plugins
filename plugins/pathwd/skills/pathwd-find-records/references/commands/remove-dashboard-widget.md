# remove-dashboard-widget

Runs with: path_delete_folder_report_items(command: "remove-dashboard-widget", args: "<flags>") (remove).

```
Usage: remove-dashboard-widget [options] <dashboard> <widget>

Remove a widget from a dashboard, as its settings' Remove Widget; its slot
leaves its panel's or tab's stack. A data source made for it goes too once no
widget uses it (one added in the dashboard settings stays). get-dashboard
--widgets-json first keeps a copy to add it back. Only in accounts with
Dashboards turned on

Arguments:
  dashboard   Dashboard id or name
  widget      The widget: its slot id or name

Options:
```

## Notes

Removes a widget from a dashboard, as its settings' Remove Widget. Its slot leaves the panel's or tab's stack; a data source made for it goes too once no widget uses it (one added in the dashboard settings stays). Needs Edit on the dashboard.

**Examples**

```
remove-dashboard-widget 12 "Sales 30d"
remove-dashboard-widget 12 w2
```

- It can't be undone, except by adding the widget again: `get-dashboard <id> --widgets-json` first keeps a copy.

**Output:** `Removed widget "Jobs" [t1] on dashboard 12 "Sales"; data source "Folder: Active Jobs" went with it; now revision 10`

**Related:** `add-dashboard-widget`, `remove-dashboard-data-source`.

Related commands: [`delete-folder-sticker`](delete-folder-sticker.md), [`reset-folder-stickers`](reset-folder-stickers.md), [`delete-custom-field`](delete-custom-field.md), [`delete-dashboard`](delete-dashboard.md), [`remove-sheet-column`](remove-sheet-column.md), [`remove-dashboard-data-source`](remove-dashboard-data-source.md), [`create-folder`](create-folder.md), [`update-folder`](update-folder.md), [`create-report`](create-report.md), [`update-report`](update-report.md), [`create-dashboard`](create-dashboard.md), [`update-dashboard`](update-dashboard.md), [`update-dashboard-panel`](update-dashboard-panel.md), [`add-dashboard-widget`](add-dashboard-widget.md), [`update-dashboard-widget`](update-dashboard-widget.md), [`move-dashboard-widget`](move-dashboard-widget.md), [`add-sheet-column`](add-sheet-column.md), [`update-sheet-column`](update-sheet-column.md), [`move-sheet-column`](move-sheet-column.md), [`add-dashboard-data-source`](add-dashboard-data-source.md), [`update-dashboard-data-source`](update-dashboard-data-source.md), [`set-filter`](set-filter.md), [`create-folder-sticker`](create-folder-sticker.md), [`update-folder-sticker`](update-folder-sticker.md), [`hide-folder-sticker`](hide-folder-sticker.md), [`show-folder-sticker`](show-folder-sticker.md), [`create-custom-field`](create-custom-field.md), [`update-custom-field`](update-custom-field.md), [`get-dashboard`](get-dashboard.md).
