---
name: surveyjs-integration
description: >
  Integrate the SurveyJS Form Library into React, Next.js, Angular, Vue, vanilla JS, or
  jQuery apps — installing survey-core, survey-react-ui, survey-angular-ui, survey-vue3-ui,
  or survey-js-ui; creating a Model from survey JSON; rendering it; applying themes, design
  tokens, and Bootstrap/MUI/shadcn adapters; handling events; saving results to your own
  backend; showing a list or table of records; and multi-user form filling. Use when adding,
  upgrading, theming, or debugging an embedded SurveyJS form, when a survey renders blank,
  renders unstyled, or resets on every keystroke, when the app needs a list, table of records,
  data grid, filter, sorting, or server-side paging, or when several users edit the same form.
---

# SurveyJS Form Library integration

Renders a JSON form definition in a web app and collects responses. This skill covers
**getting the library into an app and running correctly**.

Not this skill:

- Writing the survey JSON itself (question types, validators, conditional logic) → `surveyjs-form-json`
- Matching the survey to an app design, design system, or brandbook — custom themes, theme
  adapters, per-control CSS → `surveyjs-brand-styling`
- Embedding the drag-and-drop form builder → `surveyjs-creator-customization`
- Visualizing collected responses with charts and tables → `surveyjs-dashboard`
- Exporting the form or its responses as a PDF document → `surveyjs-pdf-generator`
- Extracting responses from scanned or photographed paper forms and PDFs →
  `surveyjs-response-extractor`

## Read this first: corrections

Training data is full of SurveyJS patterns that no longer work. These are the most common.
**Check generated code against this table before returning it.**

| Never write | Write instead |
| :-- | :-- |
| `survey-react` | `survey-react-ui` |
| `survey-angular` | `survey-angular-ui` |
| `survey-vue` (Vue 2) | `survey-vue3-ui` (Vue 3) |
| `survey-knockout` | `survey-js-ui` |
| `survey-jquery` | `survey-js-ui` (jQuery uses the vanilla JS integration) |
| `survey-core/defaultV2.css` | `survey-core/survey-core.css` |
| `survey-core/modern.css` | `survey-core/survey-core.css` |
| `survey-core/survey.css` | `survey-core/survey-core.css` |
| `StylesManager.applyTheme("...")` | `import { X } from "survey-core/themes"` → `survey.applyTheme(X)` |
| Overriding `.sv_*` / `.sd-*` CSS classes | Design tokens — see `references/theming.md` |
| `options.showDataSaving(...)` | `options.showSaveInProgress(...)` |

If an existing file in the repo uses a left-column pattern, it is on an old major version.
Confirm with the user before mixing new code into it — do not silently half-migrate.

## Packages

Install **only** the framework renderer. It pulls in `survey-core` automatically; installing
both invites a version mismatch, which is a common cause of a blank render.

| Framework | Install | Renders with |
| :-- | :-- | :-- |
| React / Next.js | `survey-react-ui` | `<Survey model={model} />` |
| Angular (v12+, needs `@angular/cdk`) | `survey-angular-ui` | `<survey [model]="model">` |
| Vue 3 | `survey-vue3-ui` | `<SurveyComponent :model="survey" />` |
| Vanilla JS / jQuery | `survey-js-ui` | `survey.render(el)` |

The model class is always `Model`, imported from `survey-core`, on every framework.
The stylesheet is always `survey-core/survey-core.css`, imported exactly once.

## Guardrails

**There is no SurveyJS backend.** Never generate code that POSTs results to a surveyjs.io
URL, authenticates against a SurveyJS account, or fetches form definitions from a SurveyJS
server. Schemas and responses live in the host application's own database and API. The
legacy `surveyPostId` property targets a discontinued service — do not use it.

**Form Library is MIT-licensed and needs no license key.** Do not add `setLicenseKey` to a
Form Library integration. AI Form Response Extractor is also MIT-licensed but is a separate,
server-side product — see `surveyjs-response-extractor`. Survey Creator, Dashboard, and PDF
Generator require commercial developer
licenses; their license setup does not belong here.

**Create the `Model` once.** Rebuilding it on every render wipes answers on each keystroke.
This is the single most common integration bug; each framework file shows the correct form.

## Routing

| Task | Read |
| :-- | :-- |
| React or Next.js setup, SSR/hydration (v3 supports SSR) | `references/react.md` |
| Angular setup, modules vs standalone | `references/angular.md` |
| Vue 3 setup, plugin vs direct import | `references/vue.md` |
| Plain HTML page, CDN, or jQuery | `references/vanilla-js.md` |
| Themes, dark mode, brand colors, Bootstrap/MUI/shadcn | `references/theming.md` (deeper rebranding work → `surveyjs-brand-styling`) |
| Loading schemas, saving results, partial save, events | `references/data-and-events.md` |
| A list, table of records, data grid, or cards with filter, sorting, and client- or server-side paging | `references/record-lists.md` |
| Several users edit the same form at the same time | `references/multi-user-filling.md` |
| Blank, unstyled, duplicated, or resetting survey | `references/troubleshooting.md` |

## Fetching current docs

Before you say that SurveyJS cannot do something, or write custom code for it, look for the
feature in the reference files of this skill, then in the index:

- Index of guides and demos by task — `llms.txt` in the folder of the installed `survey-core`
  package. Read it from disk; Step 1 of `surveyjs-form-json` explains how to find the folder.
  Use <https://surveyjs.io/llms.txt> for the other products, or if the file is missing.
- Demo index, if the index does not list the feature —
  <https://surveyjs.io/form-library/examples/overview.md>

Open only the page you need, as Markdown:

- Docs — `https://surveyjs.io/form-library/documentation/<page>.md`
- Demo, framework-neutral — `https://surveyjs.io/form-library/examples/<name>/documentation.md`
- Demo, framework source — `https://surveyjs.io/form-library/examples/<name>/<framework>.md`
  where `<framework>` is `reactjs`, `angular`, `vue3js`, or `vanillajs`

For one class, property, method, or event, do not open an API reference page: it can have
almost 200,000 characters. If the SurveyJS MCP server is connected and has the tool
`lookup_api`, call it. Otherwise search the typings (`.d.ts`) in the installed
`survey-core` package.

The website describes the latest version. If a page and the installed package differ, the
package is right for this project. Prefer both over blog posts and Stack Overflow answers,
which skew toward the outdated patterns above.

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
Survey Creator problems go to `surveyjs/survey-creator`. Report security problems by email
to info@devsoftbaltic.com, never in a public issue.

## Before you finish

- [ ] `survey-core/survey-core.css` imported exactly once, at app level
- [ ] No legacy package name in `package.json` or in any import
- [ ] `survey-core` and the renderer are on the same version (or `survey-core` is absent as a
      direct dependency, which is better)
- [ ] `Model` constructed once — memoized, in `ngOnInit`, or module-scope — never in a render body
- [ ] No `StylesManager`; themes applied via `survey.applyTheme(...)`
- [ ] Results POST to the application's own endpoint
- [ ] `onComplete` reports failure to the respondent via `options.showSaveError(...)` rather
      than swallowing it
- [ ] A workaround, app-built functionality or a SurveyJS defect found on the way was offered
      to the developer as an issue (see "When SurveyJS is the problem")
