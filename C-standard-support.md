# C features
- [Basic types](https://en.cppreference.com/w/c/language/type):
    - char
    - integral types ✔️  [[example]](#integral-types)
    - [extended] __int128 / __uint128
    - _Bool ✔️ [[example]](#_bool-type)
    - floating-point types ✔️ [[example]](#floating-point-types)
- [Enums](https://en.cppreference.com/w/c/language/enum)
- [Arrays](https://en.cppreference.com/w/c/language/array)
    - arrays of constant known size
    - variable-length array
    - arrays of unknown size
    - multidimensional arrays
- [Structs](https://en.cppreference.com/w/c/language/struct)
    - anonymous structs
- [Unions](https://en.cppreference.com/w/c/language/union)
    - anonymous union
- [Functions](https://en.cppreference.com/w/c/language/functions)
    - [variadic](https://en.cppreference.com/w/c/language/variadic)
    - static functions
- [Pointers](https://en.cppreference.com/w/c/language/pointer)
    - pointers to functions
    - pointers to void ❌ 
    - multidimensional pointers
- [Statements and loops](https://en.cppreference.com/w/c/language/statements)
    - [if](https://en.cppreference.com/w/c/language/if)
    - [switch](https://en.cppreference.com/w/c/language/switch) 
    - [for](https://en.cppreference.com/w/c/language/for)
    - [while](https://en.cppreference.com/w/c/language/while)
    - [do-while](https://en.cppreference.com/w/c/language/do)
    - [continue](https://en.cppreference.com/w/c/language/continue)
    - [break](https://en.cppreference.com/w/c/language/break)
    - [goto](https://en.cppreference.com/w/c/language/goto)
    - [conditional (ternary) operator](https://en.cppreference.com/w/c/language/operator_other#Conditional_operator)
- [Preprocessor](https://en.cppreference.com/w/c/preprocessor)
    - [#if - #ifdef - #ifndef - #elif - #else - #endif](https://en.cppreference.com/w/c/preprocessor/conditional)
    - [#define](https://en.cppreference.com/w/c/preprocessor/replace)
    - [#include](https://en.cppreference.com/w/c/preprocessor/include)
- [Storage-class specifiers](https://en.cppreference.com/w/c/language/storage_duration)
    - static variables
    - extern variables
- Qualifiers
    - [const](https://en.cppreference.com/w/c/language/const)
    - [volatile](https://en.cppreference.com/w/c/language/volatile)
    - [restrict](https://en.cppreference.com/w/c/language/restrict)
- [Compound literals](https://en.cppreference.com/w/c/language/compound_literal)
- [Program support utilities](https://en.cppreference.com/w/c/program)
- [Error handling](https://en.cppreference.com/w/c/error)
    - errno
    - assert
- [Dynamic memory management](https://en.cppreference.com/w/c/memory)
- [File input/output](https://en.cppreference.com/w/c/io)
- [Algorithms](https://en.cppreference.com/w/c/algorithm)
- [Pseudo random number generation](https://en.cppreference.com/w/c/numeric/random)
- [Complex number arithmetic](https://en.cppreference.com/w/c/numeric/complex)
- [Concurrency](https://en.cppreference.com/w/c/thread)
- [Generic selection](https://en.cppreference.com/w/c/language/generic)
***
# UTBot examples
## Basic types
### Integral types

> `short, unsigned short, int, unsigned int, long, unsigned long, long long, unsigned long long, unsigned char`

```cpp
signed long long int max_long(long long a, signed long long b) {
    if (a > b) {
        return a;
    }
    return b;
}
```

<details> 
  <summary>Tests code</summary>

```cpp
TEST(regression, max_long_test_1)
{
    // Construct input
    long long a = 0LL;
    long long b = -1LL;

    // Expected output
    long long expected = 0LL;

    // Trigger the function
    long long actual = max_long(a, b);

    // Check results
    EXPECT_EQ(expected, actual);
}

TEST(regression, max_long_test_2)
{
    // Construct input
    long long a = 0LL;
    long long b = 0LL;

    // Expected output
    long long expected = 0LL;

    // Trigger the function
    long long actual = max_long(a, b);

    // Check results
    EXPECT_EQ(expected, actual);
}
```
</details>

### _Bool type

> There is also a type alias bool for _Bool, defined in `<stdbool.h>`.

```cpp
int fun_that_accept_bools(_Bool a, bool b) {
    if (a && b) return 1;
    if (a) return 2;
    if (b) return 3;
    return 4;
}
```

<details> 
  <summary>Tests code</summary>

```cpp
TEST(regression, fun_that_accept_bools_test_1)
{
    // Construct input
    bool a = true;
    bool b = false;

    // Expected output
    int expected = 2;

    // Trigger the function
    int actual = fun_that_accept_bools(a, b);

    // Check results
    EXPECT_EQ(expected, actual);
}

TEST(regression, fun_that_accept_bools_test_2)
{
    // Construct input
    bool a = false;
    bool b = false;

    // Expected output
    int expected = 4;

    // Trigger the function
    int actual = fun_that_accept_bools(a, b);

    // Check results
    EXPECT_EQ(expected, actual);
}

TEST(regression, fun_that_accept_bools_test_3)
{
    // Construct input
    bool a = false;
    bool b = true;

    // Expected output
    int expected = 3;

    // Trigger the function
    int actual = fun_that_accept_bools(a, b);

    // Check results
    EXPECT_EQ(expected, actual);
}

TEST(regression, fun_that_accept_bools_test_4)
{
    // Construct input
    bool a = true;
    bool b = true;

    // Expected output
    int expected = 1;

    // Trigger the function
    int actual = fun_that_accept_bools(a, b);

    // Check results
    EXPECT_EQ(expected, actual);
}
```
</details>

### Floating-point types

> `double, float, long double`

```cpp
float long_double_arith(long double x) {
    x *= 2;
    x -= 3.21;
    x *= fabsl(x);
    if (x == 1.0) {
        return 1.0;
    } else {
        return 3.5;
    }
}
```

<details> 
  <summary>Tests code</summary>

```cpp
TEST(regression, long_double_arith_test_1)
{
    // Construct input
    long double x = 2.105000e+00;

    // Expected output
    float expected = 1.000000e+00;

    // Trigger the function
    float actual = long_double_arith(x);

    // Check results
    EXPECT_NEAR(expected, actual, utbot_abs_error);
}

TEST(regression, long_double_arith_test_2)
{
    // Construct input
    long double x = 0.000000e+00;

    // Expected output
    float expected = 3.500000e+00;

    // Trigger the function
    float actual = long_double_arith(x);

    // Check results
    EXPECT_NEAR(expected, actual, utbot_abs_error);
}
```
</details> 
