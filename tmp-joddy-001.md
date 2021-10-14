## Test Driven Development

TDD for short, is a software development methodology that focuses on creating unit test cases before developing the actual code. It relies on an iterative approach where developers start creating small test cases for every feature based on their initial understanding. The goal of TDD is understand the requirements or design before writing any functional code, and only then writting clean code that works. As a result you will always be improving the quality of your design, thereby making it easier to work with in the future.

The described cycle can be reduced to 3 phases:

1. **Create unit test case:** to verify the functionality of one specific feature, for this the test must compile so it can be executed. In most cases, the test is meant to fail.
2. **Correct the code:** make the minimal changes required to correct the failure so that it can run successfully when re-executed.
3. **Refactor the code:** after the test runs successfully, check for redundancy or any possible code optimizations to enhance overall performance. Ensure that refactoring does not affect the external behavior of the program.

In a more graphical representation, this phases are often referred as light cycles:

1. Create a test that fails: _RED_
2. Fix the failure: _GREEN_
3. Refactor and repeat: any other color, often _BLUE_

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

This will fail because expected string is different from empty string currently retrieved. This is a _RED_ light.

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

Repeat if required to fulfill the required requierements.

### Benefits

- Forces creation of optimized code.
- Helps developers better analyze and understand requirements and request clarity when they are not adequately defined.
- Addition and testing of new functionalities become much easier in the latter stages of development.
- Test coverage is much higher compared to the conventional development models. 
- Enhances the productivity of the developer and leads to the development of a codebase that is flexible and easy to maintain.

## Aditional resources

* [blog-post:TDD Tutorial](http://agiledata.org/essays/tdd.html)
* [blog-post:Introduction to TDD](https://www.guru99.com/test-driven-development.html)
* [blog-post:Golang Testing with TDD](https://williaminfante.medium.com/golang-testing-with-tdd-e548d8be776)