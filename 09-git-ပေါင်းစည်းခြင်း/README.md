# အခန်း (၉) - Git ပေါင်းစည်းခြင်း

## 🎯 ရည်ရွယ်ချက်
Zed editor ထဲမှ Git အသုံးပြုပုံကို သင်ယူပါမည်။

---

## Git Panel

Git Panel သည် working tree state, staging area, branch information များကို ပြသပေးသည်။

| လုပ်ဆောင်ချက် | macOS | Linux/Windows |
|----------------|-------|---------------|
| Git Panel toggle | Command Palette | Command Palette |
| Git icon | Status bar ထဲက | Status bar ထဲက |

---

## Git Panel ထဲမှာ ကြည့်ရှုနိုင်သော အရာများ

- 📁 Active repository နှင့် branch
- 📝 ပြောင်းလဲထားသော files များ
- ✅ Staging state
- ⚠️ Merge conflicts

---

## Project Diff

Project Diff တွင် Git changes အားလုံးကို ကြည့်ရှုနိုင်သည်:

| လုပ်ဆောင်ချက် | macOS | Linux/Windows |
|----------------|-------|---------------|
| Project Diff | `Ctrl+G D` | `Ctrl+G D` |

**Diff View အမျိုးအစားများ:**
- **Split** - ဘေးချင်းယှဉ်ကြည့်ခြင်း (default)
- **Unified** - တစ်ကြောင်းထဲတွင် ပြခြင်း

```json
{
  "diff_view_style": "unified"
}
```

---

## Staging Workflow

### Project Diff ဖြင့်
| လုပ်ဆောင်ချက် | macOS | Linux/Windows |
|----------------|-------|---------------|
| Stage & next | `Cmd+Y` | `Alt+Y` |
| Stage all | `Cmd+Ctrl+Y` | `Ctrl+Space` |
| Commit | `Cmd+Enter` | `Ctrl+Enter` |

### Git Panel ဖြင့်
1. Commit message ရိုက်ထည့်ပါ
2. Files များကို checkbox ဖြင့် stage/unstage လုပ်ပါ
3. Commit button နှိပ်ပါ

---

## Committing

### Git Panel Commit
- Commit message ရိုက်ပါ
- `Cmd+Enter` / `Ctrl+Enter` နှိပ်ပါ
- Staged changes အားလုံး commit ဖြစ်ပါမည်

### Expanded Commit Editor
| macOS | Linux/Windows |
|-------|---------------|
| `Shift+Escape` | `Shift+Escape` |

### Commit Undo
Git Panel ထဲတွင် **"Uncommit"** button ကို နှိပ်ပါ
- `git reset HEAD~ --soft` ကို run ပေးသည်

---

## Branch Management

### Branch ဖန်တီး/ပြောင်းခြင်း

| Command | ရှင်းလင်းချက် |
|---------|--------------|
| `git: branch` | Branch အသစ်ဖန်တီးခြင်း |
| `git: switch` | Branch ပြောင်းခြင်း |
| `git: checkout branch` | Branch checkout ခြင်း |

### Branch ဖျက်ခြင်း
1. `git: switch` ဖွင့်ပါ
2. ဖျက်လိုသော branch ကို ရှာပါ
3. Delete option ကို ရွေးပါ

---

## Fetch, Push, Pull

| Command | ရှင်းလင်းချက် |
|---------|--------------|
| `git: fetch` | Remote changes ဆွဲခြင်း |
| `git: push` | Local changes တင်ခြင်း |
| `git: pull` | Remote changes ဆွဲယူခြင်း |

Git Panel ထဲက button များဖြင့်လည်း လုပ်ဆောင်နိုင်သည်။

---

## Remotes

Repository ထဲတွင် remote အများအပြားရှိပါက:
- Git Panel ထဲတွင် remote selector ပေါ်လာသည်
- Push/Pull လုပ်သောအခါ remote ရွေးနိုင်သည်

---

