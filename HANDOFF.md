# HANDOFF — דשבורד פתוח

A transition document. Another person or agent should be able to pick this up with the repo and
keep it running without guessing. No personal data and no secrets in this file.

## What it is

A one-page status dashboard for Ziv's open items, in four states:

| state | meaning |
| --- | --- |
| `needs_you` | blocked on Ziv or Michal — a decision, a document, a measurement |
| `in_motion` | someone is actively working it |
| `waiting` | submitted or requested, waiting on an outside party |
| `done` | closed recently; not kept alive without a new request |

## Architecture

- Static page, no build step. `index.html` holds markup, CSS and JS.
- Auth: Google Identity Services token client, scope `https://www.googleapis.com/auth/spreadsheets.readonly`.
  Same OAuth client as the family finance dashboard (`1021566392525-...apps.googleusercontent.com`),
  whose authorized JavaScript origin is `https://zivkesten.github.io`, so any repo on that host works.
- Data: one private Google Sheet, read through the Sheets API v4 `values` endpoint after sign-in.
  The sheet is private to the family Google account; the page only shows a 403 message if someone
  signs in with a different account.
- Sheet tabs (names must match `TABS` in `index.html`):

| tab | columns |
| --- | --- |
| `פריטים` | id, status, area, title, detail, due (YYYY-MM-DD), next, owner, src |
| `מתוזמן` | when, what, gap (TRUE marks a date listed but not actually scheduled) |
| `פערים` | text — open loops with no tracking at all |
| `מטא` | key, value — `as_of_label`, `as_of`, `note` |

`src` is `verified` (traced to the assistant's own records) or `alder` (came from an unverified
handover by another agent). The page shows a "לא מאומת" chip for the second kind; keep the
distinction, it is the difference between a mirror and an invention.

## Update it

Edit the sheet. Nothing to deploy, no commit. Reload the page (or press רענון).
To change the layout or the wording, edit `index.html` and push.

## Rules the page follows

- "הוכן" and "הוצע" are not "בוצע".
- No invented name, date, price or status. Empty beats guessed.
- Cumulative sums say what they are (invoices awaiting refund, not money owed).
- No children's medical detail, no ID or passport numbers, no access to a work account or calendar.
- Nothing is bought, sent or cancelled from here.

## Moving it elsewhere

`index.html`, `manifest.json` and `icon.svg` are the whole product. Any static host works, as long
as its origin is added to the OAuth client's authorized JavaScript origins. To drop Google sign-in
entirely, host behind a real auth layer (Firebase Auth + allow-list, Cloudflare Access) and fetch
the sheet with a service account instead.
