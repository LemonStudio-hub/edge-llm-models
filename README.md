# edge-llm-models

Model weight files for the [edge-llm](https://github.com/LemonStudio-hub/edge-llm) project releases.

## Available Models

| Model | Quantization | Parts | Status |
|-------|-------------|-------|--------|
| Qwen2-0.5B-Instruct | Q8_0 | 4 | Available |

## Usage

Download all split parts and merge them using `llama-gguf-split`:

```bash
llama-gguf-split --merge qwen2-0_5b-instruct-q8_0-split-00001-of-00004.gguf qwen2-0_5b-instruct-q8_0.gguf
```
