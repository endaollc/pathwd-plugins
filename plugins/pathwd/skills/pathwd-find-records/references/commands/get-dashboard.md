# get-dashboard

Runs with: path_folders_reports(command: "get-dashboard", args: "<flags>") (read-only).

```
Usage: get-dashboard [options] <dashboard>

Show a dashboard: its settings, what you can do with it, its revision, its
layout as readable lines (each row's height, "fills space" on the row that
grows to fill the room below the rows, each panel's title and width out of 12,
tabs in brackets), each widget by its name with its panel or tab id in
brackets, its type and settings (a Folder or Report widget names its business
object and folder or report, a Bar or Pie Chart the total it plots, a
Leaderboard the total it ranks by and how many, a Map its Address relationship,
a KPI its value, what it is compared with and its sparkline, a Goal its value,
its goal, style and pace, a Histogram its value and median, a Comparison Bar
Chart its total, style (stacked or side by side), orientation and 100% or
totals), a User Pathways widget the pathways it is limited to, and a visual
widget whether its title shows, then its data sources (the queries behind
Folder, Report, chart, Leaderboard, Map, KPI, Goal and Histogram widgets: name,
id, kind, folder or report, the widgets using each and when it reloads; under
each, a Custom source's filter as formula text, its groups and every source's
values with their keys in brackets, and a Report source's own totals), then its
context. --layout-json, --widgets-json and --data-sources-json add the JSON to
edit and send back with update-dashboard --layout / --widgets / --data-sources.
Only in accounts with Dashboards turned on

Arguments:
  dashboard            Dashboard id or name

Options:
  --layout-json        Also print the layout as one line of JSON (rows → panels
                       → tabs, with their ids), ready to edit for
                       update-dashboard --layout
  --widgets-json       Also print the widget list as one line of JSON (slot_id,
                       name, widget_type, config, sources), ready to edit for
                       update-dashboard --widgets
  --data-sources-json  Also print the data-source list as one line of JSON (id,
                       kind, name, origin, config), ready to edit for
                       update-dashboard --data-sources
```

## Notes

Shows one dashboard: its settings, what the user may do with it, its revision, its layout as readable lines, each widget by its name with its settings, the dashboard's data sources (the queries behind its Folder, Report, chart and Map widgets), then its context. `--layout-json`, `--widgets-json` and `--data-sources-json` also print that JSON, to edit and send back with `update-dashboard --layout`, `update-dashboard --widgets` and `update-dashboard --data-sources`.

**Examples**

```
get-dashboard 12
get-dashboard Sales
get-dashboard 12 --layout-json
get-dashboard 12 --widgets-json --data-sources-json
```

- The dashboard is a positional argument: its id or its name (`list-dashboards` gives both). A name that two dashboards share (one inherited from the parent account) asks for the id.

**Output**

```
id: 12
name: Sales
title: shown
shared with child accounts: no
you can: owner
revision: 4
updated: 2026-12-07T11:00:00.000Z
rows: 2 (6 height units)
layout:
  Row 1 (height 1): Jobs won 6 | Pipeline value 6
  Row 2 (height 5): Pipeline 8 [By milestone, By salesperson] | (no title) 4
widgets:
  Jobs won [p1]: Folder (Jobs › Active Residential)
  Pipeline › By milestone [t1]: Bar Chart (Total Sell), title hidden
  Pipeline › By salesperson [t2]: Report (Jobs › Won This Month, export)
data sources:
  Active Residential [ds_4k2m9p1]: Folder (Jobs › Active Residential), used by Jobs won, refresh: every time the dashboard opens
    values: Total Sell [k2s9arq] (Total of Total Sell)
  Won This Month [ds_7c1x0qe]: Report (Full) (Jobs › Won This Month), used by Pipeline › By salesperson, refresh: once per session
  Won by Month [c1]: Custom (Jobs, filtered, grouped by 1 field: Total Sell (Total), added in settings), used by Pipeline › By milestone, refresh: every time the dashboard opens
    filter: INTHELAST([Job Won Date], MONTHS(12))
    groups: Month [month] (Job Won Date by month)
    values: Total Sell [sell] (Total of Total Sell)
layout json: {"rows":[{"height":1,"panels":[{"id":"p1","title":"Jobs won","width":6},…]}]}
dashboard context: Weekly sales meeting.
```

