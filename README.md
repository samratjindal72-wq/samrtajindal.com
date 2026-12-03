# Samrat Jindal Author Website

## Files
- `index.html` — main page structure
- `books.json` — master book catalogue
- `style.css` — visual styling
- `script.js` — loads and displays the catalogue
- `README.md` — these instructions

## Update the book catalogue
Edit `books.json`. Each item in the `books` array has:
- `title`
- `subtitle`
- `series`
- `status`
- `description`

To add a book, add another object inside the `books` array, separated from neighbouring objects by commas. To remove a book, remove its complete object. Keep valid JSON syntax (double quotes around keys and text; no trailing comma after the final item).

## Publish on GitHub Pages
1. Download and extract the package.
2. Open the repository used by your GitHub Pages site.
3. Upload the five extracted files into the repository root (not just the ZIP).
4. Commit the changes.
5. Wait for GitHub Pages to publish, then check the live site.

Keep the Google site-verification meta tag in the `<head>` of `index.html`. Do not change your repository or Pages settings unless needed.
