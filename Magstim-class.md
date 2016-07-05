The `magstim.Magstim` class is used to control 200<sup>2</sup> Magstim stimulators, and also acts as the parent class for the sub-classes that control BiStim<sup>2</sup> and Rapid<sup>2</sup> stimulators. This means that it can effect limited control over BiStim<sup>2</sup> and Rapid<sup>2</sup> units, however some functionality will not be able to be accessed and most return values (including confirmation of commands) will be invalid.

<a name="init"></a>
#### Initialising

To create a Magstim object you need to supply the address for the serial port. Usually this is 'COM1':

```
myMagstim = magstim.Magstim('COM1')
```

