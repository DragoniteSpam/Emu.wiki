This is an enum representing the different flags which (current) may affect an [EmuDialog](https://github.com/DragoniteSpam/Emu/wiki/EmuDialog).
```gml
enum E_DialogFlags {
    CLOSE_BUTTON            = 0,
    ACTIVE_SHADE            = 1,
    
    DEFAULT_FLAGS           = E_DialogFlags.CLOSE_BUTTON | E_DialogFlags.ACTIVE_SHADE,
};
```
 - `CLOSE_BUTTON` determines whether or not the Close button icon is displayed in the upper-right corner of the dialog title bar
 - `ACTIVE_SHADE` determines whether or not the background behind the active dialog window is darkened slightly
 - `DEFAULT_FLAGS` is the mask which EmuDialog windows are created with by default