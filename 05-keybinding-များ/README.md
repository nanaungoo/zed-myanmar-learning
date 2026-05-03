# အခန်း (၅) - Keybinding များ

## 🎯 ရည်ရွယ်ချက်
Zed editor ၏ keyboard shortcuts များကို စိတ်ကြိုက်ပြင်ဆင်ပုံကို သင်ယူပါမည်။

---

## Keybinding File ဖွင့်ခြင်း

| နည်းလမ်း | macOS | Linux/Windows |
|----------|-------|---------------|
| Keymap Editor | `Cmd+K Cmd+S` | `Ctrl+K Ctrl+S` |
| Command Palette | "open keymap" | "open keymap" |

**File တည်နေရာ:**
- macOS/Linux: `~/.config/zed/keymap.json`
- Windows: `%APPDATA%\Zed\keymap.json`

---

## Base Keymap ရွေးချယ်ခြင်း

Zed သည် အခြား editor များ၏ keybinding ပုံစံများကို support ပြုသည်:

| Base Keymap | မှတ်ချက် |
|-------------|---------|
| VS Code | Default |
| Atom | Atom users များအတွက် |
| Emacs | Emacs users များအတွက် (Beta) |
| JetBrains | IntelliJ, PyCharm အတွက် |
| Sublime Text | Sublime users များအတွက် |
| TextMate | TextMate users များအတွက် |
| Cursor | Cursor users များအတွက် |

Settings ထဲတွင် ပြင်ဆင်နိုင်သည်:
```json
{
  "base_keymap": "VS Code"
}
```

---

## Keybinding ပုံစံ

```json
[
  {
    "bindings": {
      "ctrl-right": "editor::SelectLargerSyntaxNode",
      "ctrl-left": "editor::SelectSmallerSyntaxNode"
    }
  },
  {
    "context": "Editor",
    "bindings": {
      "cmd-k cmd-s": "zed::OpenKeymap"
    }
  }
]
```

---

## Modifier Keys

| Modifier | ရှင်းလင်းချက် |
|----------|--------------|
| `ctrl-` | Control key |
| `cmd-` / `win-` / `super-` | Command (macOS) / Windows key |
| `alt-` | Alt key (Option on macOS) |
| `shift-` | Shift key |
| `fn-` | Function key |
| `secondary-` | macOS = cmd, Windows/Linux = ctrl |

---

## Key Sequence

Zed သည် key sequence များကို support ပြုသည်:

```json
{
  "bindings": {
    // Cmd+K ပြီးမှ Cmd+S
    "cmd-k cmd-s": "zed::OpenKeymap",

    // Space ပြီးမှ e
    "space e": "editor::ShowCompletions",

    // Shift နှစ်ခါနှိပ်ခြင်း
    "shift shift": "file_finder::Toggle"
  }
}
```

---

## Context-specific Bindings

Context သတ်မှတ်၍ binding များ ပြုလုပ်နိုင်သည်:

```json
[
  {
    "context": "Editor && mode == full",
    "bindings": {
      "cmd-/": "editor::ToggleComments"
    }
  },
  {
    "context": "ProjectPanel && not_editing",
    "bindings": {
      "o": "project_panel::Open"
    }
  },
  {
    "context": "Terminal",
    "bindings": {
      "ctrl-c": ["terminal::SendKeystroke", "ctrl-c"]
    }
  }
]
```

### Context များ ကြည့်ရှုခြင်း
Command Palette ထဲတွင် `dev: open key context view` ဟု ရိုက်ပါ။

---

## Binding ပိတ်ခြင်း (Disable)

```json
{
  "context": "Workspace",
  "bindings": {
    "cmd-r": null  // cmd-r ကို ဘာမှ မလုပ်အောင် ပိတ်ခြင်း
  }
}
```

---

## Key Remapping

တစ်ခါနှိပ်ရုံဖြင့် အကြိမ်ကြိမ် လုပ်ဆောင်ခြင်း:

```json
{
  "bindings": {
    // Down ၄ ခါ ရွေ့ခြင်း
    "alt-down": ["workspace::SendKeystrokes", "down down down down"],

    // j k ကို Escape အဖြစ် (Vim mode)
    "j k": ["workspace::SendKeystrokes", "escape"]
  }
}
```

---

## အသုံးများသော Custom Bindings နမူနာများ

### Multiple Cursors
```json
{
  "bindings": {
    "alt-up": "editor::AddSelectionAbove",
    "alt-down": "editor::AddSelectionBelow"
  }
}
```

### Quick File Switching
```json
{
  "bindings": {
    "ctrl-tab": "tab_switcher::Toggle",
    "ctrl-shift-tab": ["tab_switcher::Toggle", { "select_last": true }]
  }
}
```

### Terminal Toggle
```json
{
  "bindings": {
    "ctrl-`": "terminal_panel::Toggle"
  }
}
```

---

## Precedence (အစဉ်)

Binding များ တိုက်နေပါက:
1. **Context tree အောက်ဆုံး** က ဦးစားပေးသည်
2. **နောက်ပိုင်း သတ်မှတ်ထားသော** binding က ဦးစားပေးသည်

---

## Non-QWERTY Keyboards

Dvorak, Colemak စသော keyboard layout များအတွက်:

```json
{
  "use_key_equivalents": true,
  "bindings": {
    // QWERTY position အတိုင်း bind ခြင်း
  }
}
```

---

## နောက်တစ်ဆင့်

[အခန်း (၆) - Theme များ ပြင်ဆင်ခြင်း](../06-theme-များ/README.md) သို့ ဆက်လက်လေ့လာပါ။

---

> 📖 **ကိုးကား:** https://zed.dev/docs/key-bindings
