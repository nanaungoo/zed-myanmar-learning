# ❓ Zed FAQ - အမေးအဖြေများ

---

## Q: Zed က VS Code ထက် ပိုကောင်းသလား?

**A:** တစ်ခုနှင့်တစ်ခု ကွဲပြားပါသည်:

| အကြောင်းအရာ | Zed | VS Code |
|---|---|---|
| အမြန်နှုန်း | ⭐⭐⭐⭐⭐ (Rust) | ⭐⭐⭐ (Electron) |
| Extension များ | ⭐⭐⭐ (တိုးတက်နေ) | ⭐⭐⭐⭐⭐ |
| AI Features | ⭐⭐⭐⭐⭐ (built-in) | ⭐⭐⭐⭐ (Copilot) |
| Collaboration | ⭐⭐⭐⭐⭐ (built-in) | ⭐⭐⭐ (Live Share) |
| အခမဲ့ | ✅ | ✅ |

---

## Q: Zed ကို အခမဲ့ သုံးနိုင်သလား?

**A:** ဟုတ်ကဲ့! Zed သည် **open-source** ဖြစ်ပြီး အခမဲ့ အသုံးပြုနိုင်ပါသည်။ AI features အတွက်:
- **Own API keys** သုံးပါက အခမဲ့
- **Zed hosted models** သုံးပါက subscription လိုအပ်သည်

---

## Q: Windows တွင် အသုံးပြုနိုင်သလား?

**A:** ဟုတ်ကဲ့! Zed သည် macOS, Linux, Windows အားလုံးတွင် အသုံးပြုနိုင်ပါသည်။

---

## Q: Vim keybindings သုံးနိုင်သလား?

**A:** ဟုတ်ကဲ့! Settings ထဲတွင်:
```json
{
  "vim_mode": true
}
```
ထည့်ပါ။ Helix mode လည်း support ပြုပါသည်။

---

## Q: Language support ဘယ်လောက်ရှိသလဲ?

**A:** Built-in languages 70+ ပါဝင်ပြီး extensions ဖြင့် ထပ်တိုးနိုင်ပါသည်။

---

## Q: VS Code settings ကို import လုပ်နိုင်သလား?

**A:** ဟုတ်ကဲ့! Command Palette → "import vscode settings" ဟု ရိုက်ပါ။

---

## Q: Extensions ဘယ်လို တပ်ဆင်ရမလဲ?

**A:**
1. `Cmd+Shift+X` / `Ctrl+Shift+X` နှိပ်ပါ
2. Extension ရှာပါ
3. Install နှိပ်ပါ

---

## Q: Theme ဘယ်လို ပြောင်းရမလဲ?

**A:**
1. `Cmd+K Cmd+T` / `Ctrl+K Ctrl+T` နှိပ်ပါ
2. Theme ရွေးပါ
3. Enter နှိပ်ပါ

---

## Q: AI features ကို ဘယ်လို သုံးရမလဲ?

**A:**
1. Agent Panel: `Cmd+Shift+A` / `Ctrl+Shift+A`
2. Inline Assistant: ကုဒ် select → `Cmd+Enter` / `Ctrl+Enter`
3. Code completion: ရိုက်ထည့်နေစဉ် Tab ဖြင့် accept

---

## Q: Multiple cursors ဘယ်လို သုံးရမလဲ?

**A:**
- `Cmd+D` / `Ctrl+D` → Next match ထည့်ခြင်း
- `Cmd+Shift+L` / `Ctrl+Shift+L` → All matches ရွေးခြင်း
- `Alt+Click` → Mouse ဖြင့် cursor ထည့်ခြင်း

---

## Q: Terminal ကို ဘယ်လို ဖွင့်ရမလဲ?

**A:** `` Ctrl+` `` နှိပ်ပါ။

---

## Q: Git integration ဘယ်လို အသုံးပြုရမလဲ?

**A:**
- Git Panel: Command Palette → "git panel: toggle"
- Diff: `Ctrl+G D`
- Commit: Git Panel ထဲတွင် message ရိုက် → `Cmd+Enter`

---

## Q: Performance နှေးနေပါက?

**A:**
1. Extensions များကို တစ်ခုချင်းပိတ်၍ စစ်ဆေးပါ
2. GPU acceleration ဖွင့်ထားခြင်း ရှိ/မရှိ စစ်ဆေးပါ
3. Large file mode သုံးပါ

---

## Q: Language server မအလုပ်လုပ်ပါက?

**A:**
1. Extension တပ်ဆင်ထားခြင်း ရှိ/မရှိ စစ်ဆေးပါ
2. `Cmd+Shift+P` → "reload" ဖြင့် reload ပါ
3. Extension ကို uninstall → reinstall ပါ

---

## Q: Zed ကို ဘယ်လို contribute လုပ်ရမလဲ?

**A:**
1. GitHub: https://github.com/zed-industries/zed
2. Fork → Branch → Code → PR
3. Discord: https://discord.com/invite/zedindustries

---

## Q: Zed ရဲ့ keyboard shortcut ကို ဘယ်လို customize လုပ်ရမလဲ?

**A:**
1. `Cmd+K Cmd+S` / `Ctrl+K Ctrl+S` နှိပ်ပါ
2. Keymap Editor ထဲတွင် ပြင်ဆင်ပါ
3. သို့မဟုတ် `~/.config/zed/keymap.json` ကို တိုက်ရိုက် edit ပါ

---

## Q: Snippets ဘယ်လို ဖန်တီးရမလဲ?

**A:**
1. `Cmd+Shift+P` → "snippets: configure snippets"
2. Language ရွေးပါ
3. JSON format ဖြင့် snippet ထည့်ပါ

---

## Q: Task ဘယ်လို run ရမလဲ?

**A:**
1. `Cmd+Shift+P` → "task: spawn"
2. Task ရွေးပါ
3. သို့မဟုတ် `Cmd+Alt+R` / `Ctrl+Shift+R` ဖြင့် last task rerun

---

> 💡 **နောက်ထပ် မေးခွန်းများ ရှိပါက:** https://zed.dev/docs တွင် ကြည့်ရှုနိုင်ပါသည်။
