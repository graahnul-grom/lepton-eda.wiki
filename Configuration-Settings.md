## Introduction

This document describes the new-style configuration system. Settings are stored
in `geda.conf` ini-like files and can be accessed using `lepton-cli` utility
invoked with `config` command.
Previously `lepton-cli` utility was named `gaf` and its description can be
found on `geda-gaf` [wiki page](http://wiki.geda-project.org/geda:gaf_utility).
See also `man lepton-cli`.

## Overview


## Configuration settings for tools in the Lepton EDA suite

### 1. lepton-schematic

`[schematic.gui]` group:

* `use-docks`
  * type: boolean
  * default value: `true`
  * How to display widgets: as dialogs (`false`) or inside the dock widgets (`true`).

* `use-tabs`
  * type: boolean
  * default value: `false`
  * Whether to use tabbed GUI: display each schematic in its own tab
    within GtkNotebook widget.


`[schematic.tabs]` group:

* `show-close-button`
  * type: boolean
  * default value: `true`
  * Whether to show "close" button on each tab.

* `show-up-button`
  * type: boolean
  * default value: `true`
  * Whether to show "hierarchy up" button on each tab.


`[schematic.undo]` group:

* `modify-viewport`
  * type: boolean
  * default value: `false`
  * Allow undo/redo operations to change pan and zoom.


`[schematic.log-window]` group:

* `font`
  * type: string
  * default value: `""` (empty string)
  * Custom font for the log window (e.g. `"Monospace 10"`).


`[gschem]` group:

* `default-filename`
  * type: string
  * default value: `"untitled"`
  * Default file name for any new schematic files.
    It is used to create filenames of the form `untitled_N.sch` where `N` is a number.



### 2. lepton-netlist

`[gnetlist]` group:

* `default-net-name`
  * type: string
  * default value: `"unnamed_net"`
  * Default name used for nets for which the user has set
    no explicit name via the `netname=` or `net=` attributes.

* `default-bus-name`
  * type: string
  * default value: `"unnamed_bus"`
  * Default name used for buses for which the user has set
    no explicit name via the `netname=` or `net=` attributes.

* `net-naming-priority`
  * type: string
  * default value: `"net-attribute"`
  * Specify which attribute, `net` (`"net-attribute"`) or `netname` (`"netname-attribute"`),
    has priority if a net is found with two names. Any netname
    conflict will be resolved using the chosen attribute.


`[gnetlist.hierarchy]` group:

* `traverse-hierarchy`
  * type: boolean
  * default value: `true`
  * Turn on/off hierarchy processing.

* `mangle-refdes-attribute`
  * type: boolean
  * default value: `true`
  * Whether to mangle sub-schematic's `refdes` attributes.

* `refdes-attribute-order`
  * type: boolean
  * default value: `false`
  * While mangling `refdes` attributes, whether to append (`false`)
    or prepend (`true`) sub-schematic's ones.

* `refdes-attribute-separator`
  * type: string
  * default value: `"/"`
  * Separator string used to form mangled `refdes` attribute names.

* `mangle-netname-attribute`
  * type: boolean
  * default value: `true`
  * Whether to mangle sub-schematic's `netname` attributes.

* `netname-attribute-order`
  * type: boolean
  * default value: `false`
  * While mangling `netname` attributes, whether to append (`false`)
    or prepend (`true`) sub-schematic's ones.

* `netname-attribute-separator`
  * type: string
  * default value: `"/"`
  * Separator string used to form mangled `netname` attribute names.

* `mangle-net-attribute`
  * type: boolean
  * default value: `true`
  * Whether to mangle sub-schematic's `net` attributes.

* `net-attribute-order`
  * type: boolean
  * default value: `false`
  * While mangling `net` attributes, whether to append (`false`)
    or prepend (`true`) sub-schematic's ones.

* `net-attribute-separator`
  * type: string
  * default value: `"/"`
  * Separator string used to form mangled `net` attribute names.

