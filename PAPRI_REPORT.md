# Papri report

App: https://github.com/gapeva/pap-fund-waitinglist
Test #60, 06 December 2026.

## In short

- Health score: 82 out of 100.
- Problems found: 5 (0 must fix now, 2 fix soon, 3 nice to fix).
- Fixed by Papri: 0.
- Still open: 5.

## What Papri changed

Nothing yet. Papri changes your code only after you accept a fix and save it to GitHub.

## Every problem

## 1. A script on the page crashes (major)

- How urgent: fix soon.
- Page: http://127.0.0.1:8080/
- What happened: Uncaught ReferenceError: lucide is not defined
- Suggested fix: The page crashes because the Lucide library is loaded from the package entry point which doesn't expose the global lucide object. Loading the minified UMD build from the dist folder defines lucide, allowing lucide.createIcons() to work.
- Files: index.html
- Status: suggested, waiting for you

## 2. A form crashes when sent (major)

- How urgent: fix soon.
- Page: http://127.0.0.1:8080/
- What happened: Form 1, sent filled with test data: A script crashed: ReferenceError: lucide is not defined
- Suggested fix: The form submission script crashes because it calls lucide.createIcons() even when the Lucide library hasn't loaded, causing a ReferenceError. Wrapping the call in a check ensures the function is only invoked if the library is available, preventing the crash.
- Files: index.html
- Status: being saved

## 3. Some form fields have no label (minor)

- How urgent: nice to fix.
- Page: http://127.0.0.1:8080/
- What happened: On 1 page: /. 8 in all, for example: input fullName; input phone; input email; select cadre; select licenseStatus
- Status: no fix could be suggested

## 4. Some buttons or links have no name (minor)

- How urgent: nice to fix.
- Page: http://127.0.0.1:8080/
- What happened: On 1 page: /. 1 in all, for example: button
- Suggested fix: Two buttons only contained icons or hidden text, giving them no accessible name for screen readers. Added aria-label attributes to the "Connect Sheets" button and the modal close button so they are properly labeled.
- Files: index.html
- Status: suggested, waiting for you

## 5. The page has no description for search results (minor)

- How urgent: nice to fix.
- Page: http://127.0.0.1:8080/
- What happened: On 1 page: /
- Suggested fix: The HTML page lacked a meta description, so search engines show no snippet for the site. Adding a meta name="description" tag after the viewport meta provides a concise summary for search results.
- Files: index.html
- Status: suggested, waiting for you

## What to do next

- Fix the 2 serious problems first: open them in Fixes and code and ask Papri for a fix.
- Test again after your next change, so new problems are caught early.

## Ready for more users?

Not yet: serious problems are still open. Fix them before you invite many users.
