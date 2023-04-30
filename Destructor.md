## What is a destructor? 
Destructor is an instance member function which is invoked automatically whenever an object is going to be destroyed. Meaning, a destructor is the last function that is going to be called before an object is destroyed.

* Destructor is also a special member function like constructor. Destructor destroys the class objects created by constructor. 
* Destructor has the same name as their class name preceded by a tilde (~) symbol.
* It is not possible to define more than one destructor. 
* The destructor is only one way to destroy the object create by constructor. Hence destructor can-not be overloaded.
* Destructor neither requires any argument nor returns any value.
* It is automatically called when object goes out of scope. 
* Destructor release memory space occupied by the objects created by constructor.
* In destructor, objects are destroyed in the reverse of an object creation.
     
The thing is to be noted here, if the object is created by using new or the constructor uses new to allocate memory which resides in the heap memory or the free store, the destructor should use delete to free the memory.   

## Properties of Destructor:
* Destructor function is automatically invoked when the objects are destroyed.
* It cannot be declared static or const.
* The destructor does not have arguments.
* It has no return type not even void.
* An object of a class with a Destructor cannot become a member of the union.
* A destructor should be declared in the public section of the class.
* The programmer cannot access the address of destructor.

## When is destructor called? 
A destructor function is called automatically when the object goes out of scope: 
(1) the function ends 
(2) the program ends 
(3) a block containing local variables ends 
(4) a delete operator is called  

Syntax:
<br><br>
![Screenshot 2023-04-29 214428](https://user-images.githubusercontent.com/91359207/235333133-8494293a-ff2b-447a-bd79-f839e98fc49d.png)
