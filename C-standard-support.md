# C features
- Types
    - [Basic types](https://en.cppreference.com/w/c/language/type)
        - char ✔️ [[examples]](#char)
        - **[extended]** wchar_t ❓ [[examples]](#wchar_t)
        - integral types ✔️  [[examples]](#integral-types)
        - **[extended]** __int128 / __uint128 ❌
        - _Bool ✔️ [[examples]](#_bool-type)
        - floating-point types ✔️ [[examples]](#floating-point-types)
    - [Enums](https://en.cppreference.com/w/c/language/enum) ✔️ [[examples]](#enums)
    - [Arrays](https://en.cppreference.com/w/c/language/array)
        - arrays of constant known size ✔️ [[examples]](#arrays-of-constant-known-size)
        - variable-length array ❓ [[examples]](#variable-length-array)
        - arrays of unknown size ✔️ [[examples]](#arrays-of-unknown-size)
        - multidimensional arrays ❓ [[discussion]](https://github.com/UnitTestBot/UTBotCpp/issues/327)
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
    - [if](https://en.cppreference.com/w/c/language/if) ✔️ [[examples]](#inputoutput)
    - [switch](https://en.cppreference.com/w/c/language/switch) ✔️ [[examples]](#enums)
    - [for](https://en.cppreference.com/w/c/language/for) ✔️ [[examples]](#for)
    - [while](https://en.cppreference.com/w/c/language/while) ✔️ [[examples]](#while)
    - [do-while](https://en.cppreference.com/w/c/language/do) ✔️ [[examples]](#do--while)
    - [continue](https://en.cppreference.com/w/c/language/continue) ✔️ [[examples]](#continue-break)
    - [break](https://en.cppreference.com/w/c/language/break) ✔️ [[examples]](#continue-break)
    - [goto](https://en.cppreference.com/w/c/language/goto) ✔️ [[examples]](#goto)
    - [conditional (ternary) operator](https://en.cppreference.com/w/c/language/operator_other#Conditional_operator) ❌[[discussion]](https://github.com/UnitTestBot/UTBotCpp/issues/324)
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

### wchar_t
```cpp
wchar_t wide_char(wchar_t a, wchar_t b) {
    if (b == 'z' && a > b) return a;
    if (b != 'z') return b;
    return '0';
}
```

<details> 
  <summary>Generated tests</summary>

```cpp
TEST(regression, wide_char_test_1)
{
    int actual = wide_char(0, 0);
    EXPECT_EQ(0, actual);
}

TEST(regression, wide_char_test_2)
{
    int actual = wide_char(0, 122);
    EXPECT_EQ(48, actual);
}

TEST(regression, wide_char_test_3)
{
    int actual = wide_char(123, 122);
    EXPECT_EQ(123, actual);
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

## Arrays
> Arrays of any dimensions are supported, but as for pointers, only 1-d and 2-d are supported.
### arrays of constant known size

```cpp
int sum_sign(int a[2][2]) {
    int sum = 0;
    for (int i = 0; i < 2; i++) {
        for (int j = 0; j < 2; j++) {
            sum += a[i][j];
        }
    }
    if (sum == 0) {
        return 0;
    } else if (sum > 0) {
        return 1;
    } else {
        return -1;
    }
}
```

<details> 
  <summary>Generated tests</summary>

```cpp
TEST(regression, sum_sign_test_1)
{
    int a[2][2] = {{4, 5}, {-3, -7}};
    int actual = sum_sign(a);
    EXPECT_EQ(-1, actual);
    int expected_a[2][2] = {{4, 5}, {-3, -7}};
    for (int it_40_0 = 0; it_40_0 < 2; it_40_0 ++) {
        for (int it_40_1 = 0; it_40_1 < 2; it_40_1 ++) {
            EXPECT_EQ(expected_a[it_40_0][it_40_1], a[it_40_0][it_40_1]);
        }
    }
}

TEST(regression, sum_sign_test_2)
{
    int a[2][2] = {{0, 7}, {8, 1}};
    int actual = sum_sign(a);
    EXPECT_EQ(1, actual);
    int expected_a[2][2] = {{0, 7}, {8, 1}};
    for (int it_41_0 = 0; it_41_0 < 2; it_41_0 ++) {
        for (int it_41_1 = 0; it_41_1 < 2; it_41_1 ++) {
            EXPECT_EQ(expected_a[it_41_0][it_41_1], a[it_41_0][it_41_1]);
        }
    }
}

TEST(regression, sum_sign_test_3)
{
    int a[2][2] = {{0, 0}, {0, 0}};
    int actual = sum_sign(a);
    EXPECT_EQ(0, actual);
    int expected_a[2][2] = {{0, 0}, {0, 0}};
    for (int it_42_0 = 0; it_42_0 < 2; it_42_0 ++) {
        for (int it_42_1 = 0; it_42_1 < 2; it_42_1 ++) {
            EXPECT_EQ(expected_a[it_42_0][it_42_1], a[it_42_0][it_42_1]);
        }
    }
}
```
</details>

### variable-length array
>Tests for the first function are weird a bit, which can be connected with [issue](https://github.com/UnitTestBot/UTBotCpp/issues/327)
```cpp
size_t variable_length(size_t len) {
    if (len > 100 || len == 0) {
        return 0;
    }
    size_t a[len];
    for (size_t i = 0; i < len; ++i) {
        a[i] = i + 1;
    }
    if (a[len / 2] == 3) {
        return 1;
    }
    return 2;
}

size_t variable_length_2(size_t len, unsigned int a[len]) {
    if (len > 10 || len == 0) {
        return 0;
    }
    for (size_t i = 0; i < len; ++i) {
        a[i] = i + 1;
    }
    if (a[len - 1] == 3) {
        return 1;
    }
    return 2;
}
```

<details> 
  <summary>Generated tests</summary>

```cpp
#pragma region regression
TEST(regression, variable_length_test_1)
{
    unsigned long actual = variable_length(4UL);
    EXPECT_EQ(1UL, actual);
}

TEST(regression, variable_length_test_2)
{
    unsigned long actual = variable_length(0UL);
    EXPECT_EQ(0UL, actual);
}

TEST(regression, variable_length_test_3)
{
    unsigned long actual = variable_length(104UL);
    EXPECT_EQ(0UL, actual);
}

TEST(regression, variable_length_2_test_1)
{
    unsigned int a[10] = {0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U};
    unsigned long actual = variable_length_2(1UL, a);
    EXPECT_EQ(2UL, actual);
    unsigned int expected_a[10] = {1U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U};
    for (int it_70_0 = 0; it_70_0 < 10; it_70_0 ++) {
        EXPECT_EQ(expected_a[it_70_0], a[it_70_0]);
    }
}

TEST(regression, variable_length_2_test_2)
{
    unsigned int a[10] = {0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U};
    unsigned long actual = variable_length_2(18374686479671623680UL, a);
    EXPECT_EQ(0UL, actual);
    unsigned int expected_a[10] = {0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U};
    for (int it_71_0 = 0; it_71_0 < 10; it_71_0 ++) {
        EXPECT_EQ(expected_a[it_71_0], a[it_71_0]);
    }
}

TEST(regression, variable_length_2_test_3)
{
    unsigned int a[10] = {0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U};
    unsigned long actual = variable_length_2(3UL, a);
    EXPECT_EQ(1UL, actual);
    unsigned int expected_a[10] = {1U, 2U, 3U, 0U, 0U, 0U, 0U, 0U, 0U, 0U};
    for (int it_72_0 = 0; it_72_0 < 10; it_72_0 ++) {
        EXPECT_EQ(expected_a[it_72_0], a[it_72_0]);
    }
}

TEST(regression, variable_length_2_test_4)
{
    unsigned int a[10] = {0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U};
    unsigned long actual = variable_length_2(10UL, a);
    EXPECT_EQ(2UL, actual);
    unsigned int expected_a[10] = {1U, 2U, 3U, 4U, 5U, 6U, 7U, 8U, 9U, 10U};
    for (int it_73_0 = 0; it_73_0 < 10; it_73_0 ++) {
        EXPECT_EQ(expected_a[it_73_0], a[it_73_0]);
    }
}

TEST(regression, variable_length_2_test_5)
{
    unsigned int a[10] = {0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U};
    unsigned long actual = variable_length_2(0UL, a);
    EXPECT_EQ(0UL, actual);
    unsigned int expected_a[10] = {0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U};
    for (int it_74_0 = 0; it_74_0 < 10; it_74_0 ++) {
        EXPECT_EQ(expected_a[it_74_0], a[it_74_0]);
    }
}

#pragma endregion
#pragma region error
TEST(error, variable_length_test_4)
{
    variable_length(2UL);
}

#pragma endregion
```
</details>

### arrays of unknown size

```cpp
unsigned int unknown_size(size_t len, unsigned int a[]) {
    if (len > 5 || len == 0) {
        return 0;
    }
    for (size_t i = 0; i < len; ++i) {
        a[i] = i + 1;
    }
    if (a[len - 1] == 3) {
        return 1;
    }
    return 2;
}
```

<details> 
  <summary>Generated tests</summary>

```cpp
TEST(regression, unknown_size_test_1)
{
    unsigned int a[10] = {0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U};
    unsigned int actual = unknown_size(1UL, a);
    EXPECT_EQ(2U, actual);
    unsigned int expected_a[10] = {1U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U};
    for (int it_23_0 = 0; it_23_0 < 10; it_23_0 ++) {
        EXPECT_EQ(expected_a[it_23_0], a[it_23_0]);
    }
}

TEST(regression, unknown_size_test_2)
{
    unsigned int a[10] = {0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U};
    unsigned int actual = unknown_size(8UL, a);
    EXPECT_EQ(0U, actual);
    unsigned int expected_a[10] = {0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U};
    for (int it_24_0 = 0; it_24_0 < 10; it_24_0 ++) {
        EXPECT_EQ(expected_a[it_24_0], a[it_24_0]);
    }
}

TEST(regression, unknown_size_test_3)
{
    unsigned int a[10] = {0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U};
    unsigned int actual = unknown_size(3UL, a);
    EXPECT_EQ(1U, actual);
    unsigned int expected_a[10] = {1U, 2U, 3U, 0U, 0U, 0U, 0U, 0U, 0U, 0U};
    for (int it_25_0 = 0; it_25_0 < 10; it_25_0 ++) {
        EXPECT_EQ(expected_a[it_25_0], a[it_25_0]);
    }
}

TEST(regression, unknown_size_test_4)
{
    unsigned int a[10] = {0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U};
    unsigned int actual = unknown_size(5UL, a);
    EXPECT_EQ(2U, actual);
    unsigned int expected_a[10] = {1U, 2U, 3U, 4U, 5U, 0U, 0U, 0U, 0U, 0U};
    for (int it_26_0 = 0; it_26_0 < 10; it_26_0 ++) {
        EXPECT_EQ(expected_a[it_26_0], a[it_26_0]);
    }
}

TEST(regression, unknown_size_test_5)
{
    unsigned int a[10] = {0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U};
    unsigned int actual = unknown_size(0UL, a);
    EXPECT_EQ(0U, actual);
    unsigned int expected_a[10] = {0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U, 0U};
    for (int it_27_0 = 0; it_27_0 < 10; it_27_0 ++) {
        EXPECT_EQ(expected_a[it_27_0], a[it_27_0]);
    }
}
```
</details>

## Statements and loops
### for

```cpp
int for_loop(int n) {
  int sum = 0;
  for (int i = 1; i <= n; ++i) {
    sum += i;
  }
  if (sum == 21) {
    return n;
  }
  if (sum < 10) {
    return n * 100;
  }
  return 2;
}
```

<details> 
  <summary>Generated tests</summary>

```cpp
TEST(regression, for_loop_test_1)
{
    int actual = for_loop(0);
    EXPECT_EQ(0, actual);
}

TEST(regression, for_loop_test_2)
{
    int actual = for_loop(6);
    EXPECT_EQ(6, actual);
}

TEST(regression, for_loop_test_3)
{
    int actual = for_loop(4);
    EXPECT_EQ(2, actual);
}
```
</details> 

### while

```cpp
int while_loop(int n) {
    int i = 0;
    while (i < n) {
        i = i + 1;
        if (n % i == 37)
            return 1;
        else if (i == 50)
            return 2;
    }
    return 0;
}
```

<details> 
  <summary>Generated tests</summary>

```cpp
TEST(regression, while_loop_test_1)
{
    int actual = while_loop(0);
    EXPECT_EQ(0, actual);
}

TEST(regression, while_loop_test_2)
{
    int actual = while_loop(536870912);
    EXPECT_EQ(2, actual);
}

TEST(regression, while_loop_test_3)
{
    int actual = while_loop(2111107707);
    EXPECT_EQ(1, actual);
}
```
</details> 

### do .. while

```cpp
int do_while_loop(int n) {
    int i = 0;
    do {
        i = i + 1;
        if (n % i == 37)
            return 1;
        else if (i == 50)
            return 2;
    } while (i < n);
    return 0;
}
```

<details> 
  <summary>Generated tests</summary>

```cpp
TEST(regression, do_while_loop_test_1)
{
    int actual = do_while_loop(0);
    EXPECT_EQ(0, actual);
}

TEST(regression, do_while_loop_test_2)
{
    int actual = do_while_loop(16777216);
    EXPECT_EQ(2, actual);
}

TEST(regression, do_while_loop_test_3)
{
    int actual = do_while_loop(301115647);
    EXPECT_EQ(1, actual);
}
```
</details>

### continue, break

```cpp
int continue_break(int n) {
    int i = n, res = 0;
    do {
        res += i;
        if (res > 100) {
            break;
        }
        if (i < 20) {
            continue;
        }
    } while (false);
    return res;
}
```

<details> 
  <summary>Generated tests</summary>

```cpp
TEST(regression, continue_break_test_1)
{
    int actual = continue_break(32);
    EXPECT_EQ(32, actual);
}

TEST(regression, continue_break_test_2)
{
    int actual = continue_break(0);
    EXPECT_EQ(0, actual);
}

TEST(regression, continue_break_test_3)
{
    int actual = continue_break(101);
    EXPECT_EQ(101, actual);
}
```
</details>

### goto

```cpp
int goto_keyword(unsigned int a) {
    unsigned int sum = 0;
    do {
        if (a == 15) {
            goto RET;
        }
        sum += a;
        a++;
    } while (a < 22);
    if (sum > 1000) {
        return 1;
    }
    return 2;
    RET: return -1;
}
```

<details> 
  <summary>Generated tests</summary>

```cpp
TEST(regression, goto_keyword_test_1)
{
    int actual = goto_keyword(128U);
    EXPECT_EQ(2, actual);
}

TEST(regression, goto_keyword_test_2)
{
    int actual = goto_keyword(15U);
    EXPECT_EQ(-1, actual);
}

TEST(regression, goto_keyword_test_3)
{
    int actual = goto_keyword(67108883U);
    EXPECT_EQ(1, actual);
}

TEST(regression, goto_keyword_test_4)
{
    int actual = goto_keyword(12U);
    EXPECT_EQ(-1, actual);
}

TEST(regression, goto_keyword_test_5)
{
    int actual = goto_keyword(14U);
    EXPECT_EQ(-1, actual);
}
```
</details>

## Input/Output

```cpp
void print_sign(int a) {
    if (a < 0) {
        printf("'a' is negative\n");
    } else if (a > 0) {
        printf("'a' is positive\n");
    } else {
        printf("'a' is zero\n");
    }
}
```

<details> 
  <summary>Generated tests</summary>

```cpp
TEST(regression, print_sign_test_1)
{
    print_sign(0);
}

TEST(regression, print_sign_test_2)
{
    print_sign(1);
}

TEST(regression, print_sign_test_3)
{
    print_sign(-1);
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