Composition is one of the [fundamental concepts in object-oriented programming](https://stackify.com/oops-concepts-in-java/). It describes a class that references one or more objects of other classes in instance variables. This allows you to model a has-a association between objects.

You can find such relationships quite regularly in the real world. A car, for example, has an engine and modern coffee machines often have an integrated grinder and a brewing unit.

## Main benefits of composition

Given its broad use in the real world, it’s no surprise that composition is also commonly used in carefully designed software components. When you use this concept, you can:

1. reuse existing code
2. [design clean APIs](https://theamiableapi.com/2012/01/16/java-api-design-checklist/)
3. change the implementation of a class used in a composition without adapting any external clients

## Reuse existing code
The main reason to use composition is that it allows you to reuse code without modeling an is-a association as you do by using [inheritance](https://stackify.com/oop-concept-inheritance/). That allows stronger encapsulation and makes your code easier to maintain as Joshua Bloch explains in the 3rd edition of his book [Effective Java](https://www.thoughts-on-java.org/review-effective-java-3rd-edition/).

The concept of composition is often used in the real world, and it should be the same in software development. A car is not an engine; it has one. And a coffee machine has a grinder and a brewing unit, but it is none of them. The car and the coffee machine integrate an engine, grinder and brewing unit via their external APIs to compose a higher level of abstraction and provide more significant value to their users.

You can do the same in software development when you design a class to keep a reference to an object and to use it in one or more of its methods.