## File History

File ၏ commit history ကြည့်ရှုခြင်း:

1. Project Panel ထဲက file ကို right-click
2. "View File History" ရွေးပါ

သို့မဟုတ် Command Palette ထဲတွင် `file history` ဟု ရှာပါ။

---

## Git Worktrees

Worktree သည် repository ၏ multiple checkouts များကို တစ်ပြိုင်နက်ထားရှိနိုင်သည်:

| Command | ရှင်းလင်းချက် |
|---------|--------------|
| `git: worktree` | Worktree picker ဖွင့်ခြင်း |

**Worktree ဖြင့်:**
- Branch အများအပြားတွင် တစ်ပြိုင်နက် အလုပ်လုပ်နိုင်ခြင်း
- Stash လုပ်စရာ မလိုခြင်း
- Agent workflows အတွက် worktree isolation

---

## Merge Conflicts

Merge conflict ဖြစ်သောအခါ:

### ကြည့်ရှုခြင်း
- Git Panel ထဲတွင် warning icon ပြသည်
- Project Diff ထဲတွင် conflict regions ကို highlight ပြသည်
- 🟢 Current branch - green
- 🔵 Incoming branch - blue

### ဖြေရှင်းခြင်း
Conflict region တစ်ခုချင်းစီတွင်:
- **Use [branch-name]** - branch တစ်ခုကိုသာ ယူခြင်း
- **Use Both** - နှစ်ခုလုံး ယူခြင်း

### လက်ဖြင့် ပြင်ဆင်ခြင်း
Conflict markers များကို ဖျက်ပါ:
```
<<<<<<< HEAD
your changes
=======
incoming changes
>>>>>>> branch-name
```

---

## Stashing

### Stash ဖန်တီးခြင်း
| Command | ရှင်းလင်းချက် |
|---------|--------------|
| `git: stash all` | Changes အားလုံး stash ခြင်း |

### Stash ကြည့်/စီမံခြင်း
| Command | ရှင်းလင်းချက် |
|---------|--------------|
| `git: view stash` | Stash list ကြည့်ခြင်း |
| `git: stash apply` | Stash အသုံးပြုခြင်း |
| `git: stash pop` | Stash apply & remove |

### Stash Diff View
| Keybinding | လုပ်ဆောင်ချက် |
|-----------|--------------|
| `Ctrl+Space` | Apply stash |
| `Ctrl+Shift+Space` | Pop stash |
| `Ctrl+Shift+Backspace` | Drop stash |

---

## Git Blame

Inline blame ကို ပိတ်/ဖွင့်ခြင်း:

Settings ထဲတွင် `Version Control > Inline Git Blame` ကို ရှာပါ။

---

## AI Commit Message

AI ဖြင့် commit message ဖန်တီးခြင်း:

| macOS | Linux/Windows |
|-------|---------------|
| `Alt+Tab` | `Alt+L` |

Git Panel commit message editor ထဲတွင်:
1. Pencil icon ကို နှိပ်ပါ
2. သို့မဟုတ် `Alt+Tab` / `Alt+L` နှိပ်ပါ

---

## Gutter Indicators

| အရောင် | အဓိပ္ပာယ် |
|--------|---------|
| 🟢 Green | Lines အသစ် ထည့်ထားခြင်း |
| 🔵 Blue | Lines ပြောင်းထားခြင်း |
| 🔴 Red | Lines ဖျက်ထားခြင်း |

---

## Word Diff

ပြောင်းလဲထားသော lines ထဲက စာလုံးများကို highlight ပြခြင်း:

```json
{
  "word_diff_enabled": true
}
```

---

## နောက်တစ်ဆင့်

[အခန်း (၁၀) - AI အင်္ဂါရပ်များ](../10-ai-အင်္ဂါရပ်များ/README.md) သို့ ဆက်လက်လေ့လာပါ။

---

> 📖 **ကိုးကား:** https://zed.dev/docs/git
