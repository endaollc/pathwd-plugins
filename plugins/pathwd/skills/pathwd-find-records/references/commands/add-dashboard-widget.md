# add-dashboard-widget

Runs with: path_manage_folders_reports(command: "add-dashboard-widget", args: "<flags>") (change).

```
Usage: add-dashboard-widget [options] <dashboard>

Add a widget to a panel or tab of a dashboard, as the builder's Add Widget:
into the empty panel or tab, else at the end of its widget stack (--position to
place it). Every setting the Widget Settings offer has a flag (or --set /
--config). Checked against the widget, data-source and layout rules before
saving, over the revision it read. Only in accounts with Dashboards turned on

Arguments:
  dashboard                      Dashboard id or name

Options:
  --type <type>                  Widget type, e.g. number (KPI), goal,
                                 bar_chart, folder, report, user_tasks
  --in <panel-or-tab-id>         The panel (without tabs) or tab id it goes
                                 into (get-dashboard shows the ids)
  --position <n>                 Its place in the stack, 1 = first (default:
                                 last)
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

Adds a widget to a panel or tab of a dashboard, as the builder's Add Widget: into the empty panel or tab, else at the end of its widget stack (`--position` places it). Every Widget Settings option has a flag; `--set key=value` and `--config <json>` reach any other config key. Checked with the widget and data-source rules before saving. Needs Edit on the dashboard.

**Examples**

```
add-dashboard-widget 12 --type kpi --in k1 --source "Won 30 days" --value "Total Sell" --show-title
add-dashboard-widget 12 --type kpi --in k1 --source c1 --value count --compare-source c2 --compare-show both --compare-better higher --sparkline-source "Won by Month"
add-dashboard-widget 12 --type goal --in k2 --source c1 --value "Total Sell" --goal-setting "Monthly Sales Goal" --style ring --pace month
add-dashboard-widget 12 --type goal --in k2 --source c1 --value count --goal-source c3 --goal-value count --goal-kind limit
add-dashboard-widget 12 --type folder --in t1 --folder "Active Jobs" --bo Job --full-title
add-dashboard-widget 12 --type report --in t2 --report "Pipeline" --views both --no-send
add-dashboard-widget 12 --type bar_chart --in p2 --source "Won by Month" --value "Total Sell" --set totals=true
add-dashboard-widget 12 --type pathways --in p3 --pathway "Win Job" --pathway 9 --orientation vertical
add-dashboard-widget 12 --type sheet --in p2 --source "Open Jobs" --column "Job Name" --column "Sell Price" --save-mode auto --archive
```

- `--type`: `user_recents`, `user_bookmarks`, `user_tasks`, `user_feed`, `user_calendar`, `user_pathways`, `folder`, `report`, `bar_chart`, `pie_chart`, `map`, `number` (KPI), `goal`, `leaderboard`, `histogram`, `line_chart`, `comparison_bar_chart`, `sheet`; labels and short names work (`kpi`, `bar`, `pie`, `line`, `comparison`, `pathways`, `tasks`, …).
- `--in`: the panel (without tabs) or tab id. `--position n`: 1 = first in the stack.
- `--name`: unique in the dashboard; left out = the automatic name from the panel and tab titles.
- `--show-title` / `--no-show-title`: the title row, only on KPI, Goal, Pie / Bar / Comparison Bar / Line Chart, Leaderboard, Histogram, Map and Sheet. A new one is hidden unless `--show-title` is given (as the app saves it).
- `--source`: the data source (id or name, from `get-dashboard`); `--value`: a value of it by key or name, or `count`. Line Chart takes 1-4 values, comma-separated.
- KPI: `--abbreviate`; Comparison `--compare-source`, `--compare-value`, `--compare-show percent|difference|both`, `--compare-better higher|lower|neutral`, `--compare-label`, `--no-compare`; its Line Chart section (the sparkline) `--sparkline-source` (exactly 1 date-based group), `--sparkline-value`, `--no-sparkline`.
- `--show-user-filters` / `--no-show-user-filters` (any widget with a data source; a KPI's or Goal's main source): show the source's user filters as chips under the widget title, which viewers can change. Refused when the source (or a Folder or Report widget's folder or report) has no user filters.
- Goal: the Goal Data Type is one of `--goal-number <n>` (Set Number), `--goal-setting <Number setting>` (Setting) or `--goal-source <source>` + `--goal-value` (Data); `--goal-kind target|limit` (a limit has no pace); `--style bar|ring`; `--pace none|week|month|quarter|year`.
- Folder / Report: `--folder` / `--report` (id or name; `--bo` narrows the name), `--views full|summary|both`, `--send` / `--no-send`, `--export` / `--no-export`, `--full-title` / `--no-full-title`. They pick their own data sources (no `--source`).
- Map: `--relationship` (the Address relationship; `""` = the records are Addresses). User Pathways: `--pathway` (repeatable; only these dashboard pathways) or `--all-pathways`, `--orientation`, `--show-groups`.
- Sheet (an editable table of a rows source's records: a Folder, Report (Full) or ungrouped Custom source): `--column <field>` adds a Field column of the source's business object (repeat it; a new Sheet needs at least one), `--save-mode button|auto` (the Update button, the default, or saving each cell as it is written), `--navigate` / `--no-navigate` (the open-record arrow column; on for a new Sheet), `--archive` / `--no-archive` (the archive button column), `--row-color '<color>: <formula>'` (Row Colors rules, first match wins; a palette color such as `Red 2` or its hex, then a Logic Builder formula; repeat it), `--no-row-colors`, `--alternate-row-color <color>`. Its other column kinds and each column's title, sort, Editable, Total and View / Edit permissions: `add-sheet-column`, `update-sheet-column`.
- Chart totals and the rest: `--set totals=true`, `--set style=side_by_side`, `--set top=10`, …
- A flag that isn't the widget type's setting is refused.

**What the save does (as the app's Save)**

- A Folder or Report widget keeps its own source while it follows the same folder or report and view, else uses the first source that does (`uses data source …`), else makes one named `Folder: <folder>` / the report's name (`made data source …`).
- A KPI or Goal on `count` of a source that has no Count value gets one added, and reads it (`added a Count value to data source …`). A source that has a Count value already is read through it.

**Output:** `Added widget "Sales 30d" [k1]: KPI (Total Sell), in k1 on dashboard 12 "Sales"; now revision 7`

**Common errors**

- `--value: "Margin" is not a value of the data source. Its values: …`.
- `--style is not a setting of a KPI widget`.
- `widget 1: sources.sparkline_data_source_id …. Nothing was saved.` (and the other shared widget rules).

**Related:** `update-dashboard-widget`, `move-dashboard-widget`, `remove-dashboard-widget`, `add-dashboard-data-source`, `add-sheet-column`, `get-dashboard`.

Related commands: [`create-folder`](create-folder.md), [`update-folder`](update-folder.md), [`create-report`](create-report.md), [`update-report`](update-report.md), [`create-dashboard`](create-dashboard.md), [`update-dashboard`](update-dashboard.md), [`update-dashboard-panel`](update-dashboard-panel.md), [`update-dashboard-widget`](update-dashboard-widget.md), [`move-dashboard-widget`](move-dashboard-widget.md), [`add-sheet-column`](add-sheet-column.md), [`update-sheet-column`](update-sheet-column.md), [`move-sheet-column`](move-sheet-column.md), [`add-dashboard-data-source`](add-dashboard-data-source.md), [`update-dashboard-data-source`](update-dashboard-data-source.md), [`set-filter`](set-filter.md), [`create-folder-sticker`](create-folder-sticker.md), [`update-folder-sticker`](update-folder-sticker.md), [`hide-folder-sticker`](hide-folder-sticker.md), [`show-folder-sticker`](show-folder-sticker.md), [`create-custom-field`](create-custom-field.md), [`update-custom-field`](update-custom-field.md), [`delete-folder-sticker`](delete-folder-sticker.md), [`reset-folder-stickers`](reset-folder-stickers.md), [`delete-custom-field`](delete-custom-field.md), [`delete-dashboard`](delete-dashboard.md), [`remove-dashboard-widget`](remove-dashboard-widget.md), [`remove-sheet-column`](remove-sheet-column.md), [`remove-dashboard-data-source`](remove-dashboard-data-source.md).
