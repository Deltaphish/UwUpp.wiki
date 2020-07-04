## IO
~~~~
nuzzels(expr) :: Print expr to stdout
wisten() :: Read from stdin to String
wistenInt() :: Read from stdin to Int, crash on fail to parse
wead(path : Str) :: Read file to String array, seperated by newlines
wite(path : Str, contents : Str) :: Write contents to file at path
~~~~

## Strings
~~~~
conwat(strs : StrArray) :: Concats StrArray to Str
conwat(strs : StrArray, sep : Str) :: Concat StrArray to Str, seperated by sep

spwit(str : Str, sep : Str) :: Seperate Str to StrArray by sep
~~~~

## Array
~~~~
wength(ints : IntArr) :: Length of array as Int
wength(strs : StrArr) :: Length of array as Int
~~~~

## Debug
~~~~
dumpState() :: Print state of symbol table 
~~~~
