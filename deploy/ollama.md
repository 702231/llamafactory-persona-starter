# 导入 Ollama 并验证

## 1 先有 GGUF
LoRA 适配器要合并成 16bit，再量化成 GGUF（Q4_K_M 是通用选择）。
7B 的 Q4_K_M 大约 4.4 GB。

## 2 生成 Modelfile
复制 `Modelfile.template`，只替换 `FROM` 的绝对路径和 `SYSTEM` 正文。
**SYSTEM 块要有开头和结尾两个 `"""`**，正文里不要出现单独的三引号。

## 3 create
```
ollama create my-persona -f Modelfile.generated
```
成功时最后会打印 `success`。

## 4 验证（别信 create 成功就算完）
```
curl http://127.0.0.1:11434/api/tags        # 模型在列表里
curl http://127.0.0.1:11434/api/generate -d '{"model":"my-persona","prompt":"你好","stream":false}'
```
回复必须带着人设的语气。如果回的是"您好，有什么可以帮您"，
说明人设没生效——最常见原因是**客户端塞了自己的 system 提示词**，
把 Modelfile 里的 SYSTEM 顶掉了。把客户端默认提示词清空即可。

## 5 接桌面客户端时容易忽略的一条
很多客户端（Chatbox 等）默认带一句 `You are a helpful assistant.`。
实测：同一句话，带这句就变成通用助手腔，不带才是人设腔。
