## Development board
* ter**asIC**® DE10-Lite Development Board ([Resources](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=1021&PartNo=4))

with
* Altera® **MAX** 10 `10M50DAF484C7G` FPGA

## Toolchain
* Intel® Quartus® Prime Lite Edition Design Software ([Download](https://www.intel.com/content/www/us/en/products/details/fpga/development-tools/quartus-prime/resource.html)) Project using version 22.1.1
    * Download Lite Edition newest Version for correct OS
    * Run installer
    * Configure (Tools > Options)
        * EDA-Tools add Modelsim directory containing binaries
        * Preferred text editor > custom > `code --goto %f:%l`
* ModelSim-Intel® FPGAs Standard Edition Software ([Download](https://www.intel.com/content/www/us/en/software-kit/750666/modelsim-intel-fpgas-standard-edition-software-version-20-1-1.html?)) Project using version 20.1.1.720
    * Download for correct OS
    * Run installer
    * Choose starter edition (no license required)
* Note: ModelSim is not included in Quartus since version 22. Will be replaced with QuestaSim once officially released
* HTerm
* VSCode (Visual Studio Code)
    * [Verilog-HDL/SystemVerilog/Bluespec SystemVerilog](https://marketplace.visualstudio.com/items?itemName=mshr-h.VerilogHDL) plugin by [Masahiro Hiramori](https://marketplace.visualstudio.com/publishers/mshr-h)

## Code
* SystemVerilog 2005+ Standard

## MARVIN
* 16-Bit System

## VGA
* [VESA and Industry Standards and Guidelines for Computer Display Monitor Timing (DMT) Version 1.0, Rev. 13](https://glenwing.github.io/docs/VESA-DMT-1.13.pdf)