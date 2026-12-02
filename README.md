# Catherine Polik's academic website

Built on the [Academic Pages](https://github.com/academicpages/academicpages.github.io) Jekyll template and published with GitHub Pages. Every push to the `master` branch rebuilds the site through `.github/workflows/jekyll.yml` (in the repo's **Settings → Pages**, "Source" must be set to **GitHub Actions**).

## Where things live

| To change... | Edit |
| --- | --- |
| Name, sidebar bio, email, Google Scholar, ORCID, GitHub | `_config.yml` (the `author:` section) |
| Top menu | `_data/navigation.yml` |
| About Me | `_pages/about.md` |
| Research / Outreach text and photos | `_pages/research.html`, `_pages/outreach.html`; photos in `images/research/` and `images/outreach/` |
| Publications | one file per paper in `_publications/` |
| Blog posts | one file per post in `_posts/`, named `YYYY-MM-DD-short-title.md` |
| Talks | one file per talk in `_talks/` (`type:` sets the color: `conference`, `management` or `academic`) |
| CV page | `_data/cv.yml`; the PDF is `files/Polik_CV.pdf` |
| Background photo | replace `images/background.jpg` (the effect itself is in `_includes/head/custom.html`) |
| Styles for these pages | `_sass/layout/_site.scss` |

To add a paper or talk, copy an existing file in the folder, rename it, and change the fields. `date` only controls the order on the page; only the year is shown.

## Previewing locally (optional)

```
bundle install
bundle exec jekyll serve
```

The site's JavaScript (dark-mode button, phone menu) is the prebuilt file `assets/js/main.min.js`. If you edit anything in `assets/js/`, rebuild it with `npm install` then `npm run build:js`.

Then open http://localhost:4000.
