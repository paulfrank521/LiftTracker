# Lift Log

- The app is the single file `public/index.html`. GitHub Pages serves it at https://paulfrank521.github.io/lifttracker/ (deployed by `.github/workflows/pages.yml` on every push to main that touches `public/`).
- `redirect/index.html` is the tiny page deployed once to Netlify; it only redirects to the Pages URL. Do not change it or redeploy Netlify when the app changes.
- After every change to the app, commit and push to `main` automatically, without asking.
