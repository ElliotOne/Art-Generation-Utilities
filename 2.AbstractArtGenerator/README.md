# Abstract Art Generator

A procedural art generator that produces abstract "wave" images by layering sinusoidal waves over a gradient background and adding noise. Implemented in the `AbstractArtGenerator.ipynb` notebook.

## Features
- Gradient background generation.
- Configurable wave layers with randomized amplitude, frequency, phase, and color.
- Noise added for texture.
- Outputs a PNG image such as `abstract_waves.png`.

## Dependencies
- Python 3.x
- Pillow
- NumPy

## How to run
1. Create and activate a virtual environment:
   - python -m venv .venv
   - .venv\\Scripts\\activate
2. Install dependencies:
   - pip install pillow numpy
   - opencv-python is optional for other experiments in the notebook
3. Run the notebook or convert the main function to a script. The notebook saves `abstract_waves.png`.

## Key files
- `AbstractArtGenerator.ipynb` — notebook with the generator function.
- `abstract_waves.png` — sample generated image

## Notes and improvements
- Expose parameters (width, height, waves, layers, seed) via CLI to reproduce or iterate quickly.
- Add ability to export larger, high-resolution images.
- Consider adding more compositing or filtering options (Gaussian blur, color grading).
- If you want to make this a small library, extract the generator into a module and add minimal tests.
