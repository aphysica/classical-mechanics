# HTML5 to LaTeX Converter

Personal Python tool (`html2latex.py`) to convert articles written in HTML5 (`.html`) into LaTeX editorial format (`.tex`).

## Option 1: Use in Google Colab (Recommended — No installation required)
Ideal if you don't have Python installed on your computer.

1. Open [Google Colab](https://colab.research.google.com/) and create a new notebook.
2. Paste the entire `html2latex.py` code into a cell and press the **Play** button (▶).
3. Click the **Choose Files** button that appears below and select your `.html` file.
4. Once finished, the `.tex` file will automatically download to your computer.

## Option 2: Use on Your Computer (Windows / Linux / Mac)

### Requirements (first time only)
You need **Python 3** and the `beautifulsoup4` library. If you don't have it yet, open a terminal and run:
```bash
pip install beautifulsoup4
```

### Steps to convert
1. Save the web page you want to convert as **`index.html`**.
2. Place that **`index.html` file in the same folder** where `html2latex.py` is located.
3. Run the script (`python html2latex.py`).
4. The resulting `.tex` file will appear in that same folder.

## Supported HTML Conventions
* **Cover page and metadata:** Automatically extracts title, author, license, ORCID, year, location, country, abstract, and keywords using the identifiers `myTitle`, `myName`, `myLicense`, `myOrcid`, `myYear`, `myLocal`, `myCountry`, `myAbstract`, and `myKeywords`.
* **PDF Bookmarks:** All `<h2>` and `<h3>` tags are automatically indexed in the bookmarks outline, except those that include `class="nop"`.
* **Math:** Preserves LaTeX blocks (`$...$`, `$$...$$`, `\(...\)`, `\[...\]`) intact.

## Licenses

* **Content and article:** Distributed under the [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) license.
* **Tools and scripts (`/tools`):** Source code distributed under the [MIT](../tools/LICENSE) license.

---

*Developed by Alex and Gemini*

*Use script with caution*

*Version: 0.0.1*
