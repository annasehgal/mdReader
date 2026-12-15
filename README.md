# mdReader

## Project Description

A lightweight Markdown reader that converts written content into natural, human-like speech using locally running text-to-speech models. Supports selectable voices and intelligent interpretation of Markdown elements, including headings, lists, tables, and images. Designed to turn text-heavy documents into an accessible listening experience, with clear narration of structured data and descriptions of visual content.

The project investigates how fine-tuning can improve the spoken interpretation of structured content. Rather than sending raw Markdown directly to a speech model, mdReader will first turn document elements into narration, then use a local text-to-speech model to speak it. Fine-tuning may target a model in this interpretation step; the model, training data, and method remain to be selected and evaluated.

The first investigation will focus on tables: producing spoken descriptions that retain row and column context, and comparing an approach using fine-tuning with an untuned model or a simpler baseline. Evaluation can include whether listeners can answer questions about the original table. Images and figures are a later investigation: alt text, OCR for visible text, and vision-language models may each contribute to useful descriptions.

An optional content-preparation step could help with pasted or opened text that contains distracting material, such as navigation labels, repeated links, or attachment names. The reader would propose changes for the user to review, edit, and approve before narration, preserving the original meaning. This is a planned feature, not yet implemented.

## Proposed Tech Stack

The first prototype is a browser-based Markdown preview. It does not yet include Tauri, Python, or speech generation.

To try it, install a supported Node.js version (20.19+, 22.12+, or 24+), then run `npm install` and `npm run dev`. Open the local address printed in the terminal. The included sample loads automatically; use **Open file** to choose another local file. Run `npm run build` to check the Svelte components and create a production build.

| Component | Technology |
|---|---|
| Desktop app | Tauri |
| Frontend | Svelte + JavaScript |
| Markdown rendering | remark + rehype |
| Markdown parsing | unified + remark-gfm |
| Backend | Python |
| Text-to-speech | Kokoro-82M |
| Image understanding | Local vision-language model |
| Table narration | Custom Python processing |
| Model runtime | PyTorch |
| Audio playback | Native audio controls |

Kokoro-82M is the initial TTS choice because its small size and fixed voices suit a lightweight local reader. PyTorch is the initial model runtime. Qwen3-TTS remains an alternative if multilingual coverage or more voice control becomes a priority. Model performance and voice quality still need to be evaluated on the target hardware and representative documents.

Reference: [Qwen3-TTS vs Kokoro: Which Text-to-Speech Model Is Better for Global Voiceovers?](https://www.scribis.app/en/blog/qwen3-tts-vs-kokoro-chinese-japanese-english/) (Scribis).

Table and image narration are future design questions. OCR may help extract text from images, but describing diagrams or other visual content may require a different approach. Large documents will also need a strategy for processing and narrating them in manageable sections. The current prototype does not yet implement fine-tuning, narration, OCR, or image understanding.

**Core capabilities**
- Open and read Markdown files.
- Optionally review and approve suggested content cleanup before narration.
- Select from multiple AI voices.
- Play, pause, resume, and navigate narration.
- Read tables row by row with clear column context.
- Interpret images and narrate their contents.
- Preserve document structure while generating speech.
- Run TTS locally without requiring a cloud API.
