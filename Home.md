
## Part 1: CPS
1. Recursive to Iterative CPS Transformations
* Write a CPS style iterative procedure append$, which is CPS-equivalent to append. 
* Prove that append$ is CPS-equivalent to append. That is, for lists lst1 and lst2 and a continuation procedure cont, \
(append$ lst1 lst2 cont) = (cont (append lst1 lst2)).
Prove the claim by induction (on the length of the first list), and using the applicative-eval operational semantics.

append method - 

; Signature: append(list1, list2) \
; Purpose: Append list2 to list1. \
; Type: [List<T> * List<T> -> List<T>] \
; Example: (append '(1 2) '(3 4)) => '(1 2 3 4) ; Tests: (append '() '(3 4)) => '(3 4) 

> `(define append`
>>  `(lambda (x y)`
>> >  `(if (empty? x)` 
>> >>   `y` 
>> >> >   `(cons (car x)`  
>> > >>     `(append (cdr x) y)))))`


2. Structure identity - The CPS procedure equal-trees$ receives a pair of leaf-valued trees, t1 and t2, and two continuations: succ and fail and determines their structure identity as follows:
* If t1 and t2 have the same structure, equal-trees$ returns a tree with the same structure, but where each leaf contains a pair with the leaves of the original two trees at this position (no matter whether their values agree or not).
*  Otherwise, equal-trees$ returns a pair with the first conflicting sub-trees in depth-first traversal of the trees.


## Part 2: Lazy lists
1.  Implement the reduce1-lzl procedure, which gets a binary function, an init value, and a lazy list, and returns the reduced value of the given list (where the items are reduced according to their list order).
2. Implement the reduce2-lzl procedure, which gets a binary function, an init value, a lazy list and an index n, and returns the reduce of the n first items of the given list (where the items are reduced according to their list order).
3.  Implement the reduce3-lzl procedure, which gets a binary function, an init value and a lazy list, and returns a lazy-list which contains the reduced value of the first item in the given list, the reduced value of the first two items in the given list, and so on.
4. Implement the integers-steps-from procedure, which returns a lazy list of integers from a given number with jumps according to a given number..
5. Use reduce3-lzl, map-lzl and integers-steps-from procedures in order to implements generate-pi-approximations procedure, which returns a lazy list composed of the approximations to pi according to this formula (taught in class), which converges to pi/8 when starting \
from a=1: 1/a×(a+2) + 1/(a+4)×(a+6) + 1/(a+8)∗(a+10) +... \
The first item in the returned lazy list is the approximation according to 1/a×(a+2), the second item is the approximation according to 1/a×(a+2)+1/(a+4)×(a+6), and so on.


## Part 3: Logic programing
1. Unification - What is the result of the operations? \  
 Provide all the algorithm steps, explain in case of failure.

* unify[t(s(s), G, s, p, t(K), s), t(s(G), G, s, p, t(K), U)] 
* unify[p([v | [V | W]]), p([[v | V] | W])] 
2. Logic programming - \
We would like to write a database for books. It will be composed of three types of fact:
author(Id, Name), genre(Id, name) and book(Name, AuthorId, GenreId, Length). Implement the following predicates:
* authorOfGenre(GenreName, AuthorName), that is true if an author by the name {AuthorName} has written a book belonging to the genre named {GenreName}
* longestBook(AuthorId, BookName), that is true if the longest book that an author with the ID {AuthorId} has written in titled {BookName}
* versatileAuthor(AuthorName), that is true if an author by the name {AuthorName} has written books in at least three different genres

3. Proof tree - \
Draw the proof tree for the query: 
> % Signature: natural_number(N)/1 \
> % Purpose: N is a natural number. natural_number(zero).
>>  natural_number(s(X)) :- natural_number(X). 


> % Signature: plus(X, Y, Z)/3 \
> % Purpose: Z is the sum of X and Y. 
> > plus(X, zero, X) :- natural_number(X). \
> > plus(X, s(Y), s(Z)) :- plus(X, Y, Z).

?- plus(s(s(zero)), s(X), s(s(s(s(zero))))).