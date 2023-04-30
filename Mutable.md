Mutable objects can be modified (or mutated) after they’re created, and transform into other data or variables.
<br>
For example:

![image](https://user-images.githubusercontent.com/91359207/235334233-0f1a36a6-2d09-4b2a-a83b-5548ae625191.png)

Mutation can cause some pretty strange things to happen…

If you’ve ever run into errors because your code or state is mutated, you might already have an understanding of why immutability is better. Some of the main [benefits of immutable objects](https://hackernoon.com/5-benefits-of-immutable-objects-worth-considering-for-your-next-project-f98e7e85b6ac) include:

* Improved readability - Because variables stay the same, code is simpler to understand and reason about (without a whole lot of commenting)
* Improved efficiency - While it might take a little more effort and consideration to write immutable code, in the long run, it becomes quicker to update and more efficient to manage
* Traceability - Easily trace how and where your data is changing in the code, and determine what parts of the application need to reload with each change
* Improved safety - Once you’ve verified the state of an immutable object, you can be confident that it will stay safe and valid (no background process will be able to change it without you knowing)
* Better caching - You can cache references to immutable objects since they won’t change
* Easier testing and debugging - Since the state of your immutable object doesn’t change, it’s much easier to test your code, and track down bugs