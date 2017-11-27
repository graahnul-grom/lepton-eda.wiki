## lepton-schematic: old-style configuration settings in `system-gschemrc`

#### Files involved:
- [system-gschemrc](https://github.com/lepton-eda/lepton-eda/blob/master/schematic/lib/system-gschemrc.scm)
- lepton-schematic:
  - [schematic/src/g_register.c](https://github.com/lepton-eda/lepton-eda/blob/master/schematic/src/g_register.c)
  - [schematic/src/g_rc.c](https://github.com/lepton-eda/lepton-eda/blob/master/schematic/src/g_rc.c)
  - [schematic/src/i_vars.c](https://github.com/lepton-eda/lepton-eda/blob/master/schematic/src/i_vars.c)
  - [schematic/src/globals.c](https://github.com/lepton-eda/lepton-eda/blob/master/schematic/src/globals.c)
  - [schematic/include/gschem_defines.h](https://github.com/lepton-eda/lepton-eda/blob/master/schematic/include/gschem_defines.h)
  - [schematic/include/gschem_options.h](https://github.com/lepton-eda/lepton-eda/blob/master/schematic/include/gschem_options.h)
- liblepton:
  - [liblepton/include/liblepton/defines.h](https://github.com/lepton-eda/lepton-eda/blob/master/liblepton/include/liblepton/defines.h)
  - [liblepton/include/liblepton/geda_text_object.h](https://github.com/lepton-eda/lepton-eda/blob/master/liblepton/include/liblepton/geda_text_object.h)
- liblepton (`bus-ripper-symname` option):
  - [liblepton/src/g_register.c](https://github.com/lepton-eda/lepton-eda/blob/master/liblepton/src/g_register.c)
  - [liblepton/src/g_rc.c](https://github.com/lepton-eda/lepton-eda/blob/master/liblepton/src/g_rc.c)


#### Tags:
- *`ivar`*: global variable name in [schematic/src/i_vars.c](https://github.com/lepton-eda/lepton-eda/blob/master/schematic/src/i_vars.c)
- *`topl`*: member of `struct st_gschem_toplevel` (typedef: `GschemToplevel`) - [schematic/include/gschem_toplevel.h](https://github.com/lepton-eda/lepton-eda/blob/master/schematic/include/gschem_toplevel.h)
- *`opt`*:  member of `struct _GschemOptions` (typedef: `GschemOptions`) - [schematic/include/gschem_options.h](https://github.com/lepton-eda/lepton-eda/blob/master/schematic/include/gschem_options.h)
- *`glob`*: global variable defined in [schematic/src/globals.c](https://github.com/lepton-eda/lepton-eda/blob/master/schematic/src/globals.c)<br />
- *`val`*:  values: [C value] - [Guile value] or [type] or one of possible values
- *`dflt`*: default value assigned in [schematic/src/i_vars.c](https://github.com/lepton-eda/lepton-eda/blob/master/schematic/src/i_vars.c)
- *`fbck`*: fallback value
- *`[gschem_defines]`*:   values are defined in [schematic/include/gschem_defines.h](https://github.com/lepton-eda/lepton-eda/blob/master/schematic/include/gschem_defines.h)
- *`[defines]`*:          values are defined in [liblepton/include/liblepton/defines.h](https://github.com/lepton-eda/lepton-eda/blob/master/liblepton/include/liblepton/defines.h)
- *`[geda_text_object]`*: values are defined in [liblepton/include/liblepton/geda_text_object.h](https://github.com/lepton-eda/lepton-eda/blob/master/liblepton/include/liblepton/geda_text_object.h)
- *`[gschem_options]`*:   values are defined in [schematic/include/gschem_options.h](https://github.com/lepton-eda/lepton-eda/blob/master/schematic/include/gschem_options.h)
- <u>underlined</u>:      default values set in `i_vars.c` and `system-gschemrc` are different

#### Notes:
- `[H]`: values are hardcoded (e.g. numbers are used instead of `#define`'d constants)


<br />


#### A: The only option from `system-gschemrc` implemented in `liblepton`:
`#`         |  notes  | liblepton/src/{g_register,g_rc}.c            | system-gschemrc expr                        | TODO
------------|---------|----------------------------------------------|---------------------------------------------|------
[1](#d1)    |         | **bus-ripper-symname**                       | ( bus-ripper-symname "busripper-1.sym" )
<br />
<br />


#### B: Global variables defined in `schematic/src/globals.c`:
`#`         |  notes  | g_register.c, g_rc.c                         | system-gschemrc expr                        | TODO
------------|---------|----------------------------------------------|---------------------------------------------|------
[2](#d2)    |         | **logging-destination**                      | ( logging-destination "log_window" )
|           |         | *ivar*: default_logging_dest
|           |         | *glob*: logging_dest
|           |         | *val*:  LOG_WINDOW         - "log_window"
|           |         | *val*:  STDOUT_TTY         - "tty"
|           |         | *val*:  BOTH_LOGWIN_STDOUT - "both"
|           |         | *dflt*: LOG_WINDOW
|           |         | *[defines]*
<br />
<br />


#### C: Global variables defined in `schematic/src/i_vars.c`:
`#`         |  notes  | g_register.c, g_rc.c                         | system-gschemrc expr                        | TODO
------------|---------|----------------------------------------------|---------------------------------------------|------
[3](#d3)    |`[H]`    | **window-size**                              | ( window-size <u>900</u> <u>650</u> )
|           |         | *ivar_1*: default_width
|           |         | *ivar_2*: default_height
|           |         | *val_1*:  [int]
|           |         | *val_2*:  [int]
|           |         | *dflt_1*: <u>800</u>
|           |         | *dflt_2*: <u>600</u>
[4](#d4)    |`[H]`    | **mousepan-gain**                            | ( mousepan-gain <u>1</u> )
|           |         | *ivar*: default_mousepan_gain
|           |         | *topl*: mousepan_gain
|           |         | *val*:  [int]
|           |         | *fbck*: 5
|           |         | *dflt*: <u>5</u>
[5](#d5)    |`[H]`    | **keyboardpan-gain**                         | ( keyboardpan-gain 20 )
|           |         | *ivar*: default_keyboardpan_gain
|           |         | *topl*: keyboardpan_gain
|           |         | *val*:  [int]
|           |         | *fbck*: 20
|           |         | *dflt*: 20
[6](#d6)    |`[H]`    | **select-slack-pixels**                      | ( select-slack-pixels <u>10</u> )
|           |         | *ivar*: default_select_slack_pixels
|           |         | *topl*: select_slack_pixels
|           |         | *val*:  [int]
|           |         | *fbck*: 4
|           |         | *dflt*: <u>4</u>
[7](#d7)    |`[H]`    | **zoom-gain**                                | ( zoom-gain 20 )
|           |         | *ivar*: default_zoom_gain
|           |         | *topl*: zoom_gain
|           |         | *val*:  [int]
|           |         | *fbck*: 20
|           |         | *dflt*: 20
[8](#d8)    |`[H]`    | **scrollpan-steps**                          | ( scrollpan-steps 8 )
|           |         | *ivar*: default_scrollpan_steps
|           |         | *topl*: scrollpan_steps
|           |         | *val*:  [int]
|           |         | *fbck*: 8
|           |         | *dflt*: 8
[9](#d9)    |`[H]`    | **auto-save-interval**                       | ( auto-save-interval 120 )
|           |         | *ivar*: default_auto_save_interval
|           |         | *topl*: auto_save_interval
|           |         | *val*:  [int]
|           |         | *fbck*: 120
|           |         | *dflt*: 120
<br />
<br />


#### D: Members of `struct _GschemOptions` (`schematic/include/gschem_options.h`):
`#`         |  notes  | g_register.c, g_rc.c                         | system-gschemrc expr                        | TODO
------------|---------|----------------------------------------------|---------------------------------------------|------
[10](#d10)  |         | **snap-size**                                | ( snap-size 100 )
|           |         | *ivar*: default_snap_size
|           |         | *opt*:  snap_size
|           |         | *val*:  [int]
|           |         | *val*:  MINIMUM_SNAP_SIZE = 1
|           |         | *val*:  MAXIMUM_SNAP_SIZE = 102400
|           |`[H]`    | *fbck*: 100
|           |         | *dflt*: DEFAULT_SNAP_SIZE = 100
|           |         | *[gschem_options]*
[11](#d11)  |         | **netconn-rubberband**                       | ( netconn-rubberband <u>"enabled"</u> )
|           |         | *ivar*: default_netconn_rubberband
|           |         | *opt*:  net_rubber_band_mode
|           |         | *val*:  TRUE  - "enabled"
|           |         | *val*:  FALSE - "disabled"
|           |         | *dflt*: <u>DEFAULT_NET_RUBBER_BAND_MODE = FALSE</u>
|           |         | *[gschem_options]*
[12](#d12)  |         | **magnetic-net-mode**                        | ( magnetic-net-mode "enabled" )
|           |         | *ivar*: default_magnetic_net_mode
|           |         | *opt*:  magnetic_net_mode
|           |         | *val*:  TRUE  - "enabled"
|           |         | *val*:  FALSE - "disabled"
|           |         | *dflt*: DEFAULT_MAGNETIC_NET_MODE = TRUE
|           |         | *[gschem_options]*
[13](#d13)  |         | **grid-mode**                                | ( grid-mode "mesh" )
|           |         | *ivar*: default_grid_mode
|           |         | *opt*:  grid_mode
|           |         | *val*:  GRID_MODE_NONE - "none"
|           |         | *val*:  GRID_MODE_DOTS - "dots"
|           |         | *val*:  GRID_MODE_MESH - "mesh"
|           |         | *dflt*: DEFAULT_GRID_MODE = GRID_MODE_MESH
|           |         | *[gschem_options]*
<br />
<br />


#### E: Members of  `struct st_gschem_toplevel` (`schematic/include/gschem_toplevel.h`):
`#`         |  notes  | g_register.c, g_rc.c                         | system-gschemrc expr                        | TODO
------------|---------|----------------------------------------------|---------------------------------------------|------
[14](#d14)  |         | **net-direction-mode**                       | ( net-direction-mode "enabled" )
|           |         | *ivar*: default_net_direction_mode
|           |         | *topl*: net_direction_mode
|           |         | *val*:  TRUE  - "enabled"
|           |         | *val*:  FALSE - "disabled"
|           |         | *dflt*: TRUE
15   |         | **net-selection-mode**                       | ( net-selection-mode <u>"enabled_net"</u> )
|    |         | *ivar*: default_net_selection_mode
|    |`[H]`    | *topl*: net_selection_mode
|    |         | *val*:  0 - "disabled"
|    |         | *val*:  2 - "enabled_net"
|    |         | *val*:  3 - "enabled_all"
|    |         | *dflt*: <u>0</u>
16   |         | **zoom-with-pan**                            | ( zoom-with-pan "enabled" )
|    |         | *ivar*: default_zoom_with_pan
|    |         | *topl*: zoom_with_pan
|    |         | *val*:  TRUE  - "enabled"
|    |         | *val*:  FALSE - "disabled"
|    |         | *dflt*: TRUE
17   |         | **action-feedback-mode**                     | ( action-feedback-mode "outline" )
|    |         | *ivar*: default_actionfeedback_mode
|    |         | *topl*: actionfeedback_mode
|    |         | *val*:  OUTLINE     - "outline"
|    |         | *val*:  BOUNDINGBOX - "boundingbox"
|    |         | *dflt*: OUTLINE
|    |         | *[gschem_defines]*
18   |         | **scrollbars**                               | ( scrollbars "enabled" )
|    |         | *ivar*: default_scrollbars_flag
|    |         | *topl*: scrollbars_flag
|    |         | *val*:  TRUE  - "enabled"
|    |         | *val*:  FALSE - "disabled"
|    |         | *dflt*: TRUE
19   |         | **embed-components**                         | ( embed-components "disabled" )
|    |         | *ivar*: default_embed_complex
|    |         | *topl*: embed_complex
|    |         | *val*:  TRUE  - "enabled"
|    |         | *val*:  FALSE - "disabled"
|    |         | *dflt*: FALSE
20   |         | **logging**                                  | ( logging "enabled" )
|    |         | *ivar*: default_do_logging
|    |         | *topl*: do_logging
|    |         | *val*:  TRUE  - "enabled"
|    |         | *val*:  FALSE - "disabled"
|    |         | *dflt*: TRUE
21   |         | **text-size**                                | ( text-size 10 )
|    |         | *ivar*: default_text_size
|    |         | *topl*: text_size
|    |         | *val*:  [int]
|    |         | *val*:  MINIMUM_TEXT_SIZE = 1
|    |         | *dflt*: DEFAULT_TEXT_SIZE = 10
|    |         | *[geda_text_object]*
22   |         | **text-caps-style**                          | ( text-caps-style <u>"both"</u> )
|    |         | *ivar*: default_text_caps
|    |         | *topl*: text_caps
|    |         | *val*:  LOWER - "lower"
|    |         | *val*:  UPPER - "upper"
|    |         | *val*:  BOTH  - "both"
|    |         | *dflt*: <u>LOWER</u>
|    |         | *[gschem_defines]*
23   |         | **image-color**                              | ( image-color <u>"enabled"</u> )
|    |         | *ivar*: default_image_color
|    |         | *topl*: image_color
|    |         | *val*:  TRUE  - "enabled"
|    |         | *val*:  FALSE - "disabled"
|    |         | *dflt*: <u>FALSE</u>
24   |         | **log-window**                               | ( log-window "startup" )
|    |         | *ivar*: default_log_window
|    |         | *topl*: log_window
|    |         | *val*:  MAP_ON_STARTUP - "startup"
|    |         | *val*:  MAP_LATER      - "later"
|    |         | *dflt*: MAP_ON_STARTUP
|    |         | *[gschem_defines]*
25   |         | **log-window-type**                          | ( log-window-type "decorated" )
|    |         | *ivar*: default_log_window_type
|    |         | *topl*: log_window_type
|    |         | *val*:  TRANSIENT - "transient"
|    |         | *val*:  DECORATED - "decorated"
|    |         | *dflt*: DECORATED
|    |         | *[gschem_defines]*
26   |         | **third-button**                             | ( third-button "popup" )
|    |         | *ivar*: default_third_button
|    |         | *topl*: third_button
|    |         | *val*:  POPUP_ENABLED    - "popup"
|    |         | *val*:  MOUSEPAN_ENABLED - "mousepan"
|    |         | *dflt*: POPUP_ENABLED
|    |         | *[gschem_defines]*
27   |         | **third-button-cancel**                      | ( third-button-cancel "enabled" )
|    |         | *ivar*: default_third_button_cancel
|    |         | *topl*: third_button_cancel
|    |         | *val*:  TRUE  - "enabled"
|    |         | *val*:  FALSE - "disabled"
|    |         | *dflt*: TRUE
28   |         | **middle-button**                            | ( middle-button <u>"mousepan"</u> )
|    |         | *ivar*: default_middle_button
|    |         | *topl*: middle_button
|    |         | *val*:  STROKE - "stroke"
|    |         | *val*:  REPEAT - "repeat"
|    |         | *val*:  ACTION - "action"
|    |         | *val*:  MID_MOUSEPAN_ENABLED - "mousepan"
|    |         | *dflt*: <u>HAVE_LIBSTROKE ? STROKE : REPEAT</u>
|    |         | *[gschem_defines]*
29   |         | **scroll-wheel**                             | ( scroll-wheel "classic" )
|    |         | *ivar*: default_scroll_wheel
|    |         | *topl*: scroll_wheel
|    |         | *val*:  SCROLL_WHEEL_CLASSIC - "classic"
|    |         | *val*:  SCROLL_WHEEL_GTK     - "gtk"
|    |         | *dflt*: SCROLL_WHEEL_CLASSIC
|    |         | *[gschem_defines]*
30   |         | **net-consolidate**                          | ( net-consolidate "enabled" )
|    |         | *ivar*: default_net_consolidate
|    |         | *topl*: net_consolidate
|    |         | *val*:  TRUE  - "enabled"
|    |         | *val*:  FALSE - "disabled"
|    |         | *dflt*: TRUE
31   |         | **file-preview**                             | ( file-preview <u>"enabled"</u> )
|    |         | *ivar*: default_file_preview
|    |         | *topl*: file_preview
|    |         | *val*:  TRUE  - "enabled"
|    |         | *val*:  FALSE - "disabled"
|    |         | *dflt*: <u>FALSE</u>
32   |         | **enforce-hierarchy**                        | ( enforce-hierarchy "enabled" )
|    |         | *ivar*: default_enforce_hierarchy
|    |         | *topl*: enforce_hierarchy
|    |         | *val*:  TRUE  - "enabled"
|    |         | *val*:  FALSE - "disabled"
|    |         | *dflt*: TRUE
33   |         | **fast-mousepan**                            | ( fast-mousepan "enabled" )
|    |         | *ivar*: default_fast_mousepan
|    |         | *topl*: fast_mousepan
|    |         | *val*:  TRUE  - "enabled"
|    |         | *val*:  FALSE - "disabled"
|    |         | *dflt*: TRUE
34   |         | **raise-dialog-boxes-on-expose**             | ( raise-dialog-boxes-on-expose "disabled" )
|    |         | *ivar*: default_raise_dialog_boxes
|    |         | *topl*: raise_dialog_boxes
|    |         | *val*:  TRUE  - "enabled"
|    |         | *val*:  FALSE - "disabled"
|    |         | *dflt*: FALSE
35   |         | **continue-component-place**                 | ( continue-component-place "enabled" )
|    |         | *ivar*: default_continue_component_place
|    |         | *topl*: continue_component_place
|    |         | *val*:  TRUE  - "enabled"
|    |         | *val*:  FALSE - "disabled"
|    |         | *dflt*: TRUE
36   |`[H]`    | **undo-levels**                              | ( undo-levels <u>10</u> )
|    |         | *ivar*: default_undo_levels
|    |         | *topl*: undo_levels
|    |         | *val*:  [int]
|    |         | *fbck*: 10
|    |         | *dflt*: <u>20</u>
37   |         | **undo-control**                             | ( undo-control "enabled" )
|    |         | *ivar*: default_undo_control
|    |         | *topl*: undo_control
|    |         | *val*:  TRUE  - "enabled"
|    |         | *val*:  FALSE - "disabled"
|    |         | *dflt*: TRUE
38   |         | **undo-type**                                | ( undo-type "disk" )
|    |         | *ivar*: default_undo_control
|    |         | *topl*: undo_control
|    |         | *val*:  UNDO_DISK   - "disk"
|    |         | *val*:  UNDO_MEMORY - "memory"
|    |         | *dflt*: UNDO_DISK
|    |         | *[gschem_defines]*
39   |         | **undo-panzoom**                             | ( undo-panzoom <u>"enabled"</u> )
|    |         | *ivar*: default_undo_panzoom
|    |         | *topl*: undo_panzoom
|    |         | *val*:  TRUE  - "enabled"
|    |         | *val*:  FALSE - "disabled"
|    |         | *dflt*: <u>FALSE</u>
40   |         | **draw-grips**                               | ( draw-grips "enabled" )
|    |         | *ivar*: default_draw_grips
|    |         | *topl*: draw_grips
|    |         | *val*:  TRUE  - "enabled"
|    |         | *val*:  FALSE - "disabled"
|    |         | *dflt*: TRUE
41   |         | **warp-cursor**                              | ( warp-cursor "enabled" )
|    |         | *ivar*: default_warp_cursor
|    |         | *topl*: warp_cursor
|    |         | *val*:  TRUE  - "enabled"
|    |         | *val*:  FALSE - "disabled"
|    |         | *dflt*: TRUE
42   |         | **toolbars**                                 | ( toolbars "enabled" )
|    |         | *ivar*: default_toolbars
|    |         | *topl*: toolbars
|    |         | *val*:  TRUE  - "enabled"
|    |         | *val*:  FALSE - "disabled"
|    |         | *dflt*: TRUE
43   |         | **handleboxes**                              | ( handleboxes "enabled" )
|    |         | *ivar*: default_handleboxes
|    |         | *topl*: handleboxes
|    |         | *val*:  TRUE  - "enabled"
|    |         | *val*:  FALSE - "disabled"
|    |         | *dflt*: TRUE
44   |`[H]`    | **bus-ripper-size**                          | ( bus-ripper-size 200 )
|    |         | *ivar*: default_bus_ripper_size
|    |         | *topl*: bus_ripper_size
|    |         | *val*:  [int]
|    |         | *fbck*: 200
|    |         | *dflt*: 200
45   |         | **bus-ripper-type**                          | ( bus-ripper-type "component" )
|    |         | *ivar*: default_bus_ripper_type
|    |         | *topl*: bus_ripper_type
|    |         | *val*:  COMP_BUS_RIPPER - "component"
|    |         | *val*:  NET_BUS_RIPPER  - "net"
|    |         | *dflt*: COMP_BUS_RIPPER
|    |         | *[gschem_defines]*
46   |         | **bus-ripper-rotation**                      | ( bus-ripper-rotation "non-symmetric" )
|    |         | *ivar*: default_bus_ripper_rotation
|    |         | *topl*: bus_ripper_rotation
|    |         | *val*:  SYMMETRIC     - "symmetric"
|    |         | *val*:  NON_SYMMETRIC - "non-symmetric"
|    |         | *dflt*: NON_SYMMETRIC
|    |         | *[gschem_defines]*
47   |         | **force-boundingbox**                        | ( force-boundingbox "disabled" )
|    |         | *ivar*: default_force_boundingbox
|    |         | *topl*: force_boundingbox
|    |         | *val*:  TRUE  - "enabled"
|    |         | *val*:  FALSE - "disabled"
|    |         | *dflt*: FALSE
48   |`[H]`    | **dots-grid-dot-size**                       | ( dots-grid-dot-size 1 )
|    |         | *ivar*: default_dots_grid_dot_size
|    |         | *topl*: dots_grid_dot_size
|    |         | *val*:  [int]
|    |         | *fbck*: 1
|    |         | *dflt*: 1
49   |         | **dots-grid-mode**                           | ( dots-grid-mode "variable" )
|    |         | *ivar*: default_dots_grid_mode
|    |         | *topl*: dots_grid_mode
|    |         | *val*:  DOTS_GRID_VARIABLE_MODE - "variable"
|    |         | *val*:  DOTS_GRID_FIXED_MODE    - "fixed"
|    |         | *dflt*: DOTS_GRID_VARIABLE_MODE
|    |         | *[gschem_defines]*
50   |`[H]`    | **dots-grid-fixed-threshold**                | ( dots-grid-fixed-threshold 10 )
|    |         | *ivar*: default_dots_grid_fixed_threshold
|    |         | *topl*: dots_grid_fixed_threshold
|    |         | *val*:  [int]
|    |         | *fbck*: 10
|    |         | *dflt*: 10
51   |`[H]`    | **mesh-grid-display-threshold**              | ( mesh-grid-display-threshold 3 )
|    |         | *ivar*: default_mesh_grid_display_threshold
|    |         | *topl*: mesh_grid_display_threshold
|    |         | *val*:  [int]
|    |         | *fbck*: 3
|    |         | *dflt*: 3
52   |`[H]`    | **add-attribute-offset**                     | ( add-attribute-offset 50 )
|    |         | *ivar*: default_add_attribute_offset
|    |         | *topl*: add_attribute_offset
|    |         | *val*:  [int]
|    |         | *fbck*: 50
|    |         | *dflt*: 50
<br />
<br />




#### Description (taken from `system-gschemrc`):

- <a id="d1"></a>1: **bus-ripper-symname**: Bus ripper controls<br />
The following keywords control the auto bus ripper addition code<br />
  - bus-ripper-size:    Sets the size of the auto bus rippers.
  - bus-ripper-type:    Sets the bus ripper type either a "component" or plain "net"
  - bus-ripper-symname: If above is set to component, specify the symbol name.
                          The symbol must exist in a component library
  - bus-ripper-rotation: Either "symmetric" or "non-symmetric".  This deals
                           with how the bus ripper symbol is rotated when it
                           is auto added to a schematic.

- <a id="d2"></a>2: **logging-destination**: string<br />
Specifies where log message go during run time.<br />
Possible options are:<br />
  - log_window:      The log window (if it's visible)
  - tty:             The stdout of the terminal where gschem was run from
  - both:            Both of the above locations
<br />Message are always written to the log file (unless logging is disabled)<br />
by the above keyword<br />


- <a id="d3"></a>3: **window-size**: width height<br />
Specifies the size of the drawing area window.  The width and height<br />
are specified in pixels and do not include the three menu bars and<br />
scrollbars (so the window will be larger than the specified<br />
measurements). Try to keep an aspect ratio of 1.333333 if at all possible.<br />
These numbers are NOT the true size of the window, but of the drawing area.<br />


- <a id="d4"></a>4: **mousepan-gain**: integer<br />
Controls how much the display pans when using mousepan.  A larger value<br />
provides greater pan distance when moving the mouse, while a smaller value<br />
provides a smoother, but smaller pan distance when moving the mouse.<br />


- <a id="d5"></a>5: **keyboardpan-gain**: integer<br />
Controls how much the display pans when using the keyboard cursor keys.<br />
A larger value provides greater pan distance when pressing the cursor<br />
keys, while a smaller value provides a smoother, but smaller pan<br />
distance when moving the cursor keys.<br />


- <a id="d6"></a>6: **select-slack-pixels**: integer<br />
Controls how many pixels around an object can still be clicked as part of that object.<br />
A larger value gives greater ease in selecting small, or narrow objects.<br />


- <a id="d7"></a>7: **zoom-gain**: integer<br />
Controls the percentage size increase when zooming into the page.<br />
Un-zooming uses the inverse factor such that a zoom in / zoom out<br />
pair will return the schematic to the same size.<br />
 E.g:<br />
   20% increment => x 1.2 original size when zooming in<br />
                 => x 1 / 1.2 x original size when zooming out<br />


- <a id="d8"></a>8: **scrollpan-steps**: integer<br />
Controls the number of scroll pan events required to traverse the viewed<br />
schematic area. Larger numbers mean more scroll steps are required to<br />
pan across the viewed area and giving finer control over positioning.<br />


- <a id="d9"></a>9: **auto-save-interval**<br />
Controls if a backup copy is made every "interval" seconds.<br />
Note that the backup copy is made when you make some change to the schematic,<br />
and there were more than "interval" seconds from the last autosave.<br />
Autosaving will not be allowed if setting it to zero.<br />


- <a id="d10"></a>10: **snap-size**: number<br />
Sets the default grid spacing at start-up of gschem.<br />


- <a id="d11"></a>11: **netconn-rubberband**: string<br />
Controls if net connections are maintained when you move a connecting component or net.<br />


- <a id="d12"></a>12: **magnetic-net-mode**: string<br />
Controls the initial setting of the magnetic net mode. The magnetic<br />
net mode marks a possible connection that is close to the current cursor position<br />


- <a id="d13"></a>13: **grid-mode**<br />
The grid-mode keyword controls which mode of grid is used by default in gschem.<br />


- <a id="d14"></a>14: **net-direction-mode**: string<br />
Controlls if the net direction mode is used. This mode tries to guess<br />
the best continuation direction of a L-shape net when adding a net.<br />
<br />
<br />




<!-- TODO:
1    |         | **gschem-version**                           | -
2    |         | **display-color-map**                        | -
3    |         | **display-outline-color-map**                | -
15   |         | **attribute-name**                           | -
17   |         | **image-size**                               | -
37   |         | **add-menu**                                 | -
-->

#### TODO:
- `_GschemOptions::snap_mode` (`SNAP_STATE` enum)
<br />
<br />

