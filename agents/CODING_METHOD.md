### FITS File I/O

In general, you can directly use the Table class to read FITS files, and subsequent operations can also be performed using the Table class: 

``` python 
from astropy.table import Table
import numpy as np 
t = Τable.read('example.fits', memmap = True)
# Subsequent operations can be done using the Table class
# cut to subsample 
t = t[t['Z_SRC'] > 0] 
# do some calculate 
hist, xedges, yedges = np.histogram2d(t['x'], t['y'], bins=10)
```

If the data file is very large but only a few columns are needed, you can use the following approach:

``` python 
from astropy.io import fits

data, header = fits.getdata('example.fits', ext=1, header=True, memmap = True)
x = data['x']
y = data['y']
```