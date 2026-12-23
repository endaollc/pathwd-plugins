# add-sheet-column

Runs with: path_manage_folders_reports(command: "add-sheet-column", args: "<flags>") (change).

```
Usage: add-sheet-column [options] <dashboard> <widget>

Add a column to a dashboard Sheet widget, as its settings' + Add Column: a
Field of the source's business object (--field), a related record's field
(--field with --through, always read-only), a Lookup (--lookup), a Subtable
(--subtable), a Pathway button (--pathway), the Milestones badges
(--milestones) or a report column (--report-column: Icon, Goal, Calculation,
Milestone date, Time Between, Workflow step, Task). A new column is read-only
until --editable. Checked against the Sheet rules before saving, over the
revision it read. Only in accounts with Dashboards turned on

Arguments:
  dashboard                  Dashboard id or name
  widget                     The Sheet: its slot id (in brackets in
                             get-dashboard) or its name

Options:
  --field <id|name>          A Field column: a field of the source's business
                             object (or, with --through, of the related record)
  --through <relationships>  With --field: the relationship chain to the
                             related record, by id or name ("Customer", or
                             "Customer > Billing Address")
  --lookup <id|name>         A Lookup column: a relationship from the source's
                             business object
  --subtable <id|name>       A Subtable column: a relationship to the source's
                             business object (records that link to the row's
                             record), by id, name or tab name. It starts with
                             the columns and buttons of that relationship's tab
                             in the record viewer (--config changes them)
  --pathway <ids|names|all>  A Pathway column: a button that runs the pathway
                             on the row's record (a pathway with no starting
                             record or one that starts on the Sheet's business
                             object). Several, comma-separated: the row shows a
                             Pathways link that lists those of them the record
                             viewer's Card View lists for the row's record and
                             viewer. "all": every pathway Card View lists for
                             the row's record
  --milestones               A Milestones column: the record's milestone badges
  --report-column <json>     A report column:
                             {"column_type":"icon|goal|custom_calculation|milestone|timespan|workflow_step|task",
                             …} with its settings as a report column's
                             (formatting, expressions, column_entity_id,
                             occurrence, task_data_point, from_field, to_field)
  --key <key>                Its key (1-32 letters, digits, - or _; default c1,
                             c2, …)
  --position <n>             Its place in the column list, 1 = first (default:
                             last)
  --title <text>             Column title ("" = the field's or column's own
                             name)
  --width <n>                Width as a share of the row, 0-100 ("" or 0 =
                             automatic), as a table column's
  --sort <direction>         asc | desc | none. The Sheet sorts by its sorted
                             columns in column order (Field and report columns
                             only); with none sorted, by its source's own sort
  --editable                 Field (own business object) and Lookup columns:
                             cells can be edited
  --no-editable              Cells are read-only
  --total                    Show the column's total in the footer (number,
                             currency and duration fields, Calculation and Time
                             Between columns), over every matching record
  --no-total                 No total
  --view-users <users>       View permission: only these users get the column
                             (comma-separated names, emails or ids; "" = no
                             user list). With no users and no roles, everyone
                             who can view the dashboard
  --view-roles <roles>       View permission: only these roles get the column
                             (comma-separated role names or ids; "" = no role
                             list)
  --edit-users <users>       Edit permission (Field, Lookup and Subtable
                             columns): only these users may edit ("" = no user
                             list). With no users and no roles, everyone who
                             can view the column
  --edit-roles <roles>       Edit permission: only these roles may edit ("" =
                             no role list)
  --formatting <json>        Field and report columns: the column's formatting,
                             as a report column's (show_milestones and
                             show_highlight_fields on the identifier,
                             chip_colors, number formatting, icon_rules,
                             goal_style); "" clears it
  --pathway-groups           Pathway columns listing more than one pathway: the
                             list opened from a row is grouped by pathway
                             group, as the record viewer's Pathways tab
  --no-pathway-groups        Pathway columns: one list, no group headings (the
                             default)
  --config <json>            Subtable, Lookup, Pathway: settings merged into
                             the column's own config, as a table column's
                             (folder_id, interaction_mode, …; a Pathway
                             column's pathway_ids list or all_pathways true).
                             Report columns: merged into report_column
                             (expressions, occurrence, task_data_point,
                             from_field, to_field)
```

## Notes

