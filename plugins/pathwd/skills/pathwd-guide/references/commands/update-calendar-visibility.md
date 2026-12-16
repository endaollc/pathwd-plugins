# update-calendar-visibility

Runs with: path_my_settings(command: "update-calendar-visibility", args: "<flags>") (change).

```
Usage: update-calendar-visibility [options]

Show or hide calendars and calendar groups on your Calendar page ("My
Calendars"), the way its checkboxes save them

Options:
  --show <calendars>     Calendars to show: ids or names, comma-separated
  --hide <calendars>     Calendars to hide: ids or names, comma-separated
  --show-group <groups>  Calendar groups to show (every calendar in them): ids
                         or names, comma-separated
  --hide-group <groups>  Calendar groups to hide (every calendar in them): ids
                         or names, comma-separated
  --show-all             Show every calendar first (then --hide / --hide-group
                         apply)
  --hide-all             Hide every calendar first (then --show / --show-group
                         apply)
```

## Notes

Shows or hides calendars on the user's own Calendar page, as ticking and unticking them under "My Calendars" does. It changes only what this user sees: the calendars themselves, their events and who they are shared with stay as they are (`share-calendar` changes who can see a calendar).

**Examples**

```
update-calendar-visibility --hide "Truck 6,Truck 7"
update-calendar-visibility --show 60232
update-calendar-visibility --hide-group Delivery
update-calendar-visibility --hide-all --show "Brian Danna,Installation Forecast"
update-calendar-visibility --show-all
```

- Calendars and groups are given by id or name (case-insensitive), comma-separated; only those the user can see (`list-calendars`, `list-calendar-groups`).
- Calendar groups have no setting of their own: `--show-group` / `--hide-group` show or hide every calendar in the group, as ticking the group does. A group shows as ticked when all its calendars are shown.
- Order: `--show-all` / `--hide-all` first, then groups, then single calendars, so a narrower flag wins: `--hide-group Delivery --show "Truck 6"` hides the Delivery group except Truck 6. To copy a checked list exactly, use `--hide-all --show <every checked calendar>`.
- Calendars created or shared with the user later show until they hide them (what is saved is the hidden list).
- Another member's calendars: `--as-user` (account Admins only).

**Output:** one line with the count shown and the hidden calendars, e.g.

```
Updated the calendar visibility of Jane Smith: 12 of 41 calendars shown
hidden: Truck 6, Truck 7, Isuzu
```

`get-calendar-visibility` lists every calendar with `shown` yes / no and each group's `calendars shown` (all, none or "3 of 5").

**Common errors**

- `Nothing to change — give --show, --hide, --show-group, --hide-group, --show-all or --hide-all`.
- `Unknown calendar "Truck 9" (or one this user can't see). Calendars: …`: check the name with `list-calendars` (run with the same `--as-user`).
- `Truck 6: given in both --show and --hide`.

**Related:** `get-calendar-visibility`, `list-calendars`, `list-calendar-groups`, `list-calendar-events`.

Related commands: [`mark-notification-read`](mark-notification-read.md), [`mark-all-notifications-read`](mark-all-notifications-read.md), [`pin-notification`](pin-notification.md), [`update-notification-settings`](update-notification-settings.md), [`update-profile`](update-profile.md).
