This is a collection of information I've learned as a complete beginner to HDLs and FPGA development, specifically focused on developing and porting cores to the Analogue Pocket.

If you're new here, see [Getting Started](Getting-Started)

# Hardware

## FPGAs
Main FPGA:

* Cyclone V: 5CEBA4F23C8 ([Device overview](https://www.intel.com/content/www/us/en/docs/programmable/683694/current/cyclone-v-device-overview.html))
* 18480 ALMs
* Memory
  * 3,380 Kb of M10K
  * 303 Kb of MLAB
  * Results in 3,153,920 bits of BRAM (394,240 bytes)
* 66 DSP blocks

Secondary FPGA:

This is for Analogue's use only, but if you're curious...

* Cyclone 10: 10CL016YU256C8G ([Device overview](https://www.mouser.com/datasheet/2/612/INTL_S_A0009734898_1-2573684.pdf))

## Screen

3.5in 1600x1440 LCD

Rumored to be the Valve Index display, which means the screen itself can hit 144Hz. This does not mean the Pocket has the hardware to reach that refresh rate.

# See also

* [APF Documentation](https://www.analogue.co/developer/docs/overview)
* [MiSTer Developer Reference](https://mister-devel.github.io/MkDocs_MiSTer/developer/porting/)
* [List of MiSTer cores](https://github.com/MiSTer-devel/Main_MiSTer/wiki/Arcade-Cores-List)