# דשבורד פתוח

A one-page dashboard of open items: what needs a decision, what is moving, what is waiting on
someone else, and what closed recently.

- `index.html` — the whole app. No framework, no build step, no backend.
- Data is **not** in this repo and **not** in the page code. The page signs in with Google
  (scope `spreadsheets.readonly`) and reads a private Google Sheet, so the repo can stay public
  and still carry nothing personal.
- `HANDOFF.md` — architecture, how to update the data, how to move it to another host.

Hosted with GitHub Pages.
