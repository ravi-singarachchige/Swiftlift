# Align the prototype with Portfolio II, plus dark-mode and spacing polish

This PR has two parts:

- **Part A** fixes four places where the prototype contradicted the Portfolio II report.
- **Part B** is visual polish (dark-mode contrast and spacing) made earlier in a separate session.

The prototype runs from the script and styles written into `index.html`. `index.html` does not load `app.js` or `extra.css`, so every change below was made in both places, and the two copies match.

---

## Part A: report consistency fixes

| # | Report says | Prototype did | Change |
|---|---|---|---|
| 1 | Refund "is not on the QR code, so a tap at the gate does not start a refund" (Section 5, Fig. 10) | The **Show ticket** (QR) screen had a "Request a refund for this unused ticket" button, including on a ticket bought a moment earlier | Removed the button from the QR screen. Refunds still start from **Ready to board** and **Ticket history & refunds** |
| 2 | "Passes are not offered for an in-app refund" (H5) | The first sample refund (Fig. 11) was an **Adult monthly pass, $112**. Passes were kept out of the refund list only because their price was stored as $0 | That sample refund is now an **Adult single ticket, $3.75**, bought Nov 23, 2026 (same Submitted / expected dates). Passes now carry a `pass: true` flag, and `refundable()` rejects them directly |
| 3 | The report is dated Nov 24, 2026, and Fig. 15 shows "a pass expiry" | The **General Monthly Pass** was listed as Active and Ready to board, but its expiry date was **Nov 1, 2026**, already in the past | The pass now runs Nov 1 to **Dec 1, 2026**. The notice reads "expires Dec 1" |
| 4 | Payment creates "the ticket that payment created" for the selected tickets | A mixed order (e.g. 1 Youth + 2 Adult) created **one** ticket named after the first fare type ("Youth (6–17) ticket"), priced at the whole order total | Payment now creates **one ticket per fare type**, e.g. "Youth (6–17) ticket · $2.75" and "2 × Adult (18–64) tickets · $7.50". A single-type order looks the same as before. **Show ticket** on Payment complete opens the first new ticket |

Files: `index.html` (inline script), `app.js` (kept identical), `SwiftLift_TA_Walkthrough.md` (refund step 3 now lists "Adult single ticket" instead of "Adult monthly pass").

**Report follow-ups (not in this repo):** the Figure 11 screenshot and the TA walkthrough text show the monthly-pass refund. Retake the Figure 11 screenshot (and Figure 15, if the expiry date is visible in it).

### How it was checked

A headless Node script loaded `app.js` and checked these, all passing:

- The QR screen has no refund action, while an unused single ticket can still be refunded.
- No sample refund is for a pass, passes can't be refunded, and refund step 1 lists no pass.
- The monthly pass expires Dec 1, 2026, and the notice matches.
- A 1 Youth + 2 Adult order creates two tickets with the right titles and prices, a $10.25 total, and the Payment complete screen.
- A single Adult order still creates one "Adult (18–64) ticket" at $3.75.

All four fixes were also checked by hand in the browser.

### Screenshots (before = `main`, the version on GitHub Pages; after = this branch)

**1. No refund action on the QR screen** (unused Adult single ticket → Show ticket)

| Before | After |
|---|---|
| <img src="docs/pr-screenshots/qr-screen-before.png" width="300"> | <img src="docs/pr-screenshots/qr-screen-after.png" width="300"> |

**2. The sample refund is no longer a pass** (Tickets → Ticket history & refunds → Refunds)

| Before | After |
|---|---|
| <img src="docs/pr-screenshots/refunds-before.png" width="300"> | <img src="docs/pr-screenshots/refunds-after.png" width="300"> |

**3. The monthly pass is no longer past its expiry** (Tickets → Ready to board, and Notifications)

| Before | After |
|---|---|
| <img src="docs/pr-screenshots/ready-to-board-before.png" width="300"> | <img src="docs/pr-screenshots/ready-to-board-after.png" width="300"> |
| <img src="docs/pr-screenshots/notifications-before.png" width="300"> | <img src="docs/pr-screenshots/notifications-after.png" width="300"> |

**4. A mixed order creates one ticket per fare type** (buy 1 Youth + 2 Adult, then Tickets)

| Before | After |
|---|---|
| <img src="docs/pr-screenshots/mixed-order-before.png" width="300"> | <img src="docs/pr-screenshots/mixed-order-after.png" width="300"> |

---

## Part B: dark-mode and spacing polish (earlier session)

This part adds CSS rules only, with no logic changes. The same block of 23 rules is in the `<style>` of `index.html` and in `extra.css`.

**Dark-mode contrast** (elements that kept light-mode colours when dark mode was on):
- Outline buttons: dark fill, pink-red text and border (`.pill-btn.outline`)
- Saved card panel on Profile (`.saved-card`)
- Ticket cards in **Ready to board**: light text, pink-red expiry and chevron (`.ticket-mini`)
- Ticket status words and text buttons in pink-red (`.status`, `.text-btn`)
- Muted text (hints, tiny text, history caution, empty states, screen notes, upcoming tracker steps) lightened to `#b7bcc1`
- History filter tabs: dark border, pink-red active tab
- Card and refund-review row borders darkened (`.card`, `.details-row`)

**Spacing and layout:**
- Page titles without a back arrow get 7px left padding
- The map on **Find a route** has 16px/15px padding, no grey band, and rounded corners
- Saved-place chips on Home get top spacing
- 12px gap between a tip or soft card and the link card after it
- 16px gap above the main button after payment choices, refund choices and tips
- History filter tabs get side and bottom margins
- Refund review rows (`.details-row`) laid out as label/value pairs with dividers. Before, they had no layout, so each label ran straight into its value (e.g. "TicketAdult single ticket")
- **Ready to board** ticket cards: chevron centred on the right, tighter text, set font sizes, red price/expiry line

### Screenshots (dark mode is on for all but the last pair)

**Profile: saved card panel** (before, it was a near-white box with unreadable text)

| Before | After |
|---|---|
| <img src="docs/pr-screenshots/dark-profile-before.png" width="300"> | <img src="docs/pr-screenshots/dark-profile-after.png" width="300"> |

**Tickets: Ready to board cards** (before, the text was black on dark grey)

| Before | After |
|---|---|
| <img src="docs/pr-screenshots/dark-tickets-before.png" width="300"> | <img src="docs/pr-screenshots/dark-tickets-after.png" width="300"> |

**Review refund: label/value rows**

| Before | After |
|---|---|
| <img src="docs/pr-screenshots/dark-refund-review-before.png" width="300"> | <img src="docs/pr-screenshots/dark-refund-review-after.png" width="300"> |

**Ticket history: filter tabs, muted text, card borders**

| Before | After |
|---|---|
| <img src="docs/pr-screenshots/dark-history-before.png" width="300"> | <img src="docs/pr-screenshots/dark-history-after.png" width="300"> |

**Find a route: map padding and rounded corners** (light mode)

| Before | After |
|---|---|
| <img src="docs/pr-screenshots/find-route-before.png" width="300"> | <img src="docs/pr-screenshots/find-route-after.png" width="300"> |

Screenshots were taken with headless Edge at a 390px phone width (2× scale). Every pair goes through the same clicks on `main` and on this branch. They are stored in `docs/pr-screenshots/`.

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)
