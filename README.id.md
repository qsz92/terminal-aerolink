🌐 🇷🇺 [Русский](README.md) | 🇬🇧 [English](README.en.md) | 🇪🇸 [Español](README.es.md) | 🇧🇷 [Português (Brasil)](README.pt-BR.md) | 🇮🇩 [Bahasa Indonesia](README.id.md) | 🇮🇳 [हिन्दी](README.hi.md)

- [OpenCode — Claude + GPT sekaligus (disarankan)](#opencode--claude--gpt-sekaligus-disarankan)
- [Hermes Agent — Claude](#hermes-agent--claude)
- [Hermes Agent — GPT](#hermes-agent--gpt)
- [Pengecekan (kedua sistem)](#pengecekan-kedua-sistem)
- [Error umum](#error-umum)

# Aerolink — semua perintah dari video (macOS dan Windows)

## OpenCode — Claude + GPT sekaligus (disarankan)

Satu config untuk kedua model. Jika Anda menjalankan perintah Claude dan GPT terpisah, yang kedua akan menimpa yang pertama dan salah satu model error dengan `invalid x-api-key`.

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

Setelah itu — restart OpenCode sepenuhnya (Cmd+Q / tutup jendela di Windows).

## Hermes Agent — Claude

1. Settings → Providers → Custom Endpoints → New endpoint
2. Isi: Provider ID — bebas (mis. `aerolink-claude`); Endpoint URL — `https://capi.aerolink.lat`; Default Model — `claude-opus-5`; API Key — kunci Anda; Context — Auto
3. Save → restart Hermes → pilih model provider

## Hermes Agent — GPT

1. Custom Endpoints → New endpoint
2. Isi: Provider ID — `aerolink-gpt`; Endpoint URL — `https://cgapi.aerolink.lat`; Default Model — `gpt-5.6-sol`; API Key — kunci Anda; Context — Auto
3. Save
4. Di terminal (Terminal di macOS, PowerShell di Windows):

```bash
hermes config set providers.aerolink-gpt.transport codex_responses
```

5. Restart Hermes → pilih `aerolink-gpt → gpt-5.6-sol`

## Pengecekan (kedua sistem)

```bash
curl -sS -w '\nHTTP:%{http_code}\n' https://capi.aerolink.lat/v1/messages -H 'x-api-key: KUNCI_ANDA' -H 'anthropic-version: 2023-06-01' -H 'content-type: application/json' -d '{"model":"claude-opus-5","max_tokens":16,"messages":[{"role":"user","content":"hai"}]}'
```

```bash
curl -sS -w '\nHTTP:%{http_code}\n' https://cgapi.aerolink.lat/responses -H 'Authorization: Bearer KUNCI_ANDA' -H 'Content-Type: application/json' -d '{"model":"gpt-5.6-sol","input":"hai"}'
```

`HTTP:402` dengan pesan limit = semua terhubung benar, tinggal tunggu reset jendela 5 jam.

## Error umum

| Error | Penyebab | Solusi |
|---|---|---|
| `invalid x-api-key` | Perintah GPT menimpa config, baseURL ke-reset | Pakai config gabungan di atas |
| `403 blocked` / Cloudflare | WAF memblokir berdasarkan IP/user-agent | Nyalakan VPN atau ganti server |
| `402 Payment Required` | $5 di jendela 5 jam habis | Tunggu reset atau top up |
| Hermes `403` di GPT | transport belum diset | Jalankan `hermes config set providers.aerolink-gpt.transport codex_responses` |

## Link berguna

- [Aerolink](https://aerolink.lat)
- [OpenCode (desktop)](https://opencode.ai/download)
- [Hermes Agent](https://hermes-agent.nousresearch.com)
- [Flow VPN](https://floweb.club)
- [Antarctic Wallet (kartu luar negeri)](https://t.me/antarctic_wallet_bot/app?startapp=ref_ba0fa13bee)
