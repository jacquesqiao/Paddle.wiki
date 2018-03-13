https://github.com/PaddlePaddle/Paddle/issues/1189#issuecomment-273680299

这个FPE会随着batch size改变而改变的原因，是在这里 https://github.com/PaddlePaddle/Paddle/blob/develop/python/paddle/trainer_config_helpers/optimizers.py#L375

Paddle在实现SGD的时候，有一个和公式不同的地方。

通常，一般的公式里面解释SGD的时候，都会将这个mini-batch中所有样本产生的Gradient加起来，然后除以样本数，计算出每一个样本的平均梯度，然后再用这个平均的梯度去更新神经网络。

在Paddle里面，并没有计算每条样本的平均梯度，而是使用所有样本的整体梯度去更新网络。

这么做的原因是，

如果想要用平均梯度的话，调整learning rate其实也就可以了。
现在流行的大部分优化算法都是adaptive的，梯度的大小并不那么重要，而方向却很重要。例如adam，rmsprop
如果需要除以样本数的话，多机的情况下，样本数还需要同步一遍。写起来比较麻烦。同时，在每个pass(epoch)结束的那个mini-batch里，样本数也会有一个变化。
正因为这样，在Paddle里面增大batch_size，就会导致Gradient的尺度变得更大，Value减去Gradient的时候减的更狠，所以更容易出现FPE。