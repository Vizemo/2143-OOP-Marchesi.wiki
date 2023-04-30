Prerequisite : [Static variables in C](https://www.geeksforgeeks.org/static-variables-in-c/) Static keyword has different meanings when used with different types. We can use static keyword with: Static Variables : Variables in a function, Variables in a class Static Members of Class : Class objects and Functions in a class Let us now look at each one of these use of static in details:

#Static Variables

* Static variables in a Function: When a variable is declared as static, space for it gets allocated for the lifetime of the program. Even if the function is called multiple times, space for the static variable is allocated only once and the value of variable in the previous call gets carried through the next function call. This is useful for implementing [coroutines in C/C++](https://www.geeksforgeeks.org/coroutines-in-c-cpp/) or any other application where previous state of function needs to be stored.

![image](https://user-images.githubusercontent.com/91359207/235334779-d83b2647-12e5-4ae6-888c-9de29515b728.png)

* You can see in the above program that the variable count is declared as static. So, its value is carried through the function calls. The variable count is not getting initialized for every time the function is called. As a side note, [Java doesn’t allow static local variables in functions](https://www.geeksforgeeks.org/g-fact-47/).
* Static variables in a class: As the variables declared as static are initialized only once as they are allocated space in separate static storage so, the static variables in a class are shared by the objects. There can not be multiple copies of same static variables for different objects. Also because of this reason static variables can not be initialized using constructors.