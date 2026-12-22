# Ayushi Dabaas — Portfolio Website

A responsive, single-page portfolio with a premium dark-charcoal and emerald-green visual identity. It is tailored to an early-career profile across Data Analytics, Business Analysis and aspiring Data Engineering.

## Portfolio sections

- Introduction, career focus and quick navigation
- About and analytical working principles
- Skills and tools, described as current learning and project exposure
- Featured public project with a direct repository link
- Education
- Contact and GitHub profile link

The structure takes inspiration from the section-based presentation of [developerFolio by saadpasta](https://github.com/saadpasta/developerFolio) (summary, skills, projects, education and contact). This portfolio is a separate implementation; it does not copy the template's React source. The reference project currently notes that it is not actively maintained.

## Technology

- HTML5
- CSS3 (responsive layout, reduced-motion support)
- Vanilla JavaScript

This implementation intentionally avoids the older React/Create React App dependency stack and does not require a GitHub personal access token or private environment file to display the portfolio.

## Local preview

Open `index.html` in a browser. No build step or package installation is required.

## Deployment

The GitHub Actions workflow publishes the contents of this folder to GitHub Pages.

**One-time setup required:** in this repository, open **Settings → Pages → Build and deployment → Source**, select **GitHub Actions**, and save. The workflow cannot enable Pages automatically because the connected GitHub integration does not have repository-administration permission. After saving, go to **Actions → Deploy portfolio to GitHub Pages** and run the workflow (or push a change under `portfolio/`).

Expected project Pages address: https://ayushidabaas512-droid.github.io/ayushidabaas512-droid/

## Accuracy and privacy

Skills are described as current learning and project exposure. Only the public Online Bookstore project is featured as a completed public repository. Private application data and database files are not included in this website.
