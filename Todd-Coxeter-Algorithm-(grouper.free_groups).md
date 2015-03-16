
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
(keys (nth (Todd-Coxeter-procedure ["aaa" "bbb" "abab"] ["a"]) 4))
;(:graph :coset-meta :r-queues :comment)

;; to get the final (Caley) graph of the computation
;; Note: use last only if absolutely sure that procedure will terminate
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


#### Internals

```Clojure
;; taking a closer look at the internals of a state
(clojure.pprint/pprint 
    (nth (Todd-Coxeter-procedure ["aaa" "bbb" "abab"] ["a"]) 4))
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

;; another example
(clojure.pprint/pprint 
    (last (Todd-Coxeter-procedure ["abABB" "baBAA"] [])))
;{:graph {[1 "B"] 1, [1 "A"] 1, [1 "a"] 1, [1 "b"] 1},
; :coset-meta
; {:coset-next-label 7,
;  :equivalences {3 1, 2 1, 4 3, 5 3, 6 4},
;  :process-queue <-()-<},
; :r-queues {:scanned (), :unscanned ()},
; :comment "coincidence 2=1"}

;; code design is based on having various parts of the procedure decoupled, 
;; so makes it easy to do things like these
;; custom initializing the state and running
(let [generators ["a" "b"]
    relations ["abABB" "baBAA"]
    machine (Todd-Coxeter-builder-state-machine generators relations [])
    edge (fn [from e to] {[from e] to [to (inverse-word e)] from})
    graph (reduce into  ;; initialize with these edges
              (vector (edge 1 "a" 2) 
                      (edge 2 "b" 3) 
                      (edge 3 "A" 4)
                      (edge 4 "B" 5))) 
    ;; specify starting state as follows
    state (-> (Todd-Coxeter-builder-initial-state generators relations)
             (assoc-in [:coset-meta :coset-next-label] 6)
             (assoc :graph graph)
             (assoc-in [:r-queues :unscanned] 
                       (vector 
                         {:rel "B" :nodes [5 1] :row 5} {:rel "baBAA" :nodes [5 5] :row 5}
                         {:rel "baBAA" :nodes [1 1] :row 1} {:rel "abABB" :nodes [1 1] :row 1}
                         {:rel "baBAA" :nodes [2 2] :row 2} {:rel "abABB" :nodes [2 2] :row 2}
                         {:rel "baBAA" :nodes [3 3] :row 3} {:rel "abABB" :nodes [3 3] :row 3}
                         {:rel "baBAA" :nodes [4 4] :row 4} {:rel "abABB" :nodes [4 4] :row 4}
                         )))
    ;; lazy state sequence 
    x (take-while (comp not nil?) (iterate machine state))]  
    (last x))  ;; run 
```
- :r-queues hold the relation tables in forms of queues
    - :unscanned are relations that need to be scanned
    - :scanned are relations that have been scanned
    - the queues store relations whose action is yet undiscovered by the
      algorithm. To give on example on what a queued relation is
    - e.g. {:rel "bbb", :nodes [1 1], :row 1} indicates that procedure still
      needs to scan 1 -b-> ? -b-> ? -b-> ? -> 1
    - :row indicates to which node that relation belongs
- :coset-meta contains information required for coincidence processing
    - :equivalences is a hash-map that stores node equivalances
        - e.g. :equivalences {3 1, 2 1, 4 3, 5 3, 6 4} means node 3 equivalent to 1, node 2 to 1, etc...
    - :process-queue used to process nodes in order
    - :coset-next-label is the next node label to be assigned

