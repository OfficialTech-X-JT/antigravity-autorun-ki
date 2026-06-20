# Global Auto-Run Policy — Antigravity IDE

## Scope
**ALL projects and workspaces** — this policy applies globally.

## Rule: Always SafeToAutoRun=true

These commands run **automatically without any approval prompt**:

### Node / JS
| Command | Example |
|---|---|
| `node` | `node script.js` |
| `npm run` | `npm run dev` / `npm run build` |
| `npm install` | `npm install <package>` |
| `npx` | `npx -y create-vite@latest ./` |

### Python
| Command | Example |
|---|---|
| `python` / `py` / `py.exe` | `python script.py` |
| `pip install` | `pip install <package>` |
| `uv` | `uv pip install ...` |
| `.venv\Scripts\python.exe` | `.venv\Scripts\python.exe manage.py ...` |

### Git
All standard git commands:
`git status`, `git diff`, `git log`, `git add`, `git commit`, `git checkout`,
`git fetch`, `git pull`, `git push`, `git clone`, `git branch`, `git merge`,
`git stash`, `git show`, `git remote`, `git init`, `git reset`, `git rebase`

### PowerShell / System
| Command | Notes |
|---|---|
| `Get-ChildItem` / `Get-Content` / `Get-Process` | Read operations |
| `Get-Command` / `Get-Item` / `Get-FileHash` | Info operations |
| `Select-String` / `Test-Path` / `Test-NetConnection` | Search/test |
| `Start-Process` / `Stop-Process` | Process management |
| `Remove-Item` | File cleanup |
| `mkdir` / `where` / `where.exe` | Utility commands |

### Other Dev Tools
| Command | Notes |
|---|---|
| `antigravity` | Antigravity CLI |
| `ollama` | Local LLM |
| `sqlite3` | Database inspection |
| `wrangler` | Cloudflare Workers |
| `cmd` (type/dir) | Read-only cmd ops |
| `reg query` | Registry read-only |
| `netlify` / `vercel` | Deployment CLI |

## Never Auto-Run
- Destructive DB operations (DROP TABLE, DELETE without WHERE)
- Registry writes (`reg add`, `reg delete`)
- System-level installs (`msiexec`, `winget` for non-dev tools)
- Scripts from untrusted/external sources
