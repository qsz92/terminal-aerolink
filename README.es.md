🌐 🇷🇺 [Русский](README.md) | 🇬🇧 [English](README.en.md) | 🇪🇸 [Español](README.es.md) | 🇧🇷 [Português (Brasil)](README.pt-BR.md) | 🇮🇩 [Bahasa Indonesia](README.id.md) | 🇮🇳 [हिन्दी](README.hi.md)

- [OpenCode — Claude + GPT juntos (recomendado)](#opencode--claude--gpt-juntos-recomendado)
- [Hermes Agent — Claude](#hermes-agent--claude)
- [Hermes Agent — GPT](#hermes-agent--gpt)
- [Verificación (ambos sistemas)](#verificación-ambos-sistemas)
- [Errores comunes](#errores-comunes)

# Aerolink — todos los comandos del video (macOS y Windows)

## OpenCode — Claude + GPT juntos (recomendado)

Un solo config para ambos modelos. Si ejecutas los comandos de Claude y GPT por separado, el segundo sobrescribe el primero y uno de los modelos falla con `invalid x-api-key`.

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

Después — reinicia OpenCode por completo (Cmd+Q / cierra la ventana en Windows).

## Hermes Agent — Claude

1. Settings → Providers → Custom Endpoints → New endpoint
2. Rellena: Provider ID — cualquiera (p. ej. `aerolink-claude`); Endpoint URL — `https://capi.aerolink.lat`; Default Model — `claude-opus-5`; API Key — tu clave; Context — Auto
3. Save → reinicia Hermes → elige el modelo del proveedor

## Hermes Agent — GPT

1. Custom Endpoints → New endpoint
2. Rellena: Provider ID — `aerolink-gpt`; Endpoint URL — `https://cgapi.aerolink.lat`; Default Model — `gpt-5.6-sol`; API Key — tu clave; Context — Auto
3. Save
4. En la terminal (Terminal en macOS, PowerShell en Windows):

```bash
hermes config set providers.aerolink-gpt.transport codex_responses
```

5. Reinicia Hermes → elige `aerolink-gpt → gpt-5.6-sol`

## Verificación (ambos sistemas)

```bash
curl -sS -w '\nHTTP:%{http_code}\n' https://capi.aerolink.lat/v1/messages -H 'x-api-key: TU_CLAVE' -H 'anthropic-version: 2023-06-01' -H 'content-type: application/json' -d '{"model":"claude-opus-5","max_tokens":16,"messages":[{"role":"user","content":"hola"}]}'
```

```bash
curl -sS -w '\nHTTP:%{http_code}\n' https://cgapi.aerolink.lat/responses -H 'Authorization: Bearer TU_CLAVE' -H 'Content-Type: application/json' -d '{"model":"gpt-5.6-sol","input":"hola"}'
```

`HTTP:402` con mensaje de límite = todo conectado correctamente, solo espera el reinicio de la ventana de 5 horas.

## Errores comunes

| Error | Causa | Solución |
|---|---|---|
| `invalid x-api-key` | El comando de GPT sobrescribió el config, el baseURL se reinició | Usa el config combinado de arriba |
| `403 blocked` / Cloudflare | El WAF bloquea por IP/user-agent | Activa VPN o cambia de servidor |
| `402 Payment Required` | Se acabaron los $5 de la ventana de 5 horas | Espera el reinicio o recarga |
| Hermes `403` en GPT | transport no configurado | Ejecuta `hermes config set providers.aerolink-gpt.transport codex_responses` |

## Enlaces útiles

- [Aerolink](https://aerolink.lat)
- [OpenCode (escritorio)](https://opencode.ai/download)
- [Hermes Agent](https://hermes-agent.nousresearch.com)
- [Flow VPN](https://floweb.club)
- [Antarctic Wallet (tarjetas extranjeras)](https://t.me/antarctic_wallet_bot/app?startapp=ref_ba0fa13bee)
