:heavy_check_mark: :x:
# C features
- [Basic types](https://en.cppreference.com/w/c/language/type):
    - char
    - integral types :heavy_check_mark: [[example]](#intergal-types)
    - [extended] __int128 / __uint128
    - _Bool
    - floating-point types: float, double, long double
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
    - pointers to void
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
## Integral types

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