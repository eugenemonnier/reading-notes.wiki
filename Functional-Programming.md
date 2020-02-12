 - A programming paradigm—a style of building the structure and elements of computer programs—that treats computation as the evaluation of mathematical functions and avoids changing-state and mutable data. It is a declarative programming paradigm in that programming is done with expressions or declarations instead of statements. In functional code, the output value of a function depends only on its arguments, so calling a function with the same value for an argument always produces the same result. This is in contrast to imperative programming where, in addition to a function's arguments, global program state can affect a function's resulting value. One of the key motivations for the development of functional programming is making a program easier to understand by eliminating changes in state that do not depend on function inputs which are called side effects.  --[Wikipedia](https://en.wikipedia.org/wiki/Functional_programming)

## **Fundamental Concepts of Functional Programming**
### **Pure Functions**
**Requirements of a Pure Function**
* Returns the same result if given the same 
* Does not read external files
* Does not create random numbers
* Does not cause any observable side effects 
* Does not use global objects that are not passed as a parameter
* Does not modify global objects

**Pure Function Benefits**
* Easier to test
### **Immutability**
* Data that is immutable cannot have its state changed after it has been created. 
  * Requires a new object to be made in order to store the "changed state"

### **Referential Transparency**
* Referential transparency is the result of combining pure functions with immutable data.
* This allows for memorization, an optimization technique that stores the results of expensive function calls and returning the cached results. [ex](https://en.wikipedia.org/wiki/Memoization#Overview):
```
function factorial (n is a non-negative integer)
    if n is 0 then
        return 1 [by the convention that 0! = 1]
    else if n is in lookup-table then
        return lookup-table-value-for-n
    else
        let x = factorial(n – 1) times n [recursively invoke factorial
                                         ``with the parameter 1 less than n]
        store x in lookup-table in the nth slot [remember the result of n! for later]
        return x
    end if
end function
```
* This factorial function, when first invoked will  store the result of that value and recursively all values less than it. Then the next time that this function is called, if the value is <= the first value it will be able to return all the cached results without needing to go through all of the calculations in this function. If the next time the function is called and the value the valued passed in is 1 more than the previous value, it will return those values and only one recursive call will need to be made. This increases efficiency speeding up the program. 

### Functions as First-Class Entities
* Functions are treated as values and used as data.
* They can:
  * refer to it from constants and variables
  * pass it as a parameter to other functions
  * return it as a result from other functions

### Higher-Order Functions
* Either
   * takes one or more functions as arguments
   * returns a function as a result
* Examples of higher-order functions
  * filter()
  * map()
  * reduce()