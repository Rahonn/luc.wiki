Download the repo and use pyinstaller to compile it with this code
```
pyinstaller src/main.py
```
## Hello World!
Make a new file called `helloworld.luc` open it and add
```
PRINT Hello World!
```
Use the `PRINT` command to print a string to the console.
To run your code use `./luc -d helloworld.luc`

## Hello there!
Make a new file called `hellothere.luc` open it and ad
```
PRINT Hello, please enter your name
INPUT name
PRINT Hello
PRINTVAR name
PRINT nice to meet you!
```
Use the `PRINT` command to print a string to the console.
Use the `INPUT` command to get input from the console.
Use the `PRINTVAR` command to print a var to the console.