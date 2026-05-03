# 🔧 Zed Troubleshooting - ပြဿနာ ဖြေရှင်းခြင်း

---

## Zed မဖွင့်ပါက

### macOS
```bash
# Gatekeeper issue
xattr -cr /Applications/Zed.app

# Log ကြည့်ခြင်း
zed --foreground
```

### Linux
```bash
# Permission
chmod +x /usr/local/bin/zed

# Dependencies
sudo apt install libgtk-3-0 libxcb1

# Log
zed --foreground
```

### Windows
1. Administrator အဖြစ် run ပါ
2. Antivirus exception ထည့်ပါ

---

## Language Server မအလုပ်လုပ်ပါက

### စစ်ဆေးရန်
1. Extension တပ်ဆင်ထားခြင်း ရှိ/မရှိ
2. Language server binary ရှိ/မရှိ
3. PATH ထဲတွင် ရှိ/မရှိ

### ဖြေရှင်းနည်း
```bash
# Extension reinstall
Cmd+Shift+X → Uninstall → Install

# Reload window
Cmd+Shift+P → "reload"

# Language server manually install
# Python: pip install ruff
# JavaScript: npm install -g prettier
# Go: go install golang.org/x/tools/gopls@latest
```

---

## Performance နှေးပါက

### စစ်ဆေးရန်
1. Extensions များ တစ်ခုချင်းပိတ်၍ စစ်ဆေးပါ
2. Large file ဖွင့်ထားခြင်း ရှိ/မရှိ
3. GPU acceleration ဖွင့်ထားခြင်း ရှိ/မရှိ

### Settings
```json
{
  "theme_overrides": {},
  "scroll_sensitivity": 1.0,
  "cursor_blink": false
}
```

---

## Theme ပြဿနာ

### Theme မပေါ်ပါက
1. `Cmd+K Cmd+T` ဖြင့် theme selector ဖွင့်ပါ
2. Theme ပြန်ရွေးပါ
3. Settings ထဲတွင် theme စစ်ဆေးပါ

### Custom theme မပေါ်ပါက
1. File တည်နေရာ စစ်ဆေးပါ (`~/.config/zed/themes/`)
2. JSON format မှား/မမှား စစ်ဆေးပါ
3. Zed reload ပါ

---

## Keybinding ပြဿနာ

### Shortcut မအလုပ်လုပ်ပါက
1. `Cmd+K Cmd+S` ဖြင့် Keymap Editor ဖွင့်ပါ
2. Conflict ရှိ/မရှိ စစ်ဆေးပါ
3. `dev: open key context view` ဖြင့် context ကြည့်ပါ

### Reset လုပ်ခြင်း
```bash
# Keymap file ဖျက်ခြင်း
rm ~/.config/zed/keymap.json
```

---

## Git ပြဿနာ

### Git Panel မပေါ်ပါက
1. Git တပ်ဆင်ထားခြင်း ရှိ/မရှိ စစ်ဆေးပါ
2. Project directory ထဲတွင် `.git` ရှိ/မရှိ စစ်ဆေးပါ

### Commit မလုပ်နိုင်ပါက
1. Git config စစ်ဆေးပါ
2. Staged changes ရှိ/မရှိ စစ်ဆေးပါ

---

## Terminal ပြဿနာ

### Terminal မဖွင့်ပါက
```bash
# Shell စစ်ဆေးခြင်း
echo $SHELL

# Terminal settings ပြင်ခြင်း
{
  "terminal": {
    "shell": {
      "program": "/bin/bash"
    }
  }
}
```

### Command not found
```bash
# PATH စစ်ဆေးခြင်း
echo $PATH

# Shell profile source ခြင်း
source ~/.bashrc
```

---

## AI ပြဿနာ

### AI မအလုပ်လုပ်ပါက
1. API key ထည့်ထားခြင်း ရှိ/မရှိ စစ်ဆေးပါ
2. Network connection စစ်ဆေးပါ
3. Subscription ရှိ/မရှိ စစ်ဆေးပါ

### AI ကို ပိတ်လိုပါက
```json
{
  "disable_ai": true
}
```

---

## Extension ပြဿနာ

### Extension မတပ်ဆင်နိုင်ပါက
1. Network connection စစ်ဆေးပါ
2. Storage space စစ်ဆေးပါ
3. Manual install ပြုလုပ်ပါ

### Extension update ပြဿနာ
```bash
# Extension reinstall
Cmd+Shift+X → Uninstall → Install
```

---

## Crash / Freeze

### Log ကြည့်ခြင်း
```bash
# macOS
~/Library/Logs/Zed/

# Linux
~/.local/share/zed/logs/

# Windows
%APPDATA%\Zed\logs\
```

### Reset လုပ်ခြင်း
```bash
# Settings backup
cp ~/.config/zed/settings.json ~/.config/zed/settings.json.bak

# Reset
rm -rf ~/.config/zed/
```

---

## အကူအညီ ရယူခြင်း

| Channel | Link |
|---------|------|
| GitHub Issues | https://github.com/zed-industries/zed/issues |
| Discord | https://discord.com/invite/zedindustries |
| Docs | https://zed.dev/docs |

---

> 💡 **Tip:** ပြဿနာ ဖြစ်သောအခါ `zed --foreground` ဖြင့် log ကြည့်ပါ။
