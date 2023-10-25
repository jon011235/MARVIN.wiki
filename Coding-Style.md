Currently discussed by [this issue](https://github.com/jon011235/MARVIN/issues/8)

## The Coding style of the MARVIN project

Reset Signal name: reset

File header:
```
//////////////////////////////////////////////////////////////////////
// Project : MARVIN/VGA
// Module  : toplevel_debug
// Description: pass debug data to the FPGA
//
// Authors : Mattis Levin Hänsel
//
//////////////////////////////////////////////////////////////////////
```

#### Register coding styles
Constants in UPPER CASE
Variables in snake_case

#### Repository structure
src containing subfolders for each part of the project
utility containing a folder for the necessary quartus files and one for the necessary modelsim files