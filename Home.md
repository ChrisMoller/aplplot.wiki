Welcome to the aplplot wiki!

aplplot is a library extension of GNU APL, providing 2D and 3D visualisation capability.  It's based on the PLplot package and presently provides capabilities for:

* Vector vs index plots with multiple curves.
* Complex vector vs index plots.
* X-Y plots with multiple curves.

x and y axes may be on logarithmic scales and titling and labelling capabilities are provided.  Other capabilities will be added as time goes on.

A few example images:

![sine and cosine curves](http://mollerware.com/images/sincos.svg)

![Product of sine and cosine curves](http://mollerware.com/images/product.png)

![Logarithmic plot of 2^x](http://mollerware.com/images/log.png)

![Lissajous plot of sin(2x) vs cos(x)](http://mollerware.com/images/lis0.png)

![Lissajous plot of cos(x) vs sin(2x)](http://mollerware.com/images/lissa1.png)

![Complex vector](http://mollerware.com/images/complex.png)

These examples were produced by the following APL program:

* plotsincos;c;s;p;q
* c←2○(⍳128)÷6
* s←1○2×(⍳128)÷6
* 'xcol 1; tlabel "Lissajous axis 1"; dest png; file "lissa1.png"' plot ⍉2 128⍴s,c
* 'xcol 0; tlabel "Lissajous axis 0"; dest pdf; file "lissa0.pdf"' plot ⍉2 128⍴s,c
* 'xcol -1; tlabel "sin and cos"; dest svg; file "sincos.svg"' plot ⍉2 128⍴s,c
* p ←s×c
* 'tlabel "Product of sin and cos"; dest ps; file "product.ps"' plot p
* 'ylog on; tlabel "y = 2^x"; dest eps; file "log.eps"' plot 2⋆((⍳100)÷10)
* 'ylog off' plot ''
* s←1○(⍳128)÷6
* q←c+s×0J1
* 'tlabel "Complex vector"; dest png; file "complex.png"' plot q