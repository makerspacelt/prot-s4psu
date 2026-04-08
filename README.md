<a href="LICENSE"><img src="https://badgen.net/badge/Open Source/Hardware" /></a>
<a href="https://www.kicad.org/"><img src="https://badgen.net/badge/Made with/KiCAD" /></a>
---
![PCB 3d main](gen/img_pcb_3d_main.png)


## About

This device is intended to protect PSU from damage due to reverse polarity
in case of one PSU turns off in series PSU configuration.

Basic target features:

* 2 ~ 4 PSUs in series
* 24 ~ 90V total voltage
* 12 ~ 48V per PSU
* 25A continuous operation with less then 3W total power dissipation


Dev NOTE: before commit, run `./kibot.sh` to regenerate documentation, bom, gerbers and other assets.

* [schematics.pdf](gen/schematics.pdf)
* [pcb.pdf with dimensions](gen/pcb.pdf)
* [ibom.html](gen/single/ibom.html)


<img src="gen/img_pcb_2d_front_bare.jpg" width="19%" align="left" />
<img src="gen/img_pcb_2d_back_bare.jpg" width="19%" align="left" />
<img src="gen/img_pcb_3d_front.png" width="19%" align="left" />


---




