# Local AI Lab — CPU-only home AI server

A documented local AI environment built in an Ubuntu Server virtual machine on a Windows 11 laptop. It uses Ollama for local model inference, Open WebUI for browser-based chat, Docker for containers, and n8n for workflow automation.

> **Reproducibility note:** This repository documents one working setup and the issues encountered. Hardware, software versions, model behaviour and performance vary. Benchmark figures are informal observations, not controlled performance tests.

## Documentation website

**[Visit the Local AI Lab documentation](https://bradc1364.github.io/local-ai-lab/)**

The documentation is built with MkDocs Material and deployed to GitHub Pages using GitHub Actions.

- [Start here](docs/index.md)
- [Build guide](docs/BUILD.md)
- [Software versions](docs/VERSIONS.md)
- [Optimisation](docs/OPTIMISATION.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
- [Testing and observations](docs/TESTING.md)
- [Security](docs/SECURITY.md)
- [Commands reference](docs/COMMANDS.md)
- [Screenshot guide](docs/SCREENSHOTS.md)
- [Publishing and updating guide](GITHUB-PUBLISHING.md)

## Quick start

### Using the documentation
Visit the [Local AI Lab documentation](https://bradc1364.github.io/local-ai-lab/) and follow the guides to understand the setup, installation and configuration.

### Creating your own copy
1. Fork or download this repository.
2. Follow `GITHUB-PUBLISHING.md` to publish your own copy.
3. Update the GitHub username and repository details in `mkdocs.yml`.
4. Add your own screenshots to `docs/images/`.
5. Commit and push changes; GitHub Actions rebuilds your documentation website.

## Project layout

```text
local-ai-lab-github/
├── .github/workflows/deploy-docs.yml
├── docs/
│   ├── images/
│   ├── index.md
│   ├── BUILD.md
│   ├── VERSIONS.md
│   ├── OPTIMISATION.md
│   ├── TROUBLESHOOTING.md
│   ├── TESTING.md
│   ├── SECURITY.md
│   ├── COMMANDS.md
│   └── SCREENSHOTS.md
├── mkdocs.yml
├── requirements.txt
├── .gitignore
└── GITHUB-PUBLISHING.md
```

## Safety before publishing

Review screenshots, configuration files and command output. Remove passwords, API keys, access tokens, private URLs, personal email addresses and any other information you do not want public. Never commit a real `.env` file.
