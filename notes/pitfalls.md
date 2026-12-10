# 踩坑清单（都是真实报错）

## 1 合并 16bit 报 offload 错误
```
ValueError: We need an offload_dir to dispatch this model according to `accelerate.dispatch_model`
```
原因：8GB 显存装不下 fp16 的 7B 再叠加 peft 分发。
解法：把**适配器目录**当成 model_name 加载，
`from_pretrained(model_name=<adapter_dir>, load_in_4bit=True)`，
再 `save_pretrained_merged(..., save_method="merged_16bit")`。

## 2 找错 GGUF
合并目录里同时有 f16 和 Q4_K_M 两个 gguf，`os.walk` 返回第一个，脚本拿 f16 去 create。
解法：显式按量化名优先匹配，不要靠遍历顺序。

## 3 Ollama 报 Modelfile 第 N 行指令非法
```
Error: (line 35): command must be one of "from", "license", "template", "system", ...
```
原因：模板里有旧的人设正文，被当成指令原样写进去了。
解法：**白名单**——只保留 ollama 认得的指令名，三引号块整体保留，
其余裸文本一律丢弃；**未闭合的三引号块直接报错**，不要"跳过继续"。

## 4 训练日志里 loss 很好看，效果却不好
`train_on_responses_only` 下，loss 只统计回复部分。
loss 掉到 1.0 以下还在掉，往往是在背原话，不是学会说话。

## 5 数据把自己"教歪"
样本里同一个场景来回重复，训出来只会复读。
反例越多越明显：三段公文喂进去，长出来还是三段公文。
