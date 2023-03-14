# Symbolic sizes #

## Overview ##

*To understand this article it is recommended to read the description of <!--TODO: add reference-->`Symcretes`.*

Symbolic sizes is a feature which supports allocations with non-constant sizes. Simply we make bot sizes and addresses of such objects symcretes. To reduce memory consumption we always try to maintain smallest model as possible and use a new entity `SparseStorage` to save responses from solvers for huge allocations.

## Problem ##

Often in code people use dynamic memory allocations. Consider the example:

```cpp
void *allocate(int size) {
  void *storage = malloc(size);
  return storage;
}
```

If we try to run original KLEE on this code with symbolic argument `size`, it will approximate size of memory allocation with smallest power of 2 as possible. In many cases it is not enough, as usually we want to know actual size of object (e.g. if we allocate memory and use it through some types, in test we would like to see size equals to the greatest size of the accessed types). What is more important, proposed way to allocate objects can not dynamically change during execution. Take a look at the following piece of code:

```cpp
int n = klee_int("n");
char *s = (char *)malloc(n);
if (n > 1) {
  s[1] = 20;
  if (n > 2) {
    return 0;
  }
} 
return 1;
```

In the original KLEE once we have chosen size for memory object, we will not be able to change it in the future, so in this example it will never `return 0` from current function.

## How symcretes help ##

Allocations of symbolic size can be considered as a pair of symbolic address and symbolic size. Symbolic address appear from the fact, that for different sizes addresses may have different values. As we want to maintain model for current objects in memory we make both sizes and addresses symcrete. For sizes we make an additional `SizeSource` array source and for address `AddressSource`.

We can notice, that as we are trying to model addresses in memory with systems `malloc`, values from addresses received from solver almost always will not be appropriate. To generate appropriate values we introduce a new entity called `AddressGenerator`.

## Address Generator ##

In general, it is just an interface with only one method `allocate(size_t size)`. Consequently, all classes which implement this interface should give appropriate addresses for all calls to `allocate` (e.g. non-overlapping). In another words it can be represented as a `solver` for memory addresses.

One possible implementation located in `lib/Core/AddressManager.h`. Besides it implement `allocate` method, it also introduce `allocateMemoryObject()` method.
Firstly, we will describe `allocate` method: it allocate objects with sizes equal to powers of 2, if required, and return them. It is important that this method not only allocate storage in space, but allocates a MemoryObject with required size. As it allocates a memory object, it should copy properties of some another memory object, so it is **strong invariant** that to use this address generator we should always have same memory object with another size in memory. Also note, that same memory objects with different sizes have the same `ID`.

## Combining Symcretes with Address Generator ##

From the topics above we may notice, that we allocate additional memory if we want to recompute size of some memory object. This may seem like useless action as we can always maintain storage for the biggest allocation, but in this way we would change addresses in execution states without changing sizes (except one for which we recomputed size). This may break validity of constraints in these execution states, so it is not good practice. So, for the execution state which require recomputation of size we would simply return an address to allocation with new size.

Recall that such recomputation happen in `ConcretizingSovler::relaxSymcreteConstraints()`. So, after removing all equalities for symcretes which make a query valid we assign received addresses as a solutions for symbolic `Array`'s and check if query evaluates to true. If not, then relaxation is impossible.

## Reducing memory consumption ##

In order to reduce memory consumption we introduce a new mechanism of minimization in `SolverImpl` --- interface for all optimizing solvers. Function `computeMinimalUnsignedValue(const Query &query)` is useful to compute minimal unsigned value for expression in `query.expr`. Simply it uses approach to solve search version of NP-complete problem via binary search with decision version of the SMT.

Firstly it attempts to find the right border for given value: such border, that minimal value can be less then it. It can be achieved by just multiplying border twice every time, until solution start exist, but for huge allocations it may take many queries (e.g. if we have met a constraint for size `if (size > 100'000) { ... }`). To avoid this problems we make a "binary search on bits" to find the appropriate power of 2. After computing right border we start a usual binary search in order to find the minimal value.

To optimize huge allocations we implement a `SparseStorage` --- an array with default value (like a usual `std::unordered_map`, but which does not allocates memory on every read memory access).

Nevertheless, we do not allocate too much memory (more then specified in option `--max-sym-alloc`). There are two ways to handle such cases --- either do not explore such state or return NULL to model `malloc`'s behavior on huge allocs. Consider the following code:

```cpp
char *s1 = (char *)malloc(n + 1);
char *s2 = (char *)malloc(n - 1);
if (n == 0) {
  s1[0] = 10;
}
```

With first way we will not achieve line `s1[0] = 10;`, which is not good. Second way would be more appropriate here. But the main problem for now that we cannot mock calls to `malloc`, so received test would be irreproducible.

## Updating execution states ##

After relaxation in `ConcretizingSolver` we should have a solution for state constraints with a new one in `ConcretizationManager`. We need to update memory object in address space only if we have added a new constraint. So will will simply ask a `ConcretizationManager` for a concretization of new constraints and update memory objects.

## Uninitialized memory problem ##

Currently KLEE does not handle uninitialized memory properly. Consider the following example:

```cpp
int n = klee_int("n");
int *s = (int *)malloc(8);
if (n > 0) {
  s[n] = 10;
  assert(s[0] == 0);
}
```

In this code KLEE will never fail the assertion as in origin KLEE it was supposed that all uninitialized memory initializes to 0 by default. However, it is incorrect behavior according to standard (it is unspecified behavior, i.e. two consequential reads from uninitialized memory cell may return different values). To support this behavior in our version with symbolic size we need to somehow specify that the reads from all memory by index above the current size always evaluate to 0. One way is to do it with quantifiers, which might be complex enough for the solver (on svcomp benchmark it worsened results in comparison even with original KLEE). Another way is to use Z3 feature of "constant arrays" --- i.e. arrays with predefined value ar every array index. To create such arrays  a new Symbolic Source was added --- `ConstantWithSymbolicSizeSource`.

## Future work ##

This work is very important for composition in bidirectional version of KLEE --- all, as it require to all objects, which can be achieved in current pob to have a unbounded size.
