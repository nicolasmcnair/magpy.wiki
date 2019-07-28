The `magstim.Magstim` class is used to control 200<sup>2</sup> Magstim stimulators, and also acts as the parent class for the sub-classes that control BiStim<sup>2</sup> and Rapid<sup>2</sup> stimulators. This means that it can effect limited control over BiStim<sup>2</sup> and Rapid<sup>2</sup> units, however some functionality will not be able to be accessed and most return values (including confirmation of commands) will be invalid.

<a name="init"></a>
#### Initialising

To create a Magstim object you need to supply the address for the serial port. Usually this is 'COM1' or similar:

```
myMagstim = magstim.Magstim('COM1')
```

This also creates two additional Python processes; one for the purposes of directly controlling the serial port and another for maintaining constant contact with the Magstim. To begin sending commands to the Magstim, and start the additional Python processes, you must first call: `connect()`.

Throughout this wiki, the object name "myMagstim" is used as a placeholder for the `magstim` object created when initialising.

<a name="connect"></a>
#### Connecting

This establishes remote control over the Magstim, and starts the additional processes for controlling the serial port and maintaining constant communication with the Magstim.

```
myMagstim.connect()
```

Note that the Magstim class also provides a method for explicitly enabling/disabling remote control of the Magstim, however usually this would not need to be called directly:

```
myMagstim.remoteControl(enable, receipt=False)
```

The argument `enable` is a Boolean with a value of `True` to enable remote control and `False` to disable control. To request confirmation of executing the command as well as the current Magstim status, set the `receipt` argument to `True`. When `False` (default) the return value is `None`.

