# add-dashboard-data-source

Runs with: path_manage_folders_reports(command: "add-dashboard-data-source", args: "<flags>") (change).

```
Usage: add-dashboard-data-source [options] <dashboard>

Add a data source to a dashboard, as the settings' Data Sources → Add New: a
Folder, a Report (Full or Summary) or a Custom source (a business object, a
Logic Builder filter, Include Archived, groups and values). It is kept until
removed (remove-dashboard-data-source), whether or not a widget uses it. Point
widgets at it with --source. Only in accounts with Dashboards turned on

Arguments:
  dashboard                   Dashboard id or name

Options:
  --kind <kind>               folder | report | custom
  --bo <id|name>              Business object (required for custom; finds a
                              folder or report by name)
  --folder <id|name>          Folder source: the folder
  --report <id|name>          Report source: the report
  --view <view>               Report source: full (every row) or summary (group
                              rows; the default for a report with groups)
  --name <name>               Its name (default: "Folder: <folder>", the
                              report's name, "Custom: <business object>")
  --id <id>                   Its id (1-32 letters, digits, - or _; default
                              ds1, ds2, …)
  --filter <formula>          Custom: Logic Builder formula, e.g. '[Status] =
                              "Won" AND [Won Date] IN THE LAST 30 DAYS' (see
                              path-logic-formula-syntax)
  --filter-json <json>        Custom: the filter as stored pipeline JSON
                              (instead of --filter)
  --include-archived          Custom: archived records match too (in the
                              records, groups and values)
  --user-filter <row>         Custom: tick the filter row's User Filter
                              checkbox (repeatable). <row> = [Field] /
                              [Relationship.Field] when one rule compares it,
                              or the whole rule, e.g. 'ISNOTANYOF([Job Type],
                              "A", "B")'; prefix '"Label": ' to name it for
                              viewers (a get-dashboard "user filter" line is
                              taken as is). A milestone "currently in" rule
                              (INMILESTONE, NOTINMILESTONE, INANYMILESTONE,
                              NOTINANYMILESTONE, INALLMILESTONES) saves the
                              milestones viewers may pick: add ' allowed:
                              "Lead", "Won"' (must include the rule's own),
                              else the stored list is kept or starts as the
                              rule's own milestone(s)
  --untick-user-filter <row>  Custom: untick the filter row's User Filter
                              checkbox (repeatable; <row> as for --user-filter,
                              without allowed:); also removes a milestone row's
                              allowed list
  --group <spec>              Custom: a group, repeatable (see below)
  --value <spec>              A value, repeatable (see below)
  --config <json>             Config JSON merged over what the flags make (any
                              key of the kind)
  --auto-refresh <every>      Refresh on a schedule while the dashboard is
                              open: "15 minutes", "2h" (5-1440 minutes or 1-24
                              hours; default none)
```

## Notes

Adds a data source to a dashboard, as the dashboard settings' Data Sources → Add New: a Folder, a Report (Full or Summary) or a Custom source. It is kept until removed, whether or not a widget uses it. Point widgets at it with `update-dashboard-widget <widget> --source <id>`. Needs Edit on the dashboard.

**Examples**

```
add-dashboard-data-source 12 --kind custom --bo Job --name "Won 30 days" --filter 'INTHELAST([Job Won Date], DAYS(30))' --value count --value "total:Total Sell=Sell"
add-dashboard-data-source 12 --kind custom --bo Job --name "Won by month" --filter 'INTHELAST([Job Won Date], MONTHS(12))' --group "Job Won Date:month=Month" --value "total:Total Sell=Sell"
add-dashboard-data-source 12 --kind custom --bo Job --name "Job sizes" --group "Total Sell:range 5000" --value count --include-archived
add-dashboard-data-source 12 --kind folder --folder "Active Jobs" --bo Job --value "total:Total Sell"
add-dashboard-data-source 12 --kind report --report "Pipeline" --view summary
add-dashboard-data-source 12 --kind folder --folder "Open Service" --auto-refresh "15 minutes"
add-dashboard-data-source 12 --kind custom --bo Job --filter '[Job Type] = "Retail"' --user-filter '"Type": [Job Type]' --value count
```

