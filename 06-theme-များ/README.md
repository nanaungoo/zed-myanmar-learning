# အခန်း (၆) - Theme များ ပြင်ဆင်ခြင်း

## 🎯 ရည်ရွယ်ချက်
Zed editor ၏ အသွင်အပြင်ကို theme များဖြင့် စိတ်ကြိုက်ပြင်ဆင်ပုံကို သင်ယူပါမည်။

---

## Theme Selector ဖွင့်ခြင်း

| macOS | Linux/Windows |
|-------|---------------|
| `Cmd+K Cmd+T` | `Ctrl+K Ctrl+T` |

သို့မဟုတ် Command Palette ထဲတွင် `theme selector: toggle` ဟု ရိုက်ပါ။

**အသုံးပြုပုံ:**
1. Theme selector ဖွင့်ပါ
2. အပေါ်အောက် arrow keys ဖြင့် theme များ ကြည့်ပါ
3. **Real-time preview** ပြပေးပါမည်
4. ကြိုက်သော theme ကို Enter နှိပ်၍ ရွေးပါ

---

## Built-in Themes

Zed တွင် theme အမျိုးမျိုး ပါဝင်သည်:

### Dark Themes
- **One Dark** - လူကြိုက်များသော dark theme
- **Gruvbox Dark** - warm dark theme
- **Solarized Dark** - classic dark theme
- **Dracula** - colorful dark theme

### Light Themes
- **One Light** - clean light theme
- **Gruvbox Light** - warm light theme
- **Solarized Light** - soft light theme

---

## Light/Dark Mode ပြောင်းခြင်း

### Settings ဖြင့်
```json
{
  "theme": {
    "mode": "system",  // "light", "dark", သို့မဟုတ် "system"
    "light": "One Light",
    "dark": "One Dark"
  }
}
```

### Keyboard ဖြင့်
| macOS | Linux/Windows |
|-------|---------------|
| `Cmd+K Cmd+Shift+T` | `Ctrl+K Ctrl+Shift+T` |

---

## Theme Extension တပ်ဆင်ခြင်း

### နည်းလမ်း ၁ - Extension Manager
1. `Cmd+Shift+X` (macOS) / `Ctrl+Shift+X` (Linux/Windows)
2. "theme" ဟု ရှာပါ
3. Install နှိပ်ပါ

### နည်လမ်း ၂ - Website
https://zed.dev/extensions?filter=themes တွင် ကြည့်ရှုနိုင်သည်

### Theme Gallery
https://zed-themes.com တွင် preview များ ကြည့်ရှုနိုင်သည်

---

## Custom Theme ဖန်တီးခြင်း

### Theme Builder ဖြင့်
https://zed.dev/theme-builder တွင်:
1. အခြေခံ theme တစ်ခု ရွေးပါ
2. အရောင်များ ပြင်ဆင်ပါ
3. Preview ကြည့်ပါ
4. JSON export လုပ်ပါ

### Local Theme File
Theme file ကို ဤနေရာတွင် ထားပါ:
- macOS/Linux: `~/.config/zed/themes/`
- Windows: `%APPDATA%\Zed\themes\`

**ဥပမာ:** `~/.config/zed/themes/my-theme.json`

---

## Theme Overrides

Theme ၏ တစ်စိတ်တစ်ပိုင်းကို override လုပ်ခြင်း:

```json
{
  "theme_overrides": {
    "One Dark": {
      "editor.background": "#1a1b26",
      "syntax": {
        "comment": {
          "font_style": "italic"
        },
        "keyword": {
          "color": "#bb9af7"
        }
      }
    }
  }
}
```

---

## Accent Colors

```json
{
  "theme_overrides": {
    "One Dark": {
      "accents": [
        "#ff0000",  // red
        "#ff7f00",  // orange
        "#ffff00",  // yellow
        "#00ff00",  // green
        "#0000ff",  // blue
        "#8b00ff"   // violet
      ]
    }
  }
}
```

---

## Icon Themes

Icon theme ကိုလည်း ပြင်ဆင်နိုင်သည်:

| macOS | Linux/Windows |
|-------|---------------|
| `Cmd+K Cmd+I` | `Ctrl+K Ctrl+I` |

Built-in icon themes:
- **Zed (Default)**
- **Material Icons**
- **Catppuccin Icons**

---

## Appearance Settings

```json
{
  "ui_font_family": ".SystemUIFont",
  "ui_font_size": 16,
  "buffer_font_family": "JetBrains Mono",
  "buffer_font_size": 16,
  "buffer_line_height": 1.5,
  "theme": {
    "mode": "dark",
    "dark": "Gruvbox Dark"
  }
}
```

---

## နောက်တစ်ဆင့်

[အခန်း (၇) - ကုဒ်ရေးခြင်း (Editing)](../07-editing-ကုဒ်ရေးခြင်း/README.md) သို့ ဆက်လက်လေ့လာပါ။

---

> 📖 **ကိုးကား:** https://zed.dev/docs/themes
