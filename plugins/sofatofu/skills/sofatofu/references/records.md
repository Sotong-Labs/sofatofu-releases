# Records

Read `workspace get` first. Pass the current record type key as `type` in every record operation. The examples below use the default setup. Use your workspace's field keys, link targets, rules and option names.

For `record get` and `record delete`, provide one or more record IDs in `ids`. For `record create` and `record update`, provide a list of objects in `records`, with values by field key, such as `{"name":"Acme","domain":"acme.example.com"}`.

Use record IDs without type keys in link fields.

## Find records

```text
record search {"type":"person","filter":{"company":"k7m2p9qx4dz1"},"limit":200}
```

By default, `items` lists the matches newest first by `created_at`, and `limit` is 10. For the filter syntax, see [Filters and pipeline queries](filters.md). A write based on a search needs every target on one page, so set `limit` to 200 when you search before a write. To get just the number of matches, set `limit` to `0`. The response has `total` and no `items`.

A search also returns `linked_records`, which maps linked record IDs from `items` to their `type` and `title`, such as `{"k7m2p9qx4dz1":{"type":"company","title":"Acme"}}`. Empty titles are omitted. To find incoming links, search the linking type by its link field. For fields with a `back` in the schema, you can also use `record get` with `include: ["back_links"]` on the target.

To sort another way, set `sort` to a list of 1 to 3 objects. Each object has a `field` and a `direction` of `asc` or `desc`. Name each field once. Each later field orders the records whose earlier values are equal:

```text
record search {"type":"deal","sort":[{"field":"stage","direction":"asc"},{"field":"value","direction":"desc"}],"limit":200}
```

- Sort by `created_at`, `updated_at` or a single-value field other than `long_text`, `checkbox`, `id`, or `source_id`.
- Text ignores case and keeps accents. Options follow their order in `workspace get`. A link sorts by the title of the linked record. A `member` field sorts by the member's name, or by the email when the name is empty.
- Empty values come last in both directions. Ties go by `created_at` newest first, then by `id`.

To change the sort between pages, omit `cursor` and start again. A single-field sort on `created_at` or `updated_at` pages by key in either direction. So does a sort on a `date` or `timestamp` field that every `required` rule names, such as `occurred_at` in the default Activity. With these sorts, new records do not make later pages skip or repeat records. Every other sort pages by position. A record added, removed, or changed between page reads can then shift the results, so the pages can miss or repeat records, including records that did not change. Each page is correct for its own `as_of`.

To calculate counts, sums, and averages across all matching records, set `aggregate` with the keys of `number` or `currency` fields that hold one value. Set `limit` to `0` if you do not need the records:

```text
record search {"type":"deal","filter":{"stage":{"outcome":"open"}},"limit":0,"aggregate":{"count":["value"],"sum":["value"],"avg":["value"]}}
```

`aggregates` holds `count`, `sum`, and `avg` by field key, such as `{"count":{"value":12},"sum":{"value":240500},"avg":{"value":20041.67}}`. A count gives the number of matching records with a value in that field, so `total` minus the count is the number with no value. Each sum or average ignores records with no value. If no matching record has a value, the sum or average is `null` and the count is `0`. Amounts are numbers in the currency of the field, as in `items`.

To split the aggregates by the values of one field, add `group_by` with the key of a `select`, `status`, `link`, or `member` field that holds one value, such as `"aggregate":{"group_by":"stage","sum":["value"]}` for the value of the deals in each stage. `aggregates` then also holds `groups`, one entry for each value that a matching record holds, such as `{"value":"In progress","total":5,"sum":{"value":98000}}`. `total` is the number of matching records with that value, and `count`, `sum`, and `avg` follow the rules above. An option shows by its name, a member by user ID, and a link by record ID, with the type and title of the record in `linked_records`. Groups follow the sort order of the field, and the group with `value: null` holds the records with no value and comes last. `group_by` alone, with no `count`, `sum`, or `avg`, gives the number of records in each group. If `groups_complete` is `false`, only the first 200 groups appear, but totals outside `groups` are complete. A record cursor does not page groups. To read more groups, narrow the filter, for example with `not_in` on the grouping field.

To read the latest events for a record, filter the event type by its link to that record and sort by its event time, newest first. Follow `next.cursor` for more matches or narrow the time range. For example, with the default setup, this finds a company's September activities:

```text
record search {"type":"activity","filter":{"company":"k7m2p9qx4dz1","occurred_at":{"gte":"2026-09-01T00:00:00Z","lte":"2026-09-30T23:59:59Z"}},"sort":[{"field":"occurred_at","direction":"desc"}],"limit":200}
```

## Read records by ID

```text
record get {"type":"company","ids":["k7m2p9qx4dz1","b3n8r2wq7yt5"]}
```

The records come back under `records` in the order you gave the IDs, with `linked_records` and a single `read_id` for all of them.

