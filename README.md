# Calcium Imaging Analysis

MATLAB & R toolkit for calcium imaging analysis. Includes fluorescence trace detrending (Savitzky-Golay + Butterworth), automated astrocytic/non-astrocytic event detection (AUC, amplitude, rise/decay), and negative binomial GLM validation via DHARMa diagnostics.

## Table of contents
- [How to cite](#how-to-cite)
- [Example data](#example-data)
- [Repository structure](#repository-structure)
- [Software requirements](#software-requirements)
- [Image cropping, motion correction, and denoising](#image-cropping-motion-correction-and-denoising)
- [Traces & event detection](#traces--event-detection)
- [Data normalization and astrocytic calcium event classification](#data-normalization-and-astrocytic-calcium-event-classification)
- [Detection of synchronous events](#detection-of-synchronous-events)
- [Negative_binomial.R](#negative_binomialr)
- [License](#license)
- [Contact](#contact)

## How to cite
Please acknowledge these scripts if you use them in your publication. Cite the DOI from Zenodo: (https://doi.org/10.5281/zenodo.19188775)

## Example data
All example files (raw, cropped, motion-corrected, denoised, ROIs, and output tables) are hosted on Zenodo and are **not** included in this GitHub repository because of their size:

👉 https://doi.org/10.5281/zenodo.24594716

Download the files and place them in a local folder (e.g., `example_data/`) before following the pipeline below. The file names used in this README (e.g., `0_raw_data_example_1`, `3_denoised_example_1`) match the file names in the Zenodo record.

Optional: download a file from the command line (replace the file name with the one you need):

```bash
mkdir -p example_data
cd example_data
curl -L -O "https://zenodo.org/records/19188776/files/0_raw_data_example_1.tif"
```

## Repository structure
```
├── Trace_Detrend_v05.m
├── CaEvent_Detector_.m
├── detect_multievents_v2.m
├── Negative_binomial.R
├── example_data/        <- download from Zenodo (not included in this repo)
├── .gitignore
└── README.md
```

## Software requirements
The pipeline combines several tools. Please add the versions you used so others can reproduce your results:

| Tool | Used for | Version |
|------|----------|---------|
| FIJI / ImageJ | Cropping, z-projection, bit-depth conversion, trimming | Java 21.0.7 |
| MATLAB | ezcalcium, AQuA2, Calsee and the scripts in this repo | R2025b |
| ezcalcium | Motion correction | https://github.com/porteralab/EZcalcium/tree/master (v3.0.2) |
| SUPPORT | Denoising | https://github.com/NICALab/SUPPORT |
| AQuA2 | Event detection and overlay movie |https://github.com/yu-lab-vt/AQuA2 |
| Calsee | ROI drawing, traces and event detection | https://github.com/justinlines/Calsee |
| Rstudio | Negative binomial GLM | 2026.01.1+403 |


## Image cropping, motion correction, and denoising

### Cropping
1. Launch FIJI and open your single multi-frame TIFF stack (`0_raw_data_example_1`). The image should be 16-bit, 480 x 480 pixels, 300 frames, acquired at 1 Hz.
2. Crop the image sequence to a square (1:1) region of interest that excludes border artifacts (e.g., those caused by scanner flyback).
3. Choose your destination folder, click "Crop" and close FIJI. Your image is cropped and saved as a TIFF file (`1_cropped_example_1`).

### Motion correction
1. Open MATLAB and type `ezcalcium` in the command window.
2. Select "Motion Correction", choose the recording to process and run motion correction. Our parameters were: rigid motion correction, grid size = 64 x 64, upsampling factor = 50, max shift = 15, initial batch size = 200, bin width = 200. Your image is corrected and saved as a TIF file (`2_motion_correction_example_1`).

### Denoising
1. Open SUPPORT and navigate to and select your file.
2. Select "Custom model" and choose `Zebrafish_voltage.pth`. If a GPU is available, select "GPU" and click "Run".
3. Close SUPPORT. Your image will be saved as a TIF file (`3_denoised_example_1`).
4. Launch FIJI, import your denoised recording and convert it to 16-bit.
5. Trim the first and last 30 frames (30 s at 1 Hz) from the stack to remove edge artefacts introduced during denoising.

## Traces & event detection

### ROI selection
1. Open MATLAB and type `aqua_gui` in the command window.
2. Load your files and adjust AQuA2 parameters as needed. Our parameters are: no correct bleach, median filter radius = 0, Gaussian filter radius = 0, intensity threshold scaling factor = 10, minimum duration = 5, minimum size (pixels) = 200, minimum seed size/active region = 0.01, z-score of seed significance = 3.5, minimum source size = 0.01, sensitivity to detect source = 8.
3. Export the event overlay movie (`4_a_AQuA2_example_1`).

https://github.com/user-attachments/assets/6e300112-070c-4c1e-ac5d-f8aa7eef6dbe

**Recording is sped up to 30 fps.**

4. Launch FIJI and import the AQuA2 overlay movie (`4_a_AQuA2_example_1`).
5. Perform a z-projection (maximum intensity), convert to 16-bit and save as a TIFF (`4_b_AQuA2 z-stack`).

   <img width="470" height="470" alt="AQuA2 z-stack" src="https://github.com/user-attachments/assets/5e7b4130-2ec2-4fb3-bf9b-ec7dc19437db" />

6. In MATLAB, type `calsee` in the command window to launch Calsee.
7. Load your denoised recording (`3_denoised_example_1`) as the "Functional Tiff" and the z-projection (`4_b_AQuA2 z-stack`) as your "Structural Tiff".
8. Manually draw ROIs over astrocyte somata and main processes and save the ROI file (`5_a_ROIs_example_1`).

<img width="1048" height="715" alt="ROIs_example_1" src="https://github.com/user-attachments/assets/edcb3924-ccd7-4a62-b291-f169e62a0854" />

**Note: ROIs 7, 8 and 9 do not have an associated soma, being this the main reason why I removed them for further analysis. Our dataset comes from Fluo-4-AM loaded cells, and due to its lack of specificity, our astrocytic event classification can only rely on ROIs with an associated soma. If this analysis pipeline is used in a model where the calcium indicator is under a cell specific promoter, the elimination step of non-asscoiated somas ROIs should be removed and all regions showing activity should be accounted as ROIs.**

### Event detection
1. In Calsee, load your denoised recording (`3_denoised_example_1`) as the "Functional Tiff" and import the ROIs (`5_a_ROIs_example_1`). Adjust the StDev Threshold and Window Length parameters; we used 2 and 10, respectively.
2. Click "Traces & Event Detection" and save the output. Results are exported as an .xlsx file (`5_b_calsee_output_example_1`).

## Data normalization and astrocytic calcium event classification

### Data normalization and event detection
1. From the Calsee output file (`5_b_calsee_output_example_1`), copy the individual ROI ΔF/F0 data from "Sheet 1" and paste it into a new .xlsx file, formatted so that each column corresponds to one ROI and each row to the fluorescence value at a given frame (`6_to_detrend_example_1`).
2. In MATLAB, run the `Trace_Detrend_v05.m` script. A GUI will prompt you to select the input file and set the filter parameters. Our parameters were: window = 11, Savitzky-Golay order = 3, cutoff frequency = 0.005 Hz, baseline percentile = 20.

<img width="782" height="652" alt="Detrend GUI" src="https://github.com/user-attachments/assets/e8b8169d-07de-410d-bc96-0eac2d6eba0e" />
   
4. The script generates one figure per ROI displaying the original trace, the filtered trace, and the baseline-normalized corrected trace. The baseline-normalized corrected trace (Fcorr, yellow trace) will be saved as an .xlsx (`7_detrended_example_1`). 

<img width="1808" height="1207" alt="Detrended traces" src="https://github.com/user-attachments/assets/5782765a-e18e-4399-a3b5-a84e074258fc" />

#### Trace_Detrend_v05.m
MATLAB script for fluorescence trace correction. Removes trends using Savitzky-Golay smoothing, high-pass Butterworth filtering and local baseline estimation. Outputs per-ROI figures (raw vs. corrected trace) and an .xlsx file with normalized data.

- **Savitzky-Golay window:** the number of neighboring data points incorporated into the polynomial fit for smoothing.
- **High-pass Butterworth filter:** removes slow fluorescence drifts by attenuating fluctuations below the cutoff frequency. The corresponding period (T = 1/f) defines the minimum drift duration that will be removed (i.e., fluctuations slower than this period are treated as drift and corrected, while faster transients corresponding to calcium events are preserved).
- **Baseline percentile:** estimates the local baseline at each time point (i.e., it takes the fluorescence value at a user-defined percentile rank within a surrounding window of frames). A percentile-based estimate is used rather than the mean, because transient calcium events within the window would otherwise inflate the baseline estimate.

**Notes:**
- The script won't work properly if there is more than one sheet per .xlsx input file.
- You can save the images in MATLAB, but the script won't automatically save them for you.

5. Run the `CaEvent_Detector_.m` script. A GUI will prompt you to select the input file and set the detection parameters. Our parameters were: baseline percentile = 20, threshold multiplier = 3, minimum amplitude = 0.05. The “CaEvent_Detector_.m” output file calculates the AUC per ROI (i.e.: the sum of the AUC of each detected event within each ROI) as well as the AUC of all individual events detected. Additional event properties like duration of the event, time to rise (i.e.: time to peak), decay time (i.e.: time it takes from peak back to resting levels), and amplitude are also calculated by the script. The output is a .xlsx file (`8_events_detected_example_1`).

<img width="822" height="732" alt="Detected events GUI" src="https://github.com/user-attachments/assets/63b623b4-f254-4975-9d9a-b381d9a10094" />

#### CaEvent_Detector_.m
MATLAB script for detecting and characterizing calcium events from normalized fluorescence traces. Extracts AUC, amplitude, duration, rise/decay times, classifies astrocytic vs. non-astrocytic events, and generates a binary raster table. Exports to .xlsx (`8_events_detected_example_1`).

- **Threshold multiplier:** defines how many standard deviations above the local baseline a signal must rise to be classified as an event.
- **Output:** an .xlsx table containing the number of detected events per ROI and event metrics including duration, amplitude, and area under the curve (AUC).
- **Duration:** the duration of astrocytic events runs from the frame at which the ΔF/F0 surpasses the chosen threshold multiplier to the frame at which the fluorescence value decreases below it.
- **Amplitude:** the peak ΔF/F0 the event reaches.
- **AUC:** the summation of the amplitude of the event at each frame throughout its duration.

### Astrocyte event classification
1. The `CaEvent_Detector_.m` output calculates the AUC per ROI and the AUC of all individual events detected. Event frequency (events/min) is calculated by dividing the number of detected calcium events by the duration in minutes of the whole recording. Other properties such as duration, amplitude, time to rise and time to decay are also calculated by the script (`8_events_detected_example_1`).

## Detection of synchronous events
1. In the "Raster" sheet from the `CaEvent_Detector_.m` output (`8_events_detected_example_1`), replace the 1 with a 0 for events that are not from astrocytic ROIs, or that do not meet the criteria chosen (`9_astrocytic_raster_data_example_1`). Note: in the case of events were the rise time and decay time were equal, but the event had a longer duration than 10 s, the event was classified as an astrocytic event.
2. In MATLAB, run the `detect_multievents_v2.m` script. This script adds a "Multievent level" column to the input file (`9_astrocytic_raster_data_example_1`), where 0 indicates no synchronous event and 2 indicates two co-active ROIs within the window; i.e., the number is proportional to the number of co-active ROIs. The script also generates a figure displaying the individual event raster for all ROIs alongside the detected synchronous events.

<img width="3192" height="1421" alt="Representative raster" src="https://github.com/user-attachments/assets/0d1424aa-394b-4ab4-9c98-6cb959b2c182" />

## Negative_binomial.R
R tool for count data modeling. Compares Poisson vs. negative binomial GLMs using AIC, validates fit via DHARMa residual diagnostics (simulated vs. observed), and exports pairwise factor comparisons to XLSX. Outputs model summary, AIC table and diagnostic plots.

### How to use
1. To run the code and perform a negative binomial test, your input table must have the format shown below. With this format, you are establishing that ROIs are nested within slices, and every ROI and slice goes under the same treatment. This test does not treat each ROI as an independent variable. Example of the input table needed for this code:

   <img width="297" height="504" alt="image" src="https://github.com/user-attachments/assets/8c33e631-611e-4895-b162-0675ac270223" />

2. Run the script. The following outputs are automatically saved to your working directory: Model Summary, AIC Comparison, DHARMa diagnostics, pairwise comparisons (plot), and pairwise comparisons (table).

### Interpreting the outputs
- **Model Summary** contains:
  - *Estimate:* the effect of each treatment on the log scale, relative to the reference treatment you are comparing against.
  - *Std. Error:* uncertainty around the estimate.
  - *Z value:* the estimate divided by its SE (the test statistic).
  - *P-value:* whether each treatment differs significantly from the reference treatment.
- **AIC (Akaike Information Criterion) comparison:** compares which model fits best (Poisson or negative binomial). Lower AIC = better fit.
- **DHARMa diagnostics:** checks whether the model is a good fit for the data by running simulations. It simulates thousands of datasets from the fitted model and compares them to your real data; if the model fits well, the simulated data should look like the observed data. p > 0.05 = no dispersion problem. p < 0.05 = dispersion problem; the model should not be used.
- **Post-hoc pairwise comparisons** (plot and table).

## Contact
***These scripts have been tested with our data only. Feel free to e-mail me (tomas.casas@achucarro.org) if you have any suggestions or encounter any bugs.***
