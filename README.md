<div align="center">

# Shots

**Store-ready Google Play screenshots from a single TypeScript file.**

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3-06B6D4?logo=tailwindcss&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-green)](LICENSE)

Drop in your app screenshots, edit text and colors, and export 1080 × 1920 PNGs one by one or as a `.zip`.

[Gallery](#gallery) · [Editor](#editor) · [Getting started](#getting-started) · [Usage](#usage) · [Deployment](#deployment)

</div>

## Gallery

Exported by this tool for [OptionXi](https://github.com/optionxi).

### Google Play picks (1–8)

<table>
  <tr>
    <td width="25%"><img src="preview/scenes/01-practice-trading.jpg" alt="practice trading"></td>
    <td width="25%"><img src="preview/scenes/02-market-mood.jpg" alt="market mood"></td>
    <td width="25%"><img src="preview/scenes/03-market-chart.jpg" alt="market chart"></td>
    <td width="25%"><img src="preview/scenes/04-tools.jpg" alt="tools"></td>
  </tr>
  <tr>
    <td width="25%"><img src="preview/scenes/05-live-trades.jpg" alt="live trades"></td>
    <td width="25%"><img src="preview/scenes/06-alerts.jpg" alt="alerts"></td>
    <td width="25%"><img src="preview/scenes/07-ai-stock.jpg" alt="ai stock"></td>
    <td width="25%"><img src="preview/scenes/08-stock-picks.jpg" alt="stock picks"></td>
  </tr>
</table>

<details>
<summary><b>Extra scenes (9–16)</b></summary>

<table>
  <tr>
    <td width="25%"><img src="preview/scenes/09-deploy-algo.jpg" alt="deploy algo"></td>
    <td width="25%"><img src="preview/scenes/10-backtest.jpg" alt="backtest"></td>
    <td width="25%"><img src="preview/scenes/11-screener.jpg" alt="screener"></td>
    <td width="25%"><img src="preview/scenes/12-trading-report.jpg" alt="trading report"></td>
  </tr>
  <tr>
    <td width="25%"><img src="preview/scenes/13-algo-signals.jpg" alt="algo signals"></td>
    <td width="25%"><img src="preview/scenes/14-stock-detail.jpg" alt="stock detail"></td>
    <td width="25%"><img src="preview/scenes/15-know-when-to-wait.jpg" alt="know when to wait"></td>
    <td width="25%"><img src="preview/scenes/16-notifications.jpg" alt="notifications"></td>
  </tr>
</table>

</details>

## Editor

Every scene renders live, side by side, with its own download button.

![Scene editor](preview/screenshot.png)

Hover over any phone and click to try a different screenshot without touching the code. This swap lasts until you reload the page.

![Click to replace a screenshot](preview/replace.png)

## Features

- **Single config file** — every scene is one block in `src/scenes.ts`
- **Live preview** — edit the file, the page updates instantly (dev server)
- **In-browser swap** — click a phone to try another image
- **One-click export** — download a single scene or all of them as a `.zip`
- **Store-ready size** — 1080 × 1920 PNGs, first 8 scenes marked as the Google Play picks
- **Device frames** — `iphone`, `pixel`, or `none`, set globally or per phone
- **Multi-phone layouts** — position, size and tilt each phone freely
- **Callouts** — notification toasts, speech bubbles and big-number stats
- **Flexible backgrounds** — any CSS color or gradient
- **Placeholders** — scenes without an image show a built-in placeholder screen

## Tech stack

- [Next.js](https://nextjs.org/) (App Router) + React + TypeScript
- [Tailwind CSS](https://tailwindcss.com/)
- [html-to-image](https://github.com/bubkoo/html-to-image) for PNG rendering
- [JSZip](https://stuk.github.io/jszip/) for bulk export
- Fonts: Bricolage Grotesque and DM Sans (Google Fonts)

## Getting started

Requires Node.js 20.9 or newer.

```bash
# clone
git clone https://github.com/optionxi/optionxi-shots.git
cd optionxi-shots

# install dependencies
npm install

# start the dev server
npm run dev
```

Open <http://localhost:3000>.

## Usage

1. Put your app screenshots in `public/shots/` (e.g. `public/shots/home.png`).
2. Open `src/scenes.ts` and edit the scenes: headline, subline, colors, phone positions, callouts.
3. Check the live preview in the browser.
4. Click **Download** on a scene, or **Download all (.zip)** in the header.
5. Upload the PNGs to the Google Play Console.

### Anatomy of a scene

```ts
const practice: Scene = {
  file: "01-practice-trading",          // output PNG name
  background: "#6A2BF2",                // any CSS background
  textColor: "#0B0B10",
  headline: "Practice trading,\nrisk-free.",
  subline: "₹3,00,000 virtual cash, daily.",
  phones: [
    { image: "/shots/home.png", x: cx(780), y: 660, width: 780 },
  ],
  callouts: [
    { kind: "toast", title: "Order · BUY 10", body: "Practice only",
      color: "#22A06B", x: 24, y: 1690, rotate: -4 },
  ],
};
```

Then list it in the `SCENES` array at the bottom of the file. The order there is the export order.

### Options reference

| Field | Description |
|---|---|
| `file` | Output file name (without `.png`) |
| `background` | Any CSS background — solid color or gradient |
| `textColor` | Headline and subline color |
| `headline` | Use `\n` for a line break. Keep to 2 lines, ~16 characters each |
| `subline` | Optional supporting text |
| `textAlign` | `"left"` or `"center"` |
| `textTop` | Distance of the text from the top (default `130`) |
| `phones[]` | `image`, `x`, `y`, `width`, `rotate`, `frame` |
| `callouts[]` | `kind` (`toast` / `bubble` / `stat`), `title`, `body`, `x`, `y`, `rotate`, `color` |

Helpers: `cx(width)` returns the x that horizontally centers an element of that width. Global settings `DEFAULT_FRAME` and `APP_NAME` are at the top of `scenes.ts`.

### Removing things

- No subline → delete `subline`
- No callout → delete it from `callouts` (or use `[]`)
- No phone → delete it from `phones`
- No scene → remove it from the `SCENES` list

## Project structure

```
├── .github/workflows/deploy.yml   # build image and deploy over SSH
├── preview/                       # images used in this README
├── public/shots/                  # your raw app screenshots
├── src/
│   ├── app/
│   │   ├── layout.tsx             # fonts and page metadata
│   │   └── page.tsx               # preview grid + PNG/zip export
│   ├── components/
│   │   ├── Phone.tsx              # device frames
│   │   ├── Scene.tsx              # renders one scene
│   │   └── screens.tsx            # built-in placeholder screens
│   └── scenes.ts                  # ← edit this
├── Dockerfile
└── docker-compose.yml
```

## Deployment

### Docker

```bash
docker compose up -d --build
```

Open <http://localhost:3008>.

### GitHub Actions

A push to `master` builds an ARM64 image, pushes it to GHCR, then pulls and runs it on your server over SSH (port `3008`). Add these repository secrets:

| Secret | Value |
|---|---|
| `SERVER_HOST` | Server IP or hostname |
| `SERVER_USER` | SSH user with Docker access |
| `SSH_PRIVATE_KEY` | Private key for that user |

The server must be ARM64 to run the image.

## Google Play notes

- Google Play displays up to **8** phone screenshots, so the first 8 scenes in `SCENES` are the ones to upload. The rest are extras.
- Output size is 1080 × 1920 (9:16), which is accepted for phone screenshots.

## License

[MIT](LICENSE) © 2026 OptionXi