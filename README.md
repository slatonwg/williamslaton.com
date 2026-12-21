# williamslaton.com

Minimal one-page bio for William Slaton. Static HTML and CSS. No build step.

## Local preview

```bash
python3 -m http.server 4173
```

Then open [http://localhost:4173](http://localhost:4173).

## Deploy

This site is ready for Cloudflare Pages or GitHub Pages with the custom domain `williamslaton.com`.

### Cloudflare Pages

1. Connect this repository.
2. Set the build command to empty and the output directory to `/`.
3. Attach the custom domain `williamslaton.com`.

### GitHub Pages

1. Publish the repository root from the default branch.
2. Add a `CNAME` file containing `williamslaton.com` if GitHub Pages is the host.
3. Point DNS for `williamslaton.com` at the Pages host.

LinkedIn and email are the contact links on the site. The email address is not printed in the page text.
