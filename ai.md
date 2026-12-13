## Privacy-focused online chatbots

* https://lumo.proton.me ([docs](https://proton.me/lumo))
* Also:
  * https://duck.ai
    * [Especially](https://duckduckgo.com/duckduckgo-help-pages/duckai/ai-chat-privacy) models hosted on Tinfoil.
    * Uploaded ["images and files
      are sent to the third-party content moderation provider
      outside of the encrypted channel"](https://duckduckgo.com/duckduckgo-help-pages/duckai/ai-chat-privacy).
  * https://search.brave.com/ask
    * [Nebius never sees your IP address.
      Additionally ... we enable Zero Data Retention.
      This means that user prompts and responses
      are never stored after the request is processed.
      This data is never used
      for model training or any other purpose.](https://search.brave.com/help/privacy-policy)

## Remote privacy-focused API providers

* https://proton.me/lumo/api (OpenAI-compatible, [docs](https://lumo.proton.me/guest/docs/api))
* https://tinfoil.sh/pricing#api

Also:
* https://brave.com/search/api/
  * Answers (OpenAI-compatible) and Search (raw data, you bring your own LLM).
  * ["A record of search queries ...
    is retained for a maximum of 90 days
    for the purpose of billing Search API account holders and for troubleshooting
    subject to Brave’s legal obligations."](https://api-dashboard.search.brave.com/documentation/resources/privacy-notice)
    * ["Option for Zero Data Retention (Enterprise clients),
      subject to Brave’s legal obligations."](https://api-dashboard.search.brave.com/documentation/resources/privacy-notice)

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
