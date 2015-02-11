_Chop is a rapid prototyping symbolic language prioritizing minimal development and maintenance time through the optimization of modularity and expressiveness._

### Official implementation
The official implementation of Chop uses a [Haskell](https://www.haskell.org/) frontend to the [JVM](http://en.wikipedia.org/wiki/Java_virtual_machine).

### Features
+ EQMS (Existentially Quantified Module System) supporting inheritance/polymorphism -- see [this article](http://gbracha.blogspot.com/2009/06/ban-on-imports.html) for motivation
+ Erlang-inspired bracketless, whitespace-agnostic syntax
+ Symbolic programming (like LISP)
+ First-class and anonymous functions
+ First-class modules (indeed, as primitive values)
+ First-class types (types are symbols)
+ Hygienic macro system (still a work in progress)
+ Pattern matching
+ Dynamic typing
+ Variadic functions (yes, even with partial application)
