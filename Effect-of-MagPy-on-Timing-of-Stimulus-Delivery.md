The first set of tests describes the effect of MagPy on the ability to deliver stimuli with a high level of timing precision.

#### Flip Timing
PscyhoPy provides scripts for testing the reliability of screen 'flips' (when the screen is updated with a new image from the video card). It does this by comparing the reported times of a number of successive flips, each of which are synched to the vertical blank. The script timeByFrames.py was run using 1000 flips at 85 Hz (11.8 ms refresh): once to get a baseline of system performance, and then again with MagPy enabled (i.e., polling a connected Magstim unit).

![Flip Timing](https://github.com/nicolasmcnair/magpy/blob/master/images/FlipTiming.png)

Baseline performance was excellent, with no dropped frames and an average flip time of 11.8 ms (99% CI [11.6 ms - 12.0 ms]). Performance with MagPy enabled was almost identical, with again no frames dropped and an average flip time of 11.8 ms (99% CI [11.5 ms - 12.0 ms]).

#### Stimulus Timing
