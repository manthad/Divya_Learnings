# Testing, HTTP, HTML, and Playwright

## Testing words

| Term | Meaning |
| --- | --- |
| Use case | A user's goal and interaction. |
| Scenario | High-level behavior to test. |
| Test case | Inputs, steps, and expected result. |
| Preconditions | Required setup. |
| Steps | Actions performed. |
| Expected / actual result | What should happen / what was observed. |
| Smoke | Check the build's main journeys. |
| Sanity | Focus on a change and related behavior. |
| Regression | Check existing behavior after changes. |
| Exploratory | Learn and test while investigating. |
| End-to-end | Test a complete connected journey. |

## HTTP reminders

`Client request → server processing → response`.

GET reads; POST submits/creates; PUT replaces a resource; PATCH partially updates; DELETE removes it.

| Codes | Meaning |
| --- | --- |
| `2xx` | Success: `200 OK`, `201 Created`, `204 No Content`. |
| `3xx` | Redirection: `301`, `302`. |
| `4xx` | Request/access problems: `400` bad request, `401` missing/invalid authentication, `403` refused access, `404` not found. |
| `5xx` | Server problems: `500` internal error, `503` unavailable. |

## HTML reminders

| Tags / attributes | Purpose |
| --- | --- |
| `html`, `body`, `h1`, `p` | Document, visible body, heading, paragraph. |
| `title`, `lang`, `style` | Tooltip/title, language, inline styling. |
| `a href`, `img src/alt/width/height` | Links and images with alternatives/dimensions. |
| `pre`, `br` | Preserve formatting / line break. |
| `b`, `strong`, `i`, `em` | Bold, importance, italic, emphasis. |
| `mark`, `small`, `del`, `ins` | Highlight, small print, deletion, insertion. |
| `sub`, `sup` | Subscript, such as a lower index / superscript, such as a power. |
| `div`, `span` | Block/inline grouping. |
| `ul`, `ol`, `li` | Unordered/ordered lists and items. |
| `table`, `tr`, `td`, `th` | Table, row, data cell, header. |
| `form`, `input`, `button` | User-input controls. |

Style examples: `color`, `background-color`, `font-family`, `font-size:300%`, `text-align:center`.

## Playwright locators

**Memory cue:** find it as a user would, then act.

```js
await page.getByRole('button', { name: 'Login' }).click();
await page.getByLabel('Password').fill('secret123');
await page.getByPlaceholder('Enter your email').fill('student@example.com');
```

- `getByRole`: button, link, heading, checkbox, plus its accessible name.
- `getByLabel`: labelled form fields.
- `getByPlaceholder`: hint text, which can change.
- A stable test marker can identify an error: `<div data-testid="login-error">Invalid password</div>`.
