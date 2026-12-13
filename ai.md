## Privacy-focused AI providers

| Service | Type | Never trains on your data | Doesn't log your chats | Can't share your data | High-privacy jurisdiction | Open source |
|---|---|---|---|---|---|---|
| [Lumo](https://lumo.proton.me)<br><br>Lumo API | Chat<br><br>API ([OpenAI-compatible](https://lumo.proton.me/guest/docs/api)) | [✅](https://proton.me/support/lumo-privacy#no-training) (also confirmed for [API](https://lumo.proton.me/guest/docs/api)) | [✅](https://proton.me/support/lumo-privacy#no-logs) (also [no IP address, timestamp](https://proton.me/support/lumo-privacy#:~:text=Does%20Lumo%20store%20any%20metadata%20about%20my%20chats?)) | [✅](https://proton.me/support/lumo-privacy#no-data-sharing) | ✅ — [Lumo runs in Switzerland/EU](https://proton.me/blog/lumo-code-api) | |
| [Duck.ai](https://duck.ai) | Chat | ✅ for Tinfoil-provided models: [technical no-training via TEE](https://duckduckgo.com/duckduckgo-help-pages/duckai/ai-chat-privacy)<br>⚠️ for non-Tinfoil model providers: [contractual no-training](https://duckduckgo.com/duckduckgo-help-pages/duckai/ai-chat-privacy) | [✅](https://duckduckgo.com/duckduckgo-help-pages/duckai/ai-chat-privacy) | ⚠️ [uploaded images and files sent to third-party moderator outside the encrypted channel](https://duckduckgo.com/duckduckgo-help-pages/duckai/ai-chat-privacy)<br><br>⚠️ for Tinfoil-provided models: anonymity only<br>❌ for non-Tinfoil: [shared with model provider](https://duckduckgo.com/duckduckgo-help-pages/duckai/ai-chat-privacy) | | |
| Tinfoil | API ([OpenAI-compatible](https://tinfoil.sh/pricing#api))<br><br>[Chat](https://tinfoil.sh/pricing#chat) | [✅](https://docs.tinfoil.sh/security#6-tinfoil-has-nothing-to-hand-over-or-train-on) | [✅](https://tinfoil.sh/privacy#retention-and-deletion) | [✅](https://docs.tinfoil.sh/security#6-tinfoil-has-nothing-to-hand-over-or-train-on)<br>✅ in Tinfoil Chat: [one bit per conversation](https://tinfoil.sh/security-and-privacy-faq) is attached to the account potentially leading to [account suspension](https://tinfoil.sh/safety-and-safeguards#safeguards) | | [✅](https://docs.tinfoil.sh/security#3-the-code-is-public-and-the-enclave-proves-it-runs-that-code) |
| [Ask Brave](https://search.brave.com/ask)<br><br>[Brave Search API](https://brave.com/search/api/) | Chat<br><br>API: Answers ([OpenAI-compatible](https://brave.com/search/api/))<br>API: Search (raw data, bring your own LLM) | [✅](https://search.brave.com/help/privacy-policy#:~:text=This%20data%20is%20never%20used%20for%20model%20training) | ✅ in Ask Brave: [server-side for 24h, encrypted with client key](https://search.brave.com/help/privacy-policy#:~:text=In%20order%20to,on%20your%20device.)<br><br>⚠️ in API: [90-day query retention](https://api-dashboard.search.brave.com/documentation/resources/privacy-notice#:~:text=A%20record%20of,Brave’s%20legal%20obligations.) | ⚠️ [via Nebius; anonymity only](https://search.brave.com/help/privacy-policy#:~:text=Ask%20Brave%20uses,any%20other%20purpose.) | | |

## Open source (weights, training data, code) machine learning models

### LLMs

* OLMo 2 / 3 (https://allenai.org). Apache 2.0.
* Apertus (via https://proton.me/blog/lumo-apertus-partnership). Apache 2.0.

Also:
* StarCoder / StarCoder2. Commercial restrictions.
  * Not instruction-tuned.
  * StarCoder2 3B/7B.
    * Tool: llama.cpp (MIT) / LM Studio (Proprietary).

### Embedding models

* Nomic Embed Text (via https://tinfoil.sh/models/nomic-embed-text). Apache 2.0.

## Open source (weights, training data, code) machine learning models for local usage

### Requirements

* CPU-only (not Apple-specific)
* 16GB RAM

### Agent harness

#### pi.dev

See overview at https://petronellatech.com/blog/pi-dev-platform-review/
> ... no analytics beyond optional install telemetry that you can disable by
> setting `PI_TELEMETRY=0` or
> flipping `enableInstallTelemetry` to `false` in settings.json,
> per the README.

##### Architecture

| Layer | Tool | Purpose |
|-------|------|---------|
| **Agent Interface** | pi.dev | Terminal coding agent |
| **Inference Backend** | Ollama OR llama.cpp | Runs model locally |
| **Model** | Instruction-tuned model |  |

[Pi integrates directly with the llama.cpp router.](https://pi.dev/docs/latest/models#connect-local-models)

##### Modules

###### xberg

https://pi.dev/packages/@xberg-io/opencode-xberg
using `xberg` binary.
Extracts info from documents
([e.g.](https://github.com/xberg-io/xberg/blob/v1.3.10/README.md?plain=1#L485) `.pdf`, `.png`, `.mp3`, `.html`, `.eml`, `.zip`, `.tex`,  code),
in some cases using OCR,
producing Markdown (or other formats).

See also other packages from xberg-io
(probably being absorbed by `xberg`)
e.g.:
* Crawl/scrape websites (using `crawlberg`).
* Convert websites to Markdown (using `crawlberg`).
* Programming languages parsing.

###### Notes on file conversion

A set of tools for converting files to Markdown is:
* PyMuPDF4LLM.
* Docling if required for scanned images or complex tables.
* UniMERNet if formulas.

Mostly solved by
https://pi.dev/packages/@blackbelt-technology/pi-dashboard-document-converter
that uses
https://github.com/BlackBeltTechnology/pi-agent-dashboard/blob/4fc648da569e067ff9504149e4268223ca7728e8/packages/document-converter/engine/Dockerfile

##### Emacs integration

Among the many options:
https://melpa.org/#/pilish

### Model optimisations

* MLX - for Apple Silicon (M1, ...).
* vLLM - primarily for NVIDIA and AMD GPUs.

### Models

#### OLMo

* OLMo 2 1B Instruct (https://huggingface.co/collections/allenai/olmo-2)
* OLMo 2 1B Instruct GGUF (quantized - https://huggingface.co/collections/allenai/olmo-2)
* OLMo 3 7B-Instruct (https://allenai.org/olmo). Apache 2.0.
  * Base < Instruct < Think; only Think performs well at LiveCodeBench v3.
* OLMo 3 7B-Think (https://allenai.org/olmo). Apache 2.0.

Tool: Ollama (MIT) / llama.cpp (MIT).

#### Apertus

* Apertus 1.1 Mini 0.5B Instruct (https://www.apertus-ai.org/pages/documentation/)
* Apertus 1.1 Mini 1.5B Instruct (https://www.apertus-ai.org/pages/documentation/)

https://apertus-ai.org/articles/2026-06-apertus-mini/ says:

> ... optimized for use in memory- or compute-constrained AI systems,
> such as portable or embedded devices.

https://www.aimadetools.com/blog/how-to-run-apertus-locally/ says ok on CPU:

> | Model | BF16 VRAM | ... | Minimum hardware |
> | --- | --- | --- | --- |
> | 0.5B | ~1 GB | ... | Any modern laptop CPU |
> | 1.5B | ~3 GB | ... | Laptop with 8GB RAM |

## Foundational datasets for open pretraining

* Common Crawl
  * Publicly accessible web corpus (~344 TiB, March 2026).
  * Raw base for many derivatives.
* OSCAR
  * Filtered, cleaned Common Crawl in multiple languages.
* mC4
  * Multilingual Common Crawl variant for cross-language training.
* RedPajama-Data. By Together AI. Apache 2.0.
  * Recipe for dataset for training LLMs.
  * Includes also Common Crawl.
  * Enables reproducible pretraining.
* The Pile. By EleutherAI. MIT.
  * 825 GB, 22 diverse sources (books, papers, GitHub, etc.).
  * Widely used as training base.
