# BADR for QGIS

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![QGIS 3.34+](https://img.shields.io/badge/QGIS-3.34%2B-589632.svg)](https://qgis.org)
[![Version](https://img.shields.io/badge/version-1.1.1-blue.svg)](CHANGELOG.md)

BADR is an open-source QGIS plugin that runs GIS tasks from plain-language requests. Type "find all schools within 500 m of the main road" and it writes a PyQGIS script, asks before running it, and adds the result to your map.

It extends [GIS Chat for QGIS](https://github.com/Nagyhoho1234/QGISChat) by Zsolt Zoltán Fehér with local machine-learning models, image input and a memory of your own notes and lessons. See [Credits](#credits).

![The BADR chat panel](docs/badr_panel.png)

## What it does

- **Runs GIS tasks from a sentence.** BADR sends your layers, fields, CRS and map extent with the request, so the script fits your project. If a script fails, it reads the error and tries again.
- **Works with several AI providers.** Claude, GPT, Gemini, Ollama, or any OpenAI-compatible server. With Ollama, requests stay on your computer.
- **Downloads from Google Earth Engine** and adds the result to your map. Large areas are fetched in tiles.
- **Reads images.** Paste a picture or capture the map canvas.
- **Uses local GeoAI models** through the GeoAI plugin: tree detection (DeepForest), segmentation (SAM), water mapping (OmniWaterMask) and image questions (Moondream).
- **Remembers your rules.** It searches your own Markdown notes and keeps a list of lessons you can edit.
- **Keeps your sessions**, and lets you stop a request part-way.

## Install

1. On this page, choose **Code > Download ZIP**.
2. In QGIS, open **Plugins > Manage and Install Plugins > Install from ZIP**, pick the file and select **Install Plugin**.
3. Select the BADR icon in the toolbar, then open the settings.
4. Choose a provider and add its API key. Ollama needs no key.
5. Set a **Workspace Folder**, which is where BADR saves its output.

You need QGIS 3.34 or later.

### Optional: Google Earth Engine

1. In the OSGeo4W Shell, run `pip install earthengine-api`, then `earthengine authenticate`.
2. Enable the Earth Engine API on your Google Cloud project.
3. Enter the project ID under **GEE Project** in the BADR settings.

### Optional: local GeoAI models

Install the **GeoAI** plugin from the QGIS plugin repository, then select **Install Dependencies** in its panel. BADR finds it by itself.

## Safety and privacy

- **Generated scripts are not sandboxed.** They can do anything QGIS can, including changing or deleting files. Leave "Ask for confirmation before executing code" on, and work on copies of important data.
- The confirmation window shows the first 500 characters of a script. Turn on "Show generated code in chat" to read all of it.
- Your request, layer names, field names, map extent, project path and any image you attach go to the AI provider you chose. Use Ollama for data that must stay on your computer.
- API keys are stored in your QGIS settings and are not encrypted.
- BADR has no server of its own.

## Contributing

Bug reports and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) to get started and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for how the code fits together.

## Credits

BADR is a derivative of **[GIS Chat for QGIS](https://github.com/Nagyhoho1234/QGISChat)** (v1.1.0) by **Prof. Zsolt Zoltán Fehér**, used under the MIT License. If you use BADR in research, please cite his work: [doi.org/10.5281/zenodo.18916276](https://doi.org/10.5281/zenodo.18916276).

| From GIS Chat | Added or rewritten in BADR |
|---|---|
| Plugin structure and dock panel | Redesigned chat interface and settings |
| AI provider layer and tool calling | Image input, retry on rate limits, stop button |
| Script execution and map context | Live output and progress |
| Google Earth Engine support | Local GeoAI models |
| | Notes search, lessons and session history |

## License

[MIT](LICENSE). Copyright 2026 Zsolt Zoltan Feher and Mehr Mohammad Sachal.
