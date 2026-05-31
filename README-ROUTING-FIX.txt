EvaulxMC Cloudflare Pages Routing Fix

Upload the contents of this ZIP to Cloudflare Pages Direct Upload.

Important:
- The routing file is named exactly: _redirects
- It must stay in the root of the upload, beside index.html.
- Do not rename it to redirects.txt, _redirect.txt, _redriects, or put it inside assets/.

This version supports both:
- /leaderboards
- /leaderboards.html

The clean version redirects .html URLs to extensionless URLs where possible.
Unknown pages show 404.html.
