# Record lists: tables and cards with filter, sorting, and paging

Show a list of records with a built-in question, not with a third-party grid or hand-written
filter inputs:

- **Table** — Dynamic Matrix (`matrixdynamic`), one row per record.
- **Cards** — Dynamic Panel (`paneldynamic`), one panel per record. Use it when a record has
  long text or too many fields for a row.

Search, quick filters, and presets come from a separate question, `"type": "filter"`. Bind it
with `targetQuestion`, set to the `name` of the matrix or panel. Sorting (`allowSort`) and
paging (`pageSize`) are properties of the matrix or panel. Requires `survey-core` 3.3.1 or later.

## Example

```json
{
  "showNavigationButtons": false,
  "pages": [{
    "name": "orderList",
    "elements": [
      { "type": "filter", "name": "orderFilter", "title": "Filter orders",
        "targetQuestion": "orders",
        "fields": [{ "name": "customer" }, { "name": "status" }, { "name": "total" }],
        "presets": [{ "name": "open", "title": "Open orders", "expression": "{status} = 'new'" }] },
      { "type": "matrixdynamic", "name": "orders", "title": "Orders",
        "readOnly": true, "readOnlyMode": "view",
        "keyName": "id", "allowSort": true, "pageSize": 10,
        "columns": [
          { "name": "id", "title": "Order #", "cellType": "text", "inputType": "number" },
          { "name": "customer", "title": "Customer", "cellType": "text" },
          { "name": "status", "title": "Status", "choices": ["new", "shipped"] },
          { "name": "total", "title": "Total", "cellType": "text", "inputType": "number" }
        ] }
    ]
  }]
}
```

Filter and preset expressions use the record's field names: `{status}`, not `{row.status}`.

## Where the records come from

- **All records are in the browser**: assign them as the answer,
  `survey.data = { orders: records }`. Filtering, sorting, and paging run on the client.
- **Records come from your API, or there are too many to load at once**: assign a data source in
  code, `survey.getQuestionByName("orders").dataSource = { read, ... }`. It is not a survey JSON
  property, and its records are not in `survey.data`. Set `capabilities` to run paging, sorting,
  and filtering on the server; without it, `read` must return every record.

| Need | Read this |
| :-- | :-- |
| Read-only table, complete demo | <https://surveyjs.io/form-library/examples/data-grid-view/reactjs.md> |
| Read-only cards, complete demo | <https://surveyjs.io/form-library/examples/record-list-view/reactjs.md> |
| Filter fields, search, presets for a matrix | <https://surveyjs.io/form-library/examples/filtering-in-matrices/reactjs.md> |
| The same for a Dynamic Panel | <https://surveyjs.io/form-library/examples/filtering-in-dynamic-panel/reactjs.md> |
| Initial sort order, several sort levels | <https://surveyjs.io/form-library/examples/sorting-in-matrices/reactjs.md> |
| Page size limit, current page in code | <https://surveyjs.io/form-library/examples/paging-in-matrices/reactjs.md> |
| Server-side paging, saving edits, SQL / MongoDB / OData queries | <https://surveyjs.io/form-library/documentation/implement-a-data-source.md> |
| Every Filter property and method | <https://surveyjs.io/form-library/documentation/api-reference/questionfiltermodel.md> |
