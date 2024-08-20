## Labels

Labels are key/value pairs. 

```bnf
<valid kubernetes label> ::= <key> <equals> <value>
```

### Keys

Valid label keys have two segments: an optional prefix and name, separated by a slash (/).

```bnf
<key> ::= <label prefix> <slash> <name>
        | <name>
```

#### The prefix

The prefix is optional. If specified, the prefix must be a DNS subdomain: a series of DNS labels separated by dots (.)

```bnf
<label prefix> ::= <valid DNS domain>
```

#### The name

The name segment is required and must be 63 characters or less.

```bnf
<name> ::= <alphanumeric character>
         | <semver>
```

### The value

```bnf
<value> ::= <alphanumeric character>
          | <numeric character>
          | <semver>
```

### Backus–Naur Form Grammar for Valid Labels

Below you have the Bakus-Naur form for valid keys

```bnf
<semver> ::= <version core>

<version core> ::= <major> <dot> <minor> <dot> <patch>

<major> ::= <numeric character>

<minor> ::= <numeric character>

<patch> ::= <numeric character>
```

Basic Bakus-Naur definitions

```bnf
<alphanumeric character> ::= <letter>
                           | <letters>
                           | <word> <non-digit> <word>

<numeric character> ::= "0"
          | <positive number>
          | <positive numbers>

<non-digit> ::= <dash>
              | <underscore>
              | <dot>

<dash> ::= "-"

<digits> ::= <digit>
           | <digit> <digits>

<digit> ::= "0" 
        | <digit excluding zero>

<digit excluding zero> ::= "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9"

<dot> ::= "."

<equals> ::= "="

<letters> ::= <letter>
            | <letter> <letters>

<letter> ::= "A" | "B" | "C" | "D" | "E" | "F" | "G" | "H" | "I" | "J" | "K" | "L" | "M" | "N" | "O" | "P" | "Q" | "R" | "S" | "T" | "U" | "V" | "W" | "X" | "Y" | "Z" 
           | "a" | "b" | "c" | "d" | "e" | "f" | "g" | "h" | "i" | "j" | "k" | "l" | "m" | "n" | "o" | "p" | "q" | "r" | "s" | "t" | "u" | "v" | "w" | "x" | "y" | "z"

<slash> ::= "/"

<underscore> ::= "_"
```
