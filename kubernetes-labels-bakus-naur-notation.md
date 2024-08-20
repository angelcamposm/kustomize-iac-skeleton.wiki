## Labels

Labels are key/value pairs. 

```bnf
<valid Kubernetes label> ::= <key> <equals> <value>
```

### Keys

Valid label keys have two segments: an optional prefix and a name, separated by a slash (/).

```bnf
<key> ::= <label prefix> <slash> <name>
        | <name>
```

#### The prefix

The prefix is optional. If specified, the prefix must be a DNS subdomain: a series of DNS labels separated by dots (.)

```bnf
<label prefix> ::= <valid DNS domain>
```

> [!Note]
> The `kubernetes.io/` and `k8s.io/` prefixes are reserved for Kubernetes core components.

#### The name

The name segment is required and must be 63 characters or less.

```bnf
<name> ::= <alphanumeric character>
         | <semver>
```

### The value

Valid label value:

- must be 63 characters or less (can be empty),
- unless empty, must begin and end with an alphanumeric character ([a-z0-9A-Z]),
- could contain dashes (<kbd>-</kbd>), underscores (<kbd>_</kbd>), dots (<kbd>.</kbd>), and alphanumerics between.

The value of a label can be a valid SemVer[^1],

```bnf
<value> ::= <alphanumeric character>
          | <numeric character>
          | <semver>
```

### Backus–Naur Form Grammar for Valid Labels

Below you have the Bakus-Naur form for valid keys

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

<letter> ::= <upper case letter>
           | <lower case letter>

<upper case letter> ::= "A" | "B" | "C" | "D" | "E" | "F" | "G" | "H" | "I" 
                      | "J" | "K" | "L" | "M" | "N" | "O" | "P" | "Q" | "R"
                      | "S" | "T" | "U" | "V" | "W" | "X" | "Y" | "Z" 

<lower case letter> ::= "a" | "b" | "c" | "d" | "e" | "f" | "g" | "h" | "i"
                      | "j" | "k" | "l" | "m" | "n" | "o" | "p" | "q" | "r"
                      | "s" | "t" | "u" | "v" | "w" | "x" | "y" | "z"

<slash> ::= "/"

<underscore> ::= "_"
```

[^1]: SemVer Bakus-Naur Form Grammar can be found on his official web page.     
