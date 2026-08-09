# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

RSVP site for **Baby Boy Nabhan's Shower** (Sunday, August 16, 2026, 1:00–4:00 PM CT, Maggiano's Little Italy, Nashville). The baby's actual name is a surprise until the event — it must never appear in anything guest-visible: page text, URLs, repo name, `.ics` internals, email copy, or the OG image. Two deployable pieces live in one repo but deploy to different places:

- `index.html` — the entire site: markup, styles, and JS in one file, no build step, no dependencies. Deployed via **GitHub Pages**: pushing to `main` of `Pnabhan/baby-nabhan-shower` publishes to **https://pnabhan.github.io/baby-nabhan-shower/** (takes ~1 minute; verify with a curl for the changed content). Pushing works via the GitHub CLI credential helper (`gh` is installed and authenticated as Pnabhan since 2026-07-14; credential lives in Windows Credential Manager).
- `apps-script/Code.gs` — the form backend, project name "Baby Shower RSVP Receiver". It is **not** deployed from this repo: it lives in the Google Apps Script editor attached to the old **Baby_Shower_Tracker_Aug16_UPDATED** Google Sheet (owned by peternabhan1@gmail.com), deployed as a Web App (Execute as Me / access Anyone). Since 2026-07-14 all writes go to **Baby_Shower_Tracker_MASTER** (`MASTER_SPREADSHEET_ID` in Code.gs, via `openById`) — the old sheet is an archive; the script merely lives there. Editing `Code.gs` here does nothing until it's synced into the editor and re-deployed: **Deploy → Manage deployments → ✏️ → Version: New version → Deploy** (this keeps the same `/exec` URL that `index.html` points at — never create a brand-new deployment or the URL changes). The script requires the **Calendar advanced service** (Services + → Google Calendar API, identifier `Calendar`); any change that adds OAuth scopes makes the next run/deploy prompt Peter to re-authorize.

## Development

There is no build, lint, or test tooling. Local preview: `.claude/launch.json` defines the **rsvp-site** server (`python -m http.server 8642`). Form submission uses `fetch(..., { mode: "no-cors" })` to the Apps Script URL, so the browser response is opaque by design.

To test the backend directly: POST url-encoded fields to the `/exec` URL with curl, then GET the `Location` header it 302s to — the body is `{"ok":true}` on success. Any test submission should use a name starting with `TEST` so it's easy to purge; note a "Yes" test with a real email will email that person and send them a calendar invite.

`og-image.png` is the 1200×630 link-preview card referenced by the OG meta tags; it was generated with Python/Pillow (Georgia fonts, cream/navy/gold to match the site). Regenerate it if event details change, and keep title/date/venue text large — messaging apps render it at half size.

## Where things are configured

All event/user-facing content lives in `index.html`:

- `CONFIG` (top of the `<script>` block) — `SCRIPT_URL` (Apps Script Web App URL) and `REGISTRY_URL` (baby registry). If `SCRIPT_URL` is empty the form shows a not-configured error instead of submitting; if `REGISTRY_URL` is empty the registry button hides itself.
- `EVENT` — calendar event fields used to build both the Google Calendar link and the generated `.ics` download. Times are UTC (event is 1:00–4:00 PM CDT = 18:00–21:00 UTC).
- Hero/venue markup — the human-readable date, time, and address strings are duplicated in the HTML; keep them in sync with `EVENT` when changing event details. The RSVP deadline appears twice (the RSVP section and the `og:description` meta) and was moved from July 31 to **August 8, 2026**; change both together, plus the tracker's Key Dates row.

## Data flow

Form → POST (URL-encoded) → Apps Script `doPost` →

