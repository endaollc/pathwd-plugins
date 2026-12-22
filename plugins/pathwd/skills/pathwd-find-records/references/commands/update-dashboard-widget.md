# update-dashboard-widget

Runs with: path_manage_folders_reports(command: "update-dashboard-widget", args: "<flags>") (change).

```
Usage: update-dashboard-widget [options] <dashboard> <widget>

Change a widget's name, title, data source or settings, as its Widget Settings
(only what is given changes; its type stays: remove it and add another to
change the type). Checked against the widget, data-source and layout rules
before saving, over the revision it read. Only in accounts with Dashboards
turned on

Arguments:
  dashboard                      Dashboard id or name
  widget                         The widget: its slot id (in brackets in
                                 get-dashboard) or its name

Options:
  --name <name>                  Widget name (unique in the dashboard; the
                                 title a visual widget shows). "" = the
                                 automatic name
  --show-title                   Show the title row (KPI, Goal, Pie / Bar /
                                 Comparison Bar / Line Chart, Leaderboard,
                                 Histogram, Map, Sheet only)
  --no-show-title                Hide the title row (the same widgets)
  --source <id|name>             Its data source (data_source_id): any chart,
                                 Leaderboard, Histogram, Map, Sheet, KPI, Goal.
                                 Folder and Report widgets pick their own
  --show-user-filters            Show User Filters: its data source's user
                                 filters as chips under the widget title, which
                                 viewers can change (every data widget; only
                                 when the source has user filters: a Custom
                                 source's --user-filter rows, a Folder or
                                 Report source's folder's or report's)
  --no-show-user-filters         Hide its data source's user filters (the
                                 source's defaults apply)
  --value <value>                The value shown: "count" or a value of the
                                 source by key or name. KPI / Goal / Histogram:
                                 one; Bar, Pie, Comparison Bar, Leaderboard:
                                 the total plotted; Line Chart: 1-4,
                                 comma-separated
  --abbreviate                   KPI: show 486K / 1.2M from 10,000 up
  --no-abbreviate                KPI: show the full number
  --compare-source <id|name>     KPI Comparison: the Compare to Data Source
                                 (turns the comparison on)
  --compare-value <value>        KPI Comparison: the compare value of that
                                 source (default: the same key as --value)
  --compare-show <how>           KPI Comparison: show the change as percent |
                                 difference | both
  --compare-better <way>         KPI Comparison: higher | lower | neutral is
                                 better (green)
  --compare-label <text>         KPI Comparison: label after the change ("" =
                                 "vs <compare source>")
  --no-compare                   KPI: turn the comparison off
  --sparkline-source <id|name>   KPI Line Chart (sparkline): its Data Source,
                                 exactly 1 date-based group (turns it on)
  --sparkline-value <value>      KPI Line Chart: the per-group value of that
                                 source (default: the same key as --value)
  --no-sparkline                 KPI: turn the Line Chart (sparkline) off
  --goal-number <n>              Goal Data Type Set Number: the goal ("" = not
                                 set yet)
  --goal-setting <id|name>       Goal Data Type Setting: a Number account
                                 setting holds the goal
  --goal-source <id|name>        Goal Data Type Data: the Goal Data Source
  --goal-value <value>           Goal Data Type Data: the goal value of the
                                 Goal Data Source (default count)
  --goal-kind <kind>             Goal Target or Limit: target | limit (a limit
                                 has no pace)
  --style <style>                Goal: bar | ring. Comparison Bar Chart:
                                 stacked | side_by_side. Line Chart: one_chart
                                 | small_multiples
  --pace <pace>                  Goal pace mark: none | week (Day of the Week)
                                 | month (Day of the Month) | quarter (Quarter
                                 of the Year) | year (YTD)
  --bo <id|name>                 Folder / Report widget: the business object
                                 (finds the folder's or report's name there)
  --folder <id|name>             Folder widget: the folder
  --report <id|name>             Report widget: the report
  --views <views>                Report widget: full | summary | both (Full
                                 Report, Summary Only)
  --send                         Report widget: show the Send button
  --no-send                      Report widget: hide the Send button
  --export                       Report widget: show the Export button
  --no-export                    Report widget: hide the Export button
  --full-title                   Folder / Report widget: business object badge
                                 and name above the folder or report name
  --no-full-title                Folder / Report widget: the folder or report
                                 name alone
  --relationship <id|name>       Map: the source business object's relationship
                                 to Address ("" = the source is Address
                                 records)
  --pathway <id|name>            User Pathways: show only these dashboard
                                 pathways (repeat the flag; replaces the list)
  --all-pathways                 User Pathways: show every dashboard pathway
                                 (clears the list)
  --orientation <o>              User Pathways: horizontal | vertical
  --show-groups                  User Pathways (vertical): in their pathway
                                 groups
  --no-show-groups               User Pathways (vertical): one list
  --column <field>               Sheet: add a Field column of the source's
                                 business object, by field id or name (repeat
                                 the flag; a new Sheet needs at least one).
                                 Every other column kind and setting:
                                 add-sheet-column / update-sheet-column
  --save-mode <mode>             Sheet: button (the Update button saves every
                                 changed row; the default) | auto (a cell saves
                                 as soon as it is written)
  --navigate                     Sheet: Navigate to record on (a frozen column
                                 with the open-record arrow)
  --no-navigate                  Sheet: Navigate to record off
  --archive                      Sheet: Archive record on (a frozen column with
                                 the archive button)
  --no-archive                   Sheet: Archive record off
  --row-color <color: formula>   Sheet Row Colors: a rule, e.g. 'Red 2:
                                 [Status] = "Late"' (a Row Colors palette color
                                 by name or hex, then a Logic Builder formula;
                                 repeat the flag, first match wins; replaces
                                 the list)
  --no-row-colors                Sheet: no Row Colors rules
  --alternate-row-color <color>  Sheet: the alternate row color, a Row Colors
                                 palette color ("" = none)
  --config <json>                Settings JSON merged over the current ones
                                 (any setting of any type; see the type's keys
                                 in the docs)
  --set <key=value>              One setting: key=value, a dotted key for
                                 nested ones (compare.label=vs last month,
                                 top=10, showing.options=["unread"]); the value
                                 is read as JSON when it parses. Repeatable
```

