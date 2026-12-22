# delete-dashboard

Runs with: path_delete_folder_report_items(command: "delete-dashboard", args: "<flags>") (remove).

```
Usage: delete-dashboard [options] <dashboard>

Delete a dashboard permanently (Delete permission on it; not an inherited one).
Asks for confirmation (--confirm <code>). Only in accounts with Dashboards
turned on

Arguments:
  dashboard   Dashboard id or name

Options:
```

## Notes

Deletes a dashboard permanently, for everyone it is shared with. Needs Delete on the dashboard (its owner has it), and never works on a dashboard inherited from the parent account. Deleting can't be undone; the user confirms first.

**Examples**

```
delete-dashboard 12
delete-dashboard "Old sales board"
delete-dashboard 12 --confirm DEL-7B04D2E9
```

- Two calls. The first deletes nothing: it prints what would be deleted and a code. After the user explicitly says yes, the same command with `--confirm <code>` deletes. The code works only for that exact command and expires within 20 minutes.

**Output**

- The first call: `NOT DELETED: this needs confirmation.`, `It would permanently delete dashboard 12 "Sales" (2 rows; everyone it is shared with loses it) in account 1668.`, then `--confirm DEL-XXXXXXXX`.
- After confirming: `Deleted dashboard 12 "Sales"`.

**Common errors**

- `<user> can't delete dashboard 12 "Sales" — they don't have Delete permission on it, as in the web app.`
- `Dashboard "X" (30) is inherited from the parent account (…) and can't be deleted here; delete it in the parent account.`
- `Dashboards are turned off in account 1234: …`.

**Related:** `list-dashboards`, `get-dashboard`.

Related commands: [`delete-folder-sticker`](delete-folder-sticker.md), [`reset-folder-stickers`](reset-folder-stickers.md), [`delete-custom-field`](delete-custom-field.md), [`remove-dashboard-widget`](remove-dashboard-widget.md), [`remove-sheet-column`](remove-sheet-column.md), [`remove-dashboard-data-source`](remove-dashboard-data-source.md), [`create-folder`](create-folder.md), [`update-folder`](update-folder.md), [`create-report`](create-report.md), [`update-report`](update-report.md), [`create-dashboard`](create-dashboard.md), [`update-dashboard`](update-dashboard.md), [`update-dashboard-panel`](update-dashboard-panel.md), [`add-dashboard-widget`](add-dashboard-widget.md), [`update-dashboard-widget`](update-dashboard-widget.md), [`move-dashboard-widget`](move-dashboard-widget.md), [`add-sheet-column`](add-sheet-column.md), [`update-sheet-column`](update-sheet-column.md), [`move-sheet-column`](move-sheet-column.md), [`add-dashboard-data-source`](add-dashboard-data-source.md), [`update-dashboard-data-source`](update-dashboard-data-source.md), [`set-filter`](set-filter.md), [`create-folder-sticker`](create-folder-sticker.md), [`update-folder-sticker`](update-folder-sticker.md), [`hide-folder-sticker`](hide-folder-sticker.md), [`show-folder-sticker`](show-folder-sticker.md), [`create-custom-field`](create-custom-field.md), [`update-custom-field`](update-custom-field.md).
