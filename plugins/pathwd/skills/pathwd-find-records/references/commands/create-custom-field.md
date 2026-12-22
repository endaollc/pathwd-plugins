# create-custom-field

Runs with: path_manage_folders_reports(command: "create-custom-field", args: "<flags>") (change).

```
Usage: create-custom-field [options] <report-id>

Add a filter-only Custom Field to a report: a calculation (--expression,
expression syntax; task values as [Tasks.<task>.<value>]) or a Time Between
(--from/--to: today | field:<date field> | milestone:<name> | step:<name> |
task:<task>.<date>, or the same on a related record through to-one
relationships, e.g. milestone:Order Related PO.Received). On a Tasks report:
the row's own task ([CompletedOn] - [CreatedOn]; --from task:CreatedOn --to
task:CompletedOn) and its record through the business object ([Job.Amount];
field:Job.Sold Date). Compare it in the report filter with CUSTOMFIELD("name");
time spans compare in DAYS()/HOURS()...

Arguments:
  report-id                              Report ID

Options:
  --name <name>                          Custom Field name (unique among the report custom columns/fields)
  --expression <formula>                 Calculation, e.g. "[Total] - [Paid]"
  --from <source>                        Time Between start, e.g. milestone:Won or milestone:<Relationship>.<name> on a related record
  --to <source>                          Time Between end (same forms as --from)
  --from-occurrence <first|most_recent>  For milestone/step/task sources: first | most_recent (default most_recent)
  --to-occurrence <first|most_recent>    For milestone/step/task sources: first | most_recent (default most_recent)
  --context <text>                       The Custom Field's context: what it measures and why the filter compares it (at most 50,000 characters)
  --context-file <path>                  Read the context from a text or markdown file (instead of --context)
  --dry-run                              Print the column without saving
```

## Notes

Adds a Custom Field to a saved report: a calculation or a Time Between that the report's filter compares but the report doesn't show (the report builder's Custom Fields). Adding one doesn't change which records the report returns until a filter rule compares it.

**Examples**

```
create-custom-field 3830 --name "Days Open" --from "field:Created Date" --to today --context "Days since the job was created."
create-custom-field 3830 --name "Margin" --expression "[Total Sell of Job Items] - [Total Cost of Job Items]"
create-custom-field 2542 --name "Warehouse Days" --from "milestone:Fully Received" --to "milestone:Fully Delivered" --from-occurrence first
create-custom-field 6800 --name "PO Wait" --from "milestone:Order Related PO.Received" --to today --dry-run
create-custom-field 3830 --name "Measure Time" --from "task:Measure.CreatedOn" --to "task:Measure.CompletedOn"
create-custom-field 6120 --name "Age" --from "task:CreatedOn" --to today
```

- The report id is positional (`list-reports`, `get-report`); `--name` is required and must differ from the report's other computed columns and Custom Fields.
- **Calculation** (`--expression`): the calculation-field expression language, per record: `[Field]`, `[Relationship.Field]`, `+ - * /`, `IF(…)`, milestone/step entry dates, a task's values (`[Tasks.Measure.CompletedOn]`, `FIRST([Tasks.Measure.CompletedOn])`); no group totals.
- **Time Between** (`--from` and `--to`, both needed): `today`, `field:<date field>`, `milestone:<name>`, `step:<name>`, `task:<task>.<date>` (a task's `CreatedOn`, `CompletedOn`, `CancelledOn`, `FinishedOn` or `DueOn`), or the same on a linked record through one-to-one relationships (`milestone:Order Related PO.Received`; no linked record = no value). Milestone/step/task ends use the most recent time (or copy of the task) unless `--from-occurrence` / `--to-occurrence first`.
- **Then compare it** in the filter: `set-filter report 3830 --text '<the current formula> AND CUSTOMFIELD("Days Open") > DAYS(30)'` (time spans compare with `DAYS()`, `HOURS()`…). `get-filter report <id>` gives the current formula. To show the value as well, make it a column instead (`create-report --column`).
- On a Tasks report (one row per task) the names are the Tasks-report ones: `--expression "[CompletedOn] - [CreatedOn]"`, `--expression "[Job.Amount] * 2"`; `--from` / `--to` take `today`, `task:<date>` (the row's task: `task:CreatedOn`) and the record's dates through its business object (`field:Job.Sold On`, `milestone:Job.Won`, `task:Job.Install.CompletedOn`).
- Needs Edit on the report.

**Output:** `Added Custom Field "Days Open" to report 3830 — compare it with CUSTOMFIELD("Days Open") (set-filter report 3830)`. `--dry-run` prints the column it would add, without saving. `get-report 3830` shows it under `custom fields:`.

**Common errors**

- `Report 3830 already has a custom column or field named "X".`
- `Time Between source "X" must be today, field:<date field>, milestone:<name>, step:<name> or task:<task>.<date> (on a related record: milestone:<Relationship>.<name>)`; `Field "X" is not a date field (…)`; `Status is not a date of the task — a Time Between reads CreatedOn, CompletedOn, CancelledOn, FinishedOn, DueOn`.
- `Task columns and task dates are not available on this account yet`: the account's tasks aren't reportable yet; `Unknown task "X"` (names from `list-workflow-tasks`).
- `A Time Between Custom Field needs both --from and --to`; `Use --expression or --from/--to, not both`; `Provide --expression <formula> or --from/--to`.
- An expression parse error naming the unknown field or function.
- `<user> can't change report "Jobs Test Report" — they don't have Edit permission on report "Jobs Test Report", as in the web app.`

**Related:** `get-report` (Custom Fields, `[unused]` ones), `update-custom-field`, `delete-custom-field`, `set-filter report <id>`, `create-report --custom-field`.

Related commands: [`create-folder`](create-folder.md), [`update-folder`](update-folder.md), [`create-report`](create-report.md), [`update-report`](update-report.md), [`create-dashboard`](create-dashboard.md), [`update-dashboard`](update-dashboard.md), [`update-dashboard-panel`](update-dashboard-panel.md), [`add-dashboard-widget`](add-dashboard-widget.md), [`update-dashboard-widget`](update-dashboard-widget.md), [`move-dashboard-widget`](move-dashboard-widget.md), [`add-sheet-column`](add-sheet-column.md), [`update-sheet-column`](update-sheet-column.md), [`move-sheet-column`](move-sheet-column.md), [`add-dashboard-data-source`](add-dashboard-data-source.md), [`update-dashboard-data-source`](update-dashboard-data-source.md), [`set-filter`](set-filter.md), [`create-folder-sticker`](create-folder-sticker.md), [`update-folder-sticker`](update-folder-sticker.md), [`hide-folder-sticker`](hide-folder-sticker.md), [`show-folder-sticker`](show-folder-sticker.md), [`update-custom-field`](update-custom-field.md), [`delete-folder-sticker`](delete-folder-sticker.md), [`reset-folder-stickers`](reset-folder-stickers.md), [`delete-custom-field`](delete-custom-field.md), [`delete-dashboard`](delete-dashboard.md), [`remove-dashboard-widget`](remove-dashboard-widget.md), [`remove-sheet-column`](remove-sheet-column.md), [`remove-dashboard-data-source`](remove-dashboard-data-source.md).
