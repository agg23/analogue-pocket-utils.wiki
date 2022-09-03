Quartus can be somewhat tempermental, and I would recommend using it only for building projects and the tooling it provides; use some external editor like Visual Studio Code.

## Common Problems

### Megafunction versioning

If you are using a newer version of Quartus (latest is v21.1), you may run into problems with various Megafunctions (particularly the PLL) when you try to open it to edit:

```
Megafunction PLL Intel FPGA IP v21.1 is not listed in any 
wizard.lst file in the specified library path(s).Wizard launch aborted
```

To fix this, you can edit the `wizard.lst` to include the version of Quartus you are using. For me, this file is at `C:\intelFPGA_lite\21.1\ip\altera\altera_pll\pll_wizard.lst`.

## SignalTap

SignalTap is the on device debugging tool provided as a part of Quartus. Using an Intel-approved USB blaster ([you can buy one from DigiKey](https://www.digikey.com/en/products/detail/terasic-inc/P0302/2003484)), you can inspect the value of nets at certain times in operation, triggered from a configurable state change.

[![A crash course in SignalTap](https://img.youtube.com/vi/n_UREw0qHso/0.jpg)](https://www.youtube.com/watch?v=n_UREw0qHso)

[Learn more about SignalTap](https://www.youtube.com/watch?v=n_UREw0qHso)

## TimeQuest Timing Analysis

Allows you to inspect timing reports and generate additional ones.

### Design doesn't pass timing

If your design doesn't pass timing, you can use Timing Analysis to show possible solutions to your timing issue. This can be found at the bottom of the list, under `Macros/Report Timing Closure Recommendations`. If you look at the main page of Quartus where it shows the "Compilation Report", you should be able to expand the timing analysis section and click on individual nets that are red (didn't meet timing). That should fill in the dialog in TimeQuest, allowing you to see the recommendations.

### Clock doesn't pass timing

TODO: It's currently unclear to me what causes this and what ill effects may occur. Make sure any clocks you have are present in the `core_constraints.sdc`, which Quartus uses to properly manage timing across your project.

```
set_clock_groups -asynchronous \
 -group { bridge_spiclk } \
 -group { clk_74a } \
 -group { clk_74b } \
 -group { ic|mp1|mf_pllbase_inst|altera_pll_i|general[0].gpll~PLL_OUTPUT_COUNTER|divclk } \
 -group { ic|mp1|mf_pllbase_inst|altera_pll_i|general[1].gpll~PLL_OUTPUT_COUNTER|divclk } \
 -group { ic|mp1|mf_pllbase_inst|altera_pll_i|general[2].gpll~PLL_OUTPUT_COUNTER|divclk } \
 -group { ic|mp1|mf_pllbase_inst|altera_pll_i|general[3].gpll~PLL_OUTPUT_COUNTER|divclk } 
```