# Calcium Imaging Analysis
MATLAB & R toolkit for calcium imaging analysis. Includes fluorescence trace detrending (Savitzky-Golay + Butterworth), automated astrocytic/non-astrocytic event detection (AUC, amplitude, rise/decay), and negative binomial GLM validation via DHARMa diagnostics.
# How to cite
Please acknowledge these scripts if you use them in your publication. Cite the DOI from Zenodo https://doi.org/10.5281/zenodo.19188776
## Image cropping, motion correction, and denoising
### Cropping
1. Launch FIJI and open your single multi-frame TIFF stack (raw_data_example 1). Image should be 16-bit, 480 x 480 pixels, 300 frames, acquired at 1 Hz.
2. Crop the image sequence to a square (1:1) region of interest that excludes border artifacts (e.g.: those caused by scanner flyback).
3. Choose your destination folder, click "Crop" and close FIJI. Your image is cropped and saved as a TIFF file (cropped_example_1).
### Motion correction 
1. Open MATLAB and type "ezcalcium" in the command window. 
2. Select "Motion Correction", choose the recording to process and run motion correction. Our parameters were: rigid motion correction, grid size = 64 x 64, upsampling factor = 50, max shift = 15, initial batch size = 200, bin width = 200. Your image is corrected and save as a TIF file (motion_correction_example_1).
### Denoising
1. Open SUPPORT and navigate to and select your file. 
2. Select "Custom model" and choose "Zebrafish_voltage.pth". If GPU is available, slect "GPU" and click "Run". 
3. Close SUPPORT. Your image will be saved as a TIF file (denoised_example_1). 
4. Launch FIJI, import your denoised recording and convert it to 16-bit. 
5. Trim the first and last 30 s from the stack to remove edge artefacts introduced during denoising. 






## Traces & Event Detection 
### ROI selection 
1. Open MATLAB and type "aqua_gui" in the command window. 
2. Load your files and adjust AQuA2 parameters as needed. Our parameters are: no correct bleach, median filter radius = 0, Gaussian filter radius = 0, intensity threshold scaling factor = 10, minimum duration = 5, minimum size (pixels) = 200, minimum seed size/active region = 0.01, z-score of seed significance = 3.5, minimum source size = 0.01, sensitivity to detect source = 8. 
3. Export the event overlay movie (AQuA2_example_1).

https://github.com/user-attachments/assets/6e300112-070c-4c1e-ac5d-f8aa7eef6dbe

**Recording is speed up to 30 fps.**

4. Launch FIJI and import the AQuA2 overlay movie. 
5. Perform a z-projection (maximum intensity), convert to 16-bit and save as a TIFF (AQuA2 z-stack).

   <img width="470" height="470" alt="AQuA2 z-stack" src="https://github.com/user-attachments/assets/5e7b4130-2ec2-4fb3-bf9b-ec7dc19437db" />

6. In MATLAB, type "calsee" in the command window to launch Calsee. 
7. Load your denoised recordings (denoised_example_1) as the "Functional Tiff" and the z-projection (AQuA2 z-stack) as your "Structural Tiff". 
8. Manually draw ROIs over astrocyte somata and main processes and save the ROI file (ROIs_example_1).

<img width="1048" height="721" alt="calsee screenshot GUI" src="https://github.com/user-attachments/assets/ad81eca2-15a0-4c86-b140-12c9f701f2fe" />


### Event Detection 
1. In Calsee, load your denoised recording (denoised_example_1) as the "Functional Tiff" and import the ROIs (ROIs_example_1). Adjust the StDev Threshold and Window Length parameters, we used 2 and 10, respectively.
2. Click "Traces & Event Detection" and save the output. Results are exported as an .xlsx file (calsee_output_example_1).

## Data normalization and astrocytic calcium event classification 

### Data normalization and event detection
1. From the Calsee output file (calsee_output_example_1), copy the individual ROI  ΔF/F0 data from “Sheet 1” and paste it into a new .xlsx file, formatted so that each column corresponds to one ROI and each row to the fluorescence value at a given frame (to_detrend_example_1).
2. In MATLAB, run the "Trace_Detrend_v05.m" script. A GUI will prompt you to select the input file and set the filter parameters. Our parameters were: window = 11, order, = 3, cutoff frequency = 0.005 Hz, baseline percentile = 20 (Ca Trace Detrend). The script generates one figure per ROI displaying the original trace, the filtered trace, and the baseline-normalized corrected trace (FCorr; Detrended ROIs).
   
   <img width="1061" height="922" alt="Ca Trace Detrend" src="https://github.com/user-attachments/assets/fd453630-bd79-4967-80d4-72d94bb40d1d" />
   
4. The script generates one figure displaying every ROI with the original trace, the filtered trace, and the baseline-normalized corrected trace (FCorr; Detrended ROIs).

<img width="1808" height="1207" alt="Detrended ROIs" src="https://github.com/user-attachments/assets/2d41de1b-403c-45ab-a5fd-0645699f75e7" />

5. Run the "CaEvent_Detector_.m" script. A GUI will prompt you to select the input file and set the detection parameters (Ca Event Detector). Our parameters were: baseline percentile = 20, threshold multiplier = 3, minimum amplitude = 0.05.

