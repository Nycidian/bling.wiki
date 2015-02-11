#Congruence

In a geometric sense congruence(≅) means that two shapes have the same size and shape or each has the same size and shape as the others reflection. If by using Rigid Motions; translation, rotations, and reflection or any combination of the aforementioned on the opposite shape and both shapes become identical they are congruent.

When dealing with lists or other ordered iterables one could also look at their congruence. Shape would equate to the relation of each object in the iterable too each other object. Size would equate to the length of the iterable. 

The following would be noticeably true, `tuple('a', 'b', 'c', 'd') ≅ list('a', 'b', 'c', 'd')` but the following would also be true and perhaps not as self-evident `tuple('c', 'd', 'a', 'b',) ≅ list('b', 'c', 'd', 'a')`

One method to check an iterables shape and length is to build a relational shape. 


##Relational Shape

To see the 'Shape' of a iterable you can build an ordered iterable of ordered iterables or relational shape. Each position will have a list starting with themselves and in order add each further object to their list wrapping around adding those before it to the end. For example with `list('a', 'b', 'c', 'd')` the relational value would look like this `['abcd', 'bcda', 'cdab', 'dabc']`. As can be seen each value in the relational shape contains the entire iterable however rotated to place it's value first, this also means the length is inherent information to each value within the relational shape.

We now have a simple way to represent both the shape and length of an iterable.

##Checking Congruency

###Rotation

With rotation the Relational Shape is very close to what is needed to check if two ordered iterables are congruent, for example: `tuple('c', 'd', 'a', 'b',) ≅ list('b', 'c', 'd', 'a')`. The two relational shapes from these being `['cdab', 'dabc', 'abcd', 'bcda']` and `['bcda', 'cdab', 'dabc', 'abcd']`. It can be seen that each relational shape contains the same objects but ordered differently, however this order equates to states of rotation which is immaterial for comparing congruence. Hence instead of using a ordered iterable for the outer container a Set can be used keeping in mind that the inner iterables then must be non mutable (strings, tuples, etc.).

###Translation

Translation equates to changing the outer container of the ordered iterable,  as long as the wrapper object is ordered and iterable it is irrelevant what type or class it is. 

###Reflection

Reflection can be tested by checking a `reversed()` iterable.
