Traffic Server Memory Management
Kick Off Meeting Notes

Summary:

*  jemalloc can provide performance boosts without recompiling.
*  jemalloc has powerful and useful diagnostics.
*  Long term goal is to remove global free lists and then proxy allocators.

Kit noted that Front Page uses plugins with lots of memory allocation and computation, looking for benefits from using jemalloc as without it they have been hitting bottlenecks. Using jemalloc 4.5 they got noticeable performance improvement with just library pre-loading. The additional diagnostics have also been helpful.

Oath Edge wants primarily code clean up with minimal performance costs. This is initially the global free lists but if possible the proxy allocators as well. Fei is currently working on doing production testing of this. He has had problems with stability of 5.0.1 and 4.4. Fei is also starting to look at tuning.

Chris has done some experimentation with dropping the global free lists and proxy allocators.

Phil noted the special needs for handling the IO buffers. These need to be marked to not be dumped in a core file. Phil said this can be problematic because memory, once marked DO_NOT_DUMP, remains so even across free / malloc recycling. This may mandate the use of arenas/pools to segregate dumpable and non-dumpable memory. Phil also noted that we may want to take care to be able to deal with NUMA related issues in memory handling. This lead to a long discussion about IO buffers and the thread migration there of.

There was a discussion about glibc, which seems to have much improved performance as of at least gcc 6. Fei's experiments indicate no loss of performance using glibc and no global free lists. It may be that glibc has incorporated some of the performance techniques of jemalloc.

The action items were

*  Create a jemalloc project page on ASF github.
*  Start working out an action plan of deliverables.
*  Decide if hwloc should be required (mostly positive).