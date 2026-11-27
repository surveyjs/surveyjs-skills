# Toolbox and property grid

For configuration that differs **per customer or project**, read `ui-presets.md` first — it
covers the same ground declaratively and is usually the better shape.

## Limiting what users can add

The blunt instrument is the `questionTypes` option, which restricts the toolbox to the listed
types:

```js
const creatorOptions = {
  questionTypes: ["text", "checkbox", "radiogroup", "dropdown"]
};
```

### Instance limits and nesting rules

Code: [Limit Question Instances and Panel Nesting](https://surveyjs.io/survey-creator/examples/limit-number-of-survey-elements/documentation.md).
Pick the API by the shape of the rule:

- **Per survey** ("at most one Signature", "at most 3 file uploads"):
  [`onAllowAddElement`](https://surveyjs.io/survey-creator/documentation/api-reference/survey-creator.md#onAllowAddElement).
  It is re-evaluated after every add, copy, convert and delete, and one `allow = false` covers
  the toolbox, the "Add Question" menu, the convert menu and Duplicate — so do not add separate
  checks for those paths.
- **Per container** ("no matrices inside a Dynamic Panel"):
  [`forbiddenNestedElements`](https://surveyjs.io/survey-creator/documentation/api-reference/icreatoroptions.md#forbiddenNestedElements),
  a constructor option or a Creator property. `onAllowAddElement` cannot express this — it
  enables or disables an item for the whole survey. Entries are matched with
  `Serializer.isDescendantOf`, so custom types derived from a forbidden class are blocked too.
  Depth limits: [`maxPanelNestingLevel`](https://surveyjs.io/survey-creator/documentation/api-reference/icreatoroptions.md#maxPanelNestingLevel).

What the example leaves implicit about `onAllowAddElement`:

- **It fires once per toolbox item, and `options.name` is the item name.** The example matches
  `options.name === "signaturepad"`, which misses custom items that insert the same type under
  another name (a `"photo"` item with `json: { type: "file" }`). To limit a question type,
  match `options.json?.type`; count with `getType()` as the example does.
- **Attach the handler before assigning `creator.JSON`.** Creator evaluates the restriction
  once right after loading JSON and skips that pass when the event has no handlers. Attached
  later, a loaded survey that is already at the limit stays unrestricted until the next add or
  delete. The example has the right order; keep it when moving the code into a component.

Both APIs guard designer actions only. JSON pasted into the JSON Editor tab, or loaded from
storage, is not checked — if the limit protects something downstream, also validate on save.

## Toolbox

`creator.toolbox` is a `QuestionToolbox` instance.

**Customise a built-in item** by fetching it and editing its `json` — the object that gets
inserted when the item is dropped onto the design surface:

```js
creator.toolbox.getItemByName("dropdown").json.choices = [
  { text: "Option 1", value: 1 },
  { text: "Option 2", value: 2 }
];
```

**Add a JSON variation** — a preconfigured version of an existing type, useful for reusable
templates:

```js
creator.toolbox.addItem({
  name: "csat",
  title: "CSAT",
  json: { type: "rating", rateMax: 5, title: "How satisfied were you?" }
});
```

JSON variations do not support type conversion, and users can still change any property the
JSON sets. If you need fixed properties, conversion support, or real encapsulated behaviour,
define a **custom question type** instead — that is a Form Library feature
(`ComponentCollection`), documented under *Customize Question Types*, and the toolbox picks up
the new type automatically.

**Layout and grouping:**

| Property / method | Effect |
| :-- | :-- |
| `toolbox.isCompact`, `toolbox.forceCompact` | Icon-only vs full mode |
| `toolbox.defineCategories(...)`, `toolbox.changeCategories(...)` | Group items into categories |
| `toolbox.showCategoryTitles` | Show category headings |
| `toolbox.allowExpandMultipleCategories`, `toolbox.keepAllCategoriesExpanded` | Category expand behaviour |
| `toolbox.showSubitems` | Show or hide subitems |

### Ordering

Recommend only APIs in the [`QuestionToolbox`](https://surveyjs.io/survey-creator/documentation/api-reference/questiontoolbox.md)
reference. `toolbox.orderedQuestions` exists in the source but is undocumented — do not use it.

- **`questionTypes` filters, it does not order.** Listing types in a particular order changes
  nothing. To control order, define categories with
  [`defineCategories()`](https://surveyjs.io/survey-creator/documentation/api-reference/questiontoolbox.md#defineCategories),
  listing items in the wanted order.
- **Reordering whole groups:** [Reorder Categories](https://surveyjs.io/survey-creator/documentation/toolbox-customization.md#reorder-categories).
  Match categories by `name` (`choice`, `text`, …), not by their localized captions.
- **Reordering items inside one group:** no documented method. Either restate the layout with
  `defineCategories()`, or reorder that category's `items` array the way Reorder Categories
  reorders `categories` — undocumented, so say so and have the user verify it.
- **Run reordering last.** The toolbox rebuilds `categories` from its items whenever the items
  change (`addItem()`, `removeItem()`, `changeCategory()`, …), discarding a manual reorder.

### Subitems

For presets that should appear in an item's hover menu rather than as top-level items, use
subitems: [Manage Toolbox Subitems](https://surveyjs.io/survey-creator/documentation/toolbox-customization.md#manage-toolbox-subitems)
and the runnable [Manage Toolbox Subitems](https://surveyjs.io/survey-creator/examples/manage-toolbox-subitems/documentation.md)
example.

- **Built-in subitem IDs.** Generated subitems take the choice value as ID, except the one whose
  value equals the parent item's name, which gets a `-default` suffix. The plain Text subitem of
  Single-Line Input is therefore `"text-default"`, not the `"text"` the docs list.
  [`getSubitem()`](https://surveyjs.io/survey-creator/documentation/api-reference/questiontoolboxitem.md#getSubitem)
  and `removeSubitem()` match by ID, so `"text"` silently finds nothing.
- **Defaults for one subitem** (a mask on Phone Number only): assign a new object to that
  subitem's `json` — `textItem.getSubitem("tel").json = { type: "text", inputType: "tel", … }`.
  Subitems copy the parent's `json` when they are created, so editing the parent's `json`
  afterwards does not reach them. Replace rather than mutate: Creator regenerates subitem JSON
  on toolbox refresh and skips only subitems whose `json` object was replaced.

The compact toolbox does not show subitems. Creator switches to compact mode on its own when
space is narrow, so presets vanish from the toolbox on smaller screens. They stay available in
the page's "Add Question" menu, which shows subitems in either mode. If authors should also
find the presets in the toolbox while the Creator is narrow, keep the full toolbox with
[`forceCompact`](https://surveyjs.io/survey-creator/documentation/api-reference/questiontoolbox.md#forceCompact)
set to `false`.

### Hiding properties

Default to `creator.onPropertyShowing`. The property grid exists only in Creator, and the event
is scoped to one Creator instance. It fires once per property of the selected element, so test
both `options.property.name` and the element type. For one specific type, there are two checks,
and which one fits is the user's call — ask when the request does not settle it:

- `options.element.getType() === "boolean"` — exactly that type.
- `options.element.isDescendantOf("boolean")` — that type plus custom types registered with it as
  the parent. Same result as `getType()` for built-in types.

For "every question", check `options.element.isQuestion`. It is defined on `Base`, so it is safe
on every object the grid shows — the survey, pages, panels and matrix columns return `false`
and keep their full grid.

All three are documented in the [`Base`](https://surveyjs.io/form-library/documentation/api-reference/base.md)
API reference: [`getType()`](https://surveyjs.io/form-library/documentation/api-reference/base.md#getType),
[`isDescendantOf()`](https://surveyjs.io/form-library/documentation/api-reference/base.md#isDescendantOf),
[`isQuestion`](https://surveyjs.io/form-library/documentation/api-reference/base.md#isQuestion).

**Allowlists.** To show only a few properties, set `options.show` from a list — the
[Hide Properties from the Property Grid](https://surveyjs.io/survey-creator/documentation/property-grid-customization.md#hide-properties-from-the-property-grid)
doc has the white-list variant. One list can serve all question types: the event only fires for
properties the element actually has, so listing `choices` shows it on choice-based types and
nowhere else.

**Hiding a property is not removing the feature.** Before warning users about what an allowlist
takes away, check whether the feature has another entry point:

- Conditions (`visibleIf`, `enableIf`, `requiredIf`, …) stay editable in the
  [Logic tab](https://surveyjs.io/survey-creator/documentation/end-user-guide/user-interface.md#logic-tab),
  as long as that tab is enabled.
- Matrix rows and columns stay editable on the design surface. In a row or column title's
  in-place editor, Enter adds a new one and Backspace removes the current one.

Fall back to `Serializer.getProperty(className, name).visible = false` only when the property
should be hidden in every Creator instance in the app. It mutates global `survey-core` metadata:
for an inherited property, `getProperty` adds a copy owned by `className`, and subclasses pick
that copy up, so it behaves like `isDescendantOf`. Do not use `Serializer.findProperty` here — for
an inherited property it returns the shared parent definition, so hiding `title` on `"boolean"`
hides it for every question type.

On v3, a per-project list of visible properties that should live in a reviewed file is a UI
preset's `propertyGrid` section — see `ui-presets.md`.

Code and option names: [Hide Properties from the Property Grid](https://surveyjs.io/survey-creator/documentation/property-grid-customization.md#hide-properties-from-the-property-grid),
the [`onPropertyShowing`](https://surveyjs.io/survey-creator/documentation/api-reference/survey-creator.md#onPropertyShowing)
reference, and the runnable [Remove Properties from the Property Grid](https://surveyjs.io/survey-creator/examples/remove-properties-from-property-grid/documentation.md)
example.

The event was called `onShowingProperty` before v2, and snippets written for it set
`options.canShow` and read `options.obj`. Write `options.show` and `options.element`.

### Overriding default values

Set `surveyOptions.propertyDefaults` in the `SurveyCreatorModel` constructor options to
override defaults for the survey in Designer and Preview. Use registered SurveyJS class names
as keys. For a property omitted from the survey JSON, SurveyJS looks for a default on the
element's class, then on its parent classes, and falls back to the `Serializer` default.
See [Override Default Property Values](https://surveyjs.io/survey-creator/documentation/property-grid-customization.md#override-default-property-values).

The following example makes every row in a Single-Select Matrix question required by default.

```js
import { SurveyCreatorModel } from "survey-creator-core";

const surveyOptions = {
  propertyDefaults: {
    matrix: { eachRowRequired: true }
  }
};

const creator = new SurveyCreatorModel({ surveyOptions });
creator.JSON = surveyJson;
```

Survey Creator omits values that match the configured defaults from the saved survey JSON.
To apply the same defaults when rendering that JSON with Form Library, pass the same options
to `new SurveyModel(surveyJson, surveyOptions)`. To save an initial property value in the
survey JSON, assign a value that differs from the default in an element creation event.
See [Customize Survey Elements on Creation](https://surveyjs.io/survey-creator/documentation/customize-survey-creation-process#customize-survey-elements-on-creation).

Use `getLocaleStrings` from `survey-core` to override default button captions and other
locale-backed defaults. Apply the same locale overrides in the application that renders the
survey.

```js
import { getLocaleStrings } from "survey-core";
const en = getLocaleStrings("en");
en.pageNextText = "Forward";
```

### Help texts

Property editor hints live under `pehelp` in the **Creator** locale strings — `getLocaleStrings`
from `survey-creator-core`, not the `survey-core` function used above. Both packages export a
function with that name, and the `survey-core` dictionary has no `pehelp` object. Code:
[Add Help Texts to Property Editors](https://surveyjs.io/survey-creator/documentation/property-grid-customization.md#add-help-texts-to-property-editors).

### The property grid is a survey

It is a survey in which every property is a question and every category is a page — or a panel
when [`propertyGridNavigationMode`](https://surveyjs.io/survey-creator/documentation/api-reference/survey-creator.md#propertyGridNavigationMode)
is `"accordion"` — which is why it can be customised with the same tools as any other survey.
To reach that survey instance, handle `onSurveyInstanceCreated` and check for the
`"property-grid"` area:

```js
creator.onSurveyInstanceCreated.add((sender, options) => {
  if (options.area === "property-grid") {
    // options.survey is the property grid itself
  }
});
```

That is also the hook for behaviour the property grid inherits from survey-core — validation
among it, since the grid's own questions raise the same events any survey does.

### Hiding a whole category

To hide a category (Conditions, Validation, …) instead of its properties one by one, delete its
page or panel in that handler. Code:
[Hide a Category from the Property Grid](https://surveyjs.io/survey-creator/examples/hide-category-from-property-grid/documentation.md).
What the example leaves implicit:

- **Look the category up as a page *and* as a panel.** `getPanelByName()` alone finds nothing in
  the default navigation mode, where categories are pages.
- **Use the category name, not its caption.** Conditions is `logic`; the caption is localized.
  The same name is used for the survey, pages and panels (`panelbase`), questions, matrix
  columns and multiple-textbox items, so one lookup covers every element. To hide it only for
  some, filter on the event's `obj`, as the example does.
- **It runs per selection.** The property grid survey is rebuilt each time a different element
  is selected, so the handler fires for each one.
- **It does not touch the Logic tab.** Conditions also stay editable there; set
  [`showLogicTab`](https://surveyjs.io/survey-creator/documentation/api-reference/survey-creator.md#showLogicTab)
  to `false` if logic should be off-limits entirely.
- **It hides editors, not data.** Conditions already in the survey JSON stay, and the JSON
  Editor tab still shows them. If another system must own the logic, strip or validate those
  properties on save.

Adding entirely new property editors means defining a custom question JSON configuration, the
same way you would extend a survey. That is documented in the Form Library docs under
*Customize Question Types*.

### Custom properties in their own tab

Placement is documented: [`category`](https://surveyjs.io/form-library/documentation/customize-question-types/add-custom-properties-to-a-form.md#category)
(with the built-in categories and their indexes) and
[`categoryIndex`](https://surveyjs.io/form-library/documentation/customize-question-types/add-custom-properties-to-a-form.md#categoryindex).
What the docs leave out:

- **Captions come from the Creator locale.** The tab title is looked up as
  `pe.tabs.<category>` in `getLocaleStrings` from `survey-creator-core` (not `survey-core`).
  Use a stable identifier as `category` and set the caption there, rather than putting display
  text into `category` itself.
- **Register the property everywhere a schema is re-saved.** Any app that loads the survey JSON
  with `survey-core` and saves it back must run the same `Serializer.addProperty` call, or the
  value is dropped as unknown on save.

### Dependent custom properties

When one custom property's `choices` (or `visibleIf`) reads another property, the dependent
property needs `dependsOn` — without it the function runs once, when the editor is built, and
the list never follows the other property. Code:
[`dependsOn`](https://surveyjs.io/form-library/documentation/customize-question-types/add-custom-properties-to-a-form.md#dependson)
and the runnable [Configure Property Dependencies](https://surveyjs.io/survey-creator/examples/configure-property-dependencies/documentation.md)
example.

`dependsOn` is the whole fix. When the rebuilt list no longer contains the current value,
Creator resets the property editor's value itself. Do not add an
[`onSetValue`](https://surveyjs.io/form-library/documentation/customize-question-types/add-custom-properties-to-a-form.md#onsetvalue)
on the source property to clear the dependent one — it works, but duplicates what Creator
already does.

## Tracking edits

`creator.onModified` fires whenever the survey JSON changes. One caveat worth knowing: edits
made directly in the JSON editor tab are applied to the model when that tab is deactivated, not
on every keystroke, so a handler expecting per-character updates from that tab will not see
them.
