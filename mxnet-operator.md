### 如何构建运行时参数，包括context，opkernel等。

https://github.com/dmlc/mxnet/blob/master/src/c_api/c_api_ndarray.cc#L366

### [op_executor](https://github.com/dmlc/mxnet/blob/master/src/executor/exec_pass.h#L27)
真正执行Op的上下文。

### [AttachOpExecs](https://github.com/dmlc/mxnet/blob/master/src/executor/exec_pass.h#L74)
将kernel attach到graph上以便可以运行。实现在[这里](https://github.com/dmlc/mxnet/blob/master/src/executor/attach_op_execs_pass.cc#L182)

### 运行时寻找kernel
https://github.com/dmlc/mxnet/blob/master/src/executor/attach_op_execs_pass.cc#L163

### mxnet operator 注册机制详解
https://github.com/dmlc/mxnet/issues/3248