# PDF Converter Tool

A free, browser-based PDF conversion toolkit designed to make everyday document conversion simple, accessible, and convenient.

Convert documents, spreadsheets, images, and text into PDF. Export PDF files into common formats, and reduce image and PDF file sizes — directly in your browser.

**Repository:** [github.com/banisah256-alt/pdf-converter](https://github.com/banisah256-alt/pdf-converter)

## ✨ Features

### Document Conversion
- Convert Word (`.docx`) documents to PDF.
- Convert Excel (`.xlsx`) spreadsheets and CSV files to PDF.
- Convert plain text and Markdown files to PDF.
- Convert HTML files to PDF.

### PDF Conversion
- Convert PDF pages into JPG images.
- Convert PDF pages into PNG images.
- Extract PDF text into `.txt` files.
- Export PDF text into Word (`.docx`) documents.

### Image Tools
- Convert supported images between JPG, PNG, and WebP formats.
- Compress supported image files.
- Reduce image dimensions and resolution.

### PDF Optimization
- Reduce PDF file size through image-based compression.
- Adjust image quality and pixel resolution.
- View the resulting file-size reduction.

## 🔒 Privacy-Focused Processing

The application is designed to process files locally in the browser.

- No account registration is required.
- Files are read into browser memory for processing.
- The conversion workflow does not upload documents to an application server.
- Users can download converted results directly to their devices.

## 🛠️ Technology Stack

- **HTML5** — Application structure
- **CSS3** — Responsive interface and styling
- **JavaScript** — Conversion logic and browser interactions
- **PDF.js** — PDF rendering and text extraction
- **PDF-Lib** — PDF document operations
- **JSZip** — ZIP-based file handling

## 🚀 Getting Started

### Option 1: Open Directly

1. Download or clone this repository.
2. Locate `index.html`.
3. Open it in a modern web browser.
4. Start using the available conversion tools.

### Option 2: Clone the Repository

```bash
git clone https://github.com/banisah256-alt/pdf-converter.git
```

Open the project folder and launch `index.html` in your browser.

## 📁 Project Structure

```text
pdf-converter/
│
├── index.html
└── README.md
```

## 🧪 Testing

The project owner has manually tested the conversion workflows and download functionality.

Recommended post-deployment verification:

- Desktop browser compatibility
- Mobile layout and usability
- File upload and download
- Supported document conversions
- PDF image and text exports
- Compression and resizing workflows
- Error handling and large-file behaviour

## 🌐 Deployment

This project is a static web application and can be hosted using GitHub Pages.

1. Open repository **Settings**.
2. Select **Pages**.
3. Choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder.
5. Save the configuration.

Once deployed, the website will be available at:

https://banisah256-alt.github.io/pdf-converter/

## ℹ️ Compatibility Notes

- Scanned PDFs are not supported for OCR-based text extraction.
- PDF-to-Word conversion focuses on text extraction; complex layouts may require manual formatting.
- Some non-Latin scripts have rendering limitations in certain conversion workflows.
- PDF compression converts pages into images, so resulting text may not remain selectable.
- PowerPoint, legacy `.doc` and `.xls`, and OpenDocument formats are not currently supported.
- Very large files may require additional device memory and processing time.

## 🎯 Project Goals

To provide a simple, accessible, and privacy-focused document conversion experience without requiring desktop software installation or account registration.

## 🤝 Contributions

Suggestions, bug reports, and improvements are welcome.

Feel free to open an issue or submit a pull request.

## 📄 License

A project license has not yet been selected. Please check the repository for licensing information before reusing or redistributing this code.

---

**PDF Converter**  
*Simple document conversion. Right in your browser.*

Developed by **banisah256-alt**.
