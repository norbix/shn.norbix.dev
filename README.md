# Software House "NORBIX" - Norbert Jakubczak

Standalone Hugo site for https://shn.norbix.dev/ in the dedicated `norbix/shn.io` repository. Use Hugo 0.145.0 from the repository root.

```sh
hugo server --disableFastRender
hugo --panicOnWarning
hugo --panicOnWarning --minify
```

Preview at http://localhost:1313/. Builds write to public/. CI builds only.

## Editing

- Edit content/_index.md for the introduction and actions. Edit content/services/_index.md for service headings, summaries and details. Icons follow service order in layouts/partials/services.html.
- Copy a case in content/work/ to add another. Set title, description, weight (ascending) and featured (true for homepage). Describe the challenge and Norbert's contribution. Include outcomes only when verified.
- Edit content/about.md and content/contact.md directly. Set params.blogURL in hugo.toml for both blog links.
- Update styles in assets/css/extended/site.css and the diagram in static/stack.svg.

## Before launch

1. Set the approved public email in hugo.toml under [params]. The Contact page replaces the placeholder with a mailto link automatically. Review registeredName, address, nip and regon in the same section and the Google Maps link in content/contact.md.
2. Have Norbert confirm case accuracy, anonymity and permission to disclose. Keep prior experience distinct from company engagements.
3. Choose commercial hosting and configure deployment for its build environment. The production URL is https://shn.norbix.dev/. Publishing and DNS changes each require separate authorization.
4. Check home and case layouts at desktop and phone widths, tab through links and verify the contact details and email destination.
