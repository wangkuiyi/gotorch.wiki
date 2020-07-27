Forward 计算完成后，会产生一系列的 Backward Function。每个 Backward Function 包含一个反向计算函数。这些 Backward Function 组成了一张 Graph。

Backward Function 函数签名在 [derivatives.yaml](https://github.com/pytorch/pytorch/blob/master/tools/autograd/derivatives.yaml) 中定义，Backward Function Class 定义由 [gen_autograd_functions.py](https://github.com/pytorch/pytorch/blob/master/tools/autograd/gen_autograd_functions.py) 编译产生。

Backward Function Class继承自 [Node](https://github.com/pytorch/pytorch/blob/master/torch/csrc/autograd/function.h#L88)，有一个方法 
 [release_variables](https://github.com/pytorch/pytorch/blob/master/torch/csrc/autograd/function.h#L308) 用来释放资源。

Engine 中有一个线程池来执行 Graph 中的若干 Backward Function，在 [evaluate_function](https://github.com/pytorch/pytorch/blob/master/torch/csrc/autograd/engine.cpp#L727) 方法中调用每个 Backward Function 的 release_variables 方法。

release_variables 会释放计算的中间结果，也就是 Variable。 一个 Variable 中包含一个 `at::Tensor`， `at::Tensor` 中包含一个 intrusive_ptr（性能更好的 shared_ptr） 的 TensorImpl。

release_variables 方法内部会调用 [reset_data](https://github.com/pytorch/pytorch/blob/master/torch/csrc/autograd/saved_variable.h#L32) 方法，reset_data 最终调用 intrusive_ptr 的 [_reset](https://github.com/pytorch/pytorch/blob/master/c10/util/intrusive_ptr.h#L194) 方法，会使引用计数减一。
