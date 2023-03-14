# Lazy Initialization #

## Overview ##

Lazy initialization is a mechanism that allows symbolic execution to explore additional behaviors of program, that cannot be deduced from the current context. In particular, this feature may create additional object in address space of program under analysis, if we will meet pointer, that can resolve somewhere else, except existing objects. It is well-known technique, which are appiled in many state-of-art engines. We provide our own implementation base on KLEE symbolic engine.

## Idea on example ##

Consider the following function:

```cpp
int *ptr;
klee_make_symbolic(&ptr, sizeof(ptr), "ptr");
foo(ptr);
// ...
void foo(int *x) {
  *x = 10;
  assert(*x);
}
```

If we try to analyze this function with original KLEE, we will run this function with symbolic argument `*x`. It will either fail on the line `*x = 10;` with `memory error: out of bounds`, or resolve to any global object that currently exists (e.g., `errno` variable). This might be not that behavior that user expect when use such analyzers, as this function might be used only with arguments to existing objects (on a heap, or on a stack), and check some invariants inside.

To overcome that obstacle we introduce a `Lazy Initialization` mechanism, which forces KLEE to create a new object when symbolic pointer can be resolved somewhere else, except existing objects. Take a look at the example above one more time: with this new feature on the line `*x = 10;` we will allocate one more object of type `int` during pointer dereferencing, and use it in the future without corrupting global objects.

More formally, without lazy initialization engine can only under-approximate behavior of program. But with this new feature we can make a lot more precise analysis.

## Full symbolic model ##

First implementation of this feature can be found in earlier releases of our version of KLEE.

More detailed, lazy initialization can happen during memory operation --- either on `load` or `store` instructions --- in function `klee::Executor::executeMemoryOperation`. If this function receives a pointer, that cannot be resolved to exactly one object, it searches through all objects in address space and check if pointer can dereference to any object. After that, it forks initial state, with which we came to `executeMemoryOperation`, and if pointer still can be resolved to some memory location, KLEE initialize one more memory object with this symbolic address (in KLEE code it is represented as `ref<Expr>`) and fixed size of pointee type (from the example we will initialize just a new `int` of size 4 bytes).
All sequential requests for the address of that memory object will result in this symbolic address.

Note, that this approach may affect performance, as we may add many additional formulas to solver queries.

## Symcretes ##

To overcome that obstacle we introduce a new type of expressions named `symcretes`. This is a symbolic value, that holds concrete value during symbolic engine execution.
More about them you can read in <!--TODO:--> this article.

Since now all symbolic addresses receive a concrete value during initialization from system `malloc`. This simple modifications speed up symbolic execution in many times as it simplifies queries to solver. This type of optimization can be considered as approximation of KLEE behavior: note, that if expression with such equalities on addresses will cause UNSAT in solver, we will not do anything (i.e. do not recompute addresses), as such UNSAT's can happen only if user somehow compared pointers, which is unspecified behavior by standard. 

## Symbolically sized LI objects ##

With a new feature of symbolically sized objects we can extend behavior of lazy initialized object. Consider the following example:

```cpp

int *ptr;
klee_make_symbolic(&ptr, sizeof(ptr), "ptr");
foo(ptr);

int foo(int *x) {
  x[1] = 10;
  x[2] = 2 * x[1];
  return x[2];
}
```

As written above, in old-style lazy initialization we would allocate a memory object of size 4. In this example it lead to `memory error: out of bound` at line `x[1] = 10;`, which is not expected behavior for this function as it seems to get arrays as arguments.

With symbolic sizes feature we can specify size to be a symbolic value greater or equal that size of pointee object.
It allows us to handle such cases properly.
