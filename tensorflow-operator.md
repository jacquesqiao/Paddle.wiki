### kernel compute

- 真正运行kernel的地方是[device](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/common_runtime/device.h.html#80),

- 目前看起来只有一个地方实现了这个Compute的计算 [threadpool_device](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/common_runtime/threadpool_device.h.html#32)

- 驱动device执行Compute的函数是 [executor::process](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/common_runtime/executor.cc.html#_ZN10tensorflow12_GLOBAL__N_113ExecutorState7ProcessENS1_10TaggedNodeEx)

- 在executor中[构建需要的OpKernelContext和Opkernel](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/common_runtime/executor.cc.html#_ZN10tensorflow12_GLOBAL__N_113ExecutorState7ProcessENS1_10TaggedNodeEx), executor 调用[compute](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/common_runtime/executor.cc.html#1208)

### shape infer

[InferenceContext](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/shape_inference.h.html#tensorflow::shape_inference::InferenceContext)