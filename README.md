# 4CM70 Team Polar: Gentoo DSM

Product DSM, Process DSM and DMMs of Team Polar's Gentoo rover for course 4CM70 - Integrated System Design.
All data is entered by hand in an Excel workbook; a Jupyter notebook reads it and draws the matrices with
[RaGraph](https://ragraph.ratio-case.nl/).

This README explains how to get the repository onto **your own Jupyter server** and push your changes from
there. You do the setup once; after that you only need section 6.

## What is in the repository

| Path | What it is |
|---|---|
| `src/DMS_notebook_initial.ipynb` | The notebook: reads the workbook, builds the graph, plots the DSMs/MDM, runs the analysis. |
| `src/DSM_components.xlsx` | The workbook with all elements and dependencies |

The notebook opens the workbook by a relative path, so the two files must stay together in `src/`.
If a file is renamed, update the name in the notebook (the `XLSX = ...` line) and in this table.

   
## 2. Create a personal access token (classic)

Use a **classic** token. GitHub's fine-grained tokens cannot be used to push to a repository where you are a
collaborator ([GitHub docs](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)),
so a fine-grained token will not work here.

1. On GitHub, click your profile picture (top right), then **Settings**.
2. In the left sidebar, at the bottom, click **Developer settings**.
3. Under **Personal access tokens**, click **Tokens (classic)**.
4. Click **Generate new token**, then **Generate new token (classic)**.
5. **Note:** something you will recognise, e.g. `4CM70 Jupyter server`.
6. **Expiration:** choose **Custom** and pick a date after the project ends (e.g. 31 February 2027).
7. **Scopes:** tick **`repo`**.
8. Click **Generate token** and **copy it right away**: GitHub shows it only once. Keep it in a password
   manager or another safe place.

GitHub asks you to verify your e-mail address first if you have not done so yet.

## 3. Set up git on your Jupyter server (once)

Open a terminal in JupyterLab: **File > New > Terminal**. Then run, with your own name and e-mail:

```bash
git --version                                   # check that git is available
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global pull.rebase false           # 'git pull' merges; avoids the "divergent branches" error
git config --global credential.helper store     # remember your token after the first push
```

- **user.email:** use an e-mail address that is on your GitHub account, so your commits show up under your
  name. If you keep your e-mail private on GitHub, use the `...@users.noreply.github.com` address shown at
  <https://github.com/settings/emails> instead (see "GH007" in section 7).
- **credential.helper store** saves the token in plain text in `~/.git-credentials` on your Jupyter server
  (readable only by your account).

## 4. Clone the repository (once) : Always use the **https://** address above: tokens only work over HTTPS, not SSH.

In the same terminal:

```bash
cd ~
git clone https://github.com/vlad-fodor/4CM70---Team-Polar.git
cd 4CM70---Team-Polar
git status          # should say: On branch main, Your branch is up to date with 'origin/main'
```

The **first** time you clone, git asks for your credentials:

```text
Username for 'https://github.com': <your GitHub username>
Password for 'https://<username>@github.com': <paste your token, NOT your GitHub password>
```

Paste with **Ctrl+V** or **Ctrl+Shift+V**.
Nothing appears while you paste; that is normal. Press Enter. With `credential.helper store`, git does not ask again until the token expires.

## 5. Install the packages and run the notebook (once per server)

1. In the file browser, open `4CM70---Team-Polar/src/` and open the notebook from there.
2. Add a temporary cell at the top and run it:

   ```python
   %pip install pandas openpyxl "ragraph[plot]"
   ```

   `%pip` installs into the notebook's own Python. The `[plot]` part matters: it installs Plotly, which the
   plots need.
3. **Kernel > Restart Kernel**, delete the temporary cell, then **Run > Run All Cells**.

If your server forgets installed packages after a restart, run the install cell again.

---

## 6. Every time you work

### 6.1 The routine

```bash
cd ~/4CM70---Team-Polar
git pull                                    # 1. always start with the latest version

# 2. work: edit and run the notebook, update the workbook (6.2), save everything

git status                                  # 3. see which files changed
git add src/DMS_notebook_initial.ipynb      # 4. add the files you changed (one 'git add' per file)
git commit -m "Short description of what you changed"
git pull                                    # 5. merge in anything others pushed in the meantime
git push                                    # 6. upload
```



Ground rules:
- Pull before you start, push as soon as you finish. Small, frequent commits cause fewer conflicts.
- Check `git status` before committing and add files by name, so checkpoint folders
  (`.ipynb_checkpoints/`) and personal scratch files don't end up in the repository.
- Never use `git push --force`: it can delete other people's work.

### 6.2 Editing the Excel workbook

JupyterLab cannot edit `.xlsx` files, and git cannot merge two versions of an Excel file. So:

1. Tell the group you are editing the workbook. **Only one person edits it at a time.**
2. In the terminal: `git pull`.
3. In the file browser, right-click the workbook > **Download**.
4. Edit it in Excel or LibreOffice and save it as `.xlsx` with **exactly the same name**
   (browsers sometimes add ` (1)` to downloads; remove that).
5. Upload it back into `src/`: drag it onto the file browser or use the **Upload** button, and choose
   **Overwrite**.
6. Run the notebook once to check that it still reads the workbook.
7. Commit and push straight away (section 6.1), then tell the group you are done.

### 6.3 Working on the notebook

- Don't edit the same notebook at the same time as someone else. For experiments, make your own copy
  (right-click > **Duplicate**, then rename it, e.g. `scratch_<yourname>.ipynb`).
- Before committing a notebook, run **Kernel > Restart Kernel and Clear Outputs of All Cells**, then save
  (Ctrl+S). The plot outputs are several MB and make conflicts much more likely; anyone can regenerate them with
  **Run All Cells**.

