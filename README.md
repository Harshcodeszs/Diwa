# DIWA

**Your AI. Your machine. Your rules.**

DIWA is a lightweight, local-first terminal AI assistant powered by Ollama. Designed for Windows, it provides a customizable interface for chatting with locally installed AI models without cloud services or heavy agent frameworks.

> **Status:** In development. The features below describe the planned application, not a completed release.

## Features

-   Offline AI chat with streaming responses.
-   Automatic Ollama model discovery and customizable aliases.
-   Local conversation history and Markdown export.
-   Markdown rendering and syntax-highlighted code.
-   Custom model parameters and isolated AI instructions.
-   CPU, GPU, RAM, VRAM, and inference performance monitoring.
-   Keyboard-friendly terminal interface and customizable themes.
-   Automatic first-launch configuration.

## Themes

DIWA's signature theme is inspired by retro-digital artwork and a monochromatic midnight-indigo palette.

  Theme            Style
  ---------------- ---------------------------
  Diwa (default)   Midnight indigo
  Jarvis           Original futuristic theme
  Matrix           Retro green terminal
  Cyberpunk        Neon futuristic
  Minimal          Clean and simple

## Technology Stack

-   **Language:** Python
-   **Terminal UI:** Textual and Rich
-   **AI engine:** Ollama and Ollama Python SDK
-   **Monitoring:** Psutil and NVIDIA NVML
-   **Storage:** JSON and Markdown
-   **Launcher:** PowerShell

## Getting Started

### Prerequisites

-   Windows
-   [Ollama](https://ollama.com/) installed and running locally
-   At least one locally installed Ollama model

Once DIWA is released and installed, the intended launch command is:

``` powershell
diwa
```

DIWA will initialize its configuration, connect to Ollama, discover available models, and let you start chatting.

Installation instructions will be added when the application is ready for distribution.

## Configuration

DIWA will automatically create an independent configuration directory:

``` text
~/.diwa/
├── AGENTS.md
├── settings.json
└── conversations/
```

Custom instructions are optional and isolated from external agent configurations. Conversations and preferences are stored locally.

## Roadmap

-   [ ] Foundation and Ollama integration
-   [ ] Core terminal chat and model discovery
-   [ ] Conversation management
-   [ ] Themes and customization
-   [ ] Hardware and inference monitoring
-   [ ] Testing and optimization
-   [ ] Windows distribution

## Project Philosophy

DIWA is a lightweight Ollama client, not an autonomous coding agent. It prioritizes privacy, simplicity, performance, and user control. No AI tool calling, automatic file editing, or cloud AI services are planned.

------------------------------------------------------------------------

Built for local intelligence and independent computing.
