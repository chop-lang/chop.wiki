_Chop is a statically-typed rapid prototyping language prioritising minimal development and maintenance time through the optimisation of modularity and expressiveness, and rigorous, easily-enforceable safety mechanisms._

### Official implementation
The official implementation of Chop uses a [Haskell](https://www.haskell.org/) front-end to the [Parrot VM](http://www.parrot.org/).

### Goals
A major motive behind Chop is to produce powerful, state-of-the-art tools for the implementation of programming languages and lower the entry barrier for language development. We also hope to advance the field of mainstream and research language design, encouraging more rapid adoption of new technology in the software industry.

### Features
+ EQMS (Existentially Quantified Module System) supporting inheritance/polymorphism -- see [this article](http://gbracha.blogspot.com/2009/06/ban-on-imports.html) for motivation
+ Haskell-inspired syntax
+ First-class and anonymous functions
+ First-class modules (indeed, as primitive values)
+ Dependent types
+ Hygienic macro system (still a work in progress)
+ Pattern matching
+ Dynamic-by-default typing, with powerful type-safety capabilities for when you want them
+ Semi-variadic and variadic functions (yes, even with partial application)

