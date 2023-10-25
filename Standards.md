# Coding Style
* Everything **small**, **constants** in **caps**
* Syntactic **indentation**
* Variable names "<mod>_<port>" in instantiation and just "<port>" inside module
* **Vectors** [x:y] "from x downto y" (x >= y)
* **Short forms** for reset 🠖 rst, clock 🠖 clk, reference 🠖 ref
* **Types** only if necessary
* **Lowactive** is represented in variable name by underscore "_" caharacter at the end, not use "_n"
* "**begin**" always at end of first line of block, not at begin of second line
* Module structure (guideline only, can be reordered for better organization)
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
* Package structure (guideline only, can be reordered for better organization)
    1. types
    2. parameters
    3. functions