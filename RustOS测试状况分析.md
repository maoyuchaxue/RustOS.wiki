对os运行过程中添加测例并不是一个简单的工作，我观察了ucore plus现有的运行时测例，列举如下：

+ `check_alloc_page`，检验物理帧分配算法是否正常工作。这在bit-allocator中已写有测例，而用于堆分配的`linked_list_allocator`则是外来库；
+ `check_pgdir`, `check_boot_pgdir`，用于检测分页是否正常工作。位于ucore_memory的上层管理部分有使用mock page table运行的测例，而页表的底层又是分别由x86/riscv这两个外部库写成的，已经测试比较良好；
+ `check_pgfault`，用于检测分页异常是否正常工作，这如上所述；
+ `check_vma_struct`，用于检测`mm_struct`是否正常工作，这对应RustOS的MemorySet，也在memory库里，确实并没有对这部分进行测试，但原来ucore in C使用的是手写的链表管理，RustOS用的是系统库，代码复杂性已经几乎没有；
+ `check_swap`，`check_mm_swap`，`check_mm_shm_swap`，用于测试换出是否正常工作，这也在memory中，且swap本身就还在开发中。

综上，没有想到很好的切入点。RustOS功能切分的确做的非常科学，很多测试不需要运行时就可以完成。