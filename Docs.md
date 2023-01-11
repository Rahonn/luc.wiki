# Code
## Printing
There are 2 ways to print data in LUC.
Use `PRINT` to print text to the console.
Use `PRINTVAR` to print a var to the console.

### Print Command
The `PRINT` command is used to print some text to the console. EG:
```
PRINT Hello World!
```
Use the `PRINT` command by `PRINT [text]` replace `[text]` with the message you want to print to the console.
### Print Var Command
The `PRINTVAR` command is used to print the value of a var text to the console. EG:
```
PRINTVAR myvar
```
Use the `PRINTVAR` command by `PRINTVAR [varname]` replace `[varname]` with the name of the var you want to print the value of.

## Set Command
The `SET [varname] = [value]` is used to set or change the value of a var.
If the var you are trying to change is not set it will make a new one wit the name and value of the options
```
SET myvar = Hello World!
```
Use the `SET` command by `SET [varname] = [value]` replace `[varname]` with the name of the var you want to make and replace `[value]` with the value you want to set the var to.

## Input Command
The `INPUT [varname]` is used to get input from a user in the console and store the result in a new var called `[varname]`
```
INPUT myvar
```
Use the `INPUT` command by `INPUT [varname]` replace `[varname]` with the name of the var you want to save the output to.

## Math Command
The math command is used to do math and save it to a var.
The math command can add, subtract, multiply, divide, power of and generate random numbers.
```
MATH myvar + 1 2
```
This code will add 1 and 2 and store the result into a new var called myvar.
```
MATH myvar - 1 2
```
This code will subtract 1 and 2 and store the result into a new var called myvar.
```
MATH myvar * 1 2
```
This code will multiply 1 and 2 and store the result into a new var called myvar.
```
MATH myvar / 1 2
```
This code will divide 1 and 2 and store the result into a new var called myvar.
```
MATH myvar ** 1 2
```
This code will get the result of 1 to the power of 2 and store the result into a new var called myvar.
```
MATH myvar RAND 1 100
```
This code will get a random number from 1 to 100 and store it into a new var called myvar.
```
MATH myvar RAND @ @
```
This code will get a random number with no set range and store it into a new a var called myvar.

## Delay Command
The command is used to delay the execution of your code of a time frame of seconds.
```
DELAY 5
```
This code will delay the execution of your code for 5 seconds.

## Comments
Add `#` to the start of any line to make it a comment

## Compline
Add `!` to the start of any line to make a compline.
Compline lines will be added to the main function of the output lang when compiling.

## If
Here is a example of the if command
```
IF output $myvar == !Hello World! :If true:If false:
```
Here is a empty example
```
IF [outputvarname] [arg1] [op] [arg2] :[outputiftrue]:[outputiffalse]:
```
The if command is very similar to a ternary operator in other languages.

Replace `[outputvarname]` with the name of the output var.

Replace `[arg1]` with the start arg1 if the arg is a string put a `!` at the start and end of it and if the arg is a var put a `$` at the start of it

Replace `[arg2]` with the start arg1 if the arg is a string put a `!` at the start and end of it and if the arg is a var put a `$` at the start of it

Replace `[op]` with the operator you want to use. You can use `< > == != <= >=`

Replace `[outputiftrue]` with the output you want to be put in to `[outputvarname]` if the result is true. Keep the `:` it is very important!

Replace `[outputiffalse]` with the output you want to be put in to `[outputvarname]` if the result is false. Keep the `:` it is very important!


## Run If
Here is a example of the run if command
```
RUNIF $myvar == !Hello World! |# command if true|# command if false|
```
Here is a empty example
```
RUNIF [arg1] [op] [arg2] |[outcmdputiftrue]|[outcmdputiffalse]|
```
The run if command is very similar to a if statement in other languages.

Replace `[arg1]` with the start arg1 if the arg is a string put a `!` at the start and end of it and if the arg is a var put a `$` at the start of it

Replace `[arg2]` with the start arg1 if the arg is a string put a `!` at the start and end of it and if the arg is a var put a `$` at the start of it

Replace `[op]` with the operator you want to use. You can use `< > == != <= >=`

Replace `[outcmdputiftrue]` with the output command you want to be run if the result is true. Keep the `|` it is very important!

Replace `[outcmdputiffalse]` with the output command you want to be run if the result is true. Keep the `|` it is very important!


## Exit
This command will quit you app
```
EXIT
```

## Import
This command will import and run code from a different file.

**file1.luc**
```
IMPORT file2.luc
PRINTVAR myvar
```
**file2.luc**
```
SET myvar = Hello World!
```
Here is a template for the import command
```
IMPORT [path]
```
Replace [path] with the path of the file you want to import include the file extension.

If you have a file called `myfile.luc` in a folder called `myfolder` you can import the file like this
```
IMPORT myfolder/myfile.luc
```
## Pass
This command does not do anything!
```
PASS
```


# Shell Command Options
## Interpret
Use it to run your code EG:
```
./luc -i main.luc
```
## Compile
Use it to compile your code EG:
```
./luc -c main.luc python
```
This will make a output.py file with the compiled code in it.
As Python code.
```
./luc -c main.luc c
```
This will make a output.c file with the compiled code in it.
As C code.
```
./luc -c main.luc c++
```
This will make a output.cpp file with the compiled code in it.
As C++ code.
```
./luc -c main.luc ruby
```
This will make a output.rb file with the compiled code in it.
As Ruby code.

## Debug
Use to run and compile your code
```
./luc -d main.luc
```

## Playground
A place where you can type code and run it
```
./luc -p
```

## Help
To get help
```
./luc --help
```
## Version
To get the current version of luc
```
./luc --version
```
