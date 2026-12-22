# create-dashboard

Runs with: path_manage_folders_reports(command: "create-dashboard", args: "<flags>") (change).

```
Usage: create-dashboard [options]

Create an empty dashboard (no rows), as the web's + next to Dashboards: Admins
and Designers only. You become its owner. Build it with update-dashboard
--layout, or in the web app's builder. Only in accounts with Dashboards turned
on

Options:
  --name <name>                   Dashboard name (unique in the account)
  --context <text>                The dashboard's context: what it is for, who
                                  uses it, how to read it (at most 50,000
                                  characters)
  --context-file <path>           Read the dashboard's context from a text or
                                  markdown file (instead of --context)
  --share-with-child-accounts     Share it with the account's child accounts
                                  (default: on when you can share)
  --no-share-with-child-accounts  Don't share it with the account's child
                                  accounts
```

## Notes

Creates an empty dashboard (no rows), as the **+** next to Dashboards in the web app's side menu does. The user becomes its owner. Its rows, panels and tabs are built afterwards with `update-dashboard --layout`, or in the web app's builder. Only Admins and Designers can create a dashboard, in an account with dashboards turned on.

**Examples**

```
create-dashboard --name "Sales"
create-dashboard --name "Ops" --context "Daily install and delivery numbers for the ops meeting."
create-dashboard --name "Branch KPIs" --share-with-child-accounts
```

- `--name` is required and unique in the account.
- `--context` / `--context-file`: what the dashboard is for, who uses it, how to read it (at most 50,000 characters).
- `--share-with-child-accounts` / `--no-share-with-child-accounts`: whether the account's child accounts get it. Left out, PATH shares it when the user can share.
- Who else may open it is set in the web app (the dashboard's settings, Permissions tab).

**Output:** `Created dashboard 40 "Ops" (no rows yet). Build it: update-dashboard 40 --layout '<json>' (get-dashboard 40 --layout-json shows the shape).`

**Common errors**

- `<user> can't create a dashboard — only Admins and Designers can create dashboards, as in the web app.`
- A 422 naming `name`: the account already has a dashboard with that name.
- `Dashboards are turned off in account 1234: …`.

**Related:** `update-dashboard`, `get-dashboard`, `list-dashboards`.

Related commands: [`create-folder`](create-folder.md), [`update-folder`](update-folder.md), [`create-report`](create-report.md), [`update-report`](update-report.md), [`update-dashboard`](update-dashboard.md), [`update-dashboard-panel`](update-dashboard-panel.md), [`add-dashboard-widget`](add-dashboard-widget.md), [`update-dashboard-widget`](update-dashboard-widget.md), [`move-dashboard-widget`](move-dashboard-widget.md), [`add-sheet-column`](add-sheet-column.md), [`update-sheet-column`](update-sheet-column.md), [`move-sheet-column`](move-sheet-column.md), [`add-dashboard-data-source`](add-dashboard-data-source.md), [`update-dashboard-data-source`](update-dashboard-data-source.md), [`set-filter`](set-filter.md), [`create-folder-sticker`](create-folder-sticker.md), [`update-folder-sticker`](update-folder-sticker.md), [`hide-folder-sticker`](hide-folder-sticker.md), [`show-folder-sticker`](show-folder-sticker.md), [`create-custom-field`](create-custom-field.md), [`update-custom-field`](update-custom-field.md), [`delete-folder-sticker`](delete-folder-sticker.md), [`reset-folder-stickers`](reset-folder-stickers.md), [`delete-custom-field`](delete-custom-field.md), [`delete-dashboard`](delete-dashboard.md), [`remove-dashboard-widget`](remove-dashboard-widget.md), [`remove-sheet-column`](remove-sheet-column.md), [`remove-dashboard-data-source`](remove-dashboard-data-source.md).
