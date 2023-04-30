Multiple Inheritance is a feature of C++ where a class can inherit from more than one classes.  The constructors of inherited classes are called in the same order in which they are inherited. For example, in the following program, B’s constructor is called before A’s constructor.

A class can be derived from more than one base class.

Eg: 
(i) A CHILD class is derived from FATHER and MOTHER class
(ii) A PETROL class is derived from LIQUID and FUEL class.

## Syntax:

class A<br>
{ <br>
... .. ... <br>
};<br>
class B<br>
{<br>
... .. ...<br>
};<br>
class C: public A,public B<br>
{<br>
... ... ...<br>
};<br>

![image](https://user-images.githubusercontent.com/91359207/235334060-baa7ab74-e62b-4f88-8e73-12032c05fbf0.png)

## Output:
* B's constructor called
* A's constructor called
* C's constructor called

The destructors are called in reverse order of constructors.
