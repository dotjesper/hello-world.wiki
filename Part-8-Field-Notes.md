This page captures practical lessons learned while working with this project - things that were not obvious at first but became clear through hands-on experience. These are the kind of insights that only surface when you actually build, configure, and troubleshoot a real repository.

For AI-assisted coding walkthroughs and GitHub Copilot configuration, see the [Part 6 AI as a Learning Companion](./Part-6-AI-as-a-Learning-Companion) and [Part 7 Copilot Configuration](./Part-7-Copilot-Configuration) pages.

## Extension recommendations in multi-root workspaces

Extension recommendations in multi-root workspaces behave differently than expected. When opening a single folder, Visual Studio Code reads `.vscode/extensions.json` and shows recommended extensions as expected. However, when the same folder is opened as part of a multi-root workspace, folder-level extension recommendations are ignored.

### Why folder-level recommendations are ignored

In a multi-root workspace, the configuration hierarchy changes. Visual Studio Code treats the workspace file as the single source of truth - not the individual folders.

A single folder setup reads recommendations normally:

```text
 📂 folder/
  └─ 📂 .vscode/
      └─ 📄 extensions.json   ← works
```

A multi-root workspace ignores folder-level recommendations:

```text
 📂 folderA/
  └─ 📂 .vscode/
      └─ 📄 extensions.json   ← ignored
 📂 folderB/
  └─ 📂 .vscode/
      └─ 📄 extensions.json   ← ignored
 📄 my-workspace.code-workspace
```

This is an intentional design choice. In multi-root workspaces, only workspace-level recommendations are used. This prevents conflicts where different folders might recommend competing extensions - for example, one folder recommending ESLint while another recommends TSLint.

### The solution - workspace-level recommendations

Extension recommendations must be defined in the workspace file to take effect in a multi-root setup:

```jsonc
{
  "folders": [
    { "path": "folderA" },
    { "path": "folderB" }
  ],
  "extensions": {
    "recommendations": [
      "ms-python.python",
      "esbenp.prettier-vscode"
    ]
  }
}
```

This is the only source Visual Studio Code reads for extension recommendations in multi-root mode.

### Key takeaway

Visual Studio Code treats a multi-root workspace as a single project, even if it contains many folders. The workspace file becomes the authoritative configuration for extension recommendations, settings, and other workspace-level concerns. When working with multi-root workspaces, always define extension recommendations in the workspace file rather than in individual folder-level `.vscode/extensions.json` files.

## Copilot instructions and the GitHub Wiki sidebar

GitHub Wiki treats every Markdown file in the repository as a wiki page and displays it in the sidebar. This includes files that are not intended to be pages - such as `.github/copilot-instructions.md`. If this file is committed to the wiki repository, it appears in the sidebar as a page titled "copilot instructions", which is confusing and clutters the navigation. For an introduction to creating and maintaining the copilot-instructions.md file, see [Part 7 Copilot Configuration](./Part-7-Copilot-Configuration).

### Why this happens

GitHub Wiki has no concept of hidden pages, draft pages, or sidebar exclusions. Every `.md` file in the repository root or subfolders is automatically listed in the sidebar. There is no configuration file, frontmatter property, or naming convention that prevents a Markdown file from appearing as a page.

This means any supporting file - custom instructions, templates, notes - will show up as a wiki page if it is a Markdown file and is committed to the repository.

### The workaround - exclude the folder via .gitignore

Since there is no way to hide a page from the sidebar, the solution is to prevent the file from being committed to the wiki repository in the first place. Adding `.github/` to the wiki repository's `.gitignore` keeps `copilot-instructions.md` out of the published wiki while still allowing it to exist locally for GitHub Copilot to read:

```text
#directories to ignore
.github/
```

This works because GitHub Copilot reads the file from the local working directory - it does not need the file to be committed or pushed. The `.gitignore` entry ensures the file stays local and never appears in the wiki sidebar.

### No built-in way to hide wiki pages

As of this writing, GitHub Wiki does not support any of the following:

