## Motivation

Practically every kernel author has found him/herself writing the following line of code, computing the global id of a thread in a linear grid:
```
auto global_thread_id = threadIdx.x + blockIdx.x * blockDim.x;
```
and perhaps you've even written your own utility function, e.g.
```
auto global_thread_id() { return threadIdx.x + blockIdx.x * blockDim.x; }
```
well, that's just one named piece of information about the thread and the current kernel's grid. But the are lots more: A thread's id as a lane within the current warp; how many warps fit in the current block; how many threads does the grid have in total; and so on.

## Upto-3-dimension types and dimension-cognizant operations

CUDA's data types for grid and block dimensions, and positions within them, are all 3-dimensional. But - kernels are often only 2-dimensional or linear, and this fact is known at compile-time. cuda-kat provides `less_than` and `equals` functions, as well as the unary `size()` and others, templated on the known dimensionality of the grid (or the block) - so no clock cycles are wasted. Types are defined both for the maximum-3-dimensional data, and for single dimensions.

## The `grid_info` functions

The five relevant entities in this respect are: 

* the complete grid.
* blocks.
* warps.
* threads, which are also
* lanes

Now, functions typically regard two of these (E1, E2) call, and have one of the following forms:

* What is the (possibly-multi-dimension) position of E1 within E2?
* What is the linearized/single-dimension position of E1 within E2?
* How many E1's are there within E2?
* What is the first/last E1 within E2?

... and the above also have the variant of E1 being the current entity, so that the above becomes

* What is the current E1's position within E2?
* Is the current E1 the first/last of its kind within E2?

**Note:** In CUDA, an "index" refers to a 3-dimensionl structure, not to the linearization into a single number. We respect this convention and have functions returning "indices" and ones returning "id"'s.
