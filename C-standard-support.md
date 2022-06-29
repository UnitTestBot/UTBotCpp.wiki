# C features
- Types
    - [Basic types](https://en.cppreference.com/w/c/language/type)
        - char ✔️ [[examples]](#char)
        - integral types ✔️  [[examples]](#integral-types)
        - **[extended]** __int128 / __uint128 
        - _Bool ✔️ [[examples]](#_bool-type)
        - floating-point types ✔️ [[examples]](#floating-point-types)
    - [Enums](https://en.cppreference.com/w/c/language/enum) ✔️ [[examples]](#enums)
    - [Arrays](https://en.cppreference.com/w/c/language/array)
        - arrays of constant known size
        - variable-length array
        - arrays of unknown size
        - multidimensional arrays
    - [Structs](https://en.cppreference.com/w/c/language/struct)
        - anonymous structs
        - [bit fields](https://en.cppreference.com/w/c/language/bit_field) ❌ [[discussion]](https://github.com/UnitTestBot/UTBotCpp/issues/237)
    - [Unions](https://en.cppreference.com/w/c/language/union)
        - anonymous union
    - [Pointers](https://en.cppreference.com/w/c/language/pointer)
        - pointers to functions
        - pointers to void ❌ [[discussion]](https://github.com/UnitTestBot/UTBotCpp/pull/221#discussion_r861876337)
        - multidimensional pointers
    - [Atomic types](https://en.cppreference.com/w/c/language/atomic)
- [Functions](https://en.cppreference.com/w/c/language/functions)
    - [variadic arguments](https://en.cppreference.com/w/c/language/variadic)
    - static functions
    - [inline functions](https://en.cppreference.com/w/c/language/inline)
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
- [Typedefs](https://en.cppreference.com/w/c/language/typedef)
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
- [Input/Output](https://en.cppreference.com/w/c/io)
- [Algorithms](https://en.cppreference.com/w/c/algorithm)
- [Pseudo random number generation](https://en.cppreference.com/w/c/numeric/random)
- [Complex number arithmetic](https://en.cppreference.com/w/c/numeric/complex)
- [Concurrency](https://en.cppreference.com/w/c/thread)
- [Generic selection](https://en.cppreference.com/w/c/language/generic)
***
# UTBot examples
> **Note**: all of the following examples can be found [here](https://github.com/UnitTestBot/UTBotCpp/tree/main/integration-tests/c-example/lib).
## Basic types
### Char
```cpp
char a_or_b(char a, char b) {
    if (a == 'a') {
        return a;
    }
    if (b == 'b') {
        return b;
    }

    if (a > b) {
        return a;
    }
    return b;
}
```

<details> 
  <summary>Generated tests</summary>

```cpp
TEST(regression, a_or_b_test_1)
{
    char actual = a_or_b('b', 'b');
    EXPECT_EQ('b', actual);
}

TEST(regression, a_or_b_test_2)
{
    char actual = a_or_b('p', 'j');
    EXPECT_EQ('p', actual);
}

TEST(regression, a_or_b_test_3)
{
    char actual = a_or_b('i', 'n');
    EXPECT_EQ('n', actual);
}

TEST(regression, a_or_b_test_4)
{
    char actual = a_or_b('a', 'c');
    EXPECT_EQ('a', actual);
}
```
</details>

### Integral types

> `short, unsigned short, int, unsigned int, long, unsigned long, long long, unsigned long long, signed char, unsigned char`

```cpp
signed long long int max_long(long long a, signed long long b) {
    if (a > b) {
        return a;
    }
    return b;
}
```

<details> 
  <summary>Generated tests</summary>

```cpp
TEST(regression, max_long_test_1)
{
    long long actual = max_long(0LL, -1LL);
    EXPECT_EQ(0LL, actual);
}

TEST(regression, max_long_test_2)
{
    long long actual = max_long(0LL, 0LL);
    EXPECT_EQ(0LL, actual);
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
  <summary>Generated tests</summary>

```cpp
TEST(regression, fun_that_accept_bools_test_1)
{
    int actual = fun_that_accept_bools(true, false);
    EXPECT_EQ(2, actual);
}

TEST(regression, fun_that_accept_bools_test_2)
{
    int actual = fun_that_accept_bools(false, true);
    EXPECT_EQ(3, actual);
}

TEST(regression, fun_that_accept_bools_test_3)
{
    int actual = fun_that_accept_bools(false, false);
    EXPECT_EQ(4, actual);
}

TEST(regression, fun_that_accept_bools_test_4)
{
    int actual = fun_that_accept_bools(true, true);
    EXPECT_EQ(1, actual);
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
  <summary>Generated tests</summary>

```cpp
TEST(regression, long_double_arith_test_1)
{
    float actual = long_double_arith(2.105000e+00);
    EXPECT_NEAR(1.000000e+00, actual, utbot_abs_error);
}

TEST(regression, long_double_arith_test_2)
{
    float actual = long_double_arith(0.000000e+00);
    EXPECT_NEAR(3.500000e+00, actual, utbot_abs_error);
}
```
</details> 

```cpp
int plain_isnan(float x) {
    if (x != x) {
        return 1;
    } else {
        return 0;
    }
}
```
<details> 
  <summary>Generated tests</summary>

```cpp
TEST(regression, plain_isnan_test_1)
{
    int actual = plain_isnan(NAN);
    EXPECT_EQ(1, actual);
}

TEST(regression, plain_isnan_test_2)
{
    int actual = plain_isnan(0.000000e+00);
    EXPECT_EQ(0, actual);
}
```
</details>

## Enums

```cpp
enum Sign {
    NEGATIVE,
    ZERO,
    POSITIVE
};

int getSignValue(enum Sign s) {
    switch (s) {
        case NEGATIVE:
            return 0;
        case ZERO:
            return 1;
        case POSITIVE:
            return 2;
        default:
            return -1;
    }
}
```

<details> 
  <summary>Generated tests</summary>

```cpp
TEST(regression, getSignValue_test_1)
{
    int actual = getSignValue(NEGATIVE);
    EXPECT_EQ(0, actual);
}

TEST(regression, getSignValue_test_2)
{
    int actual = getSignValue(ZERO);
    EXPECT_EQ(1, actual);
}

TEST(regression, getSignValue_test_3)
{
    int actual = getSignValue(POSITIVE);
    EXPECT_EQ(2, actual);
}
```
</details> 

***

### Example template

```cpp
// Enter the source code
```

<details> 
  <summary>Generated tests</summary>

```cpp
// Enter generated tests
```
</details> 