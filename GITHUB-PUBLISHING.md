# Step-by-step: publish and update your GitHub Pages site

You do **not** need to start the Ubuntu VM to edit or publish this documentation. You can do everything from Windows.

## Part 1 — Extract the project

1. Download the ZIP from ChatGPT.
2. In Windows File Explorer, open **Downloads**.
3. Right-click the ZIP and choose **Extract All…**.
4. Choose a location you can find easily, such as `Documents\local-ai-lab-github`.
5. Open the extracted folder. You should see `README.md`, `mkdocs.yml`, `docs`, and `.github`.

Do not try to edit files while they are still inside the ZIP preview.

## Part 2 — Create the GitHub repository

If you have already created your GitHub repository, you can skip this part.

1. Sign in at [GitHub](https://github.com/).
2. Create a new repository. A suitable name is `local-ai-lab`.
3. Choose **Public** if you want employers and other people to view it, or **Private** if you want to keep it restricted.
4. Do not initialise it with a README, licence or `.gitignore` because this project already contains those files.
5. Create the repository.

## Part 3 — Upload the project with GitHub Desktop

1. Install and open [GitHub Desktop](https://desktop.github.com/), then sign in.
2. Select **File → Add Local Repository…**.
3. Browse to the extracted `local-ai-lab-github` folder and select it.
4. If GitHub Desktop says it is not a Git repository, choose the option to create a repository in that folder. Keep the existing files.
5. In the **Publish repository** prompt, choose the repository name you created.
6. Choose whether to keep it public or private, then publish.

If you created an empty repository on the GitHub website first, GitHub Desktop may instead offer **Publish repository** or **Publish branch**. Follow the prompt and ensure you publish to the intended repository.

## Part 4 — Set your repository details

Open mkdocs.yml in a text editor such as Notepad or Visual Studio Code. Check that site_url and repo_url point to your own GitHub Pages site and repository. If you are using the existing Local AI Lab repository, these values are already configured correctly and do not need changing.

Replace both placeholders:
- `YOUR-GITHUB-USERNAME` with your GitHub username.
- `YOUR-REPOSITORY` with the exact repository name.

For example, if your username is `alex123` and the repository is `local-ai-lab`, the site URL becomes `https://alex123.github.io/local-ai-lab/`.

Save the file.

## Part 5 — Enable GitHub Pages

1. Open your repository on GitHub.com.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **GitHub Actions**.
4. Go to the **Actions** tab.
5. Wait for the **Deploy documentation** workflow to finish with a green tick.
6. Open **Settings → Pages** to find the published website URL.

The first deployment can take a few minutes. If it fails, open the failed workflow in the Actions tab and read the error log.

## Part 6 — Add screenshots

1. Open the extracted project folder on your computer.
2. Open `docs`, then open `images`.
3. Copy your screenshots into that `images` folder.
4. Use short, clear filenames with lowercase letters and hyphens. For example:
   - `virtualbox-vm-settings.png`
   - `ubuntu-terminal.png`
   - `docker-containers.png`
   - `ollama-models.png`
   - `open-webui-chat.png`
   - `n8n-workflow.png`
   - `n8n-successful-execution.png`
5. Open `docs/SCREENSHOTS.md` and follow its examples to add each image to the right page.
6. To show an image on a page, add Markdown like this:

   ```markdown
   ![Docker containers running](images/docker-containers.png)
   ```

   This example is for an image used from a page directly inside `docs/`. If you add the image to `docs/BUILD.md`, the same relative path works.

7. Save the edited Markdown file.

**Important:** Before uploading screenshots, crop or blur passwords, API keys, tokens, private email addresses, public IP addresses if you do not want them exposed, and any personal information. Do not upload `.env` files or screenshots showing secret values.

## Part 7 — Update the website later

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
