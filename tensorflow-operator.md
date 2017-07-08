真正运行kernel的地方是[device](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/common_runtime/device.h.html#80)
目前看起来只有一个地方实现了这个Compute的计算：http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/common_runtime/threadpool_device.h.html#32
