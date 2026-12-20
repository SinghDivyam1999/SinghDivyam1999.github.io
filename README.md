# Divya Mohan Singh — Portfolio

Single-page portfolio for a Java / Spring Boot backend engineer.
One self-contained HTML file: no build step, no framework, no npm.

## Structure

    index.html                              the entire site (markup, CSS, JS inline)
    assets/divya-mohan-singh.webp           source portrait (embedded in index.html)
    assets/favicon.png                      64x64 tab icon (embedded in index.html)
    assets/nav-avatar.webp                  96x96 header avatar (embedded in index.html)
    resume/Divya_Mohan_Singh_Resume.pdf     the file the Resume button downloads
    resume/resume-source.html               print source the PDF was generated from
    share/Divya-Mohan-Singh-Portfolio.html  identical copy for sending as an attachment

## Preview locally

Open `index.html` in a browser, or serve the folder:

    python -m http.server 8000

## Deploy on GitHub Pages

1. Push this folder to a repository, keeping `index.html` at the root.
2. Settings -> Pages -> Deploy from a branch -> `main` -> `/ (root)` -> Save.
3. Live at `https://<username>.github.io/<repo>/`, or at the domain root if the
   repository is named `<username>.github.io`.

The resume link is relative (`./resume/...`), so it works at any path.

## Notes

- The PDF, the portrait, the tab icon and the header avatar are base64-embedded
  inside `index.html`, so the file works even when it travels alone. To switch to
  the external files, update the `RESUME_URL` constant, the portrait `<img src>`,
  the `<link rel="icon">` href and the `.brand-mark img` src.
- `share/` is a convenience copy for emailing or attaching the site. It is not
  needed for hosting and can be deleted.
- To update the resume: edit `resume/resume-source.html`, print it to A4 PDF,
  replace `resume/Divya_Mohan_Singh_Resume.pdf`, then re-embed it in `index.html`
  (the base64 string in `const RESUME_B64`).
