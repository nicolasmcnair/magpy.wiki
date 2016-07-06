To begin using MagPy, you must first place it somewhere on the Python path. This will allow MagPy to be imported from any project using: 

```
import magpy
```

or

```
from magpy import magstim
```

Alternatively, you can place the individual source files (magstim.py and misc.py) into the same directory as your script and call:

```
import magstim
```

Throughout this wiki, it is assumed you have used `from magpy import magstim` (or `import magstim`). If you use `import magpy`, you will need to prefix all calls with `magpy.`.