- `--kind folder|report|custom`. Folder: `--folder`; Report: `--report` and `--view full|summary` (default summary for a report with groups, else full); Custom: `--bo`.
- `--name`: default `Folder: <folder>`, the report's name, `Custom: <business object>`; a taken name gets a number.
- `--id`: default `ds1`, `ds2`, … (1-32 letters, digits, `-` or `_`).
- Custom only: `--filter <formula>` (Logic Builder formula, see `path-logic-formula-syntax`) or `--filter-json` (stored pipeline); `--include-archived`; `--group <field>[:<bucket>][=<name>]` (repeatable, up to 5; bucket `day|week|month|quarter|year` for a date, `range <size>` for a number).
- Custom only: `--user-filter '["Label": ]<row>'` (repeatable) ticks a filter row as a user filter, as `set-filter folder|report` does: `<row>` is `[Field]` when one rule compares it, or the whole rule; a milestone "currently in" rule takes ` allowed: "Lead", "Won"`. Viewers change its value with the chips of a widget that shows user filters (`update-dashboard-widget --show-user-filters`); their values are never saved. A Folder or Report source's user filters are its folder's or report's.
- `--value <type>[:<field>][=<name>]` (repeatable; any kind): `count`, `total`, `average`, `minimum`, `maximum`, `median`. Each gets a stable key widgets read it by. Folder and Report values are totals over every record the folder or report selects.
- Which source a widget can use: KPI's sparkline needs exactly 1 date-based group; Comparison Bar Chart exactly 2 groups; Histogram 1 number range; Bar, Pie, Leaderboard, Line Chart a grouped source.
- Refresh is fixed per kind (Folder and Custom: every time the dashboard opens; Report: once per session), plus any auto-refresh (next).
- `--auto-refresh <n> minutes|hours` (any kind; `15m`, `2h` too): 5-1440 minutes or 1-24 hours. While a dashboard page showing a widget on the source is open, the source refreshes on that schedule, as its widgets' refresh button does; it stops when the page is left. Default: none.

**Output:** `Added data source "Won 30 days" [ds1]: Custom (Jobs, filtered, totals: Count (Count), Sell (Total), added in settings) to dashboard 12 "Sales"; now revision 3`

**Common errors**

- A formula that doesn't parse: the parser's message with the position.
- `A Custom source needs --bo`; `--filter, --filter-json, --include-archived, --group and --user-filter / --untick-user-filter are a Custom source's …`.
- `Report "X" has no groups, so it has no Summary: use --view full`.
- `--auto-refresh "3 minutes": must be a whole number of minutes from 5 to 1440`.

**Related:** `update-dashboard-data-source`, `remove-dashboard-data-source`, `add-dashboard-widget`, `get-dashboard`.

Related commands: [`create-folder`](create-folder.md), [`update-folder`](update-folder.md), [`create-report`](create-report.md), [`update-report`](update-report.md), [`create-dashboard`](create-dashboard.md), [`update-dashboard`](update-dashboard.md), [`update-dashboard-panel`](update-dashboard-panel.md), [`add-dashboard-widget`](add-dashboard-widget.md), [`update-dashboard-widget`](update-dashboard-widget.md), [`move-dashboard-widget`](move-dashboard-widget.md), [`add-sheet-column`](add-sheet-column.md), [`update-sheet-column`](update-sheet-column.md), [`move-sheet-column`](move-sheet-column.md), [`update-dashboard-data-source`](update-dashboard-data-source.md), [`set-filter`](set-filter.md), [`create-folder-sticker`](create-folder-sticker.md), [`update-folder-sticker`](update-folder-sticker.md), [`hide-folder-sticker`](hide-folder-sticker.md), [`show-folder-sticker`](show-folder-sticker.md), [`create-custom-field`](create-custom-field.md), [`update-custom-field`](update-custom-field.md), [`delete-folder-sticker`](delete-folder-sticker.md), [`reset-folder-stickers`](reset-folder-stickers.md), [`delete-custom-field`](delete-custom-field.md), [`delete-dashboard`](delete-dashboard.md), [`remove-dashboard-widget`](remove-dashboard-widget.md), [`remove-sheet-column`](remove-sheet-column.md), [`remove-dashboard-data-source`](remove-dashboard-data-source.md).
