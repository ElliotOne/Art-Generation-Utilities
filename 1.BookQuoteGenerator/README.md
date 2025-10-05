# Book Quote Generator

Generates stylized quote or book-page images on a textured/aged paper background, with an optional textured highlight behind the text. Originally implemented as a Jupyter notebook (`BookQuoteGenerator.ipynb`).

## Features
- Procedural paper texture creation (soft grain, stains, sepia tones).
- Text wrapping and centered layout.
- Textured, tinted highlight area behind the text to simulate a highlighter/spotlight while preserving paper texture.
- Saves output PNGs (example: `quote_image_textured_highlight.png`).

## Dependencies
- Python 3.x
- Pillow
- OpenCV (cv2)
- NumPy

## How to run
1. Set up a Python virtual environment and activate it:
   - python -m venv .venv
   - .venv\\Scripts\\activate
2. Install dependencies:
   - pip install pillow opencv-python numpy
3. Run the notebook in Jupyter or convert to a script. If running as-is in the notebook, run the cells; the notebook writes `quote_image_textured_highlight.png`.
4. If you extract a script, ensure the font path exists or change the `font_path` argument in the function (the notebook uses `C:/Windows/Fonts/georgia.ttf`).

## Key files
- `BookQuoteGenerator.ipynb` — main notebook with generation code.
- `quote_image_textured_highlight.png` — sample generated image

## Notes and improvements
- Provide a fallback for missing fonts or include a `fonts/` folder.
- Add CLI args: text input, font, font-size, output filename, image size.
- Add unit tests for functions (texture generation, text layout) if extracted to .py modules.
