# Morphological Opening and Closing

This repository demonstrates **morphological opening** and **morphological closing** on a noisy binary text image (`MANIKANDAN`) using Python and OpenCV in **Anaconda Jupyter Notebook**.

---

## Tools & Requirements

- **Environment:** Anaconda with dedicated enivornment equiped with **Jupyter Notebook**
- **Language:** Python 3
- **Libraries:**
  - `opencv-python` (`cv2`) — morphological operations and image drawing
  - `numpy` (`np`) — array creation, noise generation, and kernel matrices
  - `matplotlib` (`plt`) — inline grayscale image display

Install the required packages in your Conda environment via **Anaconda Prompt**:

```bash
conda install numpy matplotlib -y
pip install opencv-python
```

---

## Repository Files

- `Opening and Closing.ipynb` — Complete working Jupyter Notebook with code and output visualizations.
- `README.md` — Overview, setup requirements, and procedure.

---

## Concepts Covered

- **Structuring Element (Kernel):** A small matrix (e.g., `5x5`) slid across the image to probe shapes. Keeping the kernel smaller than the letter stroke width removes noise without distorting or merging characters.
- **Morphological Opening (`cv2.MORPH_OPEN`):** **Erosion followed by dilation.** Removes small bright noise specks in the background while preserving the original text size.
- **Morphological Closing (`cv2.MORPH_CLOSE`):** **Dilation followed by erosion.** Fills small dark holes or gaps inside the foreground text while restoring normal stroke thickness.

---

## Procedure

1. **Open the Notebook:** Launch **Jupyter Notebook** from Anaconda Navigator (or Anaconda Prompt) and open `Opening and Closing.ipynb`.
2. **Generate Base Image:** Run the setup cells to create the `600x1100` binary canvas with the white text `MANIKANDAN`.
3. **Run Morphological Opening:** Add white background noise and execute `cv2.morphologyEx(..., cv2.MORPH_OPEN, kernel)` to clean up scattered bright dots.
4. **Run Morphological Closing:** Add black foreground noise and execute `cv2.morphologyEx(..., cv2.MORPH_CLOSE, kernel)` to close dark spots inside the letters.
5. **Inspect Results:** Run all cells (`Cell -> Run All`) to view the before-and-after outputs inline.

---

## Key Observations

- **Kernel size:** A `(5, 5)` kernel cleans fine noise effectively without fusing nearby letters; oversized kernels (such as `(15, 15)`) can cause adjacent letters to merge during closing.
- **Pixel range:** Generating binary noise with `high=2` (instead of `high=3`) before scaling by `255` keeps pixel values strictly within `0`–`255`.
