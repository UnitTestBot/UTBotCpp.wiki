# Symcretes and Concretizing Solver #

## Overview ##

Symcretes (**sym**bolic and con**crete**) are symbolic variables with concrete values. This is important functionality for concolic memory model in KLEE, which allow reduce complexity of computation for most queries to solver, and, what is more important, maintain complex features, such as lazily initialized objects or objects of symbolic sizes. This achieved by holding an appropriate model of memory for each state in every moment of execution.

More formally, this feature can be considered as a modification of "observer" pattern for `ExecutionState`. It subscripts on `Solver` and decorate required queries. After receiving response it handles it to modify internal objects.

## The benefit ##

During symbolic execution we may receive multiple symbolic values, e.g. simple reads from symbolic arrays, or complex expressions like xor of some sums and multiples and other. Usually solving this constraints may take solvers a long time to finally come up with a solution. But if we try to suggest solution for part of these constrains, we may slightly optimize computations of such queries.

Another benefit of this feature is that it is allow to maintain concrete model for specified objects during symbolic execution and dynamically modify them.

## Array sources ##

Before describing symcrete functionality we will talk about a new characteristic for `Array`'s --- `ArraySource`. Array source indicates *how* this array has been created. E.g., arrays for symbolic addresses have one source, arrays with content of symbolic object have another. They can be created via calls to `SourceBuilder`. As usually they do not have any additional parameters, they can be received as a references to static fields in SourceBuilder (as `ConstantSource` or `MakeSymbolicSource`), but if they have so (like a `ConstantWithSymbolicSize` has defaultValue field), they create a new instances of sources.

Sources describes sources of symcretes as well as sources of arrays.

## Symcrete ##

Symcrete is just a pair of symbolic array and exact value for it. All of them explicitly stored in `Assignment` named `concretization` in `ConstraintsSet`, as they are characterize every such set. Public interface for them simple:

 * `Constraints::updateConcretization`
 * `Constraints::getConcretization`

And that is all available methods from code, but enough to invoke inner mechanism to work with them. Symcrete itself a useless entity, until it meet `ConcretizationManager` or `ConcretizingSolver`. 

## Concretizing Solver ##

Concretizing solver is the core solver for symcretes. It add to constraints in every query additional equality constraints between reads from symcretized expressions and it values. This query then pass to underlying solvers. As a result we can receive either `ValidResponse` or `InvalidResponse` (as we are working with *Theorem Prover*, not just sat solver).

* `ValidResponse` is a response, which hold the `validityCore` --- the core formulas of theorem sent to SMT solver.
* `InvalidResponse` is a response, which hold counterexample values for query, i.e. values with which theorem become invalid.

Our target in this solver is to receive `InvalidResponse` if it is possible, as concretization for symcretes with current ConstraintSet may accidently prove the query (as we restricted some values with equalities). To overcome that we could simply remove all concretizations and ask solver again unconcretized query, but in most cases removing this do not to remove all such equality constraints. So, to determine which constraints really affect validity we look into `validityCore` and search for all constraints related to symcretes. Such relations expressed with symbolic sources of `Array`'s included in `validityCore`. 

Described above relaxation happen in function named `ConcretizationManager::relaxSymcreteConstraints`. Also that is the space for additional actions to receive proper concretization (one of which is using in topic about <!--TODO:-->`Symbolic Sizes`).

## ConcretizationManager ##

Simply, it is mapping from set of constraints (not `ConstraintSet`, just a `std::set`). All results from `ConcretizingSolver` deliver to this container, and it maps all expressions from query to concretization (`Assignment` in our case) to probably take them later (or update concretization for ConstraintSet in Executor). 

## Notes ##

* It is a **strong invariant** that `constraintSet` in every `ExecutionState` should have concretizations to all symcrete values in it constraints, in other words, we should **always** maintain model for symcretes.
