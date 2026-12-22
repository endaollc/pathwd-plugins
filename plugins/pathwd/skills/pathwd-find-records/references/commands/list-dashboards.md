# list-dashboards

Runs with: path_folders_reports(command: "list-dashboards", args: "<flags>") (read-only).

```
Usage: list-dashboards [options]

List the dashboards the user can open, by name: id, rows, sharing (inherited
from the parent account, or shared with child accounts), access (owner, or view
plus edit / delete) and name; under the table each one's context. get-dashboard
<id> shows one with its layout. Only in accounts with Dashboards turned on

Options:
```

## Notes

Lists the dashboards the user can open, as the web app's Dashboards section in the side menu does: their own account's and any a parent account shares with this one, by name. Dashboards exist only in accounts where they are turned on (Designer → Account Settings → Feature Flags → Dashboards); elsewhere every dashboard command refuses.

**Examples**

```
list-dashboards
list-dashboards --fields id,name
```

**Output**

```
id | rows | sharing   | access     | name
---|------|-----------|------------|-------------
12 | 2    |           | owner      | Sales
30 | 0    | inherited | view       | Company KPIs
31 | 4    | shared    | view, edit | Ops
[3 dashboards]

Dashboard context:
  Sales (12): Weekly sales meeting.
```

- `rows`: how many rows the layout has (0: nothing built yet).
- `sharing`: `inherited` (the parent account's: read-only here), `shared` (shared with this account's child accounts), blank otherwise.
- `access`: what the user may do with it: `owner` (everything), or `view` plus `edit` / `delete`.
- Each dashboard's context follows the table, once per session.

**Common errors**

- `Dashboards are turned off in account 1234: …`: the account doesn't have dashboards.

**Related:** `get-dashboard`, `create-dashboard`, `update-dashboard`, `delete-dashboard`, `list-reports`.

Related commands: [`list-folders`](list-folders.md), [`list-reports`](list-reports.md), [`get-report`](get-report.md), [`run-report`](run-report.md), [`get-dashboard`](get-dashboard.md), [`get-dashboard-data`](get-dashboard-data.md).