- A dashboard is rows; each row has a height from 1 to 6 units (the height of its widgets; `rows:` totals them) and 1 to 4 panels. A layout line lists each panel's title (`(no title)` when it has none) and its width out of 12, then its tabs in brackets.
- `title`: the stored Show Title (`shown` / `hidden`). The web app always shows the dashboard's title and icon; only older apps read it.
- `inherited: yes, from account …` marks a parent account's dashboard: read-only here.
- `widgets:` lists each widget, in layout order, by its name (given automatically from its panel and tab titles, e.g. `Pipeline › By milestone`, or `Folder 1` in a panel with no title; editable in the web app), the id of its panel or tab in brackets, then its type with its settings in brackets; `(none)` when every panel and tab is empty. The types:
  - **User Recents**, **User Bookmarks**, **User Tasks**, **User Feed**, **User Calendar**, **User Pathways**: each viewer's own items, as on the web app's Dashboard (`User Tasks (text filter, sort: Due Date)`).
  - **Folder** and **Report**: a saved folder or report, by business object and name (`Folder (Jobs › Active Residential)`, `Report (Jobs › Won This Month, summary only, send, export)`; `, short title` with Full Title off). A deleted one shows by id (`Folder (Jobs › folder 999)`).
  - **Bar Chart** and **Pie Chart**: a grouped data source's groups, by the total they plot (`Bar Chart (Total Sell)`); a total that is gone shows as `total <key>`.
  - **Map**: a data source's records as pins, by the Address relationship (`Map (Job Site)`), or `Map (address records)` when the records are Addresses.

  - **KPI**, **Goal**, **Line Chart**, **Comparison Bar Chart**, **Leaderboard**, **Histogram**: by the value they show, with their settings (`KPI (Total Sell, vs Won · Prior 30 Days › Total Sell, percent, sparkline: Won by Month › Total Sell)`, `Goal (Count of 30, bar, pace: month)`).
  - **Sheet**: an editable table of a data source's records, by its column count, how it saves and its row buttons (`Sheet (8 columns, auto-update, navigate, archive, 2 row colors)`). Its columns follow, indented, one `column <key> "<title>": <kind and settings>` line each (`column c2 "Sell": Field Sell Price (501), editable, total, edit: roles 5`): the key is what `update-sheet-column` and `update-sheet-cells` take.
  - A **User Pathways** widget limited to some pathways ends `only pathways Win Job (3), Lose Job (9)`.
  - Each visual widget (KPI, Goal, the charts, Leaderboard, Histogram, Map, Sheet) ends `title shown` or `title hidden` (its Show Title).
  - A widget with Show User Filters on ends `, shows user filters`: its source's user filters show as chips under its title, which viewers can change.

  Change them with `add-/update-/move-/remove-dashboard-widget`, `add-/update-/move-/remove-sheet-column` and `add-/update-/remove-dashboard-data-source`.
- `data sources:` lists the dashboard's data sources, by name: the name, its id in brackets, its kind (`Folder`, `Report (Full)`, `Report (Summary)`, `Custom`) with the folder or report it follows, `added in settings` for one added in the dashboard settings, the widgets using it, and when it reloads (`every time the dashboard opens` or `once per session`). A Custom source shows its business object, `filtered` when it has a filter, and its groups and totals: `Jobs by month [c1]: Custom (Jobs, grouped by 1 field: Total Sell (Total), added in settings), used by By month, refresh: every time the dashboard opens`. Widgets that share a source load it once and refresh together. Left out when the server answers no data sources. Under each source, indented:
  - `filter:` a Custom source's filter as Logic Builder formula text (`(none: every record)` without one), followed by the rows ticked as user filters (`user filter "Label": <rule>` with `  uid: …`, as `get-filter` prints a folder's);
  - `user filters: its folder's (get-filter folder <id>)` (or report's) on a Folder or Report source whose folder or report has some;
  - `groups:` a Custom source's groups: name, key in brackets, field and bucket (`by month`, `in ranges of 5000`);
  - `values:` the source's values (a Custom source's, or ones added to a Folder or Report source): name, key in brackets, type and field. Widgets read a value by its key; `add-dashboard-widget --value` and `update-dashboard-data-source --remove-value` take the key or the name;
  - `report totals:` a Report source's own totals (its report's Count and summed columns) with their keys.
- The refresh is fixed per kind (Folder and Custom: every time the dashboard opens; Report: once per session). A source can also auto-refresh on a schedule while the dashboard is open: `auto-refresh every 15 minutes` shows inside its parentheses (set with `add-` / `update-dashboard-data-source --auto-refresh`).
- `widgets json:` / `data sources json:` (only with the flags) are the lists on one line, with only the keys a save takes.
- `layout json:` (only with `--layout-json`) is the whole layout on one line, with the panel and tab ids.
- `layout version N, which this PATH CLI doesn't know` in place of the rows: the dashboard was saved by a newer PATH; this CLI can still change its name, context, title and sharing, not its layout.

**Common errors**

- `No dashboard with id 99 in this account. …`; `No dashboard named "X" that you can open. Dashboards: …`.
- `<user> can't open dashboard 12 — it hasn't been shared with them, as in the web app.`
- `Dashboards are turned off in account 1234: …`.

**Related:** `list-dashboards`, `update-dashboard`, `delete-dashboard`.

Related commands: [`list-folders`](list-folders.md), [`list-reports`](list-reports.md), [`get-report`](get-report.md), [`run-report`](run-report.md), [`list-dashboards`](list-dashboards.md), [`get-dashboard-data`](get-dashboard-data.md), [`update-dashboard`](update-dashboard.md).
