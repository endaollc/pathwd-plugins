# hide-folder-sticker

Runs with: path_manage_folders_reports(command: "hide-folder-sticker", args: "<flags>") (change).

```
Usage: hide-folder-sticker [options]

Hide an inherited business object sticker on this folder (it keeps showing on
the business object's other folders). A folder with Standard stickers switches
to Custom. Needs Edit on the folder

Options:
  --folder-id <id>        Folder ID
  --folder-name <name>    Folder name (requires --bo-id or --bo-name)
  --bo-id <id>            Business object ID (for --folder-name)
  --bo-name <name>        Business object name (for --folder-name)
  --sticker <id-or-name>  The folder sticker: its id (list-folders) or name; an
                          inherited one also by its business object sticker id
  --dry-run               Print the save body, but save nothing
```

Related commands: [`create-folder`](create-folder.md), [`update-folder`](update-folder.md), [`create-report`](create-report.md), [`update-report`](update-report.md), [`create-dashboard`](create-dashboard.md), [`update-dashboard`](update-dashboard.md), [`update-dashboard-panel`](update-dashboard-panel.md), [`add-dashboard-widget`](add-dashboard-widget.md), [`update-dashboard-widget`](update-dashboard-widget.md), [`move-dashboard-widget`](move-dashboard-widget.md), [`add-sheet-column`](add-sheet-column.md), [`update-sheet-column`](update-sheet-column.md), [`move-sheet-column`](move-sheet-column.md), [`add-dashboard-data-source`](add-dashboard-data-source.md), [`update-dashboard-data-source`](update-dashboard-data-source.md), [`set-filter`](set-filter.md), [`create-folder-sticker`](create-folder-sticker.md), [`update-folder-sticker`](update-folder-sticker.md), [`show-folder-sticker`](show-folder-sticker.md), [`create-custom-field`](create-custom-field.md), [`update-custom-field`](update-custom-field.md), [`delete-folder-sticker`](delete-folder-sticker.md), [`reset-folder-stickers`](reset-folder-stickers.md), [`delete-custom-field`](delete-custom-field.md), [`delete-dashboard`](delete-dashboard.md), [`remove-dashboard-widget`](remove-dashboard-widget.md), [`remove-sheet-column`](remove-sheet-column.md), [`remove-dashboard-data-source`](remove-dashboard-data-source.md).
