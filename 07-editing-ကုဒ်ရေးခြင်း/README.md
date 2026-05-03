# အခန်း (၇) - ကုဒ်ရေးခြင်း (Editing)

## 🎯 ရည်ရွယ်ချက်
Zed editor ဖြင့် ကုဒ်ထိရောက်စွာ ရေးသားပုံကို သင်ယူပါမည်။

---

## Language Server Protocol (LSP)

Zed သည် **LSP** ကို support ပြုသည်။ ၎င်းက:
- ✅ Autocomplete
- ✅ Go to Definition
- ✅ Find References
- ✅ Diagnostics (errors, warnings)
- ✅ Code Actions (quick fixes)
- ✅ Rename Symbol

တို့ကို ပေးသည်။

---

## Language Setup

### Built-in Languages
Zed တွင် အောက်ပါ languages များ built-in ပါဝင်သည်:
- Python, JavaScript, TypeScript, Rust, Go
- C, C++, Java, Kotlin, Swift
- HTML, CSS, JSON, YAML, TOML
- Markdown, LaTeX
- နှင့် အခြားများစွာ

### Extension ဖြင့် ထပ်တိုးခြင်း
1. `Cmd+Shift+X` / `Ctrl+Shift+X` → Extensions
2. Language ရှာပါ
3. Install နှိပ်ပါ

---

## Code Completions

### Autocomplete
- ရိုက်ထည့်နေစဉ် **automatically** ပေါ်လာသည်
- `Tab` ဖြင့် accept
- `Escape` ဖြင့် dismiss
- `Up/Down` ဖြင့် ရွေးချယ်ခြင်း

### Edit Prediction (AI)
- Zed ၏ AI model "Zeta" ဖြင့် code suggestion ပေးသည်
- `Tab` ဖြင့် accept
- Settings:
```json
{
  "features": {
    "inline_completion_provider": "zed"
  }
}
```

---

## Multiple Cursors

### နည်းလမ်းများ

| လုပ်ဆောင်ချက် | macOS | Linux/Windows |
|----------------|-------|---------------|
| Next match ထည့်ခြင်း | `Cmd+D` | `Ctrl+D` |
| All matches ရွေးခြင်း | `Cmd+Shift+L` | `Ctrl+Shift+L` |
| အပေါ် cursor ထည့်ခြင်း | `Alt+Cmd+Up` | `Alt+Ctrl+Up` |
| အောက် cursor ထည့်ခြင်း | `Alt+Cmd+Down` | `Alt+Ctrl+Down` |
| Mouse ဖြင့် cursor ထည့်ခြင်း | `Alt+Click` | `Alt+Click` |

---

## Code Actions

| လုပ်ဆောင်ချက် | macOS | Linux/Windows |
|----------------|-------|---------------|
| Code Actions | `Cmd+.` | `Ctrl+.` |
| Quick Fix | `Cmd+.` | `Ctrl+.` |

**Code Actions များ:**
- Import ထည့်ခြင်း
- Unused variable ဖျက်ခြင်း
- Type error ပြင်ခြင်း
- Refactor အကြံပြုချက်များ

---

## Diagnostics (Errors & Warnings)

| လုပ်ဆောင်ချက် | macOS | Linux/Windows |
|----------------|-------|---------------|
| Next diagnostic | `F8` | `F8` |
| Previous diagnostic | `Shift+F8` | `Shift+F8` |
| Diagnostics panel | `Cmd+Shift+M` | `Ctrl+Shift+M` |

---

## Refactoring

| လုပ်ဆောင်ချက် | macOS | Linux/Windows |
|----------------|-------|---------------|
| Rename Symbol | `F2` | `F2` |
| Format Document | `Cmd+Shift+I` | `Ctrl+Shift+I` |
| Organize Imports | `Cmd+Shift+O` | `Ctrl+Shift+O` |

---

## Formatting

### Auto Format on Save
```json
{
  "format_on_save": "on"
}
```

### Language-specific Formatter
```json
{
  "languages": {
    "Python": {
      "formatter": {
        "language_server": {
          "name": "ruff"
        }
      }
    },
    "JavaScript": {
      "formatter": {
        "language_server": {
          "name": "prettier"
        }
      }
    }
  }
}
```

---

## Emmet Support

HTML, CSS အတွက် Emmet abbreviations သုံးနိုင်သည်:

```
div.container>ul>li*5>a
```
ကို Tab နှိပ်ပါက:
```html
<div class="container">
  <ul>
    <li><a href=""></a></li>
    <li><a href=""></a></li>
    <li><a href=""></a></li>
    <li><a href=""></a></li>
    <li><a href=""></a></li>
  </ul>
</div>
```

---

## Inline Assistant (AI)

ကုဒ်ကို AI ဖြင့် ပြင်ဆင်/ဖန်တီးခြင်း:

| macOS | Linux/Windows |
|-------|---------------|
| `Cmd+Enter` | `Ctrl+Enter` |

**အသုံးပြုပုံ:**
1. ကုဒ် select လုပ်ပါ
2. `Cmd+Enter` နှိပ်ပါ
3. Instruction ရိုက်ထည့်ပါ (ဥပမာ: "add error handling")
4. Enter နှိပ်ပါ

---

## Language-specific Tips

### Python
```json
{
  "languages": {
    "Python": {
      "tab_size": 4,
      "formatter": {
        "language_server": { "name": "ruff" }
      }
    }
  }
}
```

### JavaScript / TypeScript
```json
{
  "languages": {
    "JavaScript": {
      "tab_size": 2,
      "formatter": {
        "language_server": { "name": "prettier" }
      }
    }
  }
}
```

### Go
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

### Rust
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

---

## နောက်တစ်ဆင့်

[အခန်း (၈) - Terminal အသုံးပြုခြင်း](../08-terminal/README.md) သို့ ဆက်လက်လေ့လာပါ။

---

> 📖 **ကိုးကား:** https://zed.dev/docs/editing-code
