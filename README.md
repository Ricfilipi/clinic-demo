# Larkmeadow Clinic (Demo)

**Live demo:** https://ricfilipi.github.io/clinic-demo/

A one-page website for a small neighborhood health clinic, written in plain HTML, CSS and JavaScript with no dependencies and no build step.

> **This is a demonstration, not client work.** "Larkmeadow Clinic" is a fictional business with fictional people and a fictional address. Appointment requests are not sent or stored.

![The home section](cover.png)

## Features

- Specialty cards with text search and group filters
- "Request" button on each card that pre-selects the specialty
- Fictional team cards with portraits drawn in inline SVG
- FAQ accordion
- Appointment request form with inline validation, date limits and time slots that follow opening hours
- Confirmation preview with "Edit request" and "Start over"
- No health questions in the form
- Responsive down to 375px, with skip link, labelled fields, keyboard focus styles and reduced-motion support

## Stack

| Piece | Role |
|---|---|
| HTML5 | structure, native `<details>` for the FAQ |
| CSS | responsive grid and visual identity |
| JavaScript | search and filters, time slots, validation, preview |
| Inline SVG | logo, icons and illustrations |

## Project structure

```
index.html      page, styles, script and artwork
cover.png       screenshot used in this README
README.md       this file
LICENSE         MIT license
```

## What a live version would add

- A server or booking service that receives requests and blocks taken time slots
- Email confirmation from reception
- A privacy notice, consent handling and secure storage that meet local data protection law
- The clinic's own address, contact details, team and hours, in the clinic's time zone
- Public holiday closures

## Run it

Open `index.html` in a browser. There is nothing to install.

## License

MIT, © 2026 Ricardo. See [LICENSE](LICENSE).
