# Document to Markdown Converter

Convert **PDF, Word (`.doc` / `.docx`) and PowerPoint (`.ppt` / `.pptx`)** files into
Markdown — all from a single Jupyter notebook.

- Reads every supported file from the `document/` folder.
- Writes the result to `markdown-result/<same-name>.md` (same base filename, `.md` extension).
- Both folders are created automatically if they don't exist.

---

## How it works

| Input format        | Engine used                                            |
| ------------------- | ------------------------------------------------------ |
| `.pdf`              | `pymupdf4llm` (layout-aware), falls back to plain text |
| `.docx`             | `python-docx` — headings, bold/italic, lists, tables   |
| `.pptx`             | `python-pptx` — one section per slide, bullets, tables |
| `.doc` / `.ppt`     | Converted to `.docx`/`.pptx` via LibreOffice, then above |

---

## Project structure

```
pdfToMarkdown/
├── main.ipynb          # the converter (run this)
├── document/           # put your input files here
├── markdown-result/    # converted .md files appear here
└── README.md
```

---

## Setup

### 1. Prerequisites

- **Python 3.8+** — check with `python3 --version`
- **Jupyter** (Notebook, JupyterLab, or VS Code with the Jupyter extension)
- **LibreOffice** — only needed for legacy `.doc` / `.ppt` files
  (modern `.pdf` / `.docx` / `.pptx` are pure Python and need nothing extra)

### 2. Get the project

```bash
git clone <repo-url>        # or just download the folder
cd pdfToMarkdown
```

### 3. (Recommended) Create a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
```

### 4. Install the Python dependencies

The first cell of the notebook installs them automatically:

```python
%pip install -q pymupdf pymupdf4llm python-docx python-pptx
```

Or install manually from the terminal:

```bash
pip install pymupdf pymupdf4llm python-docx python-pptx
```

### 5. Install LibreOffice (only for `.doc` / `.ppt`)

| OS          | Command                                            |
| ----------- | -------------------------------------------------- |
| macOS       | `brew install --cask libreoffice`                  |
| Ubuntu/Debian | `sudo apt install libreoffice`                   |
| Windows     | Download from [libreoffice.org](https://www.libreoffice.org/download/) |

You can skip this if you only convert PDF, `.docx`, and `.pptx` files.

---

## Usage

1. Drop the files you want to convert into the **`document/`** folder.
2. Open **`main.ipynb`** in Jupyter / VS Code.
3. Run the cells from top to bottom (the last cell does the conversion).
4. Find the converted Markdown in **`markdown-result/`** — each file keeps its
   original name with a `.md` extension.

**Example**

```
document/report.pdf        ->  markdown-result/report.md
document/slides.pptx       ->  markdown-result/slides.md
document/notes.docx        ->  markdown-result/notes.md
```

The last cell prints a per-file status, e.g.:

```
✓ report.pdf -> markdown-result/report.md
✓ slides.pptx -> markdown-result/slides.md
✗ broken.doc: LibreOffice (soffice) not found...
```

A failure on one file is reported but does **not** stop the rest of the batch.

---

## Troubleshooting

- **`LibreOffice (soffice) not found`** — install LibreOffice (see step 5), or
  convert your `.doc`/`.ppt` to `.docx`/`.pptx` manually first.
- **`No supported documents found`** — make sure your files are inside the
  `document/` folder and have a supported extension.
- **`ModuleNotFoundError`** — re-run the install cell (step 4), and confirm the
  notebook kernel is using the same environment where you installed the packages.

---

## Supported extensions

`.pdf` · `.doc` · `.docx` · `.ppt` · `.pptx`
