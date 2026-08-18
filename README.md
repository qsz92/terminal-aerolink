🌐 🇷🇺 [Русский](README.md) | 🇬🇧 [English](README.en.md) | 🇪🇸 [Español](README.es.md) | 🇧🇷 [Português (Brasil)](README.pt-BR.md) | 🇮🇩 [Bahasa Indonesia](README.id.md) | 🇮🇳 [हिन्दी](README.hi.md)

- [OpenCode — Claude + GPT вместе (рекомендуется)](#opencode--claude--gpt-вместе-рекомендуется)
- [OpenCode — только Claude](#opencode--только-claude)
- [OpenCode — только GPT](#opencode--только-gpt)
- [Hermes Agent — Claude](#hermes-agent--claude)
- [Hermes Agent — GPT](#hermes-agent--gpt)
- [Проверка (обе системы)](#проверка-обе-системы)
- [Частые ошибки](#частые-ошибки)

# Aerolink — все команды из видео (macOS и Windows)

## OpenCode — Claude + GPT вместе (рекомендуется)

Эта команда создаёт один конфиг на обе модели сразу. Если запускать Claude и GPT отдельно — вторая команда **перезапишет** первую и одна из моделей отвалится с ошибкой `invalid x-api-key`.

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
    },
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
    "anthropic": {
      "options": {
        "baseURL": "https://capi.aerolink.lat/v1"
      }
    },
    "openai": {
      "options": {
        "baseURL": "https://cgapi.aerolink.lat/v1"
      }
    }
  }
}
'@ | Set-Content "$HOME\.config\opencode\opencode.json"
```

После — полностью перезапустить OpenCode (Cmd+Q / закрыть окно на Windows).

## OpenCode — только Claude

**macOS:**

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

**Windows:**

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

## OpenCode — только GPT

**macOS:**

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

**Windows:**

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

## Hermes Agent — Claude

1. Настройки → Providers → Custom Endpoints → New endpoint
2. Заполнить:
   - **Provider ID:** любой (например `aerolink-claude`)
   - **Endpoint URL:** `https://capi.aerolink.lat`
   - **Default Model:** `claude-opus-5`
   - **API Key:** твой ключ от Aerolink
   - **Context:** Auto
3. Save → перезапустить Hermes → выбрать модель провайдера

## Hermes Agent — GPT

1. Custom Endpoints → New endpoint
2. Заполнить:
   - **Provider ID:** `aerolink-gpt`
   - **Endpoint URL:** `https://cgapi.aerolink.lat`
   - **Default Model:** `gpt-5.6-sol`
   - **API Key:** твой ключ
   - **Context:** Auto
3. Save
4. В терминале (Terminal на macOS, PowerShell на Windows):

```bash
hermes config set providers.aerolink-gpt.transport codex_responses
```

5. Перезапустить Hermes → выбрать `aerolink-gpt → gpt-5.6-sol`

## Проверка (обе системы)

Проверить, что всё подключилось:

```bash
curl -sS -w '\nHTTP:%{http_code}\n' https://capi.aerolink.lat/v1/messages -H 'x-api-key: ТВОЙ_КЛЮЧ' -H 'anthropic-version: 2023-06-01' -H 'content-type: application/json' -d '{"model":"claude-opus-5","max_tokens":16,"messages":[{"role":"user","content":"ку"}]}'
```

```bash
curl -sS -w '\nHTTP:%{http_code}\n' https://cgapi.aerolink.lat/responses -H 'Authorization: Bearer ТВОЙ_КЛЮЧ' -H 'Content-Type: application/json' -d '{"model":"gpt-5.6-sol","input":"ку"}'
```

`HTTP:402` с текстом про лимит = всё подключилось верно, просто подожди ресета 5-часового окна или пополни баланс.

## Частые ошибки

| Ошибка | Причина | Решение |
|---|---|---|
| `invalid x-api-key` (Anthropic) | Конфиг перезаписался командой для GPT, baseURL слетел | Используй объединённый конфиг выше |
| `403 blocked` / `Cloudflare` | WAF блочит по IP или user-agent | Включи VPN или смени сервер |
| `402 Payment Required` | $5 в 5-часовом окне кончились | Жди ресета или пополни |
| Hermes `403` на GPT | Не установлен transport | Выполни `hermes config set providers.aerolink-gpt.transport codex_responses` |

## Полезные ссылки

- [Aerolink](https://aerolink.lat)
- [OpenCode (desktop)](https://opencode.ai/download)
- [Hermes Agent](https://hermes-agent.nousresearch.com)
- [Flow VPN](https://floweb.club)
- [Antarctic Wallet (зарубежная карта)](https://t.me/antarctic_wallet_bot/app?startapp=ref_ba0fa13bee)
