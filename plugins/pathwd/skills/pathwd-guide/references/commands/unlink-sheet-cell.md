# unlink-sheet-cell

Runs with: path_archive_record(command: "unlink-sheet-cell", args: "<flags>") (remove).

```
Usage: unlink-sheet-cell [options] <dashboard>

Unlink the record a Lookup cell of a dashboard Sheet row links to, as clearing
the cell in the Sheet does. The linked record itself is not changed;
update-sheet-cells --link links one again. It goes through the Sheet's own
save, with exactly your permissions in the web app: you must be able to view
the dashboard, and the record must be one of the Sheet's business object you
can see (a row the data source no longer matches can still be saved). The
Lookup column must be editable and let you edit it, and you need Edit on the
business object. Only in accounts with Dashboards turned on

Arguments:
  dashboard          Dashboard id or name

Options:
  --widget <sheet>   The Sheet: its slot id or name
  --record <id>      The row's record id
  --column <column>  The Lookup column: its key or title. Repeatable
```

## Notes

Unlinks the record a Lookup cell of a dashboard Sheet row links to, as clearing the cell in the Sheet does. The linked record itself is not changed. It goes through the Sheet's own save, with your permissions in the web app: the Lookup column must be editable and let you edit it, you need Edit on the business object, and the record must be one of the Sheet's business object you can see (a row the data source no longer matches can still be saved).

**Examples**

```
unlink-sheet-cell 12 --widget "Job sheet" --record 6a1f0c2e9b4d3a7e5c8f1234 --column Salesperson
unlink-sheet-cell 12 --widget p2 --record 6a1f0c2e9b4d3a7e5c8f1234 --column c4
```

- `--column`: the Lookup column's key or title; repeat it for several Lookup cells of the row.
- `update-sheet-cells --link "<column>=<record id>"` links a record again.

**Output:** `Saved record 6a1f0c2e9b4d3a7e5c8f1234 through Sheet "Job sheet" [p2] on dashboard 12 "Sales": Salesperson unlinked`, then the row as the Sheet now shows it.

**Common errors**

- `Column "Sell Price" is not a Lookup column`.
- `You can't edit column "Salesperson"`.
- `No column "X" on this Sheet …`.

**Related:** `update-sheet-cells`, `archive-sheet-record`, `unlink-record`.

Related commands: [`archive-record`](archive-record.md), [`unlink-record`](unlink-record.md), [`archive-sheet-record`](archive-sheet-record.md), [`create-record`](create-record.md), [`link-record`](link-record.md), [`update-sheet-cells`](update-sheet-cells.md).
