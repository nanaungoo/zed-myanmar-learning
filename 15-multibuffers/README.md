# အခန်း (၁၅) - Multibuffers

## 🎯 ရည်ရွယ်ချက်
Zed editor ၏ multibuffer feature ကို အသုံးပြုပုံကို သင်ယူပါမည်။

---

## Multibuffer ဆိုတာ ဘာလဲ?

Multibuffer သည် **file အများအပြားကို တစ်ပြိုင်နက် edit လုပ်နိုင်သော** feature ဖြစ်သည်:
- 📁 Files အများအပြား တစ်နေရာထဲတွင် ပြခြင်း
- ✏️ Multiple cursors ဖြင့် တစ်ပြိုင်နက် ပြင်ဆင်ခြင်း
- 🔍 Search results ကို တိုက်ရိုက် edit ခြင်း

---

## Multibuffer ဖွင့်သော အခြေအနေများ

Multibuffer သည် အောက်ပါအခြေအနေများတွင် ပေါ်လာသည်:

| အခြေအနေ | ရှင်းလင်းချက် |
|---------|--------------|
| Project Search | `Cmd+Shift+F` ဖြင့် ရှာဖွေသောအခါ |
| Diagnostics | Errors/warnings များ ကြည့်သောအခါ |
| Find References | Symbol references ရှာသောအခါ |
| Go to Definition | Multiple definitions ရှိသောအခါ |
| Project Diff | Git changes ကြည့်သောအခါ |

---

## Multibuffer ထဲတွင် Edit ခြင်း

Multibuffer ထဲတွင် edit လုပ်ခြင်းသည် **ပုံမှန် file တစ်ခု edit လုပ်သကဲ့သို့ပင်**:

1. ပြောင်းလဲချက်များသည် **original files** များထဲတွင် ထင်ဟပ်သည်
2. `Cmd+S` / `Ctrl+S` ဖြင့် **files အားလုံး** save လုပ်နိုင်သည်

---

## Multiple Cursors

Multibuffer ထဲတွင် multiple cursors သုံး၍ တစ်ပြိုင်နက် edit လုပ်ခြင်း:

| လုပ်ဆောင်ချက် | macOS | Linux/Windows |
|----------------|-------|---------------|
| Next match ထည့်ခြင်း | `Cmd+D` | `Ctrl+D` |
| All matches ရွေးခြင်း | `Cmd+Shift+L` | `Ctrl+Shift+L` |
| Mouse ဖြင့် cursor ထည့်ခြင်း | `Alt+Click` | `Alt+Click` |

---

## Source File သို့ သွားခြင်း

Multibuffer ထဲက excerpt တစ်ခု၏ source file ကို ဖွင့်လိုပါက:

| နည်းလမ်း | ရှင်းလင်းချက် |
|----------|--------------|
| Divider line ကို click | Excerpt ကြားက မျဉ်းကို click |
| `editor: open excerpts` | Command Palette ထဲက command |
| Double-click | Settings: `"double_click_in_multibuffer": "open"` |

---

## Project Search ဖြင့် Multibuffer

| macOS | Linux/Windows |
|-------|---------------|
| `Cmd+Shift+F` | `Ctrl+Shift+F` |

1. Search field ထဲတွင် ရှာလိုသော text ရိုက်ပါ
2. ရလဒ်များ multibuffer ထဲတွင် ပေါ်လာသည်
3. ရလဒ်တွင် တိုက်ရိုက် edit လုပ်နိုင်သည်

---

## Diagnostics Multibuffer

| macOS | Linux/Windows |
|-------|---------------|
| `Cmd+Shift+M` | `Ctrl+Shift+M` |

- Errors နှင့် warnings အားလုံးကို တစ်နေရာထဲတွင် ကြည့်ရှုနိုင်သည်
- Error ရှိသော file ကို click ၍ သွားနိုင်သည်

---

## Find References

| macOS | Linux/Windows |
|-------|---------------|
| `Cmd+Click` | `Ctrl+Click` |

Symbol ၏ references အားလုံးကို multibuffer ထဲတွင် ပြသပေးသည်။

---

## Project Diff (Git)

| macOS | Linux/Windows |
|-------|---------------|
| `Ctrl+G D` | `Ctrl+G D` |

- Git changes အားလုံးကို multibuffer ထဲတွင် ကြည့်ရှုနိုင်သည်
- Hunks များကို stage/unstage လုပ်နိုင်သည်

---

## Multibuffer Tips

### Edit All Matches
1. ပြောင်းလိုသော text ကို select လုပ်ပါ
2. `Cmd+Shift+L` / `Ctrl+Shift+L` နှိပ်ပါ
3. ရွေးထားသော matches အားလုံးတွင် cursor ထားပေးသည်
4. တစ်ပြိုင်နက် edit လုပ်ပါ

### Selective Edit
1. `Cmd+D` / `Ctrl+D` ဖြင့် match တစ်ခုချင်းစီ ထည့်ပါ
2. လိုအပ်သော matches များကိုသာ ရွေးပါ
3. Edit လုပ်ပါ

---

## Multibuffer Navigation

| လုပ်ဆောင်ချက် | macOS | Linux/Windows |
|----------------|-------|---------------|
| Next excerpt | `Cmd+Shift+]` | `Ctrl+Shift+]` |
| Previous excerpt | `Cmd+Shift+[` | `Ctrl+Shift+[` |
| Open excerpt | `Cmd+Enter` | `Ctrl+Enter` |

---

## နောက်တစ်ဆင့်

[အခန်း (၁၆) - အဆင့်မြင့် ခေါင်းစဉ်များ](../16-အဆင့်မြင့်ခေါင်းစဉ်များ/README.md) သို့ ဆက်လက်လေ့လာပါ။

---

> 📖 **ကိုးကား:** https://zed.dev/docs/multibuffers
