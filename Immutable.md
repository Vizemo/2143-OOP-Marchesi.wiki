## Mutability
Recall from [Basic Java when we discussed snapshot diagrams](http://web.mit.edu/6.005/www/fa15/classes/02-basic-java/#snapshot_diagrams) that some objects are immutable: once created, they always represent the same value. Other objects are mutable: they have methods that change the value of the object.

[String](http://docs.oracle.com/javase/8/docs/api/?java/lang/String.html) is an example of an immutable type. A String object always represents the same string. [StringBuilder](http://docs.oracle.com/javase/8/docs/api/?java/lang/StringBuilder.html) is an example of a mutable type. It has methods to delete parts of the string, insert or replace characters, etc.
reassigning a variable

Since String is immutable, once created, a String object always has the same value. To add something to the end of a String, you have to create a new String object:
> String s = "a";

> s = s.concat("b"); // s+="b" and s=s+"b" also mean the same thing