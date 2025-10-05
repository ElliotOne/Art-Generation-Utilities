# Art Generation Utilities

This repository combines Python-based creative projects that generate images:

- `1.BookQuoteGenerator` — tools to render book/quote images on vintage paper textures with textured highlights.
- `2.AbstractArtGenerator` — procedural abstract wave art generator.

Both projects were originally created as Jupyter notebooks and produce example PNG images. The code uses Pillow, OpenCV (cv2), and NumPy.

## Why combine them?
Both projects are image-generation / creative-coding experiments that share dependencies and purpose. Combining them into one repo makes maintenance, packaging, and demonstration easier.

## Getting started (Windows / basic)
1. Create a virtual environment and activate it:
   - python -m venv .venv
   - .venv\\Scripts\\activate
2. Install dependencies:
   - pip install pillow opencv-python numpy
3. Open and run the notebooks:
   - Open `1.BookQuoteGenerator/BookQuoteGenerator.ipynb` and `2.AbstractArtGenerator/AbstractArtGenerator.ipynb` in Jupyter or VS Code.
4. Or convert the notebook cells to a script and run:
   - python 1.BookQuoteGenerator/generate_quote.py
   - python 2.AbstractArtGenerator/generate_abstract.py

## Repository layout
- `1.BookQuoteGenerator/`
  - BookQuoteGenerator.ipynb — notebook that generates textured quote images.
  - sample images (e.g., `quote_image_textured_highlight.png`, etc.)
- `2.AbstractArtGenerator/`
  - AbstractArtGenerator.ipynb — notebook that generates abstract wave art.
  - sample images (e.g., `abstract_waves.png`)

## Notes & suggestions
- The notebooks call pip from within the notebook. Prefer installing dependencies in a virtual environment instead.
- The BookQuoteGenerator references a Windows font path; add a README note to change the font path on non-Windows systems or include a fonts/ folder.
- Consider extracting the core functions into Python scripts (for example `generate_quote.py` and `generate_abstract.py`) for easier reuse and CI testing.
