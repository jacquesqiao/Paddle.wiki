## 初步进展

使用google-perftools观察内存分配，发现泄露的地方是google protobuf，来源于ProgramDesc

![image](https://user-images.githubusercontent.com/3048612/40887116-206b447c-6776-11e8-87ed-12fd74212a54.png)

![image](https://user-images.githubusercontent.com/3048612/40887107-fb2b4fa4-6775-11e8-9f15-c4e52e5f6ec3.png)


## 奇怪的现象
同样的代码(https://github.com/PaddlePaddle/Paddle/blob/develop/python/paddle/fluid/tests/book/test_word2vec.py)  用本地模式运行就没有泄露的问题，经过dist transpiler处理之后运行内存就会持续泄露。

## 初步解决方案
trainer run的时候，设置 `trainer.run(program_cache=True)` 可以避免protobuf的内存泄露。本质原因依然在寻找中。
