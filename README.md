# Leeann Lewis-Waddell | Digital Marketing Portfolio

Personal portfolio website built with [Quarto](https://quarto.org) from the CCIDM portfolio template and hosted on Netlify.

## Update the site

1. Edit the `.qmd` files in RStudio.
2. Run `quarto render` in the Terminal (or click **Render** on the project).
3. Commit and push. Netlify publishes the `_site` folder automatically.

## Structure

- `index.qmd`: Home
- `digital-marketing.qmd` + `projects/`: Digital Marketing Projects
- `marketing-analytics.qmd` + `analytics/`: Marketing Analytics Projects (GA4 report, Revealjs analysis, newsletter study)
- `resume.qmd`: Résumé page; `resume/Resume.Rmd` builds the PDF with the vitae package
- `theme.scss`: Earthtone theme
