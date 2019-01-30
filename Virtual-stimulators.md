N.B. This feature is available only in 1.1. Versions 1.2.0b1, 1.1.1, and 1.1.2 should have this functionality added soon.

MagPy features the ability to connect to a 'virtual' stimulator. This is intended to enable testing of MagPy code without having to be physically connected to a Magstim stimulator. Ideally, this should allow said code to then be taken and used in an experimental laboratory setting without requiring any rewriting.

To connect to a virtual stimulator, simply call the appropriate class constructor (`magstim.Magstim`, `magstim.BiStim`, or `magstim.Rapid`) but pass the port address as `'virtual'`. E.g., `myMagstim = magstim.Magstim('virtual')`.

Once created, the virtual stimulator will function in all respects like a real stimulator. This includes enforcing stimulator functionality such as the delay between arming the stimulator and being ready to fire, adhering to the maximum firing rate for the set intensity, etc.