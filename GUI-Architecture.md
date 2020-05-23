# PYRPL GUI Architecture

`pyrpl` makes extensive use of metaprogramming to semi-automatically build a GUI
based on the PyQt framework.

## Adding a new module to the GUI
Adding a new module to the GUI is non trivial and requires numerous changes and
additions all over the `pyrpl` package. The changes can be grouped by the
subpackages (directories) they reside in.

### Hardware Module
To access the RedPitaya directly using the memory mapped interface, 
