# GoogleTest

### Announcements

#### Documentation Updates

Our documentation is now live on GitHub Pages:  
https://google.github.io/googletest/  
We recommend viewing the documentation on GitHub Pages instead of directly in the repository.

#### Release 1.17.0

[Release 1.17.0](https://github.com/google/googletest/releases/tag/v1.17.0) is now available.

The 1.17.x branch [requires at least C++17](https://opensource.google/documentation/policies/cplusplus-support#c_language_standard).

#### Continuous Integration

We use Google's internal systems for continuous integration.

#### Coming Soon

* We are planning to take a dependency on [Abseil](https://github.com/abseil/abseil-cpp).

## Welcome to **GoogleTest**, Google's C++ testing framework!

This repository is a merger of the formerly separate GoogleTest and GoogleMock projects.  
These projects were closely related, so it makes sense to maintain and release them together.

### Getting Started

See the [GoogleTest User's Guide](https://google.github.io/googletest/) for documentation.  
We recommend starting with the [GoogleTest Primer](https://google.github.io/googletest/primer.html).

More information about building GoogleTest can be found at [googletest/README.md](googletest/README.md).

## Features

* xUnit test framework:  
  GoogleTest is based on the [xUnit](https://en.wikipedia.org/wiki/XUnit) testing framework, a popular architecture for unit testing.
* Test discovery:  
  GoogleTest automatically discovers and runs your tests, eliminating the need to manually register them.
* Rich set of assertions:  
  Provides various assertions such as equality, inequality, exceptions, and more.
* User-defined assertions:  
  You can define custom assertions to test your specific code.
* Death tests:  
  Supports death tests, which verify that your code exits in a specific way.
* Fatal and non-fatal failures:  
  Specify whether a test failure is fatal or non-fatal, so tests can continue if desired.
* Value-parameterized tests:  
  Runs multiple times with different input values.
* Type-parameterized tests:  
  Runs with different data types.
* Various options for running tests:  
  Run individual tests, in a specific order, or in parallel.

## Supported Platforms

GoogleTest follows Google's [Foundational C++ Support Policy](https://opensource.google/documentation/policies/cplusplus-support).  
See [this table](https://github.com/google/oss-policies-info/blob/main/foundational-cxx-support-matrix.md) for a list of supported compilers, platforms, and build tools.

## Who Is Using GoogleTest?

In addition to many internal Google projects, GoogleTest is used by:

* [Chromium projects](https://www.chromium.org/) (Chrome browser and Chrome OS)
* [LLVM](https://llvm.org/) compiler
* [Protocol Buffers](https://github.com/google/protobuf), Google’s data interchange format
* [OpenCV](https://opencv.org/) computer vision library

## Related Open Source Projects

* [GTest Runner](https://github.com/nholthaus/gtest-runner): Qt5-based automated test runner with GUI.
* [GoogleTest UI](https://github.com/ospector/gtest-gbar): Test runner with progress bar and test tracking.
* [GTest TAP Listener](https://github.com/kinow/gtest-tap-listener): Implements TAP protocol for test results.
* [gtest-parallel](https://github.com/google/gtest-parallel): Runs tests in parallel.
* [GoogleTest Adapter](https://marketplace.visualstudio.com/items?itemName=DavidSchuldenfrei.gtest-adapter): VS Code extension for viewing and running GoogleTest.
* [C++ TestMate](https://github.com/matepek/vscode-catch2-test-adapter): Another VS Code extension for tests.
* [Cornichon](https://pypi.org/project/cornichon/): Small Gherkin DSL parser for generating GoogleTest stub code.

## Contributing Changes

Please read [CONTRIBUTING.md](https://github.com/google/googletest/blob/main/CONTRIBUTING.md) for contribution details.

Happy testing!