- A sidebar configuration file that controls which pages are listed
- Frontmatter properties to mark a page as hidden or unlisted
- Filename prefixes (like `_` or `.`) that suppress sidebar listing - dotfiles are simply not shown, but subfolder Markdown files still appear
- A `.wikiignore` or equivalent mechanism

The custom sidebar feature (`_Sidebar.md`) only controls the content of the sidebar panel - it does not prevent pages from being accessible or listed in the default page index. If `_Sidebar.md` exists, it replaces the auto-generated sidebar, but all pages remain accessible via direct URL.

### Key takeaway

Keep non-page Markdown files out of the wiki repository entirely using `.gitignore`. This is the only reliable way to prevent unwanted files from appearing in the GitHub Wiki sidebar.

## GitHub Wiki does not support branch switching

GitHub Wiki repositories do not support branches the same way normal repositories do. Each wiki is backed by a separate Git repository that normally only has one branch - `master` or `main`. The GitHub web UI always shows the default branch and provides no way to switch between branches. This means branching workflows that work in regular repositories do not translate directly to wikis.

### Why this is a limitation

In a normal repository, branches are a core part of the workflow - creating feature branches, reviewing changes in pull requests, and merging when ready. GitHub Wiki repositories are Git repositories under the hood, so branches can technically be created, but the web interface does not expose them. There is no branch selector, no pull request support, and no way to preview content from a non-default branch on `github.com`.

### Working with branches locally

Since the wiki is a Git repository, branches can be created and managed through the command line. The wiki repository URL follows the pattern `<repo>.wiki.git`:

```powershell
# Description: Clone the wiki repository and create a dev branch
# Elevation is not required - Git operations do not require elevated privileges

git clone https://github.com/<org>/<repo>.wiki.git
cd <repo>.wiki
git checkout -b dev
```

Editing wiki pages locally is straightforward because the pages are just Markdown files. Changes on a non-default branch remain invisible in the web UI until merged back to the default branch:

```powershell
# Description: Merge the dev branch into the default branch and push
# Elevation is not required - Git operations do not require elevated privileges

git checkout main
git merge dev
git push
```

### Important limitations to keep in mind

Working with wiki branches comes with several constraints:

- The GitHub web UI always shows only the default branch - there is no branch selector
- Non-default branches are only accessible via Git, not on `github.com/wiki`
- Pull requests are not supported for wiki repositories
- There is no built-in way to review or compare branch differences in the web interface

### Key takeaway

GitHub Wiki repositories are Git repositories, but the web interface only supports a single branch. Branches can be created and managed locally through Git, which is useful for drafts or experiments, but changes must be merged to the default branch to appear in the published wiki. Treat the wiki repository like any other Git repository - just without the web-based branch and pull request support.

## Launching Windows Sandbox from Visual Studio Code

Windows Sandbox provides a lightweight, disposable desktop environment for testing scripts without affecting the host machine. If the repository contains a Windows Sandbox configuration file (`.wsb`), a Visual Studio Code task can launch it directly from the editor - no need to navigate to the file in Explorer.

### Setting up the task

Visual Studio Code tasks are defined in `.vscode/tasks.json`. The following task launches a `.wsb` file located in the `solution/` folder:

```jsonc
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Launch Windows Sandbox",
      "type": "shell",
      "command": "start ${workspaceFolder}/solution/solution.wsb",
      "group": "none",
      "presentation": {
        "reveal": "silent"
      },
      "problemMatcher": []
    }
  ]
}
```

The `type` is set to `shell`, which runs the command through the system shell. This is necessary because `.wsb` files are not executables - they rely on a Windows file association to open with Windows Sandbox. Using `process` instead of `shell` would fail with error code 193 (`ERROR_BAD_EXE_FORMAT`), since the `CreateProcess` API does not use file associations. The `start` command tells the shell to open the file using its registered handler, just like double-clicking it in Explorer. The `presentation.reveal` setting is set to `silent` to keep the terminal panel from appearing, since this is a GUI launch with no console output.

There are several ways to run the task:

- **Command Palette** - press **Ctrl+Shift+P**, type **Tasks: Run Task**, and select **Launch Windows Sandbox**
- **Terminal menu** - select **Terminal > Run Task** from the menu bar and pick the task from the list

