A friend class can access private and protected members of other classes in which it is declared as a friend. It is sometimes useful to allow a particular class to access private and protected members of other classes. For example, a LinkedList class may be allowed to access private members of Node.
We can declare a friend class in C++ by using the friend keyword.

Syntax:
> friend class class_name;    // declared in the base class
<br><br>
![Screenshot 2023-04-29 215505](https://user-images.githubusercontent.com/91359207/235333278-2c181f25-4466-47e6-87ec-a5433abc1922.png)

## Friend Function
Like a friend class, a friend function can be granted special access to private and protected members of a class in C++. They are the non-member functions that can access and manipulate the private and protected members of the class for they are declared as friends.

A friend function can be:
1. A global function
2. A member function of another class

Syntax:
> friend return_type function_name (arguments);    // for a global function
>            or
> friend return_type class_name::function_name (arguments);    // for a member function of another class

<br><br>
![Screenshot 2023-04-29 215725](https://user-images.githubusercontent.com/91359207/235333349-cf5164f1-736b-41c8-aca0-5195e46b13c1.png)
