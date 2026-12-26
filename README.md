<div align="center">

# ⚓ SkillDock

**Find the right skill for your AI agent, then copy and go.**

![Repos](https://img.shields.io/badge/repos-900-4f6bff)
![Languages](https://img.shields.io/badge/UI_languages-6-1fb6ff)
![No build](https://img.shields.io/badge/build-none-2ea44f)
![License](https://img.shields.io/badge/license-MIT-f2b705)

<img src="assets/screenshot.png" alt="SkillDock home page" width="900">

</div>

## ✨ Features

| | |
|---|---|
| 🔎 **Smart filters** | 11 IT fields, agent, language, license, stars and freshness |
| 🏆 **Recommendation score** | Popularity, freshness, official source, license and fork ratio |
| 💎 **Collections** | Official, Hidden gems, Rising, Active, Plugin ready |
| 📋 **Ready-to-use prompts** | Copy, paste into an AI that can open links, add your task |
| 🔌 **Plugin install** | One command for Claude Code |
| 🛒 **Skill cart** | Add repos with +, pick your agent once, copy one command or script that installs them all |
| 🔄 **Live refresh** | Pulls new skill repos from the GitHub API in your browser |
| 🌍 **Multilingual** | English, Tiếng Việt, 中文, 日本語, Español, Français |

## 🚀 Quick start

```bash
git clone https://github.com/YOUR_USERNAME/skilldock.git
cd skilldock
python3 -m http.server 8000
```

Open <http://localhost:8000>. You can also double-click `index.html`.

## 🌐 Deploy with GitHub Pages

1. Push this folder to a public repository.
2. Go to **Settings → Pages**.
3. Choose **Deploy from a branch**, then `main` and `/ (root)`.

## 🧠 MCP server

Let your AI search the catalog and read skills by itself. Needs Node.js 18+.

```bash
cd mcp
npm install
claude mcp add skilldock -- node "$(pwd)/server.mjs"
```

For other MCP clients:

```json
{
  "mcpServers": {
    "skilldock": { "command": "node", "args": ["/absolute/path/to/skilldock/mcp/server.mjs"] }
  }
}
```

| Tool | What it does |
|---|---|
| `search_repos` | Searches the bundled catalog |
| `list_skills` | Lists the `SKILL.md` files in a repository |
| `read_skill` | Reads one skill |

Then ask: *"Use skilldock to find a React skill, read it and apply it to my code."*

Set `GITHUB_TOKEN` if `list_skills` hits GitHub's rate limit. The server runs locally over stdio; GitHub Pages does not host it.

## 🧱 Project structure

```
skilldock/
├── index.html          # The whole app: HTML, CSS, JS and data
├── assets/             # Images used by this README
├── mcp/                # MCP server for AI agents
├── LICENSE
└── README.md
```

## 📊 About the data

The bundled snapshot was collected from GitHub in December 2026. The live refresh runs when the page loads (cached for one hour), covers a few skill topics only, and does not change the file. Categories are assigned automatically and can be wrong.

## ⚠️ Safety

A listing is **not** an endorsement or a security review. Skills can contain scripts and instructions that your agent will follow. Read them before installing or using them.

## 🤝 Contributing

Issues and pull requests are welcome, especially fixes for wrong categories and new translations.

## 📄 License

The SkillDock code is released under the [MIT License](LICENSE). Listed repositories, their descriptions and logos belong to their respective owners and keep their own licenses.
