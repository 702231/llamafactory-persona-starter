# 实测通过的版本组合

```
Windows 11
Python 3.10
torch        2.14.1+cu126
CUDA         12.6
transformers 5.17.0
peft         0.22.0
unsloth      2026.11.10
ollama       0.40.18+
GPU          RTX 3050 Ti Laptop 8GB
```

注意：
- xformers 与 torch 2.14 不兼容时会自动退回 PyTorch attention，不影响训练，只是慢。
- LLaMA-Factory 与 unsloth 两套环境**不要混装**，依赖会打架。
- 装之前先看官方 README 的「软硬件依赖」表，版本对不上就起不来。
