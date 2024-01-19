# Installing on Windows

The windows binary is completely portable so you don't
need any additional dependencies.

Requirements:

- On SOME very old devices an error will appear
when starting the app giving this error:

![image-error](https://i.stack.imgur.com/tAKRY.png)

So inside the zip comes a dll file to prevent it,
if this error appears on your device, you can
[patch](https://stackoverflow.com/a/74558951)
the `C:\windows\System32\opengl32.dll` or every time you move the
binary folder, move it with the dll file.

If you don't get this error you are free to get rid of the dll file.

Instructions:

- Unzip the file
- Run the binary
- Enjoy it!
