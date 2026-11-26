# Third-party components -- DRAFT, to be verified before publishing

This list is from the author's knowledge, NOT yet checked against each project's current license file. Before publishing: open each project's repository, confirm the license, and keep the license text
and copyright notice that the license requires (usually: include its text in the release). Part of the Step 6 review.

| Component | Used for | License (to verify) |
|---|---|---|
| Python | the language | PSF License |
| Flask (and Werkzeug, Jinja2) | the local web server | BSD-3-Clause |
| requests | talking to Ollama | Apache-2.0 |
| NumPy | numbers | BSD-3-Clause |
| psutil | memory and process information | BSD-3-Clause |
| cryptography | encrypting a person's data | Apache-2.0 or BSD-3-Clause |
| faiss-cpu | searching memories | MIT |
| onnxruntime | running the embedding model | MIT |
| tokenizers (Hugging Face) | splitting text for the embedding model | Apache-2.0 |
| dateparser, python-dateutil | reading dates | BSD-3-Clause; Apache-2.0 / BSD |
| pywebview | Dawn's own window (Mac, Windows) | BSD-3-Clause |
| PyInstaller | building the app (not shipped as code you wrote; its bootloader exception allows any license for the result) | GPL-2.0 with a bootloader exception |
| Inno Setup | the Windows installer | Inno Setup License (free, including commercial use) |
| paraphrase-multilingual-MiniLM-L12-v2 (sentence-transformers) | the embedding model, exported to ONNX and shipped in the app | Apache-2.0 (confirm on its model page) |
| sentence-transformers, PyTorch, transformers | only to export the model (not in the app) | Apache-2.0; BSD-3-Clause; Apache-2.0 |
| Ollama | runs the language models (installed separately by the person) | MIT |
| Language models (Gemma 4, Qwen, Phi, ...) | downloaded by the person through Ollama, NOT shipped with Dawn | each has its own terms: the Gemma models are under Google's Gemma Terms of Use; check each one Dawn offers |
