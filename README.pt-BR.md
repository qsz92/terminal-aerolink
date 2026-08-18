🌐 🇷🇺 [Русский](README.md) | 🇬🇧 [English](README.en.md) | 🇪🇸 [Español](README.es.md) | 🇧🇷 [Português (Brasil)](README.pt-BR.md) | 🇮🇩 [Bahasa Indonesia](README.id.md) | 🇮🇳 [हिन्दी](README.hi.md)

# Aerolink — todos os comandos do vídeo (macOS e Windows)

> **Importante:** o Aerolink tem DOIS endpoints diferentes:
> - Claude (Anthropic): `https://capi.aerolink.lat`
> - GPT (OpenAI/Responses): `https://cgapi.aerolink.lat`
>
> Antes de qualquer comando — cole sua chave no OpenCode: Settings → Providers → Anthropic (e OpenAI) → cole sua chave do Aerolink.

## OpenCode — Claude + GPT juntos (recomendado)

Um config só para os dois modelos. Se você rodar os comandos de Claude e GPT separados, o segundo sobrescreve o primeiro e um dos modelos quebra com `invalid x-api-key`.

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

Depois — reinicie o OpenCode por completo (Cmd+Q / feche a janela no Windows).

## Hermes Agent — Claude

1. Settings → Providers → Custom Endpoints → New endpoint
2. Preencha: Provider ID — qualquer um (ex.: `aerolink-claude`); Endpoint URL — `https://capi.aerolink.lat` ⚠️ sem `/v1`; Default Model — `claude-opus-5`; API Key — sua chave; Context — Auto
3. Save → reinicie o Hermes → escolha o modelo do provedor

## Hermes Agent — GPT

1. Custom Endpoints → New endpoint
2. Preencha: Provider ID — `aerolink-gpt`; Endpoint URL — `https://cgapi.aerolink.lat` ⚠️ sem `/v1`; Default Model — `gpt-5.6-sol`; API Key — sua chave; Context — Auto
3. Save
4. No terminal (Terminal no macOS, PowerShell no Windows):

```bash
hermes config set providers.aerolink-gpt.transport codex_responses
```

5. Reinicie o Hermes → escolha `aerolink-gpt → gpt-5.6-sol`

## Verificação (ambos os sistemas)

```bash
curl -sS -w '\nHTTP:%{http_code}\n' https://capi.aerolink.lat/v1/messages -H 'x-api-key: SUA_CHAVE' -H 'anthropic-version: 2023-06-01' -H 'content-type: application/json' -d '{"model":"claude-opus-5","max_tokens":16,"messages":[{"role":"user","content":"oi"}]}'
```

```bash
curl -sS -w '\nHTTP:%{http_code}\n' https://cgapi.aerolink.lat/responses -H 'Authorization: Bearer SUA_CHAVE' -H 'Content-Type: application/json' -d '{"model":"gpt-5.6-sol","input":"oi"}'
```

`HTTP:402` com mensagem de limite = tudo conectado certo, é só esperar a janela de 5 horas resetar.

## Erros comuns

| Erro | Causa | Solução |
|---|---|---|
| `invalid x-api-key` | O comando de GPT sobrescreveu o config, o baseURL resetou | Use o config combinado acima |
| `403 blocked` / Cloudflare | O WAF bloqueia por IP/user-agent | Ative VPN ou troque de servidor |
| `402 Payment Required` | Os $5 da janela de 5 horas acabaram | Espere o reset ou recarregue |
| Hermes `403` no GPT | transport não configurado | Rode `hermes config set providers.aerolink-gpt.transport codex_responses` |

## Bônus: terminal limpo sem last login (macOS)

```bash
touch ~/.hushlogin
cat ~/.zprofile          # primeiro veja o que tem
sed -i '' '2d' ~/.zprofile  # apaga a linha com o erro do brew se for a segunda
```
