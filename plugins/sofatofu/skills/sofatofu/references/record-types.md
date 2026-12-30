# Design record types

Read `workspace get` to see what this workspace tracks. A new workspace starts with Company, Person, Deal and Activity. Only workspace owners and admins can rename, change or archive record types or add others. You act with the workspace role of the member you represent. Use this page when the user sets up Sofatofu, tracks something new, or says the CRM does not fit their work.

## Learn how the user works

Inspect the fields, links, rules and options of the current types. Read a few records of each type and any files the user shares. When what the user says does not match what you read, such as activities that the workspace does not hold, ask where that data is before you propose an import or a model.

Use what you read and what the user already told you. Ask what is still unknown in one short message:

- Which tools they use now: a spreadsheet, another CRM, a notebook, their mail.
- What they track: the people and companies they work with, and what they sell or deliver to them.
- The steps of their work, from the first contact to the end, and what they check at each step.

If the user has no process yet, propose only what they need for what they sell and who buys it. The types they already have may be enough. Add parts later, when the work needs them.

## Propose a model

Describe the model in the user's own words, for example: "a package for each client, with the sessions left and the price, from active to used up". Name what each part lets them do, such as "you can see which clients have one session left". Reuse existing types and fields where they fit, and say so.

Include what to import from a [CRM or spreadsheet](import-export.md) or from [mail and calendars](integrations.md). Change nothing until the user confirms. Make the agreed changes in one `workspace configure` call. Report them in the user's words and suggest the next step, such as importing their data.

