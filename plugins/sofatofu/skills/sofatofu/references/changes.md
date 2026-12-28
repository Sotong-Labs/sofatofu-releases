# Change history and reversal

Any member can read change history. Change reads have no `read_id`. Changes and copies of deleted records expire after 90 days. After that, you can no longer reverse them.

## Find a change

The examples use the default setup. Read `workspace get` first for the type and field keys (with `include_archived: true` for archived parts). List the changes for one record:

```text
change list {"record_type":"deal","record_id":"k7m2p9qx4dz1","limit":20}
```

Or find deal creations, updates and deletions during a period (not reversals):

```text
change list {"since":"2026-09-01T00:00:00Z","until":"2026-09-30T23:59:59Z","operation":"record.deal","limit":100}
```

Omit filters to list all changes, newest first. If you combine filters, each change must match them all.

| Key                           | Use                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `record_type` and `record_id` | Find changes to one record or configuration item, including reversals. Pass both keys. For a record, `record_type` is its type key, such as `deal`. For the schema, it is `type`, `field`, `option` or `workspace`, and for access, `member` or `invitation`. `record_id` is the item's key for a type, `<type>.<key>` for a field, such as `deal.value`, and its `id` otherwise. `record get`, `workspace get`, `member list` or `invitation list` returns them. |
| `operation`                   | Match an operation name or prefix. Use `record.` for record writes across types or `record.deal.update` for deal updates.                                                                                                                                                                                                                                                                                                                                         |
| `author`                      | Filter by the author's user ID.                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `reason`                      | Find changes whose reason contains this text, ignoring case.                                                                                                                                                                                                                                                                                                                                                                                                      |
| `since`, `until`              | Set inclusive time limits with ISO 8601 date-times ending in `Z` or an offset.                                                                                                                                                                                                                                                                                                                                                                                    |
| `limit`                       | Set to `0` to return the number of matches without change details.                                                                                                                                                                                                                                                                                                                                                                                                |

Operation names include:

- `record.<type>.create`, `record.<type>.update`, `record.<type>.delete`
- `change.reverse`
- `workspace.create`, and `workspace.rename` for a change of the workspace name only
- `workspace.<part>.create` or `workspace.<part>.update` for a schema change, where `<part>` is the first of `type`, `field` and `option` that the change writes. It is `create` when the change adds every part of that kind that it writes, else `update`.
- `account.invitation.create`, `account.invitation.revoke`, `account.member.create`, `account.member.update`, `account.member.remove`

## Inspect changed values

```text
change get {"id":"m5n1p8q2r7s4","limit":100}
```

Read `records.items` for the affected items, including each type, field and option in a schema change. Pass `records.next.cursor` as `cursor` for the next page. Use each item's `type` and `id` to identify it. A creation has only `after`, including initial values. A record deletion has only `before`. For an update, `before` is the whole record and `after` holds only the values that changed.

Identify the author by `author.id`. `author.name` is their current name, even after they leave the workspace.

## Reverse a change

Reversing restores the `before` values as a new change, with your reason. The original history stays intact. Reversing a creation deletes the records it created, and reversing a deletion restores the deleted records. Reversing the creation of a record type, field, or option archives it, and records keep the values they hold.

Inspect the change first and check `reversibility`:

- `all`: you can undo every record of the change now.
- `some`: you can undo only some records. Run `change get` and pass the items with `reversible: true` in `record_ids`.
- `none`: you can't undo any record. The kind of change can't be undone, or later changes touched every record. Member access changes and workspace creation can't be undone.

`reversible: true` means this is the latest change to the record, not that the undo must succeed. Reversing a later change does not make an earlier one reversible. Adding a record that links to the target does not change the target. No two changes with `reversibility: "all"` share a record, so undoing one never blocks another.

If undoing an update would put back an archived option, restore the option with `workspace configure` (`archived: false`) or make a new change instead. Do not rely on an undo or restore to check [duplicate rules](records.md#unique-and-duplicate-rules).

Omit `record_ids` only when the request covers every item. Otherwise list just the record or configuration IDs to reverse. Do not read the target records for a `read_id`.

For example, restore one person from a deletion of many and leave the others deleted:

```text
change get {"id":"m5n1p8q2r7s4"}
change reverse {"id":"m5n1p8q2r7s4","record_ids":["c4d8e2f6g0h3"],"reason":"Restore the contact removed by mistake"}
```

Either every selected record is reversed or none is. You can reverse the rest later. A selection that includes an already-reversed record returns `reversal_conflict`.

Allow for links outside your selection. A restore needs its link targets to exist. An undo cannot delete a record that active records still link to.

When you report a reversal, give the number of items reversed and the new `change_id`.

## Resolve a rejected reversal

Ask before deleting or relinking other records outside the request. If the request covers the correction, you can use `record update` instead. Report the error, what you did, and what is still blocked.

In a `duplicate` entry, `existing_id` names the record that holds the key now. A `linked` entry for a blocked deletion has `field: "record_ids"`, and its `count` and `records` work as in [Delete records](records.md#delete-records).
