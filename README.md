# Qwen-VL Toolkit

Inference and training utilities for Qwen-VL vision-language models.

## Setup

Requires Python 3.10+ and [uv](https://github.com/astral-sh/uv).

```bash
# Install base dependencies
uv sync

# Install with training extras
uv sync --extra train

# Install with dev tools
uv sync --extra dev
```

## Structure

- `src/qwen_vl/inference/` – Inference scripts and utilities
- `src/qwen_vl/training/` – Training scripts and configs
- `src/qwen_vl/utils/` – Shared utilities
