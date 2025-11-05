# Coacervate Fluorescence Analysis

This Python script analyzes dual channel fluorescence microscopy images to quantify mean fluorescence intensities from identical coacervate regions across two channels.
It identifies coacervates in the reference image and applies the same regions of interest (masks) to the corresponding paired image to ensure accurate comparison of fluorescence signals.

---

## File Naming Convention

- **Reference channel images (brighter channel):**  
  `1_ref.tif`, `2_ref.tif`, `3_ref.tif`, etc.  
- **Paired (main) channel images:**  
  `1.tif`, `2.tif`, `3.tif`, etc.  

Each numbered pair (`i_ref.tif` and `i.tif`) represents matching reference and main images.

---

## Processing Workflow

1. The script identifies coacervates in the reference image by:
   - Applying a Gaussian blur to reduce noise.  
   - Using Otsu thresholding to separate coacervates from the background.  
   - Removing small artifacts through morphological filtering.  
   - Detecting coacervate boundaries via contour finding.

2. The detected coacervate positions are used to create masks defining regions of interest (ROIs).

3. These same masks are applied to the corresponding paired (main) image to extract mean fluorescence intensity from identical coacervate locations, ensuring accurate signal comparison between the two channels.

4. For each coacervate, the script calculates mean fluorescence intensity values from both the reference and paired images.

---

## Output Files

For each image pair, the following files are generated:

- **ref_particle_data_i.txt** – Mean intensities of coacervates from the reference image (`i_ref.tif`)  
- **main_intensity_data_i.txt** – Mean intensities of the corresponding coacervates from the paired image (`i.tif`)

Additionally, two quick-check plots are produced:
1. Overlay of detected coacervate outlines on the main image.  
2. Per-coacervate intensity mapping visualization.

---

## Running the Code

The code can be run directly on **Google Colab** — no local installation is required.

**Steps:**
1. Open the notebook in Google Colab.  
2. Upload your `.tif` images or mount Google Drive.  
3. Run all cells in sequence.  
4. The output text files and plots will be saved in the working directory.

---



