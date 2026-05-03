# 🛠️ Zed Practical Examples - လက်တွေ့ ဥပမာများ

---

## ဥပမာ ၁ - Python Project Setup

### Step 1: Project ဖွင့်ခြင်း
```bash
mkdir my-python-project
cd my-python-project
zed .
```

### Step 2: Python Extension တပ်ဆင်ခြင်း
`Cmd+Shift+X` → "Python" ရှာပါ → Install

### Step 3: Settings
`.zed/settings.json` ဖန်တီးပါ:
```json
{
  "languages": {
    "Python": {
      "tab_size": 4,
      "formatter": {
        "language_server": { "name": "ruff" }
      },
      "format_on_save": "on"
    }
  },
  "terminal": {
    "detect_venv": {
      "on": {
        "directories": [".venv", "venv"]
      }
    }
  }
}
```

### Step 4: Tasks
`.zed/tasks.json` ဖန်တီးပါ:
```json
[
  {
    "label": "Run Python",
    "command": "python",
    "args": ["$ZED_FILE"]
  },
  {
    "label": "Run pytest",
    "command": "pytest",
    "args": ["$ZED_FILE", "-v"]
  },
  {
    "label": "Install requirements",
    "command": "pip",
    "args": ["install", "-r", "requirements.txt"]
  }
]
```

### Step 5: Snippets
`~/.config/zed/snippets/python.json` ဖန်တီးပါ:
```json
{
  "Main Function": {
    "prefix": "main",
    "body": [
      "def main():",
      "    $0",
      "",
      "",
      "if __name__ == \"__main__\":",
      "    main()"
    ]
  },
  "Try Except": {
    "prefix": "try",
    "body": [
      "try:",
      "    $1",
      "except ${2:Exception} as e:",
      "    $0"
    ]
  }
}
```

---

## ဥပမာ ၂ - JavaScript/TypeScript Project

### Settings
```json
{
  "languages": {
    "JavaScript": {
      "tab_size": 2,
      "formatter": {
        "language_server": { "name": "prettier" }
      }
    },
    "TypeScript": {
      "tab_size": 2,
      "formatter": {
        "language_server": { "name": "prettier" }
      }
    }
  }
}
```

### Tasks
```json
[
  {
    "label": "npm start",
    "command": "npm",
    "args": ["start"]
  },
  {
    "label": "npm test",
    "command": "npm",
    "args": ["test"]
  },
  {
    "label": "npm run build",
    "command": "npm",
    "args": ["run", "build"]
  },
  {
    "label": "Run with Node",
    "command": "node",
    "args": ["$ZED_FILE"]
  }
]
```

### Snippets
```json
{
  "Arrow Function": {
    "prefix": "af",
    "body": [
      "const ${1:name} = (${2:params}) => {",
      "  $0",
      "};"
    ]
  },
  "React Component": {
    "prefix": "rfc",
    "body": [
      "import React from 'react';",
      "",
      "const ${1:Component} = () => {",
      "  return (",
      "    <div>",
      "      $0",
      "    </div>",
      "  );",
      "};",
      "",
      "export default ${1:Component};"
    ]
  },
  "UseState": {
    "prefix": "us",
    "body": [
      "const [${1:state}, set${1/(.*)/${1:/capitalize}/}] = useState(${2:initialValue});"
    ]
  }
}
```

---

## ဥပမာ ၃ - Go Project

### Settings
```json
{
  "languages": {
    "Go": {
      "tab_size": 4,
      "hard_tabs": true,
      "formatter": {
        "language_server": { "name": "gopls" }
      }
    }
  }
}
```

### Tasks
```json
[
  {
    "label": "Go run",
    "command": "go",
    "args": ["run", "."]
  },
  {
    "label": "Go test",
    "command": "go",
    "args": ["test", "./..."]
  },
  {
    "label": "Go build",
    "command": "go",
    "args": ["build", "-o", "bin/app"]
  },
  {
    "label": "Go vet",
    "command": "go",
    "args": ["vet", "./..."]
  }
]
```

---

## ဥပမာ ၄ - Rust Project

### Settings
```json
{
  "languages": {
    "Rust": {
      "tab_size": 4,
      "formatter": {
        "language_server": { "name": "rust-analyzer" }
      }
    }
  }
}
```

