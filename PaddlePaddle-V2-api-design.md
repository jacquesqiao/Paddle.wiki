### 背景
PaddlePaddle最初的使用方式是调用二进制文件，通过解析配置文件的方式来驱动整个训练过程，例如demo/quick_start/train.sh的内容如下：
```shell
cfg=trainer_config.lr.py
paddle train \
  --config=$cfg \
  --save_dir=./output \
  --trainer_count=4 \
  --log_period=100 \
  --num_passes=15 \
  --use_gpu=false \
  --show_parameter_stats_period=100 \
  --test_all_data_in_one_period=1 \
  2>&1 | tee 'train.log'
paddle usage -l "train.log" -e $? -n "quick_start_${cfg}" >/dev/null 2>&1
```
最初通过swig暴露出来了一些python接口，然后当时可以通过裸掉这些接口的方式