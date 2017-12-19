深度学习框架中，反向传播需要接受一个target作为起点，这个target是正向计算的结果，但是反向传播需要计算梯度，梯度也需要一个起点值，一般把这个值设置成  **1**.

### 原因理解:
初略理解，总要有一个起点值，是多少没关系，但是需要一个相对确定的值，大家都遵循，因为这会影响后面学习率的设置，因为权重跟新使用学习率乘以梯度之后更新的，梯度的scale会影响权重更新的过程。为了大家保持一致，就约定成从1开始了(这个原因是我自己理解的，不确定，需要找到权威资料)。

### 为什么Fluid的和V2做比较的时候，在cost后边需要加上scale(scale=batch_size)才能和V2保持一致？

原来版本的Paddle中，cost层给batch中的每个数据点的梯度起点设置成1，
```cpp
/* calculate the error of outputV according to label */
void CpuMatrix::oneHotCrossEntropyBp(Matrix& output, IVector& label) {
  CHECK(dynamic_cast<CpuMatrix*>(&output));
  CHECK(dynamic_cast<CpuIVector*>(&label));
  size_t numSamples = getHeight();
  size_t dim = getWidth();
  CHECK_EQ(output.getWidth(), dim);
  real* out = output.getData();
  real* grad = getData();
  int* lbl = label.getData();
  for (size_t i = 0; i < numSamples; ++i, out += dim, grad += dim) {
    grad[lbl[i]] -= 1 / out[lbl[i]];
  }
}
```
这一行
```cpp
grad[lbl[i]] -= 1/out[lbl[i]];
```
中的`1`就是OG，这是对每个数据点设置的。

而在Fluid中，cost后面会接一个mean计算target
```python
cost = cross_entropy(input=predict, label=label)
avg_cost = layers.mean(input=cost)
optimizer.minimize(avg_cost)
```
这里会把avg_cost作为target，avg_cost的OG设置成1，这样avg_cost的每个数据点上的IG=1/batch_size，就和之前的相差了batch_size倍。

这样后面更新梯度的时候:

$$param\_out = param - learning\_rate * grad$

grad相比之前扩大了batch_size倍。

### 解决方法
初步想，有两种解决方法：
  - 调整学习率
learning_rate_fluid = learning_rate_v2 * batch_size
这种方法，对于简单的无状态SGD是没有问题的，但是对于有状态的优化算发，比如adam之类的，可能有影响(TODO: 待分析)

  - 在mean后面再接一层scale, 将cost扩大batch_size倍：
```python
cost = cross_entropy(input=predict, label=label)
avg_cost = layers.mean(input=cost)
scale_cost = layers.scale(input=avg_cost, scale=batch_size)
optimizer.minimize(scale_cost)
```
这种方法和V2完全一致，没有副作用和隐患。