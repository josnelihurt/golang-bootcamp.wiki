## Exercise

This time the challenge is the children's game [Fizz Buzz](https://en.wikipedia.org/wiki/Fizz_buzz#Play).

You have to implement a function that receives an integer and returns a string, the string must be the result of applying the Fizz Buzz algorithm to the integer. It shouldn't be a difficult task, the idea is to develop this function by using the TDD methodology, this is, write a test that compiles but fails, then fix the function to pass the test, after that try to refactor the function if is posible to optimize it, and then repeat creating a new test, until all the cases are covered. The cases to caver in this case should be all the possible outcomes of the function: 

* A number (as string)
* "Fizz" for multiples of 3
* "Buzz" for multiples of 5
* "Fizz Buzz" for multiples of 3 and 5 simultaneously

Sample of expected behavior:
```
input: 1, output: "1"
input: 2, output: "2"
input: 3, output: "Fizz"
input: 4, output: "4"
input: 5, output: "Buzz"
...
input: 15, output: "Fizz Buzz"
```

This [video](https://www.youtube.com/watch?v=yfP_v6qCdcs&list=PLwLLcwQlnXByqD3a13UPeT4SMhc3rdZ8q&index=17) explains how to implement this exercise step by step the method using python, it can be helpfull to follow. _Hint: the `strconv` library can be used to convert an integer to string._

[Video:TDD What? Why? And How?](https://www.youtube.com/watch?v=llaUBH5oayw&list=PLwLLcwQlnXByqD3a13UPeT4SMhc3rdZ8q)