## How to create a test in Go
Now you know the importance of TDD, let's see how to implement a test into golang. First of all, let's mention that golang was designed with testing in mind, for this reason, there is a package built into the language. 
This is the `testing` package where you can find the basic functionality to create automated tests in Go, please read more about the `testing` package from the [documentation](https://pkg.go.dev/testing). 

How does Go identify a test function within our code? Well, it is pretty simple as everything in go. Every test function must start with the prefix `Test` and it must be written on a file with the suffix `_test.go` in its name. Let's see an example

```go
func TestMyFunction(t *testing.T) {
  //Your tests here
}
```

Let's talk about the naming of the test function, shall we?. The go way of naming function is to use `PascalCase`, in the exported functions, and all the test functions should be marked as exported. In addition to that is a good practice to place the name of the function that we are testing after the word `Test`. With this, every new developer that jumps into your code could understand the intention of a test function. 

Now take a look at the arguments, as you may have noticed there are no return variables from a testing function. This means that we should keep track of our state in another way. Yes, input arguments hold the state of the test, the pointer to T struct from the [testing package](https://pkg.go.dev/testing#T) handles the test state. So let's expand our example to have a test that fails based on our function result.

```go
var(
  state = false
)
func MyFunction() bool {
  state = !state;
  return state
}
func TestMyFunction(t *testing.T) {
  result := MyFunction();
  if result {
    t.Errorf("MyFunction returns true", result)
  }
  t.Log("Success")
}
```

As it is been shown on the code, `testing.T` provides the functionality to report the state of the tests and also some logging capabilities. This way could be enough for some developers, but over time you will see that writing code in this fashion tend to be tedious and it doesn't look particularly compact. So what is the solution? Let's introduce another package into our scene, this is [testify](https://github.com/stretchr/testify) as the author may say `testifying that your code will behave as you intend`

### Testify


# Aditional resources
* [video:testing http](https://www.youtube.com/watch?v=hVFEV-ieeew)
* [video:benchmarking](https://www.youtube.com/watch?v=hVFEV-ieeew)
* [podcast](https://changelog.com/gotime/184)
* [podcast](https://changelog.com/gotime/174)
* [blog-post:testing in golang](https://medium.com/@thejasbabu/testing-in-golang-c378b351002d)
* [blog-post:writing unit tests](https://blog.alexellis.io/golang-writing-unit-tests/)
* [blog-post:tips and tricks for unit tests](https://medium.com/@matryer/5-simple-tips-and-tricks-for-writing-unit-tests-in-golang-619653f90742)
* [blog-post:advanced testing in go](https://segment.com/blog/5-advanced-testing-techniques-in-go/)




The testing functions included in your program can be executed directly from the command line using the `go test` command followed by the test name 

Introducción a test en Go (Josh)
 -archivos de pruebas, _test.go _ done
 -librerias : on it
 -como hacer una prueba en Go, como escribir la función de prueba: on it
 -**testing tables** y suites
 -interfaces y mockeabilidad
 -paquetes de testing