Choose the keys, field types, rules, links and icons yourself. Describe what they let the user do in [the user's words](../SKILL.md#use-the-users-words).

## Write the change

Example: extend the default setup with a Package type. Here the user tracks clients as people, so `client` links to `person`. Use `workspace get` to check that `person` has no field or back link with the key `packages`.

```text
workspace configure {"types":[{"key":"package","name":"Package","plural":"Packages","icon":"ticket","title":"name","required":[["name","client"]],"fields":[{"key":"name","name":"Name","type":"text"},{"key":"client","name":"Client","type":"link","to":"person","back":{"key":"packages"}},{"key":"status","name":"Status","type":"status","options":[{"name":"Active","icon":"circle-play"},{"name":"Used up","outcome":"done","icon":"circle-check"},{"name":"Cancelled","outcome":"dropped","icon":"circle-x"}]},{"key":"sessions_left","name":"Sessions left","type":"number","min":0},{"key":"price","name":"Price","type":"currency","currency":"EUR","min":0},{"key":"starts_on","name":"Starts on","type":"date"},{"key":"invoice_number","name":"Invoice number","type":"text"}],"unique":[["invoice_number"]],"duplicates":[["client","starts_on"]]}],"reason":"Track the session packages of each client","read_id":"<read_id>"}
```

A new type needs `key`, `name`, `plural`, `title`, and `fields`. One call can add several types that link to each other. After this call, the Person type has a `packages` back link. If the user wants to log events about packages, check whether their event type already has a link that accepts packages. Propose a link only if none fits. In the default setup, Activity has one `required` rule and one `duplicates` rule for each link. When you add a link, add its rule to both lists, such as `["kind","occurred_at","package"]` for a `package` link. [Workspace configuration](workspace.md) explains how to change the type later.

## Choose the parts

- **Type keys and names.** Use the singular for `key` and `name`, such as `package` and "Package", and the plural for `plural`, such as "Packages". Members see the names, and you can rename them later.
- **Field keys.** Make each key from the field name in lowercase English, with `_` between words, such as `sessions_left`. Check the [key restrictions](workspace.md#what-to-know) before choosing a permanent key.
- **Title.** Set `title` to the `text` field that names a record, usually `name`. Links show the title of the linked record. Name the title in each `required` rule unless records often have no name.
- **Required.** `required` lists rules, and each rule lists fields. A record needs a value in every field of at least one rule, such as `name` and `client` together in the Package example. Use separate rules for alternatives. Require only values the user will have when they create the record.
- **Unique rules.** Add a rule for values that identify one real thing, such as an email, a domain, an invoice number, or a person and an event together. A rule applies only to records that have a value in each of its fields. Don't add `source_id`: it is always unique. Don't use a rule on names, because two different records can share a name. Do not put a unique rule on a `url` field whose addresses can differ only by case, such as short links or video links. Use a duplicate rule.
- **Duplicate rules.** Add a rule for values that suggest the same thing, such as a name, or a client and a start date. Use this instead of a unique rule when a match requires review.
- **Icons.** Give each type an icon, and status options an icon when it helps. Use a [Lucide](https://lucide.dev/icons) name in kebab-case, such as `heart-pulse`.

Choose a field type for each value:

| The user tracks                                    | Field type                           |
| -------------------------------------------------- | ------------------------------------ |
| A name or a short text                             | `text`                               |
| Notes that keep their line breaks                  | `long_text`                          |
| A count or a measure                               | `number`, with `min` when it helps   |
| An amount of money                                 | `currency`, with its `currency` code |
| A day, or a moment with a time                     | `date`, `timestamp`                  |
| A year                                             | `year`                               |
| Yes or no                                          | `checkbox`                           |
| One choice from a fixed list                       | `select` with `options`              |
| Several choices from a list, such as tags          | `select` with `many: true`           |
| Process steps with open, done, or dropped outcomes | `status` with `options`              |
| Email addresses, websites, phone numbers           | `email`, `domain`, `phone`           |
| A full web address, such as a profile or a page    | `url`                                |
| A record of another type                           | `link` with `to`, and `back`         |
| A member of the workspace, such as an owner        | `member`                             |
| A count or total of the records that link to it    | `rollup` with `link` and `aggregate` |

- **Dates and times.** A `timestamp` needs a time and an offset, such as `2026-09-07T10:00:00Z`. For a day with an optional time, use a `date` field that the `required` rules name for the day and an optional `timestamp` field for the start. Filter and sort on the day. Use only a `timestamp` when every record has a time.
- **Status or select.** Use `status` for process steps, such as deal stages. Give each final step the outcome `done` or `dropped`. The portal shows a board for a type with a status field, and searches find open records with `{"<key>":{"outcome":"open"}}`. Use `select` for a choice that is not a step.
- **Websites and web addresses.** Use `domain` for a bare domain name, such as `acme.example.com`. Use `url` for a full web address, such as `https://www.linkedin.com/in/ann`.
- **Links.** A link field holds the IDs of records of the type in `to`, or of any type with `"to": "any"`. Set `many: true` when a record can link to several records, such as the attendees of a workshop. Give a link a `back` with a key, so members see the linked records on the other side, such as a client's packages. The back link takes the plural of the linking type as its name. Set `back.name` only when it needs another name.
- **Rollups.** A `rollup` field counts or measures the records that link to a record, such as the open deals of a company and their total value. See [Rollups](#rollups).
- **Many values.** `select`, `link`, `email`, `domain`, and `phone` accept `many: true`. A field with many values does not sort and has no sums or averages.
- **Lists and steps.** For a list of records, such as people in an onboarding process, add a type with a link to the record, a unique rule on that link, and the fields of the list.
- **Two processes on one type.** When two processes have different steps but the same fields, such as projects and retainers, add a status field for each process and a `required` rule for each field. A status field gets its first `open` option on a new record only when every rule names it, so a record of one process leaves the steps of the other empty. Name both fields in the open-record rollups with an `or` filter, such as `{"or":[{"stage":{"outcome":"open"}},{"retainer_stage":{"outcome":"open"}}]}`. Use a separate type only when the processes need different fields. [Workspace configuration](workspace.md#change-options-and-stages) shows the change for the default setup.

## Rollups

A `rollup` field takes its value from the records that link to a record. Its settings:

- `link`: the link field that points to the type, as `<type>.<field>`, such as `deal.company` on Company. A link with `"to": "any"` also counts.
- `aggregate`: `count`, `sum`, `avg`, `min`, or `max`.
- `field`: the key of a field of the linking type, for every aggregate except `count`. `sum` and `avg` take a `number` or `currency` field, and `min` and `max` also take a `date` or `timestamp` field.
- `filter`: optional, in the form that `record search` takes, such as `{"stage":{"outcome":"open"}}`. Only the linking records that match count.

Sofatofu computes the value at each read, so it is always current. The value has the type of what the rollup measures: a count is a `number`, and the sum of a `currency` field has its currency. A count with no linking records is `0`, and the other aggregates with none have no value. In the default setup, Company has the rollups `people_count`, `open_deals`, and `pipeline`, and Person has `open_deals`.

A rollup is read-only. A write that sends a value for it fails, and a `required`, `unique`, or `duplicates` rule can't name it. A rollup can't be filtered, sorted, aggregated, or used in `group_by` yet. To find records by the records that link to them, use a [`linked` filter](filters.md#records-that-link-to-a-record).
