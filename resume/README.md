# Resume

Print-ready resume for Salomon.M, designed to match the monochrome portfolio site.

- `Salomon_M_Resume.pdf` — final A4 PDF
- `resume.html` / `resume.css` — source used to generate the PDF

Live at `https://salomon-m.github.io/resume/Salomon_M_Resume.pdf` and linked from the site header and footer.

## Rebuild

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless=new --disable-gpu --no-pdf-header-footer \
  --print-to-pdf=resume/Salomon_M_Resume.pdf \
  "file://$(pwd)/resume/resume.html"
```
