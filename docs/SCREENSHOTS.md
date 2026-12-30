# Screenshot checklist and how to add images

Put your screenshots in this folder:

```text
docs/images/
```

Suggested filenames:

| Screenshot | Suggested filename | Best page |
|---|---|---|
| VirtualBox VM settings | `virtualbox-vm-settings.png` | Build guide |
| Ubuntu terminal/system | `ubuntu-terminal.png` | Build guide |
| Running Docker containers | `docker-containers.png` | Build guide |
| Installed Ollama models | `ollama-models.png` | Testing |
| Open WebUI chat | `open-webui-chat.png` | Build guide |
| n8n workflow canvas | `n8n-workflow.png` | Build guide |
| Successful n8n execution | `n8n-execution.png` | Testing |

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
