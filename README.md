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
| Text-to-speech | Kokoro-82M or Qwen3-TTS |
| Image understanding | Local vision-language model |
| Table narration | Custom Python processing |
| Model runtime | MLX or PyTorch |
| Audio playback | Native audio controls |

**Core capabilities**
- Open and read Markdown files.
- Select from multiple AI voices.
- Play, pause, resume, and navigate narration.
- Read tables row by row with clear column context.
- Interpret images and narrate their contents.
- Preserve document structure while generating speech.
- Run TTS locally without requiring a cloud API.
