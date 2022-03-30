These tests were run on a Dell OptiPlex 7080, running Windows 10 (v21H2), with an Intel i7-10700 2.9Ghz 8-Core CPU, 16Gb RAM, NVIDIA Quadro P1000 (4Gb), and Micron 2300 NVMe 256GB SSD. Parallel port triggers were sent via an installed Sunix PCIe card. No attempt was made to disable background processes (e.g., the computer was connected to the network/internet, Norton anti-virus software was running, etc...).

The first set of tests describes the effect of MagPy on the ability to deliver stimuli with a high level of timing precision.

#### Flip Timing
PscyhoPy provides scripts for testing the reliability of screen 'flips' (when the screen is updated with a new image from the video card). It does this by comparing the reported times of a number of successive flips, each of which are synched to the vertical blank. The script timeByFrames.py was run using 1000 flips at 60 Hz (16.67 ms refresh); once to get a baseline of system performance, and then again with MagPy enabled (i.e., polling a connected Magstim unit):

![Flip Timing](https://github.com/nicolasmcnair/magpy/blob/master/images/FlipTiming_Win3.png)

#### Stimulus Timing
Stimulus timing was tested using PsychoPy by presenting a number of trials each containing four successive stimuli. The duration of each individual stimulus (60 Hz refresh rate) was assessed using the flip times reported by PsycoPy. In addition, the trial duration (calculated from the onset of the first stimulus and the offset of the fourth) was also measured. The test was conducted once to get baseline performance and once with MagPy enabled. The deviations of each measurement from the expected duration are plotted below:

![Stimulus Timing](https://github.com/nicolasmcnair/magpy/blob/master/images/StimulusTiming_Win3.png)