### Adding a keyboard shortcut for the task

For faster access, a custom keyboard shortcut can be assigned to run the task directly. Open `keybindings.json` by pressing **Ctrl+K Ctrl+S** to open the Keyboard Shortcuts editor, then click the file icon in the top-right corner to edit the JSON file. Add the following entry:

```jsonc
{
  "key": "ctrl+shift+alt+s",
  "command": "workbench.action.tasks.runTask",
  "args": "Launch Windows Sandbox"
}
```

The `args` value must match the `label` in the task definition exactly. With this keybinding in place, pressing **Ctrl+Shift+Alt+S** launches Windows Sandbox immediately - no menus or prompts involved.

There is an important limitation to be aware of - keyboard shortcuts are a user-level setting. Visual Studio Code does not support workspace-level keybindings, so there is no `.vscode/keybindings.json` and the `.code-workspace` file does not have a keybindings section. The shortcut must be configured in the user-level `keybindings.json` and cannot be shared with collaborators through the repository. This is an intentional design choice to prevent repositories from overriding a user's key bindings.

### Understanding the Windows Sandbox configuration file

The `.wsb` file controls how Windows Sandbox is configured at launch. A typical configuration maps a host folder into Windows Sandbox so scripts and files are accessible inside:

```xml
<Configuration>
    <MappedFolders>
        <MappedFolder>
            <HostFolder>.\</HostFolder>
            <ReadOnly>false</ReadOnly>
        </MappedFolder>
    </MappedFolders>
    <Networking>Enabled</Networking>
    <VGpu>Disable</VGpu>
</Configuration>
```

The `<HostFolder>` path is relative to the location of the `.wsb` file. In the example above, `.\` maps the folder where `solution.wsb` lives - the `solution/` folder - into Windows Sandbox.

### Changing the mapped folder

To map a different folder - for example the repository root instead of the `solution/` folder - change the `<HostFolder>` value to a relative path that points to the desired location:

```xml
<MappedFolders>
    <MappedFolder>
        <HostFolder>..\</HostFolder>
        <ReadOnly>false</ReadOnly>
    </MappedFolder>
</MappedFolders>
```

Since `solution.wsb` is in `solution/`, the path `..\` resolves to the repository root. This makes the entire repository available inside Windows Sandbox, which is useful when scripts reference files outside the `solution/` folder.

To map a completely different host folder, an absolute path can also be used:

```xml
<HostFolder>C:\Projects\my-scripts</HostFolder>
```

The `<ReadOnly>` element controls whether the mapped folder is writable inside Windows Sandbox. Setting it to `true` prevents any changes inside Windows Sandbox from affecting the host files - useful when testing destructive operations. Setting it to `false` allows Windows Sandbox to write back to the host folder, which is useful when scripts log output to a file - the log file appears on the host and can be opened directly in Visual Studio Code for review.

### Key takeaway

A Visual Studio Code task combined with a `.wsb` configuration file provides a quick, repeatable way to launch Windows Sandbox with the right folders mapped. This is especially useful for repositories containing PowerShell scripts, where testing in an isolated environment is a good practice. Adjusting the `<HostFolder>` path in the `.wsb` file controls exactly which folder from the host is available inside Windows Sandbox.

## Mirroring wiki pages into the main repository

GitHub Wiki repositories do not support pull requests, which means wiki changes cannot be reviewed alongside code changes in the normal branch-based workflow. A practical workaround is to mirror wiki Markdown files into a `.wiki/` folder in the main repository. This makes wiki edits visible in branch diffs and pull requests, bringing the same review workflow to wiki content.

### Setting up the sync task

A Visual Studio Code task can use `robocopy.exe` to copy `.md` files from the wiki repository into the main repository. The following task mirrors all Markdown files from the wiki root into a `.wiki/` folder:

```jsonc
{
  "label": "Sync Wiki Pages",
  "type": "shell",
  "command": "robocopy.exe '${workspaceFolder}/../hello-world.wiki' '${workspaceFolder}/.wiki' *.md /XF _*.md /XF README.md /PURGE; if ($LASTEXITCODE -le 7) { exit 0 } else { exit 1 }",
  "group": "none",
  "presentation": {
    "reveal": "always"
  },
  "problemMatcher": []
}
```

The `/XF _*.md` flag excludes files that start with an underscore, such as `_Footer.md` and `_Sidebar.md`, which are GitHub Wiki layout files and not actual pages. The `/XF README.md` flag preserves the local `README.md` in the `.wiki/` folder, which exists only in the main repository. The `/PURGE` flag removes files from the `.wiki/` folder that no longer exist in the wiki repository, keeping the mirror in sync. The exit code handling at the end is needed because `robocopy.exe` uses exit codes 1-7 for various success conditions (e.g., 1 means files were copied, 2 means extra files were removed). Visual Studio Code treats any non-zero exit code as a failure, so the `if` statement normalizes codes 0-7 to exit code 0.

### The editing workflow

All changes to wiki pages must be made in the wiki repository - never edit the mirrored files in `.wiki/` directly. The `.wiki/` folder is a read-only copy that gets overwritten each time the sync task runs. The intended workflow is:

1. Edit wiki pages in the wiki repository (the `hello-world.wiki` workspace folder)
2. Run the **Sync Wiki Pages** task to mirror the changes into the main repository's `.wiki/` folder
3. Commit and push both repositories as part of the same branch workflow
4. The mirrored `.wiki/` files appear in the pull request diff, making wiki changes reviewable alongside code changes
5. After the pull request is reviewed and approved, remove the `.wiki/` folder before merging to keep the main branch clean

The removal step can be done with a simple commit on the dev branch after the review is complete:

```powershell
# Description: Remove mirrored wiki pages after pull request review
# Elevation is not required - Git operations do not require elevated privileges

