# get-dashboard-data

Runs with: path_folders_reports(command: "get-dashboard-data", args: "<flags>") (read-only).

```
Usage: get-dashboard-data [options] <dashboard>

What every widget of a dashboard shows, as the web app shows it to you (your
permissions; each data source run once and shared by its widgets), in layout
order (row, panel, tab, stack), each under a line naming the widget, its panel
or tab id in brackets, its type and settings. A KPI prints its value,
comparison (change and what it is compared with) and sparkline points; a Goal
its value, goal, percent and pace; Bar, Pie, Comparison Bar, Line Chart,
Leaderboard and Histogram one row per group or band in the order drawn (Top N
and Other, "N others", bands, median and average when shown); a Folder or
Report widget its rows (a page; a Summary view its group rows with totals); a
Map its pins (address and records); Recents, Bookmarks, Tasks, Feed, Calendar
and Pathways what you see there. Only where the account's Dashboards switch is
on.

Arguments:
  dashboard          Dashboard id or name

Options:
  --widget <widget>  Only this widget: its panel or tab id (in brackets in
                     get-dashboard) or its name
  --tab <tab>        Only the widgets of this panel or tab: its id or title
                     (default: every tab's widgets)
  --page <n>         Folder, Report, Map, Recents, Bookmarks, Tasks and Feed
                     lists: page number (default: "1")
  --per-page <n>     Folder, Report, Map, Recents, Bookmarks, Tasks and Feed
                     lists: rows per page (most 500) (default: "25")
```

## Examples

- args: `7 --widget "Top salespeople"`

## Notes

Shows what every widget of a dashboard shows, as the web app shows it to the signed-in user: with their permissions, each data source run once and shared by the widgets on it. Widgets come in layout order (row, panel, tab, then the widgets stacked in a tab), each under a line naming it the way `get-dashboard` does, with what it shows indented under that line. It only reads.

**Examples**

```
get-dashboard-data 12
get-dashboard-data Sales
get-dashboard-data 12 --widget "Top salespeople"
get-dashboard-data 12 --widget p2
get-dashboard-data 12 --tab "By salesperson"
get-dashboard-data 12 --widget t1 --page 2 --per-page 50
```

- The dashboard is a positional argument: its id or its name (`list-dashboards` gives both).
- `--widget <id or name>`: only that widget. Use its panel or tab id (shown in brackets) or its name.
- `--tab <id or title>`: only the widgets of that panel or tab. Without it, every tab's widgets are shown, not only the open one.
- `--page`, `--per-page` (default 25, at most 500): page through the lists in Folder, Report, Map, Recents, Bookmarks, Tasks and Feed widgets. A Sheet always prints 100 rows a page (`--page`).
- User filters run at their default values: the values a viewer picks with a widget's chips live only in that browser tab.

**Output**

```
Dashboard 12 "Sales"

Jobs won [p1]: KPI (Total Sell, vs Won · Prior 30 Days › Total Sell, both), title shown
  value: $1.4M ($1,372,701.55) · Total Sell
  change: up +$120K · +9.6% (good) vs Won · Prior 30 Days
  compared with: Won · Prior 30 Days › Total Sell: $1,252,701.55
  sparkline: Jobs by week, 3 points
    period          | value
    ----------------|------
    Week of 8/23/26 | 8
    Week of 8/30/26 | 21
    Week of 9/6/26  | 6

Monthly goal [p2]: Goal (Count of Monthly_Jobs_Goal, bar, pace: month), title shown
  value: 69 · Count
  goal: 120 (setting Monthly_Jobs_Goal)
  progress: 69 of 120 (57%)
  pace: day 16 of 31, so 52% of the month has passed

Top salespeople [p3]: Leaderboard (Jobs, top 5), title hidden
  Jobs, top 5 of 11, highest first
  rank | name          | value | share
  -----|---------------|-------|------
  1    | Todd Demo     | 18    | 26.1%
  2    | (Blank)       | 12    | 17.4%
  3    | JC Sales Demo | 11    | 15.9%
  3    | SD Admin      | 11    | 15.9%
  5    | MM Admin      | 5     | 7.2%
       | 6 others      | 12    | 17.4%

By department [t1]: Comparison Bar Chart (Jobs, stacked, vertical, totals), title hidden
  Jobs by Created Date and Department, stacked
  Created Date | Retail | Trade | total
  -------------|--------|-------|------
  2026-08      | 13     | 5     | 18
  2026-09      | 15     | 18    | 33

Job sites [t2]: Map (Job Address), title hidden
  37 pins for 69 jobs, by Job Address
  address                                  | located | records
  -----------------------------------------|---------|----------------------------------
  1124 Test Street, Testville, MI 48659    | yes     | 15: 26-0085: tablet trade job 913, …
  1420 Barton Springs Rd, Austin, TX 78704 | yes     | 1: 26-0061: Whitfield Residence
  [1–2 of 37 pins — --page 2 for more]
  7 jobs with no linked address (not on the map)
```

