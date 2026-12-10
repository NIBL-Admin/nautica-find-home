# Nautica "Help us find your home" pin page

The Homeowners customer pin page. The broker's Homeowners screen sends the customer a short link
(`https://nibl-admin.github.io/nautica-find-home/h/<token>`); the customer drags the map until the pin sits on the home
and presses Proceed. The point is saved in Nautica's Supabase store (edge function `ho-pin`) under the link's token.
No names or addresses are stored by this page.

- Hosted on GitHub Pages, from the `main` branch. Moved from Vercel (`nautica-find-home.vercel.app`) on Richard Ramdwar's
  instruction, voice, 10 Dec 2026 ("Use GitHub").
- `404.html` is an exact copy of `index.html`: GitHub Pages has no rewrites, so the short `/h/<token>` address is answered by it.
  Change both files together.
- Google map: put Nautica's Google Maps **browser** key in `GOOGLE_MAPS_BROWSER_KEY` in both files, and allow
  `https://nibl-admin.github.io/*` for that key in Google Cloud. Without a key the page shows the Esri aerial map.
