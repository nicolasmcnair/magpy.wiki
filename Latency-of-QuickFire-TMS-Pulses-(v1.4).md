These tests were run on a Dell OptiPlex 7080, running Windows 10 (v21H2), with an Intel i7-10700 2.9Ghz 8-Core CPU, 16Gb RAM, NVIDIA Quadro P1000 (4Gb), and Micron 2300 NVMe 256GB SSD. Parallel port triggers were sent via an installed Sunix PCIe card. No attempt was made to disable background processes (e.g., the computer was connected to the network/internet, Norton anti-virus software was running, etc...).

**Note: the timing of the following tests differs slightly from earlier tests, in that it measures the time of the first peak of the TMS pulse rather than it's initial onset.**

The latency of QuickFire pulses was compared to those triggered via the parallel port (using a TTL signal) and standard serial communication (using the `fire()` command). Fifty pulses from each trigger method were measured once using a Rapid<sup>2</sup> stimulator and again using a 200<sup>2</sup> stimulator. Zero onset was measured from either the TTL signal itself (for pulses triggered via the parallel port), or from a TTL signal sent immediately prior to the `quickFire()` or `fire()` command. The average onset time of the first peak of each TMS pulse is displayed below (the shaded area around each line demonstrates the range between the fastest and slowest onset times for that particular method):

![Rapid<sup>2</sup> Trigger Latency](https://github.com/nicolasmcnair/magpy/blob/master/images/Rapid_TriggerLatency3.png)

![200<sup>2</sup> Trigger Latency](https://github.com/nicolasmcnair/magpy/blob/master/images/200_TriggerLatency3.png)