Adds a column to a dashboard Sheet widget (an editable table of a data source's records), as **+ Add Column** in the Sheet's settings. Needs Edit on the dashboard. The column is exactly one kind:

- `--field <id or name>`: a field of the source's business object. With `--through <relationship>` (or a chain, `"Customer > Billing Address"`) it is a related record's field, which is always read-only.
- `--lookup <relationship>`: a Lookup cell that links the row's record to another record, as in tables.
- `--subtable <relationship>`: the records that link to the row's record, opened as a nested table. Give the relationship's id, name or tab name.
- `--pathway <id or name>`: a button that runs the pathway on the row's record. Only a pathway with no starting record or one that starts on the Sheet's business object, as the app's picker lists; another is refused and nothing is saved.
- `--milestones`: the record's milestone badges.
- `--report-column '<json>'`: a report column: `icon`, `goal`, `custom_calculation`, `milestone`, `timespan`, `workflow_step` or `task`, with its settings as a report column's.

**Examples**

```
add-sheet-column 12 "Job sheet" --field "Sell Price" --editable --total
add-sheet-column 12 p2 --field Phone --through Customer --title "Customer phone"
add-sheet-column 12 p2 --lookup Salesperson --editable --edit-roles "Sales Manager"
add-sheet-column 12 p2 --subtable "Line Items"
add-sheet-column 12 p2 --pathway "Win Job" --view-roles Sales,Admin
add-sheet-column 12 p2 --field "Job Name" --position 1 --sort asc --formatting '{"show_milestones":true}'
add-sheet-column 12 p2 --report-column '{"column_type":"milestone","column_entity_id":31,"occurrence":"most_recent"}' --title "Won on"
```

- The dashboard and the Sheet are positional: the dashboard's id or name, then the Sheet's slot id (in brackets on `get-dashboard`) or name.
- A new column is read-only. `--editable` lets people edit a Field column of the source's own business object or a Lookup. Aggregate, AutoNumber, Calculation and Manual Format fields and the identifier are never editable.
- `--view-users` / `--view-roles`: only they get the column (others don't see it and the server doesn't send it). `--edit-users` / `--edit-roles` narrow who may edit an editable column. Names, emails or ids, comma-separated. Empty lists mean everyone who can view the dashboard (or the column).
- `--sort asc|desc`: the Sheet sorts by its sorted columns in column order, in place of its source's sort.
- `--total`: the column's total in the footer, over every matching record (number, currency and duration fields, Calculation and Time Between columns).
- `--key`: its key (default `c1`, `c2`, …). `--position n`: its place, 1 = first (default last). A Sheet has at most 50 columns.

**Output:** `Added column c3 "Customer phone": Related field 912 through relationship 77 to Sheet "Job sheet" [p2] on dashboard 12 "Sales" (3 columns); now revision 9`

**Common errors**

- `Give the column's kind, one of: --field …`.
- `Field "X" not found on Jobs …`; `--lookup: no relationship "X" from business object 5050. Relationships: …`.
- `widget 2: Column 3: field 999 is not a field of business object 5050`.
- `Widget "Sales 30d" [k1] is a KPI, not a Sheet`.

**Related:** `update-sheet-column`, `move-sheet-column`, `remove-sheet-column`, `add-dashboard-widget` (makes the Sheet), `get-dashboard`, `get-dashboard-data`.

Related commands: [`create-folder`](create-folder.md), [`update-folder`](update-folder.md), [`create-report`](create-report.md), [`update-report`](update-report.md), [`create-dashboard`](create-dashboard.md), [`update-dashboard`](update-dashboard.md), [`update-dashboard-panel`](update-dashboard-panel.md), [`add-dashboard-widget`](add-dashboard-widget.md), [`update-dashboard-widget`](update-dashboard-widget.md), [`move-dashboard-widget`](move-dashboard-widget.md), [`update-sheet-column`](update-sheet-column.md), [`move-sheet-column`](move-sheet-column.md), [`add-dashboard-data-source`](add-dashboard-data-source.md), [`update-dashboard-data-source`](update-dashboard-data-source.md), [`set-filter`](set-filter.md), [`create-folder-sticker`](create-folder-sticker.md), [`update-folder-sticker`](update-folder-sticker.md), [`hide-folder-sticker`](hide-folder-sticker.md), [`show-folder-sticker`](show-folder-sticker.md), [`create-custom-field`](create-custom-field.md), [`update-custom-field`](update-custom-field.md), [`delete-folder-sticker`](delete-folder-sticker.md), [`reset-folder-stickers`](reset-folder-stickers.md), [`delete-custom-field`](delete-custom-field.md), [`delete-dashboard`](delete-dashboard.md), [`remove-dashboard-widget`](remove-dashboard-widget.md), [`remove-sheet-column`](remove-sheet-column.md), [`remove-dashboard-data-source`](remove-dashboard-data-source.md).
