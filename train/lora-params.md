# 实测跑通的 LoRA 参数

底座：Qwen2.5-7B-Instruct（4bit 加载）。硬件：RTX 3050 Ti Laptop 8GB / 32GB 内存。

| 参数 | 值 | 为什么 |
|---|---|---|
| LoRA r | 32 | 人设是风格迁移，r 太小气口学不像，太大会过拟合原话 |
| lora_alpha | 64 | 惯例取 2r；alpha 大会让适配器权重更"响" |
| target_modules | q,k,v,o,gate,up,down | 全线性层都挂，只挂 q/v 往往只学到一半语气 |
| learning_rate | 5e-5 | LoRA 常用区间 1e-5~1e-4，取中间偏上 |
| num_train_epochs | 3 | 小数据集 3 轮；loss 掉到 1.0 以下还在掉就要看是不是背原话了 |
| max_seq_length / cutoff_len | 768 | 人设对话多数不长；8GB 显存下 768 是能跑通又能容纳长句的值 |
| per_device_train_batch_size | 1 + 梯度累积 | 显存硬约束 |
| lr_scheduler | cosine | 末尾收得平，比 linear 稳 |
| neftune_noise_alpha | 5 | 小数据集上抑制过拟合，几乎不改训练速度 |
| load_in_4bit | true | 8GB 显存必须 |

实测：5868 行数据 / 6176 条回复，1932 步，8 小时 4 分，末段 loss 0.977，eval_loss 1.131。

**注意**：loss 低不等于效果好。判断标准见 `data-rules.md` 和行为测试，不是看曲线。
