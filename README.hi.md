🌐 🇷🇺 [Русский](README.md) | 🇬🇧 [English](README.en.md) | 🇪🇸 [Español](README.es.md) | 🇧🇷 [Português (Brasil)](README.pt-BR.md) | 🇮🇩 [Bahasa Indonesia](README.id.md) | 🇮🇳 [हिन्दी](README.hi.md)

# Aerolink — वीडियो के सभी कमांड (macOS और Windows)

> **ज़रूरी:** Aerolink के दो अलग-अलग endpoint हैं:
> - Claude (Anthropic): `https://capi.aerolink.lat`
> - GPT (OpenAI/Responses): `https://cgapi.aerolink.lat`
>
> किसी भी कमांड से पहले — OpenCode में अपनी key डालें: Settings → Providers → Anthropic (और OpenAI) → अपनी Aerolink key पेस्ट करें।

## OpenCode — Claude + GPT एक साथ (अनुशंसित)

दोनों मॉडलों के लिए एक ही config। अगर Claude और GPT कमांड अलग-अलग चलाएँगे, तो दूसरा पहले को overwrite कर देगा और एक मॉडल `invalid x-api-key` के साथ टूट जाएगा।

**macOS** (Terminal):

```bash
mkdir -p ~/.config/opencode && cat > ~/.config/opencode/opencode.json << 'EOF'
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "anthropic": { "options": { "baseURL": "https://capi.aerolink.lat/v1" } },
    "openai": { "options": { "baseURL": "https://cgapi.aerolink.lat/v1" } }
  }
}
EOF
```

**Windows** (PowerShell):

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.config\opencode" | Out-Null
@'
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "anthropic": { "options": { "baseURL": "https://capi.aerolink.lat/v1" } },
    "openai": { "options": { "baseURL": "https://cgapi.aerolink.lat/v1" } }
  }
}
'@ | Set-Content "$HOME\.config\opencode\opencode.json"
```

इसके बाद — OpenCode को पूरी तरह restart करें (Cmd+Q / Windows में विंडो बंद करें)।

## Hermes Agent — Claude

1. Settings → Providers → Custom Endpoints → New endpoint
2. भरें: Provider ID — कोई भी (जैसे `aerolink-claude`); Endpoint URL — `https://capi.aerolink.lat` ⚠️ बिना `/v1`; Default Model — `claude-opus-5`; API Key — आपकी key; Context — Auto
3. Save → Hermes restart करें → provider का मॉडल चुनें

## Hermes Agent — GPT

1. Custom Endpoints → New endpoint
2. भरें: Provider ID — `aerolink-gpt`; Endpoint URL — `https://cgapi.aerolink.lat` ⚠️ बिना `/v1`; Default Model — `gpt-5.6-sol`; API Key — आपकी key; Context — Auto
3. Save
4. टर्मिनल में (macOS में Terminal, Windows में PowerShell):

```bash
hermes config set providers.aerolink-gpt.transport codex_responses
```

5. Hermes restart करें → `aerolink-gpt → gpt-5.6-sol` चुनें

## जाँच (दोनों सिस्टम)

```bash
curl -sS -w '\nHTTP:%{http_code}\n' https://capi.aerolink.lat/v1/messages -H 'x-api-key: AAPKI_KEY' -H 'anthropic-version: 2023-06-01' -H 'content-type: application/json' -d '{"model":"claude-opus-5","max_tokens":16,"messages":[{"role":"user","content":"नमस्ते"}]}'
```

```bash
curl -sS -w '\nHTTP:%{http_code}\n' https://cgapi.aerolink.lat/responses -H 'Authorization: Bearer AAPKI_KEY' -H 'Content-Type: application/json' -d '{"model":"gpt-5.6-sol","input":"नमस्ते"}'
```

limit संदेश के साथ `HTTP:402` = सब कुछ सही से जुड़ा है, बस 5 घंटे की विंडो रीसेट होने का इंतज़ार करें।

## आम एरर

| एरर | कारण | समाधान |
|---|---|---|
| `invalid x-api-key` | GPT कमांड ने config को overwrite किया, baseURL रीसेट हो गया | ऊपर वाला combined config इस्तेमाल करें |
| `403 blocked` / Cloudflare | WAF IP/user-agent से ब्लॉक करता है | VPN चालू करें या सर्वर बदलें |
| `402 Payment Required` | 5 घंटे की विंडो के $5 खत्म | रीसेट का इंतज़ार करें या top up करें |
| GPT पर Hermes `403` | transport सेट नहीं है | `hermes config set providers.aerolink-gpt.transport codex_responses` चलाएँ |

## बोनस: last login के बिना साफ़ टर्मिनल (macOS)

```bash
touch ~/.hushlogin
cat ~/.zprofile          # पहले देखें क्या है
sed -i '' '2d' ~/.zprofile  # अगर दूसरी लाइन में brew की एरर है तो वो हटा देगा
```
