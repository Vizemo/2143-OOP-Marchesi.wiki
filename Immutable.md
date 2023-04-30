## Mutability
Recall from [Basic Java when we discussed snapshot diagrams](http://web.mit.edu/6.005/www/fa15/classes/02-basic-java/#snapshot_diagrams) that some objects are immutable: once created, they always represent the same value. Other objects are mutable: they have methods that change the value of the object.

[String](http://docs.oracle.com/javase/8/docs/api/?java/lang/String.html) is an example of an immutable type. A String object always represents the same string. [StringBuilder](http://docs.oracle.com/javase/8/docs/api/?java/lang/StringBuilder.html) is an example of a mutable type. It has methods to delete parts of the string, insert or replace characters, etc.
reassigning a variable

Since String is immutable, once created, a String object always has the same value. To add something to the end of a String, you have to create a new String object:
> String s = "a";

> s = s.concat("b"); // s+="b" and s=s+"b" also mean the same thing

## Risks of mutation

Mutable types seem much more powerful than immutable types. If you were shopping in the Datatype Supermarket, and you had to choose between a boring immutable String and a super-powerful-do-anything mutable StringBuilder, why on earth would you choose the immutable one? StringBuilder should be able to do everything that String can do, plus set() and append() and everything else.

The answer is that immutable types are safer from bugs, easier to understand, and more ready for change. Mutability makes it harder to understand what your program is doing, and much harder to enforce contracts. Here are two examples that illustrate why.
<br><br>
![Screenshot 2023-04-29 220610](https://user-images.githubusercontent.com/91359207/235333556-10b76737-691d-47b6-adeb-1bed736bbfad.png)
