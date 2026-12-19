# Vannie — portfolio

Responsive static website implemented in HTML, CSS, and plain JavaScript from the redesigned Figma portfolio. No build tools or server dependencies are required. Open `dist/index.html` locally or serve the `dist` directory with any static web server.

## Editing content

- `dist/index.html`: portfolio content, résumé viewer, and contact section.
- `dist/styles.css`: responsive design, color palette, typography, and dialog styling.
- `dist/main.js`: accessible résumé and project-preview dialogs.
- `dist/assets/`: original Figma image files, local fonts, and a placeholder résumé PDF.

## Replace your résumé

The included `dist/assets/VannieBronosa_Resume.pdf` is the previous **draft placeholder**, not your final résumé. Replace this file with your approved PDF, keeping exactly the same filename. The résumé dialog embeds the actual PDF through the download link's URL, so preview, Open PDF in new tab, and Download PDF always use the same document. If you prefer another filename, edit the `href` and optional `download` attributes on the `resume-download` link in `dist/index.html`.

The preview uses the browser's native PDF viewer; if inline viewing is unsupported (particularly on some mobile browsers), use Open PDF in new tab or Download PDF. Run a local HTTP server or GitHub Pages for the most reliable preview.

Before publishing, verify the approved résumé and remove any contact information you do not want to make public. Add preferred contact details and links when confirmed. Original internal/client identifiers, confidential infrastructure details, and contact addresses are not included.
