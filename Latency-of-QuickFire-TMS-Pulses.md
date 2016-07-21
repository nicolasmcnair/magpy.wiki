**Windows 7**

The latency of QuickFire pulses was compared to those triggered via the parallel port (using a TTL signal) and standard serial communication (using the `fire()` command). Fifty pulses from each trigger method were measured once using a Rapid<sup>2</sup> stimulator and again using a 200<sup>2</sup> stimulator. Zero onset was measured from either the TTL signal itself (for pulses triggered via the parallel port), or from a TTL signal sent immediately prior to the `quickFire()` or `fire()` command. A representation of the average onset time of each TMS pulse is displayed below (the shaded area around each line demonstrates the range between the fastest and slowest onset times for that particular method):

![Rapid<sup>2</sup> Trigger Latency](https://github.com/nicolasmcnair/magpy/blob/master/images/Rapid_TriggerLatency.png)

![200<sup>2</sup> Trigger Latency](https://github.com/nicolasmcnair/magpy/blob/master/images/200_TriggerLatency.png)

**Mac OSX**

Mac computers as a rule do not possess native serial ports, and most are not amenable to installing PCI ports. That leaves USB-to-Serial adaptors. To test the QuickFire cable on OSX, a Tripplite High-Speed USA-19HS serial adapter was installed on an Apple Mac Pro. Fifty pulses triggered using the QuickFire cable were compared to the same number triggered via the `fire()` command. Zero onset was measured using a photodiode affixed to the top-left corner of the CRT monitor. The representation of the average onset time of each TMS pulse is displayed below, with the range between the fastest and slowest onset times again signified by the shaded area around each line (Note: the latencies in the above figure have been shifted from the raw data to account for a single-frame video buffer delay): 

![Rapid<sup>2</sup> Mac Trigger Latency](https://github.com/nicolasmcnair/magpy/blob/master/images/Rapid_MacTriggerLatency.png)

As can be seen, there is a substantial loss of precision compared to the latencies recorded using a native serial port on a Windows 7 PC. Therefore, while MagPy can provide full control over Magstim stimulators on OSX using such an adaptor, the experimental design should be able to incorporate this lower level of temporal precision. It is possible, however, that this situation might be improved with different serial hardware. 