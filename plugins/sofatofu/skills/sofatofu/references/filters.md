# Filters and pipeline queries

Read `workspace get` before building a filter. The examples use the default setup unless they name custom fields. Use the active types, field keys, links and options of the current workspace.

Pass a JSON object as the `filter` for `record search`. Each key is a field key from `workspace get`, a system field (`id`, `source_id`, `created_at`, `updated_at`), `and`, `or`, or `linked`. A plain value means equality, so `{"stage":"Lead"}` and `{"stage":{"equals":"Lead"}}` mean the same thing.

Every condition in the object must match.

## Pipeline queries

Use stage names and outcomes from `workspace get` and the dates in the request. Filter by outcome when the request means every open, done, or dropped stage. Report `total` and whether more matches remain.

Deals in one stage:

```text
record search {"type":"deal","filter":{"stage":"In progress"},"limit":100}
```

Open deals expected to close in September 2026:

```text
record search {"type":"deal","filter":{"expected_close_date":{"gte":"2026-09-01","lte":"2026-09-30"},"stage":{"outcome":"open"}},"limit":100}
```

Open deals without an owner:

```text
record search {"type":"deal","filter":{"owner":null,"stage":{"outcome":"open"}},"limit":100}
```

Open deals with no activity since 1 September 2026:

```text
record search {"type":"deal","filter":{"linked":{"type":"activity","none":{"occurred_at":{"gte":"2026-09-01T00:00:00Z"}}},"stage":{"outcome":"open"}},"limit":100}
```

Deals that are won or lost:

```text
record search {"type":"deal","filter":{"stage":{"outcome":["done","dropped"]}},"limit":100}
```

## Operators

| Operator   | Value                       | Meaning                                                              |
| ---------- | --------------------------- | -------------------------------------------------------------------- |
| `equals`   | One value                   | The field equals this value.                                         |
| `in`       | A non-empty list            | The field equals at least one listed value.                          |
| `not_in`   | A non-empty list            | The field equals none of the listed values. Unset fields also match. |
| `gte`      | A number, date or date-time | The field is greater than or equal to this value.                    |
| `lte`      | A number, date or date-time | The field is less than or equal to this value.                       |
| `contains` | One text value              | The field holds this text.                                           |
| `outcome`  | An outcome or a list        | Status fields only: the option has one of these outcomes.            |

When you put several operators on one field, all of them must match. For example, `{"value":{"gte":1000,"lte":50000}}` selects values from 1000 through 50000, including both limits.

To find an unset value, use `null` with `equals`. For example, `{"owner":null}` finds records with no value in that field. The `in` and `not_in` lists can't contain `null`. Unset values never match `gte` or `lte`.

Use `is_set` to test whether a field has a value. On a list field, `true` means at least one value. `{"stage":{"not_in":["Lost"],"is_set":true}}` leaves out lost deals and deals with no stage. `{"owner":{"is_set":false}}` is the same as `{"owner":null}`.

## Operators of each field type

| Field type                                                       | Operators                              | Value                                          |
| ---------------------------------------------------------------- | -------------------------------------- | ---------------------------------------------- |
| `text`, `email`, `domain`, `url`, `phone`, and `id`, `source_id` | `equals`, `in`, `not_in`, `contains`   | Text, or a valid email, domain, or web address |
| `long_text`                                                      | `equals`, `in`, `not_in`               | Text                                           |
| `number`, `currency`, `year`                                     | `equals`, `in`, `not_in`, `gte`, `lte` | Number, or an integer from 1 to 9999           |
| `date`                                                           | `equals`, `in`, `not_in`, `gte`, `lte` | Date, such as `2026-10-31`                     |
| `timestamp`, and `created_at`, `updated_at`                      | `equals`, `in`, `not_in`, `gte`, `lte` | Date-time with `Z` or an offset                |
| `checkbox`                                                       | `equals`, `in`, `not_in`               | `true` or `false`                              |
| `select`                                                         | `equals`, `in`, `not_in`               | Option name                                    |
| `status`                                                         | `equals`, `in`, `not_in`, `outcome`    | Option name, or `open`, `done`, `dropped`      |
| `link`                                                           | `equals`, `in`, `not_in`               | Record ID                                      |
| `member`                                                         | `equals`, `in`, `not_in`               | User ID                                        |

