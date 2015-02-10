### Hello world!
You know what this is.
```
# HelloWorld.ch
module HelloWorld exports main.

main =>
    println "Hello, world!"
.
```

### Factorial
Below is a function factorial algorithm.

```
# Factorial.ch

module Factorial exports factorial.

factorial 0 =>
    1
.
factorial n when n > 0 =>
    factorial (n - 1) * n
.
factorial n =>
    Null
.
```

---

Below is the same module as a one-liner.

`#= factorial.ch =# module Example exports factorial. factorial 0 => 1. factorial n when n > 0 => factorial $ (n - 1) * n. factorial n => Null.`

---

Below is the same module with syntactic sugar for top-level implications / function bindings (=>) removed.

```
# factorial.ch

module Example exports factorial.

factorial :=
    (\x -> match x with 0 => 1
                      , n => (cond n > 0 -> factorial $ (n - 1) * n
                                 , True  -> Null))
.
```

---

Below is the same module as a one-liner.

`#= factorial.ch =# module Example exports factorial. factorial := (\x -> match x with 0 => 1, n => (cond n > 0 -> factorial $ (n - 1) * n, True -> Null)).`

### FizzBuzz
The classic FizzBuzz program:

```
# FizzBuzz.ch
module FizzBuzz exports fizzbuzz.

fizzbuzz ns =>
    map fizzbuzzify [1..ns]
    where fizzbuzzify n =>
              cond n % 15 = 0 -> "FizzBuzz"
                 , n %  5 = 0 -> "Buzz"
                 , n %  3 = 0 -> "Fizz"
                 , True       -> n
.
```

### EQMS example
Below is a module that leaves some undefined dependencies, so it cannot be instantiated without those dependencies (`MP3Player` and `Brain`) being satisfied.

```
 # MP3Listener.ch
 #================
 # A module for those who listen to MP3-format music! :)
 # 
 # This module uses only core language features; no
 # non-standard macros are used.
 # 
 # All imported modules are capable of being overridden
 # explicitly in a module importing MP3Listener.
 #=======================================================
 # `listen-to-song` and `listen-to-album` are examples
 # of partial application.
 #=======================================================
 # This file uses the MIT License.
=#

module MP3Listener uses MP3Player: _ { AudioOutput: Headset }
                      , Headset: Audio.Headset { AudioDevice: MP3Player }
                      , decode: Audio.MP3.Decoder.decode
                      , Music: Audio.Music
                      , Brain: _
                 ; exports listen-to-music
                         , enjoy-song
.



listen-to-music music =>
    (match type music with 'Song  => listen-to-song
                         , 'Album => listen-to-album) music
.

# `<>` denotes point-free notation.
listen-to-song :=
    MP3Player.play <> decode
.

listen-to-album :=
    map listen-to-song
.

enjoy-song headset-playing song =>
    cond headset-playing -> Brain.enjoy song
       , True            -> Brain.be-bored
.
```

Now we can easily create the following modules (by extending MP3Listener), which still leave the `Brain` dependency undefined, so they are incapable of instantiation as well.

```
 # ZuneListener.ch
 #=================
 # This file uses the MIT License.
=#

module ZuneListener extends MP3Listener { MP3Player: Audio.Device.Zune }.
```

```
 # IPodListener.ch
 #=================
 # This file uses the MIT License.
=#

module IPodListener extends MP3Listener { MP3Player: Audio.Device.IPod }.
```

Finally, since the following modules satisfy all quantified dependencies, they can be instantiated.

```
 # HumanZuneListener.ch
 #======================
 # This file uses the MIT License.
=#

module HumanZuneListener extends ZuneListener { Brain: Animal.Human.Brain }.
```

```
 # XenomorphZuneListener.ch
 #==========================
 # This file uses the MIT License.
=#

module XenomorphZuneListener extends ZuneListener { Brain: Animal.Xenomorph.Brain }.
```

```
 # HumanIPodListener.ch
 #==========================
 # This file uses the MIT License.
=#

module HumanIPodListener extends IPodListener { Brain: Animal.Human.Brain }.
```

```
 # XenomorphIPodListener.ch
 #==========================
 # This file uses the MIT License.
=#

module XenomorphIPodListener extends IPodListener { Brain: Animal.Xenomorph.Brain }.
```

