# Anagraphe Tech

Site for [VidaFrame](https://anagraphetech.com/), an iPhone and iPad app from Anagraphe Tech LLC. Spanish pages live under `/es/`. GitHub Pages publishes `dist/` to that host.

VidaFrame is a full-screen photo frame for iCloud Photos on iPhone and iPad. On iPhone the frame stays portrait, and square photos count as portrait. Turn on Include landscape photos in Settings, under Frame, to show wider photos with a blurred fill. That switch stays off on iPhone until you do. Favorites, albums, and iCloud Shared Albums play on the device. Swipe up from the frame for Apple Home. Photos stay on the iPhone or iPad.

## Run locally

```bash
npm install
npm run dev
```

The dev server listens on [http://127.0.0.1:4327](http://127.0.0.1:4327).

To build the static files and preview that build:

```bash
npm run build
npm run preview
```

`npm run build` writes a static site to `dist/`. `npm run check` runs the site checks.

## Email signup

Both email forms post to Buttondown. The username lives in `BUTTONDOWN_USERNAME` in `site.config.js`. Vite injects the form action from that constant.

Each form sends an `email` field and a hidden `embed` field. Without JavaScript, the browser validates the address and opens Buttondown's confirmation page. With JavaScript, the address is checked first and the result is shown on the page. If Buttondown needs the visitor to continue there (for example a CAPTCHA), the form falls back to the full-page post.

To add another form, copy a `form.waitlist` block. Give the email field, status, and privacy line their own ids, and point `for`, `aria-describedby`, and `aria-errormessage` at those ids. `src/main.js` binds every form with the class `waitlist`.

## Deploy

`.github/workflows/pages.yml` runs `npm run check` and `npm run build`, then deploys `dist/` on pushes to `main`. Pull requests run the same check and build. No environment variables are required.

If the Buttondown username ever changes, update `BUTTONDOWN_USERNAME` and rebuild before the next deploy.

The public URL is `https://anagraphetech.com/`. Canonical and Open Graph tags already use that host. The social image is `public/og.png` (1200×630). `scripts/og.html` is the source for that image. Spanish uses `public/og-es.png` from `scripts/og-es.html`.