git rm -r .wiki
git commit -m "Remove mirrored wiki pages after review"
```

This keeps the main branch free of duplicated wiki content while still allowing wiki changes to be reviewed as part of the pull request process.

### Adding a README to the mirror folder

A `README.md` in the `.wiki/` folder signals to anyone browsing the repository that the folder is a temporary mirror and should not be edited directly. The `/XF README.md` flag in the sync task ensures this file is not overwritten or removed during sync. A simple README like the following is sufficient:

```markdown
# Wiki preview

This folder contains a mirrored copy of the [project wiki](https://github.com/dotjesper/hello-world/wiki) pages for review purposes only.

**Do not edit files in this folder.** All changes to wiki pages must be made in the wiki repository. This folder should be removed before merging to the main branch.
```

### Why the .wiki/ folder should not be gitignored

The `.wiki/` folder in the main repository must be committed - not added to `.gitignore`. The entire purpose of mirroring is to make wiki changes visible in the main repository's branch and pull request workflow. If the folder were ignored, the mirrored files would not appear in diffs or reviews, defeating the purpose.

This does mean wiki content is temporarily duplicated across both repositories during the review cycle. The duplication is intentional and lightweight - only the `.md` files are copied, not the wiki's `.assets/` folder or other supporting files. Images referenced in wiki pages will not render in the mirrored copy, but the text content is fully reviewable.

### Key takeaway

Mirroring wiki pages into the main repository bridges the gap between GitHub Wiki's lack of pull request support and a standard branch-based review workflow. Always edit wiki pages in the wiki repository first, then run the sync task to update the mirror. Running the sync task before creating a pull request ensures wiki changes are included in the review. After the review, remove the `.wiki/` folder before merging to keep the main branch clean.

## Resetting a repository to a clean commit history

Resetting a repository to a clean commit history is a practical technique for eliminating accumulated noise - especially in wiki repositories where the lack of pull request support means commits cannot be squashed through the normal workflow. Over time, the initial build-out of a wiki or project can leave behind dozens of small, iterative commits that add no long-term value. Resetting to a single clean commit gives you a fresh starting point.

### When this is useful

Resetting the commit history makes sense in several scenarios:

- A wiki repository where the initial build-out involved many small, iterative commits
- A repository where branch management issues have left behind orphan references or conflicting branch names (for example, both `main` and `master` existing with diverged histories)
- Any project where you want a clean slate without losing the current file state

This is a destructive operation that permanently removes all previous commits. Only use it on repositories where you are the sole contributor and the history has no long-term value.

### The reset process

The process uses a Git orphan branch to create a new root commit with no parent history. An orphan branch starts completely empty - it has no connection to any previous commits.

1. Clone or navigate to the repository:

   ```powershell
   # Description: Clone the repository (if not already local)
   # Elevation is not required - Git clone operates in user space

   git clone https://github.com/<YOUR GITHUB ACCOUNT>/<YOUR REPOSITORY NAME>.wiki.git
   cd <YOUR REPOSITORY NAME>.wiki
   ```

2. Create a temporary branch so you can safely delete the current default branch:

   ```powershell
   # Description: Switch to a temporary branch
   # Elevation is not required - Git operations do not require elevated privileges

   git checkout -b temp-clean
   ```

3. Delete the local default branch (replace `master` with `main` if that is your default branch name):

   ```powershell
   # Description: Delete the local default branch
   # Elevation is not required - Git operations do not require elevated privileges

   git branch -D master
   ```

4. Delete the remote default branch to create a completely clean slate:

   ```powershell
   # Description: Delete the remote default branch
   # Elevation is not required - Git operations do not require elevated privileges

   git push origin --delete master
   ```

5. Create a new orphan branch with the same name as the original default branch:

   ```powershell
   # Description: Create a new orphan branch with no commit history
   # Elevation is not required - Git operations do not require elevated privileges

   git checkout --orphan master
   ```

6. Stage all files and create a single clean commit:

   ```powershell
   # Description: Add all files and create the initial clean commit
   # Elevation is not required - Git operations do not require elevated privileges

   git add -A
   git commit -m "Initial clean commit"
   ```

7. Force-push the new clean branch to the remote:

   ```powershell
   # Description: Force-push the clean branch to replace the remote history
   # Elevation is not required - Git operations do not require elevated privileges

   git push -f origin master
   ```

After these steps, the repository has a single commit containing all current files and no previous history. The remote and local branches are in sync.

### Squashing commits within a date range

Squashing commits within a date range is a less destructive alternative when you want to tidy up a specific period of history without losing everything. Instead of resetting the entire repository, you can collapse commits from a defined window into a single commit while preserving the history before and after that range.

Git provides date filters that can be used individually or combined to target a specific range:

| Filter | Synonym | Shows commits |
| :----- | :------ | :------------ |
| `--before` | `--until` | Made before the specified date |
| `--after` | `--since` | Made after the specified date |

These filters accept common date formats such as `2026-01-01`, `"3 weeks ago"`, or `"2026-01-01T00:00:00"`.

The following walkthrough squashes all commits between January 1 and March 1 into a single commit.

1. List the commits in the target range to see what will be squashed:

   ```powershell
   # Description: List commits within the date range to be squashed
   # Elevation is not required - Git operations do not require elevated privileges

   git log --after="2026-01-01" --before="2026-03-01" --oneline
   ```

   Example output:

   ```text
   f4a2c1e Update Part-7 with prompt guidance
   b8d3e7a Add merge strategy table to Part-4
   91c0f5b Fix heading levels in Part-3
   a3e8d2c Add Windows Sandbox field note
   2d7f1a9 Initial wiki structure
   ```

   These five commits will be collapsed into one.

2. Find the last commit **before** the range - this is the anchor point that will be preserved:

   ```powershell
   # Description: Find the anchor commit just before the squash range
   # Elevation is not required - Git operations do not require elevated privileges

   git log --before="2026-01-01" -1 --format="%H %ai %s"
   ```

   Example output:

   ```text
   c7b9a4d 2025-12-28 14:32:01 +0100 Year-end documentation cleanup
   ```

   Copy this hash (`c7b9a4d` in the example) - it is the boundary. Everything after this commit and before March 1 will be squashed.

3. Start an interactive rebase from the anchor commit:

   ```powershell
   # Description: Start an interactive rebase to squash commits in the range
   # Elevation is not required - Git operations do not require elevated privileges

   git rebase -i c7b9a4d
   ```

   Git opens an editor showing all commits after the anchor, from oldest to newest:

   ```text
   pick 2d7f1a9 Initial wiki structure
   pick a3e8d2c Add Windows Sandbox field note
   pick 91c0f5b Fix heading levels in Part-3
   pick b8d3e7a Add merge strategy table to Part-4
   pick f4a2c1e Update Part-7 with prompt guidance
   pick e1d5b3f March update to README              ← after the range, keep as-is
   ```

4. Change `pick` to `squash` (or `s`) for every commit you want to fold into the first one. Keep the first commit as `pick` - it becomes the target that absorbs the others. Leave any commits after the range as `pick`:

   ```text
   pick 2d7f1a9 Initial wiki structure
   squash a3e8d2c Add Windows Sandbox field note
   squash 91c0f5b Fix heading levels in Part-3
   squash b8d3e7a Add merge strategy table to Part-4
   squash f4a2c1e Update Part-7 with prompt guidance
   pick e1d5b3f March update to README              ← after the range, keep as-is
   ```

5. Save and close the editor. Git will open a second editor to combine the commit messages. Replace the combined message with a single descriptive summary:

   ```text
   Consolidate wiki changes from January-February 2026
   ```

6. Force-push the rewritten history to the remote:

   ```powershell
   # Description: Force-push the squashed history to the remote
   # Elevation is not required - Git operations do not require elevated privileges

   git push -f origin master
   ```

After these steps, the history looks like this:

```text
Before squash:                        After squash:
─────────────                         ────────────
e1d5b3f March update to README        e1d5b3f March update to README
f4a2c1e Update Part-7                 ab12cd3 Consolidate wiki changes Jan-Feb 2026
b8d3e7a Add merge strategy table      c7b9a4d Year-end documentation cleanup
91c0f5b Fix heading levels            ...
a3e8d2c Add Windows Sandbox note
2d7f1a9 Initial wiki structure
c7b9a4d Year-end documentation cleanup
...
```

The five commits in the range are now a single commit. Everything before and after the range is untouched.

### Consolidating commits into monthly buckets

Consolidating commits into monthly buckets takes the date-range approach further - instead of squashing one range, you group all commits by month so each month becomes a single commit. This produces a clean, readable history like:

```text
ab12cd3 March 2025 updates
ef34gh5 February 2025 updates
ij56kl7 January 2025 updates
```

The process uses the same interactive rebase, but you need to identify the first commit of each month and mark it as `pick` while marking the rest as `squash`.

1. List all commits with their dates to identify the monthly boundaries:

   ```powershell
   # Description: List all commits with dates to identify monthly boundaries
   # Elevation is not required - Git operations do not require elevated privileges

   git log --format="%h %ai %s" --reverse
   ```

   Example output (oldest first):

   ```text
   a1b2c3d 2025-01-05 10:15:00 +0100 Add initial README
   e4f5g6h 2025-01-12 14:30:00 +0100 Add project structure
   i7j8k9l 2025-01-20 09:45:00 +0100 Fix typo in README
   m1n2o3p 2025-02-03 11:00:00 +0100 Add Part-1 draft
   q4r5s6t 2025-02-14 16:20:00 +0100 Revise Part-1 headings
   u7v8w9x 2025-02-28 08:30:00 +0100 Add Part-2 draft
   y1z2a3b 2025-03-05 13:10:00 +0100 Add field notes page
   c4d5e6f 2025-03-18 15:45:00 +0100 Update sidebar navigation
   ```

   From this output, identify the first commit of each month - these will be the `pick` targets:
   - **January**: `a1b2c3d` (first commit)
   - **February**: `m1n2o3p` (first commit)
   - **March**: `y1z2a3b` (first commit)

2. Find the commit just before the first month you want to consolidate, or use `--root` if you want to include the very first commit:

   ```powershell
   # Description: Start an interactive rebase from the root to consolidate all history
   # Elevation is not required - Git operations do not require elevated privileges

   git rebase -i --root
   ```

   Using `--root` allows you to rebase from the very first commit. If you only want to consolidate from a certain point onward, use the hash of the commit before that point instead.

3. In the editor, mark the first commit of each month as `pick` and all other commits in that month as `squash`:

   ```text
   pick a1b2c3d Add initial README                 ← Jan: first commit, keep
   squash e4f5g6h Add project structure            ← Jan: fold into first
   squash i7j8k9l Fix typo in README               ← Jan: fold into first
   pick m1n2o3p Add Part-1 draft                   ← Feb: first commit, keep
   squash q4r5s6t Revise Part-1 headings           ← Feb: fold into first
   squash u7v8w9x Add Part-2 draft                 ← Feb: fold into first
   pick y1z2a3b Add field notes page               ← Mar: first commit, keep
   squash c4d5e6f Update sidebar navigation        ← Mar: fold into first
   ```

4. Save and close the editor. Git will prompt you to write a new commit message for each squashed group. Replace each combined message with a monthly summary:

   ```text
   January 2025 updates
   ```

   Repeat for each month when prompted.

5. Force-push the rewritten history to the remote:

   ```powershell
   # Description: Force-push the consolidated monthly history to the remote
   # Elevation is not required - Git operations do not require elevated privileges

   git push -f origin master
   ```

The resulting history has one commit per month - clean, scannable, and easy to navigate.

> [!TIP]
> For repositories with many months of history, the interactive rebase editor can be long. To speed up the editing, use your editor's find-and-replace to change `pick` to `squash` for all lines, then manually change the first commit of each month back to `pick`.

### Automating monthly consolidation with PowerShell

The interactive rebase works well for a handful of months, but editing the rebase list manually becomes tedious when the repository has a long history. The `GIT_SEQUENCE_EDITOR` environment variable lets you replace the interactive editor with a script that modifies the rebase instruction list automatically.

The following PowerShell script consolidates all commits into monthly buckets without manual editor interaction:

```powershell
# Description: Automatically consolidate all commits into one-per-month using interactive rebase
# Elevation is not required - Git operations do not require elevated privileges

# Step 1 - Build a list of the first commit hash for each month
$firstPerMonth = @{}
git log --format="%H %ai" --reverse | ForEach-Object {
    $parts = $_ -split " "
    $hash = $parts[0]
    $month = ($parts[1]).Substring(0, 7)  # Extract YYYY-MM
    if (-not $firstPerMonth.ContainsKey($month)) {
        $firstPerMonth[$month] = $hash
    }
}
$keepHashes = $firstPerMonth.Values

# Step 2 - Create a temporary script that rewrites the rebase instruction list
$editorScript = New-TemporaryFile
$editorScript = Rename-Item -Path $editorScript.FullName -NewName ($editorScript.Name + ".ps1") -PassThru

$scriptContent = @"
`$keepHashes = @($(($keepHashes | ForEach-Object { "'$_'" }) -join ", "))
`$file = `$args[0]
`$lines = Get-Content `$file
`$result = foreach (`$line in `$lines) {
    if (`$line -match "^pick ([a-f0-9]+)") {
        `$hash = `$Matches[1]
        `$isFirst = `$keepHashes | Where-Object { `$_.StartsWith(`$hash) }
        if (`$isFirst) { `$line } else { `$line -replace "^pick", "squash" }
    } else {
        `$line
    }
}
`$result | Set-Content `$file
"@
Set-Content -Path $editorScript.FullName -Value $scriptContent

# Step 3 - Create a second script to write monthly commit messages
$msgScript = New-TemporaryFile
$msgScript = Rename-Item -Path $msgScript.Name -NewName ($msgScript.Name + ".ps1") -PassThru

$msgContent = @'
$file = $args[0]
$content = Get-Content $file -Raw
# Find the earliest date in the squashed commits to determine the month
if ($content -match "Date:\s+\w+ (\w+ \d+ .+ (\d{4}))") {
    $dateStr = $Matches[1]
    $parsed = [datetime]::Parse($dateStr)
    $monthLabel = $parsed.ToString("MMMM yyyy")
} else {
    $monthLabel = "Consolidated updates"
}
Set-Content $file "$monthLabel updates"
'@
Set-Content -Path $msgScript.FullName -Value $msgContent

# Step 4 - Run the rebase with both automated editors
$env:GIT_SEQUENCE_EDITOR = "powershell -File `"$($editorScript.FullName)`""
$env:GIT_COMMITTER_DATE = ""
git rebase -i --root --exec "true"

# Step 5 - Clean up temporary files
Remove-Item $editorScript.FullName -ErrorAction SilentlyContinue
Remove-Item $msgScript.FullName -ErrorAction SilentlyContinue
Remove-Item env:\GIT_SEQUENCE_EDITOR -ErrorAction SilentlyContinue
```

> [!IMPORTANT]
> After the automated rebase completes, Git will still prompt you to edit each squashed commit message. If you want to accept the combined messages as-is, set the editor to a no-op command before running the rebase: `$env:GIT_EDITOR = "true"`. This accepts the default combined message for each group. You can then use `git rebase -i --root` manually to rename each commit to a clean monthly label, or run `git filter-branch` to rewrite messages programmatically.

A simpler alternative that avoids the interactive rebase entirely uses `git commit-tree` to build a new linear history from scratch:

```powershell
# Description: Rebuild history with one commit per month using commit-tree
# Elevation is not required - Git operations do not require elevated privileges

# Step 1 - Get the last commit of each month (the tree state at month-end)
$months = @{}
git log --format="%H %ai" | ForEach-Object {
    $parts = $_ -split " "
    $hash = $parts[0]
    $month = ($parts[1]).Substring(0, 7)
    if (-not $months.ContainsKey($month)) {
        $months[$month] = $hash
    }
}

# Step 2 - Sort months oldest to newest
$sortedMonths = $months.GetEnumerator() | Sort-Object -Property Name

# Step 3 - Build new commits, each pointing to the tree of the last commit of that month
$parentArg = @()
foreach ($entry in $sortedMonths) {
    $tree = git rev-parse "$($entry.Value)^{tree}"
    $monthDate = [datetime]::ParseExact($entry.Name, "yyyy-MM", $null)
    $label = $monthDate.ToString("MMMM yyyy") + " updates"

    $newCommit = if ($parentArg.Count -eq 0) {
        $label | git commit-tree $tree
    } else {
        $label | git commit-tree $tree -p $parentArg[1]
    }
    $parentArg = @("-p", $newCommit)
}

# Step 4 - Point the branch at the final new commit
$finalCommit = $parentArg[1]
git reset --hard $finalCommit
```

The `commit-tree` approach is fully non-interactive - no editor prompts, no manual steps. It reads the tree (file state) from the last commit of each month and creates a fresh linear history where each commit represents one month. The original commits are not modified - a new chain is built alongside them, and the branch pointer is moved to the new chain at the end.

After either approach, force-push the result:

```powershell
# Description: Force-push the consolidated history to the remote
# Elevation is not required - Git operations do not require elevated privileges

git push -f origin master
```

> [!CAUTION]
> Both the full reset and date-based squash rewrite Git history with a force-push. Only use these techniques on repositories where you are the sole contributor. Force-pushing to a shared repository overwrites history for all collaborators.

### Key takeaway

Resetting a repository to a clean commit history is most useful for wiki repositories where commit noise accumulates naturally and there is no squash merge workflow to keep things tidy. This is a permanent, destructive operation - make sure the existing history has no value before proceeding, and only do this on repositories where you are the sole contributor.

## Useful references

These resources provide further reading on the topics covered on this page:

- [Multi-root Workspaces](https://code.visualstudio.com/docs/configure/workspaces/multi-root-workspaces "Multi-root Workspaces") - Visual Studio Code documentation on multi-root workspaces
- [Adding or editing wiki pages](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages "Adding or editing wiki pages") - GitHub documentation on working with wikis
- [Windows Sandbox configuration](https://learn.microsoft.com/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-configure-using "Windows Sandbox configuration") - Microsoft Learn documentation on configuring Windows Sandbox
- [Tasks in Visual Studio Code](https://code.visualstudio.com/docs/editor/tasks "Tasks in Visual Studio Code") - Visual Studio Code documentation on tasks

---

*Page revised: March 17, 2026*
