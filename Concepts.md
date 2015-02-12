#Congruence

In a geometric sense congruence(≅) means that two shapes have the same size and shape or each has the same size and shape as the others reflection. If by using Rigid Motions; translation, rotations, and reflection or any combination of the aforementioned on the opposite shape and both shapes become identical they are congruent.

When dealing with lists or other ordered iterables one could also look at their congruence, one just must find analogies for each term.

###Shape

Shape in geometry has to deal with how relate to themselves. The shape of a circle is seen by its diameter which is the measure between it's center and edge. the shape of a polygon is seen by the length of each side and the angle between them. So in a computational sense the shape of a ordered list would be seen by looking at each object in a list and their relation to each other.

###Size

Size would equate to the length of the iterable. 

###Translation

Translation is simply taking an object and moving each part of it equally in a direction. In a computational sense an ordered iterable could be considered to move between containers. 

###Reflection

Reflection is perhaps the easiest to seen an analogy for as a ordered iterable is essentially a line and a reflection of a line is simply reversing the order of the points.

###Rotation

For rotation if you look at an ordered iterable in a [modular](http://en.wikipedia.org/wiki/Modular_arithmetic) fashion you can then rotate it as the list positions wrap around.
 

Keeping the above in mind, the following is true.

`list('a', 'b', 'c', 'd') ≅ list('a', 'b', 'c', 'd')`

The above should be blatantly obvious as they are the same. However, this next comparison would also be true and not self-evident at all.

`tuple('b', 'a', 'd', 'c') ≅ list('b', 'c', 'd', 'a')`

In this case we can follow the rules to see if the iterable are congruent.

Translate: Fairly simple, just move the second iterable to a tuple.

`tuple('b', 'a', 'd', 'c') ≅ tuple('b', 'c', 'd', 'a')`

Reflection: Use `reversed()` on the second iterable.

`tuple('b', 'a', 'd', 'c') ≅ tuple('a', 'd', 'c', 'b')`

_At this point you likely can see the two lists are congruent._

Rotation: lastly pop the first 3 items on the second iterable and place them in order on the back.

`tuple('b', 'a', 'd', 'c') ≅ tuple('b', 'a', 'd', 'c')`


The downfall of this method is you have to know the exact steps to take in to get this which is trivial in the case of translation and reflection but could become monumentally non-trivial in the case of rotation. There is a better solution, a method to check an iterables shape and length independent of its translation, reflection or rotation. 


##Relational Shape

To see the shape and length of a iterable you can build an iterable of ordered iterables, a 'Relational Shape.' 

Each position will have a list starting with themselves and in order add each further object to their list wrapping around adding those before it to the end. For example with the following.

`list('a', 'b', 'c', 'd')` 

The relational value would look like thus. 

`['abcd', 'bcda', 'cdab', 'dabc']` 

As can be seen each value in the relational shape contains the entire iterable however rotated to place it's value first, this also means the length is inherent information to each value within the relational shape.

##Checking Congruency

###Rotation

With rotation the Relational Shape is very close to what is needed to check if two ordered iterables are congruent, for example: `tuple('c', 'd', 'a', 'b',) ≅ list('b', 'c', 'd', 'a')`. The two relational shapes from these being `['cdab', 'dabc', 'abcd', 'bcda']` and `['bcda', 'cdab', 'dabc', 'abcd']`. It can be seen that each relational shape contains the same objects but ordered differently, however this order equates to states of rotation which is immaterial for comparing congruence. Hence instead of using a ordered iterable for the outer container a Set can be used keeping in mind that the inner iterables then must be non mutable (strings, tuples, etc.).

###Translation

Translation equates to changing the outer container of the ordered iterable,  as long as the wrapper object is ordered and iterable it is irrelevant what type or class it is. 

###Reflection

Reflection can be tested by checking a `reversed()` iterable.