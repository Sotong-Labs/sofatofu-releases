# Workspace configuration

A workspace defines three things: the currency for deal values, the deal stages, and the custom fields. Every member can read these settings, but only owners can change them.

## Read the settings

```text
workspace get {}
```

`workspace get` returns the workspace `name`, your `role`, the deal `currency`, and every stage and field in the `stages` and `fields` arrays. `currency` is `null` until an owner sets one. The arrays are always complete, because this operation has no list limits.

Each stage item has `id`, `name`, `position`, `outcome` and `archived`. `position` is the index of the stage among all stages from 0, archived stages included, so the first stage has position 0. `outcome` is `open`, `won` or `lost`: a `won` or `lost` stage ends a deal. Each field item has `id`, `record_type`, `name`, `type`, `currency`, `options` and `archived`. Stages and fields also carry their creation and update times, and a `change_id` while that change is still in history. Each option has `id`, `name` and `archived`. The `options` array lists all options in their configured order, including archived options.

## Change one setting

Pass the `read_id` from `workspace get` to `workspace configure`. Each call takes exactly one of `currency`, `name`, `stage` or `field`, along with `reason` and `read_id`.

Each example below is a separate write with its own `read_id`.

Creating a stage or field returns its new ID in `ids`. An update returns `effect` and includes `change_id` only when a value changes. If no values change, it returns `{"effect":{"updated":0}}` and does not affect whether you can undo earlier changes.

When you report a change, say what changed.

## Set the deal currency

```text
workspace configure {"currency":"EUR","reason":"Company reports deal values in euro","read_id":"<read_id>"}
```

Use an ISO 4217 code such as `EUR` or `USD`. Set the currency before you write any deal value.

Once a currency is set, `workspace configure` can't replace it. You can reverse the change that set it, but only if no active deal has a value and the reversal passes the checks in [Resolve a rejected reversal](changes.md#resolve-a-rejected-reversal).

## Rename the workspace

```text
workspace configure {"name":"Acme Sales","reason":"Match the team's name","read_id":"<read_id>"}
```

Only an owner can rename the workspace. The change history records the rename, and you can reverse it like any other configuration change.

## Create or change a stage

Pass `stage` a JSON object. To create a stage, give it a `name` and leave out `id`. To update one, pass its `id` from `workspace get` along with the fields to change.

Create a stage at position 1, between the first and the second stage:

```text
workspace configure {"stage":{"name":"qualified","position":1},"reason":"Separate qualified leads from new enquiries","read_id":"<read_id>"}
```

Rename a stage:

```text
workspace configure {"stage":{"id":"s2t6u0v4w8x1","name":"negotiation"},"reason":"Match the sales team's stage name","read_id":"<read_id>"}
```

Move a stage to the start:

```text
workspace configure {"stage":{"id":"s2t6u0v4w8x1","position":0},"reason":"Show new enquiries first","read_id":"<read_id>"}
```

Mark a stage as won:

```text
workspace configure {"stage":{"id":"s2t6u0v4w8x1","outcome":"won"},"reason":"Deals in this stage are signed","read_id":"<read_id>"}
```

Archive a stage:

```text
workspace configure {"stage":{"id":"s2t6u0v4w8x1","archived":true},"reason":"Stop using this sales stage","read_id":"<read_id>"}
```

What to know about stages:

- Names hold 1 to 255 characters and must be unique, archived names included. Comparison ignores case and extra whitespace.
- A create or a move with `position` puts the stage at that index. The other stages keep their order, and only the named stage changes, so the change has one record. A position past the end puts the stage last, and a new stage with no position goes last. A move to the current position of the stage changes nothing.
- The first active stage is the stage of a new deal that names no stage.
- A deal is open when its stage's `outcome` is `open`. New workspaces start with four stages: `lead` and `in_progress` have outcome `open`, `won` has outcome `won`, and `lost` has outcome `lost`. If you omit `outcome` when creating a stage, it defaults to `open`. If you omit it when updating a stage, the current outcome stays unchanged. To list open deals, use `{"stage":{"in":[...]}}` with the names of stages whose outcome is `open`, or `{"stage":{"not_in":[...]}}` with the names of stages whose outcome is `won` or `lost`.
- Deal operations use stage names, not stage IDs. Deal writes accept only active stages. Stage filters also accept archived stages.
- Archived stages stay in `workspace get`. Set `archived` to `false` to make one active again.
- Reversing a stage's creation archives the stage, and it keeps its name and its place in the order.
- Reversing a move puts the stage back in its old place. If another stage now holds that place, the reversal fails with `reversal_conflict`. Move the stage again with a new change.

