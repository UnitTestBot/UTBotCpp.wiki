<!---
route: /docs/cpp/usage/clion/generating
parent: Documentation
menu: Usage
description: This page describes various ways to generate tests from CLion. 
--->

# Generating Tests in CLion

This page describes various ways to generate tests from CLion. 

## Generating Tests for Project

You can generate tests for the entire project.

**How-to steps**:

1. Press `Shift` twice to open search window 
2. Search for `UTBot: Generate Tests for project`

![projectClionGif](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/generate/for-project-demo.gif?raw=true)

> 📝**Note**
>
> It can take some time to analyze a big project. If you see a pop-up message at the right bottom corner of the IDE window, it means analysis is still in progress.
> Once code analysis is completed, a test folder will be created.

## Generating Tests for Folder

You can generate tests for the folder.

**How-to steps**:

1. Right mouse click on folder in Project View
2. Select `UTBot: Generate Tests for Folder`

![folderGif](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/generate/for-folder-demo.gif?raw=true)

## Generating Tests for File

You can generate tests for a `'*.c'` file.

> 📝**Note**
>
> It's worth to note only public functions (declared in a corresponding header file) are considered as targets for tests.

**How-to steps**:

1. Right mouse click in editor for c/cpp file
2. Select `UTBot: Generate Tests... for Current File`.

![file.Gif](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/generate/for-file-demo.gif?raw=true)

Once code analysis is completed, a test folder with test named according convention `test_%filename%.cpp` will be
created. Now you can sync local and remote environments, recompile the project and run tests.

## Generating Tests for Function

Generate tests for a particular function is also possible.

**How-to steps**:

1. Move the caret inside function body;
2. Right mouse click to a text editor;
3. Select `UTBot: Generate Tests... > for Current Function`.

![function.Gif](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/generate/for-function-demo.gif?raw=true)

Once code analysis is completed, a test folder with test named according convention `test_%filename%.cpp` will be
created. Now you can sync local and remote environments, recompile the project and run tests.

## Generating Tests for Line

It's even possible to cover a particular branch instead of entire function.

**How-to steps**:

1. Move the caret to a line you're going to cover by a test;
2. Right mouse click to a text editor;
3. Select `UTBot: Generate Tests... > for Current Line`.

![lineGif](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/generate/for-line-demo.gif?raw=true)

Once code analysis is completed, a test folder with a test file named according convention `test_%filename%.cpp` will be
created. Now you can sync local and remote environments, recompile the project and the run test.

## Generating Tests with Prompted Result

If you need to find parameters for which a function returns a specific output, you may find this UTBot feature extremely
useful.

> 📝**Note**
>
> In general, UTBot **is not able to solve NP-hard problems**, that's why it is meaningless to use this feature on, for example, hash functions.

**How-to steps**:

1. Move the caret inside a function body;
2. Right mouse click to a text editor;
3. Select `UTBot: Generate Tests... > with a Prompted Result`.

![lineGif](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/generate/with-prompted-result-demo.gif?raw=true)

Set up a condition (as an inequation or as an equation) the target output satisfies:
an operator (in C syntax), a value (constants supported only).

## Generating Tests that Fail Assertion

If some code blocks in your project are guarded by asserts (means, classic C-language asserts provided by "assert.h")
you probably want to know which parameters break them. With UnitTestBot you can generate tests to find such parameters.

**How-to steps**:

1. Move the caret to a line with `assert(...)` statement you're going to break;
2. Right mouse click to a text editor;
3. Select `UTBot: Generate Tests... > that Fail an Assertion`.

![lineGif](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/generate/for-assertion-demo.gif?raw=true)

Once code analysis is completed, a test folder with a test file named according convention `test_%filename%.cpp` will be
created.

> ⚠️**Be advised**
>
> It's not recommended to include assert-failures tests to a common test suite with regular checks as a failure triggers the engine to terminate tests execution.
