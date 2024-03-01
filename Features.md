
🟢 = done

🟠 = WIP

🔴 = not done

⚫ = not planned

|Status|Name|-|Desc|
|:-:|:-:|:-:|:-|
|🟢|Item|||
|🟢|-||Item can have type, desc and the 'ENTER' key_press trigger actions|
|||||
|🟢|-|`function`||
|🟢||-|Display a red `-` when function is not found|
|🟢||-|Display a green `*` when function is found|
|||||
|🟢|-|`module`||
|🟢||-|Try to source a `menu::MODULE_NAME` function, only once|
|🟢||-|If module is loaded and operational, a blue `+` is displayed|
|🟢||-|If module is loaded but not operational, a red `-` is displayed|
|🟢||-|If module is not loaded, an orange * is displayed|
|||||
|🟢|-|`var:path`||
|🟢||-|Input box allowing all printable char|
|🟢||-|Display a status according to the type of path provided|
|🟢||-|Blue for a directory|
|🟢||-|White for a file without execution permissions|
|🟢||-|Green for a file with execution permissions|
|🟢||-|Orange for a file not found|
|🟢||-|Purple for the other|
|🟢||-|Blue for a directory|
|||||
|🟢|-|`var:string`||
|🟢||-|Value is displayed in cyan|
|🟢||-|Input box allowing all printable char|
|||||
|🟢|-|`var:int`||
|🟢||-|Value is displayed in green|
|🟢||-|Input box allowing only number|
|||||
|🟢|-|`var:bool`||
|🟢||-|Value display a green + for true and red - for false|
|🟢||-|Toggled by keypress `ENTER`|
|||||
|🟠|Menu|||
|🟢|-|`Input`| Box to input some string|
|🟢||-|Can get a title|
|🟢||-|Can get a size|
|🟢||-|Can get a type to restrict char allowed|
|🟢||-|press `ESC` to open Escape box|
|🟢||-|press `ENTER` to save|
|||||
|🟠|-|`Escape`|Box to ask to the user to confirm actions|
|🟢||-|Can get a title|
|🟢||-|Can get a size|
|🟢||-|Return 1, 2 or 3 according to the button pressed|
|🟢||-|Esc always return 3|
|🔴||-|Can get up to three customizable item to display (from now it's hardcoded)|
|||||
|🟠|-|`Selection`|Box to ask to the user to select items|
|🟢||-|Can get a title|
|🟢||-|List items|
|🟢||-|Press `ESC` to open Escape box|
|🟢||-|Press `SPACE` to select item|
|🔴||-|Single selection can be set|
|||||
|🔴|Footer|||
|🔴||-|Display a bar on the footer, or display a square all around the screen|
|🔴||-|Special key should be visible, like `F1` and the future for the config|
|||||
|🔴|Config / Profiling|||
|🔴||-|Find a way to save 'profile'|
|🔴||-|Can press a key to see the current profile / default config|
|🔴||-|Can press a key to save profile|
|🔴||-|Can press a key to load profile|
|🔴||-|Can press a key to load default config|
|||||
