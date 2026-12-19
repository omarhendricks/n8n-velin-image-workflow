# n8n-velin-image-workflow

Importable n8n workflow for flat-rate ($0.010–$0.037) AI image generation using Nano Banana 3, GPT Image 2.6, and Midjourney v9 via the [VELIN (velin.72agi.com)](https://velin.72agi.com) REST API. Pay-per-use, and failed generations cost $0.

- **Guide:** https://velin.72agi.com/n8n-image-api.html
- **Get an API key:** https://velin.72agi.com
- **Workflow file:** [`n8n-velin-image-workflow.json`](./n8n-velin-image-workflow.json)

## Import into n8n

1. Download `n8n-velin-image-workflow.json` from this repo (or copy its contents).
2. In n8n, open **Workflows → Import from File** (or paste the JSON into the canvas).
3. In the **Generate image (VELIN)** node, replace `YOUR_VELIN_API_KEY` in the `Authorization` header with your key (also in the **Poll task** node).
4. Edit `model` / `prompt` / `size` in the JSON body and click **Execute workflow**.

The workflow calls `POST https://72agi.com/v1/images/generations`. Sync models return `data[0].url` directly; async models return a `task_id`, which the workflow polls via `GET https://72agi.com/v1/tasks/{task_id}` until the image is ready.

## Models

`nano-banana-3`, `nano-banana-pro`, `gpt-image-2.6-flare`, `midjourney-v9`, `seedream-5.0`, `flux-2-pro` and 48 more — flat $0.010–$0.037 per image depending on model. See https://velin.72agi.com/n8n-image-api.html for the full list.

## License

MIT
