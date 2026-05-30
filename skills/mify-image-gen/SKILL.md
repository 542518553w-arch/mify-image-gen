---
name: mify-image-gen
description: |
  Generate images using SiliconFlow API. Use when the user asks to create,
  generate, or draw images. Supports FLUX, Stable Diffusion, and other
  models via SiliconFlow's image generation API.
license: MIT
metadata:
  author: "542518553w-arch"
  version: '1.0.0'
---

# MIFY Image Generation

Generate images via SiliconFlow's API using the `SILICONFLOW_API_KEY` environment variable.

## Setup

Ensure `SILICONFLOW_API_KEY` is set in your environment with a valid SiliconFlow API key.

## API Reference

**Endpoint:** `POST https://api.siliconflow.cn/v1/images/generations`

**Authentication:** Bearer token via `SILICONFLOW_API_KEY`

### Supported Models

| Model | ID | Best For |
|-------|-----|----------|
| FLUX.1-schnell | `black-forest-labs/FLUX.1-schnell` | Fast generation, general purpose |
| FLUX.1-dev | `black-forest-labs/FLUX.1-dev` | Higher quality, slower |
| Stable Diffusion 3.5 Large | `stabilityai/stable-diffusion-3-5-large` | Photorealistic, detailed |
| Stable Diffusion 3 Medium | `stabilityai/stable-diffusion-3-5-medium` | Balance of speed and quality |
| Kolors | `Kwai-Kolors/Kolors-1.5` | Chinese prompt understanding |

### Request Body

```json
{
  "model": "black-forest-labs/FLUX.1-schnell",
  "prompt": "A beautiful sunset over mountains, digital art",
  "n": 1,
  "size": "1024x1024",
  "seed": 42,
  "negative_prompt": "blurry, low quality",
  "num_inference_steps": 20
}
```

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `model` | string | Yes | - | Model ID from table above |
| `prompt` | string | Yes | - | Text description of the image |
| `n` | integer | No | 1 | Number of images (max 4) |
| `size` | string | No | `1024x1024` | Options: `256x256`, `512x512`, `1024x1024`, `1024x2048` |
| `seed` | integer | No | random | Seed for reproducible results |
| `negative_prompt` | string | No | - | What to avoid in the image |
| `num_inference_steps` | integer | No | 20 | More steps = higher quality (max 50) |

## Usage from Claude Code

When the user asks to generate an image, use curl to call the API:

```bash
curl -s -X POST "https://api.siliconflow.cn/v1/images/generations" \
  -H "Authorization: Bearer $SILICONFLOW_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "black-forest-labs/FLUX.1-schnell",
    "prompt": "<user prompt>",
    "n": 1,
    "size": "1024x1024"
  }'
```

The API returns image URLs in the response. Download and display them.

## Examples

### Basic image generation
- "Generate a cute cat" → Use FLUX.1-schnell with the user's prompt
- "Create a photorealistic portrait" → Use Stable Diffusion 3.5 Large for better quality
- "画一只可爱的熊猫" → Use Kolors model for Chinese prompts

### Advanced usage
- Allow the user to specify model, size, and style
- Default to FLUX.1-schnell for speed unless quality is requested
- Save images to a local directory when appropriate
