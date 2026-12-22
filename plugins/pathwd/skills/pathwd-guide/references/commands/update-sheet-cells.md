# update-sheet-cells

Runs with: path_update_record(command: "update-sheet-cells", args: "<flags>") (change).

```
Usage: update-sheet-cells [options] <dashboard>

Write cells of one row of a dashboard Sheet widget, as typing in the Sheet
does: --set <column>=<value> for Field cells, --link <column>=<record id> for
Lookup cells. It goes through the Sheet's own save, with exactly your
permissions in the web app: you must be able to view the dashboard, and the
record must be one of the Sheet's business object you can see (a row the data
source no longer matches can still be saved). The column must be editable and
let you edit it, and you need Edit on the business object. A column you may not
view is refused like one that doesn't exist. Prints the row as the Sheet now
shows it (and its totals). unlink-sheet-cell unlinks a Lookup cell;
archive-sheet-record archives the row. Only in accounts with Dashboards turned
on

Arguments:
  dashboard                  Dashboard id or name

Options:
  --widget <sheet>           The Sheet: its slot id (in brackets in
                             get-dashboard) or its name
  --record <id>              The row's record id (the id column of
                             get-dashboard-data --widget <sheet>)
  --set <column=value>       A Field cell: the column by key or title, then the
                             value as the record stores it (text, a number,
                             true/false, a date as YYYY-MM-DD or ISO, a
                             Selection option id; read as JSON when it parses;
                             "null" clears it). Repeatable
  --link <column=record id>  A Lookup cell: link the row's record to this
                             record (replaces the linked one). Repeatable
```

## Notes

Writes cells of one row of a dashboard Sheet widget, as typing in the Sheet does. It goes through the Sheet's own save, so it has exactly your permissions in the web app:

- you can view the dashboard;
- the column is editable and its Edit permission lets you edit it (a column you may not view is refused like one that doesn't exist);
- you have Edit on the business object;
- the record is one of the Sheet's business object you can see. A row the data source no longer matches (say your last edit took it out) can still be saved, as the record viewer would let you edit it.

**Examples**

```
update-sheet-cells 12 --widget "Job sheet" --record 6a1f0c2e9b4d3a7e5c8f1234 --set "Sell Price=18500"
update-sheet-cells 12 --widget p2 --record 6a1f0c2e9b4d3a7e5c8f1234 --set c2=18500 --set "Notes=Call back Friday"
update-sheet-cells 12 --widget p2 --record 6a1f0c2e9b4d3a7e5c8f1234 --set "Due Date=2027-01-15" --set "Rush=true"
update-sheet-cells 12 --widget p2 --record 6a1f0c2e9b4d3a7e5c8f1234 --link "Salesperson=6a1f0c2e9b4d3a7e5c8f9999"
update-sheet-cells 12 --widget p2 --record 6a1f0c2e9b4d3a7e5c8f1234 --set "Notes=null"
```

- `--widget`: the Sheet's slot id (in brackets on `get-dashboard`) or name. `--record`: the row's record id, the `id` column of `get-dashboard-data <dashboard> --widget <sheet>`.
- `--set <column>=<value>`: the column by key (`c2`) or title, then the value as the record stores it: text, a number, `true` / `false`, a date as `YYYY-MM-DD` or ISO, a Selection option id. A value that parses as JSON is read as JSON; `null` clears the cell. Repeat the flag for several cells of the row.
- `--link <column>=<record id>`: a Lookup cell: links the row's record to that record (the one linked before is replaced).
- To unlink a Lookup cell use `unlink-sheet-cell`; to archive the row's record, `archive-sheet-record`.

**Output**

```
Saved record 6a1f0c2e9b4d3a7e5c8f1234 through Sheet "Job sheet" [p2] on dashboard 12 "Sales": Sell Price = 18500
id                       | Job Name   | Sell Price | Salesperson
-------------------------|------------|------------|------------
6a1f0c2e9b4d3a7e5c8f1234 | Lake House | $18,500.00 | Todd Demo
totals (every matching record): Sell Price $1,372,701.55
```

The row is printed as the Sheet now shows it, with the totals.

**Common errors**

- `No column "X" on this Sheet (give its key or title). Columns: …` (also for a column you may not view).
- `You can't edit column "Sell Price"`; `Column "Job Name" can't be edited`.
- `You don't have permission to edit these records`.
- `Record … can't be changed through this Sheet` (a deleted record, one of another business object, or one you can't see).
- `Column "Notes" can't be edited on this row` (the column's per-row View rule hides the cell there).

**Related:** `get-dashboard-data` (the Sheet's rows and record ids), `unlink-sheet-cell`, `archive-sheet-record`, `update-record`.

Related commands: [`update-record`](update-record.md), [`unarchive-record`](unarchive-record.md), [`unarchive-record-file`](unarchive-record-file.md), [`set-appointment`](set-appointment.md), [`update-record-note`](update-record-note.md), [`update-record-file`](update-record-file.md), [`update-message`](update-message.md), [`archive-sheet-record`](archive-sheet-record.md), [`unlink-sheet-cell`](unlink-sheet-cell.md).
