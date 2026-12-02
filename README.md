# ISO 8583 Parser

## Overview

ISO 8583 parser implemented in C++17 using the NIBSS POS Interface Specification v1.16.

The implementation supports FIXED, LLVAR and LLLVAR fields, primary and secondary bitmaps, and the 20 data elements required by the assignment. Malformed messages are rejected with `ParseError`.

## Dependencies

- C++17 compatible compiler
- CMake 3.16 or later
- Boost headers
- POSIX threads
- Linux or WSL environment

## Build

From the repository root:

```bash
cmake -S . -B build
cmake --build build
```

## Run tests

```bash
ctest --test-dir build --output-on-failure
```

Individual test groups can also be executed:

```bash
./build/parser_tests fixed
./build/parser_tests llvar
./build/parser_tests lllvar
./build/parser_tests bitmap
./build/parser_tests message
```

All five public test groups passed in the local development environment.

## Configuration note

The CMake configuration was updated for compatibility with Boost 1.90, which does not require a separately linked Boost.System library. A separate target was also configured for the parser tests.

## Secure coding questions

The written answers are available in [secure_coding_answers.md](secure_coding_answers.md).