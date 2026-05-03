# အခန်း (၁၀) - AI အင်္ဂါရပ်များ

## 🎯 ရည်ရွယ်ချက်
Zed editor ၏ AI အင်္ဂါရပ်များကို အသုံးပြုပုံကို သင်ယူပါမည်။

---

## Zed AI အကြောင်း

Zed သည် AI features များကို built-in ပါဝင်သည်:
- 🤖 **Agent Panel** - AI နှင့် စကားပြောခြင်း
- ✨ **Inline Assistant** - ကုဒ်ကို တိုက်ရိုက် ပြင်ဆင်ခြင်း
- 📝 **Edit Prediction** - AI code completion
- 🔧 **MCP Servers** - Tool integration

---

## AI Configuration

### Settings ဖွင့်ခြင်း
```json
{
  "features": {
    "inline_completion_provider": "zed"  // "zed", "copilot", "none"
  }
}
```

### AI ကို လုံးဝ ပိတ်ခြင်း
```json
{
  "disable_ai": true
}
```

---

## Agent Panel

Agent Panel သည် AI နှင့် conversation ပြုလုပ်ရန် ဖြစ်သည်။

| လုပ်ဆောင်ချက် | macOS | Linux/Windows |
|----------------|-------|---------------|
| Agent Panel ဖွင့်ခြင်း | `Cmd+Shift+A` | `Ctrl+Shift+A` |

### Agent Panel ထဲမှာ လုပ်ဆောင်နိုင်သော အရာများ
- ကုဒ်အကြောင်း မေးမြန်းခြင်း
- Code generation ပြုလုပ်ခြင်း
- Bug fix အကြံပြုချက်
- Code explanation

---

## Inline Assistant

ကုဒ်ကို တိုက်ရိုက် ပြင်ဆင်/ဖန်တီးခြင်း:

| လုပ်ဆောင်ချက် | macOS | Linux/Windows |
|----------------|-------|---------------|
| Inline Assistant | `Cmd+Enter` | `Ctrl+Enter` |

### အသုံးပြုပုံ
1. ကုဒ် select လုပ်ပါ
2. `Cmd+Enter` / `Ctrl+Enter` နှိပ်ပါ
3. Instruction ရိုက်ထည့်ပါ
4. Enter နှိပ်ပါ

### ဥပမာ instructions များ
```
"add error handling"
"refactor this function"
"add type hints"
"write unit tests"
"explain this code"
"optimize performance"
```

---

## Edit Prediction (Code Completion)

Zed ၏ AI model "Zeta" ဖြင့် code suggestion ပေးသည်:

- **Single-line** နှင့် **multi-line** suggestions
- `Tab` ဖြင့် accept
- ရိုက်ထည့်နေစဉ် **automatically** ပေါ်လာသည်

### Provider ပြောင်းခြင်း
```json
{
  "features": {
    "inline_completion_provider": "copilot"  // GitHub Copilot
  }
}
```

---

## LLM Providers

Zed သည် LLM providers အမျိုးမျိုးကို support ပြုသည်:

| Provider | အမျိုးအစား |
|----------|------------|
| Anthropic | Claude models |
| OpenAI | GPT models |
| Google | Gemini models |
| Ollama | Local models |
| Zed AI | Built-in (Zeta) |

### API Key ဖြင့် Configuration
Settings ထဲတွင် LLM provider configuration ထည့်ပါ။

---

## Parallel Agents

Threads Sidebar ဖြင့် agent အများအပြား တစ်ပြိုင်နက် run နိုင်သည်:

- Thread အသစ်ဖန်တီးပါ
- Agent နှင့် model ရွေးပါ
- Task ပေးပါ
- တစ်ပြိုင်နက် run ပါ

---

## External Agents

Zed ထဲတွင် external agents များ run နိုင်သည်:

| Agent | အသုံးပြုပုံ |
|-------|------------|
| Claude Agent | Anthropic ၏ CLI agent |
| Gemini CLI | Google ၏ CLI agent |
| Codex | OpenAI ၏ CLI agent |
| Aider | Open-source coding agent |

---

## MCP (Model Context Protocol)

MCP servers ဖြင့် AI agent များကို tools များ ထပ်တိုးနိုင်သည်:

```json
{
  "mcp_servers": {
    "my-server": {
      "command": "npx",
      "args": ["-y", "my-mcp-server"]
    }
  }
}
```

---

## Tool Permissions

AI agent များ ဘာတွေ လုပ်ခွင့်ရှိမရှိ ထိန်းချုပ်ခြင်း:

- File read/write permissions
- Terminal command execution
- Network access

---

## AI Rules

AI behavior ကို rules ဖြင့် ပုံဖော်ခြင်း:

| Command | ရှင်းလင်းချက် |
|---------|--------------|
| `agent: open rules library` | Rules library ဖွင့်ခြင်း |

---

## Privacy & Security

- AI data sharing သည် **opt-in** ဖြစ်သည်
- Own API keys သုံးပါက Zed သည် data မထားပါ
- Open source - code ကို ကြည့်ရှုနိုင်သည်

---

## AI Subscription

Zed hosted models သုံးပါက subscription လိုအပ်သည်:
- Free tier ရှိသည်
- Paid plans များ ရရှိနိုင်သည်

---

## နောက်တစ်ဆင့်

[အခန်း (၁၁) - Extension များ](../11-extension-များ/README.md) သို့ ဆက်လက်လေ့လာပါ။

---

> 📖 **ကိုးကား:** https://zed.dev/docs/ai/overview
