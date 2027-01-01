---
name: surveyjs-form-json
description: >
  Author, edit, or debug SurveyJS survey/form JSON — question types, pages, panels, choices,
  validators, conditional visibility (visibleIf / enableIf), expressions, triggers, matrices,
  dynamic panels, localization, and quiz scoring. Use whenever writing or changing a survey
  JSON definition, when a form needs a reusable group of questions (an address, contact
  details), has the same fields twice, or must store a nested object in the data, when a
  property seems to be ignored, when survey JSON fails to load, or when you are unsure whether
  a question type or property name exists.
---

# SurveyJS survey JSON

The JSON schema that `survey-core` loads. Same JSON everywhere: the Form Library renders it,
Survey Creator edits it, the PDF generator exports it, the Dashboard reads results produced
from it.

Not this skill:

- Installing and rendering the library → `surveyjs-integration`
- Statically checking finished JSON for broken references, dead conditions, and cycles →
  `surveyjs-linter` (`survey-core/linter`)
- Embedding the drag-and-drop builder → `surveyjs-creator-customization`
- Themes, colors, fonts, spacing → theming. A **theme JSON is not survey JSON**: it is a
  separate object of `cssVariables` passed to `survey.applyTheme()`, and it never belongs
  inside the survey definition.

## Never author survey JSON from memory

The library ships its own authoring guide and JSON Schema, regenerated from the source on
every release. Read them. This is not a fallback for hard cases — it is the normal path.

Two reasons memory is the worst available source here:

1. **Property names moved between majors, and the old names still parse.** `hasOther`,
   `optionsCaption`, `goNextPageAutomatic`, `isAllRowRequired` and ~44 others are accepted
   silently as legacy aliases. Nothing throws, nothing warns, and the form works — so the
   mistake never surfaces until someone reads the JSON.
2. **Capabilities were added.** Question types that genuinely did not exist a version ago do
   now. Answering "SurveyJS can't do that, use a custom widget" is a common and confident
   failure.

## Step 1 — resolve the shipped artifacts

These files sit in the installed package, so they describe **the version this project actually
runs**:

| File | What it is |
| :-- | :-- |
| `survey-core/llms/survey-json-authoring.md` | Authoring guide — every question type, its properties, defaults and examples |
| `survey-core/surveyjs_definition.json` | JSON Schema (draft-07) of the whole survey JSON — the authority on names |
| `survey-core/llms.txt` | Index of guides and demos by task |

`survey-core` is usually a *transitive* dependency, pulled in by `survey-react-ui` /
`survey-angular-ui` / `survey-vue3-ui` / `survey-js-ui`, so do not assume a top-level folder.
Resolve the package directory, then read the files from disk by path:

```bash
node -p "require('path').dirname(require.resolve('survey-core'))"   # package directory
npm ls survey-core                                                  # installed version
```

If the first command reports `Cannot find module 'survey-core'`, the package can still be
installed: pnpm does not expose transitive dependencies. Resolve it through the renderer that the
project uses:

```bash
node -p "require('path').dirname(require.resolve('survey-core', {paths: [require.resolve('survey-react-ui')]}))"
```

The package declares an `exports` map that does not list these files, so
`require("survey-core/surveyjs_definition.json")` and `require.resolve("survey-core/package.json")`
both fail. That blocks the module resolver only — reading the paths off disk works normally,
which is what you want here anyway.

If the package is not installed, or the guide is missing from it, fetch the same files from the
CDN — **always pinned to an exact version**, never to a floating tag:

```
https://cdn.jsdelivr.net/npm/survey-core@<version>/llms/survey-json-authoring.md
https://cdn.jsdelivr.net/npm/survey-core@<version>/surveyjs_definition.json
```

Take the version from `package.json`. When there is no `survey-core` to pin to, resolve the
latest version first and substitute it — do not fetch `survey-core@latest`:

```bash
curl -s https://registry.npmjs.org/survey-core/latest    # -> {"version":"X.Y.Z", ...}
```

A floating tag is cached by the CDN as an alias (`s-maxage=43200`), so for up to half a day after
a release it still serves the **previous** version. The guide would at least admit it, on its
line-3 stamp; `surveyjs_definition.json` carries no version anywhere, so a stale schema is
indistinguishable from a current one. Resolving first also gives you the version number this
skill requires you to report.

