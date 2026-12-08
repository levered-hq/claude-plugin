# Variant screenshots for the dashboard

Run right after the optimization is created and wired, before it goes live (phase 3, step 7). The dashboard is where the user checks that the variants are the right ones before anything is served.

**Two prerequisites first:**

1. **The dev server is running.** Check it still serves; if it stopped, start it again and wait until it does.
2. **The URL of the optimized page.** Reuse it from the prototype phase or `.levered/state.json` (`surface.url`). Work it out from the routes only if neither has it; ask the user only as a last resort.

The CLI captures a **sample first** and stops, so you can check it before the full run:

```bash
levered optimizations screenshot <optimization-id> --url <dev URL of the optimized page> --device desktop --full-page --out-dir node_modules/.cache/levered-screenshots/dashboard
levered optimizations screenshot <optimization-id> --url <dev URL of the optimized page> --device desktop --full-page --out-dir node_modules/.cache/levered-screenshots/dashboard --yes
```

- **Websites: always `--full-page`.** A factor can change the page below the first screen (page length, a section, a form at the end), and a viewport shot shows those variants as identical. The dashboard shows tall screenshots at full width and lets the user scroll through them, so the whole page is the useful picture. Full-page captures are cut to the viewport width (CLI 0.1.26 or later), so a page that overflows sideways gets no blank strip on the right. For an app screen that fits the window, leave `--full-page` out.
- **Look at the sample PNGs before `--yes`:** the variants should differ and match their factors.
- **After the full run, compare the PNGs:** two identical files (same checksum, e.g. `md5 -r` or `sha256sum` on the out-dir) mean a factor didn't render. Fix that before going live; for a website captured without `--full-page`, take them again with it.
- **`--device desktop|mobile`** picks a preset viewport; capture `mobile` too when the page has a distinct mobile layout. Add `--selector '<css selector>'` when content loads late.
- It intercepts the SDK's serve call locally, so nothing reaches Levered's serve endpoint and training is untouched; the app's own exposure logging still fires against the dev server, which is expected. Never screenshot variants by calling the real serve endpoint.
- **Act on the failure it reports:** *"SDK likely not installed / initialized"* or *"not applying the served variant props"* → fix the app's wiring yourself and re-run; *"requested these optimization(s) instead"* → the app is wired to a different optimization: ask the user which to capture; *"dev server does not seem to be running"* → start it and re-run.
- **Website: set the preview URL** so the dashboard's variant preview offers "Open in browser", which opens the page with that variant: `levered optimizations update <id> --preview-url <URL of the optimized page>` (any status; CLI 0.1.26 or later). Use the URL the user's team can open, e.g. the staging or production page, not localhost. The link adds `?levered_variant={served levels}&levered_preview=1`; the web tag and the prototype's `levered_variant` override both read it, so check that one link opens the right variant.
- If capture still can't succeed, say so in a line and let the user decide whether to go live without previews; screenshots can still be taken later. If the CLI lacks the `screenshot` subcommand or its flags, ask the user to update the CLI rather than writing a capture script.
