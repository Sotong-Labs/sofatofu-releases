# Import and export

## Send the rows

Recommend the CLI for import and export. Use it in a shell that keeps files and the home folder between sessions and has macOS Keychain, Windows Credential Manager, or a running Linux secret service. If you have no such shell, ask whether the user can run the task with a local agent such as Claude Code or Codex. If not, use the connector with inline batches.

Script the source reads, conversions and batches. With the CLI, pass each batch from a JSON file with `--records @<path>` (see [Use the CLI](cli.md)). Inspect counts, errors and a few sample rows instead of reading the full dataset into context. If your code can't read the operation results, copy each result into the code in full, not selected values.

## Source IDs

Give every imported record a `source_id`. Use it to match records across batches and runs. [Values](records.md#values) gives its format.

1. Use the stable ID of the source record. Never use a name, an email or a row number.
2. When two source objects or two accounts can give the same ID to records of one Sofatofu type, add the object or account name, joined with `:`, as in `hubspot:note:123`. Ask in the import questions whether another account of the same source can come into the workspace. If so, include the account part from the first run.
3. Keep the same source ID format across runs.
4. A record that you build from other data, such as a note of deal line items, takes the source ID of the record it came from plus a fixed label, such as `hubspot:123:line-items`. If there's no source record to use, omit `source_id` and warn the user that a later run may create a duplicate.

## Before you import

Start the conversation by [learning how the user works](record-types.md#learn-how-the-user-works). Use what the user and their files already tell you. Ask only what's still unclear. For an agency moving from HubSpot: "How does a new enquiry become a project at your agency? What would you like to see in Sofatofu?"

1. **Access.** Read the source with your own tools, or ask the user for an export. Never ask for a password or token in chat or write one to a file.
2. **Scope.** By default, import all companies and people, open deals, deals closed in the last 12 months, and activities from the last 12 months. Count the rows for this default and for the full data, so the user can choose.
3. **Map.** Read `workspace get` and `member list`. Match source objects to active types, source values to field keys and options, and owners to members. For each link, check its target (`to`) and whether it takes a list (`many`). Check each type's `required`, `unique` and `duplicates` rules against the rows. Reuse fields that fit, even if their names differ. Propose a new field or [record type](record-types.md) only when none fits.
4. **Proposal and decisions.** Propose the setup in [the user's words](../SKILL.md#use-the-users-words): what they'll track and what they'll see. Then ask only for decisions they still need to make, in one message. Give both scope counts, explain every loss (including which columns you'd omit and why), and ask about any stages, owners or currencies you couldn't match. Show the column-by-column map or source ID format only if they ask.
5. **Setup.** Before importing, add the types, fields, and stages the user approved. For each mapped currency field without a code, set the agreed code. Add or change stage outcomes only as agreed in the import map. See [Workspace configuration](workspace.md).

Then clean the rows:

- **Formats.** Convert values to the formats in [Values](records.md#values), such as bare domains and dates with a time zone. If you can't convert a value, list the row instead of guessing.
- **Repeated rows.** Merge or remove rows with the same values for a [unique rule](records.md#unique-and-duplicate-rules) before import. A repeated key rejects the whole batch. Apply the [formatting rules](records.md#edge-cases-and-formatting-details) when comparing keys. Rows that match each other under a [duplicate rule](records.md#unique-and-duplicate-rules) make the batch fail with `possible_duplicate`. Merge them if they are one record. Otherwise follow the `possible_duplicate` message.

## Import in batches

Use the mapped links to choose the batch order. Import link targets first so you have their record IDs when you write the links. For example, with the default setup, import companies, then people, then deals, then activities.

Import up to 200 rows at a time. Use [The search before a create](../SKILL.md#the-search-before-a-create) to build the filter and split batches. Create only missing rows. This company batch illustrates the default setup:

```text
record search {"type":"company","filter":{"or":[{"source_id":{"in":["hubspot:101","hubspot:102"]}},{"domain":{"in":["acme.example.com","bolt.example.com"]}},{"name":"Acme"},{"name":"Bolt"}]},"limit":200}
record create {"type":"company","records":[{"name":"Acme","domain":"acme.example.com","source_id":"hubspot:101"},{"name":"Bolt","domain":"bolt.example.com","source_id":"hubspot:102"}],"reason":"HubSpot import of 2026-09-22, companies batch 3 of 12","read_id":"<read_id>"}
```

- **Match.** Reuse the ID of a source ID match. Otherwise check the other unique keys and review possible duplicates. Before skipping a match, confirm that both rows describe the same record. Different activity text does not prove the events differ.
- **Save.** Name the import and batch in `reason`. Save each batch's `change_id` and map the returned `ids` to source rows in input order.

Send batches one at a time to avoid `write_conflict`.

Fix refused batches before retrying. For `read_stale`, follow [When an operation fails](../SKILL.md#when-an-operation-fails). After an interruption or unclear result, repeat the batch search to check which rows came in. A row with no source ID or other complete unique key can't be matched reliably, so use the saved `ids` for it and don't send it again. When a fix also changes rows that earlier batches wrote, such as a wrong column map, undo the import, fix the map, and run it again.

## Run the import again

Match records with the same rules as the first import. Create the rows that have no match. Update only the records whose stored values differ from the mapped source values.

Keep changes made outside the import unless the user asks to replace them. A record's `change_id` identifies its latest change. Check the reasons in `change list` to see whether that change belongs to an import run. A record with no `change_id` had its last change more than 90 days ago, so compare its `updated_at` with the time of the last run. If you can't tell which values to keep, ask the user.

## Check and report

- **Verify.** Compare the count of each type with the source, such as `record search {"type":"<type key>","filter":{"source_id":{"contains":"hubspot:"}},"limit":0}`. Show the user a few records next to their source records.
- **Report.** Tell the user how many rows you read, created, updated, skipped and refused, with the reason for each refusal. Name the data that didn't come in, and include every `change_id`. Mention anything they still need to decide. If the import stopped early, say which batches finished.
- **Keep the source.** Tell the user to keep their source export.

## Undo an import

[Reverse the changes](changes.md#reverse-a-change) newest first, starting with the last batch.

If a later run updated a record, the change that created it can't be reversed. Reversing the later update restores the earlier values. To remove the record as well, use `record delete` only if the user's request includes removing it. Name every record you couldn't remove in the report.

## Data with no field of its own

These are example mappings for the default setup. Map the data to the setup the user approved. A custom field in this table may already exist in their workspace.

| Source data                                                                              | In Sofatofu                                                                                                                                                                                                     |
| ---------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| LinkedIn and other profile addresses                                                     | A `url` field. If a value has no scheme, do not guess one. List the rows in the import questions.                                                                                                               |
| Industry, size, address, probability, lost reason, channel                               | Custom fields                                                                                                                                                                                                   |
| More than one email address for a person                                                 | Keep the primary address, or the first one, in the field of the type's unique rule (`email` in the default setup), and the others in a second `email` field with `many: true`.                                  |
| More than one phone number for a person                                                  | Keep the primary number, or the first one, in the mapped phone field (`phone` in the default setup), and the others in a second `phone` field with `many: true`.                                                |
| Notes, calls, meetings, emails                                                           | Activities                                                                                                                                                                                                      |
| Activity participants (such as meeting attendees and email recipients) and deal contacts | Use a link to the contact type. A link with `many: true` takes up to 50 IDs. If the contacts do not fit, ask before leaving any unlinked.                                                                       |
| Completed tasks                                                                          | Activities dated when the tasks were completed                                                                                                                                                                  |
| Leads                                                                                    | A person (and a company), with a custom field for the lead state                                                                                                                                                |
| Line items on a deal                                                                     | Keep the deal's own amount, not the sum of its items. Link a note to the deal, label it as an imported summary, and set the note's event time (`occurred_at` in the default setup) to the deal's creation time. |
| Won and lost                                                                             | Stages with the outcome `done` or `dropped`                                                                                                                                                                     |
| The date the source created a record                                                     | A custom date field                                                                                                                                                                                             |
| Tags and lists                                                                           | A `select` field with `many: true`                                                                                                                                                                              |
| A deal owner who isn't a member                                                          | A member the user chooses, with the source owner's name in a custom field                                                                                                                                       |
| A link back to the source record                                                         | A `url` field with the source URL                                                                                                                                                                               |
| A multi-line text property                                                               | A `long_text` field. If a value is over 10000 characters, the user chooses once for the whole import: shorten it to fit and add a link to the source record, or leave the value out and keep the record.        |
| An activity body over 10000 characters                                                   | The body without quoted replies and signatures. If it's still too long, the user chooses once for the whole import: shorten it to fit and add a link to the source record, or leave the activity out.           |

## When data doesn't fit

If no mapping preserves the meaning, agree with the user on the loss or change before importing.

If something goes wrong or data does not come in, offer to send a short fault report with [`feedback send`](../SKILL.md#send-feedback).

## Export records

Page through `record search` with `limit` set to 200, following `next.cursor` until there's no `next`, and write each page to a JSONL or CSV file. With the CLI, have the script read the command output and write the file. Through the connector, read each page inline and write it to the file. Pass the user's filter if they want only part of the data.

Compare the number of rows written with the last page's `total`. If they differ, search again to check for records created or removed during the export, and report the difference. Tell the user when the export ran. Give them the file path and the row count rather than the rows themselves. If you can't write a file, say so. Give the rows in your reply only when the set is small.
