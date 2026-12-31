# Screenshot checklist and how to add images

Put your screenshots in this folder:

```text
docs/images/
```

filenames:

| Screenshot | Actual filename | Page |
|---|---|---|
| VirtualBox VM settings | `vm-settings.png` | Build guide |
| CPU bottleneck problem | `cpu-bottle-neck-problem.png` | Optimisation |
| Docker | `docker.png` | Build guide |
| Ollama models | `ai-models.png` | Testing |
| Open WebUI | `open-webui.png` | Build guide |
| n8n workflow layout | `n8n-layout.png` | Build guide |
| n8n workflow layout (alternative) | `n8n-layout (2).png` | Build guide |

## Add an image to a page

For example, copy `docker-containers.png` into `docs/images/`, then add this to `docs/BUILD.md`:

```markdown
![Docker containers running](images/docker-containers.png)
```

Add a short explanation before or after the image so readers know what it demonstrates.

## Example section

```markdown
## Docker containers running

The screenshot below shows the application containers running in Docker.

![Docker containers running](images/docker-containers.png)
```

## Before publishing

Check every screenshot for passwords, API keys, tokens, private email addresses, personal notifications and any information you do not want publicly visible. Crop or blur these details before copying the image into this folder.

The images directory contains a placeholder file so the folder is included in the ZIP. Replace or remove the placeholder when you add your screenshots.
