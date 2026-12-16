# Workspace configuration

## Read the schema

```text
workspace get {}
```

`workspace get` returns the workspace `id` and `name`, your `role`, the `system_fields` that every record has (`id`, `source_id`, `created_at`, `updated_at`), and the record types in `types`. Archived types, fields, options, and back links are left out. Send `{"include_archived":true}` to see them, marked with `archived: true`.

Each type has:

- `key`, the stable key that record operations use, and `name` and `plural`, which members see.
- `icon`, a [Lucide](https://lucide.dev/icons) icon name or `null`, and `title`, the key of the text field that names a record.
- `fields`, in the order members see. Each field has `key`, `name`, `type`, and the settings of its type, such as `many`, `to`, `back`, `min`, `currency`, and `options`. Each option has `id`, `name`, and `icon` when it has one. A status option also has its `outcome`.
- `required`, the lists of field keys that a record must fill. A record needs a value in every field of at least one list. `[]` means that no field needs a value.
- `unique` and `duplicates`, the [rules](records.md#unique-and-duplicate-rules) of the type.
- `back_links`, the incoming links for which the source field defines a `back`: the back link's `key` and `name`, and the type and field that hold the link in `from` and `field`. The `name` is the field's `back.name`, or the `plural` of the type in `from` when `back` has no `name`. For counts and linked IDs, see [Read records by ID](records.md#read-records-by-id).

## Change the schema

Only owners and admins can change the schema. Pass the `read_id` from `workspace get` to `workspace configure`, with a `reason`, and `name`, `types`, or both.

In `types`, identify each type and field by `key` and each existing option by `id`. Only what you send changes. A field or an option that you leave out stays as it is. One call can patch several types in one change. To change an archived part, read with `include_archived: true` first.

If the result is `{"effect":{"created":0,"updated":0}}`, the write does not affect whether you can undo earlier changes.

The examples below show changes to the default setup. Check the current schema first: reuse the type and field keys and option IDs from `workspace get`. Each example is a separate write with its own `read_id`. To add a record type, see [Design record types](record-types.md).

Rename the workspace:

```text
workspace configure {"name":"Acme Sales","reason":"Match the team's name","read_id":"<read_id>"}
```

## Change a field

Set a currency code on a field that has none, such as the deal `value` field in the default setup:

```text
workspace configure {"types":[{"key":"deal","fields":[{"key":"value","currency":"EUR"}]}],"reason":"Company reports deal values in euro","read_id":"<read_id>"}
```

Add a select field with three options to companies:

```text
workspace configure {"types":[{"key":"company","fields":[{"key":"region","name":"Region","type":"select","options":[{"name":"EMEA"},{"name":"AMER"},{"name":"APAC"}]}]}],"reason":"Assign companies to sales regions","read_id":"<read_id>"}
```

Rename a field:

```text
workspace configure {"types":[{"key":"deal","fields":[{"key":"value","name":"Amount"}]}],"reason":"Match the sales team's term","read_id":"<read_id>"}
```

Name the back link of a link field. Send `"back":{"name":null}` to remove the name, so the back link takes the plural of the linking type again:

```text
workspace configure {"types":[{"key":"deal","fields":[{"key":"company","back":{"name":"Accounts"}}]}],"reason":"Match the sales team's term","read_id":"<read_id>"}
```

Archive a field the team no longer uses. This default-setup example archives a person's job title:

```text
workspace configure {"types":[{"key":"person","fields":[{"key":"job_title","archived":true}]}],"reason":"The team no longer tracks job titles","read_id":"<read_id>"}
```

## Add or change a rollup

A [rollup](record-types.md#rollups) counts or measures the records that link to a record. Add one to companies that shows the time of their latest activity, through the activity `company` link of the default setup:

```text
workspace configure {"types":[{"key":"company","fields":[{"key":"last_activity","name":"Last activity","type":"rollup","link":"activity.company","aggregate":"max","field":"occurred_at"}]}],"reason":"Show when the team last worked with each company","read_id":"<read_id>"}
```

To change a rollup, send its `key` and the settings that change. A sent `filter` replaces the stored filter, and `null` removes a setting. Each line is a separate change: use only meetings, then remove the filter.

```text
workspace configure {"types":[{"key":"company","fields":[{"key":"last_activity","name":"Last meeting","filter":{"kind":"Meeting"}}]}],"reason":"Show when the team last met each company","read_id":"<read_id>"}
workspace configure {"types":[{"key":"company","fields":[{"key":"last_activity","name":"Last activity","filter":null}]}],"reason":"Show the latest activity of any kind","read_id":"<read_id>"}
```

## Change options and stages

To add a step to a pipeline, add an option to its status field. This default-setup example puts a deal stage at position 1, between the first and second stages:

```text
workspace configure {"types":[{"key":"deal","fields":[{"key":"stage","options":[{"name":"Qualified","position":1}]}]}],"reason":"Separate qualified leads from new enquiries","read_id":"<read_id>"}
```

To track a second process with its own steps on the same type, add a second status field. This default-setup example adds retainers beside the deal stages. Each status field gets the `required` rules of its process, and the open-deal rollups count the deals that are open in either field:

```text
workspace configure {"types":[{"key":"deal","required":[["name","stage","company"],["name","stage","people"],["name","retainer_stage","company"],["name","retainer_stage","people"]],"fields":[{"key":"retainer_stage","name":"Retainer stage","type":"status","options":[{"name":"Contract sent"},{"name":"Active"},{"name":"Ended","outcome":"done"}]}]},{"key":"company","fields":[{"key":"open_deals","filter":{"or":[{"stage":{"outcome":"open"}},{"retainer_stage":{"outcome":"open"}}]}},{"key":"pipeline","filter":{"or":[{"stage":{"outcome":"open"}},{"retainer_stage":{"outcome":"open"}}]}}]},{"key":"person","fields":[{"key":"open_deals","filter":{"or":[{"stage":{"outcome":"open"}},{"retainer_stage":{"outcome":"open"}}]}}]}],"reason":"Track retainers beside project deals","read_id":"<read_id>"}
```

After this change, `stage` is not in every rule, so a new deal gets a stage only when the write sends one.

Rename an option, move it to the start, or change its outcome, with its `id` from `workspace get`:

```text
workspace configure {"types":[{"key":"deal","fields":[{"key":"stage","options":[{"id":"s2t6u0v4w8x1","name":"Negotiation","position":0}]}]}],"reason":"Match the sales team's stage name","read_id":"<read_id>"}
workspace configure {"types":[{"key":"deal","fields":[{"key":"stage","options":[{"id":"s2t6u0v4w8x1","outcome":"done"}]}]}],"reason":"Deals in this stage are signed","read_id":"<read_id>"}
```

Archive an option on the custom `region` field from the field example:

```text
workspace configure {"types":[{"key":"company","fields":[{"key":"region","options":[{"id":"o4p8q2r6s0t3","archived":true}]}]}],"reason":"Stop assigning companies to this region","read_id":"<read_id>"}
```

## Change a record type

Each line is a separate change: rename a type, replace its duplicate rules, or require a company on every deal.

```text
workspace configure {"types":[{"key":"deal","name":"Opportunity","plural":"Opportunities"}],"reason":"Match the team's term","read_id":"<read_id>"}
workspace configure {"types":[{"key":"person","duplicates":[["name","company"],["phone"]]}],"reason":"Also flag people who share a phone number","read_id":"<read_id>"}
workspace configure {"types":[{"key":"deal","required":[["name","stage","company"]]}],"reason":"Track each deal against a company","read_id":"<read_id>"}
```

A rename keeps the field names of other types. Rename the link fields that use the old name in the same change, such as `activity.deal` ("Deal"), and any back link name or rollup name that the workspace set with the old name. A back link with no `name` takes the new plural.

`required`, `unique`, and `duplicates` replace the stored rules. Send `[]` to remove all rules of one kind.

To archive Deal in the default setup, archive or change `company.open_deals`, `company.pipeline`, and `person.open_deals` in the same request. Check `workspace get` with `include_archived: true` for other active rollups that depend on Deal, including those on archived types. This example archives the three default rollups:

```text
workspace configure {"types":[{"key":"deal","archived":true},{"key":"company","fields":[{"key":"open_deals","archived":true},{"key":"pipeline","archived":true}]},{"key":"person","fields":[{"key":"open_deals","archived":true}]}],"reason":"The team no longer tracks deals or their totals","read_id":"<read_id>"}
```

## What to know

- **Keys.** A key holds 1 to 63 characters from `a` to `z`, `0` to `9`, and `_`, and starts with a letter. Keys never change. A type can't have the key `type`, `field`, `option`, `workspace`, `member`, `invitation` or `any`, and a field or back link can't have the key `id`, `source_id`, `created_at`, `updated_at`, `change_id`, `and`, `or`, `linked` or `back_links`.
- **Names.** Names hold 1 to 255 characters. Field names are unique within a type, option names within a field, and type names and plurals within the workspace, archived ones included. Comparison ignores case and extra whitespace.
- **Fixed settings.** A field's `type` and a link's `to` can't change. A link's `back.key` and a currency field's `currency` can be set once while they are empty. To change one, archive the field and add a new one with another key.
- **Many values.** A field can change to `many: true` at any time. It can change back only while no record holds more than one value in it.
- **Required rules.** A required rule can name active, writable fields of the record type. It cannot name a rollup or a system field. A change that adds or tightens `required` fails while records meet none of the new rules, and the error says how to fill them. A new or restored checkbox fills every record with `false`, and a new or restored status field that every rule names fills every record with its first active `open` option, so a rule in the same change can name it. To archive a field that a rule names, remove it from the rule in the same change.
- **Rollups.** A change that archives a type, a link, or a field that an active rollup reads fails. Archive the rollup or change it in the same change, and the error names the rollup and the settings that fit. This applies to the rollups of archived types too. An undo with the same effect fails until you archive or change the rollup first.
- **Outcomes.** A status option has the outcome `open`, `done`, or `dropped`. A new option with no `outcome` is `open`, and an update with no `outcome` keeps it. A status field keeps at least one active `open` option. When every required rule names the field, a new record that names no option gets the first active `open` option. Otherwise the field starts empty, and a write can clear it.
- **Options.** Send `name` without `id` to add an option, and `id` with `name`, `icon`, `outcome`, `position`, or `archived` to change one. A field keeps at least one active option, so to stop using all of them, archive the field.
- **Positions.** `position` puts a field or an option at an index among all of them from 0, archived ones included. The others keep their order. A position past the end puts it last, and a new entry with no position goes last. Entries apply in the order you send them.
- **Archive.** Types, fields, and options are archived, never deleted. Set `archived` to `true` to stop using a part, and to `false` to restore it. Records keep the values they hold, and reads show them: an archived option by name, a record of an archived type in full. Writes can't add an archived option, set an archived field, or write a record of an archived type. Record reads leave out archived fields. You can't archive a type's title field until the type has another title.
- **Unique rules.** Resolve existing records with equal values before adding the rule. The error identifies some of the matches.
- **Undo.** [Reversing](changes.md#reverse-a-change) the creation of a type, field, or option archives it. Reversing an update restores the earlier values and position.
