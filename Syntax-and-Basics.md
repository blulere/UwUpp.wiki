# Basics
The absolute fundamentals of UwU++.

# Comments
The elusive single-line comment.
```
UwU ish dis a comment?
```
`UwU` is the comment declarator, `?` is the single-line comment terminator. It doesn't actually do anything *for sanity's sake*, but use it to keep your code UwUthonic.

```
UwU                             ?
UwU Dis is a bunch of comments  ?
UwU blah blah blahhhh           ?
UwU                             ?
```
Even more comments. Block comments were also removed for sanity's sake, string literal the hell up if you really need those

---

`nuzzles("Hello World")` - Prints "Hello World" to the stdout
`nuzzles(1234)` - Prints 1234 to the stdout. The type paradigm is dynamic by default but can be changed to static by making a type annotation, like TypeScript, more on that later...

- For compatibility reasons, `nuzzels()` (minor spelling mistake) should simply call `nuzzles()`, alongside all of the other replaced names in UwU++; but they probably shouldn't be removed entirely, just deprecated.

# Arithmetic
Arithmetic is math. Chemistry is meth. Don't get the two confused

---

## Assignment
Assignment is done in two different ways:
`iws` is the most standard way.:
```
a iws 2
```
There is also `ish`, which is the same thing.
```
a ish 2
```
It's recommended to use `iws`, but feel free to use `ish` -- it's up to you.

## Addition
Addition is done using `pwus`.

`c iws a pwus b` - Create a variable named `c`, which is equal to the result of `a` plus `b`. No, you don't get to use `+` like the rest of the languages. You made this commitment

## Subtraction
Subtraction is done using `minuws`.

`c iws a minuws b` - Now `c` is equal to the result of `a` minus `b`.

## Multiplication
Multiplication is done using `twimes`.

`c iws a twimes b` - `c` is `a` multiplied by `b` now.

## Division
Division is done using `diwide`.

`c iws a diwide b` - `c` is `a` divided by `b` now.

## Modulus

- The original UwU++ documentation makes no mention of modulus.

Modulus calculates the remainder given when a number is divided by another number. This can be useful when calculating overshoots, truncating values, or working with a random number generator, and more.

Modulus is done using `moduwo`.

`c iws a moduwo b` - `c` will become `a` mod `b`.

Still confused? I've got you:

`nuzzels(12 moduwo 2)` - Prints the result of 12 mod 2. 12 divided by 2 is 6, and there is nothing left over, so the result is 0.

`nuzzels(10 moduwo 7)` - Prints the result of 10 mod 7. 10 divided by 7 is... a number, and if you were to take off the remainder of that, you'd get 3 left over. Bad example, once more...

`nuzzels(100 moduwo 30)` - This does 100 mod 30. 100 divided by 30 lets you put 30 into 100 3 times, and you get 10 left over. The 10 isn't 30, so that's the remainder, which just so happens to be the result; the result is 10.

Still confused? I don't got you, [but Wikipedia does](https://simple.wikipedia.org/wiki/Operation_(mathematics)#Modulation).

## Augmented Operators
An augmented operator is one that does arithmetic and assignment in one go. The most well-known examples would be `++` or `+=`.
Because UwU++ uses words and not symbols for arithmetic, this is not implemented at all:
`iws pwus 1` seems too much like `iws +1`, which assigns positive 1, not plus 1.

# Arithmetic: Constants

These are *mostly* optional.

`twue` - True. As an `Int`, this is any non-zero number, typically `1`.

`fawse` - False. As an `Int`, this is `0`.

- If you do not wish to use these constants, feel free to use `0` and `1` -- they will be type-casted to `false` and `true` anyways.

`nuww` - None, NULL, nil, nul. Kinda like false, but more dangerous. *Technically* this is a pointer to 0x00, so if you have support for pointers, you do not have to use `nuww`.

# Operators

Operators are quite straight-forward, and work the same as basically any other language. The difference is that they're spelt out.

## Greater than

`a gweatew twan b` - Checks if `a` is greater than `b`.

