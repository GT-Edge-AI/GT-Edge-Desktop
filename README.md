# GT Edge Desktop


**Deploy and optimize your own AI, on the computer you already have.**


GT Edge Desktop runs AI models on your own computer, under your control. Pick a model, download it, and chat with it, even offline. When you need a bigger model than your computer can handle, you can connect to an external inference service as well.


It is built for people who are not technical: plain words, guided steps, no terminal needed.


## Download


Get the latest version from the [Releases page](https://github.com/GT-Edge-AI/gt-ai-os-desktop/releases).


Current releases are for **Mac with Apple Silicon**. Each release lists SHA-256 checksums so you can check your download:


    shasum -a 256 GT-Edge-Desktop-<version>-mac-arm64.dmg


The Mac build is not yet notarized by Apple, so the first time you open it macOS asks you to confirm: **System Settings > Privacy & Security > Open Anyway**.


## What you can do


**Run models on your own computer**
- Local engines: **Ollama** and **llama.cpp**.
- Browse and download models from Ollama and Hugging Face, or use a GGUF file you already have.
- Each model shows its maker, where it comes from, and what it can do (chat, code, vision, tools, languages, context size, licence), taken only from the model's own card. Nothing is guessed.
- A speed test shows time to first token and tokens per second on your computer.


**Use larger models when you need them**
- Connect to external inference providers for models too big for your computer.
- Financial Controls show rates per million tokens. The app will not send a request to an external model until its price is set, so there are no surprise costs.


**Chat with your own documents**
- Add your documents and datasets to a local index that stays on your computer and works offline.
- Answers list their sources.
- A built-in embedding model (nomic-embed-text v1.5) is always ready; you can pick another one.


**Keep an eye on your computer**
- System Information shows CPU, memory, disk, temperatures, and how much room you have for a model.
- One place to update the app, Ollama and llama.cpp. App updates are checked against the published SHA-256 before anything is opened.


**Skills**
- Add skill files (Markdown instructions for a kind of task) and the app uses them when they fit your message.


## Two modes


- **Local Only**: fully standalone, do-it-yourself. Everything runs on your computer.
- **Enterprise**: connected to and managed by your organization's GT AI OS server, with its approved list of models. Once a computer is switched to Enterprise mode, it stays in Enterprise mode.


A **Local Models Only** switch blocks all downloads and outside connections when you need everything to stay on the computer.


## Coming soon


- **GT Edge Desktop Mini**: for computers with about 4 GB of memory.
- **GT Edge Desktop Micro**: for very small computers with about 2 GB of memory, including Raspberry Pi.
- **One installer for every computer**: it checks your hardware, tells you in plain words which version will run well, then downloads, checks and installs it.
- **Click-and-go workflows**: chat with your own AI, build your own examples, teach a small model in the AI Lab, and send it to a small device.


## Updates


Every new version is published on the [Releases page](https://github.com/GT-Edge-AI/gt-ai-os-desktop/releases), with release notes and checksums. Inside the app, **System Information > Update app** checks for the newest release for you.