To see which records link to each record, add `"include":["back_links"]`. Each record then has `back_links`, with one entry for each active back link of its type, such as `"back_links":{"people":{"total":1,"ids":["p4w8n2kq9xz3"]},"deals":{"total":0,"ids":[]}}`. `total` counts all the linking records, and `ids` lists up to 10 of them, newest first, with their titles in `linked_records`. To read all of them, search the linking type with its link field set to this record's ID.

If an ID doesn't exist or names a record of another type, the read fails with `not_found`.

Each record has its `id`, the values of its active fields by key, computed [rollups](record-types.md#rollups) included, `source_id`, `created_at` and `updated_at`. It also has `change_id` while its latest change is still in history. Empty values are left out, while `false` and `0` are present. A checkbox is always present. A select or status field shows the option name, and a field with `many: true` shows a list. Records of an archived type can still be read.

## Create records

Build the filter from the current rules as in [The search before a create](../SKILL.md#the-search-before-a-create). Create only missing records. Each batch creates all its records in one change or none. For example, in the default setup:

```text
record search {"type":"company","filter":{"or":[{"domain":{"in":["acme.example.com","bolt.example.com"]}},{"name":"Acme"},{"name":"Bolt"}]},"limit":200}
record create {"type":"company","records":[{"name":"Acme","domain":"acme.example.com"},{"name":"Bolt","domain":"bolt.example.com"}],"reason":"Add the leads from the fair","read_id":"<read_id>"}
```

Check `required` in [`workspace get`](workspace.md#read-the-schema). If the type has required rules, the record must have a value in every field of at least one rule after the write. A field that a create leaves out gets its initial value: a checkbox gets `false`, and a status field that every required rule names gets its first active option with the outcome `open`. For a refused write, check `errors`:

- **`invalid_input`** with `required`: an item meets none of the required rules, which `required` lists.
- **`duplicate`**: an item holds the values of a [unique rule](#unique-and-duplicate-rules) that another record or an earlier item holds. `existing_id` names the stored record, and `existing_index` names the earlier item.
- **`possible_duplicate`**: an item meets a [duplicate rule](#unique-and-duplicate-rules). `count` gives the number of matches. `existing_ids` lists up to 20 matching records, most recently updated first. `existing_indexes` lists up to 20 matching items in the same request. On an update, `existing_ids` also lists the other targets with the same match.

## Update records

Send different fields and values for each record in one update. Either the entire batch succeeds as one change or nothing changes.

```text
record search {"type":"deal","filter":{"company":"h6j3k8l2m9n4","stage":"In progress"},"limit":200}
record update {"type":"deal","records":[{"id":"k7m2p9qx4dz1","stage":"Won","owner":null},{"id":"b3n8r2wq7yt5","expected_close_date":"2026-10-15"}],"reason":"The sales review confirmed the win and revised close date","read_id":"<read_id>"}
```

Fields that an update leaves out stay unchanged, including values in archived fields. `null` clears a field, and `[]` also clears a field with `many: true`. A cleared checkbox stores `false`. If the type has required rules, the record must have a value in every field of at least one rule after the write.

The result returns `effect.updated`, the number of records with at least one changed value. If no values change, the update returns no `change_id` and does not affect whether you can undo earlier changes. Updates follow the same [rules](#unique-and-duplicate-rules) as creates. In a `duplicate` entry, `existing_id` can name another record in the same update.

## Delete records

```text
record search {"type":"person","filter":{"company":"k7m2p9qx4dz1"},"limit":200}
record delete {"type":"person","ids":["b3n8r2wq7yt5","c4d8e2f6g0h3"],"reason":"Remove confirmed duplicates","read_id":"<read_id>"}
```

Choose the IDs that fit the request's deletion criteria. When the criteria identify the targets, don't ask for approval of each ID.

Deleted records do not appear in searches or direct reads. To restore them before their history expires, [reverse the deletion](changes.md#reverse-a-change). Report the number of deleted records and the `change_id`.

A `linked` error means other records still link to records you want to delete. Each `errors` entry describes one blocked record. `items` holds its position in `ids`, `count` gives the number of linking records, and `records` lists their `type`, `id`, and the link `field` that holds the link. The response lists at most 20 linking records in entry order. Later lists may be empty. A link in an archived field cannot be cleared: restore the field first, or delete the linking record. Ask before changing links outside the request.

## Log an activity

Use `workspace get` to find the type the workspace uses for events. Map the event details to its fields and active options. Check `required` and link only to records the event concerns, using IDs of the type each link accepts. A link without `many: true` holds one ID. If the event concerns several records of that type, ask which one to link, or propose a list link. If no type fits, [ask how the user wants to track events](record-types.md#learn-how-the-user-works).

Build [the search before a create](../SKILL.md#the-search-before-a-create) from that type's rules. In this default-setup example, a call links to a person and a company. Search for the same kind and time with either link. Create the event only if it is missing:

```text
record search {"type":"activity","filter":{"kind":"Call","occurred_at":"2026-09-22T10:00:00Z","or":[{"people":{"in":["b3n8r2wq7yt5"]}},{"company":"k7m2p9qx4dz1"}]},"limit":200}
record create {"type":"activity","records":[{"kind":"Call","occurred_at":"2026-09-22T10:00:00Z","people":["b3n8r2wq7yt5"],"company":"k7m2p9qx4dz1","subject":"Pricing call"}],"reason":"Record the pricing discussion","read_id":"<read_id>"}
```

Reuse the ID if a match is the same event. Do not treat a different subject or notes as proof that two events differ. On a retry, keep the values of the duplicate-rule fields, such as `kind` and `occurred_at` in the default setup.

## Unique and duplicate rules

`workspace get` gives each type's `unique` and `duplicates` rules. Each rule is a list of field keys, and each rule applies only to a record that has a value in every field of the rule. In a field with `many: true`, one shared value is enough.

- **Unique rules.** No two records of a type can hold equal values in every field of one unique rule. `source_id` is always unique within a type. A write that breaks a rule fails with `duplicate`, and `force` never skips it.
- **Duplicate rules.** A record that holds equal values in every field of one duplicate rule with another record is a possible duplicate. A create, or an update that changes the values of a rule, gets `possible_duplicate` unless `force` is `true`. When the records differ, retry with `force` and say why in `reason`.

For text, unique and duplicate rules ignore case, extra spaces, and punctuation. For a domain, they ignore one leading `www.`. For a `url`, they ignore case and one trailing `/`, and other punctuation counts. A change of only what a rule ignores does not count as a change of the rule's values.

## Values

Send each value in the form of its field type. `workspace get` gives the type and settings of each field.

- **Text and long text.** A `text` value holds 1 to 255 characters and a `long_text` value 1 to 10000 characters, counted after the [text rules](#edge-cases-and-formatting-details).
- **Numbers.** `number` and `currency` take a JSON number, such as `1200.5`, at or above the field's `min`, if it has one. A `currency` field holds amounts in the ISO 4217 code of its `currency` setting. A field with no code holds plain numbers: [set the code](workspace.md#change-a-field) before you write amounts. A `year` takes an integer from 1 to 9999.
- **Dates and times.** A `date` takes `YYYY-MM-DD`. A `timestamp` takes an ISO 8601 date-time such as `2026-09-22T10:00:00Z`, ending in `Z` or an offset.
- **Checkbox.** `true` or `false`.
- **Select and status.** An active option name, in any case. A write can't add an archived option to a record, but a record keeps the archived option that it holds.
- **Domain and email.** A `domain` is a bare name such as `acme.example.com`, with no `https://`, port, path, query, fragment, or trailing dot. An `email` is a plain address such as `ann@example.com`.
- **Web address.** Send a full `http://` or `https://` address of up to 2048 characters with no spaces, such as `https://www.linkedin.com/in/ann`. A write refuses an address with no scheme, such as `acme.example.com/pricing`, and any other scheme, such as `mailto:`.
- **Phone.** Any format, such as `+1 (555) 010-2030 ext. 4`. Only the text rules change the value.
- **Link.** A record ID of the type in the field's `to`, or of any type when `to` is `any`.
- **Member.** The user ID of a member from `member list`. The field keeps the user's ID after the member leaves the workspace.
- **Many values.** A field with `many: true` takes a list of up to 50 values, each once. The list replaces the stored list.
- **Rollups.** A rollup is computed at each read, and no write sets it. A create or an update that sends a value for it fails with `invalid_input`.
- **Source ID.** The record's ID in its source system, prefixed with the source name: `<source>:<id>`, such as `hubspot:123`. Records of different types can share a source ID. Preserve the case.

## Edge cases and formatting details

- **Text.** Text keeps its case. Sofatofu trims leading and trailing whitespace. A `long_text` value keeps its line breaks, tabs and indentation, and each `\r\n` or `\r` line ending becomes `\n`. Other text replaces each run of whitespace, including tabs and newlines, with one space. Emoji are fine.
- **Hidden characters.** Sofatofu removes soft hyphens (U+00AD) from text, reasons, emails, and domains in writes and filters. Text that contains only soft hyphens returns `invalid_input` because it is empty. Disallowed hidden or direction-control characters, such as U+200B or U+202E, return `invalid_input`. So does NUL (U+0000) or half of a character pair anywhere in a request.
- **Email case.** Reads return an email in lowercase.
- **Web address form.** Sofatofu trims a `url` and stores the address as sent, with its case and its trailing `/`. It refuses whitespace or a soft hyphen inside the address.
- **Leading `www.`.** Reads return a domain with its leading `www.`. Sofatofu ignores one leading `www.` only to compare domains, and only when two or more labels remain, so `www.com` matches only `www.com`.
