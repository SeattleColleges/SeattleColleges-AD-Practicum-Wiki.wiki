# Installation & Configuration Guide

This guide provides the necessary steps to install Git and set up your primary Integrated Development Environment (IDE). Follow these steps to prepare your local development environment.

---

## 1. Install Git

Git is required for all version control operations.

| Operating System | Installation Guide | Notes |
| :--- | :--- | :--- |
| **Windows** | https://git-scm.com/download/win | Use default installer settings. |
| **macOS** | `brew install git` | Requires Homebrew. Git may prompt for installation via Xcode Tools. |
| **Linux (Debian/Ubuntu)** | `sudo apt update && sudo apt install git` | Use your distro’s package manager (`apt`, `dnf`, `yum`). |

---

## 2. Set Up Your IDE

Below are the recommended and supported IDEs for the practicum. Each IDE includes a collapsible setup guide for installation, Git configuration, and recommended plugins.

---

## Visual Studio Code (Recommended)

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/9a/Visual_Studio_Code_1.35_icon.svg/2048px-Visual_Studio_Code_1.35_icon.svg.png" alt="VS Code Icon" width="60" />

<details>
  <summary><strong>View VS Code Setup</strong></summary>
  <br />

  ### Installation
  - Download: <a href="https://code.visualstudio.com/" target="_blank">https://code.visualstudio.com/</a>
  - Install using default options (recommended for class).

  ### Git Integration
  - VS Code automatically detects your Git installation.
  - Open the **Source Control** panel to see Git status.
  - No additional configuration required.

  ### Recommended Extensions
  - **Prettier – Code Formatter**
  - **ESLint**
  - **GitLens — Git supercharged**
  - **Python Extension Pack** (if needed)
  - **Markdown All-in-One**
</details>

---

## WebStorm

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/c0/WebStorm_Icon.svg/2048px-WebStorm_Icon.svg.png" alt="WebStorm Icon" width="60" />

<details>
  <summary><strong>View WebStorm Setup</strong></summary>
  <br />

  ### Installation
  - Download: <a href="https://www.jetbrains.com/webstorm/download/" target="_blank">https://www.jetbrains.com/webstorm/download/</a>

  ### Git Integration
  - Open **File → Settings → Version Control → Git**
  - Ensure Git executable path is detected (e.g., `git`)
  - Click **Test** to verify
  - When opening a project, choose **Enable Git Integration** if prompted

  ### Recommended Plugins
  - **Prettier**
  - **ESLint**
  - **GitToolBox**
  - **Markdown** (built-in)

</details>

---

## Android Studio

<img src="https://uxwing.com/wp-content/themes/uxwing/download/brands-and-social-media/android-studio-icon.png" alt="Android Studio Icon" width="60" />

<details>
  <summary><strong>View Android Studio Setup</strong></summary>
  <br />

  ### Installation
  - Download: <a href="https://developer.android.com/studio" target="_blank">https://developer.android.com/studio</a>
  - Install with Android SDK & recommended components.

  ### Git Integration
  - Open **File → Settings → Version Control → Git**
  - Verify Git path is correct
  - Click **Test**
  - Attach Git to a project via:
    - **VCS → Enable Version Control Integration → Git**

  ### Recommended Plugins
  - **GitToolBox**
  - **CodeGlance**
  - **Prettier** (if applicable)
  - **Kotlin** (built-in)

</details>


---

## 3. Configure Git Usernames, SSH Keys, and Workspace Settings

These steps are required before starting work in any repository.  
To reduce visual clutter, each section below is collapsible.

---

## A. Set Your Git Username & Email

<details>
  <summary><strong>View Git Username & Email Setup</strong></summary>
  <br />

  ### Configure Your Identity  
  Use the name and email associated with your GitHub account:

  ```bash
  git config --global user.name "Your Name"
  git config --global user.email "your-email@example.com"
```

Verify:

```bash
git config --global --list
```

</details>

## B. Generate and Add an SSH Key
<details>
 <summary><strong>View SSH Key Setup</strong></summary>
 <br />

1. Create SSH Key

```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
```

When prompted, press Enter to accept the default file location.

2. Start SSH agent

```bash
eval "$(ssh-agent -s)"
```

3. Add your key

```bash
ssh-add ~/.ssh/id_ed25519
```
4. Add your public key to Github

```bash
cat ~/.ssh/id_ed25519.pub
```

* Add at: https://github.com/settings/ssh/new
* Give it a recognizable name (e.g., “Laptop Key”)

5. Test Your Github Connection

```bash
ssh -T git@github.com
```

</details>

## C. Configure Global Workspace Settings
<details>
 <summary><strong>View Workspace Settings</strong></summary>
 <br />

1. Set Your Default Git Editor
VS Code:

```bash
git config --global core.editor "code --wait"
```

Webstorm:

```
git config --global core.editor "webstorm --wait"
```

2. Recommended Git defaults

```bash
git config --global pull.rebase false
git config --global init.defaultBranch main
```

Windows Line Endings:

```bash
git config --global core.autocrlf true
```

macOS/Linux Line Endings:

```bash
git config --global core.autocrlf input
```

3. Enable colored Git output

```bash
git config --global color.ui auto
```
</details>
