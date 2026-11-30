# Academic Homepage Implementation Plan

1. Update the approved design to include JCST 2025 and DSA 2023, then commit the specification change.
2. Replace the template identity and sample author fields in `_config.yml` with Yujia Fan's public profile, email, GitHub username, and a replaceable avatar path.
3. Replace `_pages/about.md` with the approved About, News, six Publications, Honors and Awards, and Education content.
4. Reduce `_data/navigation.yml` to the five approved sections.
5. Add a neutral `YF` SVG avatar placeholder and remove the Google Scholar crawler, its workflow, sample citation integration, and template funding metadata.
6. Build the Jekyll site in a container, serve it locally, and inspect desktop and mobile rendering in a browser.
7. Check links, anchors, text, and repository contents for broken references and leftover sample identity.
8. Commit the locally reviewed implementation. GitHub fork creation and publication remain out of scope until the user approves the preview and reauthenticates GitHub CLI.
