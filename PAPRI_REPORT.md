# Papri report

App: https://github.com/gapeva/pap-fund-waitinglist
Test #50, 28 November 2026.

## In short

- Health score: 76 out of 100.
- Problems found: 6 (0 must fix now, 3 fix soon, 3 nice to fix).
- Fixed by Papri: 0.
- Still open: 6.

## What Papri changed

Nothing yet. Papri changes your code only after you accept a fix and save it to GitHub.

## Every problem

## 1. A script on the page crashes (major)

- How urgent: fix soon.
- Page: http://127.0.0.1:8080/
- What happened: Uncaught ReferenceError: tailwind is not defined
- Suggested fix: The script that sets Tailwind configuration runs before the Tailwind library is guaranteed to be loaded, causing a ReferenceError. Initializing the global tailwind object if it doesn't exist ensures the config assignment is safe.
- Files: index.html
- Status: being saved

## 2. A script on the page crashes (major)

- How urgent: fix soon.
- Page: http://127.0.0.1:8080/
- What happened: Uncaught ReferenceError: lucide is not defined
- Suggested fix: The page tries to call lucide.createIcons() but the imported script does not expose a global 'lucide' object, causing a ReferenceError. Switching the script source to the UMD build provides the global variable, fixing the crash.
- Files: index.html
- Status: suggested, waiting for you

## 3. A form crashes when sent (major)

- How urgent: fix soon.
- Page: http://127.0.0.1:8080/
- What happened: Form 1, sent filled with test data: A script crashed: ReferenceError: tailwind is not defined
- Suggested fix: The inline script set tailwind.config before the Tailwind library defined the global tailwind variable, causing a ReferenceError that broke the form submission. Adding a guard (window.tailwind = window.tailwind  {};) ensures the object exists before assigning the config, preventing the crash
- Files: index.html
- Status: suggested, waiting for you

## 4. Some form fields have no label (minor)

- How urgent: nice to fix.
- Page: http://127.0.0.1:8080/
- What happened: On 1 page: /. 8 in all, for example: input fullName; input phone; input email; select cadre; select licenseStatus
- Status: no fix could be suggested

## 5. Some buttons or links have no name (minor)

- How urgent: nice to fix.
- Page: http://127.0.0.1:8080/
- What happened: On 1 page: /. 1 in all, for example: button
- Suggested fix: The modal close button only contains an icon, giving it no accessible name for screen readers. Adding an aria-label provides a descriptive name, fixing the accessibility issue.
- Files: index.html
- Status: suggested, waiting for you

## 6. The page has no description for search results (minor)

- How urgent: nice to fix.
- Page: http://127.0.0.1:8080/
- What happened: On 1 page: /
- Suggested fix: The page lacked a meta description, so search engines show no description for search results. Added a meta name="description" tag after the viewport meta tag to provide a concise summary of the page content.
- Files: index.html
- Status: suggested, waiting for you

## What to do next

- Fix the 3 serious problems first: open them in Fixes and code and ask Papri for a fix.
- Test again after your next change, so new problems are caught early.

## Ready for more users?

Not yet: serious problems are still open. Fix them before you invite many users.
