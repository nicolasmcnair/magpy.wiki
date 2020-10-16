The `magstim.Rapid` class is used to control Rapid<sup>2</sup> Magstim stimulators. It is a sub-class of the Magstim class, and so so inherits all its methods. See the relevant entries there for [[initialising|Magstim class#init]], [[connecting|Magstim class#connect]], getting the [[coil temperature|Magstim class#temp]], [[arming and disarming|Magstim class#arm]] the Rapid, and [[firing|Magstim class#fire]] the Rapid. Note that it overwrites the `getParameters()` and `setPower()` methods. It also specifies additional methods for enabling enhanced-power mode (allowing intensity to be increased to 110%) and accessing repetitive TMS mode.

New in version 1.2: Previously, MagPy only supported Rapid<sup>2</sup> Magstim stimulators with a software version of 8 or earlier. It should now support for software versions 9+ as well. These later versions are able to use `getChargeDelay()` and `setChargeDelay()`, as well as `getSystemStatus()`.

<a name="init"></a>
#### Initialising

Rapid objects should be initialised with the type of unit specified. This is done using the superRapid argument (0 = Rapid<sup>2</sup>, 1 = Super Rapid<sup>2</sup>, 2 = Super Rapid<sup>2</sup> Plus<sup>1</sup>). In addition, Rapid units with system software of version 9 or higher need to be initialised using their special unlock code - otherwise only a very limited number of commands will be allowed to be sent to the Rapid unit. This code is unique to each stimulator, and must be obtained from the manufacturer (Magstim) or reseller. This code should be supplied without the initial Q character or the final CRC value (note the number of placeholder x's in the example below). You can determine which software version you have via the GUI interface on the Rapid unit, or through initialising a Rapid object (which can be done without supplying the unlock code) and then calling the [[getVersion()|Rapid class#version]] method (_without_ calling `connect()` first):

```
myMagstim = magstim.Rapid(address='COM1', superRapid=1, unlockCode='xxxx-xxxxxxxx-xx')
```

<a name="param"></a>
#### Rapid Status and Parameters

To get the current instrument status and stimulation parameters of the Rapid unit you can call:

```
myMagStim.getParameters()
```

This returns a tuple. If the Rapid reported the command was executed successfully, the first entry in the tuple is an integer with a value of 0 while the second is a dict with the keys `'instr'` (instrument status), `'rapid'` (rTMS status), and `'rapidParam'` (stimulation parameters). See [[Magstim Status and Parameters|Magstim class#param]] for details on the contents of the `instr` dict.

The dict `'rapid'` contains the following keys:

>'enhancedPowerMode':     1 if the enhanced-power mode has been enabled, 0 otherwise

>'train':                 1 if rTMS train is underway, 0 if not

>'wait':                  1 if currently in wait mode (enforced 500 ms wait after every train), 0 if not

>'singlePulseMode':       1 if a in single pulse mode, 0 if in rTMS mode

>'hvpsuConnected':        1 if the high-voltage PSU is connected to the main unit, 0 otherwise

>'coilReady':             1 if coil is ready to use, 0 otherwise

>'thetaPSUDetected':      1 if additional PSU is detected, 0 otherwise

>'modifiedCoilAlgorithm': 1 if modified coil algorithm is active, 0 if not

The dict `'rapidParam'` contains the following keys:

>'power': the current power setting of the Rapid

>'frequency': the frequency setting for the current rTMS train in tenths of a Hz (i.e., per 10 s)

>'nPulses': the number of pulses in the current rTMS train

>'duration': the duration of the current rTMS train in tenths of a second

>'wait': the current wait period after each train before another can begin

If there was an error in executing the command, the first item will be an integer with a value of 1 or greater and the second item will be a string providing an error message.

<a name="power"></a>
#### Set Power

The Rapid<sup>2</sup> is able to modify the intensity of its pulses to up to 110%. However, in order to go higher than 100% enhanced-power mode must first be enabled. Note that this lowers the maximum frequency of firing pulses to 0.5 Hz (once every 2 s). To enable/disable enhanced-power mode, call:

```
myMagstim.enhancedPowerMode(enable, receipt=False)
```

The argument `enable` is a Boolean with a value of `True` to enable enhanced-power mode and `False` to disable this mode. To request confirmation of executing the command as well as the current Rapid status, set the `receipt` argument to `True`. When `False` (default) the return value is `None`. N.B. In 1.1+ disabling enhanced-power mode will automatically reduce the power to 100% MSO if currently greater.

If the Rapid reported the command was executed successfully, the first entry in the tuple is an integer with a value of 0 while the second is a dict with the keys `'instr'` and `'rapid'` (see [Rapid Status and Parameters](#param) above for details). If there was an error in executing the command, the first item will be an integer with a value of 1 or greater and the second item will be a string providing an error message.

To change the stimulation intensity, call:

```
myMagstim.setPower(newPower, receipt=False, delay=False)
```

The argument `newPower` is an int with a value of 0-100 (or 0-110 in enhanced-power mode) relating to the maximum stimulator output. To request confirmation of executing the command as well as the current Rapid status, set the `receipt` argument to `True`. When `False` (default) the return value is `None`. 

Note that you must allow the Magstim 100 ms per unit drop in power, or 10 ms per unit increase in power. To enforce this delay, set the argument `delay` to `True` (default is `False`).

Note also that in Single-Pulse mode the current power level dictates the maximum firing rate for the stimulator: 1/s at 0-100% MSO; and 1/2s at 101-110% MSO. In Repetitive mode, there is a mandatory 1 s wait between trains.

<a name="ignore"></a>
#### Ignore Coil Safety Switch

Call `ignoreCoilSafetySwitch()` to circumvent the coil safety switch. Note that this can only be called **__after__** the Rapid<sup>2</sup> has been armed.

<a name="version"></a>
#### Get Version

New in 1.2+. To get the software version of the Rapid<sup>2</sup>, call `getVersion()`. This will return a tuple of the (major, minor, etc...) version numbers.

<a name="error"></a>
#### Get Error Code

New in 1.2+. To get the most recent error code generated by the Rapid<sup>2</sup>, call `getErrorCode()`. See the Operating Manual for how to interpret these codes.

<a name="isenhanced"></a>
#### Checking Enhanced Status

New in 1.2+. A helper function to determine whether the Rapid<sup>2</sup> is in Enhanced Power Mode. Call `isEnhanced()` to receive a boolean of this state.

<a name="chargedelay"></a>
#### Setting/Getting Charge Delay

New in 1.2+. Only available for software versions 9+. Call `setChargeDelay(newDelay, receipt=False)` to set the recharge delay (in milliseconds) for the system after firing. Maximum charge delay is 2000ms for software version 9, and 10,000ms for versions 10+. Call `getChargeDelay()` to get the current charge delay of the system.

<a name="systemsettings"></a>
#### Get System Settings

New in 1.2+. Only available for software versions 9+. Call `getSystemSettings()` to access additional system information. If the Rapid reported the command was executed successfully, the first entry in the tuple is an integer with a value of 0 while the second is a dict with the keys `'instr'` (instrument status), and `'systemRapid'` (system parameters). See [[Magstim Status and Parameters|Magstim class#param]] for details on the contents of the `instr` dict.

The dict `'systemRapid'` contains the following keys:

>'plus1ModuleDetected':      1 if an additional 'Plus 1' HVPSU is detected, 0 otherwise

>'specialTriggerModeActive': Unsure what this refers to!

>'chargeDelaySet':           1 if a charge delay has been set, 0 if not

If there was an error in executing the command, the first item will be an integer with a value of 1 or greater and the second item will be a string providing an error message.

<a name="rtms"></a>
#### Accessing Repetitive TMS

By default the Rapid is placed in single-pulse mode. This means that a pulse can only be sent at most once every second. To enable rTMS mode, you must first call `setDuration(1)` (or `setDuration(1,True)` to receive confirmation) [N.B. In version 1.1+ you can enable/disable rTMS mode by calling `rTMSMode(enable=True)` or `rTMSMode(enable=False)`]. This then allows all rTMS settings to be changed and trains to be run. Note that enhanced-power mode is automatically disabled in rTMS mode. To return to single-pulse mode, call `setDuration(0)`.

The rTMS settings (Duration, Frequency, and Number of Pulses) can be changed by calling the following:
```
myMagstim.setDuration(newDuration, receipt=False)
myMagstim.setFrequency(newFrequency, receipt=False)
myMagstim.setNPulses(newNPulses, receipt=False)
```

In versions prior to 1.2, the argument `newDuration` specifies the duration of the rTMS train in tenths of a second, the argument `newFrequency` specifies the frequency of the rTMS train in tenths of a Hz, while the argument `newNPulses` specifies the number of pulses in the rTMS train (1-1000). **Note, in version 1.2+ `newDuration` specifies the duration in seconds, and `newFrequency` in Hz.**

---
New in 1.2+. After enabling rTMS Mode or changing any system setting, you must call `validateSequence()` prior to triggering a train using the current rTMS parameters. This will ensure that the current parameters would not violate the maximum 'on time' for the Rapid<sup>2</sup>.
---

When under external control, the Rapid stimulator will use the current intensity to determine the maximum frequency used when delivering a trian, regardless if the requested frequency is higher (see tables below for specific values).

Note, in version 1.1+ there is a dependent relationship between the rTMS parameters, and changing one will update one of the other parameters automatically. Changing the `Frequency` will automatically update the `NPulses` parameter based on the current `Duration` parameter setting. Changing the `Duration` parameter will automatically update the `NPulses` parameter based on the current `Frequency` parameter setting. Changing the `NPulses` parameter will automatically update the `Duration` parameter (this cannot exceed 10 s) based on the current `Frequency` parameter setting.

To request confirmation of executing the command as well as the current Rapid status, set the `receipt` argument to `True`. When `False` (default) the return value is `None`.

If the Rapid reported the command was executed successfully, the first entry in the tuple is an integer with a value of 0 while the second is a dict with the keys `'instr'` and `'rapid'` (see [Rapid Status and Parameters](#param) above for details). If there was an error in executing the command, the first item will be an integer with a value of 1 or greater and the second item will be a string providing an error message.

------
The maximum frequency that can be specified for a Super Rapid<sup>2</sup> Plus<sup>1</sup> is determined by the local power supply voltage and current power setting as follows:

**Super Rapid (115V):**

| Power | Frequency |
|:-----:|:---------:|
| 1-49% |    60 Hz  |
|  50%  |    58 Hz  |
|  51%  |    56 Hz  |
|  52%  |    56 Hz  |
|  53%  |    54 Hz  |
|  54%  |    53 Hz  |
|  55%  |    52 Hz  |
|  56%  |    51 Hz  |
|  57%  |    50 Hz  |
|  58%  |    49 Hz  |
|  59%  |    48 Hz  |
|  60%  |    47 Hz  |
|  61%  |    46 Hz  |
|  62%  |    46 Hz  |
|  63%  |    45 Hz  |
|  64%  |    44 Hz  |
|  65%  |    43 Hz  |
|  66%  |    43 Hz  |
|  67%  |    42 Hz  |
|  68%  |    41 Hz  |
|  69%  |    40 Hz  |
|  70%  |    40 Hz  |
|  71%  |    39 Hz  |
|  72%  |    39 Hz  |
|  73%  |    38 Hz  |
|  74%  |    37 Hz  |
|  75%  |    37 Hz  |
|  76%  |    36 Hz  |
|  77%  |    36 Hz  |
|  78%  |    35 Hz  |
|  79%  |    35 Hz  |
|  80%  |    34 Hz  |
|  81%  |    34 Hz  |
|  82%  |    33 Hz  |
|  83%  |    33 Hz  |
|  84%  |    33 Hz  |
|  85%  |    32 Hz  |
|  86%  |    32 Hz  |
|  87%  |    31 Hz  |
|  88%  |    31 Hz  |
|  89%  |    30 Hz  |
|  90%  |    30 Hz  |
|  91%  |    30 Hz  |
|  92%  |    29 Hz  |
|  93%  |    29 Hz  |
|  94%  |    28 Hz  |
|  95%  |    28 Hz  |
|  96%  |    28 Hz  |
|  97%  |    27 Hz  |
|  98%  |    27 Hz  |
|  99%  |    27 Hz  |
| 100%  |    25 Hz  |

**Super Rapid (240V):**

| Power | Frequency |
|:-----:|:---------:|
| 1-48% |   100 Hz  |
|  49%  |    98 Hz  |
|  50%  |    97 Hz  |
|  51%  |    95 Hz  |
|  52%  |    93 Hz  |
|  53%  |    91 Hz  |
|  54%  |    88 Hz  |
|  55%  |    88 Hz  |
|  56%  |    87 Hz  |
|  57%  |    85 Hz  |
|  58%  |    84 Hz  |
|  59%  |    82 Hz  |
|  60%  |    80 Hz  |
|  61%  |    79 Hz  |
|  62%  |    77 Hz  |
|  63%  |    74 Hz  |
|  64%  |    74 Hz  |
|  65%  |    74 Hz  |
|  66%  |    74 Hz  |
|  67%  |    71 Hz  |
|  68%  |    70 Hz  |
|  69%  |    69 Hz  |
|  70%  |    68 Hz  |
|  71%  |    68 Hz  |
|  72%  |    66 Hz  |
|  73%  |    65 Hz  |
|  74%  |    62 Hz  |
|  75%  |    62 Hz  |
|  76%  |    62 Hz  |
|  77%  |    60 Hz  |
|  78%  |    59 Hz  |
|  79%  |    58 Hz  |
|  80%  |    57 Hz  |
|  81%  |    57 Hz  |
|  82%  |    56 Hz  |
|  83%  |    55 Hz  |
|  84%  |    55 Hz  |
|  85%  |    53 Hz  |
|  86%  |    52 Hz  |
|  87%  |    51 Hz  |
|  88%  |    50 Hz  |
|  89%  |    50 Hz  |
|  90%  |    49 Hz  |
|  91%  |    48 Hz  |
|  92%  |    47 Hz  |
|  93%  |    46 Hz  |
|  94%  |    46 Hz  |
|  95%  |    45 Hz  |
|  96%  |    44 Hz  |
|  97%  |    43 Hz  |
|  98%  |    42 Hz  |
|  99%  |    42 Hz  |
| 100%  |    41 Hz  |

------
The maximum frequency that can be specified for a Super Rapid<sup>2</sup> is determined by the local power supply voltage and current power setting as follows:

**Super Rapid (115V):**

| Power | Frequency |
|:-----:|:---------:|
| 1-37% |    60 Hz  |
|  38%  |    59 Hz  |
|  39%  |    57 Hz  |
|  40%  |    55 Hz  |
|  41%  |    54 Hz  |
|  42%  |    53 Hz  |
|  43%  |    52 Hz  |
|  44%  |    51 Hz  |
|  45%  |    50 Hz  |
|  46%  |    49 Hz  |
|  47%  |    47 Hz  |
|  48%  |    46 Hz  |
|  49%  |    45 Hz  |
|  50%  |    44 Hz  |
|  51%  |    43 Hz  |
|  52%  |    42 Hz  |
|  53%  |    42 Hz  |
|  54%  |    41 Hz  |
|  55%  |    40 Hz  |
|  56%  |    40 Hz  |
|  57%  |    39 Hz  |
|  58%  |    38 Hz  |
|  59%  |    38 Hz  |
|  60%  |    37 Hz  |
|  61%  |    36 Hz  |
|  62%  |    36 Hz  |
|  63%  |    35 Hz  |
|  64%  |    35 Hz  |
|  65%  |    34 Hz  |
|  66%  |    34 Hz  |
|  67%  |    33 Hz  |
|  68%  |    33 Hz  |
|  69%  |    32 Hz  |
|  70%  |    32 Hz  |
|  71%  |    31 Hz  |
|  72%  |    31 Hz  |
|  73%  |    30 Hz  |
|  74%  |    30 Hz  |
|  75%  |    29 Hz  |
|  76%  |    29 Hz  |
|  77%  |    28 Hz  |
|  78%  |    28 Hz  |
|  79%  |    28 Hz  |
|  80%  |    27 Hz  |
|  81%  |    27 Hz  |
|  82%  |    27 Hz  |
|  83%  |    26 Hz  |
|  84%  |    26 Hz  |
|  85%  |    26 Hz  |
|  86%  |    26 Hz  |
|  87%  |    25 Hz  |
|  88%  |    25 Hz  |
|  89%  |    25 Hz  |
|  90%  |    24 Hz  |
|  91%  |    24 Hz  |
|  92%  |    24 Hz  |
|  93%  |    24 Hz  |
|  94%  |    23 Hz  |
|  95%  |    23 Hz  |
|  96%  |    23 Hz  |
|  97%  |    22 Hz  |
|  98%  |    22 Hz  |
|  99%  |    22 Hz  |
| 100%  |    22 Hz  |

**Super Rapid (240V):**

| Power | Frequency |
|:-----:|:---------:|
| 1-30% |   100 Hz  |
|  31%  |    98 Hz  |
|  32%  |    95 Hz  |
|  33%  |    93 Hz  |
|  34%  |    90 Hz  |
|  35%  |    41 Hz  |
|  36%  |    41 Hz  |
|  37%  |    39 Hz  |
|  38%  |    39 Hz  |
|  39%  |    38 Hz  |
|  40%  |    37 Hz  |
|  41%  |    36 Hz  |
|  42%  |    34 Hz  |
|  43%  |    33 Hz  |
|  44%  |    33 Hz  |
|  45%  |    33 Hz  |
|  46%  |    33 Hz  |
|  47%  |    33 Hz  |
|  48%  |    32 Hz  |
|  49%  |    31 Hz  |
|  50%  |    30 Hz  |
|  51%  |    30 Hz  |
|  52%  |    29 Hz  |
|  53%  |    29 Hz  |
|  54%  |    28 Hz  |
|  55%  |    28 Hz  |
|  56%  |    27 Hz  |
|  57%  |    27 Hz  |
|  58%  |    26 Hz  |
|  59%  |    26 Hz  |
|  60%  |    25 Hz  |
|  61%  |    45 Hz  |
|  62%  |    44 Hz  |
|  63%  |    44 Hz  |
|  64%  |    43 Hz  |
|  65%  |    43 Hz  |
|  66%  |    42 Hz  |
|  67%  |    42 Hz  |
|  68%  |    41 Hz  |
|  69%  |    41 Hz  |
|  70%  |    40 Hz  |
|  71%  |    40 Hz  |
|  72%  |    39 Hz  |
|  73%  |    39 Hz  |
|  74%  |    38 Hz  |
|  75%  |    38 Hz  |
|  76%  |    37 Hz  |
|  77%  |    37 Hz  |
|  78%  |    36 Hz  |
|  79%  |    36 Hz  |
|  80%  |    35 Hz  |
|  81%  |    35 Hz  |
|  82%  |    34 Hz  |
|  83%  |    34 Hz  |
|  84%  |    33 Hz  |
|  85%  |    33 Hz  |
|  86%  |    32 Hz  |
|  87%  |    32 Hz  |
|  88%  |    31 Hz  |
|  89%  |    31 Hz  |
|  90%  |    30 Hz  |
|  91%  |    30 Hz  |
|  92%  |    29 Hz  |
|  93%  |    29 Hz  |
|  94%  |    28 Hz  |
|  95%  |    28 Hz  |
|  96%  |    27 Hz  |
|  97%  |    27 Hz  |
|  98%  |    26 Hz  |
|  99%  |    26 Hz  |
| 100%  |    25 Hz  |

------
The maximum frequency that can be specified for a Standard Rapid<sup>2</sup> is determined by the local power supply voltage and current power setting as follows:

**Standard Rapid (115V):**

| Power | Frequency | 
|:-----:|:---------:|
| 1-30% |    36 Hz  |
|  31%  |    35 Hz  |
|  32%  |    35 Hz  |
|  33%  |    34 Hz  |
|  34%  |    33 Hz  |
|  35%  |    32 Hz  |
|  36%  |    32 Hz  |
|  37%  |    31 Hz  |
|  38%  |    30 Hz  |
|  39%  |    29 Hz  |
|  40%  |    28 Hz  |
|  41%  |    28 Hz  |
|  42%  |    27 Hz  |
|  43%  |    26 Hz  |
|  44%  |    26 Hz  |
|  45%  |    25 Hz  |
|  46%  |    25 Hz  |
|  47%  |    24 Hz  |
|  48%  |    24 Hz  |
|  49%  |    23 Hz  |
|  50%  |    23 Hz  |
|  51%  |    22 Hz  |
|  52%  |    22 Hz  |
|  53%  |    21 Hz  |
|  54%  |    21 Hz  |
|  55%  |    21 Hz  |
|  56%  |    20 Hz  |
|  57%  |    20 Hz  |
|  58%  |    19 Hz  |
|  59%  |    19 Hz  |
|  60%  |    19 Hz  |
|  61%  |    18 Hz  |
|  62%  |    18 Hz  |
|  63%  |    18 Hz  |
|  64%  |    18 Hz  |
|  65%  |    17 Hz  |
|  66%  |    17 Hz  |
|  67%  |    17 Hz  |
|  68%  |    16 Hz  |
|  69%  |    16 Hz  |
|  70%  |    16 Hz  |
|  71%  |    16 Hz  |
|  72%  |    16 Hz  |
|  73%  |    15 Hz  |
|  74%  |    15 Hz  |
|  75%  |    15 Hz  |
|  76%  |    15 Hz  |
|  77%  |    14 Hz  |
|  78%  |    14 Hz  |
|  79%  |    14 Hz  |
|  80%  |    14 Hz  |
|  81%  |    14 Hz  |
|  82%  |    13 Hz  |
|  83%  |    13 Hz  |
|  84%  |    13 Hz  |
|  85%  |    13 Hz  |
|  86%  |    13 Hz  |
|  87%  |    12 Hz  |
|  88%  |    12 Hz  |
|  89%  |    12 Hz  |
|  90%  |    12 Hz  |
|  91%  |    12 Hz  |
|  92%  |    12 Hz  |
|  93%  |    12 Hz  |
|  94%  |    12 Hz  |
|  95%  |    11 Hz  |
|  96%  |    11 Hz  |
|  97%  |    11 Hz  |
|  98%  |    11 Hz  |
|  99%  |    11 Hz  |
| 100%  |    11 Hz  |

**Standard Rapid (240V):**

| Power | Frequency | 
|:-----:|:---------:|
| 1-30% |    50 Hz  |
|  31%  |    46 Hz  |
|  32%  |    45 Hz  |
|  33%  |    44 Hz  |
|  34%  |    42 Hz  |
|  35%  |    41 Hz  |
|  36%  |    41 Hz  |
|  37%  |    39 Hz  |
|  38%  |    39 Hz  |
|  39%  |    38 Hz  |
|  40%  |    37 Hz  |
|  41%  |    36 Hz  |
|  42%  |    34 Hz  |
|  43%  |    33 Hz  |
|  44%  |    33 Hz  |
|  45%  |    33 Hz  |
|  46%  |    33 Hz  |
|  47%  |    33 Hz  |
|  48%  |    32 Hz  |
|  49%  |    31 Hz  |
|  50%  |    30 Hz  |
|  51%  |    30 Hz  |
|  52%  |    29 Hz  |
|  53%  |    29 Hz  |
|  54%  |    28 Hz  |
|  55%  |    28 Hz  |
|  56%  |    27 Hz  |
|  57%  |    27 Hz  |
|  58%  |    26 Hz  |
|  59%  |    26 Hz  |
|  60%  |    25 Hz  |
|  61%  |    25 Hz  |
|  62%  |    24 Hz  |
|  63%  |    24 Hz  |
|  64%  |    23 Hz  |
|  65%  |    23 Hz  |
|  66%  |    22 Hz  |
|  67%  |    22 Hz  |
|  68%  |    21 Hz  |
|  69%  |    21 Hz  |
|  70%  |    20 Hz  |
|  71%  |    20 Hz  |
|  72%  |    20 Hz  |
|  73%  |    20 Hz  |
|  74%  |    19 Hz  |
|  75%  |    19 Hz  |
|  76%  |    19 Hz  |
|  77%  |    19 Hz  |
|  78%  |    19 Hz  |
|  79%  |    18 Hz  |
|  80%  |    18 Hz  |
|  81%  |    18 Hz  |
|  82%  |    18 Hz  |
|  83%  |    18 Hz  |
|  84%  |    18 Hz  |
|  85%  |    17 Hz  |
|  86%  |    17 Hz  |
|  87%  |    17 Hz  |
|  88%  |    17 Hz  |
|  89%  |    17 Hz  |
|  90%  |    17 Hz  |
|  91%  |    17 Hz  |
|  92%  |    16 Hz  |
|  93%  |    16 Hz  |
|  94%  |    16 Hz  |
|  95%  |    16 Hz  |
|  96%  |    16 Hz  |
|  97%  |    16 Hz  |
|  98%  |    15 Hz  |
|  99%  |    15 Hz  |
| 100%  |    15 Hz  |