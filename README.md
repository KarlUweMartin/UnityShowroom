# Unity WebGL projects

The four Unity WebGL builds in this repository can be hosted as static files on
GitHub Pages and embedded individually in another website.

## Deploy

1. Push this repository to GitHub. The deployment workflow runs on pushes to
   `main`; change the branch in `.github/workflows/deploy-pages.yml` if your
   default branch has a different name.
2. In the repository settings, open **Pages** and set the source to **GitHub
   Actions**.
3. After the workflow succeeds, each build is available at: `https://<owner>.github.io/<repository>/<folder>/`


These folder URLs serve their `index.html`; adding `index.html` to the URL also
works. The pages use paths relative to each folder, so the same build assets
work under a GitHub Pages project URL and when loaded in an iframe.
