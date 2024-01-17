# Compilation for windows

The .exe file will be in the `builds/` folder

## Native Windows system

Requirements:

- C compiler
- Go compiler
- Zip (to release the package)
- 7z (to unzip the opengl32.dll file)
- Mage
- Fyne Package

Instructions:

- Run `mage build:windows`

## Non Windows system

Requirements:

- Same as windows
- x86_64-w64-mingw32-gcc

Instructions:

- Run `mage build:windows`
