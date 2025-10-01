# Developer's Colemak (No AltGr)

This repo contains files to install [Colemak](https://colemak.com) without `AltGr` mappings in Windows.


## Why?

Colemak, which now ships with Windows as of 24H2, includes *AltGr* mapping for [Multilingual support](https://colemak.com/Multilingual). In Windows, if a keyboard layout has *AltGr* definitions, the OS will map `Ctrl` + `Alt` to `AltGr`. This can interfere with keyboard shortcuts that use the chords: `Ctrl` + `Alt` + `<key>` and `Ctrl` + `Alt` + `Shift` + `<key>`. By removing the Multilingual support from Colemak, `Ctrl` + `Alt` will not be mapped to `AltGr`. Therefore, unexpected behavior with such chords are prevented. This is especially useful for users who frequently use such chords in applications like Integrated Developer Environments (IDEs), text editors, or other software with extensive keyboard shortcuts.


# Windows Installation


## Via the Installer

1. Click the green *Code* button above
2. Click *Download ZIP*
3. Extract the zip files
4. Run `setup.exe` from the installer folder
5. **Optional:** Restart your computer
6. Open *Settings > Time & Language > Language & Region > Preferred languages*
7. Click on your language [e.g. *English (United States)*], click the three dots next to it, and select language options
8. Under Keyboards, click *Add a keyboard* and select "Colemak (No AltGr)".  If you don't see it, try restarting your computer and checking again.
9.  **Optional:** Remove other keyboard layouts you don't want to use


## Via KLC file (for modifications)

You'll need to install [Microsoft Keyboard Layout Creator (MSKLC)](https://www.microsoft.com/en-us/download/details.aspx?id=102134) first. Also, make sure you don't have the layout installed already. If you do, uninstall it first, or MSKLC will refuse to build the layout.

1. Download [colemak-no-altgr.klc](colemak-no-altgr.klc)
2. Open the file in Microsoft Keyboard Layout Creator
3. Modify as wanted
4. Click *Project*, then *Build DLL and Setup Package*
5. The file will be validated and fresh installation files will be generated in your User Documents folder
6. Follow from steps 4 from the installer method above