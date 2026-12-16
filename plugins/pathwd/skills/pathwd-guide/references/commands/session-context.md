# session-context

Runs with: path_account(command: "session-context", args: "<flags>") (read-only).

```
Usage: session-context [options]

Show the session context in full: the account and its context, the account's
roles with the names of the members who hold each (names only: no user ids or
email addresses; for deciding who is responsible for something, e.g. before
assigning, routing or notifying work), the pathways you can start from the
dashboard with their context, and your process context (guidance for your roles
on the business objects you can view or edit). The account, dashboard pathways
and process context are also given automatically at sign-in, on use-account and
before the first command of every session; the roles only here. Run it to
reload them, e.g. after your context was compacted. A person's email address is
the Email field of their People record, found by name with find-records
--bo-name People when you can view People, as in the web app

Options:
```

## Examples

- args: `--account 1234`

## Notes

The session context of the current account, in full: the account and its context (what the business does and how it uses PATH), the account's roles with the names of the active members who hold each (names only: no email addresses or user ids), the pathways the user can start from the dashboard with their context, and the user's process context (what the designers wrote for the user's roles on the business objects they work with). It changes nothing.

**Examples**

```
session-context
session-context --account 1668
```

- The first command of every session, and `use-account`, already give the session context without the roles; this command prints it in full, the roles included. The roles and who holds each are for deciding who is responsible for something, e.g. before assigning, routing or notifying work, and answer who works here; no other command's output lists the account's people (`list-users`, for Admins and User Admins, lists them by user). Run it when the context is no longer in view (after a context compaction, in a long conversation), when the user asks who works here or who handles something, or before planning work in an account. A person's email address is the Email field of their People record, found by name with `find-records --bo-name People --logic 'CONTAINS([Person Name], "<name>")'` when the user can view People, as in the web app.
- It is always printed in full, whatever was shown before. Other commands show each piece of designer context (a business object's, a field's, a pathway's) once per session and leave it out after that; `--with-context` on those commands repeats it.
- `--account` reads another account's session context for this call only; the saved account doesn't change (`use-account` changes it).

**Output**

```
Session context (loaded once per session; "path session-context" reloads it):

Account: Intersellar Windows and Doors DEMO (1668) · time zone America/Chicago · country US
  Account context:
    **Intersellar Windows and Doors**
    …

Roles and who holds them (14 roles; every member also has All Users; 12 deactivated members not listed):
  Accounting: AB Admin, AT Admin, Todd Demo
  Fulfillment: AB Admin, Kim Ortiz
  QBO Integration (disabled): AT Admin
  Service Manager: (no one)
  …

Dashboard pathways (19):
  25821  Create Tracking Labels
  26209  Create Commercial Project
  …

Process context (0):
  (none)
```

- `Account:` the account's name, id, time zone and country (a child account adds `child of account <id> (design inherited)`), then its Account context (left out when the designers wrote none).
- `Roles and who holds them`: one line per role, `<role>: <names>`, with the active members who hold it by name (`(no one)` when nobody does), All Users left out (everyone has it), a disabled role marked `(disabled)`; members with no role but All Users on a last `(no role but All Users): <names>` line. Names only: no email addresses, no user ids. The heading counts the deactivated members, who aren't listed. The name is what commands that take a user accept (`assign-task --user`, `create-task --assign-to`). A role's responsibilities are in the process context below and in `list-roles`.
- The automatic copy (first command of a session, `use-account`) has `Roles: "path session-context" lists the account's roles and who holds each (names only)` in place of this block.
- `Dashboard pathways`: the same list as `pathway-run available --from dashboard`, each with its context.
- `Process context`: what the designers wrote for the user's roles, grouped by business object; `(none)` when they wrote none.
- On this connection a second part follows the output: PATH's core ideas and the list of guides.

**Common errors**

- `Missing --account <id>. Run "path list-accounts" to see available accounts.`: no account is saved yet; `list-accounts`, then `use-account <id>`.

**Related:** `use-account`, `list-accounts`, `get-account` (the account part alone), `list-users`, `pathway-run available`.

Related commands: [`list-accounts`](list-accounts.md), [`use-account`](use-account.md), [`get-account`](get-account.md), [`get-profile`](get-profile.md), [`get-notification-settings`](get-notification-settings.md), [`list-users`](list-users.md), [`list-roles`](list-roles.md), [`web-link`](web-link.md), [`clear-cache`](clear-cache.md), [`find-records`](../../../pathwd-find-records/references/commands/find-records.md).