- **Text.** Matching ignores case and extra whitespace for `text` and `long_text`. It also ignores punctuation for `text`. `contains` follows the same rules and finds any part of the text. A `contains` text with only punctuation fails. Search does not rank records by how closely they match.
- **Domains and emails.** `equals` needs a valid domain or address, in the formats of [record writes](records.md#values). `contains` takes any part, such as `@acme` or `.de`, and ignores full-width forms. A domain compares without one leading `www.`, so `acme.example.com` also finds `www.acme.example.com`, and `www` alone does not find `www.acme.org`.
- **Web addresses.** Use a full `http://` or `https://` address for `equals`, `in`, and `not_in`. For `contains`, use any part of an address, such as `linkedin.com/in/`. A `url` compares without case and without one trailing `/`, so `https://acme.example.com/About/` finds `https://acme.example.com/about`. `http://` and `https://` addresses are different.
- **Phones.** A phone compares as text, with no change to its digits. `{"phone":{"contains":"010-2030"}}` finds `+1 (555) 010-2030`, and `0102030` does not.
- **IDs.** Matching is exact and case-sensitive for `id`, `source_id`, link IDs, and member IDs.
- **Options.** Filters take option names in any case, archived options included.
- **Checkbox.** A checkbox always holds `true` or `false`, so `null` returns `invalid_input`. Use `false` to find unchecked records.
- **Many values.** On a field with `many: true`, `equals` and `in` find records that hold at least one of the values, also when they hold others. `not_in` finds records that hold none of them. `null` finds records with an empty list. `equals` takes one value.

For example, in a workspace whose companies have the fields `region` (a `select`) and `employees` (a `number`), find companies in either region with at least 50 employees:

```text
record search {"type":"company","filter":{"region":{"in":["EMEA","APAC"]},"employees":{"gte":50}},"limit":100}
```

## Any of several filters

Use `or` to match at least one filter in a list. Give each filter at least one condition.

```text
record search {"type":"company","filter":{"or":[{"domain":{"in":["acme.example.com","bolt.example.com"]}},{"name":{"in":["Cobalt"]}}]},"limit":200}
```

Use `and` to find records that match every filter in a list, such as two `contains` texts on one field: `{"and":[{"name":{"contains":"acme"}},{"name":{"contains":"renewal"}}]}`.

- Each list holds 1 to 200 filters. A filter in a list can hold more `and`, `or`, and `linked` filters.
- `and` and `or` can stand beside other conditions, which must also match. For example, open deals that have no owner or are worth at least 50000:

```text
record search {"type":"deal","filter":{"stage":{"outcome":"open"},"or":[{"owner":null},{"value":{"gte":50000}}]},"limit":100}
```

- A record matching several filters counts once in `items` and `total`.

## Records that link to a record

`linked` filters records by incoming links from another type, through any active link field of that type. Set `type` to the linking type and use one of:

- `some`: at least one record of that type links to the record and matches the inner filter.
- `none`: no linking record of the named type matches the inner filter. `"none":{}` finds records with no incoming links from that type.

The inner filter uses the fields of the linking type, and can hold `linked` too. For example, companies with an open deal:

```text
record search {"type":"company","filter":{"linked":{"type":"deal","some":{"stage":{"outcome":"open"}}}},"limit":100}
```

`linked` checks every active link field of the linking type whose `to` is this type or `any`, with or without a `back`. A [rollup](record-types.md#rollups) uses only its named link field. You can't filter or sort by a rollup yet. Read it with `record get` or `record search`, then compare the value yourself.

In the default setup, `{"linked":{"type":"activity","none":{}}}` on a deal finds deals with no activity linked directly to them. An activity linked only to a related record does not count.

## When a filter is rejected

For `invalid_input`, use the field keys, operators or value format in the error message.
