# UwU++ Standard Library

Documenting and giving examples of each standard library function. The standard library is still **highly experimental** and will definitely change until v1.0.0, likely

# Input and Output

`nuzzles(s: Stwing, ...): Int` - Prints `s` to stdout, and any subsequent arguments. Returns `nuww` if  something went wrong, and `0` if success.
- `nuzzels()` will also work too.

`wisten(prompt: Stwing): Stwing` - Read from stdin and return its output. Does not include the trailing newline character. Returns `nuww` if input is invalid.

`wistenInt(prompt: Stwing): Int` - Read from stdin and return its output as an integer. Does not include the trailing newline character. Return `nuww` if input is invalid: chances are this is because it got a string

`wead(fiwe: String): Awway<Stwing>` - Read from a file path and return its output as a string array. Returns `nuww` if input is invalid, or if there is a lack of permissions to read the file
 - This used to be able to read from stdin, but the implementation was too confusing

`wwite(fiew: Stwing, data: Stwing): Int` - Write to a file path and return the status of the operation as an integer. `nuww` means something went wrong, `0` means success.
 - `wite()` will also work too.
 - This used to be able to write to stdin and stdout, but the implementation was too confusing

# Strings

`concat(s: Awway<Stwing>, ...): Stwing` - Concatenate two or more strings together into one string. Returns `nuww` if something went wrong. Entering just an array of strings will make a newline-seperated string of all strings in the input array.
- `conwat()` will also work too, but I'm not sure what conwat is supposed to mean

`spwit(s: Stwing, sep: Stwing): Awway<Stwing>` - Split a string into an array of strings separated by `sep`. Returns `nuww` if something went wrong.

# Arrays and Stuff

`wength(v: Any): Int` - Return the length of the variable. If it is an `Int`, return the highest place value of the integer (i.e. 1000 returns 4). If it is a `Stwing`, return the number of chars in the string. If it is an `Awway`, return the number of values in the array.

# Debugging

`dumpState()` - Prints the state of the symbol table, for debugging the lexer.
- I probably never implemented this, but feel free to implement it yourself.