# LLaMA-Factory 人设微调起步包

一套可照抄的最小配置：从 **数据格式** 到 **LoRA 参数** 到 **导入 Ollama**，
外加我踩过的坑。适合第一次做「让模型用某个人设说话」的人。

> 这个仓库**只有方法与模板**。没有模型权重，没有真实对话数据，没有现成人设卡。
> 想要效果，得自己写数据。

## 里面有什么

```
data/demo-sft.jsonl        数据格式示例（三条虚构样本，照着改）
data/dataset_info.json     把它合并进 LLaMA-Factory 的 data/dataset_info.json
train/lora-params.md       真实跑通的一套 LoRA 参数（含每个参数为什么这么填）
train/data-rules.md        数据自检规则：前缀、自称、称呼、长句、反模板
deploy/Modelfile.template  导入 Ollama 的模板（SYSTEM 用占位符）
deploy/ollama.md           导入步骤与验证方法
notes/pitfalls.md          踩坑清单（含真实报错原文）
notes/versions.md          实测通过的版本组合
```

## 三步走

1. **写数据**：按 `data/demo-sft.jsonl` 的格式，攒 100~500 条「你问 / 她要怎么答」。
   先跑 `train/data-rules.md` 里的自检，不达标别急着训。
2. **训练**：参数抄 `train/lora-params.md`，8GB 显存跑 7B 的 4bit 足够。
3. **导入**：按 `deploy/ollama.md`，用真实 GGUF 路径生成 Modelfile，`ollama create`。

## 三条硬经验

- **LoRA 不能跨底座**：给 Qwen2.5-7B 训的适配器，换别的底座直接失效。
- **微调管风格，不管知识**：想让它记住事实，去接记忆和检索，别指望微调。
- **它不会就是不会**：我喂过高数题，训完它依然编答案，只是编得更像她了。
  微调没有变出能力，只变了语气。

## 许可

模板与文档：MIT。你自己写的数据和训出来的权重，归你自己处理。
