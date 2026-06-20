# 🤖 Antigravity IDE — Global Auto-Run Knowledge Item

A **Knowledge Item (KI)** for [Antigravity IDE](https://antigravity.ai) that automatically approves standard development commands — so long-running agent tasks never get stuck waiting for a permission prompt when you step away.

---

## 🚨 The Problem

When you start a long task in Antigravity IDE and step away, the agent stops mid-way asking:

```
Allow running this command?
> node script.js
  1. Yes, allow this time
  2. No
```

This blocks the entire task until you manually approve — defeating the purpose of autonomous agents.

---

## ✅ The Solution: Knowledge Item (KI)

A **Knowledge Item** is Antigravity's memory system. It loads context/rules automatically at the start of every conversation. This KI tells the agent:

> *"These standard development commands are trusted — run them automatically without asking for approval."*

---

## 📁 File Structure

```
antigravity-autorun-ki/
├── README.md                        ← This file
├── metadata.json                    ← KI metadata (summary loaded by agent)
├── timestamps.json                  ← KI access tracking
└── artifacts/
    └── autorun_policy.md            ← Detailed policy rules
```

---

## 🛠️ Installation

1. **Copy the folder** into your Antigravity IDE knowledge directory:

   ```
   C:\Users\<YourUsername>\.gemini\antigravity-ide\knowledge\global-autorun-policy\
   ```

2. **That's it.** Antigravity IDE automatically loads all KIs from the `knowledge/` folder at the start of each conversation.

---

## 📋 What Commands Are Auto-Approved

### JavaScript / Node.js
| Command | Examples |
|---|---|
| `node` | `node script.js`, `node server.js` |
| `npm run` | `npm run dev`, `npm run build`, `npm run test` |
| `npm install` | `npm install`, `npm install <package>` |
| `npx` | `npx -y create-vite@latest ./` |

### Python
| Command | Examples |
|---|---|
| `python` / `py` | `python script.py` |
| `pip install` | `pip install -r requirements.txt` |
| `uv` | `uv pip install <package>` |
| `.venv\Scripts\python.exe` | Django management commands |

### Git
All standard git operations:
```
git status   git diff     git log      git add      git commit
git checkout git fetch    git pull     git push     git clone
git branch   git merge    git stash    git show     git remote
git init     git reset    git rebase   git tag
```

### PowerShell / Windows
| Command | Purpose |
|---|---|
| `Get-ChildItem`, `Get-Content` | File/directory listing |
| `Get-Process`, `Get-Command` | System info |
| `Get-Item`, `Get-FileHash` | File metadata |
| `Select-String`, `Test-Path` | Search & test |
| `Test-NetConnection` | Network testing |
| `Start-Process`, `Stop-Process` | Process management |
| `Remove-Item`, `mkdir`, `where` | File operations |

### Other Dev Tools
| Command | Purpose |
|---|---|
| `antigravity` | Antigravity IDE CLI |
| `ollama` | Local LLM inference |
| `sqlite3` | Database inspection |
| `wrangler` | Cloudflare Workers CLI |
| `netlify` / `vercel` | Deployment CLIs |
| `cmd` (type/dir) | Read-only CMD ops |
| `reg query` | Registry read-only |

---

## 🚫 What's NOT Auto-Approved

These always require manual approval:

- Destructive database operations (`DROP TABLE`, `DELETE` without `WHERE`)
- Registry writes (`reg add`, `reg delete`)
- System-level software installs (`winget`, `msiexec`)
- Scripts from untrusted/external sources
- Any command that modifies system configuration

---

## 🧠 How Knowledge Items Work

```
Conversation Start
       │
       ▼
Antigravity loads all KIs from:
  ~/.gemini/antigravity-ide/knowledge/
       │
       ▼
KI summaries injected into agent context
       │
       ▼
Agent follows KI rules throughout conversation
(including SafeToAutoRun decisions)
```

### KI vs Skill vs MCP

| Type | What it is | Use case |
|---|---|---|
| **Knowledge Item (KI)** | Persistent memory/rules | Agent behavior policies, context |
| **Skill** | Step-by-step instruction set | Repeatable workflows |
| **MCP** | External tool server | Browser control, file system, APIs |
| **Plugin** | Bundle of Skills + MCPs | Domain-specific capability packs |

---

## 📄 License

MIT — free to use, modify, and share.

---

## 🤝 Contributing

Found a command that should be auto-approved? Open an issue or PR with:
1. The command
2. Why it's safe to auto-run
3. Example usage
