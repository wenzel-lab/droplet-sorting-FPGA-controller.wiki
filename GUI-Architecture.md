# PYRPL GUI Architecture

`pyrpl` makes extensive use of metaprogramming to semi-automatically build a GUI
based on the PyQt framework.

## Adding a new module to the GUI
Adding a new module to the GUI is non trivial and requires numerous changes and
additions all over the `pyrpl` package. The changes can be grouped by the
subpackages (directories) they reside in.

#### Checklist
- Hardware module added to `pyrpl/hardware_modules/`
    - added hardware module as its own python module
        - implemented `addr_base`, `name`, `_widget_class`, `_gui_attributes` and `_setup_attributes` class attributes
    - class added to `hardware_modules` subpackage `__init__.py`
    
- Widget added to `pyrpl/widgets/module_widgets`
    - added manager widget to `module_manager_widget.py`
    - added widget as its own module
    - added manager widget and widget classes to `module_widgets` subpackage `__init__.py`

- Software module added to `pyrpl/software_modules`
    - added module manager class to `module_managers.py`
        - implemented `_widget_class`
        - typically the same name as the hardware module class with a plural "s" in the end
    - added moudule manager class to `software_modules` subpackage `__init__.py`
    
- added module manager class name to the `soft_mod_names` in `pyrpl/pyrpl.py`
- added hardware module class to the `cls_modules` in `pyrpl/redpitaya.py`

For reference on how the changes are implemented, the `pyrpl` master branch can
be compared with my fork.
```bash
cd pyrpl-fads
git diff upstream/master open_fpga_fads
```
    
    
### Hardware Module
To access the RedPitaya directly using the memory mapped interface from the GUI,
the following class attributes have to be implemented

| Attribute           | Description                                                                                              |
| ------------------- | -------------------------------------------------------------------------------------------------------- |
| `addr_base`         | Base address for the module e.g. 0x40600000 for FADS                                                     |
| `name`              | Name for the module (used for metaprogramming)                                                           |
| `_widget_class`     | The GUI widget class defined in `widgets.module_widgets`                                                 |
| `_gui_attributes`   | List of the names of the attributes/properties that should be displayed in the GUI                       |
| `_setup_attributes` | List of the names of the attributes/properties that should be set up (default: same as `_gui_attributes` |

#### Memory mapped registers