If the Magstim reported the command was executed successfully, the first entry in the tuple is an integer (indicating the error status) with a value of 0 while the second is a dict with the key `'instr'` (see instrument status under [Magstim Status and Parameters](#param) below for details). If there was an error in executing the command, the first item will be a integer with a value of 1 or greater (the particular value indicating the type of error) and the second item will be a string providing an error message.

<a name="disconnect"></a>
#### Disconnecting

This disables remote control of the Magstim, and stops the additional processes that were created for controlling the serial port and maintaining contact with the Magstim. It also relinquishes ownership of the serial port.

```
myMagstim.disconnect()
```

<a name="param"></a>
#### Magstim Status and Parameters

To get the current instrument status and stimulation parameters of the Magstim unit you can call:

```
myMagstim.getParameters()
```

This returns a tuple. If the Magstim reported the command was executed successfully, the first entry in the tuple is an integer with a value of 0 while the second is a dict with the keys `'instr'` (instrument status) and `'magstim_param'` (stimulation parameters). The dict `'instr'` contains the following keys:

>'standby':       1 if the stimulator is in standby, 0 otherwise

>'armed':         1 if the stimulator is armed, 0 if disarmed

>'ready':         1 if the stimulator is ready, 0 otherwise

>'coilPresent':  1 if a coil is detected, 0 otherwise

>'replaceCoil':  1 if the coil needs to be replace (e.g., if it has over-heated), 0 otherwise

>'errorPresent': 1 if an error has been detected, 0 otherwise

>'errorType':    1 if error is fatal, 0 if error is non-fatal (only relevant if error_present is 1)

>'remoteStatus': 1 if remote control has been established, 0 otherwise

The dict `'magstim_param'` contains the following key:

>'power': the current power setting of the Magstim

If there was an error in executing the command, the first item will be an integer with a value of 1 or greater and the second item will be a string providing an error message.

<a name="temp"></a>
#### Coil Temperature

To get the temperature of the coil, call:

```
myMagstim.getTemperature()
```

This returns a tuple. If the Magstim reported the command was executed successfully, the first entry in the tuple is an integer with a value of 0 while the second is a dict with the key `'magstim_temp'` containing the following key:

>'coil1Temp': the current temperature of 1st coil winding

>'coil2Temp': the current temperature of 2nd coil winding

Note that coil1 and coil2 refer to the two windings in a figure-8 double coil. I'm unsure what the exact return values you would get from a single coil would be.

If there was an error in executing the command, the first item will be an integer with a value of 1 or greater and the second item will be a string providing an error message.

<a name="power"></a>
#### Set Power

To change the stimulation intensity, call:

```
myMagstim.setPower(newPower, receipt=False, delay=False)
```

The argument `newPower` is an int with a value of 0-100 relating to the maximum stimulator output. To request confirmation of executing the command as well as the current Magstim status (see instrument status under [Magstim Status and Parameters](#param) above), set the `receipt` argument to `True`. When `False` (default) the return value is `None`. 

Note that you must allow the Magstim 100 ms per unit drop in power, or 10 ms per unit increase in power. To enforce this delay, set the argument `delay` to `True` (default is `False`).

Note also that the current power level dictates the maximum firing rate for the stimulator: 1/2s at 0-49% MSO; 1/3s at 50-79% MSO; and 1/4s at 80-100% MSO.

<a name="arm"></a>
#### Arming and Disarming

To arm the stimulator, call:

```
myMagstim.arm(receipt=False, delay=False)
```

To request confirmation of executing the command as well as the current Magstim status (see instrument status under [Magstim Status and Parameters()](#param) above), set the `receipt` argument to `True`. When `False` (default) the return value is `None`. 

Note that you must allow around 1 s for the stimulator to arm. To enforce a 1s delay, set the argument `delay` to `True` (default is `False`).

To disarm the stimulator, call:

```
myMagstim.disarm(receipt=False)
```

The `receipt` argument is handled identically as when arming the stimulator (above).

<a name="isundercontrol"></a>
#### Checking Remote Control Status

New in 1.2+. A helper function to determine whether the Magstim unit is currently under Remote Control. Call `isUnderControl()` to receive a boolean of this state.

<a name="isarmed"></a>
#### Checking Armed Status

New in 1.2+. A helper function to determine whether the Magstim unit is currently Armed. Call `isArmed()` to receive a boolean of this state.

<a name="isreadytofire"></a>
#### Checking Ready To Fire Status

New in 1.2+. A helper function to determine whether the Magstim unit is currently Ready to fire. Call `isReadyToFire()` to receive a boolean of this state.

<a name="fire"></a>
#### Firing the Stimulator

MagPy provides two methods for triggering a TMS pulse in the stimulator. The first uses standard serial communication:

```
myMagstim.fire(receipt=False)
```

The stimulator must be currently armed in order for a pulse to occur. To request confirmation of executing the command as well as the current Magstim status (see instrument status under [Magstim Status and Parameters](#param) above), set the `receipt` argument to `True`. When `False` (default) the return value is `None`. 

The delay between sending the fire command and actually eliciting the TMS pulse will vary between systems. Based on testing, on a Rapid<sup>2</sup> system the delay will usually be between 4.5 and 6 ms while on a 200<sup>2</sup> or BiStim<sup>2</sup> system it will usually be between 7 and 8.5 ms.

The second method requires the computer to be connected to the Magstim using the [[QuickFire serial cable|The Serial Cable]]. This allows fast triggering of TMS pulses by switching the state of the RTS control pin. Before starting the actual experiment, it is a good idea to initialise QuickFire. To do this call:

```
myMagstim.resetQuickFire()
```

Then to trigger the pulse, call:

```
myMagstim.quickFire()
```

The delay between calling `quickFire()` and eliciting the TMS pulse should be around 500 microseconds. Note that you must reset the RTS pin by calling `resetQuickFire()` before another pulse can be generated the same way. However, you will need to leave a small delay (at least 10 microseconds) between calling quickFire and then call resetQuickFire - otherwise the TTL signal may not register. 

<a name="accuracy"></a>
##### A Note on Ensuring Accurate Timing of TMS Pulses
When MagPy creates the Magstim object, it also creates a process that is responsible for maintaining frequent contact with the Magstim (polling twice every second). This is necessary, otherwise the Magstim will disarm (if armed) and disable remote control. This contact involves sending a `remoteControl()` command to the Magstim. Because of this, it is possible for a time-sensitive command (i.e., to fire) to be sent to the Magstim while the serial port is currently processing one of these polling commands - resulting in a delay of up to 10-15 ms.

In order to prevent this from happening, you need to create a time window of privileged access to the serial port. This is done by 'poking' the Magstim prior to sending the time-sensitive command. This resets the timer on the polling process to 500 ms; ensuring for that amount of time the serial port will be free to process commands as soon as they are received. To do this, call: 

```
myMagstim.poke(silent=False)
```

The argument `silent` determines whether a command is sent to the Magstim when resetting the polling process. If `False` (default), a call to enable remote control is sent. If `True` no command is sent. When using `quickFire()` it is recommended that `silent` is left as `False`. This is because triggering a pulse via the TTL+ pin does **not** constitute a command in terms of maintaining contact. If the polling process was reset just prior to it sending one of its regular communications, it is possible that some variable delay might place the next poll beyond 1 s from the previous one.

Note also, while poking creates a 500 ms time window to access the serial port uncontested, you must allow a certain amount of time for any current commands (including the poke command itself, unless `silent` is `True`) to finish processing. Therefore, the poke needs to occur a certain minimum time prior to firing. Conservatively speaking, approximately ~50 ms should be more than adequate; ~25 ms if ‘silently’ poking:

```
myMagstim.poke()
time.sleep(0.05)
myMagstim.quickFire()
```