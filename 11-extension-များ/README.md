# အခန်း (၁၁) - Extension များ

## 🎯 ရည်ရွယ်ချက်
Zed editor ၏ extension system ကို အသုံးပြုပုံကို သင်ယူပါမည်။

---

## Extension ဆိုတာ ဘာလဲ?

Extension များဖြင့် Zed ၏ လုပ်ဆောင်ချက်များကို ထပ်တိုးနိုင်သည်:
- 🌐 Language support
- 🎨 Themes
- 🎯 Icon themes
- 📝 Snippets
- 🤖 Agent servers
- 🔧 MCP servers

---

## Extension တပ်ဆင်ခြင်း

### နည်းလမ်း ၁ - Extension Manager
| macOS | Linux/Windows |
|-------|---------------|
| `Cmd+Shift+X` | `Ctrl+Shift+X` |

1. Extension Manager ဖွင့်ပါ
2. Extension ရှာပါ
3. Install နှိပ်ပါ

### နည်းလမ်း ၂ - Command Palette
1. `Cmd+Shift+P` / `Ctrl+Shift+P`
2. "zed: extensions" ဟု ရိုက်ပါ
3. Extension ရှာပါ

### နည်းလမ်း ၃ - Website
https://zed.dev/extensions တွင် ကြည့်ရှုနိုင်သည်

---

## Extension အမျိုးအစားများ

### Language Extensions
Programming languages အသစ်များ support ပြုခြင်း:
- Syntax highlighting
- Code completion
- Diagnostics
- Formatting

### Theme Extensions
- Color themes
- Icon themes

### Snippet Extensions
- Code templates

### Agent Server Extensions
- AI agent integrations

### MCP Server Extensions
- Model Context Protocol servers

---

## Extension Development

### Extension ဖန်တီးခြင်း

1. **Extension API** ကို လေ့လာပါ
2. **Rust** ဖြင့် extension ရေးပါ
3. **WASM** format ဖြင့် build ပါ
4. **Publish** ပါ

### Extension Structure
```
my-extension/
├── extension.toml
├── lib.rs
└── Cargo.toml
```

### extension.toml
```toml
[package]
name = "my-extension"
version = "0.1.0"
description = "My custom extension"

[grammars]
my-language = { path = "grammars/my-language" }

[languages]
my-language = { path = "languages/my-language" }
```

---

## Language Extension ဖန်တီးခြင်း

### Syntax Highlighting
Tree-sitter grammar ကို အသုံးပြုသည်:

```toml
[grammars]
my-lang = { path = "grammars/my-lang" }

[languages.my-lang]
name = "My Language"
grammar = "my-lang"
path_suffixes = ["ml"]
line_comments = ["# "]
```

### Language Server
LSP server ထည့်ခြင်း:

```toml
[language_servers.my-lang-server]
name = "My Language Server"
language = "My Language"
```

---

## Theme Extension ဖန်တီးခြင်း

### Theme JSON
```json
{
  "name": "My Theme",
  "author": "Your Name",
  "themes": [
    {
      "name": "My Theme Dark",
      "appearance": "dark",
      "style": {
        "background": "#1e1e2e",
        "editor.background": "#1e1e2e",
        "editor.foreground": "#cdd6f4",
        "accent": "#89b4fa"
      }
    }
  ]
}
```

### Publish
```bash
zed extension publish
```

---

## Extension ဖျက်ခြင်း

1. Extension Manager ဖွင့်ပါ (`Cmd+Shift+X`)
2. ဖျက်လိုသော extension ကို ရှာပါ
3. Uninstall နှိပ်ပါ

---

## Extension Settings

Extension တစ်ခုချင်းစီ၏ settings များကို ပြင်ဆင်နိုင်သည်:

```json
{
  "extensions": {
    "my-extension": {
      "setting": "value"
    }
  }
}
```

---

## Popular Extensions

| Extension | ရှင်းလင်းချက် |
|----------|--------------|
| **Catppuccin** | Popular color theme |
| **Material Icons** | File icons |
| **Prettier** | Code formatter |
| **ESLint** | JavaScript linter |
| **Ruff** | Python linter/formatter |

---

## နောက်တစ်ဆင့်

[အခန်း (၁၂) - Collaboration](../12-collaboration-ပူးပေါင်းဆောင်ရွက်ခြင်း/README.md) သို့ ဆက်လက်လေ့လာပါ။

---

> 📖 **ကိုးကား:** https://zed.dev/docs/extensions
