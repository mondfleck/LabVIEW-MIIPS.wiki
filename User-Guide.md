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
The program folder contains the main program `_MIIPS.vi` and folders of necessary subVIs (LabVIEW subroutines). It is recommended to create a shortcut to the main program (**with version information**) in the parent folder for easier access. The shortcut must be made on-device because Windows does not support relative paths in shortcuts. Note that there may be overlap (i.e. subVIs of the same filename) between subVIs between LabVIEW MIIPS and SLM Calibration 2023S. These subVIs should be identical in the distributions, but if they have been modified after downloading, be careful of loading the right subVI in memory when running either program. 

# Operation
This program is used to run the MIIPS procedure on a target beam to achieve transform-limited pulses. For a typical run of 4-5 iterations, the approximate runtime is usually around 10 minutes.

Using the packaged Specsoft spectrometer software, the spectrometer (Photon Control SPM 002) should be set to 10ms exposure with 10-15 samples for averaging, depending on the severity of amplitude fluctuations. Adjust the beam intensity using the filter wheel so that the amplitude of the second harmonic of the unmodulated beam is sufficiently high (the larger the better) but not saturating. 

(note: only white spectrum is relevant in below pictures)

<img src="https://github.com/mondfleck/LabVIEW-MIIPS/assets/88857710/74190009-df67-458d-b5b5-d5af9cde7ba1" width="800px" alt="Specsoft program during MIIPS operation">

