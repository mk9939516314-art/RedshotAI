# RedshotAI — Kaggle GPU inference

This repository contains a GitHub Actions workflow that submits a **private Kaggle notebook** and starts it on Kaggle GPU compute.

## Model and context target

- Model: `Qwen/Qwen2.5-7B-Instruct-1M`, GGUF Q4_K_M conversion from `lmstudio-community/Qwen2.5-7B-Instruct-1M-GGUF`.
- Requested context: 524,288 tokens (500K).
- The notebook uses 4-bit K/V cache in host RAM to reduce GPU memory pressure.
- **500K is an experimental target, not a guarantee.** The Kaggle GPU/RAM allocation, llama.cpp build, and model load must all succeed. If initialization fails, the notebook will stop rather than silently claim a smaller context.

Model file: https://huggingface.co/lmstudio-community/Qwen2.5-7B-Instruct-1M-GGUF

## One-time setup

In GitHub repository **Settings → Secrets and variables → Actions → New repository secret**, add:

- `KAGGLE_USERNAME`: your Kaggle username
- `KAGGLE_KEY`: your Kaggle API key

Never commit `kaggle.json` or paste the key into source code.

## Start

1. Keep this repository's Kaggle kernel private (the metadata sets `is_private: true`).
2. In GitHub, open **Actions → Deploy RedshotAI to Kaggle → Run workflow**.
3. Wait for the job to submit the notebook.
4. Open the Kaggle kernel: https://www.kaggle.com/code/mk9939516314-art/redshotai-kaggle-llm
5. Watch the notebook output. On successful startup it prints `RED_AI_BASE_URL` and a one-time `RED_AI_API_KEY`.
6. Save both privately. The API key is required as `Authorization: Bearer YOUR_KEY`.

## API

- Base URL: the temporary Cloudflare URL printed by the notebook
- Chat endpoint: `POST BASE_URL/v1/chat/completions`
- Models endpoint: `GET BASE_URL/v1/models`
- Health endpoint: `GET BASE_URL/health`

Example:

```bash
curl "$RED_AI_BASE_URL/v1/chat/completions" \
  -H "Authorization: Bearer $RED_AI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"redshotai-500k","messages":[{"role":"user","content":"Hello"}],"max_tokens":128}'
```

## Operational limits

- GitHub Actions only submits the notebook; the actual GPU workload runs on Kaggle.
- Kaggle GPU quotas, session limits, available RAM/VRAM, and internet availability apply.
- Cloudflare Quick Tunnel URLs are temporary and change when restarted.
- This is not 24/7 hosting. Stop the Kaggle notebook when finished.
- Do not expose the API key or share notebook output publicly.
