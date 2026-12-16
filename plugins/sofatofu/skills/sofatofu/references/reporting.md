# Reporting and analysis

Read `workspace get` first. The pipeline examples use the default setup. Choose the type, fields and status options that mean what the user wants to measure. Retrieve the data with [record reads](records.md) and [filters](filters.md). Make any charts yourself.

## Choose the presentation

Use the simplest format that answers the question:

| Question                          | Useful result                                                           | Presentation                        |
| --------------------------------- | ----------------------------------------------------------------------- | ----------------------------------- |
| How many deals match?             | The returned count and its scope                                        | A sentence                          |
| What needs attention?             | Records with the relevant issue, such as no owner or no recent activity | A short, prioritised table          |
| How is the pipeline distributed?  | Deal count and known value by stage or owner                            | A comparison table or bar chart     |
| What changed over time?           | Comparable measurements for each period                                 | A table, line chart or column chart |
| Which records explain the result? | The relevant records and their IDs                                      | A detail table                      |

## Make a chart

Use a chart when it shows a comparison or trend more clearly than a table. Give the same key figures in text or a table beside it.

- **Use Sofatofu's colours unless the user asks for others.** Lilac `#EEEBFF` for the background, Cream `#FFFDF8` for the chart area, Ink `#2D2C4E` for titles and labels, Slate `#595A78` for supporting text, and Coral `#FF806B` for the main series. Add Purple `#372986` and Mint `#BEE8D6` for more series. Don't rely on colour alone: label each series.
- **Label everything.** Give the chart a title, label the axes, periods and units, and show the value on each bar or point when space allows. Say in the chart when the data is partial or illustrative.
- **Check the result.** If you can view the chart, look at it before presenting it. Fix cropped, overlapping or unreadable labels.
- **Share the chart.** Save it with a descriptive filename, such as `open-deals-by-stage.svg`. Attach the file or give the user its full path. Display it if the interface supports images. If you cannot create the chart or the user cannot open the file, explain why and use a table.

Include only the fields needed to inspect the finding. Suggest next actions without making unrequested changes.

## Calculate from retrieved data

Use returned counts and aggregates directly. Use calculation tools for derived figures, not estimates, memory or mental arithmetic. Do not fill in missing values.

- **Keep figures traceable.** Use only results from operations that succeeded, and work from the full results, not values that you copied by hand. Keep the query scope, the method and the record IDs behind each figure, so you can show where it came from.
- **Handle money precisely.** Amounts arrive as numbers. Round only for presentation. Check the `currency` setting of each money field in `workspace get`. If a field has no code, ask the user which currency it holds. Don't add amounts in different currencies without an explicit conversion basis.
- **Separate missing from zero.** A missing value is unknown, not zero. Report how many records lack values. For an average over known values, use only those records in the denominator and say so.
- **Define rates.** State the numerator, denominator and period. A zero denominator means the rate isn't available, not that it is zero.
- **Check the output.** Verify row counts and group totals against the source. Deduplicate records by type and ID when combining overlapping searches.

If you cannot answer the question, give the verified records and counts. Say what is missing, why, and what you need.

## Define the scope and check completeness

State the workspace or relevant filters, time period, units and currency. For time-based reports, name the date field used and the timezone where it affects the boundaries.

Use the metric definitions in the request or already used in the workspace. Ask if an unclear definition would materially change the answer. For a sales pipeline, use the `outcome` of its status options, not their names, to identify open (`open`), won (`done`) and lost (`dropped`) deals. For example, in the default setup `{"stage":{"outcome":"done"}}` selects won deals. For win rate, divide wins by wins plus losses. For won revenue, sum the amount field for won deals.

For records at the top or bottom of a field, set `sort` and choose a `limit` of at most 200. This ranked subset needs only the first page. For example, to get the five largest deals:

```text
record search {"type":"deal","sort":[{"field":"value","direction":"desc"}],"limit":5}
```

Calculate over the full matching set, not just the first page:

- For a count alone, use `record search` with `limit` set to `0`.
- For a sum or an average, set `aggregate` on the search, with `limit` set to `0` if you don't need the records. `aggregates` covers every match. For a total by stage, owner, link, or option, add `group_by`: `{"group_by":"event","sum":["balance"]}` gives the balance of each event. If `groups_complete` is `false`, `groups` does not hold every group: say in the report that the breakdown is partial, and use the totals outside `groups` for the full total. Add the field to `count` to report how many matches have a value: an average covers only those.
- If you need all records, follow `next.cursor` to the end. Compare the number of distinct IDs with the last page's `total`. If an ID repeats or the counts differ, read again or report the result as partial. See [Find records](records.md#find-records) for the paging limits.
- If you can't retrieve the complete set, label the analysis as partial and state what is missing. Don't extrapolate a partial sum, average or rate to the whole dataset.

## Respect what the data can establish

Distinguish observations from interpretations and estimates.

- **Pipeline snapshots aren't conversion funnels.** Current deal counts by stage show today's distribution, not how many deals progressed between stages.
- **Trends and durations need history.** Stage conversion, time in stage, historical pipeline value and period-specific win rates require the relevant events or historical observations. Check that [change history](changes.md) covers the requested period.
- **Expected close dates aren't actual outcomes.** Label totals based on an expected close date as scheduled or expected pipeline value, not revenue earned or a probability-weighted forecast. Don't invent stage probabilities.
- **Activity measures need a defined link.** Report what the [`linked` filter](filters.md#records-that-link-to-a-record) found, not that no contact happened outside the CRM.

## Example outputs

Use the workspace's figures in place of these example values.

A complete pipeline summary:

> **Open pipeline by stage.** All 42 open deals, in Lead or In progress. Values in EUR.
>
> | Stage       | Deals | Known value | Deals with no value |
> | ----------- | ----- | ----------- | ------------------- |
> | Lead        | 18    | 54,000      | 3                   |
> | In progress | 24    | 186,500     | 2                   |
> | Total       | 42    | 240,500     | 5                   |
>
> The total covers 37 deals with recorded values. Five deals have no recorded value.

A partial result:

> **Partial: deals expected to close in September 2026**
>
> I retrieved 200 of 236 open deals with an expected close date in September 2026. Their recorded values total EUR 410,000. The next page failed to load, leaving 36 deals unread, so this is not the full total. I can retry that page.
