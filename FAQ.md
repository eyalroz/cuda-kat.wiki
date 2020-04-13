Some frequently, or not-so-frequently, asked questions about the library which have not evolved into meriting a page of their own.

### What is the relation between `cuda-kat` and `cuda-api-wrappers`?

[`cuda-api-wrappers`](https://github.com/eyalroz/cuda-api-wrappers) is a header-mostly library by the same (main) author as `cuda-kat`. It is a library for _host-side_ code, while cuda-kat is a library of _device-side_ code, or code which can work on both the device-side and the host side. `cuda-api-wrappers` is simply a different way to use the CUDA Runtime API - it does not provide additional functionality.

There is no need to use `cuda-api-wrappers` for writing kernels (or related host-side code) with `cuda-kat`, and vice-versa - `cuda-api-wrappers` doesn't care what you wrote your kernel with and is not aware of `cuda-kat` facilities. However, the _unit tests_ for `cuda-kat` (which are built only as an option) do require `cuda-api-wrappers`.

### Is the C string library implementation in `cuda-kat` optimized?

No, it is a naive, non-collaborative, per-thread implementation.

### If `builtins::` functions translate to single PTX instructions, what's the use `ptx.cuh` and `on_device/ptx`?

The `builtins` code is type-generic - templated on the parameter type(s); the code in ptx/ is not templated (essentially), and involves concrete types. Also, some functions in `builtins` use CUDA-supplied PTX instruction wrappers, while others use the ones we supply.

### I believe something is missing from the library which really should be in it...

That's quite possible; open an [issue](https://github.com/eyalroz/cuda-kat/issues) about it and try to convince me. Better still - fork the repository,, implement that piece of functionality, add your code, write a unit test and make a Pull Request (PR).

### I believe `cuda-kat` has some unnecessary/redundant code in it

That's also possible; open an [issue](https://github.com/eyalroz/cuda-kat/issues) about it and try to convince me to remove it.