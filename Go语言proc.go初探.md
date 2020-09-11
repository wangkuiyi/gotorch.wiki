为了搞清楚https://github.com/wangkuiyi/gotorch/issues/273 中为何Cgo会导致很多额外线程产生，阅读了部分Go的proc.go源码，记录在此，目前的内容有部分推测，不够准确，后续随着阅读的深入，逐步更新。阅读本文前建议先阅读https://github.com/wangkuiyi/gotorch/issues/273 和 `runtime.LockOSThread`的文档https://golang.org/pkg/runtime/#LockOSThread

## Main Goroutine

每个Go程序都是通过main package中的main函数开始执行(暂不考虑init)，这个main函数运行在main goroutine中。main goroutine在proc.go中定义为https://golang.org/src/runtime/proc.go?h=func%20main#L113

在https://golang.org/src/runtime/proc.go?h=func%20main#L102 中给了个函数`main_main`的声明，该声明通过Go的linker链接到main.main，也就是每个Go程序所需提供的main package中的main函数。

在https://golang.org/src/runtime/proc.go?#L203 行，runtime的main函数调用了main_main函数。在https://golang.org/src/runtime/asm_386.s?h=runtime%C2%B7mainPC#L242 的TEXT区可以看到将runtime的main函数的PC入栈，接下来在https://golang.org/src/runtime/asm_386.s?h=runtime.newproc#L244 行，调用了`runtime.newproc`函数，`runtime.newproc`函数根据传入的函数指针(PC)启动一个goroutine，这样main goroutine就启动了。

程序一般是从TEXT区开始执行，通过这个汇编程序，自然就进入了用户定义的Go程序的main函数。Go runtime为每种CPU架构提供了各自的的汇编程序。

### Main Goroutine和Cgo

在`runtime.main`函数的https://golang.org/src/runtime/proc.go?h=iscgo#L170 行，如果程序链接了Cgo（`iscgo`在proc.go这里只是声明，定义在https://golang.org/src/runtime/cgo/iscgo.go?h=iscgo 中，链接cgo时`iscgo`为true），则启动一个模版线程，这是为了保障这个模版线程不受外部代码污染，可以以此`clone`出别的线程。

## Cgocall

Go通过`runtime.cgocall`来实际发起对`C.foo`的调用，具体流程在https://golang.org/src/runtime/cgocall.go 的package注释中写得非常清楚，在此不做赘述。在`cgocall`的https://golang.org/src/runtime/cgocall.go?h=entersyscall#L119 行，注释里写到，`cgocall`对`entersyscall`的调用会通知调度器创建另一个线程来执行别的goroutine们，`entersyscall`在proc.go中定义不过我翻了一下午，暂时还没看懂`entersyscall`是如何影响调度器决策的。这个注释和https://www.ardanlabs.com/blog/2018/08/scheduling-in-go-part2.html 中图6和图7的描述是一致的。

从这段注释及文章中的原理介绍来看，Go对Cgo和系统调用一视同仁(都调用了`entersyscall`)，因此都可能会让runtime创建新线程。

## `func sysmon`

在`runtime.main`的https://golang.org/src/runtime/proc.go?h=sysmon#L133 行，有这么一句：
```go
systemstack(func() {
	newm(sysmon, nil, -1)
})
```

`func systemstack`在系统栈上执行传入的函数，`func systemstack`和上面的`func main_main`一样，都只是提供了个声明，由linker来定位到实际的实现，盖因不同平台下系统栈的细节大不相同也。`func systemstack`的声明见https://golang.org/src/runtime/stubs.go?h=systemstack#L36 

`func newm`定义在proc.go的https://golang.org/src/runtime/proc.go?h=func%20newm#L1773 行，创建一个新线程执行传入的函数。`func sysmon`定义在https://golang.org/src/runtime/proc.go?h=func%20sysmon#L4615 行，是后台常驻线程，这个线程中调用force GC(https://golang.org/src/runtime/proc.go?h=forcegc#L4723)，调用方法是将`forcegc.g`这个goroutine插入到全局调度队列中（调用`injectglist`，`injectglist`有几率调用`startm`，`startm`的解释见下文）。此外，`sysmon`函数在监控过程中如果发现某些监控任务执行时间过长，会认为没有足够的资源，从而在https://golang.org/src/runtime/proc.go?h=startm#L4701行调用`startm`来调度，如果`startm`也找不到资源，就会在https://golang.org/src/runtime/proc.go?h=newm#L1944 行调用`newm`创建新的线程。

## `func schedule`

`schedule`函数定义在https://golang.org/src/runtime/proc.go?h=schedule#L2593 行，该函数尝试寻找一个可执行的goroutine并立即执行，不会返回。这和操作系统中调度函数的写法类似：由各内核代码自行调用。

`schedule`函数会调用https://golang.org/src/runtime/proc.go?h=findrunnable#L2173 行的`findrunnable`函数来寻找一个可执行的goroutine，`findrunnable`会多次调用`injectglist`，还记得吗？上文中`sysmon`调用force GC也是通过调用`injectglist`，后者会调用`startm`。

`injectglist`的定义在https://golang.org/src/runtime/proc.go?h=injectglist#L2528 行，调用`startm`的代码在https://golang.org/src/runtime/proc.go?h=startm#L2563 行。上面提过，`startm`可能会创建新的线程。

## 没有调用`runtime.LockOSThread`时，gotorch为什么占用那么多内存？

可以想到，如果我们在gotorch中没有调用`runtime.LockOSThread`，频繁调用耗时相对较长的卷积、BatchNorm等Cgo函数，一定会导致`startm`被频繁调用，从而产生一些新线程，而libtorch中使用了很多TLS，当main goroutine在Go runtime管理下的线程中反复横跳时，必然会导致每个线程中都有一份TLS。`ResNet50`的C++版中footprint是4G，即使Cgo导致Go runtime只是多创建了两个线程，也会让这个footprint增加到原来的3倍，因此在一般的macbook上是跑不起来的。如果只是`ResNet18`或更小的网络，在macbook上应该还是可以运行的。

## 没有调用`runtime.LockOSThread`时，gotorch为什么创建那么多线程？

没有锁定线程时，Cgo会导致Go runtime创建非常多的线程吗？我觉得不会的，我们的设计中没有大量使用goroutine，只有imageloader、finalizer和main这几个goroutine，只有main中有大量的Cgo调用，最终可能多创建2~3个线程就足以调度这些goroutine。

gotorch创建过多线程最可能的原因仍然在TLS上，从libtorch的代码来看，在https://github.com/pytorch/pytorch/blob/ccea3726da3aca338eb7753e84ba370a13148855/aten/src/ATen/ParallelNativeTBB.cpp#L24 行创建了一个tbb::task_scheduler_init类型的`static thread_local`对象，该对象负责初始化TBB，默认参数则是系统核数（见https://github.com/pytorch/pytorch/blob/468a9d448e5922779ee3d57942c6eecbb7a5465c/c10/core/thread_pool.h#L36 ，考虑到超线程，可能会是系统核数的一半）。

如此一来，Go runtime的每个和Cgo相关的新线程都会初始化这个`tbb::task_scheduler_init`对象，从而创建出更多的线程。以核数为6来计算，Go如果共创建了3个线程，则C++部分将会创建18个线程，如果把OMP考虑进去，这个数量就难以估计了。

当然，Go的main goroutine不能在C++创建的线程中调度，因此TLS膨胀的部分只和Go创建的线程相关，但必然会成倍增长。