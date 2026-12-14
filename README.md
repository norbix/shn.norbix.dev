# Software House "NORBIX" - Norbert Jakubczak

Standalone Hugo site for https://shn.norbix.dev/ in the dedicated `norbix/shn.norbix.dev` repository. Use Hugo 0.145.0 from the repository root.

```sh
hugo server --disableFastRender
hugo --panicOnWarning
hugo --panicOnWarning --minify
```

Preview at http://localhost:1313/. Builds write to public/. Pushing to main deploys to GitHub Pages.

## Editing

- Edit content/_index.md for the introduction and actions. Edit each service in content/services/ using title, weight, description, detail and Markdown body. The section overview is in _index.md. Icons follow service order in layouts/partials/services.html.
- Copy a case in content/work/ to add another. Set title, description, weight (ascending) and featured (true for homepage). Describe the challenge and Norbert's contribution. Include outcomes only when verified.
- Edit content/about.md and content/contact.md directly. Set params.blogURL in hugo.toml for both blog links.
- Update styles in assets/css/extended/site.css and the diagram in static/stack.svg.

## Search and sharing

- Page titles use seoTitle or title plus the brand. Each page needs a unique description. The shared metadata partial generates canonical URLs, social cards from assets/shn.png and homepage LocalBusiness data. Keep the headquarters address and hours in hugo.toml aligned with the Contact page and Google profile.
- The production sitemap is https://shn.norbix.dev/sitemap.xml and robots.txt advertises it. In Google Search Console use the verified norbix.dev domain property or https://shn.norbix.dev/ URL-prefix property. For HTML tag verification set params.googleSiteVerification to the tag content only, publish, and verify. Submit the sitemap in Sitemaps.
- For a clean production check while the preview is running, build to a separate destination. Check that canonical URLs use the production domain.