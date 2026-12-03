# Papri report

App: https://github.com/gapeva/pap-fund-waitinglist
Test #53, 03 December 2026.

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
- Suggested fix: The page loads Lucide Icons via an ES module URL, which does not create a global lucide object. The later script calls lucide.createIcons() and crashes. Changing the script source to the UMD build (lucide.umd.js) provides the global lucide variable, fixing the ReferenceError.
- Files: index.html
- Status: being saved

## 2. A form crashes when sent (major)

- How urgent: fix soon.
- Page: http://127.0.0.1:8080/
- What happened: Form 1, sent filled with test data: A script crashed: ReferenceError: lucide is not defined
- Suggested fix: The script calls lucide.createIcons() assuming the Lucide library is always loaded, causing a ReferenceError when it isn’t. Wrapping the call in a check ensures it only runs if the library is present, preventing the crash on form submission.
- Files: index.html
- Status: suggested, waiting for you

## 3. Some form fields have no label (minor)

- How urgent: nice to fix.
- Page: http://127.0.0.1:8080/
- What happened: On 1 page: /. 8 in all, for example: input fullName; input phone; input email; select cadre; select licenseStatus
- Status: no fix could be suggested

## 4. Some buttons or links have no name (minor)

- How urgent: nice to fix.
- Page: http://127.0.0.1:8080/
- What happened: On 1 page: /. 1 in all, for example: button
- Suggested fix: The modal close button only contains an icon, giving it no accessible name. Adding an aria-label provides a text alternative for screen readers, fixing the accessibility issue.
- Files: index.html
- Status: suggested, waiting for you

## 5. The page has no description for search results (minor)

- How urgent: nice to fix.
- Page: http://127.0.0.1:8080/
- What happened: On 1 page: /
- Suggested fix: The page lacked a meta description, so search engines show no snippet. Added a meta name="description" tag after the title to provide a concise description for search results.
- Files: index.html
- Status: suggested, waiting for you

## What to do next

- Fix the 2 serious problems first: open them in Fixes and code and ask Papri for a fix.
- Test again after your next change, so new problems are caught early.

## Ready for more users?

Not yet: serious problems are still open. Fix them before you invite many users.
