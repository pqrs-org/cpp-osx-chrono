[![Build Status](https://github.com/pqrs-org/cpp-osx-chrono/workflows/CI/badge.svg)](https://github.com/pqrs-org/cpp-osx-chrono/actions)
[![License](https://img.shields.io/badge/license-Boost%20Software%20License-blue.svg)](https://github.com/pqrs-org/cpp-osx-chrono/blob/main/LICENSE.md)

# cpp-osx-chrono

A utility for `mach_absolute_time`.

## Requirements

cpp-osx-chrono depends the following classes.

- [pqrs::json](https://github.com/pqrs-org/cpp-json)
- [type_safe](https://github.com/foonathan/type_safe)

## Install

Copy `include/pqrs` and `vendor/vendor/include` directories into your include directory.

## Refreshing vendored dependencies

Run the following command from the repository root.

```shell
make -C vendor update
```
