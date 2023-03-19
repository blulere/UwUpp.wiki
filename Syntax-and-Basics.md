# Basics
The absolute fundamentals of UwU++.
<!-- Basically the equivalent of 'Day 1 Python for Beginners' knowledge, and by beginners, I mean 'still using the IDLE' beginners. -->

# Comments
The elusive single-line comment.
```
UwU blah blah blahhhh?
```
`UwU` is the comment declarator, `?` is the single-line comment terminator. It doesn't actually do anything for sanity's sake, but use it to keep your code UwUthonic.

```
UwU                             ?
UwU This is a bunch of comments ?
UwU blah blah blahhhh           ?
UwU                             ?
```
Even more comments. Block comments were also removed for sanity's sake, string literal the hell up if you really need those

---

`nuzzles("Hello World")` - Prints "Hello World" to the stdout
`nuzzles(1234)` - Prints 1234 to the terminal. The type paradigm is dynamic by default but can be changed to static by making a type annotation, more on that later...

- For compatibility reasons, `nuzzels()` (minor spelling mistake) should be supported in every implementation of UwU++ for now -- pointing to `nuzzles()` -- with warning of deprecation.
- Avoid using `nuzzels()`, switch to `nuzzles()` instead, because `nuzzels()` *may* be removed soon.

# Arithmetic
Arithmetic is math. Chemistry is meth. Don't get the two confused

---

## Addition
Addition is done using `pwus`.

`c iws a pwus b` - Create a variable named `c`, which is equal to the result of `a` plus `b`. No, you don't get to use `+` like the rest of the languages. You made this commitment

## Subtraction
Subtraction is done using `minwus`.

`c iws a minuws b` - Now `c` is equal to the result of `a` minus `b`.

## Multiplication
Multiplication is done using `twimes`.

`c iws a twimes b` - `c` is `a` multiplied by `b` now.

## Division
Division is done using `diwide`.

`c iws a diwide b` - `c` is `a` divided by `b` now.

## Modulus

- The original UwU++ documentation makes no mention of modulus.

Not commonly known outside the medium-level programming scope, Modulus calculates the remainder given when a number is divided by another number. This can be useful when calculating overshoots, or other things I can't think of. But it's useful.

Modulus is done using `moduwo`.

`c iws a moduwo b` - `c` will become `a` modulo `b`.

Still confused? I've got you:

`nuzzels(12 moduwo 2)` - Prints the result of 12 modulo 2. 12 divided by 2 is 6, and there is nothing left over, so the result is 0.

`nuzzels(10 moduwo 7)` - Prints the result of 10 modulo 7. 10 divided by 7 is... a number, and if you were to take off the remainder of that, you'd get 3 left over. Bad example, once more...

`nuzzels(100 moduwo 30)` - This does 100 modulo 30. 100 divided by 30 lets you put 30 into 100 3 times, and you get 10 left over. The 10 isn't 30, so that's the remainder, which just so happens to be the result; the result is 10.

Still confused? I don't got you, [but Wikipedia does](https://simple.wikipedia.org/wiki/Modulo_operation).

# Arithmetic: Constants

In proper UwU++ fashion, as a glow-up of the predecessor uwu-lang, hard-coded constants are a must-have to prevent enum madness or extra space for imports.

- I wrote this before knowing about the UwU++ wiki (18.03.2023). This is ironic

`twue` - True. Put this in an `OwO` loop to have some fun, more on that later...

`fawse` - False.

`nuww` - None, NULL, nil, nul. Kinda like false, but more dangerous.

# Operators

Operators are quite straight-forward, and work the same as basically any other language. The difference is that they're spelt.

## Greater than

`a gweatew than b` - Checks if `a` is greater than `b`.

`1 gweatew than 0` - Evaluates to true, because 1 is bigger than 0.

## Less than

`a wess than b` - Checks if `a` is less than `b`.

`0 wess than 1` - Evaluates to true, because 0 is indeed smaller than 1.

## Equal to

`a eqwaw to b` - Checks if `a` is equal to `b`.

`3 equaw to 2 pwus 1` - Evaluates to true, because 2+1=3, and 3 is 3.

## Logic

`and` is and.

`ow` is or.

`nyot` is not.

## ...or equal to

'Or equal to's, like the `else if` statement in many programming languaes, is completely syntactic sugar. It uses a combination of something `than`, `ow`, and `eqwaw to`. **But you have to be careful...**

`a iws gweatew than b` - This will throw an error, because this, to the interpreter, seems like `a = > b`, which doesn't make sense.

# Variables

Variables store data in memory addresses.

- The original UwU++ had no support for any variables that weren't integers, probably for easy implementation into Deltaphish's interpreter. This 
version of UwU++ does not follow that, it's up to you how you implement these features, just try not to add anything undocumented

Variables can be `int`, `fwoat`, `doubwe` and `boowean`.

You do not need to specify the type of variable when defining one, but you can use a type annotation to create a static variable, more on that later...

