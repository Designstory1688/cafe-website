# cafe-website

One-page website for Kettle and Crumb, a sample cafe. It is a static site: a single `index.html` with inline CSS and JavaScript, plus Google Fonts loaded from the web. There is no build step.

## Deploy to Vercel

1. Import this repository at https://vercel.com/new.
2. Leave Framework Preset as **Other**, and leave the build command and output directory empty. `vercel.json` already sets them.
3. Select **Deploy**. Every push to `main` redeploys the site.

With the Vercel CLI: `npx vercel --prod`.

## Edit the content

Everything is in `index.html`:

- Menu items and prices: the `MENU` object near the bottom.
- Opening hours: the `HRS` object (hours in 24h time, Singapore time zone, `null` for closed).
- Address, phone and email: the "Come by" section.
- Colors and fonts: the `:root` block at the top of the `<style>`.

The name, menu, hours and contact details are sample content. Replace them before launch.

## Preview locally

Open `index.html` in a browser, or run `npx serve .`.