1. appends a row to the **RSVP Responses** tab of **Baby_Shower_Tracker_MASTER** (creating it with headers if missing);
2. if attending = "Yes" with an email: adds the guest as an attendee on the guest-facing Google Calendar event (`CALENDAR_EVENT_ID` in Code.gs, on Peter's calendar) with `sendUpdates: "all"` — Google then emails them a **native invitation with Yes/Maybe/No buttons** — and sends a styled confirmation email from "Peter & Odette" with the registry link;
3. emails a notification to `NOTIFY_EMAIL`.

Each step is wrapped so a failure never blocks the sheet append. Age groups are three buckets matching the tracker's columns: **12+ Adult**, **Kids 5–12**, **Under 5**.

Two calendar events exist on Peter's calendar for the same afternoon — the guest-facing one (guest list hidden, clean description) and his private "Baby Shower @ Maggiano's" planning event containing venue-contact/budget notes. Never attach guests to the planning event.

The Guest Tracker tab is intentionally never written to by `doPost` — reconciliation from RSVP Responses into the tracker (phone → col D, RSVP Status → I, Attending → J, Follow-up? → P, Notes → Q) is assisted: flag partial headcounts and name ambiguities rather than guessing. Guests who RSVP but aren't on the list get appended as new rows above the VENDORS / STAFF section. Only `doPost` and the Summary Dashboard depend on the sheet's structure; the dashboard recomputes from cols I–N automatically.

### Editing the tracker reliably

**Peter's data-authority rule: where the Guest Tracker and the raw RSVP form disagree, the sheet wins.** He edits rows directly with knowledge guests don't type correctly (a form said "3 adults, Manal twice"; the truth was 2 adults + daughter Ella, 6). Never silently "correct" the tracker to match a submission — ask, or keep the sheet value and flag it. The same goes for name spellings he supplies verbally: his dictation garbles them ("Alamina" = Alain Mina, "Tammy Jabber" = Kami Jaber, "Michelle" = Michel Khoury), so match against existing sheet rows rather than creating near-duplicates.

Write changes as a temp function run from the Apps Script editor — match rows **by name prefix, never by row number**, since inserts shift everything:

```js
const sh = SpreadsheetApp.openById(MASTER_SPREADSHEET_ID).getSheetByName("Guest Tracker");
const d = sh.getDataRange().getValues();
for (var i = 0; i < d.length; i++) if (String(d[i][1]||"").indexOf("Ruth Rasras") === 0) { /* row i+1 */ }
```

Driving that editor through Chrome has three failure modes, all seen repeatedly:

- **The function dropdown often won't accept a selection** — the label updates but Run still fires `doPost`. Don't fight it. Instead temporarily guard `doPost` and use the Run button as-is, then remove the guard. Guests always POST with an event object, so the live form is unaffected for the ~30s the guard exists:
  ```js
  function doPost(e) {
    if (!e || !e.parameter) { return oneOffThing_(); }   // manual Run only
  ```
- **Ctrl+S frequently doesn't register.** Save with `document.querySelector('[aria-label="Save project to Drive"]').click()`, then poll `document.body.innerText` for `Saving…`/`Unsaved changes` before running anything.
- **`monaco` can be undefined for hours** (`readyState: "interactive"` forever), and the browser window occasionally lands off-screen — elements report negative coordinates, screenshots fail with a `clip.scale` error, and keystrokes go nowhere. A tab reload usually clears it; `resize_window` does not.

Always verify with Drive `read_file_content` on the MASTER file id — it returns every tab as markdown, including the Summary Dashboard's recomputed totals, which is the independent check that a write actually landed.

## Seating plan

There are **two** seating artifacts, and the split is deliberate — never merge them:

| | Audience | Contains |
|---|---|---|
| `seating-plan.html` | Peter and the venue | Headcounts, chairs vs. baby seats, allergies, flex seats, who hasn't replied |
| `seating-chart-guests.html` | Guests, printed and displayed | Names and table numbers only, plus an alphabetical find-your-name index |

Both are standalone HTML in the session scratchpad, each republished to its own artifact URL on change. Table assignments are also mirrored into each tracker row's Notes as `SEATED: Table N`. Peter iterates verbally and in bursts, often mid-turn, and corrects name spellings constantly — his dictation garbles them, so a correction usually applies to **both** artifacts and the tracker. After a spelling change, re-verify the guest chart's index against its table cards; they duplicate every name.

Two counts matter and they differ: **meals** (everyone) and **chairs** (meals minus under-5s in high chairs or carriers). Maggiano's needs both. After any change, re-verify by parsing the file rather than trusting the running total — sum each card's `class="cnt"` values and check against its header, since headers drift silently:

```bash
grep -oE 'class="seats">[0-9]+|class="cnt">[0-9]+' seating-plan.html
```

Renumbering tables is a scripted reorder, not hand edits — cross-references to table numbers live in the allergy notes, the photographer note, the chairs-by-table line, and every "if they say yes" row, and a regex over `Table (\d+)` misses bare numbers like "Table 4 or 7".

### Printed chart

`compose_chart.py` (session scratchpad, needs Pillow) typesets the guest list over a backdrop image and writes a 24×36in print file:

```bash
python compose_chart.py                      # mock backdrop, 150dpi proof
python compose_chart.py backdrop.png         # real backdrop, 300dpi (7200×10800)
python compose_chart.py backdrop.png 0.14 0.20 0.86 0.86   # custom arch box
```

The last four numbers are the text area as fractions of the image (left/top/right/bottom); type auto-scales to fill it, so it adapts to whatever arch the artwork has.

**Why the split between art and type:** the backdrop is AI-generated (Gemini, prompted to match the invitation's balloon-garland/teddy-bear styling with an intentionally empty arch), but the names are real type. Image models render text as pixels and reliably mangle names like Ghnatios, Tomaszewski, Deyholos and Yaacoub — unacceptable on a printed board. Do not suggest generating the finished poster, names included, in one shot.

**Do not commit the guest list to this repo.** It is public, and the chart files and `compose_chart.py` carry ~65 named private individuals. They stay in the scratchpad; that directory is session-temporary, so re-derive from the tracker rather than assuming the files survive.
