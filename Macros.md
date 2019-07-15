Macros are used to store a value for use later, and can be changed at any time

Creating a Macro:
```
$Macro Name Value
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
* `$QUOTE` = `"`

Windows:
* `$_DLL_EXT` = `.dll`
* `$_STATICLIB_EXT` = `.lib`
* `$_IMPLIB_EXT` = `.lib`
* `$_EXE_EXT` = `.exe`
* `$PLATFORM` = `win32` or `win64` if /win64 is used

Linux:
* `$POSIX` = `1`
* `$_POSIX` = `1`
* `$_DLL_EXT` = `.so`
* `$_EXTERNAL_DLL_EXT` = `.so`
* `$_STATICLIB_EXT` = `.a`
* `$_EXTERNAL_STATICLIB_EXT` = `.a`
* `$_IMPLIB_EXT` = `.so`
* `$_EXTERNAL_IMPLIB_EXT` = `.so`
* `$_IMPLIB_PREFIX` = `lib`
* `$_IMPLIB_DLL_PREFIX` = `lib`
* `$_EXE_EXT` = ` `
* `$_SYM_EXT` = `.dbg`
* `$PLATFORM` = `linux32` or `linux64` if /linux64 is used