## How to create a test in Go
Before jumping into TDD, let's see how to implement a test into Golang. First of all, we need to mention that Golang was designed with testing in mind. This means, that there is a package built into the language to provide basic testing functionalities. On the other hand, the `go` command has an option to run tests directly. Just by running `go test ./...` you will be able to run all tests on your project the [go command](https://pkg.go.dev/cmd/go). 

This is the `testing` package where you can find the basic functionality to create automated tests in Golang, please read more about the `testing` package from the [documentation](https://pkg.go.dev/testing). 

### My first test function
How does Golang identify a test function within our code? Well, it is pretty simple as everything in go. Every test function must start with the prefix `Test` and it must be written on a file with the suffix `_test.go` in its name. Please see the following example:

```go
func TestMyFunction(t *testing.T) {
  //Your test goes here
}
```

Let's talk about the naming of the test function, shall we? The `go` way of naming function is to use `PascalCase` or `camelCase`, in the exported functions it is `PascalCase`, which means all the test functions should be marked as exported. In addition to that, it is a good practice to place the name of the function that we are testing after the word `Test`. With this, every new developer that jumps into your code could understand the intention of a test function. In this example, the function under test is `MyFunction`, pretty clear, isn't it?

Moving our attention to the arguments of the function `TestMyFunction`. You may have noticed there are no return variables from a testing function. This means we should keep track of our state in another way. Yes, input arguments hold the state of the test, the pointer to `T struct` from the [testing package](https://pkg.go.dev/testing#T) handles the test state. So consider an example, where we have a test that fails based on the result of the function `MyFunction`.

```go
package hello_testing

import (
  "testing"
)

var(
  state = false
)

func MyFunction() bool {
  state = !state
  return state
}

func TestMyFunction(t *testing.T) {
  result := MyFunction()
  if result {
    t.Errorf("MyFunction returns true", result)
  }
  t.Log("Success")
}
```

As it is been shown on the code, `testing.T` provides the functionality to report the state (`t.Errorf`) of the tests and also some logging capabilities (`t.Log`). This way could be enough for some developers, but over time you will see that writing code in this fashion tends to be tedious and it doesn't look particularly compact. So, what is the solution? Here is where we introduce another package into our scene, this is [testify](https://github.com/stretchr/testify) as the author may say `testifying that your code will behave as you intend`.

### Testify

Testify is a powerful library with some `packages` to support the unit test creation. The main functionalities include compact assertion, mocking capabilities, and testing suites. Before continuing with this section please read about the [installation](https://github.com/stretchr/testify#installation) process. In addition to that, it is important to expand your knowledge through a good review of all the capabilities of the library, so please refer to the documentation [testify](https://github.com/stretchr/testify), remember this is just a BootCamp to help you get on board.

Now let's rewrite our test example into something that uses `testify` 

```go
package hello_testing

import (
  "testing"
  "github.com/stretchr/testify/assert"
)

var(
  state = false
)

func MyFunction() bool {
  state = !state
  return state
}

func TestMyFunction(t *testing.T) {
  result := MyFunction()
  assert.False(t, result)
  t.Log("Success")
}
```

Please notice how we have replaced the `if` statement and `t.Errorf` statement from the previous example with a single line `assert.False`. Here is where the `assert` package comes in handy, it provides some function to validate if a result is `false`, `true`, `nil`, equals to an expected value, or if it is an error. So open the package and explore its [functions](https://pkg.go.dev/github.com/stretchr/testify/assert).

At this point, you should be ready to start applying tests to your existing code. But we can go even further to accomplish some testability characteristics: controllability, observability, isolateability, separation of concerns, understandability, automatability, and heterogeneity. With these characteristics in mind, we will be able to provide  better software, and here is where TDD will impact your development process. If you need to review these concepts, please take a look into [Software Testability](https://en.wikipedia.org/wiki/Software_testability) and [Building testability in software engineering](https://muuktest.com/blog/building-testability-in-software-engineering/)

### Test tables vs suites
As time goes by, the amount of testing code grows rapidly. So if we don't have a good pattern to follow, it can result in having a single function with a ton of lines that is incomprehensive, thus unmaintainable. For that reason, during this section, we are going to introduce **test tables** and **test suites**, these are just a way to organize your tests. The discussion of which of those patterns is better is open for your decision, even if you have a different approach reach us and let us know, this repository is open to receive help.

#### Test Tables
The idea behind test tables is to separate the scenarios from the acting scene, so in the first part we need to define all the test cases, and then we will define our scene. What does contains the test cases, essentially data, the input and the expected output and in more advanced testing ways, functional way, the assertions. Finally in the scene, we place the three basic steps of the testing scene, `prepare`, `act`, and `assert`. In the `prepare` subsection, we define all the auxiliary objects and artifacts to be used in our test. On the other hand, the `act` subsection is where we actually call the code that is intended to be tested. Finally in the `assert` subsection, is where the assertions are done, using the expected results on the test cases. To wrap up the idea the scene is something that is repetitive so it could be formed in a loop that iterates over the test cases. So here is the corresponding example:

```go
package hello_testing

import (
  "testing"
  "github.com/stretchr/testify/assert"
)


func Invert(input bool) bool {
	return !input
}

func TestInvert(t *testing.T) {
	testCases := []struct {
		name           string
		input          bool
		expectedResult bool
	}{
		{
			name:           "validate is true on false input",
			input:          false,
			expectedResult: false,
		},
		{
			name:           "validate is false on true input",
			input:          false,
			expectedResult: false,
		},
	}
	for _, tt := range testCases {
		t.Run(tt.name, func(t *testing.T) {
			// Prepare
			//Nothing to prepare in this case

			// Act
			result := Invert(tt.input)

			// Assert
			assert.Equal(t, tt.expectedResult, result)
		})
	}
}
```

Well, that's a lot of code to process, try to identify the parts of the test. `testCases` variable is a slice of an anonymous struct, defined in the same line with the fields, `name`, `input`, and `expectedResult`. Every element in the slice represents a new test case, in this example, we have to test cases one for every condition that our function under test needs to meet. Then we have a `for` loop that iterates over the slice `testCases` and only grabs `tt`. `tt` is the current test case for each loop iteration. 

Then the `t.Run` method is been invoked to run the scene in a child of the original `t` argument of the function `TestInvert`. The first argument of the function `t.Run` is the name of the current test, and we use the field name from the test case, please provide a good name to your tests the next time you visit your code it will be easier to read. Then, the second parameter accepts a function with the same signature of a testing function, here is where the scene is placed. What are the advantages of doing tests in this way, simplicity, and compactness


#### Test suites
This approach is more conventional, it is also called `fixtures` in other languages. The idea behind this approach is to have an object that represents the state of the current test. In the case of Golang a `struct`, we attach new cases by adding new methods for that specific suite. The basic structure looks like this:


```go
package hello_testing

import (
    "testing"
    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/suite"
)

type MyTestSuite struct {
    suite.Suite
    someVariable int
}

func TestMyTestSuite(t *testing.T) {
    suite.Run(t, new(MyTestSuite))
}

func (suite *MyTestSuite) SetupTest() {
    suite.someVariable = 1
}

func (suite *MyTestSuite) TestExample() {
    assert.Equal(suite.T(), 1, suite.someVariable)
    suite.Equal(5, suite.someVariable)
}

```

In this case, the struct that represents the state of the test is called `MyTestSuite`. To be able to run the test we will need to implement a function that follows the requirement of a test function, remember that? Yes, it needs to start with the prefix `Test` that's the reason for `TestMyTestSuite` function, which is the entry point to our test. Here we allocate the space in memory to run `MyTestSuite`, this is performed by the `suite.Run` function part of `testify` library. Then `testify` will call every one of the test methods in `MyTestSuite` struct including the setup test, where we can prepare the test scene. It is important to have a pointer receiver and not a copy receiver so every method can operate over the test state, which means make it fail. Finally, in the method, `TestExample` is where the scene can be placed. 

In addition to that, the `suite` package provides the functionality to implement methods to be called before the setup of the suite or even before every test case. And the corresponding teardown of the function. Please refer to the [testify documentation](https://pkg.go.dev/github.com/stretchr/testify@v1.7.0/suite) to explore more.

### Mocks to improve testing 
Usually, when we start the development of a specific feature, we write small functions that don't depend on other functions or libraries. Just our code to handle this feature you may say, then, while the complexity grows, we need to apply software concepts into our development. These concepts can take place in form of separation of concerns, single responsibility principles some of them included in the [SOLID](https://en.wikipedia.org/wiki/SOLID) principles, but then you may realize that your `object` is not a single element isolated in a bunch of functions. The object needs to have high [cohesion](https://en.wikipedia.org/wiki/Single-responsibility_principle) and low [coupling](https://www.coursera.org/lecture/object-oriented-design/1-3-1-coupling-and-cohesion-q8wGt) in the software design; wait but how can we achieve these two concepts at the same time? I really encourage you to take a look at the Object-Oriented Programming paradigm if you don't know the answer. For now, let's take a look at `interfaces` in Golang for testability purposes. 


An ‘interface’ is a contract that entirely describes the behavior of an element or object, the behavior is what it does, not what state it has. This is the basic difference between `behavior` and `data` in software, having this in mind we can safely say that an interface is the only thing an object needs to know about a dependency. Let's call the object that we are developing as the unit under test `uut`, then through the interface, the `uut` can interact with the dependency. Now consider the following example to clarify the idea:

```go
type dependecy struct {
	myData int
}

func (d *dependecy) count() int {
	d.myData++
	return d.myData
}

type uut struct {
	myDependecy dependecy
}

func newUut(c dependecy) *uut{
	return &uut{
		dependecy: c,
	}
}

func (u *uut) offset(x int) int {
	i := x + u.myDependecy.count()
	return i
}
```

Does `uut` really need to know the data in `myDependecy`? No, it only needs to know how to interact with that dependency. You may be yelling at the screen, but what is the deal if after all the code just works? why do we need to add more code it seems more complex. Well, there are several reasons to not depend on specifications but accept abstractions. Here we show you the testability reason, and it is quite simple, you want to test only the functionality that you are developing, you want to test your unit under test `uut`. So let's refactor the code to accept an interface for `myDependecy.count()`, shall we?

```go 
type dependecy struct {
	myData int
}

func (d *dependecy) count() int {
	d.myData++
	return d.myData
}

type counter interface{
	func count() int
}

type uut struct {
	myDependecy counter
}

func newUut(c counter) *uut{
	return &uut{
		myDependecy: c,
	}
}

func (u *uut) offset(x int) int {
	i := x + u.myDependecy.count()
	return i
}
```

The code works just fine, and now we can replace `myDependecy` field in the `uut` with something else. This new element acts as the real dependency but without the need to have the real object. This element is called [mock](https://en.wikipedia.org/wiki/Mock_object), Golang has different approaches to creating mocks, the first and the most evident is to create an object that implements the interface and load it with the responses that we need. This process can be repetitive and boring, to solve this pitfall we can use another testify package, which is the mock package [give it a try](https://pkg.go.dev/github.com/stretchr/testify/mock)


## Test-Driven Development
TDD for short is a software development methodology that focuses on creating unit test cases before developing the actual code. It relies on an iterative approach, where developers start creating small test cases for every feature based on their initial understanding. The goal of TDD is to understand the requirements and design before writing any functional code, then write the actual code. As a result, you will always be improving the quality of your design, thereby making it easier to work with in the future.

The described cycle can be reduced to three phases:

1. **Create unit test case** to verify the functionality of one specific feature, for this, the test must compile so it can be executed. In most cases, the test is meant to fail.
2. **Correct the code**, make the minimal changes required to correct the failure, so it can run successfully when re-executed.
3. **Refactor the code** after the test runs successfully, check for redundancy or any possible code optimizations to enhance overall performance. Ensure that refactoring does not break any other test.

In a more graphical representation, these phases are often referred to as light cycles:

1. Create a test that fails: _RED_
2. Fix the failure: _GREEN_
3. Refactor and repeat: any other color, often _BLUE/AMBAR_

![TDD cycle](https://cdn.codecentric.de/20210310101546/tdd_cycle.png)

### Example

1. Writing a test that fails on a function that returns the string `Hello, world!`

```go
func TestMyFuncHello(t *testing.T) {
  result := MyFuncHello()
  assert.Equal(t, "Hello, World!", result)
}
```

This is the minimum code required to compile creating the requested function:
```go
func MyFuncHello() string {
  result := ""
  return result
}
```

This will fail because the expected string is different from the empty string currently retrieved. This is a _RED_ light.

2. Change the code to pass the test

The function updated: 
```go
func MyFuncHello() string {
  result := "Hello, World!"
  return result
}
```

Now the test will pass. This is a _GREEN_ light.

3. Refactor to optimize or for readability

Little refactor: 
```go
func MyFuncHello() string {
  return "Hello, World!"
}
```

Repeat if required to fulfill the requirements.

### Benefits

* Forces creation of optimized code.
* Helps developers better analyze and understand requirements and request clarity when they are not well defined.
* Addition and testing of new functionalities become much easier in the latter stages of development.
* Test coverage is much higher compared to the conventional development models. 
* Enhances the productivity of the developer and leads to the development of a codebase that is flexible and easy to maintain.

### Aditional resources

* [Wikipedia:TDD](https://en.wikipedia.org/wiki/Test-driven_development)
* [Video:TDD What? Why? And How?](https://www.youtube.com/watch?v=llaUBH5oayw&list=PLwLLcwQlnXByqD3a13UPeT4SMhc3rdZ8q)
* [blog-post:TDD Tutorial](http://agiledata.org/essays/tdd.html)
* [blog-post:Introduction to TDD](https://www.guru99.com/test-driven-development.html)
* [blog-post:Golang Testing with TDD](https://williaminfante.medium.com/golang-testing-with-tdd-e548d8be776)

## Exercise

This time the challenge is the children's game [Fizz Buzz](https://en.wikipedia.org/wiki/Fizz_buzz#Play).

You have to implement a function that receives an integer and returns a string, the string must be the result of applying the Fizz Buzz algorithm to the integer. It shouldn't be a difficult task, the idea is to develop this function by using the TDD methodology, following the next steps:
* Write a test that compiles but fails.
* Fix the function to pass the test.
* Refactor the function to optimize it if is possible.
* Repeat creating a new test, until all the cases are covered.

The cases to caver in this case should be all the possible outcomes of the function: 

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

This [video](https://www.youtube.com/watch?v=yfP_v6qCdcs&list=PLwLLcwQlnXByqD3a13UPeT4SMhc3rdZ8q&index=17) explains how to implement this exercise step by step the method using python, it can be helpful to follow. _Hint: the `strconv` library can be used to convert an integer to string._

## Additional resources
* [video:testing http](https://www.youtube.com/watch?v=hVFEV-ieeew)
* [video:benchmarking](https://www.youtube.com/watch?v=hVFEV-ieeew)
* [podcast](https://changelog.com/gotime/184)
* [podcast](https://changelog.com/gotime/174)
* [blog-post:testing in golang](https://medium.com/@thejasbabu/testing-in-golang-c378b351002d)
* [blog-post:writing unit tests](https://blog.alexellis.io/golang-writing-unit-tests/)
* [blog-post:advanced testing in go](https://segment.com/blog/5-advanced-testing-techniques-in-go/)
* [interfaces code review](https://github.com/golang/go/wiki/CodeReviewComments#interfaces)
* [thinking about interfaces in Go](https://www.integralist.co.uk/posts/go-interfaces/)
* [video about interfaces](https://www.youtube.com/watch?v=qJKQZKGZgf0)




