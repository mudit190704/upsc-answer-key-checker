# UPSC OMR Checker (Prototype)

## Run locally
1. Extract this ZIP.
2. Open `index.html` in Chrome/Edge while connected to the internet.
3. Upload the first-page OMR PDF/photo and the Solution PDF.
4. Click **Solution पढ़ें**.
5. On the OMR preview, click the four outer corners of the ANSWERS grid in order:
   top-left, top-right, bottom-right, bottom-left.
6. Click **पहचाने गए उत्तर पहचानें**, then **OMR चेक करें**.

## GitHub Pages
1. Create a GitHub repository.
2. Upload `index.html` and `README.md` to the repository root.
3. Open Settings → Pages.
4. Choose Deploy from a branch → `main` → `/ (root)` → Save.
5. Open the published URL after deployment.

## Important limitations
- This is a prototype, not a certified OMR scanner.
- Current detection assumes the supplied 150-question layout (five groups of 30) and requires manual corner selection.
- Lighting, skew, paper folds, pen pressure, and the exact print layout can affect detection. Review all detected answers before relying on the score.
- PDF text extraction depends on selectable text in the solution PDF. If the PDF is scanned or text extraction fails, enter the answer key manually in the text box.
- Default scoring in this prototype is +2 for correct and -0.25 for incorrect, based on the sample sheet. Confirm the scoring rule for each test.
- PDF.js and OpenCV.js are loaded from public CDNs, so the page needs an internet connection.
