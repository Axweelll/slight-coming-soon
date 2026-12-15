# Slight Engineering — Coming Soon

A single-page, zero-dependency "coming soon" site with a New Year 2027 theme.

- Live countdown to **10 January 2027** (one fixed moment for every visitor)
- Fireworks you can set off by tapping anywhere, a skyline of "smart" buildings whose windows switch on and off
- **8 hidden Easter eggs** (the footer counter gives riddles — no spoilers here)
- Fully static: no build step, no server, no tracking, fonts are self-hosted
- Responsive, keyboard accessible, respects "reduce motion"

## Files

| Path | What it is |
|------|------------|
| `index.html` | The whole page (HTML + CSS + JS) |
| `assets/` | Logo, icons, social-share image, fonts |
| `CNAME` | Tells GitHub Pages which custom domain to serve |
| `favicon.ico` | Browser-tab icon |

## Change the launch date

Open `index.html`, find the `SETTINGS` block near the top of the `<script>` and edit:

```js
const TARGET = new Date("2027-01-10T00:00:00+02:00").getTime(); // when the lights go on
const START  = new Date("2026-12-01T00:00:00+02:00").getTime(); // 0% on the power meter
```

The `+02:00` is the time zone (Egypt, winter time). When the countdown reaches zero the page switches to an "It's time" message by itself.

## Publishing

Hosted with **GitHub Pages** (Settings → Pages → Deploy from branch → `main` / root).
Every commit to `main` goes live in about a minute.

## Preview locally

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```
