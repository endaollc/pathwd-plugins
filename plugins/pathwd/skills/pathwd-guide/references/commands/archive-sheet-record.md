# archive-sheet-record

Runs with: path_archive_record(command: "archive-sheet-record", args: "<flags>") (remove).

```
Usage: archive-sheet-record [options] <dashboard>

Archive the record of a dashboard Sheet row, as the row's archive button does
(only a Sheet with Archive record on has one). unarchive-record brings it back.
It goes through the Sheet's own save, with exactly your permissions in the web
app: you must be able to view the dashboard, and the record must be one of the
Sheet's business object you can see (a row the data source no longer matches
can still be saved). You also need Archive permission on the business object.
Only in accounts with Dashboards turned on

Arguments:
  dashboard         Dashboard id or name

Options:
  --widget <sheet>  The Sheet: its slot id or name
  --record <id>     The row's record id
```

## Notes

Archives the record of a dashboard Sheet row, as the row's archive button does. Only a Sheet with **Archive record** on has that button (`update-dashboard-widget <dashboard> <sheet> --archive` turns it on, for people who can edit the dashboard). You need Archive permission on the record's business object, and you must be able to view the dashboard. The record must be one of the Sheet's business object you can see; a row the data source no longer matches can still be archived. `unarchive-record` brings it back.

**Examples**

```
archive-sheet-record 12 --widget "Job sheet" --record 6a1f0c2e9b4d3a7e5c8f1234
```

**Output:** `Saved record 6a1f0c2e9b4d3a7e5c8f1234 through Sheet "Job sheet" [p2] on dashboard 12 "Sales": archived`, then the row as the Sheet now shows it.

**Common errors**

- `This Sheet doesn't archive records`.
- `You don't have permission to archive these records`.
- `Record … can't be changed through this Sheet` (a deleted record, one of another business object, or one you can't see).

**Related:** `update-sheet-cells`, `unlink-sheet-cell`, `archive-record`, `unarchive-record`.

Related commands: [`archive-record`](archive-record.md), [`unlink-record`](unlink-record.md), [`unlink-sheet-cell`](unlink-sheet-cell.md), [`create-record`](create-record.md), [`link-record`](link-record.md), [`unarchive-record`](unarchive-record.md).
