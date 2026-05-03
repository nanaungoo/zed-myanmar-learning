# 🔄 VS Code မှ Zed သို့ ပြောင်းခြင်း

> VS Code သုံးနေသူများအတွက် အမြန်လမ်းညွှန်

---

## Settings Import

VS Code settings များကို Zed သို့ import လုပ်နိုင်သည်:

1. `Cmd+Shift+P` / `Ctrl+Shift+P`
2. "import vscode settings" ဟု ရိုက်ပါ
3. Follow the prompts

---

## Extension Mapping

| VS Code Extension | Zed Equivalent |
|---|---|
| Python | Built-in + Python extension |
| Prettier | Built-in language server |
| ESLint | Built-in language server |
| GitLens | Built-in Git features |
| Live Share | Built-in Collaboration |
| Copilot | Built-in AI (Zeta) |
| Vim | `vim_mode: true` |
| Material Icon Theme | Material Icons extension |
| One Dark Pro | One Dark theme (built-in) |

---

## Shortcut Mapping

### တူညီသော Shortcuts
| Action | VS Code | Zed |
|---|---|---|
| Command Palette | `Ctrl+Shift+P` | `Ctrl+Shift+P` |
| Quick Open | `Ctrl+P` | `Ctrl+P` |
| Search in Files | `Ctrl+Shift+F` | `Ctrl+Shift+F` |
| Go to Definition | `F12` | `F12` |
| Toggle Terminal | `` Ctrl+` `` | `` Ctrl+` `` |
| Settings | `Ctrl+,` | `Ctrl+,` |
| Save | `Ctrl+S` | `Ctrl+S` |
| Toggle Comment | `Ctrl+/` | `Ctrl+/` |

### ကွဲပြားသော Shortcuts
| Action | VS Code | Zed |
|---|---|---|
| Extensions | `Ctrl+Shift+X` | `Ctrl+Shift+X` |
| File Explorer | `Ctrl+Shift+E` | `Ctrl+Shift+E` |
| Find All References | `Shift+F12` | `Shift+F12` |
| Rename Symbol | `F2` | `F2` |
| Format Document | `Shift+Alt+F` | `Ctrl+Shift+I` |
| Problems Panel | `Ctrl+Shift+M` | `Ctrl+Shift+M` |

---

## Feature Comparison

### Zed တွင် ပိုကောင်းသော Features
| Feature | ရှင်းလင်းချက် |
|---|---|
| 🚀 Performance | Rust ဖြင့် တည်ဆောက်ထားသောကြောင့် အလွန်မြန် |
| 🤖 AI Integration | Built-in AI features |
| 👥 Collaboration | Real-time collaboration |
| 🎨 GPU Rendering | Hardware-accelerated rendering |

### VS Code တွင် ပိုကောင်းသော Features
| Feature | ရှင်းလင်းချက် |
|---|---|
| 🧩 Extensions | Extension ecosystem ပိုကြီး |
| 📱 Platform Support | Web, mobile support |
| 🔌 Integrations | Third-party integrations ပိုများ |

---

## Settings Translation

### VS Code Settings → Zed Settings

```json
// VS Code
{
  "editor.fontSize": 16,
  "editor.tabSize": 2,
  "editor.formatOnSave": true,
  "terminal.integrated.shell": "/bin/zsh"
}

// Zed
{
  "buffer_font_size": 16,
  "tab_size": 2,
  "format_on_save": "on",
  "terminal": {
    "shell": { "program": "/bin/zsh" }
  }
}
```

---

## Workflow Tips

### VS Code Workflow → Zed Workflow

| VS Code | Zed |
|---|---|
| Explorer sidebar | Project Panel (`Cmd+Shift+E`) |
| Search sidebar | Project Search (`Cmd+Shift+F`) |
| Terminal panel | Terminal (`Ctrl+`` `) |
| Problems panel | Diagnostics (`Cmd+Shift+M`) |
| Source Control | Git Panel |
| Extensions | Extensions (`Cmd+Shift+X`) |

---

## Gradual Migration

### အဆင့် ၁ - Basic Usage
1. Zed တပ်ဆင်ပါ
2. Settings import ပါ
3. Extension များ တပ်ဆင်ပါ

### အဆင့် ၂ - Learn Shortcuts
1. Command Palette သုံးပါ
2. File navigation သုံးပါ
3. Multi-cursor သုံးပါ

### အဆင့် ၃ - Advanced Features
1. AI features သုံးပါ
2. Git integration သုံးပါ
3. Tasks သုံးပါ

### အဆင့် ၄ - Full Migration
1. VS Code ကို ပိတ်ပါ
2. Zed ကို default editor အဖြစ် သတ်မှတ်ပါ
3. ပျော်ရွှင်စွာ အသုံးပြုပါ!

---

## Default Editor ပြောင်းခြင်း

### macOS
```bash
# Terminal တွင်
export EDITOR="zed --wait"

# ~/.zshrc ထဲတွင် ထည့်ပါ
echo 'export EDITOR="zed --wait"' >> ~/.zshrc
```

### Linux
```bash
# ~/.bashrc ထဲတွင် ထည့်ပါ
echo 'export EDITOR="zed --wait"' >> ~/.bashrc

# Git default editor
git config --global core.editor "zed --wait"
```

---

> 💡 **Tip:** VS Code ကို ချက်ချင်း မပိတ်ပါနှင့်။ Zed ကို အရင် အကျင့်လုပ်ပါ။
