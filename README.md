# PDF Joiner (Merger)

A command-line Python script to merge multiple PDF files in a directory into a single document. It also supports auto-generating bookmarks based on filenames.

## Features
- **Auto-Merge**: Merges all `.pdf` files in the current directory.
- **Sorting**: Processes files in alphabetical order.
- **Bookmarks (Optional)**: Can add bookmarks to the merged PDF based on the input filenames.
- **Custom Output**: Specify a custom name for the output file.

## Requirements
- Python 3.x
- `PyPDF2`

## Usage
Run the script in the terminal from the folder containing your PDFs.

```bash
# SImple merge (creates joined_files.pdf)
python Marge_pdf.py

# Specify output filename
python Marge_pdf.py -o "MyMergedDoc.pdf"

# Merge and add bookmarks (Chapter names = Filenames)
python Marge_pdf.py -bm
```