## Notes

Changes a widget's name, title, data source or settings, as its Widget Settings. Only what is given changes; its type stays (remove it and add another to change the type). Takes every setting flag of `add-dashboard-widget` (not its type, panel or place). Needs Edit on the dashboard.

**Examples**

```
update-dashboard-widget 12 "Sales 30d" --name "Sales" --show-title
update-dashboard-widget 12 k1 --no-compare --sparkline-source "Won by Month"
update-dashboard-widget 12 k2 --goal-number 750000 --pace quarter
update-dashboard-widget 12 t1 --folder "Won Jobs"
update-dashboard-widget 12 p3 --all-pathways
update-dashboard-widget 12 "Job sheet" --save-mode auto --row-color 'Red 2: [Status] = "Late"'
```

- The widget is positional: its slot id (in brackets on `get-dashboard`) or name.
- A Sheet's `--column` adds Field columns after the ones it has; `--row-color` replaces its Row Colors rules. Its columns change with `add-sheet-column`, `update-sheet-column`, `move-sheet-column` and `remove-sheet-column`.
- A Folder or Report widget given another folder or report picks its source again (the same rules as `add-dashboard-widget`); a KPI or Goal moved to `count` gets a Count value added to its source when it has none.

**Output:** `Updated widget "Sales" [k1]: KPI (Total Sell, vs Won · Prior 30 Days › Total Sell, both) on dashboard 12 "Sales"; now revision 8`

**Common errors**

- `No widget "Nope" on dashboard 12. Widgets: …`.
- `Nothing to change: …`.
- The add command's errors.

**Related:** `add-dashboard-widget`, `get-dashboard`.

Related commands: [`create-folder`](create-folder.md), [`update-folder`](update-folder.md), [`create-report`](create-report.md), [`update-report`](update-report.md), [`create-dashboard`](create-dashboard.md), [`update-dashboard`](update-dashboard.md), [`update-dashboard-panel`](update-dashboard-panel.md), [`add-dashboard-widget`](add-dashboard-widget.md), [`move-dashboard-widget`](move-dashboard-widget.md), [`add-sheet-column`](add-sheet-column.md), [`update-sheet-column`](update-sheet-column.md), [`move-sheet-column`](move-sheet-column.md), [`add-dashboard-data-source`](add-dashboard-data-source.md), [`update-dashboard-data-source`](update-dashboard-data-source.md), [`set-filter`](set-filter.md), [`create-folder-sticker`](create-folder-sticker.md), [`update-folder-sticker`](update-folder-sticker.md), [`hide-folder-sticker`](hide-folder-sticker.md), [`show-folder-sticker`](show-folder-sticker.md), [`create-custom-field`](create-custom-field.md), [`update-custom-field`](update-custom-field.md), [`delete-folder-sticker`](delete-folder-sticker.md), [`reset-folder-stickers`](reset-folder-stickers.md), [`delete-custom-field`](delete-custom-field.md), [`delete-dashboard`](delete-dashboard.md), [`remove-dashboard-widget`](remove-dashboard-widget.md), [`remove-sheet-column`](remove-sheet-column.md), [`remove-dashboard-data-source`](remove-dashboard-data-source.md).
