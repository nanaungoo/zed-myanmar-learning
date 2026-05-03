# အခန်း (၄) - Settings များ ပြင်ဆင်ခြင်း

## 🎯 ရည်ရွယ်ချက်
Zed editor ၏ settings များကို ပြင်ဆင်ပုံကို သင်ယူပါမည်။

---

## Settings ဖွင့်ခြင်း

| နည်းလမ်း | macOS | Linux/Windows |
|----------|-------|---------------|
| Settings Editor | `Cmd+,` | `Ctrl+,` |
| Settings JSON | `Cmd+Alt+,` | `Ctrl+Alt+,` |
| Command Palette | `Cmd+Shift+P` → "settings" | `Ctrl+Shift+P` → "settings" |

---

## Settings File တည်နေရာ

| Platform | တည်နေရာ |
|----------|---------|
| macOS / Linux | `~/.config/zed/settings.json` |
| Windows | `%APPDATA%\Zed\settings.json` |

---

## Settings ပုံစံ

```json
{
  // Theme ပြင်ဆင်ခြင်း
  "theme": {
    "mode": "dark",
    "light": "One Light",
    "dark": "One Dark"
  },

  // Font ပြင်ဆင်ခြင်း
  "buffer_font_family": "JetBrains Mono",
  "buffer_font_size": 16,

  // Editor behavior
  "tab_size": 4,
  "soft_wrap": "editor_width",
  "show_line_numbers": true,
  "show_whitespaces": "boundary",

  // Format on save
  "format_on_save": "on",

  // Terminal settings
  "terminal": {
    "shell": {
      "program": "/bin/zsh"
    }
  }
}
```

---

## အသုံးများသော Settings များ

### Theme ပြင်ဆင်ခြင်း
```json
{
  "theme": {
    "mode": "system",  // "light", "dark", သို့မဟုတ် "system"
    "light": "One Light",
    "dark": "One Dark"
  }
}
```
**Theme selector:** `Cmd+K Cmd+T` (macOS) / `Ctrl+K Ctrl+T` (Linux/Windows)

### Font ပြင်ဆင်ခြင်း
```json
{
  "buffer_font_family": "Fira Code",
  "buffer_font_size": 18,
  "buffer_line_height": 1.5
}
```

### Tab Size ပြင်ဆင်ခြင်း
```json
{
  "tab_size": 2,        // JavaScript, TypeScript
  "hard_tabs": false     // space သုံးခြင်း
}
```

### Language-specific Settings
```json
{
  "languages": {
    "Python": {
      "tab_size": 4,
      "hard_tabs": false
    },
    "Go": {
      "tab_size": 4,
      "hard_tabs": true
    },
    "JavaScript": {
      "tab_size": 2
    }
  }
}
```

### Soft Wrap
```json
{
  "soft_wrap": "editor_width"  // "none", "editor_width", "bounded"
}
```

### Line Numbers
```json
{
  "show_line_numbers": true,
  "relative_line_numbers": false
}
```

### Auto Save
```json
{
  "autosave": "on_focus_change"  // "off", "after_delay", "on_focus_change", "on_window_change"
}
```

---

## Format on Save

```json
{
  "format_on_save": "on"
}
```

Language-specific:
```json
{
  "languages": {
    "Python": {
      "format_on_save": "off"
    }
  }
}
```

---

## Terminal Settings

```json
{
  "terminal": {
    "shell": {
      "program": "/bin/bash",
      "args": ["--login"]
    },
    "working_directory": "current_project_directory",
    "font_family": "JetBrains Mono",
    "font_size": 14,
    "cursor_shape": "bar",
    "blinking": "on"
  }
}
```

---

## Editor Appearance

```json
{
  "active_pane_modifiers": {
    "border_size": 2.0,
    "inactive_opacity": 0.7
  },
  "current_line_highlight": "line",
  "cursor_blink": true,
  "cursor_shape": "bar",
  "gutter": {
    "line_numbers": true
  }
}
```

---

## Minimap

```json
{
  "minimap": {
    "show": "auto"  // "auto", "always", "never"
  }
}
```

---

## Vim Mode ဖွင့်ခြင်း

```json
{
  "vim_mode": true
}
```

Vim mode ဖွင့်ပြီးပါက `i` နှိပ်၍ insert mode ထဲ ဝင်ပါ၊ `Esc` နှိပ်၍ normal mode ပြန်ထွက်ပါ။

---

## AI Settings

```json
{
  "features": {
    "inline_completion_provider": "zed"  // "zed", "copilot", "none"
  }
}
```

AI ကို ပိတ်လိုပါက:
```json
{
  "disable_ai": true
}
```

---

## Settings Override အဆင့်

Settings များသည် အောက်ပါအဆင့်အလိုက် override ဖြစ်ပါသည်:

```
1. Default settings (built-in)
2. User settings (~/.config/zed/settings.json)
3. Project settings (.zed/settings.json)
4. Language-specific settings
```

---

## နောက်တစ်ဆင့်

[အခန်း (၅) - Keybinding များ](../05-keybinding-များ/README.md) သို့ ဆက်လက်လေ့လာပါ။

---

> 📖 **ကိုးကား:** https://zed.dev/docs/configuring-zed
