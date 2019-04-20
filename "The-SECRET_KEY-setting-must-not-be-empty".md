Ever tried to run the server just for your console to spit out something like:
```
django.core.exceptions.ImproperlyConfigured: The SECRET_KEY setting must not be empty.
```
While you can enter
```
export SECRET_KEY="any string will work for development"
export DJANGO_SETTINGS_MODULE='petitions.settings.dev'
```
on the console to fix the error, you might have to do this _every time_ you boot up the console. Here's one method you can use to lower the amount of steps needed to run the server!
1. Make sure you're at the base of the 'petitions-rewrite' folder. If you've turned the virtual environment (currently pipenv) on, deactivate it with 'exit'.
2. Create a new file in the folder.
3. Make sure the end of line sequence on your text editor is set to CRLF (if you see LF, change to CRLF). If you use Visual Studio Code, it'll likely near on the bottom right corner. If you can't find the option in your text editor, look it up!
4. Within the file, enter:
```#!/bin/bash
echo "entering keys..."
export SECRET_KEY="whatever your secret key is"
export DJANGO_SETTINGS_MODULE='petitions.settings.dev'
echo "keys entered successfully!"
```
You can change the echo strings with whatever you want! For example:
```#!/bin/bash
echo "HE SHOOTS!"
export SECRET_KEY="whatever your secret key is"
export DJANGO_SETTINGS_MODULE='petitions.settings.dev'
echo "HE SCORES!"
```
5. Save the file as an SH Source file (enter .sh after whatever you name the title)
6. Within your console, run the file like so:
```
source your_sh_file.sh
```
if the two echo strings are printed, congrats, **it worked**! Now you can start the virtual environment and run the site! If you want to make **absolute sure** it works, use:
```
env | grep SEC 
```
to view the secret key, and:
```
env | grep ANGO_SETT
```
to show the DJANGO_SETTINGS_MODULE line. If nothing appears after entering any of those lines, you might've botched a step. I use Windows 10 with Ubuntu (was originally WSL, Windows Subsystem for Linux), so a different build might require a different method.