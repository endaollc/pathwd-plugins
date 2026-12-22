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
  --user-filter <row>                 Custom: tick the filter row's User Filter
                                      checkbox (repeatable). <row> = [Field] /
                                      [Relationship.Field] when one rule
                                      compares it, or the whole rule, e.g.
                                      'ISNOTANYOF([Job Type], "A", "B")';
                                      prefix '"Label": ' to name it for viewers
                                      (a get-dashboard "user filter" line is
                                      taken as is). A milestone "currently in"
                                      rule (INMILESTONE, NOTINMILESTONE,
                                      INANYMILESTONE, NOTINANYMILESTONE,
                                      INALLMILESTONES) saves the milestones
                                      viewers may pick: add ' allowed: "Lead",
                                      "Won"' (must include the rule's own),
                                      else the stored list is kept or starts as
                                      the rule's own milestone(s). Without
                                      --filter the stored rules are kept; with
                                      it, rows it keeps keep their ticks
  --untick-user-filter <row>          Custom: untick the filter row's User
                                      Filter checkbox (repeatable; <row> as for
                                      --user-filter, without allowed:); also
                                      removes a milestone row's allowed list
  --add-group <spec>                  Custom: add a group, repeatable
  --remove-group <key|name>           Custom: remove a group, repeatable
  --add-value <spec>                  Add a value, repeatable
  --remove-value <key|name>           Remove a value, repeatable
  --rename-value <key|name=new name>  Rename a value (its key stays),
                                      repeatable
  --config <json>                     Config JSON merged over the source's
                                      config (escape hatch)
  --auto-refresh <every>              Refresh on a schedule while the dashboard
                                      is open: "15 minutes", "2h" (5-1440
                                      minutes or 1-24 hours)
  --no-auto-refresh                   No auto-refresh (only when the dashboard
                                      opens, or its refresh button)
```

## Notes

Changes a dashboard data source, as the data source form: its name, a Custom source's filter, user filters, Include Archived and groups, any source's values (add, rename, remove) and its auto-refresh. Keys stay, so widgets keep reading their values. A value or group a widget reads can't go. Needs Edit on the dashboard.

**Examples**

```
update-dashboard-data-source 12 "Won 30 days" --filter 'INTHELAST([Job Won Date], DAYS(60))' --name "Won 60 days"
update-dashboard-data-source 12 ds1 --add-value "average:Total Sell" --rename-value "Sell=Total sell"
update-dashboard-data-source 12 ds2 --remove-group Month --add-group "Job Won Date:week=Week"
update-dashboard-data-source 12 ds3 --no-filter --no-include-archived
update-dashboard-data-source 12 "Folder: Active Jobs" --add-value count
update-dashboard-data-source 12 ds4 --auto-refresh 1h
update-dashboard-data-source 12 ds4 --no-auto-refresh
update-dashboard-data-source 12 ds1 --user-filter '"Type": [Job Type]'
update-dashboard-data-source 12 ds1 --untick-user-filter '[Job Type]'
```

- The source is positional: its id (in brackets on `get-dashboard`) or name.
- `--name ""` on a Folder or Report source: follow the folder's or report's name.
- `--filter` / `--filter-json` / `--no-filter`, `--include-archived` / `--no-include-archived`, `--add-group`, `--remove-group`: Custom sources only.
- `--user-filter '["Label": ]<row>'` / `--untick-user-filter '<row>'` (repeatable; Custom only): tick or untick a filter row's User Filter checkbox, as `add-dashboard-data-source`. Without `--filter` the stored rules are kept; with it, rows it keeps keep their ticks.
- `--add-value <spec>`, `--remove-value <key|name>`, `--rename-value "<key|name>=<new name>"`: any source; all repeatable. Specs as in `add-dashboard-data-source`.
- `--config <json>` merges over the source's config.
- `--auto-refresh <n> minutes|hours` (`15m`, `2h` too; 5-1440 minutes or 1-24 hours) / `--no-auto-refresh`: any source. While a dashboard page showing it is open, the source refreshes on that schedule. Other edits keep it.

**Output:** `Updated data source "Won 30 days" [ds1]: Custom (…): value "Sell" renamed "Total sell", value "Average Total Sell" [kn81dg9] added; on dashboard 12 "Sales", now revision 17`

**Common errors**

- `widget 1: data source "Won 30 days" has no total "kzms65f". Nothing was saved.`: a widget reads that value; change the widget first.
- `The filter, Include Archived and groups are a Custom source's; …`.

**Related:** `add-dashboard-data-source`, `remove-dashboard-data-source`, `get-dashboard`.

Related commands: [`create-folder`](create-folder.md), [`update-folder`](update-folder.md), [`create-report`](create-report.md), [`update-report`](update-report.md), [`create-dashboard`](create-dashboard.md), [`update-dashboard`](update-dashboard.md), [`update-dashboard-panel`](update-dashboard-panel.md), [`add-dashboard-widget`](add-dashboard-widget.md), [`update-dashboard-widget`](update-dashboard-widget.md), [`move-dashboard-widget`](move-dashboard-widget.md), [`add-sheet-column`](add-sheet-column.md), [`update-sheet-column`](update-sheet-column.md), [`move-sheet-column`](move-sheet-column.md), [`add-dashboard-data-source`](add-dashboard-data-source.md), [`set-filter`](set-filter.md), [`create-folder-sticker`](create-folder-sticker.md), [`update-folder-sticker`](update-folder-sticker.md), [`hide-folder-sticker`](hide-folder-sticker.md), [`show-folder-sticker`](show-folder-sticker.md), [`create-custom-field`](create-custom-field.md), [`update-custom-field`](update-custom-field.md), [`delete-folder-sticker`](delete-folder-sticker.md), [`reset-folder-stickers`](reset-folder-stickers.md), [`delete-custom-field`](delete-custom-field.md), [`delete-dashboard`](delete-dashboard.md), [`remove-dashboard-widget`](remove-dashboard-widget.md), [`remove-sheet-column`](remove-sheet-column.md), [`remove-dashboard-data-source`](remove-dashboard-data-source.md).
