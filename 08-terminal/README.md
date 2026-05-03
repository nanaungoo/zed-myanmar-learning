# အခန်း (၈) - Terminal အသုံးပြုခြင်း

## 🎯 ရည်ရွယ်ချက်
Zed editor ထဲမှ terminal အသုံးပြုပုံကို သင်ယူပါမည်။

---

## Terminal ဖွင့်/ပိတ်ခြင်း

| လုပ်ဆောင်ချက် | macOS | Linux/Windows |
|----------------|-------|---------------|
| Terminal panel toggle | `Ctrl+`` ` | `Ctrl+`` ` |
| Terminal အသစ် | `Ctrl+~` | `Ctrl+~` |
| Center terminal | Command Palette | Command Palette |

---

## Terminal Panel vs Center Terminal

| အမျိုးအစား | တည်နေရာ | အသုံးပြုပုံ |
|------------|---------|------------|
| **Terminal Panel** | အောက်ဘက် (default) | နေ့စဉ် အသုံးပြုရန် |
| **Center Terminal** | Editor tab အဖြစ် | Full-screen terminal |

---

## Multiple Terminals

| လုပ်ဆောင်ချက် | macOS | Linux/Windows |
|----------------|-------|---------------|
| Terminal အသစ်ဖန်တီးခြင်း | `Cmd+N` | `Ctrl+N` |
| Terminal ခွဲခြင်း (horizontal) | `Cmd+D` | `Ctrl+Shift+5` |

---

## Shell Configuration

### Default Shell ပြင်ဆင်ခြင်း
```json
{
  "terminal": {
    "shell": {
      "program": "/bin/zsh"
    }
  }
}
```

### Arguments ထည့်ခြင်း
```json
{
  "terminal": {
    "shell": {
      "with_arguments": {
        "program": "/bin/bash",
        "args": ["--login"]
      }
    }
  }
}
```

---

## Working Directory

Terminal စဖွင့်သောအခါ directory ကို ထိန်းချုပ်ခြင်း:

| Value | ရှင်းလင်းချက် |
|-------|--------------|
| `"current_file_directory"` | လက်ရှိ file ၏ directory |
| `"current_project_directory"` | လက်ရှိ project directory (default) |
| `"first_project_directory"` | ပထမ project directory |
| `"always_home"` | Home directory အမြဲ |

```json
{
  "terminal": {
    "working_directory": "first_project_directory"
  }
}
```

---

## Environment Variables

```json
{
  "terminal": {
    "env": {
      "EDITOR": "zed --wait",
      "MY_VAR": "value",
      "PATH": "/custom/path:$PATH"
    }
  }
}
```

---

## Python Virtual Environment

Zed သည် Python venv ကို **automatically detect** ပြုသည်:

```json
{
  "terminal": {
    "detect_venv": {
      "on": {
        "directories": [".venv", "venv"],
        "activate_script": "default"
      }
    }
  }
}
```

**ပိတ်လိုပါက:**
```json
{
  "terminal": {
    "detect_venv": "off"
  }
}
```

---

## Terminal Appearance

### Font
```json
{
  "terminal": {
    "font_family": "JetBrains Mono",
    "font_size": 14,
    "line_height": "comfortable"  // "comfortable", "standard", သို့မဟုတ် { "custom": 1.5 }
  }
}
```

### Cursor
```json
{
  "terminal": {
    "cursor_shape": "bar",  // "block", "bar", "underline", "hollow"
    "blinking": "on"        // "off", "terminal_controlled", "on"
  }
}
```

---

## Copy & Paste

| လုပ်ဆောင်ချက် | macOS | Linux/Windows |
|----------------|-------|---------------|
| Copy | `Cmd+C` | `Ctrl+Shift+C` |
| Paste | `Cmd+V` | `Ctrl+Shift+V` |

### Auto Copy on Select
```json
{
  "terminal": {
    "copy_on_select": true
  }
}
```

---

## Terminal Navigation

| လုပ်ဆောင်ချက် | macOS | Linux/Windows |
|----------------|-------|---------------|
| Page Up | `Shift+PageUp` | `Shift+PageUp` |
| Page Down | `Shift+PageDown` | `Shift+PageDown` |
| Scroll Up | `Shift+Up` | `Shift+Up` |
| Scroll Down | `Shift+Down` | `Shift+Down` |
| Go to Top | `Shift+Home` | `Shift+Home` |
| Go to Bottom | `Shift+End` | `Shift+End` |

---

## Terminal Clear

| macOS | Linux/Windows |
|-------|---------------|
| `Cmd+K` | `Ctrl+Shift+L` |

---

## Terminal Search

| macOS | Linux/Windows |
|-------|---------------|
| `Cmd+F` | `Ctrl+Shift+F` |

---

## Vi Mode in Terminal

Terminal ထဲတွင် Vi-style navigation ဖွင့်ခြင်း:

| macOS | Linux/Windows |
|-------|---------------|
| `Ctrl+Shift+Space` | `Ctrl+Shift+Space` |

---

## Path Hyperlinks

Terminal output ထဲက file path များကို **clickable** ဖြစ်အောင် ပြုလုပ်ပေးသည်:

```
src/main.rs:42          → file ၏ line 42 ကို ဖွင့်ပေးသည်
File "script.py", line 10  → Python traceback
```

`Cmd+Click` / `Ctrl+Click` ဖြင့် ဖွင့်နိုင်သည်။

---

## Terminal Dock Position

```json
{
  "terminal": {
    "dock": "bottom"  // "bottom", "left", "right"
  }
}
```

---

## Task Integration

Terminal သည် Zed ၏ task system နှင့် ပေါင်းစည်းထားသည်:

| လုပ်ဆောင်ချက် | macOS | Linux/Windows |
|----------------|-------|---------------|
| Task rerun | `Cmd+Alt+R` | `Ctrl+Shift+R` |

---

## AI Assistance in Terminal

Terminal error များကို AI ဖြင့် ကူညီခြင်း:

| macOS | Linux/Windows |
|-------|---------------|
| `Ctrl+Enter` | `Ctrl+Enter` |

---

## Option as Meta (macOS)

Emacs သို့မဟုတ် Meta key combinations သုံးပါက:

```json
{
  "terminal": {
    "option_as_meta": true
  }
}
```

---

## နောက်တစ်ဆင့်

[အခန်း (၉) - Git ပေါင်းစည်းခြင်း](../09-git-ပေါင်းစည်းခြင်း/README.md) သို့ ဆက်လက်လေ့လာပါ။

---

> 📖 **ကိုးကား:** https://zed.dev/docs/terminal
