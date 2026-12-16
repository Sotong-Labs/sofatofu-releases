# Import from Pipedrive

Follow [Before you import](import-export.md#before-you-import) for the conversation. Use the tables below to plan the import and [the user's words](../SKILL.md#use-the-users-words) to discuss it.

## Get the data

Ask the user for [export files](https://support.pipedrive.com/en/article/exporting-data-from-pipedrive) first. Next, read through Pipedrive's [MCP server](https://support.pipedrive.com/en/article/mcp-tools) if you already have it. It has no tools for archived deals or leads, so get archived items from an export. Otherwise, read the [Pipedrive API](https://developers.pipedrive.com/docs/api/v1) with a token that the user puts in an environment variable of your shell, such as `PIPEDRIVE_API_TOKEN`. Your code reads the token from there. Never ask for a token in the chat, and never write one to a file. Each path returns only data visible to that Pipedrive user.

For files, a global admin opens **Tools and apps > Export data** and exports Organizations, People, Deals, Leads, Activities and Notes as Excel or CSV. Include all deal and lead archive states. Request separate activity and note files. For line items, check that the files hold each deal's products, not only the product catalog.

Check that each file has an ID column for its own items and each linked item. Read the files as [Spreadsheets and CSV files](import-spreadsheet.md) describes.

For API reads, use v2 where available.

| Data                             | Read endpoint                                                                                                                                     |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Organizations and people         | `GET /api/v2/organizations`, `GET /api/v2/persons`                                                                                                |
| Deals and their participants     | `GET /api/v2/deals` and `GET /api/v2/deals/archived`, then `GET /api/v1/deals/{id}/participants`, one request for each deal at a token cost of 10 |
| Leads                            | `GET /api/v1/leads` and `GET /api/v1/leads/archived`                                                                                              |
| Activities                       | `GET /api/v2/activities?include_fields=attendees`                                                                                                 |
| Notes                            | `GET /api/v1/notes`                                                                                                                               |
| Pipelines and stages             | `GET /api/v2/pipelines`, `GET /api/v2/stages`                                                                                                     |
| Users                            | `GET /api/v1/users`                                                                                                                               |
| Field definitions                | `GET /api/v2/organizationFields`, `GET /api/v2/personFields`, `GET /api/v2/dealFields`, `GET /api/v2/activityFields`                              |
| Lead labels and activity types   | `GET /api/v1/leadLabels`, `GET /api/v1/activityTypes`                                                                                             |
| Products on deals                | `GET /api/v2/deals/products?deal_ids=` with up to 100 comma-separated deal IDs                                                                    |
| Email messages linked to records | `GET /api/v1/persons/{id}/mailMessages`, `GET /api/v1/deals/{id}/mailMessages`                                                                    |

Read both regular and archived deal and lead lists before applying the [import scope](import-export.md#before-you-import). Use the deal status, not archive state, for its outcome. Exclude `status: "deleted"`.

Follow Pipedrive's [pagination](https://pipedrive.readme.io/docs/core-api-concepts-pagination): v2 lists return `additional_data.next_cursor` for the next `cursor`. Stop at `null`. Offset-based lists return `additional_data.pagination.next_start` for the next `start` while `more_items_in_collection` is true. Use `limit=500` for paged reads. All integrations of a Pipedrive company share its [daily API token budget](https://pipedrive.readme.io/docs/core-api-concepts-rate-limiting). When it is spent, requests get `429` until the budget resets at midnight in the server's time zone, not necessarily the user's. Estimate the request count and token cost before a large read.

Read email messages through the API. For a body missing from a list result, use `GET /api/v1/mailbox/mailMessages/{id}?include_body=1`. Check a message's fields for its send time, sender and recipients. The same message can link to several records, so combine those links under one message ID.

## How the objects link

Read users, pipelines, stages and field definitions before mapping record values. The field names below follow the [v2 migration guide](https://pipedrive.readme.io/docs/pipedrive-api-v2-migration-guide), except for notes and leads, which use v1.

| Link                       | Pipedrive fields                                                                                                                 |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Deal to stage and pipeline | Deal `stage_id` and `pipeline_id`. Each stage also has `pipeline_id`.                                                            |
| Lead to contacts           | `person_id`, `organization_id`, or both                                                                                          |
| Owner to user              | `owner_id`. Resolve it through the users list, including users with `active_flag: false`, then use the email for the member map. |

If the mapped type's `required` rules need a contact or organization, flag deals with neither in the [import questions](import-export.md#before-you-import).

Map lead fields to the linked contact's record, or to the organization for an organization-only lead. Reuse fields that fit. For notes and activities linked only to a lead, resolve the lead's contact links.

Map `is_archived` to the lead state and resolve `label_ids` through the lead labels. Other lead values include `title`, `source_name`, `expected_close_date` and `value` (an `amount` and `currency`). Map these to custom fields where needed. If several leads share a contact, ask how to keep their different values.

## Map to Sofatofu

The Sofatofu columns below give examples for the default setup and suggest fields for extra data. Read `workspace get` first. Match the fields and options by meaning, and check each link's `to` and `many` before mapping IDs. See [Values](records.md#values), [Source IDs](#source-ids) and the [shared mappings](import-export.md#data-with-no-field-of-its-own).

### Company

| Pipedrive organization    | Sofatofu field                                                                          |
| ------------------------- | --------------------------------------------------------------------------------------- |
| `name`                    | `name`                                                                                  |
| Website value, if present | `domain`. Check whether it is `website` or a custom field, then extract the host.       |
| `address`                 | Custom text field from `formatted_address`, or `value` when no formatted address exists |
| `owner_id`                | Custom field with the source user's name, not a member owner link                       |

### Person

| Pipedrive person        | Sofatofu field                                                                       |
| ----------------------- | ------------------------------------------------------------------------------------ |
| `name`                  | `name`                                                                               |
| `emails`                | `email` from the non-empty entry with `primary: true`, or the first non-empty entry. |
| `phones`                | `phone` from the first non-empty entry.                                              |
| `job_title`, if present | `job_title`. Otherwise check for a custom field with that meaning.                   |
| `org_id`                | `company` through the organization map                                               |

If `emails` or `phones` has no non-empty `value`, omit the corresponding Sofatofu field.

### Deal

| Pipedrive deal                           | Sofatofu field                                                                                                                                                                                                                                                |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `title`                                  | `name`                                                                                                                                                                                                                                                        |
| `org_id`, `person_id`, deal participants | `company` through the organization map, and `people` through the person map                                                                                                                                                                                   |
| `status`, `pipeline_id`, `stage_id`      | `stage`. Use `status` first: `won` maps to `done`, `lost` to `dropped`. For open deals, use the pipeline and stage pair.                                                                                                                                      |
| `value`, `currency`                      | `value` only in the currency code of `value`. Include other currencies in the import questions.                                                                                                                                                               |
| `owner_id`                               | `owner` through the user-to-member map                                                                                                                                                                                                                        |
| `expected_close_date`                    | `expected_close_date`                                                                                                                                                                                                                                         |
| `pipeline_id`                            | Custom select field with the pipeline name when several pipelines share one stage field. A second status field or record type can hold a pipeline with other stages.                                                                                          |
| Deal product rows                        | A summary note linked to the imported deal, per [Data with no field of its own](import-export.md#data-with-no-field-of-its-own). List each item's `name`, `quantity`, `item_price`, `discount`, `sum` and `currency`. The deal's creation time is `add_time`. |

### Activity

| Pipedrive data                        | Sofatofu field                                                                                                                                                                                                     |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Activity `type`                       | `kind`: `call`, `meeting` and `email` map directly. `lunch` maps to `meeting`. Completed `task` and `deadline` items map to `note`. Resolve custom types through the activity types list.                          |
| Activity `due_date`, `due_time`       | `occurred_at` for a call, meeting or email with `done: true`. Check the time zone before joining these values. For completed tasks and deadlines, use `marked_as_done_time`.                                       |
| Activity `subject`                    | `subject`                                                                                                                                                                                                          |
| Activity `note`, `public_description` | `body` from `note`. Append `public_description` to the body after the label `Description:`. Check for HTML and convert it to text.                                                                                 |
| Activity `participants`, `attendees`  | `people`. `person_id` names only the primary participant. Combine `participants[].person_id` and `attendees[].person_id`. An attendee can have an email but no person ID, so check for a matching imported person. |
| Activity `org_id`, `deal_id`          | `company`, `deal`                                                                                                                                                                                                  |
| Note `content`                        | `body` with `kind: "note"`. Convert the HTML to text before applying the shared long-body rule.                                                                                                                    |
| Note `add_time`                       | `occurred_at`. Convert the UTC value from `YYYY-MM-DD HH:MM:SS` to `YYYY-MM-DDTHH:MM:SSZ`.                                                                                                                         |
| Note `person_id`, `org_id`, `deal_id` | `people`, `company`, `deal`                                                                                                                                                                                        |
| Email message                         | `kind: "email"`, with its subject, body, send time and linked contacts or deal. Verify the returned field names.                                                                                                   |

For a past call, meeting or email with `done: false`, confirm that it happened before mapping its time. Ask about missing dates or times, custom types with no match, and project links the map cannot preserve.

### Custom fields

In v2, values are in `custom_fields` under field codes. Field definitions give each code's `field_name`, `field_type` and options. For leads, read inherited deal fields from the v1 response, not with the v2 parser.

| Pipedrive `field_type`             | Sofatofu custom field                                                                               |
| ---------------------------------- | --------------------------------------------------------------------------------------------------- |
| `varchar`, `varchar_auto`, `phone` | `text`                                                                                              |
| `text`                             | `long_text`                                                                                         |
| `double`                           | `number`                                                                                            |
| `monetary`                         | `currency`. The v2 value contains both `value` and `currency`, so group by currency before mapping. |
| `enum`                             | `select`, with the option label                                                                     |
| `set`                              | `select` with `many: true`, with the option labels                                                  |
| `date`                             | `date`                                                                                              |
| `daterange`                        | Two `date` fields from `value` and `until`                                                          |
| `time`, `timerange`                | `text` with the time or range and its `timezone_name`, when present                                 |
| `address`                          | `text` from `formatted_address` or `value`                                                          |
| `user`, `org`, `people`            | `text` with the linked item's name, not a record link                                               |

For organizations, people and deals, `include_option_labels=true` resolves custom option IDs. `include_labels=true` adds label names next to `label_ids`. Otherwise resolve IDs through the field definitions. Check custom currencies for an ISO 4217 code before mapping them.

## Source IDs

Apply the shared [Source IDs](import-export.md#source-ids) rules with `pipedrive` as the source. Organizations, people, deals, activities, notes and mail messages each have a numeric `id`. A lead has a UUID `id`.

- Include the object in activity, note and mail message source IDs to distinguish overlapping IDs.
- A deal line-item note is a record you build from its deal, not a Pipedrive note.
- Keep the person or organization ID when adding lead fields. Do not substitute the lead UUID.
- Check that each ID column holds Pipedrive IDs. If a file has none, read the API or ask for a new export. Without IDs, follow [Source IDs](import-spreadsheet.md#source-ids) for rows with no stable ID.

## What does not come in

Apply [When data doesn't fit](import-export.md#when-data-doesnt-fit) to these Pipedrive items:

| Pipedrive data                                                                     | Limit                                                                     |
| ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Email messages, when you read only export files                                    | List missing messages in the import questions if you cannot read the API. |
| Future activities and activities with `done: false` that the user does not confirm | Planned work, not completed activity                                      |
| Activity counts, weighted value and rotten time                                    | Pipedrive computes these values. Sofatofu does not.                       |
| Deal `flow`, field changelogs and stage history                                    | These do not become Sofatofu changes.                                     |
| Files, Google Drive files and call recordings                                      | These do not become attachments in Sofatofu.                              |
| Filters, Insights reports, dashboards, automations and web forms                   | These do not become workspace configuration.                              |

If the import includes products, projects, campaigns, subscriptions, installments or goals, look for matching types. Check for links that fit `parent` and `related` organizations. Propose a new type or link in the import questions only if none fits.
