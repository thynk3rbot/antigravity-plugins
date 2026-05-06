# Contributing a Plugin

## Who can contribute

Anyone. This is a public repo. You need a free GitHub account.

---

## Step 1 — Create a GitHub account

Go to **https://github.com** → Sign up. It's free.

---

## Step 2 — Fork this repo

Click the **Fork** button at the top-right of this page. This creates your own copy.

---

## Step 3 — Clone your fork

```bash
git clone https://github.com/YOUR-USERNAME/antigravity-plugins.git
cd antigravity-plugins
```

---

## Step 4 — Create your plugin folder

Copy the template:

```bash
cp -r plugins/_template plugins/your-plugin-name
```

**Naming rules:**
- Lowercase and hyphens only: `my-plugin` not `MyPlugin` or `my_plugin`
- Must be unique — check existing folders first
- One folder per plugin

---

## Step 5 — Fill in plugin.json

Open `plugins/your-plugin-name/plugin.json` and fill in every field.

```json
{
  "$schema": "kv-plugin-v1",
  "name": "your-plugin-name",
  "display_name": "Your Plugin Display Name",
  "description": "One sentence describing what this plugin does.",
  "version": "1.0.0",
  "author": "your-github-username",

  "run": {
    "cmd": "python server.py",
    "cwd": ".",
    "env_file": ".env",
    "language": "python",
    "requirements": "requirements.txt"
  },

  "port": 0,
  "health": {
    "endpoint": "/health",
    "interval_s": 30,
    "timeout_s": 5,
    "retries": 3
  },

  "infrastructure": {
    "requires": [],
    "docker_compose": null
  },

  "auto_start": false,
  "restart_policy": "on-failure",

  "menu": {
    "group": "Plugins",
    "icon": "🔌",
    "url": "",
    "actions": []
  }
}
```

| Field | What to put |
|-------|-------------|
| `name` | Matches your folder name exactly |
| `display_name` | Human-readable name shown in the UI |
| `description` | One plain sentence |
| `author` | Your GitHub username |
| `run.cmd` | Command that starts your plugin (`python server.py`, `node index.js`, etc.) |
| `run.language` | `python`, `node`, or `docker` |
| `port` | Port your plugin listens on. Ask in your PR if you need one assigned. |
| `infrastructure.requires` | Services your plugin depends on, e.g. `["mqtt"]`. Leave `[]` if none. |

---

## Step 6 — Write your README.md

Minimum required sections:

```markdown
# Plugin Name

What it does in 1-2 sentences.

## Prerequisites

What users need to install before running this.

## Setup

Step-by-step setup instructions.

## Configuration

Environment variables or config files. Never commit real values.

## How it works

Brief explanation.
```

---

## Step 7 — Commit and push

```bash
git checkout -b plugin/your-plugin-name
git add plugins/your-plugin-name/
git commit -m "feat: add your-plugin-name plugin"
git push origin plugin/your-plugin-name
```

---

## Step 8 — Open a pull request

Go to your fork on GitHub. Click **Compare & pull request**.

In the PR description include:
- What the plugin does
- What port it uses
- Any external services it depends on

The core team will review and merge.

---

## Rules

- Only add or edit files inside `plugins/your-plugin-name/`
- Do not commit `.env` files, API keys, passwords, or tokens
- One plugin per PR
- Do not modify another contributor's plugin without their permission
