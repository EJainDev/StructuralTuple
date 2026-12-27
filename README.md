# Structural Tuple
> A simple, structural variant of std::tuple for use in compile time evaluated contexts

## Contents

- [Quick Start](#quick-start)
- [Installation](#installation)
    - [CMake FetchContent (Recommended)](#cmake-fetchcontent-recommended)
    - [Build From Source](#build-from-source)
- [Usage](#usage)
    - [Constructors](#constructors)
    - [Member Functions](#member-functions)
    - [tuple_cat](#tuple_cat)
- [Motivation](#motivation)

## Quick Start

Include `<meta>` before importing the module. GCC 16.2 needs the reflection library declarations visible when it instantiates tuple storage.

```cpp
#include <meta>
import structural_tuple;

int main() {
    constexpr structural_tuple::tuple<int, float> values{3, 4.2F};
    static_assert(values.get<0>() == 3);
}
```

## Installation

### CMake FetchContent (Recommended)

This project uses C++26 modules and reflection.

Requirements:
- CMake 4.3+
- Ninja and a compiler with C++26 modules and reflection support
- GCC 16.2 with libstdc++ or Bloomberg clang-p2996 21.0.0git (`f72d85e5`) with libc++

The CMake target propagates `-freflection` on GCC and `-freflection-latest -stdlib=libc++` on Clang. Use the same standard library for all C++ dependencies.

Example:
```cmake
include(FetchContent)

FetchContent_Declare(
    StructuralTuple
    GIT_REPOSITORY https://github.com/EJainDev/StructuralTuple.git
    GIT_TAG v1.1
)

FetchContent_MakeAvailable(StructuralTuple)

add_executable(example main.cpp)
target_link_libraries(example PRIVATE structural_tuple::structural_tuple)
target_compile_features(example PRIVATE cxx_std_26)
```

In your source file:
```cpp
#include <meta>
import structural_tuple;
```

### Build From Source

Open the repository in VS Code with Dev Containers and choose **GCC 16.2** or **Bloomberg clang-p2996**. Both x86-64 configurations include CMake 4.4.3, Ninja and GoogleTest. The Clang configuration uses the pinned `vsavkov/clang-p2996:amd64` image and builds GoogleTest from source with libc++.

Run these commands inside either container. The compiler name keeps the build directories separate.

```bash
cmake -S . -B "build/$CXX" -G Ninja -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTS=ON
cmake --build "build/$CXX" -j2
ctest --test-dir "build/$CXX" --output-on-failure
cmake --install "build/$CXX" --prefix "$HOME/.local"
```

Use as an installed package:

```cmake
find_package(StructuralTuple 1.1 REQUIRED)

add_executable(example main.cpp)
target_link_libraries(example PRIVATE structural_tuple::structural_tuple)
target_compile_features(example PRIVATE cxx_std_26)
```

## Usage

### Constructors

You can construct tuples with explicit types:

```cpp
#include <meta>
import structural_tuple;

structural_tuple::tuple<int, double> a{1, 2.5};
```

Or use class template argument deduction:

```cpp
#include <meta>
import structural_tuple;

auto b = structural_tuple::tuple{3, 4.0F, true};
```

Empty tuples are supported:

```cpp
#include <meta>
import structural_tuple;

structural_tuple::tuple<> empty{};
```

### Member Functions

Access by index:

```cpp
#include <string>
#include <tuple>
#include <type_traits>
#include <meta>
import structural_tuple;

structural_tuple::tuple<int, std::string> t{42, "hello"};

auto& first = t.get<0>();
const auto& second = t.get<1>();
```

Free `get` overloads also work, including structured bindings and tuple-like traits:

```cpp
#include <string>
#include <tuple>
#include <type_traits>
#include <meta>
import structural_tuple;

structural_tuple::tuple<int, double, std::string> t{1, 2.5, "x"};

static_assert(std::tuple_size_v<decltype(t)> == 3);
static_assert(std::is_same_v<std::tuple_element_t<1, decltype(t)>, double>);

auto [x, y, z] = t;
auto v = structural_tuple::get<0>(t);
```

`begin()` and `end()` expose member reflection metadata for compile time iteration.

### tuple_cat

This library contains an optimized `tuple_cat` that leverages reflection to avoid heavy template usage. `tuple_cat` concatenates structural tuples into a new structural tuple:

```cpp
#include <string>
#include <tuple>
#include <type_traits>
#include <meta>
import structural_tuple;

structural_tuple::tuple<int, double> left{1, 2.5};
structural_tuple::tuple<std::string, bool> right{"hello", true};

auto combined = structural_tuple::tuple_cat(left, right);

static_assert(std::tuple_size_v<decltype(combined)> == 4);
```

## Motivation

C++26 reflection significantly enhances compile time capabilities. With this, it becomes more relevant to return multiple values out of consteval functions for runtime code. However, to use `std::define_static_*` on the return value, the type of the return value must be structural. When creating arrays or objects with tuples, `std::tuple` makes that impossible across different compilers. Therefore, this tuple type is completely structural, supports for-each loops (with a constraint of course), and meets the standard tuple-like object constraints.