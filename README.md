# Hermes Stack

Stack Docker Compose para rodar **dois front-ends** — [Open WebUI](https://github.com/open-webui/open-webui) e [LibreChat](https://github.com/danny-avila/LibreChat) — controlando múltiplos agentes [Hermes](https://github.com/NousResearch/hermes-agent) através de um proxy [LiteLLM](https://github.com/BerriAI/litellm).

## Arquitetura

```
                                  Browser
                          ┌──────────┴──────────┐
                          ▼                     ▼
                 ┌─────────────────┐   ┌─────────────────┐
                 │  Open WebUI     │   │   LibreChat     │
                 │     :3000       │   │     :3080       │
                 └────────┬────────┘   └────────┬────────┘
                          │                     │
                          │   Auth: Bearer      │
                          │   API_SERVER_KEY    │
                          ▼                     ▼
        ┌──────────────────────────────────────────────────────┐
        │   ┌──────────┐    ┌──────────┐    ┌──────────┐       │
        │   │hermes-tx │    │hermes-ip │    │hermes-dev│       │  Hermes agents
        │   │  :8642   │    │  :8643   │    │  :8644   │       │  (OpenAI-compat)
        │   └────┬─────┘    └────┬─────┘    └────┬─────┘       │
        └────────┼───────────────┼────────────────┼────────────┘
                 │               │                │
                 │  Auth: virtual key (LITELLM_*_API_KEY)
                 │               │                │
                 └───────────────┼────────────────┘
                                 ▼
                     ┌───────────────────────┐         ┌────────────────┐
                     │   LiteLLM  :4000      │ ◀─────▶ │  litellm-db    │
                     │  (proxy + virt. keys) │ storage │   (Postgres)   │
                     └───────────┬───────────┘         └────────────────┘
                                 │     ▲
                                 │     └─── LibreChat também fala direto aqui
                                 │          (endpoint "LiteLLM" no librechat.yaml)
                                 ▼
                        ┌───────────────────┐
                        │     Provider      │
                        │   Google Gemini   │
                        └───────────────────┘

  Suporte do LibreChat:  librechat-mongodb  (conversas, usuários, sessões)
                         librechat-meilisearch  (busca full-text)

  Estado dos Hermes:     ./data/hermes-{tx,ip,dev}/  (config, skills, browser cache)
```

**Camadas de auth (independentes):**

| Hop                   | Credencial                          | Onde configurar         |
|-----------------------|-------------------------------------|-------------------------|
| Front-end → Hermes    | `HERMES_*_GATEWAY_KEY` (API_SERVER_KEY) | `.env` + `librechat.yaml` |
| Hermes → LiteLLM      | `LITELLM_*_API_KEY` (virtual key)   | `.env` (gerado na UI)   |
| LibreChat → LiteLLM   | `LITELLM_MASTER_KEY` (atalho direto) | `.env`                  |
| LiteLLM → Provider    | `GEMINI_API_KEY` (ou outro)         | `.env`                  |

Cada Hermes é um agente independente com seu próprio estado, histórico, ferramentas e config. O LiteLLM centraliza credenciais do provider real e habilita uso por chave, rate-limit e troca de provider sem mexer nos agentes. Os dois front-ends rodam em paralelo contra os mesmos agentes — você escolhe pela UI que preferir.

## Pré-requisitos

- Docker + plugin `docker compose`
- Git
- Uma chave do [Google AI Studio](https://aistudio.google.com/app/apikey) (ou outro provider — veja [Customização](#customização))

## Setup

### 1. Clone este repo

```sh
git clone <url-deste-repo> hermes-stack
cd hermes-stack
```

### 2. Clone do hermes-agent

O código do agente Hermes não está versionado aqui. Clone direto do upstream:

```sh
git clone https://github.com/NousResearch/hermes-agent.git
```

Versão testada: commit `fe83c4001`. Para fixar exatamente nessa versão:

```sh
git -C hermes-agent checkout fe83c4001
```

> **Alternativa:** se quiser pinar via submodule, remova a entrada `hermes-agent/` do `.gitignore`, depois `git submodule add https://github.com/NousResearch/hermes-agent.git`.

### 3. Configure o `.env`

```sh
cp .env.example .env
```

Edite o `.env` e preencha:

- `GEMINI_API_KEY` — sua chave do Google AI Studio
- `LITELLM_MASTER_KEY`, `LITELLM_SALT_KEY`, `LITELLM_POSTGRES_PASSWORD` — defina valores únicos (use `openssl rand -hex 32` e prefixe com `sk-` quando aplicável)
- `HERMES_TX_GATEWAY_KEY`, `HERMES_IP_GATEWAY_KEY`, `HERMES_DEV_GATEWAY_KEY` — gere strings únicas no formato `sk-...`
- `HERMES_UID`, `HERMES_GID` — confira que batem com seu usuário no host (`id -u` / `id -g`)
- `LIBRECHAT_CREDS_KEY`, `LIBRECHAT_JWT_SECRET`, `LIBRECHAT_JWT_REFRESH_SECRET` — `openssl rand -hex 32` (um para cada)
- `LIBRECHAT_CREDS_IV` — `openssl rand -hex 16`
- `MEILI_MASTER_KEY` — `openssl rand -hex 32`

Deixe `LITELLM_TX_API_KEY`, `LITELLM_IP_API_KEY`, `LITELLM_DEV_API_KEY` em branco por enquanto — você gera no passo 5.

### 4. Suba o LiteLLM (banco + proxy)

```sh
docker compose up -d litellm-db litellm
```

Aguarde o healthcheck passar:

```sh
docker compose ps litellm
```

### 5. Gere as virtual keys do LiteLLM

1. Abra http://localhost:4000/ui
2. Login: usuário `admin`, senha = `LITELLM_MASTER_KEY` do `.env`
3. **Virtual Keys → + Create New Key**, crie uma key por agente (TX, IP, DEV). Você pode restringir os modelos permitidos por key.
4. Cole os valores no `.env`:
   ```
   LITELLM_TX_API_KEY=sk-...
   LITELLM_IP_API_KEY=sk-...
   LITELLM_DEV_API_KEY=sk-...
   ```

### 6. Suba o resto da stack

```sh
docker compose up -d
```

Na primeira subida cada Hermes faz dois bootstraps (idempotentes) antes de iniciar o gateway:

- **`[browser-init]`** — baixa o Chromium do `agent-browser` para `./data/hermes-<nome>/.agent-browser/` (~175 MB por agente, persiste no volume)
- **`[config-init]`** — reescreve `provider` / `base_url` / `model.default` no `./data/hermes-<nome>/config.yaml` para apontar para o LiteLLM (o entrypoint do Hermes gera o `config.yaml` default apontando para OpenRouter)

Acompanhe os logs:

```sh
docker compose logs -f hermes-tx
```

### 7. Use os front-ends

Você tem **dois** front-ends rodando em paralelo, ambos contra os mesmos agentes Hermes. Escolha o que preferir (ou use os dois).

#### Open WebUI — http://localhost:3000

Crie o usuário admin na primeira tela. A conexão inicial para o **Hermes TX** já vem configurada via env. Para adicionar **Hermes IP** e **Hermes DEV** manualmente: **Settings → Connections → OpenAI API → +**:

- IP: URL `http://hermes-ip:8642/v1`, key = `HERMES_IP_GATEWAY_KEY`
- DEV: URL `http://hermes-dev:8642/v1`, key = `HERMES_DEV_GATEWAY_KEY`

#### LibreChat — http://localhost:3080

Tudo já configurado em [`librechat/librechat.yaml`](librechat/librechat.yaml): **Hermes TX**, **Hermes IP**, **Hermes DEV** e um endpoint extra **LiteLLM** (acesso direto, sem agente). Crie a primeira conta na tela de cadastro (registro local habilitado por padrão; troque `LIBRECHAT_ALLOW_REGISTRATION=false` no `.env` depois do primeiro usuário se quiser fechar).

Para adicionar/remover endpoints, edite `librechat/librechat.yaml` e:

```sh
docker compose restart librechat
```

## Operação

### Logs

```sh
docker compose logs -f hermes-tx        # um agente
docker compose logs -f                  # tudo
```

### Reiniciar um agente

```sh
docker compose restart hermes-tx
```

### Recriar com nova config

```sh
docker compose up -d --force-recreate hermes-tx
```

### Derrubar tudo (mantém volumes)

```sh
docker compose down
```

### Limpar tudo (⚠️ apaga estado dos agentes e DB do LiteLLM)

```sh
docker compose down -v
rm -rf data/
```

## Customização

### Modelos diferentes por agente

`HERMES_TX_MODEL` / `HERMES_IP_MODEL` / `HERMES_DEV_MODEL` no `.env` controlam o modelo de **boot inicial** de cada agente (escrito no `config.yaml` pelo `[config-init]`). Depois do primeiro boot, o agente passa a ler `data/hermes-<nome>/config.yaml` como fonte de verdade — edite `model.default` lá para mudar.

### Adicionar mais modelos ao LiteLLM

Edite [`litellm/litellm_config.yaml`](litellm/litellm_config.yaml) e adicione entradas em `model_list`. Reinicie só o proxy:

```sh
docker compose restart litellm
```

`STORE_MODEL_IN_DB=true` está ativo, então você também pode adicionar pela UI e os modelos ficam persistidos.

### Trocar de provider (não-Gemini)

Edite `litellm/litellm_config.yaml` seguindo a [doc do LiteLLM](https://docs.litellm.ai/docs/providers). Adicione a credencial do provider novo como env var no serviço `litellm` em [`docker-compose.yml`](docker-compose.yml).

### Adicionar um quarto Hermes

Copie um dos blocos `hermes-*` em `docker-compose.yml`, mude `container_name`, porta, `API_SERVER_KEY`, `LITELLM_*_API_KEY` e `HERMES_*_MODEL`. Adicione a virtual key correspondente no LiteLLM e no `.env`.

## Troubleshooting

| Sintoma | Causa provável | Fix |
|---|---|---|
| `Unknown provider 'openai'` | `HERMES_INFERENCE_PROVIDER` setado para `openai` (que não existe no Hermes) | Use `custom` |
| `Invalid model name passed in model=...` | `model.default` em `data/hermes-*/config.yaml` não bate com nenhum `model_name` em `litellm/litellm_config.yaml` | Verifique a tabela de modelos do LiteLLM |
| `Chrome not found` no `browser_navigate` | Cache do agent-browser não foi populado | `rm -rf data/hermes-<nome>/.agent-browser && docker compose restart hermes-<nome>` (o `[browser-init]` reinstala) |
| Open WebUI não vê os modelos | Hermes ainda subindo, ou virtual key vazia/errada no `.env` | `docker compose logs hermes-tx` |
| `WARNING ... No user allowlists configured` | Aviso defensivo do gateway de mensagens (Telegram/Discord/etc.) — **irrelevante** para o caminho Open WebUI ↔ Hermes (esse usa `API_SERVER_KEY`) | Ignorar |
| Erro de permissão em `./data` | `HERMES_UID`/`HERMES_GID` no `.env` divergem do dono do diretório | Ajuste no `.env` ou `sudo chown -R $UID:$GID data/` |

## Estrutura

```
hermes-stack/
├── docker-compose.yml          # stack completa
├── .env.example                # template de variáveis
├── litellm/
│   └── litellm_config.yaml     # catálogo de modelos do proxy
├── librechat/
│   └── librechat.yaml          # endpoints custom do LibreChat
├── data/                       # volumes persistentes (gitignored)
│   ├── hermes-tx/
│   ├── hermes-ip/
│   └── hermes-dev/
└── hermes-agent/               # clone do upstream (gitignored)
```

## Notas

- O caminho de auth entre Open WebUI e cada Hermes usa o `API_SERVER_KEY` (Bearer token). O caminho entre cada Hermes e o LiteLLM usa a `LITELLM_*_API_KEY` correspondente. São camadas independentes.
- Os agentes guardam estado em `./data/hermes-<nome>/`: sessões, banco de skills, memórias, browser cache, config. Backup desse diretório preserva o agente.
- O `config.yaml` de cada agente é editado pelo próprio Hermes em runtime (ex.: `hermes model`). Não monte read-only.