## Create or change a custom field

Pass `field` a JSON object. To create a field, leave out `id` and supply `record_type`, `name` and `type`. The types are `text`, `long_text`, `number`, `currency`, `date`, `year`, `checkbox`, `select` and `multi_select`. A `year` field holds an integer from 1 to 9999, such as `2026`. A `long_text` field holds text that keeps its line breaks, such as notes. A `select` field holds one option, and a `multi_select` field holds a list of options, such as tags. A `checkbox` field is always `true` or `false`. When you create one, every record of its type starts as `false`. This does not change the records' `updated_at` or add record changes to the ledger.

Create a select field with three options:

```text
workspace configure {"field":{"record_type":"company","name":"Region","type":"select","options":[{"name":"EMEA"},{"name":"AMER"},{"name":"APAC"}]},"reason":"Assign companies to sales regions","read_id":"<read_id>"}
```

A currency field needs its own ISO 4217 currency code:

```text
workspace configure {"field":{"record_type":"deal","name":"Budget","type":"currency","currency":"USD"},"reason":"Record budgets quoted in US dollars","read_id":"<read_id>"}
```

To update a field, pass its `id` and one or more of `name`, `options` and `archived`. For example, add an option to a select field:

```text
workspace configure {"field":{"id":"f9g3h7j1k5l8","options":[{"name":"LATAM"}]},"reason":"Assign Latin America its own sales region","read_id":"<read_id>"}
```

Move an option to the start:

```text
workspace configure {"field":{"id":"f9g3h7j1k5l8","options":[{"id":"o4p8q2r6s0t3","position":0}]},"reason":"Show the largest region first","read_id":"<read_id>"}
```

Archive an option:

```text
workspace configure {"field":{"id":"f9g3h7j1k5l8","options":[{"id":"o4p8q2r6s0t3","archived":true}]},"reason":"Stop assigning companies to this region","read_id":"<read_id>"}
```

What to know about fields:

- Field and option names hold 1 to 255 characters. Field names must be unique within a record type, archived names included. Comparison ignores case and extra whitespace.
- `record_type`, `type` and `currency` can't change. If one is wrong, archive the field and create a new one with a different name.
- Only a currency field accepts `currency`, and only a `select` or `multi_select` field accepts `options`.
- To add an option, send `name` without `id`. To change an option, send its `id` with one or more of `name`, `position` and `archived`. Options you leave out keep their names and `archived` values, but their indexes can change when you add or move another option. Option names must be unique within the field, including archived options.
- Use `position` to insert or move an option to an index in `options`. Indexes start at 0 and include archived options. Other options keep their relative order. A position past the end puts the option last. A new option without `position` also goes last. Setting only `position` to the option's current index changes nothing. Sofatofu applies option entries in the order you send them.
- You can't delete options. To stop using one, set its `archived` to `true`, also while records hold it. To use it again, set `archived` to `false`. A field keeps at least one active option, so to stop using all of them, archive the field.
- Reversing a field update restores the earlier option names, `archived` values and order. It archives any options the update added and places them at the end of the list. While records hold an option that the reversal would archive, it fails with `linked` and the count of those records. Undo the later changes that set the option, or change the option on those records, then retry. If another option now holds a name that the reversal would give back, it fails with `reversal_conflict`. Rename that option, then retry.
- Records keep the archived options that they hold, and record reads show their names. A record write can't add an archived option to a record. Filters accept archived options.
- To stop using a field, set `archived` to `true`. Archived fields stay in `workspace get`, but record writes and filters reject them, and record reads leave out their values. The stored values are kept, so they come back if you set `archived` to `false`.
- Reversing a field's creation archives the field, and the field keeps its name. While records hold values in the field, the reversal fails with `linked` and the count of those records. The same applies to reversing a change that made the field active. Undo the later changes that wrote the values or clear the values, then retry. For a checkbox, only checked records count: uncheck the field on them, or undo the changes that checked it, then retry. To stop using the field and keep its values, archive it instead.
