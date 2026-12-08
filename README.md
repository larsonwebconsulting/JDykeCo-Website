# J. Dyke & Company website

A responsive, single-page static website built with plain HTML and CSS. It has
no runtime JavaScript, build step, CMS, database, or server-side code. The home
and contact content are combined on one page; the old Disputed Claim Resolution
page is not included.

## Preview locally

Open `index.html` in a browser. For a local web-server preview, run
`python -m http.server 8000` from this folder, then visit
`http://localhost:8000`.

## Maintaining the content

- Edit the page text and contact details in `index.html`.
- Edit layout, colors, and responsive styles in `styles.css`.
- Put any approved local images in `assets/` and reference them from the HTML.
- Preview the page locally, then commit and push changes to the publishing
  branch. Keep the existing live site available until the new domain setup is
  verified.

The site uses `mailto:` and `tel:` links rather than a web form. A form would
need a hosted form provider or server-side service; add one only if enquiries
must be submitted directly through the page.

## Recommended publishing: GitHub Pages

GitHub Pages is a good fit for this small, rarely changing brochure site: the
site is served as static files, requires no server maintenance, and can deploy
changes directly from the GitHub repository.

1. Push this folder to a GitHub repository. A public repository can use GitHub
   Pages on the free plan.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the
   `main` branch and `/ (root)`, and save.
4. Wait for the Pages deployment to finish, then check the generated
   `github.io` address on desktop and mobile.
5. To use `jdykecompany.com`, enter the custom domain in the Pages settings and
   follow GitHub's displayed DNS instructions at the domain provider. Enable
   **Enforce HTTPS** after DNS verification.

There is no build command or dependency installation. GitHub Pages hosting is
free for a public repository; the custom domain registration remains a separate
cost. If the owner later needs to edit page copy without changing HTML, a
Git-backed CMS can be added, but it is unnecessary overhead for the current
small site.
