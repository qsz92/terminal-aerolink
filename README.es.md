🌐 🇷🇺 [Русский](README.md) | 🇬🇧 [English](README.en.md) | 🇪🇸 [Español](README.es.md) | 🇧🇷 [Português (Brasil)](README.pt-BR.md) | 🇮🇩 [Bahasa Indonesia](README.id.md) | 🇮🇳 [हिन्दी](README.hi.md)

# Aerolink — todos los comandos del video (macOS y Windows)

> **Importante:** Aerolink tiene DOS endpoints distintos:
> - Claude (Anthropic): `https://capi.aerolink.lat`
> - GPT (OpenAI/Responses): `https://cgapi.aerolink.lat`
>
> Antes de cualquier comando — pega tu clave en OpenCode: Settings → Providers → Anthropic (y OpenAI) → pega tu clave de Aerolink.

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
2. Rellena: Provider ID — cualquiera (p. ej. `aerolink-claude`); Endpoint URL — `https://capi.aerolink.lat` ⚠️ sin `/v1`; Default Model — `claude-opus-5`; API Key — tu clave; Context — Auto
3. Save → reinicia Hermes → elige el modelo del proveedor

## Hermes Agent — GPT

1. Custom Endpoints → New endpoint
2. Rellena: Provider ID — `aerolink-gpt`; Endpoint URL — `https://cgapi.aerolink.lat` ⚠️ sin `/v1`; Default Model — `gpt-5.6-sol`; API Key — tu clave; Context — Auto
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

## Bonus: terminal limpia sin last login (macOS)

```bash
touch ~/.hushlogin
cat ~/.zprofile          # primero mira qué hay
sed -i '' '2d' ~/.zprofile  # borra la línea con el error de brew si es la segunda
```
