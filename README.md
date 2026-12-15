# mdReader

## Project Description

A lightweight Markdown reader that converts written content into natural, human-like speech using locally running text-to-speech models. Supports selectable voices and intelligent interpretation of Markdown elements, including headings, lists, tables, and images. Designed to turn text-heavy documents into an accessible listening experience, with clear narration of structured data and descriptions of visual content.

## Proposed Tech Stack

| Component | Technology |
|---|---|
| Desktop app | Tauri |
| Frontend | React + TypeScript |
| Markdown rendering | Markdown / remark |
| Markdown parsing | unified + remark-gfm |
| Backend | Python |
| Text-to-speech | Kokoro-82M |
| Image understanding | Local vision-language model |
| Table narration | Custom Python processing |
| Model runtime | PyTorch |
| Audio playback | Native audio controls |

Kokoro-82M is the initial TTS choice because its small size and fixed voices suit a lightweight local reader. PyTorch is the initial model runtime. Qwen3-TTS remains an alternative if multilingual coverage or more voice control becomes a priority. Model performance and voice quality still need to be evaluated on the target hardware and representative documents.

Reference: [Qwen3-TTS vs Kokoro: Which Text-to-Speech Model Is Better for Global Voiceovers?](https://www.scribis.app/en/blog/qwen3-tts-vs-kokoro-chinese-japanese-english/) (Scribis).

Table and image narration are future design questions. OCR may help extract text from images, but describing diagrams or other visual content may require a different approach. Large documents will also need a strategy for processing and narrating them in manageable sections.

**Core capabilities**
- Open and read Markdown files.
- Select from multiple AI voices.
- Play, pause, resume, and navigate narration.
- Read tables row by row with clear column context.
- Interpret images and narrate their contents.
- Preserve document structure while generating speech.
- Run TTS locally without requiring a cloud API.
