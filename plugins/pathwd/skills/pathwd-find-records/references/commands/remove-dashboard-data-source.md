# remove-dashboard-data-source

Runs with: path_delete_folder_report_items(command: "remove-dashboard-data-source", args: "<flags>") (remove).

```
Usage: remove-dashboard-data-source [options] <dashboard> <source>

Remove a data source from a dashboard, as the Data Sources tab's Delete: only
one no widget uses (change or remove those widgets first). Only in accounts
with Dashboards turned on

Arguments:
  dashboard   Dashboard id or name
  source      The data source: its id or name

Options:
```

## Notes

Removes a data source from a dashboard, as the Data Sources tab's Delete: only one no widget uses. Needs Edit on the dashboard.

**Examples**

```
remove-dashboard-data-source 12 "Won by month"
remove-dashboard-data-source 12 ds2
```

- A source a widget uses is refused with the widgets' names: point them at another source (`update-dashboard-widget --source`) or remove them first.
- A source made by a Folder or Report widget goes by itself when its widget is removed.

**Output:** `Removed data source "Won by month" [ds2] from dashboard 12 "Sales"; now revision 18`

**Common errors**

- `Data source "Won by month" [ds2] is used by Side, Headline: point those widgets at another source … Nothing was saved.`

**Related:** `add-dashboard-data-source`, `remove-dashboard-widget`.

Related commands: [`delete-folder-sticker`](delete-folder-sticker.md), [`reset-folder-stickers`](reset-folder-stickers.md), [`delete-custom-field`](delete-custom-field.md), [`delete-dashboard`](delete-dashboard.md), [`remove-dashboard-widget`](remove-dashboard-widget.md), [`remove-sheet-column`](remove-sheet-column.md), [`create-folder`](create-folder.md), [`update-folder`](update-folder.md), [`create-report`](create-report.md), [`update-report`](update-report.md), [`create-dashboard`](create-dashboard.md), [`update-dashboard`](update-dashboard.md), [`update-dashboard-panel`](update-dashboard-panel.md), [`add-dashboard-widget`](add-dashboard-widget.md), [`update-dashboard-widget`](update-dashboard-widget.md), [`move-dashboard-widget`](move-dashboard-widget.md), [`add-sheet-column`](add-sheet-column.md), [`update-sheet-column`](update-sheet-column.md), [`move-sheet-column`](move-sheet-column.md), [`add-dashboard-data-source`](add-dashboard-data-source.md), [`update-dashboard-data-source`](update-dashboard-data-source.md), [`set-filter`](set-filter.md), [`create-folder-sticker`](create-folder-sticker.md), [`update-folder-sticker`](update-folder-sticker.md), [`hide-folder-sticker`](hide-folder-sticker.md), [`show-folder-sticker`](show-folder-sticker.md), [`create-custom-field`](create-custom-field.md), [`update-custom-field`](update-custom-field.md).
