Roadmap:

1. Planning to improve pthread use in parallel_search.c.

  Will need to read POSIX documentation before I can do this.

2. Want to create a mk2 which runs with shared memory. [Done, but technically I already did use shared memory]

  The shared memory in this case would be the answer and it would theoretically enable faster runtimes.

  The reason I believe a shared answer would be faster is the fact that I would not need to search through the contained answers at the end. 
  Additionally, I would not need to allocate the 3D array for answers; of course, allocation only takes about 10'ish seconds (10000x10000 grid) but 
  removing it would mean roughly 1/6 the current RAM usage.

  Thoughts after implementation: It is faster as desired, but more importantly it is much more stable. I also do use a bit less RAM now.

3. Parallelization with Python through the use of ctypes.

  I would like to compare the runtimes of the Python parallelized version and my version.

4. Add support for rectangular grids and automatically get the dimensions of a grid.

  This is just quality of life stuff.

  Support for rectangular grids will probably be in a separate file since I would need to pass around more information which would be slower. Of course, 
  I could do an array of two ints which would probably avoid this problem but it would probably be marginally slower so I will probably segregate the 
  two.

  And, of course, automatic sizing means it will be easier to call the function and, more practically, it would not be necessary to know the dimensions 
  of the grid.