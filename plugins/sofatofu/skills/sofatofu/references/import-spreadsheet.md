# Import from spreadsheets and CSV files

Follow [Before you import](import-export.md#before-you-import) for the conversation. Use the tables below to plan the import and [the user's words](../SKILL.md#use-the-users-words) to discuss it.

## Get the data

Prefer a workbook in `.xlsx` format when the data spans several tabs.

- **Excel.** Use **File** > **Save As** or **Save a Copy** to save an `.xlsx` workbook. For [CSV](https://support.microsoft.com/en-us/excel/excel-formatting-and-features-that-are-not-transferred-to-other-file-formats), save each needed tab separately. Select **CSV UTF-8** if the app offers it.
- **Google Sheets download.** Use **File** > **Download** and choose the Excel format for a workbook. If the user gives you CSV files, check which tab each file contains and whether any needed tabs are missing. The [Drive API export](https://developers.google.com/workspace/drive/api/guides/ref-export-formats) supports `.xlsx`, but its CSV and TSV exports contain only the first sheet.
- **Google Sheets API.** If you can read the user's Google Sheets, read each needed tab through `spreadsheets.values.get`, naming the tab in the range. Use [`UNFORMATTED_VALUE`](https://developers.google.com/workspace/sheets/api/reference/rest/v4/ValueRenderOption) for numbers without display formats. This option returns dates as serial numbers by default. Also read with `FORMATTED_VALUE` to see which values display as dates. Read with `FORMULA` to identify calculated cells.

Read an original CSV directly instead of opening and saving it in Excel first. Use a CSV parser: [quoted fields](https://www.rfc-editor.org/rfc/rfc4180#section-2) can contain commas, quotes and line breaks.

## How the rows link

Inspect the headers and sample rows to find what one row represents. Read `workspace get` and match references between rows to link fields by target and by how many IDs they can hold.

| Layout                                            | How to read it                                                                                                                                                                  |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Separate company, contact, deal and activity tabs | Find the columns that refer to other tabs. Join by a shared ID where available, then by company domain or person email. Use names only after checking the possible matches.     |
| Contact rows with company columns                 | Group the company data by company ID or domain. Compare names when neither exists.                                                                                              |
| Deal columns on contact rows                      | Group by deal ID, or by deal name and company after checking for namesakes. Create one deal for each group and link its contacts through the mapped link field.                 |
| Notes in cells on a contact, company or deal row  | A filled notes cell can become one note linked to that row's record. Identify which date belongs to the note. The row's creation date does not prove when the note was written. |
| Activity log                                      | Resolve the references on each event row to record IDs. Use the matching link fields on the event type.                                                                         |

Use the company columns, not a person's email domain, to identify their company. Keep missing or ambiguous links, conflicting company values and notes with no known date for the [import questions](import-export.md#before-you-import).

## Map to Sofatofu

The tables below show example mappings for the default setup. Check each column's meaning against the types, field keys and options from `workspace get`. Use [Values](records.md#values) for accepted values and [Data with no field of its own](import-export.md#data-with-no-field-of-its-own) for other columns.

### Company

| Column                                       | Sofatofu field | Mapping                                                                               |
| -------------------------------------------- | -------------- | ------------------------------------------------------------------------------------- |
| Company, Company name, Account, Organization | `name`         | Use the company name, not the contact name.                                           |
| Website, Domain, Company URL                 | `domain`       | Take the host of the company's website, not a social profile or shared directory URL. |

### Person

| Column                                    | Sofatofu field | Mapping                                                                                  |
| ----------------------------------------- | -------------- | ---------------------------------------------------------------------------------------- |
| Name, Full name, First name and Last name | `name`         | Use the full name, or join the name parts in the order the person's name uses.           |
| Email, E-mail                             | `email`        | A cell can hold several addresses. Split them as **Lists inside cells** below describes. |
| Phone, Mobile, Tel                        | `phone`        | Keep leading zeros and `+`.                                                              |
| Title, Job title, Position                | `job_title`    | Check that Title means a job, not a salutation.                                          |
| Contact ID, Person ID, Customer number    | `source_id`    | Check that the ID identifies a person, then apply [Source IDs](#source-ids).             |

### Deal

| Column                       | Sofatofu field        | Mapping                                                                             |
| ---------------------------- | --------------------- | ----------------------------------------------------------------------------------- |
| Deal, Deal name, Opportunity | `name`                | Do not use the contact name unless it is also the deal's name.                      |
| Company, Account, Company ID | `company`             | Resolve the company reference. A contact alone does not identify the company.       |
| Stage, Status                | `stage`               | Check that the column describes the deal, not the contact's lead state.             |
| Amount, Value, Deal size     | `value`               | Check the decimal mark and currency. A `$` sign alone does not identify a currency. |
| Expected close, Close date   | `expected_close_date` | Use only an expected close date, not an actual one.                                 |

### Activity

| Column                    | Sofatofu field | Mapping                                                           |
| ------------------------- | -------------- | ----------------------------------------------------------------- |
| Type, Kind                | `kind`         | Match the event to an option of `kind`, such as Call or Meeting.  |
| Date, Time, Date and time | `occurred_at`  | Use the event time, not a follow-up date or the file export time. |

## Source IDs

Use an ID column only if it identifies one record through edits, sorting, row changes and export, and is never reassigned. Reject row numbers, including `ROW()`. A column called ID is not proof of stability. One file cannot prove stability. If you cannot verify stability, ask the user in the import questions.

For IDs assigned by the sheet, include the sheet and tab name in the [source ID](import-export.md#source-ids). Before the first run of a new sheet, check each Sofatofu type you will import for earlier use of that name. Use `record search {"type":"<type key>","filter":{"source_id":{"contains":"<name>:"}},"limit":0}`. Choose a different name if another source already uses it. Use the same name across runs and for copies or filtered tabs of the same source records.

For a CRM export, use the CRM's [source guide](../SKILL.md#operations) to identify the source object and ID, not the sheet name.

A deal or note built from one row's columns takes that row's source ID plus a fixed label under the general rules. A deal that several rows describe has no single source row. Use a deal ID column or import it without `source_id`.

For a blank or unstable ID, omit `source_id` and use the [batch matching rules](import-export.md#import-in-batches).

## Traps

- **Headers and merged cells.** Locate the header row, including any grouped headings. Separate blank rows, subtotals and summaries from record rows. Inspect merged ranges instead of treating every empty cell as missing data. Confirm what a merged value means before filling it into other rows.
- **Encoding and separators.** Check the CSV encoding and delimiter, then check that parsed rows match the headers. Remove a byte order mark at the start of the file. Do not drop or replace other characters to fix the encoding. If text is damaged, request the original workbook or a fresh UTF-8 export.
- **Display formats.** Excel CSV exports use displayed values, so rounding can remove decimals. Use workbook values when exact amounts matter. For text amounts, check the column's decimal and thousands separators. `1,200` can mean 1200 or 1.2. Keep unclear values for the import questions.
- **Dates and time zones.** Check the sheet's date order and time zone. Google Sheets keeps locale and time zone in **File** > **Settings**. For numeric dates, read the workbook's [1900 or 1904 date system](https://support.microsoft.com/en-us/excel/date-systems-in-excel). Sheets API [serial dates](https://developers.google.com/workspace/sheets/api/reference/rest/v4/DateTimeRenderOption) count days from 30 December 1899. A `timestamp` field needs a time and `Z` or an offset. If the target field needs a timestamp but the source has only a date, list the row in the import questions. Do not guess a time or time zone.
- **IDs and phone numbers.** Excel can [remove leading zeros and lose digits after the fifteenth significant digit](https://support.microsoft.com/en-us/excel/keeping-leading-zeros-and-large-numbers). Read these columns as text. If digits are missing, request the original values. Never use a damaged source ID.
- **Lists inside cells.** The separator between attendees, tags or email addresses can differ from the CSV delimiter. Check it before splitting values. A name can contain a comma, such as `Smith, Ann`.
- **Formulas and sheet features.** Inspect formulas in the workbook or through the Sheets API. A CSV of calculated values does not show which cells were formulas. In the import questions, ask which columns are calculated and what each color means. Do not import summary or pivot tabs. Add each color's meaning as a column in your script's data, not the user's sheet. Handle charts, images and other data with no suitable mapping through [When data doesn't fit](import-export.md#when-data-doesnt-fit).
