# Papri report

App: https://github.com/gapeva/pap-fund-waitinglist
Test #46, 28 November 2026.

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
- Suggested fix: The inline script tried to set tailwind.config before the Tailwind global existed, causing a ReferenceError. Initialising the global safely with window.tailwind = window.tailwind  {} ensures the variable exists before assigning the config.
- Files: index.html
- Status: being saved

## 2. A script on the page crashes (major)

- How urgent: fix soon.
- Page: http://127.0.0.1:8080/
- What happened: Uncaught ReferenceError: lucide is not defined
- Suggested fix: The Lucide CDN URL loads an ES module, which doesn't create a global lucide variable, causing a ReferenceError. Changing the script source to the UMD build provides the global lucide object required by the page.
- Files: index.html
- Status: suggested, waiting for you

## 3. A form crashes when sent (major)

- How urgent: fix soon.
- Page: http://127.0.0.1:8080/
- What happened: Form 1, sent filled with test data: A script crashed: ReferenceError: tailwind is not defined
- Suggested fix: The Tailwind CDN may not have loaded before the config script runs, causing a ReferenceError for 'tailwind'. The fix safely creates the global object if missing before assigning config, preventing the crash.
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
- Suggested fix: The modal close button only contained an icon, giving it no accessible name for screen readers. Adding an aria-label provides a descriptive name, fixing the accessibility issue.
- Files: index.html
- Status: suggested, waiting for you

## 6. The page has no description for search results (minor)

- How urgent: nice to fix.
- Page: http://127.0.0.1:8080/
- What happened: On 1 page: /
- Suggested fix: The page lacked a meta description, so search engines show no description for the site. Adding a meta name="description" tag after the title provides a concise summary for search results.
- Files: index.html
- Status: suggested, waiting for you

## What to do next

- Fix the 3 serious problems first: open them in Fixes and code and ask Papri for a fix.
- Test again after your next change, so new problems are caught early.

## Ready for more users?

Not yet: serious problems are still open. Fix them before you invite many users.
