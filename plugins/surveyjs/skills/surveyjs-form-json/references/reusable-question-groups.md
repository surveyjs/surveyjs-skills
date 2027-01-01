# Reusable question groups (composite question types)

Use a composite question type when the same group of fields appears more than once (addresses,
contact details, money with a currency), in one form or in several, or when the group must be
stored as an object. Register the group once, then use its name as a question `type`.

Use something else when:

- the group is used once and its answers can stay flat → `panel`
- the respondent adds entries to a list → `paneldynamic`

Do not repeat the fields with prefixes (`billingCity`, `shippingCity`) and reshape the data in
the app. A composite already stores `{ "homeAddress": { "street": "...", "city": "..." } }`.

## Example

```js
// address-question.js
import { ComponentCollection } from "survey-core";

ComponentCollection.Instance.add({
  name: "address", // lowercase
  title: "Address",
  elementsJSON: [
    { type: "text", name: "street", title: "Street", isRequired: true },
    { type: "text", name: "city", title: "City", isRequired: true },
    { type: "dropdown", name: "country", title: "Country", isRequired: true,
      choices: [{ value: "DE", text: "Germany" }, { value: "US", text: "United States" }] },
    { type: "text", name: "state", title: "State", isRequired: true,
      visibleIf: "{composite.country} = 'US'" }
  ]
});
```

```json
{ "pages": [{ "name": "page1", "elements": [
  { "type": "address", "name": "homeAddress", "title": "Home address" },
  { "type": "boolean", "name": "sameAddress", "title": "Deliver to the same address" },
  { "type": "address", "name": "deliveryAddress", "title": "Delivery address",
    "enableIf": "{sameAddress} <> true",
    "setValueIf": "{sameAddress} = true", "setValueExpression": "{homeAddress}" },
  { "type": "text", "name": "customsNumber", "title": "Customs number",
    "visibleIf": "{deliveryAddress.country} = 'US'" }
] }] }
```

While `sameAddress` is true, the delivery address is read-only and follows every change of the
home address. After that it keeps the copied value, and the respondent can edit it.

## Expressions

- Inside the group: `{composite.country}`
- From the rest of the survey: `{deliveryAddress.country}`
- Inside a Dynamic Panel that contains the group: `{panel.address.country}`. The linter does not
  check the inner name here, so check it by hand.

## Registration and limits

- Register the type in one shared module. Import it before any `Model` is created, also on the
  server, in tests, and before the linter runs. A `Model` created earlier drops the question, and
  registering the same name twice throws.
- The type lives in code: the survey JSON works only where the type is registered.
- In Survey Creator, users can add the question but cannot edit its inner questions.
- In multi-user filling the whole object is one value: if two users change different inner fields
  at the same moment, the last write wins.

Custom properties, `onValueChanged`, and localization:
<https://surveyjs.io/form-library/documentation/customize-question-types/create-composite-question-types.md>