`unpkg.com/survey-core@<version>/...` serves byte-identical files if jsDelivr is unreachable.
`app.unpkg.com` does **not**: it is the file-browser UI, and returns an HTML page with the
content escaped inside it rather than the raw file.

## Step 2 — check the version stamp before trusting the guide

Line 3 of the guide reads `Generated from survey-core X.Y.Z`. Compare it with the installed
version. They must match: the guide embeds a schema URL pinned to **its own** version, so a
mismatched copy sends you to validate against a different release.

| Situation | What to do |
| :-- | :-- |
| Both files present, stamp matches | Use both. Normal case. |
| Stamp disagrees with the installed version | Distrust the local guide — it is stale build output. Fetch the pinned URL instead. |
| Guide missing (predates its release) | Fetch the pinned URL. On 404, use the latest guide for shape and idiom, but validate against the **local** `surveyjs_definition.json`, which is version-exact. |
| No `survey-core` in the project | Resolve the latest version, fetch it pinned, and tell the user which version you assumed. |

The schema is the authority on *what exists*; the guide is the teaching text explaining *how
to use it*. When they disagree, the local schema wins.

## Step 3 — follow the guide's Output rules, minus the envelope

The guide opens with an **Output rules** section. Apply all of its content rules:

- Only the `type` strings the guide lists. There are no others, with one exception: types that
  the app itself registers with `ComponentCollection`. Before writing JSON, search the project
  for `ComponentCollection` and reuse a registered type that fits. To add one, read
  [references/reusable-question-groups.md](references/reusable-question-groups.md).
- Only property names listed for that type; never invent one, never carry one over from
  another type.
- Enum values exactly as written.
- Omit any property whose value equals the documented default.
- Every question needs a `name`, unique across the document — it is the key in the result data.
- An expression may only reference the `name` of a question that exists in the document.

Ignore one rule: the guide says to reply with *one JSON object and nothing else*, because it
is written for a JSON-generation endpoint. In an interactive session, write the JSON to the
file it belongs in and explain what changed.

**When editing existing JSON, edit it** — do not regenerate the form from the request. A
follow-up like "now make the rating required" means one property changes and everything else
survives byte-for-byte.

## Return a complete survey, not a question fragment

"JSON schema", "the schema", and "survey JSON" in a user request mean a **complete SurveyJS
survey definition** — the object `new Model(json)` loads. They do not mean a JSON Schema
(draft-07) document, and they do not mean a standalone question.

The guide's **The shape of a survey** section is the default output: one object with `pages`,
each page with `elements`, each element a question or a panel. Root-level `elements` is valid
(the library wraps them in a page); prefer `pages` unless you are editing a file that already
uses the root-`elements` form.

- A `{ "type": "slider", ... }` (or any other question or panel object) is a **fragment**.
  Hand a fragment back only when the user asked for one — "just the question", "the element
  JSON", "a snippet to paste into `elements`".
- Keep the requested scope. Wrap only the questions they asked for; do not invent extra
  pages, questions, or branding to make the document look larger.
- When editing an existing survey file, this still means edit that file. Do not wrap a
  follow-up change in a new survey envelope.

## Step 4 — validate before you hand it back

Run both checks; each finds errors that the other misses.

**Against the shipped schema** — plain draft-07, so any JSON Schema validator works. It finds
values of the wrong type, such as `"isRequired": "yes"`, but it accepts unknown properties,
legacy aliases, and unknown question types. A pass does not prove that a name exists.

**Against the library itself** — finds unknown properties, unknown question types, and values
outside an enum:

```js
import { Model } from "survey-core";

const survey = new Model();
survey.fromJSON(json, { validatePropertyValues: true });
console.log(survey.jsonErrors);   // null or empty when the JSON is clean
```

The options object goes to `fromJSON`, **not** to the `Model` constructor — `new Model(json)`
loads without validating property values.

Neither check reports a legacy alias such as `hasOther`. Compare your property names with the
guide's "Never emit these legacy aliases" list.

Neither check catches a `visibleIf` / `enableIf` / `defaultValueExpression` that
references a question name which does not exist. Expressions are not resolved against the
document at load time, so that JSON validates cleanly and silently misbehaves at runtime.
Check every expression's referenced names by hand.

**If the JSON uses a type registered with `ComponentCollection`**, the shipped schema does not
list it, and a `Model` reports an error unless the type is registered. Use one or both of these
checks:

