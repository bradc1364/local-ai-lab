# Step-by-step: publish and update your GitHub Pages site

You do **not** need to start the Ubuntu VM to edit or publish this documentation. You can do everything from Windows.

## Part 1 — Extract the project

1. Download the ZIP from ChatGPT.
2. In Windows File Explorer, open **Downloads**.
3. Right-click the ZIP and choose **Extract All…**.
4. Choose a location you can find easily, such as `Documents\local-ai-lab-github`.
5. Open the extracted folder. You should see `README.md`, `mkdocs.yml`, `docs`, and `.github`.

Do not try to edit files while they are still inside the ZIP preview.

## Part 2 — Repository settings

The `mkdocs.yml` file is already configured for this repository:

- Site URL: https://bradc1364.github.io/local-ai-lab/
- Repository: https://github.com/bradc1364/local-ai-lab

You do not need to change these settings unless the repository address changes.

## Part 3 — Enable GitHub Pages

1. Open your repository on GitHub.com.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **GitHub Actions**.
4. Go to the **Actions** tab.
5. Wait for the **Deploy documentation** workflow to finish with a green tick.
6. Open **Settings → Pages** to find the published website URL.

The first deployment can take a few minutes. If it fails, open the failed workflow in the Actions tab and read the error log.

## Part 4 — Add screenshots

Screenshots are stored in `docs/images/`.

The project currently includes these images:

| Screenshot | Filename | Documentation page |
|---|---|---|
| VirtualBox VM settings | `vm-settings.png` | Build guide |
| Additional VM settings | `vm-settings (2).png` | Build guide |
| Further VM settings | `vm-settings (3).png` | Build guide |
| CPU bottleneck | `cpu-bottle-neck-problem.png` | Optimisation |
| Docker | `docker.png` | Build guide |
| Ollama models | `ai-models.png` | Testing |
| Open WebUI | `open-webui.png` | Build guide |
| n8n workflow | `n8n-layout.png` | Build guide |
| Alternative n8n workflow | `n8n-layout (2).png` | Build guide |

### Adding more screenshots

1. Open the project folder on your PC.
2. Open docs/images/.
3. Copy your new screenshot into that folder.
4. Use a short, descriptive filename.
5. Add the image to the relevant Markdown page.
6. Save the edited Markdown file.

5. Save the edited Markdown file.

**Important:** Before uploading screenshots, crop or blur passwords, API keys, tokens, private email addresses, public IP addresses if you do not want them exposed, and any personal information. Do not upload `.env` files or screenshots showing secret values.

## Part 6 — Update the website later

Whenever you want to change the documentation:

1. Open the project folder on your PC.
2. Edit the relevant `.md` file in `docs` using Notepad or Visual Studio Code.
3. Save your changes.
4. Open GitHub Desktop.
5. Review the changed files.
6. Enter a short summary, such as `Add Docker screenshots`.
7. Select **Commit to main**.
8. Select **Push origin**.
9. Open the GitHub repository's **Actions** tab and wait for the deployment workflow to finish.
10. Refresh your GitHub Pages website.

You only need the Ubuntu VM again if you want to change the actual AI server, run more tests, or collect new evidence from it.

## Troubleshooting publishing

- **No Pages site appears:** check Settings → Pages and confirm Source is GitHub Actions.
- **Workflow fails:** open Actions, select the failed run, and inspect the build log. A common issue is an incorrect link or malformed YAML.
- **Images do not appear:** check the filename, spelling, capitalisation and that the image is inside `docs/images/`.
- **Changes are not visible:** confirm you committed and pushed the changes, then wait for the Actions workflow to finish and refresh the page.
