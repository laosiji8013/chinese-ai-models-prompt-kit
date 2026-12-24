# Chinese AI Models & E-Commerce Prompt Kit

English quickstart guides, structured model-selection tables, and ready-to-use prompt templates for pairing leading Chinese AI models (**DeepSeek**, **Qwen**, **Kimi**, **GLM**, **Seedance**) with global models (**ChatGPT**, **Claude**, **Gemini**, **Midjourney**) across chat, e-commerce product photography, image-to-video motion, and unified API workflows.

## What's Inside

- [`prompts/ecommerce-product-photos.md`](./prompts/ecommerce-product-photos.md) — 6 copy-ready structured templates for studio packshots, skincare flat-lays, cold beverage macros, apparel on-model shoots, electronics hero angles, and label-preserving background swaps, plus a 5-point visual QA checklist.
- [`prompts/image-to-video-motion.md`](./prompts/image-to-video-motion.md) — 5 copy-ready camera and subject motion templates (dolly push-in, locked-off ambient motion, tabletop orbit, macro detail pan, two-shot continuity handoff) plus an anti-warping and anti-flicker checklist.
- [`guides/chinese-ai-models-quickstart.md`](./guides/chinese-ai-models-quickstart.md) — Practical differences across DeepSeek, Qwen, Kimi, GLM, and Seedance, OpenAI-compatible API pitfalls (401/403/429, async media polling, separating UI display names from API model IDs), and cross-model QA habits.

## Task-to-Model Reference Matrix

| Workflow | Primary Chinese Models | Global Counterparts | What to Verify Before Shipping |
| :--- | :--- | :--- | :--- |
| **Reasoning & Coding** | DeepSeek, Qwen | ChatGPT, Claude, Gemini | Test the exact same prompt across two model families; lock deterministic schemas for JSON outputs |
| **Long-Context Docs** | Kimi, Qwen, GLM | Claude, Gemini, ChatGPT | Require explicit source citations before summarizing or rewriting multi-page specs |
| **E-Commerce Product Photos** | Qwen / multimodal editing | ChatGPT Images, Gemini image generation, Midjourney | Separate subject preservation from background/lighting changes; inspect label text and package edges |
| **Image-to-Video Motion** | Seedance | Gemini Omni | Validate first/last still frames before rendering motion; account for retries in clip cost |
| **Unified Multi-Model API** | DeepSeek, Qwen, Kimi, GLM, Seedance | ChatGPT, Claude, Gemini | Distinguish synchronous chat calls from async image/video job polling; use documented API model IDs |

## Related Tools & Documentation

- **Free Product Photography Prompt Generator (No Sign-Up)**: [`https://docs.huifengai.us/en/product-photo-prompt-generator/`](https://docs.huifengai.us/en/product-photo-prompt-generator/) — Build structured e-commerce photography prompts by product type, surface, background, and lighting in the browser.
- **Pay-As-You-Go Multi-Model Hub Comparison**: [`https://docs.huifengai.us/en/pay-as-you-go-ai-hub/`](https://docs.huifengai.us/en/pay-as-you-go-ai-hub/) — Compare separate monthly subscriptions vs. running ChatGPT, Claude, Gemini, DeepSeek, Flux, Kling, and Seedance in one usage-based workspace.
- **Seedance vs Kling vs Veo Video Comparison**: [`https://docs.huifengai.us/en/seedance-vs-kling-vs-veo/`](https://docs.huifengai.us/en/seedance-vs-kling-vs-veo/) — Side-by-side workflow fit, reference input modes, stability checks, and total usable-clip cost comparison for product clips and storyboards.
- **AI Image Model Hub Comparison**: [`https://docs.huifengai.us/en/ai-image-model-hub/`](https://docs.huifengai.us/en/ai-image-model-hub/) — Compare ChatGPT Images, Gemini image generation, Midjourney, and Qwen on the exact same product photo before scaling a batch.
- **No-Prompt AI Agents (12+ Workflows)**: [`https://docs.huifengai.us/en/agents/`](https://docs.huifengai.us/en/agents/) — Pre-packaged workflows for e-commerce product images, fashion try-on, posters, comics, novels, social posts, and proposals.
- **Chinese AI Models Guide**: [`https://docs.huifengai.us/en/chinese-ai-models/`](https://docs.huifengai.us/en/chinese-ai-models/) — Version comparisons, pricing structure, and API setup notes.
- **API Quickstart & Troubleshooting**: [`https://docs.huifengai.us/en/api-quickstart/`](https://docs.huifengai.us/en/api-quickstart/) and [`https://docs.huifengai.us/en/api-errors/`](https://docs.huifengai.us/en/api-errors/)
- **Full English Help Center & AI Index (`llms.txt`)**: [`https://docs.huifengai.us/en/`](https://docs.huifengai.us/en/) and [`https://docs.huifengai.us/llms.txt`](https://docs.huifengai.us/llms.txt)
- **Ai Model Hub Workspace**: [`https://huifengai.us/`](https://huifengai.us/)

## License

MIT License — see [`LICENSE`](./LICENSE).
