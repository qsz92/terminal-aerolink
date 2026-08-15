# Aerolink — все команды из видео (macOS и Windows)

## OpenCode — Claude

**macOS** (Terminal):

```bash
mkdir -p ~/.config/opencode && cat > ~/.config/opencode/opencode.json << 'EOF'
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "anthropic": {
      "options": {
        "baseURL": "https://capi.aerolink.lat/v1"
      }
    }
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
    "anthropic": {
      "options": {
        "baseURL": "https://capi.aerolink.lat/v1"
      }
    }
  }
}
'@ | Set-Content "$HOME\.config\opencode\opencode.json"
```

после — полностью перезапустить OpenCode.

## OpenCode — GPT

**macOS** (Terminal):

```bash
mkdir -p ~/.config/opencode && cat > ~/.config/opencode/opencode.json << 'EOF'
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "openai": {
      "options": {
        "baseURL": "https://cgapi.aerolink.lat/v1"
      }
    }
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
    "openai": {
      "options": {
        "baseURL": "https://cgapi.aerolink.lat/v1"
      }
    }
  }
}
'@ | Set-Content "$HOME\.config\opencode\opencode.json"
```

перед этим в OpenCode: настройки → провайдеры → OpenAI → вставить ключ от Aerolink.

## Hermes Agent — Claude

1. настройки → Providers → Custom Endpoints → New endpoint
2. заполнить: Provider ID — любой, Endpoint URL — `https://capi.aerolink.lat`, Default Model — `claude-opus-5`, API Key — твой ключ
3. Save, перезапустить Hermes, выбрать модель провайдера

## Hermes Agent — GPT

1. Custom Endpoints → New endpoint
2. заполнить: Provider ID — `aerolink-gpt`, Endpoint URL — `https://cgapi.aerolink.lat`, Default Model — `gpt-5.6-sol`, API Key — твой ключ
3. Save
4. в терминале (Terminal на macOS, PowerShell на Windows):

```bash
hermes config set providers.aerolink-gpt.transport codex_responses
```

5. перезапустить Hermes, выбрать `aerolink-gpt → gpt-5.6-sol`

## Проверка (обе системы)

```bash
curl -sS -w '\nHTTP:%{http_code}\n' https://capi.aerolink.lat/v1/messages -H 'x-api-key: ТВОЙ_КЛЮЧ' -H 'anthropic-version: 2023-06-01' -H 'content-type: application/json' -d '{"model":"claude-opus-5","max_tokens":16,"messages":[{"role":"user","content":"ку"}]}'
```

```bash
curl -sS -w '\nHTTP:%{http_code}\n' https://cgapi.aerolink.lat/responses -H 'Authorization: Bearer ТВОЙ_КЛЮЧ' -H 'Content-Type: application/json' -d '{"model":"gpt-5.6-sol","input":"ку"}'
```

`HTTP:402` с текстом про лимит = всё подключилось верно, подожди ресета 5-часового окна.
