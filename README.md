# phonedose

A single-file, offline-capable drug dose calculator for Chester Vet Clinic, laid out for a phone at the treatment table.

**Phone page:** https://evan64.github.io/phonedose/
**Laptop page:** https://evan64.github.io/phonedose/laptop.html

## What it is

Three tabs:

**Calculator** — weight-based dose chart.
- One big weight entry at the top, sticky while you scroll.
- Drug cards with large mL readouts: two columns on the phone page, a full grid on the laptop page.
- Light and dark theme that follows your system setting.

**Dispense** — medication amount calculator, for working out how much to send home.
- Enter how much goes in one dose (tablets or mL).
- Add one step for a single course, or several steps for a taper — for example BID for 3 days, SID for 4 days, then EOD for 8 days.
- Shows total doses, the exact amount, and the amount rounded up to whole tablets (or 0.1 mL for liquids).
- Optional pack size turns the total into "about N packs".
- **Reset** clears the screen back to one BID × 14 days step (tap twice to confirm).

**Patients** — saved weights and doses for the day, kept in this browser only.

No build step, no dependencies, no backend — everything is in the two HTML files, which share the same tabs and differ only in layout.

## Running it

Open `index.html` (phone layout) or `laptop.html` (laptop layout: sidebar + full card grid on one screen) in any modern browser, or visit the live page above. The only network request is for Google Fonts (Red Hat Display / Red Hat Text); the page still works if that is blocked.

## Hosting

Served by GitHub Pages from the `main` branch root.
