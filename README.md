# gacrestani.com

Source for [gacrestani.com](https://gacrestani.com), the personal academic website of Giovanni A. Crestani.

It is a single-page site built with [Hugo](https://gohugo.io) and the [HugoBlox](https://hugoblox.com) Academic CV template, styled with Tailwind CSS, and deployed to GitHub Pages.

## Editing content

| What | Where |
| --- | --- |
| Bio, role, affiliations, education, experience, links | `data/authors/me.yaml` |
| Page sections (research, projects, teaching) | `content/_index.md` |
| Publications | `data/publications.yaml` |
| CV | `cv/main.tex` (LaTeX source; the PDF is built on deploy) |
| Portrait | `assets/media/authors/me.jpg` |
| Link-preview image | `assets/media/sharing.jpg` (1200x630) |
| Theme, site description, analytics | `config/_default/params.yaml` |
| Navigation menu | `config/_default/menus.yaml` |

To add a publication, add an entry at the top of `data/publications.yaml`. A trailing `*` on an author name marks equal contribution.

## Custom templates

`layouts/_partials/` holds the pieces that differ from the stock template:

- `hbx/blocks/section-split/`: section title on the left, Markdown text on the right.
- `hbx/blocks/publications-list/`: renders `data/publications.yaml`.
- `hbx/blocks/github-projects/`: project cards, with details fetched from the GitHub API at build time.
- `hbx/blocks/resume-biography-3/`: modified copy of the template's biography block.
- `hooks/head-end/person-jsonld.html`: schema.org `Person` metadata for search engines.

These override HugoBlox internals, so check the site after upgrading the template.

## Local preview

Hugo does not need to be installed. With podman:

```sh
podman run --rm --userns=keep-id --security-opt label=disable \
  -p 127.0.0.1:1313:1313 -v "$PWD":/project --entrypoint sh \
  ghcr.io/gohugoio/hugo:v0.162.0 -c \
  'npx -y pnpm@10.14.0 install --frozen-lockfile && hugo server --bind 0.0.0.0 --baseURL http://localhost:1313/'
```

Then open <http://localhost:1313>. The Hugo version should match `hugoblox.yaml`.

## CV

The CV is written in LaTeX at `cv/main.tex`. The build workflow compiles it and publishes the result at `/uploads/cv.pdf`; the PDF is not committed.

To build it locally (here in a toolbox named `latex` that has TeX Live):

```sh
toolbox run -c latex latexmk -pdf -cd cv/main.tex
```

For the local site preview to show the CV, copy `cv/main.pdf` to `static/uploads/cv.pdf`. Both files are ignored by git.

## Deployment

Every push to `main` runs `.github/workflows/deploy.yml`, which builds the site and publishes it to GitHub Pages. Pull requests get a build check from `build.yml`.

`build.yml` also compiles the CV, so a LaTeX error in `cv/main.tex` fails the build and blocks the deploy. The two CV steps are an addition to the template's workflow; re-add them if a template upgrade replaces the file.

Template upgrades are manual: run the "Upgrade HugoBlox" workflow from the Actions tab and review the pull request it opens.

## Licence

Site content (text and images) is © Giovanni A. Crestani, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The template code is MIT licensed; see `LICENSE.md`.
