# data 目录

| 文件 | 说明 |
|---|---|
| `whale-persona-v6.jsonl` | 真实训练语料，5868 行。每行 `system`（人设卡）+ `conversations` |
| `demo-sft.jsonl` | 最小格式示例，三条虚构样本 |
| `dataset_info.json` | 注册片段，合并进 LLaMA-Factory 的 `data/dataset_info.json` |

## 字段说明

```json
{"system": "人设卡正文",
 "conversations": [
   {"from": "human", "value": "用户说的话"},
   {"from": "gpt",   "value": "她要怎么答"}
 ]}
```

`dataset_info.json` 里把 `prompt` 映射到 `human`、`response` 映射到 `gpt`，
`system` 字段 LLaMA-Factory 会自动读取（列名保持 `system`）。

## 用之前先自检

照 `../train/data-rules.md` 跑一遍。数据不达标，训多久都是白费。
