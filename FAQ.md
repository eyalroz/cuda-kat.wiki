Some frequently, or not-so-frequently, asked questions about the library which have not evolved into meriting a page of their own.

## Questions regarding specific facilities

### Is `kat::span` like [`std::span`](https://en.cppreference.com/w/cpp/container/span) or like `gsl::span`?

`std::span`. While it's true that `gsl-lite`'s span class supports CUDA, so I could theoretically just use that - I've added an adaptation / back-porting of the GNU libstdc++ library's `std::span` implementation. I am of two minds about this choice, as on the one hand, it's more standards-compliant, but on the other, `gsl::span` has some useful functionality not in the standard.

Of course, it's entirely C++11, despite its functionality being similar to `std::span` (which was introduced in C++20).

### If `builtins::` functions translate to single PTX instructions, what's the use `ptx.cuh` and `on_device/ptx`?

The `builtins` code is type-generic - templated on the parameter type(s); the code in ptx/ is not templated (essentially), and involves concrete types. Also, some functions in `builtins` use CUDA-supplied PTX instruction wrappers, while others use the ones we supply.

### Is the C string library implementation in `cuda-kat` optimized?

No, it is a naive, non-collaborative, per-thread implementation. With that in mind - there's nothing particular bad about to my knowledge.

### How good is the unit test coverage of the library?

For now, coverage is not assessed by an automated (and it's not clear this will work well with GPU kernel code; and there's the question of which types need to have templates instantiated for them, etc.)

A rough answer is that every freestanding function in the `on_device` directory has (AFAICT and at the time of writing) an associated test case. Some of these may be more thorough, others may only test typical usage. There are no "I'm sure it works" functions. As far as container classes are concerned, I've adopted test suites from one or the other standard C++ libraries, but coverage may still be a bit lacking. Particularly, they have not been thoroughly tested with a plethora of element types.

See also [issue #24](https://github.com/eyalroz/cuda-kat/issues/24). I can also say that more than 100,000 individual checks are made as part of the unit tests, if you like big numbers :-P

## Relation to other projects/libraries

### Doesn't nVIDIA's Thrust library already provide a lot of standard-library like functionality?

Thrust's basic use paradigm is calling STL-like functions (transform, copy, fill, sum/accumulate etc.) - but instead of them executing on the CPU, with inputs and outputs in main system memory - they execute on the GPU, on thrust-specific "device vectors"; see [https://docs.nvidia.com/cuda/thrust/index.html#vectors](here).

`cuda-kat` differs from this paradigm in several senses:

1. It's a device-side library. Whatever STL-like functions it has are for execution within kernels (`__global__` functions) and `__device__` functions.
2. Most functionality is at a more local scope, i.e. block, or warp, or thread. Of course, all threads execute the same code, but the data is usually block/warp/thread-specific and the results only shared with the rest of the block/warp or not shared at all.
3. `cuda-kat` does not require the use of its own owning data structures. Functions typically take pointers, or pointers and lengths.
4. The data structures `cuda-kat` provide are CUDA-device-side-enabled versions of standard-library data structures (e.g. `span`, `array`, `tuple`).


### Does `cuda-kat` overlap the functionality in `libcu++`?

(Will be written soon.)

### What is the relation between `cuda-kat` and `cuda-api-wrappers`?

[`cuda-api-wrappers`](https://github.com/eyalroz/cuda-api-wrappers) is a header-mostly library by the same (main) author as `cuda-kat`. It is a library for _host-side_ code, while cuda-kat is a library of _device-side_ code, or code which can work on both the device-side and the host side. `cuda-api-wrappers` is simply a different way to use the CUDA Runtime API - it does not provide additional functionality.

There is no need to use `cuda-api-wrappers` for writing kernels (or related host-side code) with `cuda-kat`, and vice-versa - `cuda-api-wrappers` doesn't care what you wrote your kernel with and is not aware of `cuda-kat` facilities. However, the _unit tests_ for `cuda-kat` (which are built only as an option) do require `cuda-api-wrappers`.

## Other general questions

### I believe something is missing from the library which really should be in it...

That's quite possible; open an [issue](https://github.com/eyalroz/cuda-kat/issues) about it and try to convince me. Better still - fork the repository,, implement that piece of functionality, add your code, write a unit test and make a Pull Request (PR).

### I believe `cuda-kat` has some unnecessary/redundant code in it

That's also possible; open an [issue](https://github.com/eyalroz/cuda-kat/issues) about it and try to convince me to remove it.

