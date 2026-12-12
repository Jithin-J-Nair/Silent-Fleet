# Silent Fleet

A scroll-driven story of NASA hardware left on the Moon, Mars, and in deep space.

**Abandoned but not Forgotten** · NASA Space Apps Challenge 2026

[![Build](https://img.shields.io/github/actions/workflow/status/Jithin-J-Nair/Silent-Fleet/build.yml?branch=main&label=build)](https://github.com/Jithin-J-Nair/Silent-Fleet/actions/workflows/build.yml)
[![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)](https://vite.dev/)

Silent Fleet is a single-page experience for the [Abandoned but not Forgotten](https://www.spaceappschallenge.org/2026/challenges/nasas-discarded-equipment-storytelling/?tab=details) challenge. Scrolling moves a 3D continuum from the Moon to Mars and deep space. Site markers open dossiers that pair sourced mission context with creative monologues labeled **CREATIVE MONOLOGUE · NOT A RECORDING**.

This is an independent challenge project. It does not establish NASA affiliation, sponsorship, or endorsement. The app shows a persistent `AI-ASSISTED · NASA SPACE APPS 2026` disclosure. Source comments state that code generation was AI-assisted.

The app runs locally. This repository does not include a public deployment, a demo video, audience metrics, or a scientific validation.

## Key features

- Scroll film with authored beats: Arrival, Near Side, Near Pass, Journey, Meridiani, Last Light, Carrier, and Silence (`src/world/film.js`).
- Moon and Mars location atlas. Sites with coordinates can be selected on the globes.
- 22 static mission records in `src/data/artifacts.js`: 8 lunar, 8 Martian, 6 deep-space. Each record has a status (`SILENT`, `ACTIVE`, or `COASTING`), coordinates or a trajectory note, science context, a source link, and a creative monologue.
- Hardware shelf with All, Moon, Mars, and Deep filters (`src/fleet/FleetShelf.jsx`).
- Voyager 1 countdown to one light-day from Earth: 18 November 2026, 10:16:07 UTC (`src/data/voyagerLightDay.js`).
- Silence coda using the NASA Pale Blue Dot Revisited still, with an Earth hotspot that links to the NASA source page.
- Optional sound, off until the visitor turns it on. The control is labeled `SOUND`. The beds are NASA Van Allen Probes EMFISIS chorus and Cassini Saturn radio, crossfaded in the Web Audio API. Dossiers can also be read with the browser's speech synthesis when the browser provides it.
- `prefers-reduced-motion` is honored. Viewports at or below 768px load 2K Moon and Mars maps; wider viewports load 4K.
- A render error boundary in `src/main.jsx` offers a reload screen instead of a blank page.

Mission data is compiled into the client. There is no application backend and no mission-data API.

## Screenshots

These files are in `docs/screenshots/`. Navigation in the current source is Objective, Atlas, Mars, Voyager, and Fleet. There is no video file and no live app URL in this repository.

| Landing | Challenge |
| --- | --- |
| ![Silent Fleet landing page with a 3D Moon and the title Abandoned but not Forgotten](docs/screenshots/silent-fleet-home.png) | ![Challenge section with the Apollo 11 photograph of Buzz Aldrin](docs/screenshots/silent-fleet-objective.png) |

| Moon atlas | Hardware shelf |
| --- | --- |
| ![Moon atlas with the Eagle Descent Stage site selected](docs/screenshots/silent-fleet-atlas.png) | ![Hardware shelf filtered to Mars, with Opportunity Rover selected](docs/screenshots/silent-fleet-archive.png) |

![Voyager 1 dossier with the creative monologue labeled not a recording](docs/screenshots/silent-fleet-voyager-1.png)

## Tech stack

| Piece | Role |
| --- | --- |
| React 19, Vite 8 | UI and build |
| Three.js, React Three Fiber, Drei, postprocessing | Moon, Mars, starfield, Voyager model |
| GSAP, ScrollTrigger, ScrollToPlugin, Lenis | Scroll film and smooth scrolling |
| Framer Motion and Motion | Interface motion |
| oxlint | Lint |
| Fontsource | Syne, Space Grotesk, IBM Plex Mono, Unbounded |
| React Bits (vendored in `src/bits/`) | Interface components. See `src/bits/ATTRIBUTION.txt` |

GSAP is used under its Standard “No Charge” License, which is not an OSI license. See `THIRD_PARTY_LICENSES.md`.

## Quick start

Use Node.js 22. That is the version in [`.github/workflows/build.yml`](.github/workflows/build.yml).

```bash
npm ci
npm run dev
```

Vite serves the app at <http://localhost:3847>. The port is fixed (`strictPort: true` in `vite.config.js`). If 3847 is taken, the dev server exits.

```bash
npm run lint
npm run build
npm run preview
```

`npm run preview` uses the same port. There is no `test` script. `npm run lint` exits successfully and currently prints warnings. `npm run build` completes and prints a Vite warning that some chunks are larger than 500 kB. That warning does not fail the build.

`package.json` sets `"private": true`, so npm will not publish this package.

[`.github/workflows/build.yml`](.github/workflows/build.yml) runs `npm ci`, `npm run lint`, and `npm run build` on pull requests, on pushes to `main`, and on manual dispatch. It does not deploy.

## Configuration

The app reads no environment variables. There is no `.env` file to copy. The only local setting is the dev and preview port, 3847, in `vite.config.js`.

## Project structure

```text
index.html                 Vite HTML shell
src/main.jsx               React root and error boundary
src/App.jsx                Page, navigation, dossiers
src/data/artifacts.js      22 mission records, resource links, attributions
src/data/voyagerLightDay.js
src/world/                 Continuum scene, film acts, coordinates, texture preload
src/fleet/FleetShelf.jsx   Hardware shelf
src/motion/engine.js       GSAP, ScrollTrigger, and Lenis
src/audio/Soundscape.js    Opt-in score
src/bits/                  Vendored React Bits components
public/                    Textures, audio, stills, Voyager model, favicon
docs/screenshots/          README images
```

## Roadmap

No TODO or FIXME comments and no milestone list are in this repository. Nothing below is a commitment.

`THIRD_PARTY_LICENSES.md` already records one contingency: if a submission required an OSI-only stack, GSAP would have to be replaced. That replacement is not in the code.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. Behavior toward other people is covered by [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md). Report vulnerabilities through [SECURITY.md](SECURITY.md), not in a public issue.

## License

Project code is offered under the notice in [LICENSE](LICENSE). That file names the Apache License, Version 2.0, copyright 2026 Silent Fleet contributors (NASA Space Apps Challenge), and links to the full Apache 2.0 text. The file is a short notice. It does not embed the complete license document.

Other materials have their own terms:

| Material | Where to look |
| --- | --- |
| npm dependencies, including GSAP | [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) |
| Moon and Mars maps (Solar System Scope / INOVE, CC BY 4.0) | [public/textures/ATTRIBUTION.txt](public/textures/ATTRIBUTION.txt) |
| NASA audio beds | [public/audio/ATTRIBUTION.txt](public/audio/ATTRIBUTION.txt) |
| Pale Blue Dot and Apollo 11 stills | [public/images/ATTRIBUTION.txt](public/images/ATTRIBUTION.txt) |
| Voyager glTF model (NASA VTAD) | [public/models/ATTRIBUTION.txt](public/models/ATTRIBUTION.txt) |
| Vendored interface components | [src/bits/ATTRIBUTION.txt](src/bits/ATTRIBUTION.txt) |

The texture attribution states that Solar System Scope colors are tuned and that unmapped areas may contain fictional terrain. Those maps are not presented as raw NASA imagery. NASA media in the app is credited per item. NASA does not endorse this project.

The challenge link, NSSDCA, the Catalogue of Manmade Material on the Moon, and the other reference URLs used by the app are listed in `NASA_RESOURCES` inside `src/data/artifacts.js`. Per-mission image and location links live on each record in that file.

## Author

Built by [Jithin J Nair](https://github.com/Jithin-J-Nair).
