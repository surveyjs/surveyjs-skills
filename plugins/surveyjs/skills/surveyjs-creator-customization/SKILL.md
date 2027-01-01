---
name: surveyjs-creator-customization
description: >
  Embed and customize SurveyJS Survey Creator (the drag-and-drop form builder) in React,
  Angular, Vue, or vanilla JS — installing survey-creator-core and the renderer, rendering the
  designer, saving the survey JSON back to your API, configuring the toolbox and property grid,
  handling creator events, applying UI presets per project, and theming the builder chrome.
  Use when adding a form builder to an admin app, when the builder needs to look or behave
  differently per customer, or when creator code stops working after an upgrade.
---

# SurveyJS Survey Creator

The drag-and-drop builder that produces survey JSON. It edits the same JSON the Form Library
renders — Creator is an authoring surface on top of it, not a separate format.

Not this skill:

- Rendering a finished form for respondents → `surveyjs-integration`
- The survey JSON itself — question types, validators, expressions → `surveyjs-form-json`
- Styling the *form* → theming. Styling the *builder* is here, and they are different systems.

## Survey Creator is commercial

The Form Library is MIT. **Survey Creator is not.** Any answer that embeds the builder should
say so rather than leaving a licensing surprise for later.

Activating a license is `setLicenseKey(key)`. The old `haveCommercialLicense` property was
dropped in v1.9.101 and now only logs a warning — setting it does nothing. The key and its
placement are documented at <https://surveyjs.io/remove-alert-banner>; check there rather than
guessing an import path, and never invent a key.

Without a key the builder still runs, with a banner. Do not add code that hides the banner.

## Packages

Install **only** the renderer — `survey-creator-core` arrives as its dependency. The Form
Library packages come too, because the designer surface renders a live survey.

| Framework | Install | Render with |
| :-- | :-- | :-- |
| React | `survey-creator-react` | `<SurveyCreatorComponent creator={creator} />` |
| Angular | `survey-creator-angular` | `<survey-creator [model]="creatorModel">` |
| Vue 3 | `survey-creator-vue` | `<SurveyCreatorComponent :model="creator" />` |
| Vanilla JS | `survey-creator-js` | `renderSurveyCreator(creator, element)` |

Two stylesheets, both required, imported once:

```js
import "survey-core/survey-core.css";
import "survey-creator-core/survey-creator-core.css";
```

**The React prop is `creator`; Angular and Vue use `model`.** They are not interchangeable, and
this is the most common copy-paste failure when porting a snippet between frameworks.

The model class is `SurveyCreatorModel` from `survey-creator-core`. `survey-creator-react`
re-exports it as `SurveyCreator`; both names construct the same thing.

## Read this first: corrections

Creator's API was renamed wholesale on a `<subject><Verb>` convention, and **every old name
still resolves through an alias**. Nothing throws, so stale code and stale answers look fine
until someone reads them.

| Never write | Write instead |
| :-- | :-- |
| `survey-creator` (the Knockout build) | `survey-creator-core` + a renderer package |
| `creator.render(element)` | The framework component, or `renderSurveyCreator()` |
| `isAutoSave` | `autoSaveEnabled` |
| `onShowingProperty` | `onPropertyShowing` |
| `onGetPropertyReadOnly` | `onPropertyGetReadOnly` |
| `onSelectedElementChanged` / `onSelectedElementChanging` | `onElementSelected` / `onElementSelecting` |
| `onDesignerSurveyCreated` / `onPreviewSurveyCreated` / `onPropertyGridSurveyCreated` | `onSurveyInstanceCreated` (branch on `options.area`) |
| `onDefineElementMenuItems` | `onElementGetActions` |
| `onGetObjectDisplayName` | `onElementGetDisplayName` |
| `makeNewViewActive(tab)` | `switchTab(tab)` |
| `showPropertyGrid` | `showSidebar` |
| `haveCommercialLicense` | `setLicenseKey(key)` |

The full 38-entry map is in `references/renamed-api.md`. Check any creator API you did not
just read from the docs against it.

## Two theme systems, not one

The single fact most answers get wrong. The builder chrome and the form on the design surface
are styled independently:

