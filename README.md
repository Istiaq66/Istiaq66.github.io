# istiaq66.github.io (root)

Domain-root files only. The IS-TECH site (repo
[ISTECH](https://github.com/Istiaq66/ISTECH)) is on Netlify at
https://istech.netlify.app/.

| File | Why it must be at the root |
|---|---|
| `app-ads.txt` | AdMob only checks `https://istiaq66.github.io/app-ads.txt`. Keep in sync with the copy in ISTECH. |
| `robots.txt` | Crawlers only read it at the domain root. Points to the ISTECH sitemap. |
| `index.html` | Redirects the bare domain to `/ISTECH/`. |
