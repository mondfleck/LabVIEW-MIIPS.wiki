<h1> Overview </h1>
This program performs <a href="https://en.wikipedia.org/wiki/Multiphoton_intrapulse_interference_phase_scan"> MIIPS <a/> phase retrieval to achieve transform-limited laser pulses. The program scans the phase of a pulse by doing phase modulation with a sinusoidal reference function while measuring the second harmonic spectrum, iteratively applying corrections and retrievals to converge on the final phase.

## Required data
- Pulse shaper SLM calibrations (two masks): calibrations generated using <a href="https://github.com/mondfleck/SLM-Calibration-2023S">SLM Calibration 2023S<a/>
- Spectrometer data file: second harmonic spectrums, continuously written using [Specsoft](https://www.photonics.com/Products/Spectrometer_software/pr38474). See <a href="#compatibility">compatibility<a/> for format details.
<h2> Required hardware </h2>
<ul>
<li> Spectrometer for appropriate wavelength range (second harmonic) with variable exposure and averaging. A Photon Control SPM 002 was used.
<li> 4f pulse shaper with CRi dual-mask SLM-640.
</ul>

## Deployment
The program folder contains the main program `generate_calibration_lookup_[version].vi` and a folder of necessary subVIs (LabView subroutines). It is recommended to create a shortcut to the main program (**with version information**) in the parent folder for easier access. The shortcut must be made on-device because Windows does not support relative paths in shortcuts. 

<h1> //TODO </h1>

# Operation
This program is used to run the MIIPS procedure on a target laser pulse. The spectrometer (Photon Control SPM 002) should be set to 100ms exposure with 10-15 samples for averaging, depending on the severity of fluctuations. For a typical run of 4-5 iterations, the approximate time is usually around 20 minutes due to these long exposure time, which are needed to reduce amplitude fluctuations in this particular optical setup. 

Using the packaged Specsoft spectrometer software, enable data logging on Excel>"row" mode. Note the logging file path, which should be selected in the "SHG spectrometer file" field. Determine the I/O port of the SLM, and select it in the "SLM COM Port" field. Locate the calibration files generated for both masks using the <a href="https://github.com/mondfleck/SLM-Calibration-2023S">SLM Calibration 2023S</a> program, and select both in the "Master Mask Calibration" and "Slave Mask Calibration" folders. Ensure that the correct mask calibration is selected. 

Set the approximate wavelength range of the laser using the "Wavelength range (nm)" fields. Avoid clipping any part of the laser spectrum, as this field is only necessary to reduce processing for parts of the spectrum that don't have any signal. The "Termination" controls set the termination condition for the program. The program stops when either "Threshold" or "Max iterations" condition is reached. "Threshold" terminates the program when the amplitude (`max - min`) of the phase correction applied in an iteration is below the set threshold. The "Max iterations" condition stops the program once the set number of iterations completes. Typically, setting "Threshold" to `0` and "Max iterations" to `4` or `5` respectively is sufficient. 

The parameters "Alpha (rad)", "Gamma (fs)", and "Delta increment (rad)" refer to the parameters in the sinusoidal reference function which is being scanned through a delta range of `4pi`. "Alpha" should be kept between `pi`-`2pi` (e.g. `6` rad) so that the entire range of phase is scanned. Gamma should be set to a value near the expected temporal FWHM width of the transform-limited pulse (e.g. `59` fs). Gamma values that are too large will lead to better resolved diagonals on the traces but also potentially problematic sidebands, while values that are too small will lead to poorly resolved diagonals that may look more blob-shaped rather than linear. During operation, these diagonals appear on the spectrometer readings as a sharp peak that scans across the spectrum range right-to-left. "Delta increment (rad)" refers to how much the delta is incremented when the reference function is being scanned. A value of `0.1` rad is typical. Smaller increments may lead to more accurate phase retrieval at the cost of longer time.

Use the "Phase folder" field to specify the location to save the retrieved phase file. It will be automatically named `phase_kick_yymmdd-HHMMSS.txt`.

There are a number of indicators for monitoring progress and checking results. The "Current iteration" indicator displays the current iteration number. The "reference function" and "second derivative" displays the reference function and its second derivative as specified using alpha and gamma. The "SLM mask file" and "Raw phase file" indicators display the path of the saved phase files. Only the "Raw phase file" is relevant—the "SLM mask file" is a legacy feature for compatibility with an older version of Shroyon's Mask Apply program. Finally, the SLM indicator flashes when the SLM is in operation. Monitor this indicator, as the SLM is known to occasionally have connection issues which may cause it to stop functioning and for the LED indicator on the SLM to turn red. The STOP button is used to stop the program when the MIIPS process is complete. 

The two graphs are used for checking results after processing. The phase graphs are on the left, with the best approximation for the phase at each iteration graphed. The phase curves should appear to somewhat converge (the differences between each iteration should be decreasing). The MIIPS traces for each iteration can be found on the right. Using the index control just left of the graph, the signature diagonal lines in the MIIPS should visually become straighter. There are also dots (in actuality LabVIEW cursors) which mark the regions in which maximums in the trace are searched for (green dots) and the location of those maximums (white plus-signs). These maximums should also straighten out, although this may not always occur in the fringes due to low signal-to-noise. These cursors help with troubleshooting any issues, since we can ensure that maximums are being found where we expect (and if not, make the necessary changes). 


```mermaid
flowchart TD;
    A(START) -->id1[Load spectra and voltage files];
    id1 --> id2[Run processing];
    id2 --> id3{Errors present?};
    id3 --Yes--> id4[Adjust settings];
    id4 -->id2;
    id3 --No--> id5[Save calibration file]
    id5 --> B(END)
```
- [Load files](#file)
- [Run processing](#process-data)
- Check for errors
    - Use [status indicators](#status-ribbon)
    - Manually check [graphs](#graph-panel) at all wavelengths, especially the [output phase](#extracted-data-bottom-graph)
- Adjust [settings](#options-panel). Note that changes to any settings in the options pane are not reflected until data is reprocessed.
- [Set filename & location](#file) and [save file](#save-calibration-file)

The program also has noise handling capabilities owing to multiple noise reduction and error correction passes done on the data. We trace the execution of the program and offer general instructions below. 

- The spectra and voltage files are read to produce a 2D matrix of transmission/intensity values, which are the values of a function `f(V, lambda)` at the sampled voltages and wavelengths. 
- The voltage-transmission traces for all pixels are globally normalized so all traces span the same range of `[-1, 1]`, which makes processing and reviewing output easier. 
- The voltage range is then truncated so that voltages at which the SLM crystals do not operate predictably (e.g. below 450 counts, or any other range) are not calibrated. 
- The spectrums at all voltages are downsampled (linear interp.) to only wavelengths that correspond to pixels on the SLM. There may be pixels on the SLM which correspond to wavelengths beyond the range of the spectrometer, or pixels which have too little signal-to-noise ratio in their voltage-transmission trace to calibrate (because they are not in the spectrum of the laser). As long as these wavelengths are also beyond the spectrum of the laser, there is no issue, and these pixels will be discarded for now and handled separately later. 
- A rolling average is done over voltage-transmission traces to reduce high-frequency noise. 
- To correct for voltage-dependent amplitude and offset changes in the voltage-transmission traces, we run a "local normalization" process. This ensures that all mins and maxes in the voltage-transmission trace have the same amplitude, otherwise there will be discontinuities in the voltage-phase calibration. This is achieved by finding all zero-crossings in the voltage-transmission trace within the range specified in the settings, and finding an extremum between each zero crossing (and the data endpoints) and classifying it as a min or a max. 
- Then, we extract phase data from the locally normalized voltage-transmission traces. Simply taking the `arccos` will lead to a voltage-phase curve with many cusps and restricted to a range of `[0, pi]`. To extend the range, we use the previous max & min classifications to flip and offset-correct the phase between cusps, so that phase is always increasing w.r.t. voltage. 
- Finally, we have post processing, in which we identify and correct for potential errors. We determine if voltage-transmission traces at certain wavelengths have an inconsistent number of zero-crossings compared to other wavelengths (although this may not necessarily be problematic), or if there any remaining cusps/discontinuities in the phase. If so, indicators on the front panel will turn red, and if the "Extrapolate" option is enabled (use this option as a last resort), the phase-voltage calibrations with issues will be extrapolated using traces at neighbouring wavelengths. The calibrations for pixels with wavelengths beyond the range of the spectrometer will also be "filled in" using the nearest pixel that could be calibrated.

# Interface
![Front panel](/assets/88857710/a193d2ae-1c7a-4882-a7fc-a8b94afc2b81)
## Run panel 


<span style="display:inline-block;"> 
<img src="/assets/88857710/35e8c1c6-c9f0-4020-8d37-71dc91634974" width="30%"></img> 
<img src="/assets/88857710/257fbd54-1355-45d1-87c5-e43b52229729" width="30%"></img> 
<img src="/assets/88857710/0ab9504f-a775-4389-a0ab-12b65c3308ee" width="30%"></img>
</span>


### Process data

- Process: Process data. Press after options are set in the options panel. May be pressed again to rerun after processing is finished.
- Quit: Quit the program when execution is finished and output is as desired.
- Task indicator (bottom): Indicates current task running.
### Save calibration file
- Save toggle: The program can save the calibrated voltage-phase curves for each SLM pixel into a file. Toggle to write output to file. It is recommended to check that there are no errors in the voltage-phase graphs (discontinuities, sudden jumps) before enabling save.
- Saved indicator: Lights up when calibration file is finished saving.

## Options panel
### File
![file](/assets/88857710/11b74354-9b91-4417-b49b-b6a25e2f7d46)

See [Compatibility](#compatibility) for file format requirements and specifications. 
- Import
  - Spectra folder: Select folder containing collected spectrum data.
  - Voltage file: Select file containing voltage data.
- Export
  - Calibration folder: Select folder to save calibration output.
  - Filename: Calibration output filename. It is recommended to specify which mask is being calibrated. If the field is left blank, the file is saved as the default filename `calibration_yymmdd-HHMMSS.txt`.

### Pixel
![pixel](/assets/88857710/5c797b22-3b28-4d3d-b337-0746d7db6e2f)
- Calibration: Pixel-wavelength calibration information. Input the two sampled pixel numbers and corresponding wavelengths.
- SLM Info: Number of pixels in the SLM.

### Bounds
![bounds](/assets/88857710/7ab2c37a-94f2-433b-9c5f-fa6186ca7d52)
- Voltage: Min and max voltages. Use to restrict the voltage range which is calibrated. Ensure that the transmission curve within the voltage range is as expected. If the specified range is greater than the range in the collected data, the program will use as much data as is available.
This setting is usually only necessary when the starting voltage in the collected data falls below 450 counts.
- Wavelength: Min and max wavelength. Use to specify endpoints of the wavelength range to calibrate. Choose values so that most voltage-transmission curves in the wavelength range (as indicated in the info bar) have enough signal-to-noise ratio to retrieve phase without errors. It isn't necessary for the wavelength values to match the wavelengths actually sampled, the nearest sampled wavelength will be chosen automatically. 
Wavelengths outside the specified range are not processed for phase calibration. Instead, the phase-voltage calibration from the nearest endpoint will be used as a good approximation. Ensure especially that the phase calibration at the endpoints of the wavelength range are as expected. 

### Processing
![processing](/assets/88857710/8833e9e8-12c1-450d-8f66-3aa11246970b)
- Denoising: A rolling average is performed on the data to reduce noise. The default value of 11 was found to be a good balance of noise reduction and fidelity for the datasets used. If necessary, specify the window size (number of points) here. Note that a larger window size is not always helpful, as it reduces the peak size and narrows the usable voltage range.
- Zeroes: The program finds zero crossings in the voltage-transmission graph as part of the normalizing/baseline correction process. A maximum or minimum is found between between every two zero crossings **and the voltage endpoints**. Set values to restrict the range in which these zeroes are looked for. This is necessary so that all extrema found are real extremums which would be found in the `cos(arctan(x))` graph.
- Error correction: In case of errors in retrieving the calibration for wavelengths in the middle of the spectrum that can't be easily resolved, toggle and reprocess to enable error correction via extrapolation. The calibration data for those problematic wavelengths will be extrapolated using the nearest error-free wavelengths. Note that errors will still be displayed in the status ribbon and error panel when this option is on, but the output phase will be corrected.

## Info bar
![info bar](/assets/88857710/9911ed6c-277a-43d0-a897-b79d4d841901)
- Calibrated range: Displays the exact wavelengths that are processed. Wavelengths outside of this range are not processed, but instead have their calibration extrapolated. This range is controlled by the wavelength bounds in the options panel.
- File location: File path for the saved calibration file. Only displays after the file is saved.

## Error handling
### Status ribbon
![status bar off](/assets/88857710/acd243de-16e3-49fd-9b0a-c3252bfd468c)
![status bar on](/assets/88857710/21442912-2a56-40a3-a6cd-c32723e981ef)

Indicates error in a module when red. Further information about the error can be found in the error panel.
### Error panel

<span>
<img src="/assets/88857710/a43f6e78-7fc1-403c-b10d-28380e0cd21d" width="23%"></img>
<img src="/assets/88857710/33635b11-8e52-4d55-8a08-61a75840cfa0" width="23%"></img>
<img src="/assets/88857710/ddd239ff-9f2c-4143-ba2f-e356bd9c9108" width="23%"></img>
<img src="/assets/88857710/67b0cbf0-900e-4fd8-9b68-f653ba96c37d" width="23%"></img>
</span>

Information corresponding to errors indicated in the status ribbon.
- Read: Errors encountered while files were being read. Typically, this is due to the the specified files not existing (deleted, moved, etc.)
- Zeroes: The number of zero crossings for certain wavelengths is not consistent with others in the calibrated range. This may not need correcting if all the voltage-phase graphs are as expected. If correction is necessary, options include restricting the search range for zero crossings <hyperlink> or enabling extrapolation <hyperlink> in the Processing tab of the options panel. If only a few errors are present, extrapolation is typically sufficient, but more extensive errors may require specifying a better search range or recollecting data.

- Phase: The maximum second derivative of the voltage-phase graph at certain wavelengths is above the threshold value, intended to detect jumps and discontinuities. This is typically problematic and requires checking the graphs at the listed wavelengths. Errors are usually caused by zero crossings found in places they shouldn't be (see above for correction strategies). If only a few wavelengths in the middle of the spectrum have errors, the extrapolation option <hyperlink> can correct for this. If the graph is as expected, then the warning threshold may be too low, and can be set to a different value.

- Write: Errors encountered while writing output. Troubleshoot as necessary.

## Graph panel
![graphs](/assets/88857710/5d385265-e2ef-4269-8ba2-9100e1a48a57)

Displays graphical information at a certain wavelength/SLM pixel. The vertical scrollbar (right) can be used to scroll through all wavelengths. Note that the scrollbar/changing wavelengths only work after data is processed and program is still running (don't press quit yet!).
### View ribbon
![view ribbon](https://github.com/mondfleck/SLM-Calibration-2023S/assets/88857710/aec07ba6-eb11-4810-bc5c-c0e2469b282b)

Indicates the wavelength and SLM pixel for which the graphs are displayed. Either field can be set to select a wavelength/pixel. The wavelength field will automatically find the nearest wavelength that exists (e.g. inputting `790.4` will automatically correct to `790.423` and display the graph at that wavelength). 

### Voltage-transmission (top graph)
![top graph](/assets/88857710/0c523798-4e0f-403c-b6f2-4d63278a5a19)

Displays the voltage-transmission information at the specified wavelength/pixel. Use vertical scrollbar or [view ribbon](#view-ribbon) to change wavelength displayed. 
 
  - Labview graph palette (bottom left): used to manipulate the graph, such as zooming in/out, panning, etc. (see online LabView documentation).
  - X-scrollbar (bottom): for navigating the x-axis when zoomed in.
  - Plot selector (bottom right): select desired graphs to display. The "raw" graph is the raw transmission (which is globally normalized to fit in the display), the "denoised" graph is the result of the rolling average, and the "normalized" graph is the result of amplitude and offset deviation correction.
  - Cursors: The yellow vertical lines indicate locations in which zeroes are found. This may be convenient for troubleshooting errors. Detailed information is given in the cursor palette in the top right. 
For wavelengths outside the calibrated range, the transmission will default to a line, but the phase output is actual.

### Extracted data (bottom graph)
![bottom graphs](/assets/88857710/4e4889a4-85fa-4566-8e4e-9fe7516dfc71)
Displays extracted data at the specified wavelength/pixel. Use vertical scrollbar or [view ribbon](#view-ribbon) to change wavelength displayed. 

Select data to see using the tab switcher. The LabView graph palette is available in the bottom left, and the x-scrollbar is available when zoomed in.
  - Output phase: voltage-phase information (to be) written into the calibration file. This will reflect all processing, including error correction.
  - Raw phase: voltage-phase information retrieved before error correction.
  - Amplitude: the retrieved amplitude deviation of the sinusoid as a function of voltage. This is corrected for in the normalization process.
  - Offset: the retrieved offset deviation of the sinusoid as a function of voltage. This is corrected for in the normalization process.

## Raw transmission indicator
![intensity graph](/assets/88857710/73d8ed7b-9902-4bd7-982a-6912050203f2)

Displays the raw transmission data that was collected as an intensity graph. The LabView graph palette is available in the bottom left, and the x-scrollbar is available when zoomed in. The intensity scale can be set to fit the range of the data.
- Cursors: The yellow and red cursor bound the range which is calibrated. Relative to the red cursor, the yellow cursor should be in the bottom-left.
  - Yellow: Marks minimum voltage and wavelength.
  - Red: Marks maximum voltage and wavelength.
  - Blue: Marks wavelength of the voltage-transmission trace being viewed in the graph panel.

# Compatibility
This program was developed in tandem with the SLM Mask Apply programs developed by Shroyon at the Ultrafast Coherent Control Group at UBC. It is compatible with previously developed data collection programs by Katarina and hardware interfacing by Ian.

## File format
All read and written files are tab-delimited text (`.txt`) files (note that Windows may mark them with `.xls` extension if they have been opened using Excel, which does not affect functionality). Tab-delimited files have column separators represented by the `\t` (tab) character, and rows separated by the `\n` (newline) character. This allows the files to be interpreted as a two-dimensional table, which can be easily viewed by opening the file in Excel. The formatting of each file is listed below (row and column headers not present in file). 

- Spectrum files

|           |    col_0     |     col_1      |
|-----------|--------------|----------------|
| **row_0** |wavelength_0  |transmission_0  |
| **row_1** |wavelength_1  |transmission_1  |
| **row_2** |wavelength_2  |transmission_2  |
| **row_3** |wavelength_3  |transmission_3  |
|   ⋮       |    ⋮          |        ⋮       |
|**row_n-1**|wavelength_n-1|transmission_n-1|
|**row_n**  |wavelength_n  |transmission_n  |

- Voltage file

|         |    col_0   |   col_1   | ...| col_m   |
|---------|------------|-----------|----|---------|
|**row_0**|voltage_0   |voltage_1  | ...|voltage_m|

- Calibration file (zeroes for padding)

|         |    col_0   |   col_1       | ...| col_n         |
|---------|------------|------------   |----|------------   |
|**row_0**|     0      |pixel_0        | ...|pixel_n        |
|**row_1**|     0      |wavelength_0   | ...|wavelength_n   |
|**row_2**|voltage_0   |phase(wl_0,v_0)| ...|phase(wl_n,v_0)|
|  ⋮      |  ⋮          |     ⋮         |  ⋮ |      ⋮         |
|**row_m**|voltage_m   |phase(wl_0,v_m)| ...|phase(wl_n,v_m)|
