Welcome to the aplplot wiki!

aplplot is a library extension of GNU APL, providing 2D and 3D visualisation capability.  It's based on the PLplot package and presently provides capabilities for:

* Vector vs index plots with multiple curves.
* Complex vector vs index plots.
* X-Y plots with multiple curves.

x and y axes may be on logarithmic scales and titling and labelling capabilities are provided.  Other capabilities will be added as time goes on.

A few example images:

![Sine and cosine curves](http://mollerware.com/images/sincos.png)

![Product of sine and cosine curves](http://mollerware.com/images/product.png)

![Logarithmic plot of 2^x](http://mollerware.com/images/log.png)

![Lissajous plot of sin(2x) vs cos(x)](http://mollerware.com/images/lis0.png)

![Lissajous plot of cos(x) vs sin(2x)](http://mollerware.com/images/lis1.png)

These examples were produced by the following APL program:

* [0] plotsincos;c;s;p;q
* [1] c←2○(⍳128)÷6
* [2] s←1○2×(⍳128)÷6
* [3] 'xcol 1; tlabel "Lissajous axis 1"' plot ⍉2 128⍴s,c
* [4] 'xcol 0; tlabel "Lissajous axis 0"' plot ⍉2 128⍴s,c
* [5] 'xcol -1; tlabel "sin and cos"' plot ⍉2 128⍴s,c
* [6] p   s×c
* [7] 'tlabel "Product of sin and cos"' plot p
* [8] 'ylog on; tlabel "y = 2^x"' plot 2⋆((⍳100)÷10)
* [9] 'ylog off' plot ''