This page outlines recommended habits, tools, and workflow patterns to help you work efficiently with Git, VS Code, WebStorm, Android Studio, and the command line. These practices ensure code quality, reduce errors, and support smooth collaboration across our practicum teams.

## Quick Navigation
- [1. Useful IDE Extensions & Plugins](Best-Practices#1-useful-ide-extensions--plugins)
- [2. Recommended Keyboard Shortcuts](Best-Practices#2-recommended-keyboard-shortcuts)
- [3. Command Line Workflow Tips](Best-Practices#3-command-line-workflow-tips)
- [4. Structuring Local Project Folders](Best-Practices#4-structuring-local-project-folders)
---

## 1. Useful IDE Extensions & Plugins

Below are recommended extensions for all developers, followed by IDE-specific suggestions.  
Click each section to expand.

---

<details>
  <summary><strong>View Recommended for All Developers</strong></summary>
  <br />

  - **Prettier – Code Formatter**  
    Ensures consistent formatting across the entire team.

  - **ESLint**  
    Enforces coding standards and prevents common JavaScript/TypeScript errors.

  - **EditorConfig**  
    Ensures consistent spacing, indentation, and line endings across editors.

  - **GitLens**  
    Helpful Git history, blame, and diff enhancements inside your IDE.

  - **Markdown All-in-One**  
    Enhances README/wiki creation and formatting.

  - **Path Intellisense**  
    Auto-completes file paths inside your project.

</details>

---

<details>
  <summary><strong>View VS Code–Specific</strong></summary>
  <br />

  - **Error Lens**  
    Shows errors/warnings directly inline instead of only in the Problems panel.

  - **Thunder Client**  
    Lightweight REST API client inside VS Code (great alternative to Postman).

  - **Bracket Pair Colorizer 2**  
    Colorizes matching brackets for better readability.

  - **Peacock**  
    Helps differentiate VS Code windows by color (useful for multiple repos).

  - **Docker** (if applicable)  
    Integrates Docker container management inside VS Code.

</details>

---

<details>
  <summary><strong>View WebStorm–Specific</strong></summary>
  <br />

  - **GitToolBox**  
    Adds status indicators, inline blame, and enhanced Git UI support.

  - **CodeGlance**  
    Adds a minimap for navigating large files.

  - **Rainbow Brackets**  
    Colorizes nested bracket structures.

  - **JS Toolbox**  
    Additional code-quality helpers for JS/TS.

  - **Styled Components Plugin** (if applicable)  
    Enables syntax highlighting inside styled-components.

</details>

---

<details>
  <summary><strong>View Android Studio–Specific</strong></summary>
  <br />

  - **Kotlin Plugin** (built-in)  
    Required for Android/Kotlin development.

  - **ADB Idea**  
    One-click options for common Android Debug Bridge commands.

  - **GitToolBox**  
    Enhances Git visibility and commit workflows.

  - **CodeGlance**  
    Adds a minimap for large files.

  - **JSON to Kotlin / JSON Converter**  
    Useful for Android API integration.

</details>

---


---

## 2. Recommended Keyboard Shortcuts

Below are the most commonly used shortcuts across IDEs, organized into sections for clarity.

---

## Universal Shortcuts

| Shortcut | Action |
| :------- | :------ |
| `Ctrl + P` / `Cmd + P` | Quick file search |
| `Ctrl + Shift + P` / `Cmd + Shift + P` | Command palette |
| `Ctrl + /` | Toggle line comment |
| `Ctrl + Shift + /` | Block comment |
| `Ctrl + B` / `Cmd + B` | Go to definition |
| `Ctrl + Shift + O` | View symbols in file |
| `Ctrl + Shift + F` | Search entire project |

---

## Git-Specific Shortcuts (IDE-based)

| Shortcut | Action |
| :------- | :------ |
| `Ctrl + Shift + G` (VS Code) | Open Git panel |
| `Alt + 9` (WebStorm) | Open Version Control |
| `Ctrl + K` / `Cmd + K` | Stage changes (IDE-dependent) |
| `Ctrl + Enter` | Commit changes |
| `Ctrl + Shift + K` / `Cmd + Shift + K` | Push commits |

---

## Android Studio Shortcuts

| Shortcut | Action |
| :------- | :------ |
| `Shift + Shift` | Search Everywhere |
| `Ctrl + Alt + L` | Reformat code |
| `Ctrl + Alt + O` | Optimize imports |
| `Ctrl + B` | Go to definition |
| `Ctrl + E` | Recent files |
| `Alt + Enter` | Quick fix suggestions |

---

## 3. Command Line Workflow Tips

These CLI best practices help you work safely and efficiently with Git, avoid merge conflicts, and maintain clean commit history.

---

<details>
  <summary><strong>View Core Git Commands (You Should Know by Heart)</strong></summary>
  <br />

  These are the essential daily-use Git commands:

  ```bash
  git status
  git add .
  git commit -m "message"
  git pull
  git push
  ```

</details>

---

<details>
  <summary><strong>View Safe & Clean Git Workflow Pattern</strong></summary>
  <br />

  ### Recommended Daily Workflow

  1. **Always pull before working**
     ```bash
     git pull
     ```

  2. **Create a branch for each task**
     ```bash
     git checkout -b feature/your-task-name
     ```

  3. **Commit small, readable chunks**
     ```bash
     git add .
     git commit -m "Implement API call for user data"
     ```

  4. **Push your branch often**
     ```bash
     git push --set-upstream origin feature/your-task-name
     ```

  5. **Open a Draft PR** early to track your work.

</details>

---

<details>
  <summary><strong>View Helpful Quality-of-Life Commands</strong></summary>
  <br />

  ### Check logs and recent changes
  ```bash
  git log --oneline
  git log --graph --decorate --all
  ```

  ### Inspect changes
  ```bash
  git diff
  git diff --staged
  ```

  ### See who changed a line
  ```bash
  git blame <file>
  ```

  ### Discard unstaged edits to one tracked file

  Run `git diff -- README.md` to see which edits would be lost. To discard them, run the following command.

  ```bash
  git restore -- README.md
  ```

  This copies the indexed version of `README.md` into the working tree, overwriting unstaged edits. Any staged changes stay staged.

  ### Temporarily store work-in-progress
  ```bash
  git status --short
  git stash push --include-untracked -m "Pause onboarding edits"
  git stash list
  ```

  Choose the entry by its message. Inspect it with `git stash show --patch --include-untracked 'stash@{0}'`, substituting its current selector. To resume, `git stash apply --index 'stash@{0}'` attempts to restore the edits and their staging state while keeping the entry. Check both diffs and the restored files before dropping it. If application fails, keep the entry and inspect any partial changes.

  The example includes untracked files and leaves ignored files on disk. Stashes stay local when you push a branch or clone on another computer. See the [Git stash manual](https://git-scm.com/docs/git-stash).

</details>

---

<details>
  <summary><strong>View Fixing Common Git Issues</strong></summary>
  <br />

  ### Abort a merge gone wrong
  ```bash
  git merge --abort
  ```

  ### Uncommit the latest commit (but keep changes)
  ```bash
  git reset --soft HEAD~1
  ```

  ### Unstage a file and keep its working-tree contents

  ```bash
  git restore --staged -- README.md
  ```

  This restores the index entry from `HEAD` and leaves the file on disk alone. If the staged version differs from the working file and you need both, save the staged version first. Unstaging creates no separate backup.

  See the [Git restore manual](https://git-scm.com/docs/git-restore) for the default sources and destinations.

  ### If your branch diverged
  ```bash
  git pull --rebase
  ```

  ### Inspect conflicts
  ```bash
  git status
  git diff
  ```

</details>

---

## 4. Structuring Local Project Folders

A clean workspace prevents confusion, avoids duplicate clones, and makes navigating between practicum repos far easier. Below is a recommended folder organization that aligns with how most students work.

---

<details>
  <summary><strong>View Recommended Folder Structure</strong></summary>
  <br />

  A clean school-focused structure might look like:

  ```
  E:/
    Academics/
      NSC_Dev_Repos/
        GeekGirlCon/
        NSC_Events/
        SeattleColleges_AD_Website/
      Mobile-App-Project/
      Web-Fundamentals/
      Data-Analysis-Labs/
      Cloud-Computing/
      NSC_Class_Notes/
      NSC_Archived/
  ```

  Or, on macOS/Linux:

  ```
  ~/Documents/
    NSC_Dev_Repos/
      GeekGirlCon/
      NSC_Events/
      SeattleColleges_AD_Website/
      Mobile-App-Project/
      Web-Fundamentals/
      Data-Science-Labs/
      Cloud-Computing/
    NSC_Class_Notes/
    NSC_Archived/
  ```

  ### Why this format works
  - Groups all **school-related repos** together  
  - Keeps your workspace consistent across classes  
  - Makes it easy for instructors and TAs to follow your setup  
  - Prevents “where did I clone this?” issues  
  - Scales well as you take more classes  

</details>

---

<details>
  <summary><strong>View Best Practices for Folder Organization</strong></summary>
  <br />

  ### Do:
  - Keep **ALL school repos** inside one root folder (e.g., `NSC_Dev_Repos`)  
  - Use clear names for each repo or assignment  
  - Keep folder depth shallow  
  - Separate personal and school work  
  - Archive old quarters so your current quarter stays clean  

  ### Don’t:
  - Scatter repos across Desktop, Downloads, and Documents  
  - Keep multiple clones of the same repo  
  - Rename a cloned repo folder manually (breaks Git remotes)  
  - Nest repos inside each other (causes Git to break)  

</details>

---

<details>
  <summary><strong>View Tips for Managing Multiple Repos</strong></summary>
  <br />

  ### VS Code Workspaces
  Create a workspace file to organize multiple class repos:

  ```json
  {
    "folders": [
      { "path": "GeekGirlCon" },
      { "path": "Mobile-App-Project" },
      { "path": "Web-Fundamentals" }
    ]
  }
  ```

  ### WebStorm
  - Use the **Projects** panel to pin each repo  
  - Avoid opening the entire parent folder as a project  
    (JetBrains tools don’t like nested .git directories)

  ### Android Studio
  - Each Android project should be in its own folder  
  - Avoid nested folder levels (Gradle performance suffers)  

</details>

---

<details>
  <summary><strong>View Folder Hygiene & Maintenance Tips</strong></summary>
  <br />

  ### Weekly Cleanup Recommendations
  - Delete unused clones  
  - Clear local branches you no longer need  
    ```bash
    git branch -d <branch>
    ```
  - Archive previous-quarter repos into an `NSC_Archived` folder  

  ### If switching machines:
  - NEVER copy repo folders manually between computers  
  - ALWAYS re-clone from GitHub:
    ```bash
    git clone <repo-url>
    ```

  ### Good Long-Term Habits
  - Keep class repos and personal repos in separate top-level folders  
  - Give repos meaningful names that match the project  
  - Use cloud storage backups for your workspace folder (OneDrive, Google Drive, etc.)  

</details>

