**Windows 7**

The latency of QuickFire pulses was compared to those triggered via the parallel port (using a TTL signal) and standard serial communication (using the `fire()` command). Fifty pulses from each trigger method were measured once using a Rapid<sup>2</sup> stimulator and again using a 200<sup>2</sup> stimulator. Zero onset was measured from either the TTL signal itself (for pulses triggered via the parallel port), or from a TTL signal sent immediately prior to the `quickFire()` or `fire()` command. A representation of the average onset time of each TMS pulse is displayed below (the shaded area around each line demonstrates the range between the fastest and slowest onset times for that particular method):

![Rapid<sup>2</sup> Trigger Latency](https://github.com/nicolasmcnair/magpy/blob/master/images/Rapid_TriggerLatency.png)

![200<sup>2</sup> Trigger Latency](https://github.com/nicolasmcnair/magpy/blob/master/images/200_TriggerLatency.png)