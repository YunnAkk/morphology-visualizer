# Mathematical Morphology – Interactive Visualiser
An interactive, browser-based educational tool for understanding mathematical morphology in digital image processing.

The visualiser demonstrates how erosion and dilation work by sliding a structuring element (SE) across an image, showing the individual pixel calculations and the resulting output step by step.

**[Try the live visualiser](https://YunnAkk.github.io/morphology-visualizer/morphology.html)**

## Features
- **Binary and grey-scale images**: Supports binary pixel values (0 and 1) and grey-scale intensities (0–255).
- **Interactive image editor**: Draw custom images on adjustable grids ranging from 5×5 to 40×40 pixels.
- **Image presets**: Experiment with squares, rings, noisy images, gradients and blobs.
- **Custom structuring elements**: Define arbitrary shapes from 1×1 to 9×9 with an adjustable origin.
- **Morphological operations**: Explore erosion and dilation in both image modes.
- **Structuring element reflection**: Enable or disable reflection for dilation.
- **Adjustable stride**: Control how the structuring element moves across the image.
- **Step-by-step visualisation**: Inspect individual pixel calculations or use automatic playback with adjustable speed.
- **Magnified window**: Examine the pixels involved in each calculation.
- **Scan path visualisation**: Track the movement of the structuring element.
- **Interactive output grid**: Jump directly to individual calculation steps.
- **Built-in self-checks**: Automatically verify morphological calculations.

## Getting Started
No installation, dependencies or build tools are required.

1. Download [morphology.html](./morphology.html).
2. Open the file in a modern web browser.
3. Start experimenting.

The application runs entirely in the browser and can be used offline.

## How to Use
1. Select binary or grey-scale mode.
2. Draw an input image or select one of the available presets.
3. Configure the structuring element, including its size, shape and origin.
4. Select erosion or dilation.
5. Adjust the stride and reflection settings as needed.
6. Navigate through the calculation step by step or start automatic playback.
7. Observe the covered pixels, calculation details and resulting output image.

## Technologies
- HTML
- CSS
- JavaScript
- SVG

## Repository Structure
- `morphology.html` – Complete interactive visualiser, including HTML, CSS and JavaScript.
- `README.md` – Project documentation.

## Purpose
This project is designed as an educational resource for students, teachers and anyone interested in digital image processing, computer vision and mathematical morphology.

Its goal is to make morphological operations easier to understand through interactive experimentation, transparent calculations and visual feedback.