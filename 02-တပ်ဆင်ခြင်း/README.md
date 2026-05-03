# အခန်း (၂) - တပ်ဆင်ခြင်း

## 🎯 ရည်ရွယ်ချက်
Zed editor ကို သင့်စက်ထဲတွင် တပ်ဆင်ပုံကို သင်ယူပါမည်။

---

## macOS တွင် တပ်ဆင်ခြင်း

### Homebrew ဖြင့် (အကြံပြုထားသော နည်းလမ်း)
```bash
brew install zed
```

### ဒေါင်းလုဒ်ဖြင့်
1. https://zed.dev/download သို့ သွားပါ
2. macOS version ကို ဒေါင်းလုဒ်လုပ်ပါ
3. .dmg file ကို double-click ဖွင့်ပါ
4. Applications folder ထဲသို့ ဆွဲထည့်ပါ

### Command line shortcut တပ်ဆင်ခြင်း
Zed ကို terminal မှ ဖွင့်လိုပါက:
```
Zed menu → Install CLI
```
သို့မဟုတ်
```bash
# Terminal တွင် ရိုက်ထည့်ပါ
zed
```

---

## Linux တွင် တပ်ဆင်ခြင်း

### Install Script ဖြင့် (အကြံပြုထားသော နည်းလမ်း)
```bash
curl -f https://zed.dev/install.sh | sh
```

### လက်ဖြင့် တပ်ဆင်ခြင်း
```bash
# GitHub releases မှ tarball ဒေါင်းလုဒ်လုပ်ပါ
# https://github.com/zed-industries/zed/releases

# Extract လုပ်ပါ
tar -xjf zed-linux-x86_64.tar.bz2

# PATH ထဲသို့ ထည့်ပါ
sudo mv zed /usr/local/bin/
```

### Flatpak ဖြင့်
```bash
flatpak install flathub dev.zed.Zed
```

---

## Windows တွင် တပ်ဆင်ခြင်း

1. https://zed.dev/download သို့ သွားပါ
2. Windows version ကို ဒေါင်းလုဒ်လုပ်ပါ
3. .exe installer ကို run ပါ
4. Setup wizard အတိုင်း လုပ်ဆောင်ပါ

---

## တပ်ဆင်ပြီးနောက် စစ်ဆေးခြင်း

```bash
# Zed version ကို စစ်ဆေးခြင်း
zed --version

# Zed ကို ဖွင့်ခြင်း
zed
```

---

## CLI Commands များ

Zed CLI ကို အသုံးပြု၍ ဖွင့်နိုင်သော နည်းလမ်းများ:

```bash
# File တစ်ခုတည်း ဖွင့်ခြင်း
zed main.py

# Directory ဖွင့်ခြင်း
zed ~/projects/my-app

# Line number သီးသန့် ဖွင့်ခြင်း
zed main.py:42

# Multiple files ဖွင့်ခြင်း
zed file1.py file2.py

# Diff ကြည့်ခြင်း
zed --diff file1.txt file2.txt

# လက်ရှိ directory ဖွင့်ခြင်း
zed .
```

---

## တပ်ဆင်ခြင်း ပြဿနာများ ဖြေရှင်းခြင်း

### macOS: "Zed is damaged" ဟု ပြပါက
```bash
xattr -cr /Applications/Zed.app
```

### Linux: Permission error
```bash
chmod +x /usr/local/bin/zed
```

### Command not found
```bash
# PATH ကို စစ်ဆေးပါ
echo $PATH

# Zed binary ရှိမရှိ စစ်ဆေးပါ
which zed
```

---

## နောက်တစ်ဆင့်

[အခန်း (၃) - အခြေခံ အသုံးပြုခြင်း](../03-အခြေခံအသုံးပြုခြင်း/README.md) သို့ ဆက်လက်လေ့လာပါ။

---

> 📖 **ကိုးကား:** https://zed.dev/docs/installation
