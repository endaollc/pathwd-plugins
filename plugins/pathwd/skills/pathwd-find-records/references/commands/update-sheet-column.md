# update-sheet-column

Runs with: path_manage_folders_reports(command: "update-sheet-column", args: "<flags>") (change).

```
Usage: update-sheet-column [options] <dashboard> <widget> <column>

Change a column of a dashboard Sheet widget, as the column's row in the Sheet
settings: its title, width, sort, Editable, Total, View and Edit permissions
and its own settings (only what is given changes; its kind and field stay:
remove it and add another to change those). Checked against the Sheet rules
before saving, over the revision it read. Only in accounts with Dashboards
turned on

Arguments:
  dashboard             Dashboard id or name
  widget                The Sheet: its slot id or name
  column                The column: its key (get-dashboard lists them) or its
                        title

Options:
  --title <text>        Column title ("" = the field's or column's own name)
  --width <n>           Width as a share of the row, 0-100 ("" or 0 =
                        automatic), as a table column's
  --sort <direction>    asc | desc | none. The Sheet sorts by its sorted
                        columns in column order (Field and report columns
                        only); with none sorted, by its source's own sort
  --editable            Field (own business object) and Lookup columns: cells
                        can be edited
  --no-editable         Cells are read-only
  --total               Show the column's total in the footer (number, currency
                        and duration fields, Calculation and Time Between
                        columns), over every matching record
  --no-total            No total
  --view-users <users>  View permission: only these users get the column
                        (comma-separated names, emails or ids; "" = no user
                        list). With no users and no roles, everyone who can
                        view the dashboard
  --view-roles <roles>  View permission: only these roles get the column
                        (comma-separated role names or ids; "" = no role list)
  --edit-users <users>  Edit permission (Field, Lookup and Subtable columns):
                        only these users may edit ("" = no user list). With no
                        users and no roles, everyone who can view the column
  --edit-roles <roles>  Edit permission: only these roles may edit ("" = no
                        role list)
  --formatting <json>   Field and report columns: the column's formatting, as a
                        report column's (show_milestones and
                        show_highlight_fields on the identifier, chip_colors,
                        number formatting, icon_rules, goal_style); "" clears
                        it
  --pathway-groups      Pathway columns listing more than one pathway: the list
                        opened from a row is grouped by pathway group, as the
                        record viewer's Pathways tab
  --no-pathway-groups   Pathway columns: one list, no group headings (the
                        default)
  --config <json>       Subtable, Lookup, Pathway: settings merged into the
                        column's own config, as a table column's (folder_id,
                        interaction_mode, …; a Pathway column's pathway_ids
                        list or all_pathways true). Report columns: merged into
                        report_column (expressions, occurrence,
                        task_data_point, from_field, to_field)
```

## Notes

Changes one column of a dashboard Sheet widget, as its row in the Sheet's settings: title, width, sort, Editable, Total, View and Edit permissions, formatting and its own settings. Only what is given changes. Its kind and field stay: remove it and add another to change those. Needs Edit on the dashboard.

**Examples**

```
update-sheet-column 12 "Job sheet" "Sell Price" --editable --edit-roles "Sales Manager,Admin"
update-sheet-column 12 p2 c3 --title "Customer phone" --width 15
update-sheet-column 12 p2 c1 --sort desc
update-sheet-column 12 p2 c4 --view-users "" --view-roles ""
update-sheet-column 12 p2 c2 --no-total --no-editable
```

- Positionals: the dashboard, the Sheet (slot id or name), the column (its key, or its title as `get-dashboard` and `get-dashboard-data` show it).
- `--title ""` goes back to the field's or column's own name; `--width ""` to automatic; `--sort none` stops sorting by it.
- `--view-users` / `--view-roles` and `--edit-users` / `--edit-roles` replace that list; `""` clears it.
- `--formatting '<json>'` replaces the column's formatting (`""` clears it); `--config '<json>'` merges into a Subtable, Lookup or Pathway column's own settings, or into a report column's. A Pathway column's new `pathway_id` must have no starting record or start on the Sheet's business object.

**Output:** `Updated column c2 "Sell": Field Sell Price (501), editable, total, edit: roles 5, 9 of Sheet "Job sheet" [p2] on dashboard 12 "Sales"; now revision 10`

**Common errors**

- `No column "X" on this Sheet (give its key or title). Columns: c1 (Job Name), c2 (Sell)`.
- `Nothing to change: give a setting flag (see --help)`.
- `A related record's field is always read-only: it can't be made editable`.
- `Subtable, Lookup, Pathway and Milestones columns do not sort`.

**Related:** `add-sheet-column`, `move-sheet-column`, `remove-sheet-column`, `get-dashboard`.

Related commands: [`create-folder`](create-folder.md), [`update-folder`](update-folder.md), [`create-report`](create-report.md), [`update-report`](update-report.md), [`create-dashboard`](create-dashboard.md), [`update-dashboard`](update-dashboard.md), [`update-dashboard-panel`](update-dashboard-panel.md), [`add-dashboard-widget`](add-dashboard-widget.md), [`update-dashboard-widget`](update-dashboard-widget.md), [`move-dashboard-widget`](move-dashboard-widget.md), [`add-sheet-column`](add-sheet-column.md), [`move-sheet-column`](move-sheet-column.md), [`add-dashboard-data-source`](add-dashboard-data-source.md), [`update-dashboard-data-source`](update-dashboard-data-source.md), [`set-filter`](set-filter.md), [`create-folder-sticker`](create-folder-sticker.md), [`update-folder-sticker`](update-folder-sticker.md), [`hide-folder-sticker`](hide-folder-sticker.md), [`show-folder-sticker`](show-folder-sticker.md), [`create-custom-field`](create-custom-field.md), [`update-custom-field`](update-custom-field.md), [`delete-folder-sticker`](delete-folder-sticker.md), [`reset-folder-stickers`](reset-folder-stickers.md), [`delete-custom-field`](delete-custom-field.md), [`delete-dashboard`](delete-dashboard.md), [`remove-dashboard-widget`](remove-dashboard-widget.md), [`remove-sheet-column`](remove-sheet-column.md), [`remove-dashboard-data-source`](remove-dashboard-data-source.md).
