Welcome to the grouper wiki!
============================

This is where I document use cases for the various algorithms

***

### Todd-Coxeter Algorithm
- Implemented this pretty much by reading Ken Brown's online notes
    - Cornell University, Math 7350
    - http://www.math.cornell.edu/~kbrown/7350/toddcox.pdf
- even took his examples

#### What is it used for?
- Finding group structure induced by specified rules on the group action
- More formally:
    - specify two presentations for a group G and a subgroup H
    - compute a Caley graph of the action of G on H

#### Basic use cases

`` (Todd-Coxeter-procedure ["aaa" "bbb" "abab"] ["a"]) ``

- Run the algorithm on the presentation with relations ["aaa" "bbb" "abab"] and subgroup relations ["a"]
    - letters "a" and "b" represent generators
    - string "aaa" means the first generator satisfies the relation a^3=1, i.e., has order 3
    - string "bbb" means the second generator satisfies the relation b^3=1, i.e, has order 3
    - string "abab" specifies the relation (ab)^2=1, i.e., the element ab has order 2
    - the string "a" specifies a subgroup relation a=1. 
        - This means the subgroup H is stabilized by generator a, i.e. Ha = H. 
        - clearly then, this relation causes H to contain at least the cyclic group <a> 
- Returns a (possibly infinite) lazy sequence 

