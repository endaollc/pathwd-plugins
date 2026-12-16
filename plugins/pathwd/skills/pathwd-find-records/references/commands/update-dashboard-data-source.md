# update-dashboard-data-source

Runs with: path_manage_folders_reports(command: "update-dashboard-data-source", args: "<flags>") (change).

```
Usage: update-dashboard-data-source [options] <dashboard> <source>

Change a dashboard data source, as the data source form: its name, a Custom
source's filter, Include Archived and groups, and any source's values (add,
rename, remove; a value or group a widget reads can't go). Keys stay stable, so
widgets keep reading their values. Only in accounts with Dashboards turned on

Arguments:
  dashboard                           Dashboard id or name
  source                              The data source: its id (in brackets in
                                      get-dashboard) or name

Options:
  --name <name>                       New name ("" on a Folder or Report
                                      source: follow its folder's or report's
                                      name)
  --filter <formula>                  Custom: new Logic Builder formula
  --filter-json <json>                Custom: new filter as stored pipeline
                                      JSON
  --no-filter                         Custom: no filter (every record)
  --include-archived                  Custom: archived records match too
  --no-include-archived               Custom: archived records don't match
  --add-group <spec>                  Custom: add a group, repeatable
  --remove-group <key|name>           Custom: remove a group, repeatable
  --add-value <spec>                  Add a value, repeatable
  --remove-value <key|name>           Remove a value, repeatable
  --rename-value <key|name=new name>  Rename a value (its key stays),
                                      repeatable
  --config <json>                     Config JSON merged over the source's
                                      config (escape hatch)
```

## Notes

Changes a dashboard data source, as the data source form: its name, a Custom source's filter, Include Archived and groups, and any source's values (add, rename, remove). Keys stay, so widgets keep reading their values. A value or group a widget reads can't go. Needs Edit on the dashboard.

**Examples**

```
update-dashboard-data-source 12 "Won 30 days" --filter 'INTHELAST([Job Won Date], DAYS(60))' --name "Won 60 days"
update-dashboard-data-source 12 ds1 --add-value "average:Total Sell" --rename-value "Sell=Total sell"
update-dashboard-data-source 12 ds2 --remove-group Month --add-group "Job Won Date:week=Week"
update-dashboard-data-source 12 ds3 --no-filter --no-include-archived
update-dashboard-data-source 12 "Folder: Active Jobs" --add-value count
```

- The source is positional: its id (in brackets on `get-dashboard`) or name.
- `--name ""` on a Folder or Report source: follow the folder's or report's name.
- `--filter` / `--filter-json` / `--no-filter`, `--include-archived` / `--no-include-archived`, `--add-group`, `--remove-group`: Custom sources only.
- `--add-value <spec>`, `--remove-value <key|name>`, `--rename-value "<key|name>=<new name>"`: any source; all repeatable. Specs as in `add-dashboard-data-source`.
- `--config <json>` merges over the source's config.

**Output:** `Updated data source "Won 30 days" [ds1]: Custom (…): value "Sell" renamed "Total sell", value "Average Total Sell" [kn81dg9] added; on dashboard 12 "Sales", now revision 17`

**Common errors**

- `widget 1: data source "Won 30 days" has no total "kzms65f". Nothing was saved.`: a widget reads that value; change the widget first.
- `The filter, Include Archived and groups are a Custom source's; …`.

**Related:** `add-dashboard-data-source`, `remove-dashboard-data-source`, `get-dashboard`.

Related commands: [`create-folder`](create-folder.md), [`update-folder`](update-folder.md), [`create-report`](create-report.md), [`update-report`](update-report.md), [`create-dashboard`](create-dashboard.md), [`update-dashboard`](update-dashboard.md), [`update-dashboard-panel`](update-dashboard-panel.md), [`add-dashboard-widget`](add-dashboard-widget.md), [`update-dashboard-widget`](update-dashboard-widget.md), [`move-dashboard-widget`](move-dashboard-widget.md), [`add-dashboard-data-source`](add-dashboard-data-source.md), [`set-filter`](set-filter.md), [`create-folder-sticker`](create-folder-sticker.md), [`update-folder-sticker`](update-folder-sticker.md), [`hide-folder-sticker`](hide-folder-sticker.md), [`show-folder-sticker`](show-folder-sticker.md), [`create-custom-field`](create-custom-field.md), [`update-custom-field`](update-custom-field.md), [`delete-folder-sticker`](delete-folder-sticker.md), [`reset-folder-stickers`](reset-folder-stickers.md), [`delete-custom-field`](delete-custom-field.md), [`delete-dashboard`](delete-dashboard.md), [`remove-dashboard-widget`](remove-dashboard-widget.md), [`remove-dashboard-data-source`](remove-dashboard-data-source.md).
