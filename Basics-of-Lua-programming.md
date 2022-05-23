Hi and welcome to the basics of Lua where this page will teach you about basic programming theory in Lua straight on point so you can start making Lua scripts for TombEngine.

This page will teach you:
- [Variables and data types](#1)
- Mathematical operations and maths library
- decision-making
- Loops
- Tables (Arrays)
- Creating functions for Volume triggers
- Creating functions inside the script
- Programming readability (Naming Conventions and magic number)

If you would like to learn more in-depth and more complicated stuff about Lua check out here:
https://www.lua.org/pil/contents.html

If you feel ready to create some interesting setups and modify them then check out this page:
https://github.com/MontyTRC89/TombEngine/wiki/Lua-Script-Tutorials

so let's start :)

<a name="1"></a>
# Variables and data types
Variables are essential in programming, they act like containers which store some data that you have specified, variables can also be reused for different scenarios.

In Lua, you can define a `Local` and a `global` variable. Local variables will exist only in that block where you defined it and initialised for example:
```
i = 10
while i < 10
  local name = "Tombengine"
  print(name)
  i = i + 1
end
```
In the above example the variable `name` exists only in the while loop (while loops will be explained later) hence, you cannot use it anywhere else but only inside the while loop, **local variables must have `local` keyword before declaring the variable name**. 

The `i` variable on the other hand is a global variable which can be used anywhere in the script, they can be declared by variable name and initialise it with a data that you want to store, so in the above example, **`i`will have a value of 10**. 

In Lua, there are 7 types of data that you may need to use during scripting:
1. Strings:
- Strings are: characters, words, phrases or sentences which you can store, this is particularly useful if you want to have a dialogue and you want to store text dialogue in a variable.
- to declare a string you can either put double quotes **""** or single quotes **''**
  - `local LaraCurious = "Huh, what is this?"`
  - `local WernerAngry = 'Lara, what are you doing!!'`
2. Integers:
- Integers are **whole numbers** which can be negative or non-negative (positive) again, useful for certain scenarios such as storing: health or timer, but also very useful to remove magic numbers (more on them later) 
- To declare a integer, just declare a variable and initialise with a number:
  - `local health = 100`
  - `local negativeNumber = -6`
3. Floating-point number (decimals):
- Floating-point numbers are **decimal point numbers**, which also can be positive and negative. Same as integers, they can be used for many scenarios. 
- To declare a floating-point number, do the same as declaring and initialising with a integer:
  - `local Rotationx = 23.9`
  - `local negativeRotationy = -55.5`
4. Booleans:
- Boolean data type can have only 2 values: true or false. They are used to set a variable to be either true or false and use it in a particular scenario.
    - example: 
```
isLaraKilled = false
if isLaraKilled = true
   print("What have you done!!!???")
end if
```
5. Tables:
- Tables are essentially an array, and an array is a list of values. Tables are quite complex and may not be needed but still worth an explanation will be explained in **Tables (Arrays)** section
6. Userdata:
- Userdata is a very essential data type and will be very common during TombEngine lua scripting. Userdata are **anything that is not built-in lua type**
hence in TombEngine you will have functions and methods which are: `GetMoveableByName` or `Color.new` (explanation on these are in the Docs)
 - Userdata can be used like this:
   `local raptor = TEN.Objects.GetMoveableByName("raptor1")` or `Color.new(255, 255, 255)`

   (pssst, you don't have to write `TEN.Objects.` if you write this in your lua file: 
    ```
    local Util = require("Util")
    Util.ShortenTENCalls()
    ```
   Util variable will store another lua file which is "Util.lua" (that file must be present in you script folder!!!!!) which will then call the 
   `ShortenTENcalls()` function so you can save your fingers and don't have to type `TEN.Objects.` :)
   )
7. Functions:
- Functions are another data type which will be required if you want to use volume triggers within Tomb Editor. 
- Functions are blocks of code which can be reused as many times as you like in the script and in as many volume triggers as you like. More information on functions in "Creating function for Volume triggers" and "Creating functions inside the script" sections.

(to be continued)