# pdf-extractor

Extract content and metadata from PDF files.

Reads a PDF and writes a JSON object containing its text content and metadata
(filename, size, page count, title, author, etc.) to stdout.

## Usage

```bash
pdf-extractor document.pdf        # Extract from a file
cat document.pdf | pdf-extractor  # Read from stdin
```

## Install

```bash
uv tool install --editable .
```

## License

Copyright (C) 2026 Paul Payne. Licensed under the GNU AGPLv3 — see [LICENSE](LICENSE).
