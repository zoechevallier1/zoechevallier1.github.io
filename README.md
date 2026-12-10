# Zoé Chevallier · Academic website

I’m a postdoctoral researcher at the University of Verona. My research focuses on data discovery and management with knowledge graphs. I work on a query engine for heterogeneous data sources as part of the [DataGEMS project](https://datagems.eu/).

Visit the site in [English](https://zoechevallier1.github.io/) or [French](https://zoechevallier1.github.io/fr/). The site includes my [publications](https://zoechevallier1.github.io/publications/), [CV](https://zoechevallier1.github.io/cv/), and [teaching](https://zoechevallier1.github.io/teaching/).

## Contents

<!--ts-->

- [Zoé Chevallier · Academic website](#zoé-chevallier--academic-website)
  - [Contents](#contents)
  - [Updating the site](#updating-the-site)
  - [Local preview](#local-preview)
  - [Deployment](#deployment)
  - [Theme and license](#theme-and-license)

<!--te-->

## Updating the site

| Content                       | Files                                                                          |
| ----------------------------- | ------------------------------------------------------------------------------ |
| Homepage                      | [English](_pages/about.md) · [French](_pages/about_fr.md)                      |
| Publications                  | [Shared BibTeX bibliography](_bibliography/papers.bib)                         |
| CV                            | [English](_data/cv.yml) · [French](_data/cv_fr.yml) · [PDF](assets/pdf/CV.pdf) |
| Teaching                      | [English](_data/teaching.yml) · [French](_data/teaching_fr.yml)                |
| Contact and academic profiles | [Social links](_data/socials.yml)                                              |

Add new publications manually to `_bibliography/papers.bib`. Both language versions use the same bibliography. Set `selected = {true}` to feature a paper on the homepages and add a `pdf` field to display a direct PDF link. The scheduled [Google Scholar workflow](.github/workflows/update-citations.yml) updates citation counts separately.

## Local preview

With Docker running, start the Jekyll preview from the repository root.

```bash
docker compose up
```

Open [localhost:8080](http://localhost:8080). With Node.js installed, run the formatting check before pushing changes.

```bash
npm install
npx prettier . --check
```

## Deployment

The [Deploy site workflow](.github/workflows/deploy.yml) builds the site with Jekyll and publishes the generated files to the `gh-pages` branch. Pushing site changes to `main` triggers the workflow. It also supports manual runs from the repository’s [Actions tab](https://github.com/zoechevallier1/zoechevallier1.github.io/actions/workflows/deploy.yml).

See the [troubleshooting guide](TROUBLESHOOTING.md) for build and deployment issues.

## Theme and license

The site uses [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) theme. The theme is distributed under the [MIT License](LICENSE).
