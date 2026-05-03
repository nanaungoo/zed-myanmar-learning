# အခန်း (၁၃) - Tasks - အလုပ်များ

## 🎯 ရည်ရွယ်ချက်
Zed editor ၏ task system ကို အသုံးပြုပုံကို သင်ယူပါမည်။

---

## Task ဆိုတာ ဘာလဲ?

Tasks များဖြင့် terminal commands များကို Zed ထဲမှ run နိုင်သည်:
- 🏗️ Build scripts
- 🧪 Test runners
- 🚀 Deployment scripts
- 📦 Package managers

---

## Task Commands

| Command | ရှင်းလင်းချက် |
|---------|--------------|
| `task: spawn` | Task ရွေးချယ် run ခြင်း |
| `task: rerun` | နောက်ဆုံး task ပြန် run ခြင်း |

---

## Task Template

Tasks ကို JSON ဖြင့် သတ်မှတ်သည်:

```json
[
  {
    "label": "Run Python script",
    "command": "python",
    "args": ["$ZED_FILE"],
    "env": { "PYTHONPATH": "." },
    "cwd": "$ZED_WORKTREE_ROOT",
    "use_new_terminal": false,
    "allow_concurrent_runs": false,
    "reveal": "always",
    "hide": "never",
    "save": "none"
  }
]
```

---

## Task Properties

| Property | ရှင်းလင်းချက် |
|----------|--------------|
| `label` | Task အမည် |
| `command` | Run မည့် command |
| `args` | Arguments များ |
| `env` | Environment variables |
| `cwd` | Working directory |
| `use_new_terminal` | Terminal အသစ် သုံး/မသုံး |
| `allow_concurrent_runs` | တစ်ပြိုင်နက် run ခွင့် |
| `reveal` | Task run ပြီးနောက် terminal ပြ/မပြ |
| `hide` | Task ပြီးနောက် terminal ဝှက်/မဝှက် |
| `save` | Run မတိုင်မီ save လုပ်/မလုပ် |

---

## Task Variables

| Variable | ရှင်းလင်းချက် |
|----------|--------------|
| `$ZED_FILE` | လက်ရှိ file ၏ absolute path |
| `$ZED_FILENAME` | လက်ရှိ file name |
| `$ZED_DIRNAME` | လက်ရှိ file ၏ directory |
| `$ZED_RELATIVE_FILE` | Relative path |
| `$ZED_STEM` | File name (extension မပါ) |
| `$ZED_WORKTREE_ROOT` | Project root |
| `$ZED_SELECTED_TEXT` | Select လုပ်ထားသော text |
| `$ZED_LANGUAGE` | လက်ရှိ language |
| `$ZED_ROW` | လက်ရှိ line number |
| `$ZED_COLUMN` | လက်ရှိ column number |

---

## Task File Locations

| အမျိုးအစား | တည်နေရာ |
|------------|---------|
| Global | `~/.config/zed/tasks.json` |
| Project | `.zed/tasks.json` |

### Global Tasks
```bash
# Command Palette ထဲတွင်
zed: open tasks
```

### Project Tasks
```bash
# Command Palette ထဲတွင်
zed: open project tasks
```

---

## Task နမူနာများ

### Python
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
  }
]
```

### JavaScript / Node.js
```json
[
  {
    "label": "Run with Node",
    "command": "node",
    "args": ["$ZED_FILE"]
  },
  {
    "label": "npm start",
    "command": "npm",
    "args": ["start"]
  },
  {
    "label": "npm test",
    "command": "npm",
    "args": ["test"]
  }
]
```

### Rust
```json
[
  {
    "label": "Cargo build",
    "command": "cargo",
    "args": ["build"]
  },
  {
    "label": "Cargo run",
    "command": "cargo",
    "args": ["run"]
  },
  {
    "label": "Cargo test",
    "command": "cargo",
    "args": ["test"]
  }
]
```

### Go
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
  }
]
```

---

## Oneshot Tasks

Task modal ထဲတွင် command ရိုက်ထည့်၍ run နိုင်သည်:

1. `task: spawn` ဖွင့်ပါ
2. Command ရိုက်ထည့်ပါ
3. `Alt+Enter` နှိပ်ပါ

---

## Custom Keybindings

Task ကို keybinding သတ်မှတ်ခြင်း:

```json
{
  "context": "Workspace",
  "bindings": {
    "alt-g": ["task::Spawn", { "task_name": "Run Python" }]
  }
}
```

---

## Task Hooks

Tasks များကို events များဖြင့် automatically run နိုင်သည်:

### create_worktree Hook
Worktree အသစ်ဖန်တီးသောအခါ run ခြင်း:

```json
[
  {
    "label": "copy .env",
    "command": "cp",
    "args": [".env.example", ".env"],
    "hooks": ["create_worktree"],
    "reveal": "no_focus",
    "hide": "on_success"
  }
]
```

---

## Task Rerun

| macOS | Linux/Windows |
|-------|---------------|
| `Cmd+Alt+R` | `Ctrl+Shift+R` |

### Rerun Options
- Same terminal ထဲတွင် ပြန် run ခြင်း
- Previous task ပြီးမှ run ခြင်း (default)
- Concurrent run ခွင့်ပြုခြင်း

---

## Bash Scripts

Bash scripts များကို Zed ထဲမှ run နိုင်သည်:

1. `.sh` file ဖွင့်ပါ
2. `task: spawn` ဖွင့်ပါ
3. Script ကို ရွေးပါ

---

## VS Code Tasks Import

VS Code tasks များကို import လုပ်နိုင်သည်:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "type": "npm",
      "script": "start"
    }
  ]
}
```

---

## နောက်တစ်ဆင့်

[အခန်း (၁၄) - Snippets](../14-snippets/README.md) သို့ ဆက်လက်လေ့လာပါ။

---

> 📖 **ကိုးကား:** https://zed.dev/docs/tasks
