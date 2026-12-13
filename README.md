# OSU Open Times

A small web app that shows Ohio State dining hours at a glance, so you don't have to dig through the dining services site to see whether a place is open.

**Live:** https://osuopentimes.vercel.app

It currently tracks **Traditions at Scott**.

## How it works

- `app/api/scott/route.js` is a Next.js API route that runs a headless Chromium browser (Puppeteer + `@sparticuz/chromium`, which fits within Vercel's serverless limits).
- `app/scrapers.js` opens the OSU dining hours page and pulls the Scott hours out of the page with XPath selectors.
- `app/page.jsx` calls the API route and lists the hours.

The scraper finds a local Chrome or Edge install when one is available (or uses `CHROME_EXECUTABLE_PATH` / `PUPPETEER_EXECUTABLE_PATH`), and otherwise falls back to the bundled serverless Chromium.

## Stack

Next.js 16 · React 19 · Puppeteer · Tailwind CSS · Vercel

## Run locally

```bash
npm install
npm run dev
```

Then open http://localhost:3000.