What each widget type prints:
- **KPI:** `value:` is the number as the widget shows it, with the full number in parentheses when it is abbreviated, then the value's name. With a comparison, `change:` and `compared with:` follow (up or down, the change, and `good`/`bad` by Higher is). With a sparkline, its points follow as `period | value` rows, oldest first (24 at most).
- **Goal:** `value:`, then `goal:` or `limit:` and where it comes from (a number, an account setting, or a data source's value), then `progress:` as value of goal (percent). `over the limit` is added when a limit is passed. `pace:` appears on a target bar with a pace set. Without a goal, the widget's own message prints (`No goal set`, `The goal setting for this widget no longer exists.`).
- **Bar Chart and Pie Chart:** one row per group in the chart's order, with its value and its share. A Pie Chart leaves out zero and negative groups (a note says how many) and folds anything past 8 slices into the 7 largest plus `Other (N groups)`.
- **Leaderboard:** the top N ranked (tied values share a rank), then `N others` with their total when Others is on, plus each row's share when the total adds up.
- **Comparison Bar Chart:** one row per bar (first group), with a column per series (second group). Past 8 series, the rest fold into `Other (N)`. `total` is added with Show Totals. With 100%, cells show the share, with the value in parentheses.
- **Line Chart:** one row per period, oldest first (gaps filled with 0 when the widget fills them), with a column per line: each total, or each value of the split group.
- **Histogram:** one row per band (range, value, share), then `median:` and `average:` when the widget shows them.
- **Folder:** the folder's records, a page at a time, with the folder's columns, as `list-records --folder-id` prints them.
- **Report:** the report's rows in its own sort order, a page at a time, as `run-report` prints them. A Summary view prints the group rows with their totals. With both views, `summary:` comes first, then `rows:`.
- **Sheet:** `columns:` lists the columns you may view (key, title, and `editable` where you may edit the cells; a column you may not view is not listed), then the rows in the Sheet's sort, 100 a page: the record `id` first, then each column's cell (a cell its column's View rule hides on that row is blank; Subtable and Pathway columns are buttons and have no cell), then `totals (every matching record):` for the totalled columns. `update-sheet-cells <dashboard> --widget <sheet> --record <id> --set <column>=<value>` writes a cell.
- **Map:** the number of pins and records, then one row per pin: the address, whether it has a location, and the records at it. A page at a time; the map loads 500 records at most.
- **User Recents / User Bookmarks:** the records the user viewed lately or bookmarked: id, type, name, milestones and when.
- **User Tasks:** the user's tasks, with the Showing and Sort the widget opens on (their saved choice, or the widget's preset).
- **User Feed:** the user's Feed items for the widget's Showing (Unread, All or Pinned).
- **User Calendar:** the events in the view the widget opens on (today, this week, Monday to Friday, or this month), leaving out the calendars the user hid.
- **User Pathways:** the dashboard pathways the user can start (only the picked ones when the widget is limited). `pathway-run start --pathway-id <id>` runs one.
- A widget that can't show its data prints the web app's message instead, e.g. `This report no longer exists.`, `<report>: You do not have access to the report`, `This data source can no longer be charted.`, `No records found for this report.`

**Common errors**

- `No dashboard with id 99 in this account. …`; `No dashboard named "X" that you can open. Dashboards: …`.
- `No widget "X" on dashboard 12 (get-dashboard lists its widgets)`; `No panel or tab "X" on dashboard 12 (get-dashboard lists its layout)`.
- `Dashboards are turned off in account 1234: …`.

**Related:** `get-dashboard` (layout, widget settings and data sources), `update-sheet-cells`, `run-report`, `list-records`, `list-user-tasks`, `list-feed`, `list-calendar-events`.

Related commands: [`list-folders`](list-folders.md), [`list-reports`](list-reports.md), [`get-report`](get-report.md), [`run-report`](run-report.md), [`list-dashboards`](list-dashboards.md), [`get-dashboard`](get-dashboard.md).
