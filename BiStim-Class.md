The `magstim.BiStim` class is used to control BiStim<sup>2</sup> Magstim stimulators. It is a sub-class of the Magstim class, and so so inherits all its methods. See the relevant entries there for [[initialising|Magstim class#init]], [[connecting|Magstim class#connect]], getting the [[coil temperature|Magstim class#temp]], [[arming and disarming|Magstim class#arm]] the BiStim, and [[firing|Magstim class#fire]] the BiStim. Note that it overwrites the `getParameters()` and `setPower()` methods. It also specifies additional methods for controlling the inter-pulse interval.

<a name="param"></a>
#### BiStim Status and Parameters

To get the current instrument status and stimulation parameters of the BiStim unit you can call:

```
myMagStim.getParameters()
```

This returns a tuple. If the BiStim reported the command was executed successfully, the first entry in the tuple is an integer with a value of 0 while the second is a dict with the keys `'instr'` (instrument status) and `'bistim_param'` (stimulation parameters). See [[Magstim Status and Parameters|Magstim class#param]] for details on the contents of the `instr` dict.

The dict `'bistim_param'` contains the following keys:

>'power_a': the current power setting of the first pulse

>'power_b': the current power setting of the second pulse

>'pp_offset': the current inter-pulse interval (if high-resolution mode is enabled, this is in tenths of ms; if this mode is not enabled, this is in ms).

If there was an error in executing the command, the first item will be an integer with a value of 1 or greater and the second item will be a string providing an error message.

<a name="power"></a>
#### Set Power

The power for each paired pulse must be changed individually. To change the stimulation intensity for the first pulse, call:

```
myMagstim.setPowerA(newPower, receipt=False, delay=False)
```

To change the intensity of the second pulse, call:

```
myMagstim.setPowerB(newPower, receipt=False, delay=False)
```

In both cases the argument `newPower` is an int with a value of 0-100 relating to the maximum stimulator output. To request confirmation of executing the command as well as the current BiStim status (see [BiStim Status and Parameters](#param) above for details), set the `receipt` argument to `True`. When `False` (default) the return value is `None`. 

Note that you must allow the Magstim 100 ms per unit drop in power, or 10 ms per unit increase in power. To enforce this delay, set the argument `delay` to `True` (default is `False`).

Note also that in Simultaneous Discharge mode (inter-pulse interval 0 ms) the current power level dictates the maximum firing rate for the stimulator: 1/2s at 0-49% MSO; 1/3s at 50-79% MSO; and 1/4s at 80-100% MSO. However, in BiStim mode the maximum firing rate is always 1/4s.

<a name="interval"></a>
#### Changing the Inter-Pulse Interval

The interval between each paired pulse can be changed with differing levels of precision. By default, an interval of 0-999 ms can be specified. If high-resolution mode is enabled, tenths of ms can be specified: 0-99.9 ms.

To enable/disable high-resolution mode, call:

```
myMagstim.highResolutionMode(enable, receipt=False)
```

The argument `enable` is a Boolean with a value of `True` to enable high-resolution mode and `False` to disable this mode. To request confirmation of executing the command as well as the current BiStim status, set the `receipt` argument to `True`. When `False` (default) the return value is `None`.

If the BiStim reported the command was executed successfully, the first entry in the tuple is an integer with a value of 0 while the second is a dict with the key `'instr'` (see [BiStim Status and Parameters](#param) above for details). If there was an error in executing the command, the first item will be an integer with a value of 1 or greater and the second item will be a string providing an error message.

To set the inter-pulse interval, call:

```
myMagstim.setPulseInterval(newInterval, receipt=False)
```

The argument `newInterval` is an int with a value of 0-999 relating to the interval in either ms or tenths of ms (in high-resolution mode). To request confirmation of executing the command as well as the current BiStim status (see [BiStim Status and Parameters()](#param) above for details), set the `receipt` argument to `True`. When `False` (default) the return value is `None`.