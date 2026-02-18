# LaTeX Project

This project contains a simple LaTeX document and a script to compile it into a PDF.

## Files

- `main.tex`: A barebone LaTeX document that includes a title and a section.
- `build.sh`: A shell script that compiles the LaTeX document into a PDF.

## Prerequisites

Make sure you have a LaTeX distribution installed on your system. Common distributions include:

- TeX Live
- MiKTeX

## Usage

To generate the PDF from the LaTeX document, run the following command in your terminal:

```bash
./build.sh
```

This will compile `main.tex` and produce `main.pdf` in the same directory. Make sure to give execute permissions to the script if necessary.:

```bash
chmod +x build.sh
```
