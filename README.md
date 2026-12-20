# Divya Mohan Singh — Portfolio

Live site: **https://singhdivyam1999.github.io/portfolio/**

Single-page portfolio for a Java / Spring Boot backend engineer. One self-contained HTML file: no build step, no framework, no npm.

## Structure

    portfolio/index.html                          the whole site (markup, CSS, JS, images and resume embedded)
    portfolio/assets/divya-mohan-singh.webp       portrait
    portfolio/assets/favicon.png                  tab icon
    portfolio/assets/nav-avatar.webp              header avatar
    portfolio/resume/Divya_Mohan_Singh_Resume.pdf the resume opened by the Resume button
    index.html                                    redirects to /portfolio/
    .github/workflows/deploy.yml                  publishes the repo to GitHub Pages on every push to main

## How to update

- **Change the website:** edit `portfolio/index.html` and push to `main` (or edit it on GitHub and commit). GitHub Actions publishes the site in about 1 minute. You do not start it by hand.
- **Change the resume:** replace `portfolio/resume/Divya_Mohan_Singh_Resume.pdf` with the new one-page PDF and push. The workflow embeds the new PDF into the page again and redeploys.

## Notes

- Do not edit the root `index.html`; it only redirects to `/portfolio/`.
- The PDF, portrait, tab icon and header avatar are base64-embedded inside `portfolio/index.html`, so the page also works when shared as one file.
