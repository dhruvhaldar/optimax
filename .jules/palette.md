## 2024-05-22 - [Pattern: Form Labels]
**Learning:** Inputs in this codebase (e.g., LPSolver) consistently lack explicit `htmlFor`/`id` association, relying on implicit context or missing it entirely.
**Action:** Always verify label-input association manually or with tools.

## 2024-05-22 - [Issue: Git Tracking]
**Learning:** `__pycache__` files are tracked in git, causing phantom changes when running the backend.
**Action:** Be careful not to stage/commit these files. Use `git reset` or `git restore` on them if they appear modified.

## 2025-03-14 - [UX/Crash Prevention on Formats]
**Learning:** Missing explicit null checks on solver results (like `result.fun` or array elements) before calling `.toFixed()` crashes the React application completely when a problem is infeasible, causing an abrupt and poor user experience (client-side DoS).
**Action:** Always verify variables are not `null` or `undefined` before chaining formatting methods to ensure graceful degradation and display of "N/A" fallback states.

## 2024-04-06 - Form Keyboard Shortcuts and Native Validation
**Learning:** When attaching custom keyboard shortcuts (e.g., `Cmd+Enter`) to forms, triggering submissions directly via a React handler bypasses native HTML form validation (such as `required` attributes). This leads to components trying to process empty or invalid inputs, potentially causing unhandled exceptions downstream.
**Action:** Always trigger programmatic form submissions using `e.currentTarget.requestSubmit()` rather than directly invoking the form's logic handler. This ensures native HTML validation intercepts invalid states before the programmatic handler is fired.

## 2024-04-08 - Added explicit required indicators to form fields
**Learning:** Native HTML5 `required` attributes convey requirement state to screen readers programmatically, but this isn't visible to sighted users unless explicitly styled. Duplicated `required` attributes and hidden `className="..."` inside elements were also observed.
**Action:** Always append a visible indicator, such as `<span aria-hidden="true">*</span>`, to the labels of required inputs to ensure visual accessibility without double-announcing to screen readers.
## 2026-05-03 - Field-Specific Validation Feedback\n**Learning:** When users input complex formats like JSON matrices, generic form-level errors force them to hunt for syntax mistakes across multiple fields. Catching parsing errors individually and associating them directly with the specific input via `aria-invalid` and `aria-describedby` drastically reduces cognitive load for both visual and screen-reader users.\n**Action:** Always parse complex input fields individually and bind validation state directly to the exact field, clearing the error .
## 2026-05-03 - Field-Specific Validation Feedback
**Learning:** When users input complex formats like JSON matrices, generic form-level errors force them to hunt for syntax mistakes across multiple fields. Catching parsing errors individually and associating them directly with the specific input via `aria-invalid` and `aria-describedby` drastically reduces cognitive load for both visual and screen-reader users.
**Action:** Always parse complex input fields individually and bind validation state directly to the exact field, clearing the error onChange.

## 2026-05-03 - Focus Management on Validation Errors
**Learning:** When client-side form validation triggers an error state (e.g., during custom JSON parsing), users (especially screen-reader and keyboard-only users) can lose their place if focus remains on the submit button. Manually directing focus back to the exact input field that failed validation provides an immediate, frictionless path to correction.
**Action:** Always accompany field-specific error states with a focus shift back to the invalid input (`document.getElementById(id)?.focus()`) to streamline the correction flow.

## 2024-07-03 - [Accessibility: Image Focus]
**Learning:** Adding `tabIndex={0}` to purely visual or non-interactive `<img>` tags (even those with `alt` text) adds them to the keyboard focus order. This makes them appear actionable and creates a confusing experience for keyboard-only users, as pressing Enter or Space does nothing.
**Action:** Avoid adding `tabIndex={0}` or focus styles to static images. Let screen readers announce them naturally via `alt` text without trapping keyboard focus.

## 2024-07-05 - Native Select Dropdown Visibility in Dark Themes
**Learning:** When applying light text colors (e.g., `text-white`) to a native `<select>` element for a dark theme, the child `<option>` elements inherit this text color. However, many browsers render the dropdown menu with a system-default background (often white in light mode). This results in invisible white text on a white background for the dropdown options.
**Action:** Always explicitly define a dark background color (e.g., `bg-slate-800 text-white`) on the `<option>` elements themselves when using native `<select>` dropdowns in dark-themed React applications to guarantee text contrast and visibility regardless of the user's OS theme.
