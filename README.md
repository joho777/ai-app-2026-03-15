# Can My Device Run AI?

An interactive hardware compatibility checker for local AI models. Enter your device specs and instantly see which popular LLMs you can run — with estimated performance for each configuration.

![Screenshot](screenshot.png)

## What It Does

- **Hardware Input**: Set your RAM, GPU VRAM, GPU type, and CPU class via sliders and dropdowns
- **20 Popular Models**: Checks compatibility for Llama 3, Mistral, Phi, Gemma, Qwen, DeepSeek, and more
- **4 Quantization Levels**: Compare Q4, Q5, Q8, and FP16 for every model
- **Performance Estimates**: See estimated tokens/sec based on your specific hardware combination
- **Smart Presets**: One-click presets for common setups (Budget Laptop, Gaming PC, MacBook Pro, Workstation)
- **Visual Compatibility Matrix**: Color-coded cards show what runs, what's marginal, and what won't fit
- **Personalized Recommendations**: Get hardware upgrade suggestions based on your current specs

## AI Trend Inspiration

Inspired by **"Can I run AI locally?"** — a viral Hacker News post (1,406 points) about whether people's hardware can handle running AI models locally. Source: [canirun.ai](https://www.canirun.ai/)

## How to Use

1. Open `index.html` in any modern browser
2. Adjust the hardware sliders and dropdowns to match your device
3. Or click a preset button for common configurations
4. Browse the compatibility matrix to see which models you can run
5. Click quantization buttons (Q4/Q5/Q8/FP16) on each card to compare
6. Check the recommendations section for personalized advice

No build step, no dependencies, no server required — just open the file.

## Technical Details

- Single self-contained HTML file with embedded CSS and JavaScript
- Dark theme with glass-morphism design
- Fully responsive (mobile + desktop)
- Zero external dependencies
- Model requirements based on real-world Ollama/llama.cpp benchmarks
- Performance estimates account for GPU type, quantization, CPU class, and memory offloading

## Models Included

| Tier | Models |
|------|--------|
| Tiny (1B) | Llama 3.2 1B |
| Small (2-4B) | Llama 3.2 3B, Phi-3 Mini, Gemma 2 2B |
| Medium (7-9B) | Llama 3.1 8B, Mistral 7B, Gemma 2 9B, Qwen 2.5 7B |
| Large (12-14B) | Mistral Nemo 12B, Gemma 3 12B, Qwen 3 14B, Phi-4 14B |
| XLarge (24-34B) | Gemma 3 27B, Qwen 3 32B, CodeLlama 34B, Mistral Small 24B, DeepSeek-R1 32B |
| Huge (70B+) | Llama 3.3 70B, Qwen 2.5 72B, Mixtral 8x7B |

## Built With

Part of the **Daily AI App Builder** project — one new AI-inspired app every day.

Created with [Perplexity Computer](https://www.perplexity.ai/computer).
