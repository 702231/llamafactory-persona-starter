# LLaMA-Factory 人设微调起步包

一套可照抄的最小配置：从 **数据格式** 到 **LoRA 参数** 到 **导入 Ollama**，
外加我踩过的坑。适合第一次做「让模型用某个人设说话」的人。

> 这个仓库包含**方法与模板**，以及我实际用的 **5868 条训练语料**（`data/whale-persona-v6.jsonl`）。
> 没有模型权重。语料是公开的，你可以直接照着训，也可以只拿它当格式参考。

## 里面有什么

```
data/whale-persona-v6.jsonl  真实训练语料 5868 条（含人设卡 system 字段）
data/demo-sft.jsonl        最小格式示例（三条虚构样本，照着改）
data/dataset_info.json     把它合并进 LLaMA-Factory 的 data/dataset_info.json
train/lora-params.md       真实跑通的一套 LoRA 参数（含每个参数为什么这么填）
train/data-rules.md        数据自检规则：前缀、自称、称呼、长句、反模板
deploy/Modelfile.template  导入 Ollama 的模板（SYSTEM 用占位符）
deploy/ollama.md           导入步骤与验证方法
notes/pitfalls.md          踩坑清单（含真实报错原文）
notes/versions.md          实测通过的版本组合
```

## 语料长什么样

`data/whale-persona-v6.jsonl` 每行一条，字段是 `system` + `conversations`：

```json
{"system": "你是「云小鲸」……（完整人设卡）",
 "conversations": [{"from": "human", "value": "……"},
                   {"from": "gpt",   "value": "……"}]}
```

- 5868 行 / 6176 条回复。
- `system` 字段里是完整人设卡，训的时候每一行都会带上。
- 六个维度都有覆盖：身份 758、边界 284、语气 5407、连续性 475、能力 418、反模板 2089。
- 已做过的自检见 `train/data-rules.md`；语料里没有真实姓名、手机号、证件号。

**注意**：这份语料是「云小鲸」这个人设的。你要是做别的角色，
格式照抄、内容必须全部换掉——喂进去什么，长出来就是什么。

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

代码、模板与文档：MIT。

`data/whale-persona-v6.jsonl` 是我自己写的语料，公开出来供学习参考；
如果你要拿去做二次创作，请署个来源，别把它当成你自己的原创数据集。