All variables are deleted when a function reaches the end of its loop; this includes the global scope. If you would like to make a variable persist even after the function has reached the end of its loop, make a memory leak or just do a [jdh](https://www.youtube.com/watch?v=aJt2POa9oCM) I guess

`a iws 23` - Define the variable `a` and set it to the value 23. 

`b iws a` - Define the variable `b` and set it to the variable `a`, which is 23.
- This won't work if `a` doesn't exist.

---

You can define static variables by type annotating it, kinda like a psuedo-TypeScript kind of way.

`a: int iws 23` - Define the variable `a` as an int and set it to the value `23`. If this variable is assigned another type, it will raise an error.

---

If you need to create a variable without initialising it (which can be dangerous), simply declare it as `nuww` (null, more on that later...).

`a iws nuww` - Define the variable `a` as `nuww`, giving it a memory address but no contents, more on that later...

- Manual memory management may come in the near future.

## Arrays

Arrays are created similarly to how a C++ `std::vector` is made. Arrays are zero-indexed, which means the first value inside of an array would be at number 0, not 1.

`a iws awway<10>` - Defines `a` as an array of length `20`.

```
a iws awway<10>
a[0] iws "Hewwo, Wowwd!"
nuzzels(a[0])
```
Defines `a` as an array with length `10`, stores the first value as `"Hewwo, Wowwd!"`, then prints it out.
- Keep in mind that the other 9 values are `nuww` s. However, they don't *have* to be `nuww` s:

```
a: stwing iws awway<10>
a[0] iws "Howá, mama!"
a[1] iws 23             UwU This will throw an error?
nuzzels(a[0])
```
This throws an error because `a` is static in this instance. It only expects strings, so when `23`, the int, is passed to one of the array values, an error is thrown. Now, keep in mind that the other 8 (9?) values are empty strings; `""` s. A `nuww` is its own type, so it's not used here.

This is the same for every other variable type:

# For Loops

Alike Go, UwU++ doesn't have while loops, only for loops.

- It's more accurate that for loops *are* while loops, and not the other way around, because the original UwU++ documentation has while loops and no for loops.

Here is a basic implementation of a while loop:
```
OwO *notices a gweatew than b*
    UwU do something?
    b iws b pwus 1
stawp
```
For as long as `a` is greater than `b`, the code inside will run. In this instance, `b` will add 1 to itself every iteration until `a` is no longer greater than `b`. Now, here's a for loop:
```
OwO *notices i iws 0; i gweatew than b; i iws pwus 1*
    UwU do something?
stawp
```
In this mammoth of a for loop, the variable `i` is assigned `0`. For as long as `i` is greater than `b`, the code inside the block will execute, and then `i` will increment by `1`.

- It's worth mentioning that due to the requirement of `stawp` to make a full loop, indentation is not a necessity, but use indentation to keep your code UwUthonic, and not code like an asshole.

# If and Else Statements

I if, therefore I else.

`If` statements are written similarly to `for` statements, except with one less OwO.

Here is an example of an if-elseif-else statement.
```
*notices a gweatew than b*
    UwU do something?
    nuzzles(a pwus b)
ewse *notices b gweatew than a*
    UwU do something else?
    nuzzles(a twimes b)
ewse
    UwU do another thing?
    nuzzles("It's nyone of these things!")
```
If `a` is bigger than `b`, the code inside of the block will run. If not, then it will check if `b` is greater than `a`. If it is the code will print `a` multiplied by `b`. If that also fails, it prints the last block's message. In this case, the code will print the result of `a` plus `b`.

# Functions

Functions give the functional programming paradigm to UwU++, which lets the programmer use the same code without having to copy and paste it. Functions also support parameters, allowing the programmer to function the function of functions by functioning the function functionally.

`nyaa *func(a, b)*` - Declare a function named `func`. It has the parameters `a` and `b`.

`func(12, 20)` - Use the declared function `func`, and give it the values 12 and 20.

`nuzzels(func(12, 20))` - Print the output of `func`.

`nyaa *new_pewson(name iws "Jown Doe", age iws 18)*` - Declare a function named `new_pewson`, and give it the default values of `name` equalling `"Jown Dow"`, and `age` equalling `18`.

`new_pewson("Jane Dow")` - Use `new_pewson` and override the default value `name` with `"Jane Dow"`, still keeping the default `age` value.

`new_pewson(name iws "Jane Dow", age iws nuw)` - Use `new_pewson` and override the default values with custom values completely. This works regardless of order, *however*, function parameters in non-order must be listed after function parameters in the right order.

# String Literals

`"Hewwo, wowwd!"` This is a simple single-line string literal. This also evaluates to true, kinda.

You can add variables inside of strings like this: `"Hewwo, ${wowwd}!"`

This will convert what's in `wowwd` to a `stwing` (unless it's static, then it crashes) and modifies the string as if it were an expression. So, if `wowwd` was `"23"`, the resulting string would be `"Hewwo, 23!"`.

```
"""Hewwo,
wowwd!"""
```
This is a simple multi-line string literal, which also evaluates to true.
- Make sure that multi-line strings have no indentation inside of the speech marks, or the indentation will be included in the string.

You can also use variables inside of multi-line strings the same way:
```
"""Hewwo,
${wowwd}!"""
```