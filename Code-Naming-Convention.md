Each of the main Emu classes use [PascalCase](https://techterms.com/definition/pascalcase) as their naming convention (`EmuInput`, `EmuButton`, `EmuColorPicker`, etc). The inner methods contained in the classes also use PascalCase (`element.GetHeight()`, `list.GetSelection()`, etc).

Struct variables are [snake_case](https://en.wikipedia.org/wiki/Snake_case).

GML does not currently support variable access modifiers, but as a general rule all of the values of the UI elements which need to be accessed by the outside world should be set via the associated method. This is both to indicate which values are safe to change, and because elements may need to perform other actions automatically as a result of having their values updated (e.g. rearranging radio options accordingly when [setting columns of an EmuRadioArray](https://github.com/DragoniteSpam/Emu/wiki/EmuRadioArray#emuradioarraysetcolumnscolumn_capacity-column_width).

There are a number of methods which are not relevant to the outside program (i.e. private methods). Aside from callbacks, these are also PascalCase. In the future I may change them to snake_case as well, for the sake of telling them apart.

Enums are PascalCase, but are prefixed with `E_` to differentiate them from classes. Enum members and most other constant values are uppercase SNAKE_CASE.