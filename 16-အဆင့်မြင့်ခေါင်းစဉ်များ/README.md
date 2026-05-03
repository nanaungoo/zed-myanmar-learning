# အခန်း (၁၆) - အဆင့်မြင့် ခေါင်းစဉ်များ

## 🎯 ရည်ရွယ်ချက်
Zed editor ၏ အဆင့်မြင့် features များကို သင်ယူပါမည်။

---

## Vim Mode

Zed တွင် **Vim keybindings** ကို support ပြုသည်:

### ဖွင့်ခြင်း
```json
{
  "vim_mode": true
}
```

### Vim Modes
| Mode | ရှင်းလင်းချက် | Enter နည်း |
|------|--------------|-----------|
| Normal | Navigation mode | `Esc` |
| Insert | ရိုက်ထည့် mode | `i`, `a`, `o` |
| Visual | Selection mode | `v`, `V`, `Ctrl+V` |
| Command | Command mode | `:` |

### Vim Tips
- `jk` ကို Escape အဖြစ် remap လုပ်နိုင်သည်
- Zed-specific actions များကို Vim mode ထဲတွင် သုံးနိုင်သည်

---

## Helix Mode

Helix editor ကဲ့သို့ modal editing:

```json
{
  "helix_mode": true
}
```

---

## Debugger

Zed တွင် built-in debugger support ပါဝင်သည်:

### Features
- Breakpoints
- Step through code
- Variable inspection
- Call stack

### Configuration
`.zed/debug.json` ထဲတွင် debug configuration ထည့်ပါ:

```json
{
  "label": "Debug Python",
  "type": "python",
  "request": "launch",
  "program": "${ZED_FILE}",
  "console": "integratedTerminal"
}
```

---

## REPL (Read-Eval-Print Loop)

Interactive code execution:

| Command | ရှင်းလင်းချက် |
|---------|--------------|
| `repl: run` | Code cell run ခြင်း |

### Supported Languages
- Python (Jupyter kernel)
- JavaScript (Node.js)
- R
- Julia

---

## Remote Development

### SSH Remote
Remote server ပေါ်တွင် code ရေးခြင်း:

```bash
zed ssh://user@host/path/to/project
```

### Dev Containers
Docker container ထဲတွင် development:

```json
{
  "dev_containers": {
    "docker_path": "docker",
    "container_name": "my-dev-container"
  }
}
```

---

## Multi-root Workspaces

Project အများအပြားကို တစ်ပြိုင်နက် ဖွင့်ခြင်း:

1. Folder ပထမတစ်ခု ဖွင့်ပါ
2. Project Panel ထဲတွင် "+" နှ�ိပ်ပါ
3. Folder နောက်တစ်ခု ထပ်ထည့်ပါ

---

## Modelines

File ၏ ပထမစာကြောင်း သို့မဟုတ် နောက်ဆုံးစာကြောင်းတွင် editor settings ထည့်ခြင်း:

```python
# vim: set tabstop=4 shiftwidth=4:
```

---

## Configuration Files

| File | ရှင်းလင်းချက် |
|------|--------------|
| `settings.json` | Editor settings |
| `keymap.json` | Keybindings |
| `tasks.json` | Tasks |
| `snippets/` | Snippets |
| `themes/` | Custom themes |

### တည်နေရာများ
| Platform | Path |
|----------|------|
| macOS/Linux | `~/.config/zed/` |
| Windows | `%APPDATA%\Zed\` |

---

## CLI Reference

```bash
# File ဖွင့်ခြင်း
zed file.py

# Line number သီးသန့်
zed file.py:42

# Directory
zed ~/project

# Diff
zed --diff file1.txt file2.txt

# New window
zed --new

# Wait (blocking)
zed --wait file.txt
```

---

## Performance Tips

1. **File watchers** ပိတ်ခြင်း
2. **Large files** အတွက် settings ပြင်ခြင်း
3. **Extensions** လိုသောမှ တပ်ဆင်ခြင်း
4. **GPU acceleration** ဖွင့်ထားခြင်း

---

## Troubleshooting

### Common Issues

**Zed မဖွင့်ပါက:**
```bash
# Log ကြည့်ခြင်း
zed --foreground
```

**Language server မအလုပ်လုပ်ပါက:**
1. Extension တပ်ဆင်ထားခြင်း ရှိ/မရှိ စစ်ဆေးပါ
2. `Cmd+Shift+P` → "reload" ဖြင့် reload ပါ

**Performance နှေးပါက:**
1. Extensions များကို တစ်ခုချင်းပိတ်၍ စစ်ဆေးပါ
2. Large file mode သုံးပါ

---

## VS Code မှ ပြောင်းလာသူများအတွက်

### Settings Import
VS Code settings များကို import လုပ်နိုင်သည်:

1. Command Palette → "import vscode settings"
2. VS Code settings file ရွေးပါ

### Keybinding Mapping
| VS Code | Zed |
|---------|-----|
| `Ctrl+Shift+P` | `Ctrl+Shift+P` |
| `Ctrl+P` | `Ctrl+P` |
| `Ctrl+Shift+F` | `Ctrl+Shift+F` |
| `F12` | `F12` |

---

## Resources

| Resource | Link |
|----------|------|
| Official Docs | https://zed.dev/docs |
| GitHub | https://github.com/zed-industries/zed |
| Discord | https://discord.com/invite/zedindustries |
| Extensions | https://zed.dev/extensions |
| Theme Gallery | https://zed-themes.com |
| Theme Builder | https://zed.dev/theme-builder |

---

## ဂုဏ်ယူပါတယ်! 🎉

Zed editor ၏ အခြေခံမှ အဆင့်မြင့်အထိ သင်ခန်းစာများကို ပြီးဆုံးပါပြီ။

### သင်ယူခဲ့သော အကြောင်းအရာများ:
- ✅ Zed ဆိုတာ ဘာလဲ
- ✅ တပ်ဆင်ခြင်း
- ✅ အခြေခံ အသုံးပြုခြင်း
- ✅ Settings ပြင်ဆင်ခြင်း
- ✅ Keybinding စိတ်ကြိုက်ပြင်ဆင်ခြင်း
- ✅ Theme ပြင်ဆင်ခြင်း
- ✅ ကုဒ်ရေးခြင်း
- ✅ Terminal အသုံးပြုခြင်း
- ✅ Git ပေါင်းစည်းခြင်း
- ✅ AI အင်္ဂါရပ်များ
- ✅ Extension များ
- ✅ Collaboration
- ✅ Tasks
- ✅ Snippets
- ✅ Multibuffers
- ✅ အဆင့်မြင့် features များ

### နောက်ထပ် လေ့လာရန်:
- Zed documentation ကို ဆက်လက်ဖတ်ပါ
- Open source project တွင် ပါဝင်ကူညီပါ
- Community ထဲတွင် ဆွေးနွေးပါ

---

> 📖 **ကိုးကား:** https://zed.dev/docs/
