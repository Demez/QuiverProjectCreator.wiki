Macros are used to store a value for use later, and can be changed at any time

Creating a Macro:
```
macro Name Value
```

Using the Macro:
```
Key $NAME $OTHER_MACRO
```
The Macro can only be used in the value list or as a conditional if the value is a number

***

### Base Macros

These Macros are defined based on your OS

All platforms:
* `$ROOTDIR` = Current Directory of the Python Script

Windows:
* `$WINDOWS` = `1`    Both 32-bit and 64-bit
* `$WIN32` = `1`      Only 32-bit
* `$WIN64` = `1`      Only 64-bit
* `$_BIN_EXT` = `.dll`
* `$_STATICLIB_EXT` = `.lib`
* `$_IMPLIB_EXT` = `.lib`
* `$_APP_EXT` = `.exe`

Linux:
* `$POSIX` = `1` Both 32-bit and 64-bit
* `$POSIX32` = `1` Only 32-bit
* `$POSIX64` = `1` Only 64-bit
* `$LINUX` = `1` Both 32-bit and 64-bit
* `$LINUX32` = `1` Only 32-bit
* `$LINUX64` = `1` Only 64-bit
* `$_APP_EXT` = `.so`
* `$_STATICLIB_EXT` = `.a`
* `$_IMPLIB_EXT` = `.so`
* `$_APP_EXT` = ` `

MacOS:
* `$POSIX` = `1`
* `$MACOS` = `1` Mac is only 64-bit, so only one macro for it

