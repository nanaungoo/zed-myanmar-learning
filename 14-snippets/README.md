# အခန်း (၁၄) - Snippets

## 🎯 ရည်ရွယ်ချက်
Zed editor ၏ snippet system ကို အသုံးပြုပုံကို သင်ယူပါမည်။

---

## Snippets ဆိုတာ ဘာလဲ?

Snippets များဖြင့် **reusable code templates** များ ဖန်တီးနိုင်သည်:
- 📝 Code boilerplate လျှော့ခြင်း
- ⚡ ရိုက်ထည့်ချိန် သက်သာခြင်း
- 🎯 Tab stops ဖြင့် cursor ရွေ့ခြင်း

---

## Snippet Configuration

### Snippet File ဖွင့်ခြင်း
| Command | ရှင်းလင်းချက် |
|---------|--------------|
| `snippets: configure snippets` | Snippet file ဖွင့်/ဖန်တီးခြင်း |
| `snippets: open folder` | Snippet directory ဖွင့်ခြင်း |

**တည်နေရာ:** `~/.config/zed/snippets/`

---

## Snippet ပုံစံ

```json
{
  "Snippet Name": {
    "prefix": "trigger",
    "body": [
      "line 1",
      "line 2 with ${1:placeholder}",
      "$0"
    ],
    "description": "Description of the snippet"
  }
}
```

### ရှင်းလင်းချက်
| Field | ရှင်းလင်းချက် |
|-------|--------------|
| `prefix` | Trigger word |
| `body` | Snippet content (array of lines) |
| `description` | ရှင်းလင်းချက် |

### Tab Stops
| Syntax | ရှင်းလင်းချက် |
|--------|--------------|
| `$1`, `$2`, ... | Tab stop positions |
| `${1:default}` | Default value ပါသော tab stop |
| `$0` | Final cursor position |

---

## Snippet နမူနာများ

### JavaScript - Console Log
```json
{
  "Log to console": {
    "prefix": "log",
    "body": [
      "console.log($1);",
      "$0"
    ],
    "description": "console.log() ထည့်ခြင်း"
  }
}
```

### JavaScript - Function
```json
{
  "Arrow Function": {
    "prefix": "af",
    "body": [
      "const ${1:name} = (${2:params}) => {",
      "  $0",
      "};"
    ],
    "description": "Arrow function ထည့်ခြင်း"
  }
}
```

### Python - Function
```json
{
  "Python Function": {
    "prefix": "def",
    "body": [
      "def ${1:name}(${2:params}):",
      "    \"\"\"${3:docstring}\"\"\"",
      "    $0"
    ],
    "description": "Python function ထည့်ခြင်း"
  }
}
```

### Python - Class
```json
{
  "Python Class": {
    "prefix": "class",
    "body": [
      "class ${1:Name}:",
      "    \"\"\"${2:docstring}\"\"\"",
      "",
      "    def __init__(self${3:, params}):",
      "        $0"
    ],
    "description": "Python class ထည့်ခြင်း"
  }
}
```

### React - Component
```json
{
  "React Component": {
    "prefix": "rfc",
    "body": [
      "import React from 'react';",
      "",
      "const ${1:Component} = () => {",
      "  return (",
      "    <div>",
      "      $0",
      "    </div>",
      "  );",
      "};",
      "",
      "export default ${1:Component};"
    ],
    "description": "React functional component"
  }
}
```

### HTML - Boilerplate
```json
{
  "HTML Boilerplate": {
    "prefix": "html5",
    "body": [
      "<!DOCTYPE html>",
      "<html lang=\"en\">",
      "<head>",
      "  <meta charset=\"UTF-8\">",
      "  <meta name=\"viewport\" content=\"width=device-width, initial-scale=1.0\">",
      "  <title>${1:Title}</title>",
      "</head>",
      "<body>",
      "  $0",
      "</body>",
      "</html>"
    ],
    "description": "HTML5 boilerplate"
  }
}
```

---

## Scopes

Snippet scope ကို language name ဖြင့် သတ်မှတ်သည်:

| Scope | Filename |
|-------|---------|
| Global | `snippets.json` |
| Python | `python.json` |
| JavaScript | `javascript.json` |
| TypeScript | `typescript.json` |
| JSX | `javascript.json` |
| TSX | `typescript.json` |
| Plain Text | `plaintext.json` |

---

## အသုံးပြုပုံ

1. ကုဒ်ရေးနေစဉ် prefix ရိုက်ပါ
2. Autocomplete ထဲတွင် snippet ပေါ်လာသည်
3. `Tab` ဖြင့် expand
4. `Tab` ဖြင့် tab stop တစ်ခုချင်းစီ ရွေ့ပါ
5. `$0` ရောက်ပြီးနောက် cursor ရပ်သည်

---

## Linked Placeholders

တူညီသော value ပါသော placeholders များသည် **linked** ဖြစ်သည်:

```json
{
  "For Loop": {
    "prefix": "for",
    "body": [
      "for (let ${1:i} = 0; ${1:i} < ${2:length}; ${1:i}++) {",
      "  $0",
      "}"
    ]
  }
}
```

`${1:i}` ကို ပြင်ပါက တူညီသော placeholder အားလုံး ပြောင်းသွားသည်။

---

## Escaping

`$` သင်္ကေတကို snippet ထဲတွင် သုံးလိုပါက escape လုပ်ပါ:

```json
{
  "body": ["\\\\$var"]  // $var အဖြစ် ပြသည်
}
```

---

## Limitations

- Prefix တစ်ခုသာ အသုံးပြုနိုင်သည်
- JSON format သာ support ပြုသည်

---

## နောက်တစ်ဆင့်

[အခန်း (၁၅) - Multibuffers](../15-multibuffers/README.md) သို့ ဆက်လက်လေ့လာပါ။

---

> 📖 **ကိုးကား:** https://zed.dev/docs/snippets
