# Welcome to the grouper wiki!

This is my experimentation with writing a computational group library in a
functional programming langugage. 

Used a lot of Groups, Algorithms and Programming [GAP] before. Its a great package with
a ton of libraries. However its design is very OO based with strong-typing.
Wondering if there could be a better design, and trying to hack it up.
- instead of OO, would Clojure's type-based or multimethod based dispatch 
  add more flexibility for such a library?
- can we use functional programming to introduce concurrency in the
  libraries?
- would immutabiltiy in functional deliever a better teaching experience,
  - being closer to math
  - being immutable which naturally produces a step-by-step trace of algorithm steps
