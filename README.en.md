🌐 🇷🇺 [Русский](README.md) | 🇬🇧 [English](README.en.md) | 🇪🇸 [Español](README.es.md) | 🇧🇷 [Português (Brasil)](README.pt-BR.md) | 🇮🇩 [Bahasa Indonesia](README.id.md) | 🇮🇳 [हिन्दी](README.hi.md)

- [OpenCode — Claude + GPT together (recommended)](#opencode--claude--gpt-together-recommended)
- [Hermes Agent — Claude](#hermes-agent--claude)
- [Hermes Agent — GPT](#hermes-agent--gpt)
- [Check (both systems)](#check-both-systems)
- [Common errors](#common-errors)

# Aerolink — all commands from the video (macOS & Windows)

## OpenCode — Claude + GPT together (recommended)

One config for both models. If you run the Claude and GPT commands separately, the second overwrites the first and one model breaks with `invalid x-api-key`.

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

Then fully restart OpenCode (Cmd+Q / close the window on Windows).

## Hermes Agent — Claude

1. Settings → Providers → Custom Endpoints → New endpoint
2. Fill in: Provider ID — any (e.g. `aerolink-claude`); Endpoint URL — `https://capi.aerolink.lat`; Default Model — `claude-opus-5`; API Key — your key; Context — Auto
3. Save → restart Hermes → pick the provider's model

## Hermes Agent — GPT

1. Custom Endpoints → New endpoint
2. Fill in: Provider ID — `aerolink-gpt`; Endpoint URL — `https://cgapi.aerolink.lat`; Default Model — `gpt-5.6-sol`; API Key — your key; Context — Auto
3. Save
4. In a terminal (Terminal on macOS, PowerShell on Windows):

```bash
hermes config set providers.aerolink-gpt.transport codex_responses
```

5. Restart Hermes → pick `aerolink-gpt → gpt-5.6-sol`

## Check (both systems)

```bash
curl -sS -w '\nHTTP:%{http_code}\n' https://capi.aerolink.lat/v1/messages -H 'x-api-key: YOUR_KEY' -H 'anthropic-version: 2023-06-01' -H 'content-type: application/json' -d '{"model":"claude-opus-5","max_tokens":16,"messages":[{"role":"user","content":"hi"}]}'
```

```bash
curl -sS -w '\nHTTP:%{http_code}\n' https://cgapi.aerolink.lat/responses -H 'Authorization: Bearer YOUR_KEY' -H 'Content-Type: application/json' -d '{"model":"gpt-5.6-sol","input":"hi"}'
```

`HTTP:402` with a limit message = everything is connected correctly, just wait for the 5-hour window to reset.

## Common errors

| Error | Cause | Fix |
|---|---|---|
| `invalid x-api-key` | GPT command overwrote the config, baseURL reset | Use the combined config above |
| `403 blocked` / Cloudflare | WAF blocks by IP/user-agent | Enable VPN or switch server |
| `402 Payment Required` | $5 in the 5-hour window ran out | Wait for reset or top up |
| Hermes `403` on GPT | transport not set | Run `hermes config set providers.aerolink-gpt.transport codex_responses` |

## Useful links

- [Aerolink](https://aerolink.lat)
- [OpenCode (desktop)](https://opencode.ai/download)
- [Hermes Agent](https://hermes-agent.nousresearch.com)
- [Flow VPN](https://floweb.club)
- [Antarctic Wallet (foreign cards)](https://t.me/antarctic_wallet_bot/app?startapp=ref_ba0fa13bee)
