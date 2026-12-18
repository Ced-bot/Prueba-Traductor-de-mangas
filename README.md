# Comic Image Translation Experiment

A Python prototype exploring how image text can be detected, translated, and laid out again in illustrated pages. It combines browser automation experiments with a separate image-processing pipeline. It is not a packaged translator or a hosted service.

## What's inside

- Browser automation experiments using Selenium.
- Image splitting, stitching, and drawing routines using Pillow, NumPy, and OpenCV.
- OCR and translation experiments using EasyOCR and translation libraries.

`ProcesarImgV2.py` is a starting point for reading the image-processing flow. The scripts represent different experiments, not a single supported command-line workflow.

## Example and setup status

There is no pinned installation or verified end-to-end setup for the original scripts. For a future demo, use a short illustrated page you created yourself, detect the lettering, and compare the original image with the rendered result. Do not use or redistribute third-party pages unless you have permission.

## Next improvements

Separate image input, OCR, translation, and rendering into testable stages; replace historical browser dependencies with a documented environment; and build the demo around original or explicitly permitted illustrations. This README does not include third-party screenshots or source URLs.
