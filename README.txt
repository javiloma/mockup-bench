Mockup Bench, as a static website

Upload everything in this folder, keeping the folder structure, to any static host:
Netlify, Vercel, Cloudflare Pages, GitHub Pages, S3, or a normal web server.
index.html is the home page. There is no server code and no build step.

It must be served over http(s). Opening index.html straight from disk (file://)
won't load the mockups, because the browser blocks it from reading mockups/manifest.json.
To try it locally: in this folder run   python3 -m http.server   then open http://localhost:8000

Fonts (Google Fonts) and the MP4 encoder (jsDelivr) load from public CDNs.
Favourites and the last-used settings are kept in each visitor's own browser.
