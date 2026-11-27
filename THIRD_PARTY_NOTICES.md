# Third-party components

Dawn is built with the open-source components below. Each is under its own license, and nothing in Dawn's own license limits your rights under them.
The licenses were checked on 27 November 2026 against each project's package information (PyPI, Hugging Face, the project's own page).
The full license text and copyright notice of each component are in its project (linked), and in its package files.

## In the app

| Component | Used for | License |
|---|---|---|
| [Python](https://www.python.org) | the language Dawn is written in | PSF License |
| [Flask](https://github.com/pallets/flask), [Werkzeug](https://github.com/pallets/werkzeug), [Jinja2](https://github.com/pallets/jinja), [MarkupSafe](https://github.com/pallets/markupsafe), [ItsDangerous](https://github.com/pallets/itsdangerous), [Click](https://github.com/pallets/click) | the local web server | BSD-3-Clause |
| [Blinker](https://github.com/pallets-eco/blinker) | the local web server | MIT |
| [Requests](https://github.com/psf/requests) | talking to Ollama | Apache-2.0 |
| [urllib3](https://github.com/urllib3/urllib3), [charset-normalizer](https://github.com/jawah/charset_normalizer) | talking to Ollama | MIT |
| [idna](https://github.com/kjd/idna) | talking to Ollama | BSD-3-Clause |
| [certifi](https://github.com/certifi/python-certifi) | trusted certificates (the one-time model download) | MPL-2.0 (unmodified; source at the link) |
| [NumPy](https://numpy.org) | numbers | BSD-3-Clause (with parts under 0BSD, MIT, Zlib, CC0-1.0) |
| [psutil](https://github.com/giampaolo/psutil) | memory and process information | BSD-3-Clause |
| [cryptography](https://github.com/pyca/cryptography) | encrypting a person's data | Apache-2.0 or BSD-3-Clause |
| [cffi](https://github.com/python-cffi/cffi), [pycparser](https://github.com/eliben/pycparser) | used by cryptography | MIT-0; BSD-3-Clause |
| [faiss-cpu](https://github.com/facebookresearch/faiss) | searching memories | MIT |
| [ONNX Runtime](https://github.com/microsoft/onnxruntime) | running the embedding model | MIT |
| [FlatBuffers](https://github.com/google/flatbuffers), [Protocol Buffers](https://github.com/protocolbuffers/protobuf) | used by ONNX Runtime | Apache-2.0; BSD-3-Clause |
| [packaging](https://github.com/pypa/packaging) | used by ONNX Runtime | Apache-2.0 or BSD-2-Clause |
| [Tokenizers](https://github.com/huggingface/tokenizers), [huggingface_hub](https://github.com/huggingface/huggingface_hub) (Hugging Face) | splitting text for the embedding model | Apache-2.0 |
| [dateparser](https://github.com/scrapinghub/dateparser), [python-dateutil](https://github.com/dateutil/dateutil) | reading dates | BSD-3-Clause |
| [regex](https://github.com/mrabarnett/mrab-regex) | used by dateparser | Apache-2.0 and CNRI-Python |
| [pytz](https://pythonhosted.org/pytz/), [tzlocal](https://github.com/regebro/tzlocal) | time zones | MIT |
| [tzdata](https://github.com/python/tzdata) | time zones | Apache-2.0 |
| [pywebview](https://github.com/r0x0r/pywebview) | Dawn's own window | BSD-3-Clause |
| [pythonnet](https://github.com/pythonnet/pythonnet), [clr-loader](https://github.com/pythonnet/clr-loader), [proxy_tools](https://pypi.org/project/proxy-tools/), [Bottle](https://github.com/bottlepy/bottle) | used by pywebview (Windows) | MIT |
| [PyObjC](https://github.com/ronaldoussoren/pyobjc) | used by pywebview (Mac) | MIT |
| [typing_extensions](https://github.com/python/typing_extensions) | used by several of the above | PSF-2.0 |
| [paraphrase-multilingual-MiniLM-L12-v2](https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2) (sentence-transformers) | the embedding model, exported to ONNX and shipped in the app | Apache-2.0 |

## Used to build the app (not part of it)

| Component | Used for | License |
|---|---|---|
| [PyInstaller](https://github.com/pyinstaller/pyinstaller) | building the app | GPL-2.0-or-later with a bootloader exception, which allows the built app to be under any license |
| [Inno Setup](https://jrsoftware.org/isinfo.php) | the Windows installer | Inno Setup License (free, including commercial use) |
| [sentence-transformers](https://github.com/UKPLab/sentence-transformers), [PyTorch](https://github.com/pytorch/pytorch), [Transformers](https://github.com/huggingface/transformers) | exporting the embedding model once | Apache-2.0; BSD-3-Clause; Apache-2.0 |

## Installed separately by you

| Component | Used for | License |
|---|---|---|
| [Ollama](https://github.com/ollama/ollama) | runs the language models | MIT |
| Language models (Qwen, Gemma, Phi, ...) | downloaded by you through Ollama; not part of Dawn | each model has its own terms, shown on its page in the Ollama library (for example, the Gemma models are under Google's Gemma Terms of Use) |
