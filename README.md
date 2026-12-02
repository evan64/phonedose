# phonedose

A single-file, offline-capable drug dose calculator for Chester Vet Clinic, laid out for a phone at the treatment table.

**Phone page:** https://evan64.github.io/phonedose/
**Laptop page:** https://evan64.github.io/phonedose/laptop.html

## What it is

- One big weight entry at the top, sticky while you scroll.
- Drug cards with large mL readouts in two columns on a phone, a full grid on a laptop.
- Light and dark theme that follows your system setting.
- No build step, no dependencies, no backend — everything is in `index.html`.

## Running it

Open `index.html` (phone layout) or `laptop.html` (laptop layout: sidebar + full card grid on one screen) in any modern browser, or visit the live page above. The only network request is for Google Fonts (Red Hat Display / Red Hat Text); the page still works if that is blocked.

## Hosting

Served by GitHub Pages from the `main` branch root.
