# Coding Style
## Syntactical code formatting
### Indentation
* Syntactic **indentation**
### Code blocks
* "**begin**" always at end of first line of block, not at begin of second line
### Module structure (guideline only, can be reordered for better organization)
1. parameters
2. ports
    1. inputs
    2. inouts
    3. outputs
3. types
4. parameters
5. registers
6. wires
7. processes
8. assignments
### Package structure (guideline only, can be reordered for better organization)
1. types
2. parameters
3. functions
## Naming
* Variable names "<mod>_<port>" in instantiation and just "<port>" inside module
### Short forms
* **Short forms** for reset 🠖 rst, clock 🠖 clk, reference 🠖 ref
### Capitalization
* Everything **small**, **constants** in **caps**
### Lowactivity
* **Lowactivity** is represented in variable name by underscore "_" caharacter at the end, not use "_n"
## Vector ranges
* **Vectors** [x:y] "from x downto y" (x >= y)
## Types
* **Types** only if necessary
# Folder structure (**alpha**)
* Project
    * src (saucecode)
        * _tl-module_
        * utils (utility modules (can be used anywhere), specialized modules 🠗)
        * vga
        * cpu
            * cu
            * alu
        * ram
        * usb
    * qsys (Platform designer files)
    * quartus (Quartus files)
    * modelsim (Modelsim file)