<img width="817" height="727" alt="Ca Event detector" src="https://github.com/user-attachments/assets/542b8b24-f061-4cbf-a695-7d76f68d67aa" />
 

#### Trace_Detrend_v05.m 
MATLAB script for fluorescence trace correction. Removes trends using Savitzky-Golay smoothing, high-pass Butterworth filtering & local baseline estimation. Outputs per-ROI figures (raw vs. corrected trace) and a xlsx file with normalized data. The Savitzky-Golay window defines the number of neighboring data points incorporated into the polynomial fit for smoothing. The high-pass Butterworth filter removes slow fluorescence drifts by attenuating fluctuations below the cutoff frequency. The corresponding period (T = 1/f) defines the minimum drift duration that will be removed (i.e.: fluctuations slower than this period are treated as drift and corrected, while faster transients corresponding to calcium events are preserved). The baseline percentile parameter estimates the local baseline at each time point (i.e.: it takes the fluorescence value at a user-defined percentile rank within a surrounding window of frames). A percentile-based estimate is used rather than the mean, because transient calcium events within the window would otherwise inflate the baseline estimate. Our parameters were: window = 11, order = 3, cutoff frequency = 0.005 Hz, baseline percentile = 20. 
### Notes: 
- Make sure your input table follows the format described previously.
- The script won´t work properly if there´s more than one sheet per .xlsx input file.
- You can save the images in MATLAB, but the script won´t automatically save them for you.

### Astrocyte event classification
1. The "CaEvent_Detector_.m" ouput calculates AUC per ROI and the AUC of all individual events detected. Event frequency (events/min) is calculated by dividing the number of detected calcium events by the duration in minutes of the whole recording. Other properties like the duration, amplitude, time to rise and time to decay are also calculated by the script (events_detected_example_1). 

#### CaEvent_Detector_.m
MATLAB script for detecting and characterizing calcium events from normalized fluorescence traces. Extracts AUC, amplitude, duration, rise/decay times, classifies astrocytic vs. non-astrocytic events, and generates a binary bin raster table. Exports to XLSX. The threshold multiplier defines how many standard deviations above the local baseline a signal must rise to be classified as an event. The script outputs an .xlsx table containing the number of detected events per ROI and event metrics including duration, amplitude, and area under the curve (AUC). The duration of the astrocytic events ranges from the frame at which the ΔF/F0 surpasses the threshold multiplier chosen and ends at the frame the fluorescence value decreases below it. Amplitude of the event is quantified as the peak ΔF/F0 the event reaches, and the AUC is a summation of the amplitude of the event at each frame throughout its duration. 

### Detection of synchronous events
1. In the "Raster" sheet from the CaEvent_Detector_.m" script (events_detected_example_1), substitute a 1 with a 0 in events that are not from astrocytic ROIs, or events that do not meet the criteria chosen (astrocytic_raster_data_example_1). 
2. In MATLAB, run the "detect_multievents_v2.m" script. This script adds a "Multievent level" column to the input file (astrocytic_raster_data_example_1), where 0 indicates no synchronous event, 2 indicates two co-active ROIs within the window, meaning the number is proportional to the number of co-active ROIs. The script also generates a figure displaying the individual event raster for all ROIs alongside the detected synchronous events.

<img width="1898" height="1136" alt="Multievent Detection figure" src="https://github.com/user-attachments/assets/1996e1f4-3d4f-4e01-9e78-58e98c3a9432" />


## Negative_binomial.R
R tool for count data modeling. Compares Poisson vs. negative binomial GLMs using AIC, validates fit via DHARMa residual diagnostics (simulated vs. observed), and exports pairwise factor comparisons to XLSX. Outputs model summary, AIC table & diagnostic plots.
### How to use
1.	In order to run the code and perform a negative binomial test, your input table must have the following format (see below). When using this format, you are establishing the following: ROIs are nested within slices, and every ROI and slice goes under the same treatment. This test does not treat each ROI as an independent variable. Example of the table input needed for this code:

<img width="297" height="504" alt="image" src="https://github.com/user-attachments/assets/8c33e631-611e-4895-b162-0675ac270223" />

2.	Run the script. Output of the code: Model Summary, AIC Comparison, DHARMa diagnostics, pairwise comparisons (plot), and pairwise comparisons (table). These files will be automatically saved to your working directory.

- Model Summary: it contains: 
Estimate value: the effect of each treatment on log relative to the treatment you want to compare you treatment of interest to. 
Std. Error: uncertainty around the estimate.
Z value: estimate divided by SE, the test statistic. 
P-value: whether each treatment differs significantly from the treatment you are comparing to.
- AIC (Akaike Information Criterion) comparison: compares which model fits the best (Poisson Model or Negative Binomial). Lower AIC = better fit.
- DHARMa diagnostics: checks whether the model is a good fit for the data by running simulations. It simulates thousands of datasets from the fitted model and compares them to your real data, if the model fits well then the simulated data should look like the simulated data. p-value > 0.05 = no dispersion problem. If p < 0.05 = dispersion problem, the model can´t be used. 
- Post-hoc Pairwise comparisons (plot and table)

***These scripts have been tested with our data only. Feel free to e-mail me (tomas.casas@achucarro.org) in case you you have any suggestions or encounter any bugs.***