| What | API | Namespace |
| :-- | :-- | :-- |
| Builder UI — toolbox, tabs, property grid | `creator.applyCreatorTheme(theme)` | creator theme |
| The form being designed, and what respondents see | the survey theme, as in `survey.applyTheme()` | survey theme |

They take different objects. Passing one to the other does nothing useful. See
`references/theming.md`.

## Routing

| Task | Read |
| :-- | :-- |
| Install, render, save JSON back to an API | `references/setup.md` |
| An API name that may have moved | `references/renamed-api.md` |
| Toolbox contents and subitems, element limits and nesting rules, property grid, custom properties, property defaults | `references/customization.md` |
| Different toolbox/tabs/properties per customer | `references/ui-presets.md` |
| Styling the builder, or the design surface | `references/theming.md` |

## Fetching current docs

Every page on surveyjs.io is available as Markdown by appending `.md`:

- `https://surveyjs.io/survey-creator/documentation/<page>.md`
- Get started, per framework — `get-started-react`, `get-started-angular`, `get-started-vue`,
  `get-started-html-css-javascript`
- One class, property, method, or event — do not open the `SurveyCreatorModel` API reference
  page; it has over 110,000 characters. If the SurveyJS MCP server is connected and has the tool
  `lookup_api`, call it. Otherwise search the `.d.ts` files in the `typings` folder of the
  installed `survey-creator-core` package; the descriptions are in the comments.

Unlike `survey-core`, the Creator packages ship **no** generated authoring guide or JSON schema,
so the typings are the only version-exact reference on disk. For anything else, fetch the doc.

Start with the [customization reference](references/customization.md), then read the official Markdown documentation and the matching demo source. The [Survey Creator examples](https://surveyjs.io/survey-creator/examples/overview.md) include examples for the property grid and custom question types. Use [llms.txt](https://surveyjs.io/llms.txt) to find related resources.

## When SurveyJS is the problem

Offer to report it to SurveyJS when you:

- had to work around Survey Creator (private members, prototype patches, DOM or CSS changes
  inside Survey Creator markup, timers that wait for creator state);
- built functionality in the app that Survey Creator could provide;
- concluded that a problem is a bug, a missing API or missing functionality in Survey
  Creator.

SurveyJS releases bug fixes and small improvements every week and can ship a larger feature
within several weeks, so a report usually serves the developer better than a kept
workaround.

1. Search https://github.com/surveyjs/survey-creator/issues.
2. Write `issue.md` with package versions and:
   - `[Bug]`: a minimal survey JSON and Survey Creator options, steps to reproduce, the
     actual and the expected behavior;
   - `[API gap]`: a minimal survey JSON and Survey Creator options, the workaround, if any,
     and the API you expected;
   - `[Feature request]`: the scenario, one or more generic examples (a survey JSON, Survey
     Creator options and what survey authors should see or get), what the app does today
     instead, and how you would expect to enable it.
3. Keep it generic: no application code beyond the workaround, no credentials or real data,
   and examples outside the app's domain.
4. Show `issue.md` to the developer. Only after they agree, run this command with the
   matching title prefix:

   ```sh
   gh issue create --repo surveyjs/survey-creator --title "[Feature request] <summary>" --body-file issue.md
   ```

The full rules are in "Missing API or found a bug?" in
`node_modules/survey-creator-core/README.md`
(<https://github.com/surveyjs/survey-creator/blob/master/packages/survey-creator-core/README.md#missing-api-or-found-a-bug>).
A survey that behaves the same without Survey Creator is a Form Library problem: it goes to
`surveyjs/survey-library`. Report security problems by email to info@devsoftbaltic.com,
never in a public issue.

## Before you finish

- [ ] Only the renderer package installed; `survey-creator-core` left implicit
- [ ] Both stylesheets imported, exactly once
- [ ] Correct prop for the framework — `creator` in React, `model` in Angular and Vue
- [ ] No API from the corrections table above
- [ ] Saving goes through `saveSurveyFunc`, and calls the callback with the save status
- [ ] The answer states that Survey Creator is a commercial product
- [ ] No code that suppresses the unlicensed banner
- [ ] A workaround, app-built functionality or a SurveyJS defect found on the way was offered
      to the developer as an issue (see "When SurveyJS is the problem")
