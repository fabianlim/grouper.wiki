
## Todd-Coxeter Algorithm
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

``` Clojure
;; runs the procedure
(Todd-Coxeter-procedure ["aaa" "bbb" "abab"] ["a"]) 

;; take the first 10 states in the sequence
(take 10 (Todd-Coxeter-procedure ["aaa" "bbb" "abab"] ["a"]))

;; the sequence is actually a state sequence of intermediate computations
;; a state is a hash-map with various 
;; try this to get the map keys
;(:graph :coset-meta :r-queues :comment)
(keys (nth (Todd-Coxeter-procedure ["aaa" "bbb" "abab"] ["a"]) 4))

(clojure.pprint/pprint (keys (nth (Todd-Coxeter-procedure ["aaa" "bbb" "abab"] ["a"]) 4)))

;{:graph {[2 "B"] 1, [1 "B"] nil, [1 "b"] 2, [1 "A"] 1, [1 "a"] 1},
; :coset-meta
; {:coset-next-label 3, :equivalences {}, :process-queue <-()-<},
; :r-queues
; {:scanned [],
;  :unscanned
;  ({:rel "bbb", :nodes [1 1], :row 1}
;   {:rel "bab", :nodes [1 1], :row 1}
;   {:rel "aaa", :nodes [2 2], :row 2}
;   {:rel "bbb", :nodes [2 2], :row 2}
;   {:rel "abab", :nodes [2 2], :row 2})},
; :comment "new-node [1,b]=2"}

;; to get the final (Caley) graph of the computation
;; Note: use last only absolutely sure will terminate
(:graph (last (Todd-Coxeter-procedure ["aaa" "bbb" "abab"] ["a"])))
;{[4 "A"] 3,
; [2 "b"] 3,
; [3 "B"] 2,
; [2 "B"] 1,
; [3 "a"] 4,
; [4 "B"] 4,
; [4 "a"] 2,
; [2 "a"] 3,
; [1 "B"] 3,
; [4 "b"] 4,
; [1 "A"] 1,
; [2 "A"] 4,
; [3 "A"] 2,
; [1 "a"] 1,
; [1 "b"] 2,
; [3 "b"] 1}
```

- Run the algorithm on the presentation with relations ["aaa" "bbb" "abab"] and subgroup relations ["a"]
    - letters "a" and "b" represent generators
    - string "aaa" means the first generator satisfies the relation a^3=1, i.e., has order 3
    - string "bbb" means the second generator satisfies the relation b^3=1, i.e, has order 3
    - string "abab" specifies the relation (ab)^2=1, i.e., the element ab has order 2
    - the string "a" specifies a subgroup relation a=1. 
        - This means the subgroup H is stabilized by generator a, i.e. Ha = H. 
        - clearly then, this relation causes H to contain at least the cyclic group <a> 
- Returns a (possibly infinite) lazy sequence 
- state is a hash-map with the following keys
    - :graph describes the group action
    - :comment a string descrbing what was computed in that particular state
    - :r-queues the relation tables [internals]
    - :coset-meta meta-information on the cosets [internals]
- graph is a hash-map describing group action on the cosets
    - character case is inversed to indicate inverse operation
    - e.g., "A" is the inverse of "a"
    - node numbers are automatically assigned
        - numbers label cosets of the subgroup H
        - the number 1 is reserved to indcate H itself
    - [4 "A"] 3 means node 4, under the inverse action of generator "a", goes to
      node 3


#### 

