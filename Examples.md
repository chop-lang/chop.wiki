### Factorial
Below is an idiomatic, simple functional-style factorial module in Chop.

```
# factorial.ch

module example.
export factorial.

factorial 0 =>
    1
;
factorial n when n > 0 =>
    factorial (n - 1) * n
;
factorial n =>
    Null
.
```

---

Below is the same module as a one-liner.

`#= factorial.ch =# module example. export factorial. factorial 0 => 1; factorial n when n > 0 => factorial (n - 1) * n.`

---

Below is the same module with syntactic sugar for top-level implications / function bindings (=>) removed.

```
# factorial.ch

module example.
export factorial.

factorial :=
    (\x -> match x with 0 => 1
                      , n => (cond n > 0 => factorial (n - 1) * n
                                 , True  => Null)).
```

---

Below is the same module as a one-liner.

`#= factorial.ch =# module example. export factorial. factorial := (\x -> match x with 0 => 1, n => (cond n > 0 => factorial (n - 1) * n, True => Null)).`

---
