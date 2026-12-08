# northwestmethods.com

Static website for Northwest Methods. Deployed automatically by Cloudflare Pages on every push to `main`.

- `index.html`: the whole site (inline CSS, Google Fonts)
- `img/`: photos and project screenshots (WebP)
- `work/`: self-contained project demos (Our Kitchen, Little Board in demo-only mode)
- `robots.txt`, `sitemap.xml`: search engine files

No build step. In Cloudflare Pages, use framework preset "None", build command empty, output directory `/`.
