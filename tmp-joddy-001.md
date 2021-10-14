## Test Driven Development

TDD for short, is an evolutionary approach to development which combines test-first development (TFD) where you write a test before you write just enough production code to fulfill that test and refactoring.

It is considered as a software development methodology that focuses on creating unit test cases before developing the actual code. Relying on an iterative approach where developers start creating small test cases for every feature based on their initial understanding. The primary intention of this technique is to modify or write new code only if the tests fail.

The goal of TDD is understand the requirements or design before writting any functional code, therefore writting clean code that works.

### Phases of TDD
1. **Create unit test case** to verify the functionality of one specific feature, for this the test must compile so it can be executed. In most cases, the test is meant to fail.
2. **Correct the code**, make the minimal changes required to correct the failure so that it can run successfully when re-executed.
3. **Refactor the code** after the test runs successfully, check for redundancy or any possible code optimizations to enhance overall performance. Ensure that refactoring does not affect the external behavior of the program.

TDD completely turns traditional development around. When you first go to implement a new feature, the first question that you ask is whether the existing design is the best design possible that enables you to implement that functionality. If so, you proceed via a TFD approach. If not, you refactor it locally to change the portion of the design affected by the new feature, enabling you to add that feature as easy as possible. As a result you will always be improving the quality of your design, thereby making it easier to work with in the future.