`1 gweatew twan 0` - Evaluates to true, because 1 is bigger than 0.

## Less than

`a wess twan b` - Checks if `a` is less than `b`.

`0 wess twan 1` - Evaluates to true, because 0 is indeed smaller than 1.

## Equal to

`a eqwaw twoo b` - Checks if `a` is equal to `b`.

`3 equaw twoo 2 pwus 1` - Evaluates to true, because 2+1=3, and 3 is 3.

## Logic

`and` is and.

`ow` is or.

`nyot` is not.

## ...or equal to

'Or equal to's **don't really exist** in UwU++, instead chain together a -`twan` comparison, an `ow`, and a `eqwaw twoo` comparison. **But you have to be careful...**

`a iws gweatew twan b` - This will throw an error, because this, to the interpreter, seems like `a [ASSIGNMENT] [COMPARISON] b`, which doesn't make sense.

This shows the correct way to use 'or equal to's:
```
*notices a gweatew than b or a eqwaw to b*
    UwU is thewe some code hewe?
stawp
```

which appears like `a [COMPARISON] b [OR] a [COMPARISON] b`. For reference, in C, this would look like:
```C
if(a >= b) {
    // some code here
}
```
or, to match the way it works in UwU++:
```C
if(a > b || a == b) {
    // some code here
}
```

# Variables

Variables store data in memory addresses.

- The original UwU++ had no support for any variables that weren't integers, probably for easy implementation into Deltaphish's interpreter. This  version of UwU++ does not follow that, it's up to you how you implement these features, just try not to add anything undocumented

Variables can be `Int`, `Fwoat`, `Stwing` and `Boowean`.
Every variable can also be casted to `nuww`, usually reserved for it being an error, until proper error handling is implemented.
- Pointers (or low level control of memory) are not officially supported just yet.

You do not need to specify the type of variable when defining one, but you can use a type annotation to create a static variable, more on that later...

