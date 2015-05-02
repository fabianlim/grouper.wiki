
## Scherier-Sims Algorithm
- Implemented this pretty much from Scott Murray's master thesis
    - http://www.maths.usyd.edu.au/u/murray/research/essay.pdf

#### What is it used for?
- Performing tree searches over groups. 
- Search tree typically enormous since there is a leaf node for
  every group element
- Algorithm provides an efficient representation of the search tree
  using what is called a *base* and *strong generating set*

#### Basic use cases

``` Clojure
;; grouper.permutation-groups aliased as pg

;; consider the Mathieu11 group with the following generators
(def Mathieu11 (vector 
  (pg/cyc-notation [1 10] [2 8] [3 11] [5 7]) 
  (pg/cyc-notation [1 4 7 6] [2 11 10 9])))

;; first construct a partial base and strong generating set (partial-BSGS)
;; we start with a partial base [1 2]
(def p-bsgs (partial-BSGS [1 2] [] Mathieu11))
; {:base [1 2],
;  :generating-set
;  (vector {7 4, 1 6, 4 1, 6 7, 2 9, 11 2, 9 10, 10 11}
;   {7 5, 1 10, 3 11, 2 8, 11 3, 5 7, 10 1, 8 2}
;   {7 5, 1 10, 3 11, 2 8, 11 3, 5 7, 10 1, 8 2}
;   {7 6, 1 4, 4 7, 6 1, 2 11, 11 10, 9 2, 10 9})}

;; then we pass the partial-BSGS to the Scherier-Sims
;; construct an initla state first
(def init-state (Scherier-Sims-initial-state p-bsgs) 

;; this constructs the bsgs 
(def bsgs (last (take-while (comp not nil?) 
               (iterate Schreier-Sims init-state))))

;; the bsgs allows you to check membership
(BSGS-check-group-membership bsgs (pg/cyc-notation [1 2]))  ; false
(BSGS-check-group-membership 
    bsgs (pg/cyc-notation [4 10 6 7] [5 9 11 8]))  ; true

;; the bsgs allows you to generate random elements

(BSGS-random-element bsgs)
;; {7 9, 1 10, 4 6, 6 4, 3 8, 2 11, 11 3, 9 5, 5 7, 10 2, 8 1}
```