Enable data logging on `Excel (XLS): Rows` mode. Note the logging file path, which should be selected in the [SHG spectrometer file](#spectrometer-file) field. (note that `.dat` file extension is just a `.txt` file and can be read as one).

<img src="https://github.com/mondfleck/LabVIEW-MIIPS/assets/88857710/02da8949-b49f-4e41-a72b-9a47667c1eaf" width="800px" alt="Specsoft data logging">

Determine the I/O port of the SLM, and select it in the [SLM COM Port](#slm-com-port) field. Locate the calibration files generated for both masks using the <a href="https://github.com/mondfleck/SLM-Calibration-2023S">SLM Calibration 2023S</a> program, and select both in the ["Master Mask Calibration" and "Slave Mask Calibration"](calibration-file) fields. Ensure that the correct mask calibration is selected. 

Set the approximate wavelength range of the laser using the [Wavelength range (nm)](#wavelength-range) fields. Avoid clipping any part of the laser spectrum, as this field is only necessary to reduce processing for parts of the spectrum that don't have any signal. The [Termination](#termination-conditions) controls set the termination condition for the program. The program stops when either "Threshold" or "Max iterations" condition is reached. "Threshold" terminates the program when the amplitude (`max` - `min`) of the phase correction applied in an iteration is below the set threshold. The "Max iterations" condition stops the program once the set number of iterations completes. Typically, setting "Threshold" to `0` and "Max iterations" to `4` or `5` respectively is sufficient. 

The parameters ["Alpha (rad)", "Gamma (fs)", and "Delta increment (rad)"](#reference-function-parameters) refer to the parameters in the sinusoidal reference function which is being scanned through a delta range of `4pi`. "Alpha" should be kept between `pi`-`2pi` (e.g. `6` rad) so that the entire range of phase is scanned. Gamma should be set to a value near the expected temporal FWHM width of the transform-limited pulse (e.g. `59` fs). Gamma values that are too large will lead to better resolved (narrower) diagonals on the traces but also potentially problematic sidebands, while values that are too small will lead to poorly resolved diagonals that may look more blob-shaped rather than linear. During operation, these diagonals appear on the spectrometer readings as a sharp peak that scans across the spectrum range right-to-left. "Delta increment (rad)" refers to how much the delta is incremented when the reference function is being scanned. A value of `0.1` rad is typical. Smaller increments may lead to more accurate phase retrieval at the cost of longer time.

Use the [Phase folder](#phase-folder) field to specify the location to save the retrieved phase file. It will be automatically named `MIIPS_phase.txt`.

There are a number of indicators for monitoring progress and checking results. The [Current iteration](#iteration-indicator) indicator displays the current iteration number. The ["reference function" and "second derivative"](#reference-function-indicators) displays the reference function and its second derivative as specified using alpha and gamma. The [File location](#file-indicator) indicator displays the path of the saved phase file, and the light will turn on when the files have been successfully saved. Finally, the [SLM indicator](#slm-indicator) flashes when the SLM is in operation. Monitor this indicator, as the SLM is known to occasionally have connection issues which may cause it to stop functioning and for the LED indicator on the SLM to turn red. The [STOP button](#stop-button) is used to stop the program when the MIIPS process is complete. 

The two graphs are used for checking results after processing. The [phase graphs](#phase-graph) are on the left, with the best approximation for the phase at each iteration. The phase curves should appear to somewhat converge (the differences between each iteration should be decreasing), although if the set range is too wide, the . The [MIIPS traces](#trace-indicator) for each iteration can be found on the right. Using the index control just left of the graph, the signature diagonal lines in the MIIPS should visually become straighter. There are also dots (in actuality LabVIEW cursors) which mark the regions in which maximums in the trace are searched for (green dots) and the location of those maximums (white plus-signs). These maximums should also straighten out, although this may not always occur in the fringes due to low signal-to-noise. These cursors help with troubleshooting any issues, since we can ensure that maximums are being found where we expect (and if not, make the necessary changes). 

The compensation phase is applied on the SLM after the program runs, so that the pulse may be viewed on the autocorrelator immediately after MIIPS is run. The output file can be used in the SLM Mask Apply program. Compare post-MIIPS kick with the probe beam to see how well the phase was corrected for. 

# Interface
![Screenshot 2023-08-18 095841](https://github.com/mondfleck/LabVIEW-MIIPS/assets/88857710/0c5cfe88-fcab-45aa-b3d6-dff204f0459b)


## Spectrometer file
<img width="309" alt="Screenshot 2023-08-18 at 3 37 16 PM" src="https://github.com/mondfleck/LabVIEW-MIIPS/assets/88857710/8542239e-220c-4be0-93ae-503b8a50981e">

- Select continuously written spectrometer data file

## Calibration file
![calib](https://github.com/mondfleck/LabVIEW-MIIPS/assets/88857710/4ee74d7d-c35f-466c-8a88-e65ebf1313ce)

- Select generated calibration files for both masks

## SLM COM Port
![slmvisa](https://github.com/mondfleck/LabVIEW-MIIPS/assets/88857710/451c9afa-b49e-4398-a875-05448b4ef1d6)

- Select virtual COM port corresponding to the SLM device

## Wavelength range
![wlrange](https://github.com/mondfleck/LabVIEW-MIIPS/assets/88857710/6e6ea397-5ec0-439f-874b-16363d40b2b5)

- Specify the approximate range of the laser (not very important as long as the range is big enough)

## Termination conditions
![termcond](https://github.com/mondfleck/LabVIEW-MIIPS/assets/88857710/afd471eb-d769-41cb-8e47-515a8e4657de)

- Specify conditions for program to terminate. Program will terminate once **either** condition (not both!) is met.
    - Threshold: program will terminate once phase correction retrieve in an iteration has `max`-`min` below the threshold
    - Max iterations: program will terminate once specified number of iterations are run

## Iteration indicator
![itind](https://github.com/mondfleck/LabVIEW-MIIPS/assets/88857710/b6c23da2-9973-4201-9514-cd2bd38a0aaf)

- Indicates currently running iteration

## Reference function parameters
<img width="311" alt="reffun" src="https://github.com/mondfleck/LabVIEW-MIIPS/assets/88857710/44573d24-0dc2-43c8-a0b3-78e61945858c">


- Parameters for the reference function in MIIPS scans, `f(omega) = alpha*cos(gamma*omega - delta)` or in wavelengths, `f(lambda) = alpha*cos(gamma*2pi*c/lambda - delta)`. 
    - Alpha: should be at least `pi`, usually <`2pi` so that the reference function spans the entire `2pi` range of phases
    - Gamma: should be around the temporal FWHM of the desired transform limited pulse. Gamma values that are too large will lead to narrower diagonals on the traces but also potentially problematic sidebands, while values that are too small will lead to poorly resolved diagonals that may look more blob-shaped rather than linear.
    - Delta increment: the amount that delta is incremented each time. Typically set at `0.1`. Smaller increments may increase correction abilities at the cost of extended running time.

## Reference function indicators
<img width="383" alt="Screenshot 2023-08-18 at 3 44 44 PM" src="https://github.com/mondfleck/LabVIEW-MIIPS/assets/88857710/f7934498-b347-4e16-b46b-f4ac1aec8109">

- Indicates used reference function and second derivative of reference function. (may be too long to display, hover over arrow in LabVIEW to display full string)

## Phase folder
<img width="405" alt="Screenshot 2023-08-18 at 3 46 10 PM" src="https://github.com/mondfleck/LabVIEW-MIIPS/assets/88857710/d688a80d-e910-4e35-811e-0993fc5c8054">

- Location to save file containing retrieved phase

## File indicator
<img width="410" alt="Screenshot 2023-08-18 at 3 47 05 PM" src="https://github.com/mondfleck/LabVIEW-MIIPS/assets/88857710/42ce3b82-c04d-497e-8de2-cca6c0cea7a3">

- Displays path of saved phase file. Indicator lights will light up once file is saved successfully.

## SLM indicator
![SLMindicator](https://github.com/mondfleck/LabVIEW-MIIPS/assets/88857710/58918cd1-91ef-4850-92ae-2ab0245355f2)

- Flashes during SLM operation (every time SLM voltages are applied). Monitor in case SLM has communication issues which may occur.

## Stop button
![stopbutton](https://github.com/mondfleck/LabVIEW-MIIPS/assets/88857710/50804ab2-0cae-4f1e-a3a5-533a79390aa9)

- Quits program after processing is finished and graphs have been checked.

## Phase graph
<img width="686" alt="phasegraphs" src="https://github.com/mondfleck/LabVIEW-MIIPS/assets/88857710/b90fb00d-7192-41a6-8cbe-b5e785935b91">

- Plots the total retrieved phase at each iteration. 

## Trace indicator
<img width="956" alt="trace_0" src="https://github.com/mondfleck/LabVIEW-MIIPS/assets/88857710/9fd3d232-e94c-4a19-8178-97963c715e85">

- Displays the trace at each iteration as an intensity graph. The traces should straighten out as iterations progress. The green dots mark the boundaries for the regions where maximums are searched for, while the white plus-signs indicate where the maximums are found. 
([More images](#trace))

# Compatibility
This program was developed in tandem with the SLM Mask Apply programs developed by Shroyon at the Ultrafast Coherent Control Group at UBC. It was developed on LabVIEW 19.0.

## File format
All read and written files are tab-delimited text (`.txt`) files (note that Windows may mark them with `.xls` extension if they have been opened using Excel, which does not affect functionality). Tab-delimited files have column separators represented by the `\t` (tab) character, and rows separated by the `\n` (newline) character. This allows the files to be interpreted as a two-dimensional table, which can be easily viewed by opening the file in Excel. The formatting of each file is listed below (row and column headers not present in file). 

- Phase file (`MIIPS_phase.txt`)

|         |    col_0   |   col_1    | ...| col_n      |
|---------|------------|------------|----|------------|
|**row_0**|wavelength_0|wavelength_1| ...|wavelength_n|
|**row_1**|  phase_0   |  phase_1   | ...|  phase_n   |

See [example files](https://github.com/mondfleck/LabVIEW-MIIPS/tree/main/Example%20files) for specific examples. 

# Further reading and references
1. Coello, Y., Lozovoy, V. V., Gunaratne, T. C., Xu, B., Borukhovich, I., Tseng, C., Weinacht, T., & Dantus, M. (2008). Interference without an interferometer: A different approach to measuring, compressing, and shaping ultrashort laser pulses. Journal of the Optical Society of America B, 25(6), A140. [https://doi.org/10.1364/JOSAB.25.00A140](https://doi.org/10.1364/JOSAB.25.00A140)
2. Lozovoy, V. V., Pastirk, I., & Dantus, M. (2004). Multiphoton intrapulse interference IV Ultrashort laser pulse spectral phase characterization and compensation. Optics Letters, 29(7), 775. [https://doi.org/10.1364/OL.29.000775](https://doi.org/10.1364/OL.29.000775)
3. Xu, B., Gunn, J. M., Cruz, J. M. D., Lozovoy, V. V., & Dantus, M. (2006). Quantitative investigation of the multiphoton intrapulse interference phase scan method for simultaneous phase measurement and compensation of femtosecond laser pulses. Journal of the Optical Society of America B, 23(4), 750. [https://doi.org/10.1364/JOSAB.23.000750](https://doi.org/10.1364/JOSAB.23.000750)

# Extra images
### Trace
Trace indicator. Displays traces collected in iterations 1-4 (indexed as 0-3 in LabVIEW arrays). Observe the characteristic diagonals straightening out.
<img width="956" alt="trace_0" src="https://github.com/mondfleck/LabVIEW-MIIPS/assets/88857710/9fd3d232-e94c-4a19-8178-97963c715e85">

![Screenshot 2023-08-18 095856](https://github.com/mondfleck/LabVIEW-MIIPS/assets/88857710/5730c1a4-3ade-4383-8fc6-8676d4d9dba1)
![Screenshot 2023-08-18 095911](https://github.com/mondfleck/LabVIEW-MIIPS/assets/88857710/96d6aee2-0094-4956-bc0c-6ecb5e9b446e)
![Screenshot 2023-08-18 095926](https://github.com/mondfleck/LabVIEW-MIIPS/assets/88857710/2f94b2c0-b035-40dc-8b9e-e89c9dec5d77)

