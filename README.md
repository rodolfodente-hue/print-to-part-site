# Print to Part site

One-page link hub for Print to Part (YouTube, Instagram, TikTok, Threads, Facebook, LinkedIn, the book; icons are Simple Icons paths, CC0). Static HTML, no build step, no cookies or analytics.
Hosted on GitHub Pages from `main`. Source assets come from the private `print-to-part` repo (`06-publish/channel/`, `05-renders/final/PTP-01_final.mp4` frame 0.8 s).
Domain: printtopart.net (Cloudflare Registrar + DNS, records DNS-only: 4 A records to GitHub Pages, www CNAME to rodolfodente-hue.github.io).
Edit `index.html`, commit, push: Pages redeploys in about a minute.

Videos page (`videos.html`, D-131 in the private repo): built by `06-publish/make_videos_page.py` in `print-to-part` from the YouTube list (`09-youtube-api/yt_list.py`, run on the Mac). Public videos only; categories appear once they have one. Posters in `assets/posters/` are frames of our own finals; YouTube's player loads only on click. Rebuilt weekly.

SEO pages (D-137 in the private repo, 2026-12-18): `book/` (the book page) and `gdt/` (symbols chart hub + topic guides) are built by `07-marketing/seo/make_site_pages.py` in `print-to-part`, which also writes `sitemap.xml`, `robots.txt` and the canonical/og/JSON-LD tags of the four older pages; run `07-marketing/seo/check_site.py` after any edit. Figures in `assets/gdt/` are the book's own art (`make_site_figures.py`). `google648bf12495987d45.html` verifies Search Console (keep it).
