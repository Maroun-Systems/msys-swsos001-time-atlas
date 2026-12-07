<p align="center">
  <img src="assets/banner.svg" alt="Global Time Atlas — a Maroun Systems open-source tool" width="100%" />
</p>

# Global Time Atlas

<p align="center">
  <a href="#quick-start"><img src="https://img.shields.io/badge/DOCS-QUICK_START-F5C518?style=for-the-badge" alt="Docs" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/LICENSE-MIT-3E9B4F?style=for-the-badge" alt="License: MIT" /></a>
  <a href="https://www.marounsystems.com/#contacto"><img src="https://img.shields.io/badge/CONTACT-EA580C?style=for-the-badge" alt="Contact" /></a>
  <a href="https://www.marounsystems.com"><img src="https://img.shields.io/badge/BUILT_BY-MAROUN_SYSTEMS-A855F7?style=for-the-badge" alt="Built by Maroun Systems" /></a>
</p>

A bilingual (English / Spanish), daylight-saving-aware timezone converter. Enter a date and time, pick where that moment starts, and see it translated into three independent destination views — plus live local time for 10 world cities, a searchable directory of 956 major cities, and all 195 national capitals.

Everything runs in your browser. There are no accounts, no analytics, and no server API — your conversions never leave your device.

## Features

- **Three-way conversion** — one source moment, three independent destination cards, each with local time, long date, UTC offset, and same-date / different-date indicator.
- **DST-aware math** — conversions resolve through the browser's IANA timezone database (`Intl`), including daylight-saving edges and date rollover (e.g. a 1:00 AM UTC moment landing on the next day in Singapore).
- **City-aware pickers** — cities sharing a timezone keep their identity: Barcelona and Madrid both resolve `Europe/Madrid` without collapsing into one entry.
- **Searchable directories** — 956 major cities (500k+ population) and 195 national capitals, filterable by city, country, country code, or IANA zone.
- **Bilingual interface** — full English and Spanish copy, switchable in one click.
- **Shareable links** — every conversion can be copied as a URL that restores the exact state.
- **Local persistence** — your last conversion is remembered on return visits.

## Quick start

Requires Node.js 22+.

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Data catalog

The city catalog (`src/data/cities.json`) is generated from open datasets:

- [world-countries](https://www.npmjs.com/package/world-countries) — countries and capital names
- [country-json](https://www.npmjs.com/package/country-json) — capital fallback data
- [city-timezones](https://www.npmjs.com/package/city-timezones) — city-level IANA zones and population
- [countries-and-timezones](https://www.npmjs.com/package/countries-and-timezones) — country timezone fallback

Regenerate the catalog with:

```bash
npm run catalog
```

## Testing

```bash
npm test              # data regression: capitals, shared zones, DST offsets, rollover
npm run test:browser  # Playwright end-to-end suite (5 tests)
npm run typecheck     # TypeScript, strict mode
```

## Build and deploy

```bash
npm run build
```

The app is exported as a fully static site to `out/`. Any static host can serve it — no server runtime, database, or environment variables are required.

## Embedding

`src/components/atlas-app.tsx` exports `TimeAtlas` alongside the page's default `AtlasApp`. Another React application can render the converter and the city directories inside its own screen:

```tsx
import { TimeAtlas } from "./atlas-app";

<TimeAtlas embedded language="es" storageKey="my-app-time-atlas" />
```

- `embedded` hides the top bar, the hero, the share link and the footer, and ignores the page's URL parameters.
- `language` fixes the interface language (`"en"` or `"es"`); without it the visitor's choice applies.
- `storageKey` names the `localStorage` entry that remembers the last conversion.

Every style sits under the `.atlas` class in `src/components/atlas.css`, so the host page's own styles are not affected.

## Tech stack

- [Next.js 16](https://nextjs.org) (App Router, static export)
- [React 19](https://react.dev) + TypeScript (strict)
- Zero runtime dependencies beyond React and [lucide-react](https://lucide.dev) icons

## Privacy

All conversion logic and data live in your browser. Nothing you type is transmitted anywhere. Preferences are stored in `localStorage` under the `utc-atlas-conversion` key; clearing your browser data removes them. The interface loads its typefaces from Google Fonts; no other third-party requests are made.

## Contributions

Contributions are closed for now: no changes, issues or pull requests are accepted or processed, and issues and pull requests are switched off on this repository. You are free to fork the code under the MIT License. Please report security concerns privately as described in [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE) — free to use, modify, and distribute, including commercially.

---

## More from Maroun Systems

- **[Innovation Hub](https://www.marounsystems.com/hub)** — managed services, the ERP360 apps, tailored solutions and more open-source tools.
- **[marounsystems.com](https://www.marounsystems.com)** — technology services for businesses in Costa Rica and Latin America.

Global Time Atlas is free and open source. Maintained by [Maroun Systems](https://www.marounsystems.com).