### Tasks
```json
[
  {
    "label": "Cargo run",
    "command": "cargo",
    "args": ["run"]
  },
  {
    "label": "Cargo test",
    "command": "cargo",
    "args": ["test"]
  },
  {
    "label": "Cargo build",
    "command": "cargo",
    "args": ["build", "--release"]
  },
  {
    "label": "Cargo clippy",
    "command": "cargo",
    "args": ["clippy"]
  },
  {
    "label": "Cargo fmt",
    "command": "cargo",
    "args": ["fmt"]
  }
]
```

---

## ဥပမာ ၅ - Full-Stack Web Project

### Project Structure
```
my-app/
├── .zed/
│   ├── settings.json
│   └── tasks.json
├── frontend/
│   └── ...
├── backend/
│   └── ...
└── README.md
```

### Settings
```json
{
  "languages": {
    "JavaScript": { "tab_size": 2 },
    "TypeScript": { "tab_size": 2 },
    "Python": { "tab_size": 4 }
  },
  "terminal": {
    "working_directory": "current_project_directory"
  }
}
```

### Tasks
```json
[
  {
    "label": "Frontend dev",
    "command": "npm",
    "args": ["run", "dev"],
    "cwd": "frontend"
  },
  {
    "label": "Backend dev",
    "command": "python",
    "args": ["manage.py", "runserver"],
    "cwd": "backend"
  },
  {
    "label": "Docker up",
    "command": "docker-compose",
    "args": ["up", "-d"]
  },
  {
    "label": "Docker down",
    "command": "docker-compose",
    "args": ["down"]
  }
]
```

---

## ဥပမာ ၆ - Custom Keybindings

### keymap.json
```json
[
  {
    "bindings": {
      "alt-r": ["task::Spawn", { "task_name": "Cargo run" }],
      "alt-t": ["task::Spawn", { "task_name": "Cargo test" }],
      "ctrl-shift-l": "editor::SelectAllMatches"
    }
  },
  {
    "context": "Editor && vim_mode == insert",
    "bindings": {
      "j k": ["workspace::SendKeystrokes", "escape"]
    }
  }
]
```

---

## ဥပမာ ၇ - AI Workflow

### Commit Message Generation
1. Git Panel ဖွင့်ပါ
2. Commit message editor ထဲတွင် `Alt+Tab` / `Alt+L` နှိပ်ပါ
3. AI က commit message ဖန်တီးပေးပါမည်

### Inline Code Transformation
1. ကုဒ် select လုပ်ပါ
2. `Cmd+Enter` / `Ctrl+Enter` နှိပ်ပါ
3. Instruction ရိုက်ပါ: "add error handling"
4. AI က ကုဒ်ကို ပြင်ဆင်ပေးပါမည်

### Code Explanation
1. ကုဒ် select လုပ်ပါ
2. Agent Panel ဖွင့်ပါ (`Cmd+Shift+A`)
3. "explain this code" ဟု မေးပါ

---

## ဥပမာ ၈ - Git Workflow

### Daily Git Workflow
```
1. git: fetch           → Remote changes ဆွဲပါ
2. git: pull            → Changes ဆွဲယူပါ
3. ကုဒ်ပြင်ပါ
4. git: diff            → Changes ကြည့်ပါ
5. git: stage all       → Stage လုပ်ပါ
6. AI commit message    → Commit message ဖန်တီးပါ
7. git: commit          → Commit ပါ
8. git: push            → Push ပါ
```

### Branch Workflow
```
1. git: branch          → Branch အသစ်ဖန်တီးပါ
2. ကုဒ်ပြင်ပါ
3. git: commit          → Commit ပါ
4. git: push            → Push ပါ
5. PR တင်ပါ
```

---

## ဥပမာ ၉ - Multi-root Workspace

```bash
# Folder ပထမတစ်ခု ဖွင့်ပါ
zed ~/projects/frontend

# Project Panel ထဲတွင် "+" နှိပ်ပါ
# Folder နောက်တစ်ခု ထပ်ထည့်ပါ
# → ~/projects/backend
```

---

## ဥပမာ ၁၀ - Remote Development

```bash
# SSH remote
zed ssh://user@server/path/to/project
```

---

> 💡 **Tip:** ဤဥပမာများကို သင့် project အလိုက် ပြင်ဆင်အသုံးပြုနိုင်ပါသည်။
