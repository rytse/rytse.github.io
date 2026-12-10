# rytse.com

Personal site for Ryan Tse — Tech Lead, Autonomy & Onboard Vehicle (MAGE) @ Palantir.

Hand-rolled static site. No build step, no framework, (almost) no JavaScript.
GitHub Pages serves the files directly (`.nojekyll` disables Jekyll processing).

## Structure

```
index.html          Home — mission, team, hiring, writing, about
cv.html             Web CV
publications.html   Publications list
404.html            Not-found page
assets/css/style.css  All styles (one file)
images/             Profile photo, favicons, etc.
files/              PDFs
CNAME               www.rytse.com
.nojekyll           Tell GitHub Pages to serve files as-is
```

## Editing

Everything is plain HTML/CSS — edit the files directly. To preview locally:

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

Push to `master` and GitHub Pages redeploys automatically.
