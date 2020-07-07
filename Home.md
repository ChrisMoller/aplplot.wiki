![Animated plot](https://github.com/ChrisMoller/aplplot/tree/master/video/sine.gif)
Welcome to the aplplot wiki!

aplplot is a library extension of GNU APL, providing 2D and 3D visualisation capability.  It's based on the PLplot package and presently provides capabilities for:

* Vector vs index plots with multiple curves.
* Complex vector vs index plots.
* X-Y plots with multiple curves.

x and y axes may be on logarithmic scales and titling and labelling capabilities are provided.  Other capabilities will be added as time goes on.

A few example images:

![sine and cosine](http://mollerware.com/images/sincos1.svg)

![Product of sine and cosine curves](http://mollerware.com/images/product.png)

![Logarithmic plot of 2^x](http://mollerware.com/images/log.png)

![Lissajous plot of sin(2x) vs cos(x)](http://mollerware.com/images/lis0.png)

![Lissajous plot of cos(x) vs sin(2x)](http://mollerware.com/images/lissa1.png)

![Complex vector](http://mollerware.com/images/complex.png)

![polar plot](http://mollerware.com/images/polar.png)

These examples were produced by the following APL program:

*       ∇plotfile[⎕]∇
* [0] plotfile;c;s;p;q
* [1] c←2○(⍳128)÷6
* [2] s←1○2×(⍳128)÷6
* [3] 'xy' plot ''
* [4] 'bgwhite; xcol 1; tlabel "Lissajous axis 1"; dest png; file "lissa1.png"' plot ⍉2 128⍴s,c
* [5] 'xcol 0; tlabel "Lissajous axis 0"; dest pdf; file "lissa0.pdf"' plot ⍉2 128⍴s,c
* [6] 'both; background 100 100 255;xcol -1; tlabel "sin and cos"; dest svg; file "sincos.svg"' plot ⍉2 128⍴s,c
* [7] p ←s×c
* [8] 'lines; tlabel "Product of sin and cos"; dest ps; file "product.ps"' plot p
* [9] 'both; ylog on; tlabel "y = 2^x"; dest eps; file "log.eps"' plot 2⋆((⍳100)÷10)
* [10] 'lines; ylog off' plot ''
* [11] s←1○(⍳128)÷6
* [12] q←c+s×0J1
* [13] 'bgblack; tlabel "Complex vector"; dest png; file "complex.png"' plot q
* [14] 'tlabel "Polar plot"; polar; degrees; dest png; file "polar.png"' plot ⍳360
* [15] 'dest screen' plot ''
* [16] 'reset' plot ''

![Animated plot](https://github.com/ChrisMoller/aplplot/tree/master/video/sine.gif)

This was created with a C driver and a shell script:

#include <stdio.h>
#include <stdlib.h>
           
int
main (int ac, char *av[])
{
  if (ac < 1) return 1;
  int c = atoi (av[1]);
  int i;
#define BFR_SZ 256
  char bfr[BFR_SZ];
  for (i = 0; i < c; i++) {
    snprintf (bfr, BFR_SZ,
              "apl --LX \"z←'libaplplot.so' ⎕FX 'plot'\" --eval \"z←'bgblack; file frame%04d.png' plot 2○(%d+⍳128)÷6\"", i,i);
    int rc = system (bfr);
    fprintf (stderr, "%d\n", i);
  }
}

#!/bin/sh
  
rm -f *.avi *.png *.mkv *.gif

./animate 112
ffmpeg -framerate 20 -i frame%04d.png sine.gif
