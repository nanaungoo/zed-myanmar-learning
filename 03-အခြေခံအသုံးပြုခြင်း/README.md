# အခန်း (၃) - အခြေခံ အသုံးပြုခြင်း

## 🎯 ရည်ရွယ်ချက်
Zed editor ကို နေ့စဉ် အသုံးပြုပုံ အခြေခံများကို သင်ယူပါမည်။

---

## Welcome Page

Zed ကို ပထမဆုံးအကြိမ် ဖွင့်သောအခါ **Welcome Page** ပေါ်လာပါမည်။ ၎င်းတွင်:
- 📂 Folder ဖွင့်ခြင်း
- 📥 Repository clone ခြင်း
- 📖 Documentation ကြည့်ခြင်း

တို့ကို လုပ်ဆောင်နိုင်ပါသည်။

---

## Project ဖွင့်ခြင်း

### Terminal မှ
```bash
# Folder ဖွင့်ခြင်း
zed ~/projects/my-app

# လက်ရှိ folder
zed .
```

### Editor ထဲမှ
| လုပ်ဆောင်ချက် | macOS | Linux/Windows |
|----------------|-------|---------------|
| Folder ဖွင့်ခြင်း | `Cmd+O` | `Ctrl+O` |
| File အသစ်ဖန်တီးခြင်း | `Cmd+N` | `Ctrl+N` |

---

## Command Palette

**Command Palette** သည် Zed ၏ အရေးကြီးဆုံး feature ဖြစ်သည်။ Zed ရဲ့ လုပ်ဆောင်ချက် အားလုံးနီးပါးကို ၎င်းမှတစ်ဆင့် လုပ်ဆောင်နိုင်သည်။

| ဖွင့်နည်း | macOS | Linux/Windows |
|----------|-------|---------------|
| Command Palette | `Cmd+Shift+P` | `Ctrl+Shift+P` |

**အသုံးပြုပုံ:**
1. `Cmd+Shift+P` ကို နှိပ်ပါ
2. လုပ်ဆောင်ချင်သော command ကို ရိုက်ရှာပါ
3. Enter နှိပ်၍ run ပါ

---

## File ရှာဖွေခြင်း နှင့် ဖွင့်ခြင်း

### File Finder
| လုပ်ဆောင်ချက် | macOS | Linux/Windows |
|----------------|-------|---------------|
| File ရှာဖွေခြင်း | `Cmd+P` | `Ctrl+P` |

- filename ၏ အစိတ်အပိုင်းတစ်ခု ရိုက်ထည့်ပါ
- fuzzy matching ကြောင့် တိကျစွာ ရိုက်စရာ မလိုပါ
- Enter နှိပ်၍ ဖွင့်ပါ

### Project Search (တစ်ခုလုံးရှာဖွေခြင်း)
| လုပ်ဆောင်ချက် | macOS | Linux/Windows |
|----------------|-------|---------------|
| Project ထဲမှာ ရှာဖွေခြင်း | `Cmd+Shift+F` | `Ctrl+Shift+F` |

- ရှာလိုသော text ရိုက်ထည့်ပါ
- ရလဒ်များကို multibuffer တွင် ပြပေးပါမည်
- ရလဒ်တွင် တိုက်ရိုက် ပြင်ဆင်နိုင်ပါသည်

---

## Editor Navigation

### Tab Management
| လုပ်ဆောင်ချက် | macOS | Linux/Windows |
|----------------|-------|---------------|
| Tab ပိတ်ခြင်း | `Cmd+W` | `Ctrl+W` |
| Tab ပြန်ဖွင့်ခြင်း | `Cmd+Shift+T` | `Ctrl+Shift+T` |
| Tab အကြား ပြောင်းခြင်း | `Ctrl+Tab` | `Ctrl+Tab` |
| Next tab | `Cmd+Shift+]` | `Ctrl+PageDown` |
| Previous tab | `Cmd+Shift+[` | `Ctrl+PageUp` |

### Split Editor
| လုပ်ဆောင်ချက် | macOS | Linux/Windows |
|----------------|-------|---------------|
| အလျားလိုက် split | `Cmd+\` | `Ctrl+\` |
| ဒေါင်လိုက် split | `Cmd+Shift+\` | `Ctrl+Shift+\` |

---

## Project Panel (File Tree)

| လုပ်ဆောင်ချက် | macOS | Linux/Windows |
|----------------|-------|---------------|
| Project Panel ဖွင့်/ပိတ် | `Cmd+Shift+E` | `Ctrl+Shift+E` |
| File အသစ်ဖန်တီးခြင်း | Panel ထဲတွင် `A` | Panel ထဲတွင် `A` |
| Folder အသစ်ဖန်တီးခြင်း | Panel ထဲတွင် `Shift+A` | Panel ထဲတွင် `Shift+A` |
| ပြန်အမည်ပေးခြင်း | Panel ထဲတွင် `R` | Panel ထဲတွင် `R` |
| ဖျက်ခြင်း | Panel ထဲတွင် `Delete` | Panel ထဲတွင် `Delete` |

---

## Basic Editing

| လုပ်ဆောင်ချက် | macOS | Linux/Windows |
|----------------|-------|---------------|
| Undo | `Cmd+Z` | `Ctrl+Z` |
| Redo | `Cmd+Shift+Z` | `Ctrl+Shift+Z` |
| Copy | `Cmd+C` | `Ctrl+C` |
| Paste | `Cmd+V` | `Ctrl+V` |
| Cut | `Cmd+X` | `Ctrl+X` |
| Select All | `Cmd+A` | `Ctrl+A` |
| Save | `Cmd+S` | `Ctrl+S` |
| Save All | `Cmd+Shift+S` | `Ctrl+Shift+S` |

---

## Go to Definition & References

| လုပ်ဆောင်ချက် | macOS | Linux/Windows |
|----------------|-------|---------------|
| Go to Definition | `F12` | `F12` |
| Peek Definition | `Alt+F12` | `Alt+F12` |
| Find References | `Shift+F12` | `Shift+F12` |
| Go Back | `Ctrl+-` | `Ctrl+-` |
| Go Forward | `Ctrl+Shift+-` | `Ctrl+Shift+-` |

---

## Symbol Navigation

| လုပ်ဆောင်ချက် | macOS | Linux/Windows |
|----------------|-------|---------------|
| File ထဲက symbol | `Cmd+Shift+O` | `Ctrl+Shift+O` |
| Project ထဲက symbol | `Cmd+T` | `Ctrl+T` |

---

## Outline Panel

| လုပ်ဆောင်ချက် | macOS | Linux/Windows |
|----------------|-------|---------------|
| Outline Panel | `Cmd+Shift+B` | `Ctrl+Shift+B` |

---

## နေ့စဉ် Workflow နမူနာ

```
1. Zed ဖွင့်ပါ           →  terminal: zed ~/project
2. File ရှာပါ            →  Cmd+P → filename ရိုက်ပါ
3. ကုဒ်ပြင်ပါ            →  တိုက်ရိုက်ရိုက်ထည့်ပါ
4. Definition ကြည့်ပါ    →  F12 နှိပ်ပါ
5. Project ထဲမှာ ရှာပါ   →  Cmd+Shift+F
6. Save လုပ်ပါ           →  Cmd+S
```

---

## နောက်တစ်ဆင့်

[အခန်း (၄) - Settings များ ပြင်ဆင်ခြင်း](../04-setting-များ/README.md) သို့ ဆက်လက်လေ့လာပါ။

---

> 📖 **ကိုးကား:** https://zed.dev/docs/getting-started
