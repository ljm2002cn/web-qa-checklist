# Sitecheck

A single-page, browser-only pre-launch HTML checker. Paste HTML to check for:

- Missing or empty page title and meta description
- Missing or multiple H1 headings
- Images without an `alt` attribute
- Empty anchor and area `href` values
- Duplicate non-empty IDs
- Images using `http://` sources, including image `srcset`

Findings are grouped by priority and can be copied as a Markdown checklist. The tool parses the pasted source locally with the browser's `DOMParser`; it does not fetch a website, upload HTML, or call a backend.

Open `index.html` directly, or serve this folder as static files. The page is designed for GitHub Pages.
