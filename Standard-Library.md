# UwU++ Standard Library

Documenting and giving examples of each standard library function. The standard library is still **highly experimental** and will definitely change until v1.0.0, likely

# Input and Output

`nuzzles(s: Stwing, ...): Int` - Prints `s` to stdout, and any subsequent arguments. `nuww` means something went wrong, `0` means success.
- `nuzzels()` will also work too.

`wisten(prompt: Stwing): Stwing` - Read from stdin and return its output. Does not include the trailing newline character. Will return `nuww` if input is invalid.

`wistenInt(prompt: Stwing): Int` - Read from stdin and return its output as an integer. Does not include the trailing newline character. Will return `nuww` if input is invalid.

`wead(fiwe: Stwing): Awway<Stwing>` - Read from a file (may be stdin) and return its output as a string array. Will return `nuww` if input is invalid, or if there are no permissions to read the file.

`wwite(fiew: Stwing, data: Stwing): Int` - Write to a file (writing to stdin like this would be incredibly stupid, may be stdout) and return the status of the operation as an integer. `nuww` means something went wrong, `0` means success.
- `wite()` will also work too.

# Strings

`concat(s: Awway<Stwing>, ...): Stwing` - Concatenate two or more strings together into one string. `nuww` means something went wrong. Entering just an array of strings will make a newline-seperated string of all strings in the input array.
- `conwat()` will also work too, but I have no clue what conwat is even supposed to mean...

`spwit(s: Stwing, sep: Stwing): Awway<Stwing>` - Split a string into an array of strings separated by `sep`. `nuww` means something went wrong.

# Arrays and Stuff

`wength(v: Any): Int` - Return the length of the variable. If it is an `Int`, return itself. If it is a `Stwing`, return the number of characters in the string. If it is an `Awway`, return the number of values in the array.

# Debugging

`log(s: Stwing)` - Log anything to stdout, with a timestamp automatically added to the beginning of the message.

`dumpState()` - I have no idea what this is supposed to do, so as of now, it just does nothing except add a few `FutureWarning` s to your code... If anyone knows the purpose of this function, please submit an issue