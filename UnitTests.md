# **Unit Tests**

TODO: A few words to Test Driven Design and our approach

***
We use the [Google Test Framework](https://github.com/google/googletest) to implement unit tests. From the [Google Test Primer](https://github.com/google/googletest/blob/master/googletest/docs/Primer.md):

- Tests use assertions to verify the tested code's behavior. If a test crashes or has a failed assertion, then it fails; otherwise it succeeds.

- A test case contains one or many tests. You should group your tests into test cases that reflect the structure of the tested code. When multiple tests in a test case need to share common objects and subroutines, you can put them into a test fixture class.

- A test program can contain multiple test cases.

For more information consult the [Google Test Primer](https://github.com/google/googletest/blob/master/googletest/docs/Primer.md).

***
# **How to set up a unit test**
- Search tests should be put in directory src/test/search, parser tests in directory src/test/rddl_parser .
- Test files should be named classnameTest.cc, where classname is the name of the class under testing.
- Tests are build with `make test`
- `./runTests` runs all tests
- `./runTests test_case_name` runs the specific test case *test_case_name*

### Simple Tests
These tests are really simple to write. Use the TEST() macro to define a name and name a test function. 

```
#!c++
TEST(test_case_name, test_name) {
 ... test body ...
}
```
TEST() arguments go from general to specific. The first argument is the name of the test case, and the second argument is the test's name within the test case. Both names must be valid C++ identifiers, and **they should not contain underscore (_)**. A test's full name consists of its containing test case and its individual name. Tests from different test cases can have the same individual name.

Inside the body you should at some place have an assertion to check the correctness of your function. If any assertion in the test fails, or if the test crashes, the entire test fails. Otherwise it succeeds. 

Example:

```
#!c++
// Some method in src/search/factorial.cc:
int Factorial(int n); // Returns the factorial of n

// Corresponding unit test in src/test/search/factorialTest.cc:

// Tests factorial of 0.
TEST(FactorialTest, HandlesZeroInput) {
  EXPECT_EQ(1, Factorial(0));
}

// Tests factorial of positive numbers.
TEST(FactorialTest, HandlesPositiveInput) {
  EXPECT_EQ(1, Factorial(1));
  EXPECT_EQ(2, Factorial(2));
  EXPECT_EQ(6, Factorial(3));
  EXPECT_EQ(40320, Factorial(8));
}
```
Google Test groups the test results by test cases, so logically-related tests should be in the same test case; in other words, the first argument to their TEST() should be the same.
For more assertions, like double comparison and death tests, consult the [Advanced Google Test section](https://github.com/google/googletest/blob/master/googletest/docs/AdvancedGuide.md) and the [sample section](https://github.com/google/googletest/blob/master/googletest/docs/Samples.md).

### Tests reusing configuration data and tests with private member access
TODO

***

# **Public test functions**
TODO: write common test functions, e.g. parse a test rddl file.
