Chop's syntax is defined by the following Extended Backus-Naur Form (currently unstable, may be full of problems):

```
(* TODO rewrite so that `|' and `,' precedence is correct (it's currently backwards) *)

module = { ws | comment }, module statement, [ws], ".", { ws, statement - module statement | comment };

statement = module statement | bind statement | lambda bind statement, [ws], ".";

module statement = "module", ws, module name, ws
                 , (uses clause)
                 | (uses clause, [ws], ";", [ws], exports clause)
                 | (uses clause, [ws], ";", [ws], exports clause, [ws], ";", [ws], extends clause)
                 | (uses clause, [ws], ";", [ws], extends clause)
                 | (uses clause, [ws], ";", [ws], extends clause, [ws], ";", [ws], exports clause)
                 | (exports clause)
                 | (exports clause, [ws], ";", [ws], uses clause)
                 | (exports clause, [ws], ";", [ws], uses clause, [ws], ";", [ws], extends clause)
                 | (exports clause, [ws], ";", [ws], extends clause)
                 | (exports clause, [ws], ";", [ws], extends clause, [ws], ";", [ws], uses clause)
                 | (extends clause)
                 | (extends clause, [ws], ";", [ws], uses clause)
                 | (extends clause, [ws], ";", [ws], uses clause, [ws], ";", [ws], exports clause)
                 | (extends clause, [ws], ";", [ws], exports clause)
                 | (extends clause, [ws], ";", [ws], exports clause, [ws], ";", [ws], uses clause)
                 ;

exports clause = "exports", ws, symbol, { [ws], ",", [ws], symbol };

extends clause = "extends", ws, module path;

uses clause = "uses", ws
            , [symbol, [ws], ":", [ws]]
            , "_" | strict module accessor
            , [[ws], map]
            , { [ws], ","
              , [ws], [symbol, [ws], ":", [ws]]
              , "_" | strict module accessor
              , [[ws], map]
              }
            ;

bind statement = symbol, ws, ":=", ws, expression series;

lambda bind statement = symbol, ws, { pattern, ws }, "=>", ws, expression series;

expression series = expression, { [ws], ";", [ws], expression };

expression = bind statement
           | lambda bind statement
           | map
           | list
           | range comprehension
           | list comprehension
           | cond expression
           | match expression
           | symbol
           | constant
           | module accessor
           | ("(", [ws], [expression, { ",", expression }], [ws], ")")
           ;

pattern = hole
        | symbol
        | constant
        | module accessor
        | ("[", [ws], [pattern, { ",", pattern }], [ws], "]")
        | ("(", [ws], [pattern, { ",", pattern }], [ws], ")")
        | ("{", [ [ws], symbol
                , [ws], ":"
                , [ws], pattern
                , { [ws], ","
                  , [ws], symbol
                  , [ws], ":"
                  , [ws], pattern
                  }
                ]
              , [ws], "}")
        ;

map = "{", [ws], symbol
         , [ws], ":"
         , [ws], expression
         , { [ws], ","
           , [ws], symbol
           , [ws], ":"
           , [ws], expression
           }
         , [ws], "}"
    ;

list = "[", [ws], [expression], { [ws], ",", [ws], expression }, [ws], "]";

range comprehension = "[", [ws], integer, [[ws], ",", [ws], integer], [ws], "..", [ws], [integer, [ws]], "]";

list comprehension = "[", [ws], expression, [ws],
                     "|", [ws], pattern, [ws], "<-", [ws], expression, [ws],
                     { ",", [ws], pattern, [ws], "<-", [ws], expression, [ws] },
                     "]"
                     ;

cond expression = "cond"
                , ws, expression
                , [ws], "->"
                , [ws], expression series
                , { [ws], ","
                  , [ws], expression
                  , [ws] "->"
                  , [ws], expression series
                  }
                ;

match expression = "match", ws
                 , expression, ws
                 , "with", ws
                 , pattern, [ws], "->", [ws], expression, 
                 , { [ws], ",", [ws], pattern, [ws], "->", [ws], expression }
                 ;

module accessor = symbol, ".", { symbol, "." }, symbol;

strict module accessor = module name, ".", { module name, "." }, symbol;

module path = module name, { ".", module name };

quoted symbol = "'", symbol;

symbol = letter | symbol special character - "-", { letter | digit | symbol special character };

module name = letter | "-", { letter | digit | "-" | "_" };

hole = "_";

constant = "Null" | boolean | number | string | quoted symbol;

string = "\"", { ? UTF-8 ? | "\\\"" }, "\"";

number = integer, [".", { digit }];

integer = ["-"], digit, { digit };

boolean = "True" | "False";

keyword = "with" | "where" | "match" | "cond" | "module";

letter = "a" | "b" | "c" | "d" | "e" | "f" | "g" | "h" | "i" | "j" | "k"
       | "l" | "m" | "n" | "o" | "p" | "q" | "r" | "s" | "t" | "u" | "v"
       | "w" | "x" | "y" | "z"
       | "A" | "B" | "C" | "D" | "E" | "F" | "G" | "H" | "I" | "J" | "K"
       | "L" | "M" | "N" | "O" | "P" | "Q" | "R" | "S" | "T" | "U" | "V"
       | "W" | "X" | "Y" | "Z"
       ;

symbol special character = "!" | "@" | "$" | "%" | "^" | "&" | "*" | "~"
                         | "?" | "+" | "/" | "=" | "_" | "<" | ">" | "-"
                         ;

digit = "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9"; 

ws = " " | "\n" | "\r" | "\t", { " " | "\n" | "\r" | "\t" };
```

