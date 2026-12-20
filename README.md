# Divya Mohan Singh — Portfolio

Live site: **https://singhdivyam1999.github.io/portfolio/**

Single-page portfolio for a Java / Spring Boot backend engineer. One self-contained HTML file: no build step, no framework, no npm.

## Structure

    portfolio/index.html                        the entire site (markup, CSS, JS and resume embedded)
    portfolio/assets/divya-mohan-singh.webp     portrait
    portfolio/assets/favicon.png                tab icon
    portfolio/assets/nav-avatar.webp            header avatar
    portfolio/resume/Divya_Mohan_Singh_Resume.pdf   resume opened by the Resume button
    index.html                                  redirects to /portfolio/
    .github/workflows/deploy.yml                downloads the site zip, installs the resume, deploys to GitHub Pages
    .github/resume.b64                          current resume PDF (base64) embedded by the workflow

## Update the resume

Replace `.github/resume.b64` with the base64 of the new one-page PDF (`base64 -w0 resume.pdf > .github/resume.b64`), then push any change to `main` (or edit this README). The workflow re-embeds the PDF and redeploys the site.

## Notes

- The PDF, portrait, tab icon and header avatar are base64-embedded inside `index.html`, so the file works when shared alone.
- Hosting is GitHub Pages, published by the workflow in `.github/workflows/deploy.yml`.
