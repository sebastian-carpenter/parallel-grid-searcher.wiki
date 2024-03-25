Roadmap:

1. Planning to improve pthread use in legacy_rev_row.c.

  Will need to read POSIX documentation before I can do this.

2. Want to create a mk2 which runs with shared memory. [Done, but technically I already did use shared memory]

  The shared memory in this case would be the answer and it would theoretically enable faster runtimes.

  The reason I believe a shared answer would be faster is the fact that I would not need to search through the contained answers at the end. 
  Additionally, I would not need to allocate the 3D array for answers; of course, allocation only takes about 10'ish seconds (10000x10000 grid) but 
  removing it would mean roughly 1/6 the current RAM usage.

  Thoughts after implementation: It is faster as desired, but more importantly it is much more stable. I also do use a bit less RAM now.

3. Parallelization with Python through the use of ctypes.

  I would like to compare the runtimes of the Python parallelized version and my version.