- Register the type first, then run the `Model` check above.
- Pass the definition to the linter (`surveyjs-linter`) in `options.components`, an object keyed
  by the type name: `{ address: { elementsJSON: [...] } }`. An array is ignored without an error.

Without the definition, the linter reports an unregistered type only as `info`. Registering the
type removes that finding, but a wrong inner name such as `{deliveryAddress.contry}` is found
only when `options.components` is passed too.

## Find worked examples

Before you say that SurveyJS cannot do something, or write custom code for it, look for the
feature in the reference files of this skill, then in the index (`survey-core/llms.txt`, see
Step 1), then in the demo index linked below. "Fetching current docs" in `surveyjs-integration`
explains how to open a page and how to look up one API member.

The [Form Library examples](https://surveyjs.io/form-library/examples/overview.md) show how to use conditional logic, matrix questions, dynamic panels, choice questions, and scoring in a survey. Check the properties you use against the authoring guide and schema from the installed package, then validate the survey JSON schema as in Step 4.

To show a list of records with a Filter control, sorting, and paging, read
`surveyjs-integration/references/record-lists.md`.

For a group of fields that appears more than once or must be stored as an object, such as an
address, read [references/reusable-question-groups.md](references/reusable-question-groups.md).

For the built-in **Other** choice, read [references/built-in-other-choice.md](references/built-in-other-choice.md). It covers
the correct JSON, result shape, and when to use `storeOthersAsComment`.

For built-in input masks, fetch
<https://surveyjs.io/form-library/examples/masked-input-fields/documentation.md>
for types, `maskSettings`, and examples, then read
[references/input-masking.md](references/input-masking.md) for where they apply, `inputType`
constraints, stored vs displayed values, and mistakes to avoid.

To bind a slider to a text input, fetch
<https://surveyjs.io/form-library/examples/sync-slider-with-input-fields/documentation.md>
then read [references/slider-input-binding.md](references/slider-input-binding.md) for the
mistakes models invent: `setvalue` triggers, `columnCount`, titles (hidden on a single
companion field; `"Min:"` / `"Max:"` on the left for a range), a 50%-wide single text
field, and a text input with no `defaultValue`.

## When SurveyJS is the problem

Offer to report it to SurveyJS when you:

- had to work around the Form Library (private members, prototype patches, DOM or CSS
  changes inside SurveyJS markup, timers that wait for survey state);
- built functionality in the app that the Form Library could provide;
- concluded that a problem is a bug, a missing API or missing functionality in the Form
  Library.

SurveyJS releases bug fixes and small improvements every week and can ship a larger feature
within several weeks, so a report usually serves the developer better than a kept
workaround.

1. Search https://github.com/surveyjs/survey-library/issues.
2. Write `issue.md` with package versions and:
   - `[Bug]`: a minimal survey JSON, steps to reproduce, the actual and the expected
     behavior;
   - `[API gap]`: a minimal survey JSON, the workaround, if any, and the API you expected;
   - `[Feature request]`: the scenario, one or more generic examples (a survey JSON and what
     respondents should see or get), what the app does today instead, and how you would
     expect to enable it.
3. Keep it generic: no application code beyond the workaround, no credentials or real data,
   and examples outside the app's domain.
4. Show `issue.md` to the developer. Only after they agree, run this command with the
   matching title prefix:

   ```sh
   gh issue create --repo surveyjs/survey-library --title "[Feature request] <summary>" --body-file issue.md
   ```

The full rules are in "Missing API or found a bug?" in `node_modules/survey-core/README.md`
(<https://github.com/surveyjs/survey-library/blob/master/packages/survey-core/README.md#missing-api-or-found-a-bug>).
Report security problems by email to info@devsoftbaltic.com, never in a public issue.

## Before you finish

- [ ] The guide and schema you used came from the installed version, stamp checked
- [ ] Every `type` appears in the guide's Question types section or is registered by the app with
      `ComponentCollection`
- [ ] No property invented, and none borrowed from a different question type
- [ ] No legacy alias — the guide lists them explicitly as "never emit"
- [ ] Complete survey (`pages` / `elements`), not a standalone question, unless a fragment was requested
- [ ] Validated, with no `jsonErrors`
- [ ] Every expression references a `name` that exists in this document
- [ ] Names are unique across the whole survey
- [ ] No theme, styling, or backend properties mixed into the survey definition
- [ ] A workaround, app-built functionality or a SurveyJS defect found on the way was offered
      to the developer as an issue (see "When SurveyJS is the problem")
