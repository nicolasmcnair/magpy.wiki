The `magstim.Rapid` class is used to control Rapid<sup>2</sup> Magstim stimulators. It is a sub-class of the Magstim class, and so so inherits all its methods. See the relevant entries there for [[initialising|Magstim class#init]], [[connecting|Magstim class#connect]], getting the [[coil temperature|Magstim class#temp]], [[arming and disarming|Magstim class#arm]] the Rapid, and [[firing|Magstim class#fire]] the Rapid. Note that it overwrites the `getParameters()` and `setPower()` methods. It also specifies additional methods for enabling enhanced power mode (allowing intensity to be increased to 110%) and accessing repetitive TMS mode.

<a name="param"></a>
#### Rapid Status and Parameters

To get the current instrument status and stimulation parameters of the Rapid unit you can call:

```
myMagStim.getParameters()
```

This returns a tuple. If the Rapid reported the command was executed successfully, the first entry in the tuple is a Boolean with a value of `True` while the second is a dict with the keys `'instr'` (instrument status), `'rapid'` (rTMS status), and `'rapid_param'` (stimulation parameters). See [[Magstim Status and Parameters|Magstim class#param]] for details on the contents of the `instr` dict.

The dict `'rapid'` contains the following keys:

>'enhanced_power_mode':     1 if the enhanced power mode has been enabled, 0 otherwise

>'train':                   1 if rTMS train is underway, 0 if not

>'wait':                    1 if currently in wait mode (enforced 500ms wait after every train), 0 if not

>'single_pulse_mode':       1 if a in single pulse mode, 0 if in rTMS mode

>'hvpsu_connected':         1 if the high-voltage PSU is connected to the main unit, 0 otherwise

>'coil_ready':              1 if coil is ready to use, 0 otherwise

>'modified coil algorithm': 1 if modified coil algorithm is active, 0 if not

The dict `'rapid_param'` contains the following keys:

>'power': the current power setting of the Rapid

>'frequency': the frequency setting for the current rTMS train in tenths of a Hz (i.e., per 10 s)

>'n_pulses': the number of pulses in the current rTMS train

>'duration': the duration of the current rTMS train in tenths of a second

>'wait': the current wait period after each train before another can begin

If there was an error in executing the command, the first item will be a Boolean with a value of `False `and the second item will be a string providing an error message.

<a name="power"></a>
#### Set Power

The Rapid<sup>2</sup> is able to modify the intensity of its pulses to up to 110%. However, in order to go higher than 100% enhanced power mode must first be enabled. Note that this lowers the maximum frequency of firing pulses to 0.5 Hz (once every 2 s). To enable/disable enhanced power mode, call:

```
myMagstim.enhancedPowerMode(enable, receipt=False)
```

The argument `enable` is a Boolean with a value of `True `to enable enhanced-power mode and `False `to disable this mode. To request confirmation of executing the command as well as the current Rapid status, set the `receipt` argument to `True`. When `False `(default) the return value is `None`.

If the Rapid reported the command was executed successfully, the first entry in the tuple is a Boolean with a value of `True `while the second is a dict with the keys `'instr'` and `'rapid'` (see [Rapid Status and Parameters()](#param) above for details). If there was an error in executing the command, the first item will be a Boolean with a value of `False `and the second item will be a string providing an error message.

To change the stimulation intensity, call:

```
myMagstim.setPower(newPower, receipt=False, delay=False)
```

The argument `newPower` is an int with a value of 0-100 (or 0-110 in enhanced power mode) relating to the maximum stimulator output. To request confirmation of executing the command as well as the current Rapid status, set the `receipt` argument to `True`. When `False `(default) the return value is `None`. 

Note that you must allow the Magstim 100 ms per unit drop in power, or 10 ms per unit increase in power. To enforce this delay, set the argument `delay `to `True `(default is `False`).

<a name="rtms"></a>
#### Accessing Repetitive TMS

By default the Rapid is placed in single-pulse mode. This means that a pulse can only be sent at most once every second. To enable rTMS mode, you must first call `setDuration(1)` (or `setDuration(1,True)` to receive confirmation). This then allows all rTMS settings to be changed and trains to be run. Note that enhanced power mode is automatically disabled in rTMS mode.

The rTMS settings (Duration, Frequency, and Number of Pulses) can be changed by calling the following:
```
myMagstim.setDuration(newDuration, receipt=False)
myMagstim.setFrequency(newFrequency, receipt=False)
myMagstim.setNPulses(newNPulses, receipt=False)
```

The argument `newDuration` specifies the duration of the rTMS train in tenths of a second (1-999). The argument `newFrqeuency` specifies the frequency of the rTMS train in tenths of a Hz (1-1000). The argument `newNPulses` specifies the number of pulses in the rTMS train (1-1000). 

Note that there is a dependent relationship between the rTMS parameters, and changing one will update one of the other parameters automatically. Changing the `Frequency` will automatically update the `NPulses` parameter based on the current `Duration `parameter setting. Changing the `Duration` parameter will automatically update the `NPulses` parameter based on the current `Frequency` parameter setting. Changing the `NPulses` parameter will automatically update the `Duration` parameter (this cannot exceed 10 s) based on the current `Frequency` parameter setting.

To request confirmation of executing the command as well as the current Rapid status, set the `receipt` argument to `True`. When `False `(default) the return value is `None`.

If the Rapid reported the command was executed successfully, the first entry in the tuple is a Boolean with a value of `True `while the second is a dict with the keys `'instr'` and `'rapid'` (see [Rapid Status and Parameters()](#param) above for details). If there was an error in executing the command, the first item will be a Boolean with a value of `False `and the second item will be a string providing an error message.

Note that the maximum frequency that can be specified is determined by the current power setting as follows:

| Power | Frequency |
| ----- |:---------:|
| 1-30% |   100 Hz  |
|  31%  |    98 Hz  |
|  31%  |    98 Hz  |
|  31%  |    98 Hz  |
|  31%  |    98 Hz  |
|  31%  |    98 Hz  |
|  31%  |    98 Hz  |
|  31%  |    98 Hz  |
|  31%  |    98 Hz  |
|  31%  |    98 Hz  |
|  31%  |    98 Hz  |
|  31%  |    98 Hz  |
|  31%  |    98 Hz  |
|  31%  |    98 Hz  |
|  31%  |    98 Hz  |
|  31%  |    98 Hz  |


