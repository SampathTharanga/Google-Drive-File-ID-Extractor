# Google Drive File ID Extractor

A lightweight, single-file web utility to quickly extract the unique **File ID** from any standard Google Drive sharing or direct URL.

## ✨ Features

- **Instant Extraction:** Parses Google Drive links using Regular Expressions (Regex) to isolate the exact File ID.
- **Broad URL Support:** Works with multiple Google Drive URL formats (e.g., `/file/d/...`, `open?id=...`, `uc?id=...`).
- **One-Click Copy:** Copy the extracted ID directly to your clipboard with visual confirmation.
- **Zero Setup:** Built purely with HTML, Vanilla JavaScript, and Bootstrap 5 (via CDN)—no backend or build tools required.

## 🚀 Usage

1. Download or clone the repository.
2. Open `index.html` in any modern web browser.
3. Paste your Google Drive link into the input field.
4. Click **Extract File ID**.
5. Click **Copy ID** to copy the result to your clipboard.

### Supported Link Examples

- `https://drive.google.com/file/d/1a2B3c4D5e6F7g8H9i0J/view?usp=sharing`
- `https://drive.google.com/open?id=1a2B3c4D5e6F7g8H9i0J`
- `https://drive.google.com/uc?export=download&id=1a2B3c4D5e6F7g8H9i0J`

**Extracted Output:** `1a2B3c4D5e6F7g8H9i0J`

## 🛠️ Technologies Used

- **HTML5**
- **JavaScript (ES6)**
- **Bootstrap 5.3**

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
