<!---
name: Interactive mode
route: /docs/cpp/advanced/interactive-mode
parent: Documentation
menu: advanced
description: Description of KLEE interactive mode   
--->

## Interactive mode

In the previous utbot's version `Generate Tests For Project` and `Generate Tests For Current File` launch `klee` for every function in a project or a file respectively. `Klee` spends significant part of time to preprocess an input file, which small changes, when we generate tests for all functions in one file. Only entrypoint changes between different launches of `klee`.

`Interactive mode` solves this problem: now we generate tests for all functions in a file for one launch of `klee`. And we make several parallel processes with `fork()` after `klee` finishes preprocessing to work with test generation for different functions.
 
See the difference in time:

|interactive_mode \ number of functions in file | 10 | 50 | 100 | 500|
|--------------------------------------------|----|----|------|-----|
|without interactive | 14.2s | 71.6s | 143.9s | 963s |
|with interactive and 1 parallel process| 3.8s | 14.9s | 30.3s | 189s |
|with interactive and 5 parallel process | 2.2s | 6.6s | 12.4s | 66.8s |
|with interactive and 10 parallel process | 1.9s | 5.7s | 10.4s | 52.3s |