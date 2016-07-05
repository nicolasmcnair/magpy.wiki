The `magstim.Magstim` class is used to control 200<sup>2</sup> Magstim stimulators, and also acts as the parent class for the sub-classes that control BiStim<sup>2</sup> and Rapid<sup>2</sup> stimulators. This means that it can effect limited control over BiStim<sup>2</sup> and Rapid<sup>2</sup> units, however some functionality will not be able to be accessed and most return values (including confirmation of commands) will be invalid.

<a name="init"></a>
#### Initialising

To create a Magstim object you need to supply the address for the serial port. Usually this is 'COM1':

```
myMagstim = magstim.Magstim('COM1')
```

This also creates two additional Python processes; one for the purposes of directly controlling the serial port and another for maintaining constant contact with the Magstim. To begin sending commands to the Magstim, and start the additional Python processes, you must first call: `connect()`.

<a name="connect"></a>
#### Connecting

This establishes remote control over the Magstim, and starts the additional processes for controlling the serial port and maintaining constant communication with the Magstim.

```
myMagstim.connect()
```

<a name="status"></a>
#### Magstim Status

To get the status of the magstim you can call:

```
myMagstim.getStatus()
```

This returns a tuple. If the Magstim reported the command was executed succesfully, the first entry in the tuple is a Boolean with a value of True while the second is a dict with the key `'instr'` containing the following keys:

>'standby':       1 if the stimulator is in standy, 0 otherwise

>'armed':         1 if the stimulator is armed, 0 if disarmed

>'ready':         1 if the stimulator is ready, 0 otherwise

>'coil_present':  1 if a coil is detected, 0 otherwise

>'replace_coil':  1 if the coil needs to be replace (e.g., if it has over-heated), 0 otherwise

>'error_present': 1 if an error has been detected, 0 otherwise

>'error_type':    1 if error is fatal, 0 if error is non-fatal (only relevant if error_present is 1)

>'remote_status': 1 if remote control has been established, 0 otherwise

If there was an error in executing the command, the first item will be a Boolean with a value of False and the second item will be a string providing an error message.

<a name="param"></a>
#### Magstim Parameters

To get the stimulation parameters (i.e., power intensity) of the magstim you can call:

```
myMagstim.getParameters()
```

This returns a tuple. If the Magstim reported the command was executed succesfully, the first entry in the tuple is a Boolean with a value of True while the second is a dict with the key `'magstim_param'` containing the following key:

>'power': the current power setting of the Magstim

If there was an error in executing the command, the first item will be a Boolean with a value of False and the second item will be a string providing an error message.

<a name="temp"></a>
#### Coil Temperature

To get the temperature of the coil, call:

```
myMagstim.getTemperature()
```

This returns a tuple. If the Magstim reported the command was executed succesfully, the first entry in the tuple is a Boolean with a value of True while the second is a dict with the key `'magstim_param'` containing the following key:

>'coil1_temp': the current temperature of 1st coil winding

>'coil2_temp': the current temperature of 2nd coil winding

Note that coil1 and coil2 refer to the two windings in a figure-8 double coil. I'm unsure what the exact return values you would get from a single coil would be.

If there was an error in executing the command, the first item will be a Boolean with a value of False and the second item will be a string providing an error message.