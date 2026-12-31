# baylandblue.com

The Bayland Blue LLC website: plain HTML on GitHub Pages, with no build step. **Pushing to `main` publishes it at once**,
and everything here is public, this file included. Company rules: `app_standards.md` in `bayland_blue_standards`.

## Layout
- `index.html`: the home page, with a card for each app. `style.css` is shared by every page.
- `<app>/index.html` and `<app>/privacy.html`: every app has both. Its pictures are in `<app>/images/`.
- `terms.html`: one terms of service for all apps. Don't write terms for a single app. `christmasmerge/terms.html` only
  forwards old links to it.
- Only where an app needs them: `help.html`, `redue/delete-account.html` (Google Play asks for it), and the pages that links
  from an app open, `redue/join.html` and `glance401k/update.html`.

## Adding an app
1. Copy a recent app's folder, such as `fareslip/`. In the `<head>`: title, description, canonical address, `og:` tags and
   JSON-LD. At the foot: links to its privacy policy and `../terms.html`.
2. Write its `privacy.html` from what the app and its SDKs really do.
3. Add a card to the home page, and the new pages to `sitemap.xml`.
4. Until it's out, say "Coming soon to …" with only the platforms that are planned next.
   Not on Devglance's or Dropflyx's page while Google reviews their sign-in: Google rejects "coming soon" pages, and wants the
   heading to be the app name on its sign-in screen, "Devglance" or "Dropflyx".
   Their home page cards say "In testing" or "In development" instead, with no store badges.

## When an app goes live on a store
- Add the store's button to the app's page, and its badge to the home page's card. The cards show only the stores an app is
  on; prices and "coming soon" are for the app's own page.
- Change "Coming soon" everywhere it stands: the page's text, tag, description and `og:description`.
- The other store, if it's still to come: "On the App Store; coming soon to Android."

## When an app changes
- What it collects or sends: `privacy.html`, with a new effective date, before that version is released.
- New features, prices or error messages: its page and `help.html`.

## Files with a purpose of their own
- `sitemap.xml` lists every page meant to be found. Left out on purpose: pages marked `noindex` (`redue/join.html`,
  `glance401k/update.html`) and the page that forwards (`christmasmerge/terms.html`).
- `app-ads.txt`: who may sell ads in our apps (AdMob, Unity, ironSource and their resellers). A new ad network's lines go here.
- `.well-known/`: which apps may open links to this site, `assetlinks.json` for Android and `apple-app-site-association` for
  Apple. `.nojekyll` makes GitHub Pages serve files as they are, this folder included.
- `devglance/devglance-keys.txt`: an empty form for Devglance's users to fill in. It holds no keys, and never may. The app has the
  same text (`lib/data/keys/keys_file.dart` in its repo), so change both.