All variables are deleted when a function reaches the end of its loop; this includes the global scope. If you would like to make a variable persist even after the function has reached the end of its loop, make a memory leak or just do a [jdh](https://www.youtube.com/watch?v=aJt2POa9oCM) I guess

`a iws 23` - Define the variable `a` and set it to the value 23. 

`b iws a` - Define the variable `b` and set it to the variable `a`, which is 23.
- This won't work if `a` doesn't exist.

---

## Static Typing

You can define static variables by type annotating it, like in TypeScript.

`a: Int iws 23` - Define the variable `a` as an int and set it to the value `23`. If this variable is assigned another type, it will raise an error.

If a variable is not annotated on creation, it will have dynamic type.

```
a: Int iws 23
a iws "hewwo" UwU this wiww thwow an ewwow?
```

```
a iws 23
a iws "hewwo" UwU this wiww wowk fine?
```

---

If you need to create a variable without initialising it (which can be dangerous), simply declare it as `nuww`.
- This *should* throw a warning during compilation or before runtime, if possible.

`a iws nuww` - Define the variable `a` as `nuww`, giving it a memory address but no contents, more on that later...

- Manual memory management may come in the near future.

## Arrays

Arrays are initialised similarly to how a C++ `std::vector` is initialised. **Arrays are zero-indexed**, which means the first value inside of an array would be at number 0, not 1.

`a iws awway<10>` - Defines `a` as an array of length `10`.

```
a iws awway<10>
a[0] iws "Hewwo, wowwd!"
nuzzels(a[0])
```
Defines `a` as an array with length `10`, stores the first value as `"Hewwo, wowwd!"`, then prints it out.
- Keep in mind that the other 9 values are `nuww` s. However, they don't *have* to be `nuww` s:

```
a: stwing iws awway<10>
a[0] iws "Howá, mama!"
a[1] iws 23             UwU This wiww thwow an ewwow?
nuzzles(a[0])
```
This throws an error because `a` is static in this instance. It only expects strings, so when `23`, the int, is passed to one of the array values, an error is thrown. Now, keep in mind that the other 8 (9?) values are empty strings; `""` s. A `nuww` is its own type, so it's not used here.

This is the same for every other variable type.

# For Loops

Previously, UwU++ did not have while loops, only for loops.
**This has been completely reversed for simplicity**. Now **only while loops exist**, and for loops must be implemented yourself.


Here is a basic implementation of a while loop:
```
OwO *notices a gweatew than b*
    UwU do something?
    b iws b pwus 1
stawp
```
For as long as `a` is greater than `b`, the code inside will run. In this instance, `b` will add 1 to itself every iteration until `a` is no longer greater than `b`. Now, here's a for loop:
```
i iws 0
OwO *notices i gweatew than b*
    UwU do something?
    i iws i pwus 1
stawp
```
This is just a while loop with an extra variable `i` and an incrementor at the end. Syntactically, this is what a for loop does.

- It's worth mentioning that due to the requirement of `stawp` to make a full loop, indentation is not a necessity, but use indentation to keep your code UwUthonic, and not make it look bad.
- This also means that using tabs in a spaces file, and vice versa, will not causes issues, like in Python.

# If and Else Statements

I if, therefore I else.

`If` statements are written similarly to `for` statements, except with one less OwO.
If-else statements cannot be written on one line, for the sake of the lexer's sanity.

Here is an example of an if-elseif-else statement.
```
*notices a gweatew than b*
    UwU do something?
    nuzzles(a pwus b)
ewse *notices b gweatew than a*
    UwU do something ewse?
    nuzzles(a twimes b)
ewse
    UwU do anothew thing?
    nuzzles("It's nyone of these things!")
stawp
```

- While using `ewse **` should be okay to implement, you can also replace it with `ewif **` in case issues arise with the former implementation; therefore, the `else-if` statement is implemented, but unneeded.

If `a` is bigger than `b`, the code inside of the block will run. If not, then it will check if `b` is greater than `a`. If it is, the code will print `a` multiplied by `b`. If that also fails, it prints the last block's message.

# Functions

Functions give the functional programming paradigm to UwU++ (to match its Haskell upbringings), which allows the programmer use the same code without having to copy and paste it. Functions also support parameters, allowing the programmer to function the function of functions by functioning the function functionally.

`nyaa *func(a, b)*` - Declare a function named `func`. It has the parameters `a` and `b`.

`func(12, 20)` - Use the declared function `func`, and give it the values 12 and 20.

`nuzzels(func(12, 20))` - Print the output of `func`.

`nyaa *new_pewson(name iws "Jown Doe", age iws 18)*` - Declare a function named `new_pewson`, and give it the default values of `name` equalling `"Jown Dow"`, and `age` equalling `18`.

`new_pewson("Jane Dow")` - Use `new_pewson` and override the default value `name` with `"Jane Dow"`, still keeping the default `age` value.

`new_pewson(name iws "Jane Dow", age iws nuw)` - Use `new_pewson` and override the default values with custom values completely. This works regardless of order, *however*, function parameters in non-order must be listed after function parameters in the right order.

## Pure Functional Programming
The return value of functions can also be piped directly into another function, to provide further modulation in only one simple step:

```
nyaa *sampwe(stwing: Stwing)*
    wetuwn stwing twimes 2

nuzzles(new_pewson().sampwe())
```

A function terminates using `wetuwn` instead of `stawp`. If the function is `void`, it can simply return nothing.

```
new_stwing iws "Hewwo, Wowwd!".sampwe()
```

- This may be incorrect. If so, please leave an issue, because I don't know much about pure functional programming

# String Literals

`"Hewwo, wowwd!"` This is a simple single-line string literal. This also evaluates to true, technically

You can add variables inside of strings like this: `"Hewwo, ${wowwd}!"`

This will convert what's in `wowwd` to a `stwing` (unless it's static, then it crashes) and modifies the string as if it were an expression. So, if `wowwd` was `"23"`, the resulting string would be `"Hewwo, 23!"`.

```
"""Hewwo,
wowwd!"""
```
This is a simple multi-line string literal, which also evaluates to true.

You can also use variables inside of multi-line strings the same way:
```
"""Hewwo,
${wowwd}!"""
```