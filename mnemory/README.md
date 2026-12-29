# mnemory

**Long-term memory for your AI assistants, on Unraid.** mnemory is an
[MCP](https://modelcontextprotocol.io/) server that remembers facts,
preferences and decisions across conversations, for Claude Code, ChatGPT,
Open WebUI, Cursor and other MCP clients. It has a web UI for searching and
editing what's stored. Built on
[cognisrun/mnemory](https://github.com/cognisrun/mnemory), via the official
`ghcr.io/cognisrun/mnemory` image (amd64 and arm64).

> **Status:** the template's settings have been tested against the real
> image with Docker, but not yet on Unraid itself, so it isn't submitted to
> Community Applications yet. See
> [Before you rely on this](#before-you-rely-on-this).

## What you need

- **A chat model and an embedding model**, from OpenAI or any
  OpenAI-compatible server, such as Ollama. The chat model must support
  structured (JSON) output.
- Nothing else. The vector database is embedded and lives in appdata.

**Privacy:** your memories are stored on your server, but the text being
remembered and searched is sent to the model provider you choose. Use a
local model if it must stay on your network.

## Installation

Install from **Apps** once the template is in Community Applications, or
manually before then (see the
[repository README](../README.md#getting-these-templates)).

| Setting | Default | Notes |
| --- | --- | --- |
| WebUI Port | `8050` | Serves the web UI (`/ui/`), MCP (`/mcp`) and REST API (`/api`). |
| Appdata | `/mnt/user/appdata/mnemory` | Must be writable by `nobody:users` (99:100). |
| Client API Keys | *(you set this)* | See [Client API keys](#client-api-keys). |
| LLM API Key | *(you set this)* | Your provider's key, or `none` for a local server without one. |
| LLM Base URL | empty (OpenAI) | See [Using Ollama](#using-ollama). |
| LLM Model | `gpt-5.4-mini` | |
| Embedding Model | `text-embedding-3-small` | Choose before storing anything. |
| Embedding Dimensions | `1536` | Must match the embedding model. |

Then open the **WebUI** and sign in with one of your client API keys.

> **Choose the embedding model first.** Stored memories are tied to the
> embedding model and its dimensions. Changing either later means
> reindexing everything.

### Client API keys

These are keys you make up, not your OpenAI key. The setting is JSON that
maps each key to a user name:

```json
{"3f9c...first-key": "alex", "a71b...second-key": "sam"}
```

- Generate a key in the Unraid terminal with `openssl rand -hex 32`.
- Each user has separate memories, and a key only reaches its own user's.
- A user name of `"*"` lets a key act for **any** user, with the user taken
  from the client's `X-User-Id` header. The web UI then lets you switch
  between users.
- Use straight double quotes. Invalid JSON stops the container from
  starting.

Upstream's default is no authentication at all. This template requires the
setting because Unraid publishes the port to your whole LAN.

### Don't clear settings that have a default

Unraid passes a cleared field to the container as an empty value, and
mnemory stops with an error on some of those, such as `invalid literal for
int()` or `Unknown level: ''`. Settings affected are marked as required.
Put the default back rather than leaving them blank.

## Using Ollama

1. Pull a chat model that handles structured output, and an embedding model
   such as `nomic-embed-text`.
2. Set:

   | Setting | Example |
   | --- | --- |
   | LLM API Key | `none` |
   | LLM Base URL | `http://192.168.1.10:11434/v1` (note the `/v1`) |
   | LLM Model | the chat model's name |
   | Embedding Model | `nomic-embed-text` |
   | Embedding Dimensions | `768` |

Use the server's LAN address, or its container name if both share a custom
Docker network. `localhost` is the mnemory container itself. Ollama must
listen on more than loopback (`OLLAMA_HOST=0.0.0.0`).

Small models may extract facts poorly. Upstream's
[self-hosted models](https://github.com/cognisrun/mnemory/blob/main/docs/configuration.md#self-hosted-open-weight-models)
section covers thinking models, vLLM and context limits. To mix providers,
e.g. a local chat model with OpenAI embeddings, use the **Embedding Base
URL** and **Embedding API Key** settings.

## Connecting clients

The MCP address is `http://[unraid-ip]:8050/mcp` (Streamable HTTP), with
the header `Authorization: Bearer <client API key>`. For Claude Code:

```bash
claude mcp add --transport http mnemory http://[unraid-ip]:8050/mcp \
  --header "Authorization: Bearer <client API key>" \
  --header "X-Agent-Id: claude-code"
```

Upstream has [guides for each client](https://github.com/cognisrun/mnemory/tree/main/docs/clients),
including plugins that recall and store memories automatically. Where they
show `http://localhost:8050`, use your server's address.

## HTTPS with a reverse proxy

mnemory serves plain HTTP, so API keys and memories cross the network
unencrypted. For anything beyond a trusted LAN, put a TLS proxy such as
Nginx Proxy Manager in front, forwarding `http` to your Unraid IP on port
`8050`, and set **Server Base URL** to the HTTPS address. Websockets aren't
needed. Some requests wait on the language model, so if slow ones time out,
add this in NPM's **Advanced** tab:

```nginx
proxy_read_timeout 300s;
```

Don't forward the port itself to the internet.

## Backup, restore and upgrades

Back up the whole appdata folder with the container **stopped**, because
its databases are written while it runs. It contains `qdrant/` (the
memories), `artifacts/` (longer attached content) and `sessions.db*`. The
contents aren't encrypted, so protect the backup accordingly. If you use an
external Qdrant server, back that up separately.

After restoring or moving the folder, fix its ownership:

```bash
chown -R 99:100 /mnt/user/appdata/mnemory
```

**Upgrades:** upstream rebuilds `latest` on every change to its main
branch, not only on releases. To run releases only, set **Repository** to a
version such as `ghcr.io/cognisrun/mnemory:v1.17.2`. Unraid won't then
offer updates, so check the
[releases](https://github.com/cognisrun/mnemory/releases) yourself. Back up
before upgrading either way.

## Security

- The container runs as `nobody:users` (99:100) rather than the image's
  root, with all capabilities dropped and `no-new-privileges`.
- Don't add `--read-only` or `--tmpfs /tmp` to **Extra Parameters**. The
  image keeps a search model under `/tmp` and needs a writable temporary
  directory, so either one stops it from starting.
- API keys set in the template are visible to anyone who can run
  `docker inspect` on the server.
- The unauthenticated health and metrics port (9090) listens only inside the
  container. Prometheus can scrape `/metrics` on port 8050 with a client
  API key.

## Troubleshooting

| Log or symptom | Cause |
| --- | --- |
| `unable to open database file` | Appdata isn't writable by 99:100. Run the `chown` above. |
| `API key is required` | **LLM API Key** is empty. Use `none` for a local server. |
| `MCP_API_KEYS is not valid JSON` | Check the quotes and braces in **Client API Keys**. |
| `invalid literal for int()`, `Unknown level`, `Invalid INSTRUCTION_MODE` | A setting was cleared. [Restore its default](#dont-clear-settings-that-have-a-default). |
| Container shows as unhealthy, log has `/health` 401 | **Health Check Port** was removed. Set it back to `9090`. |
| `Could not load model Qdrant/bm25` | `/tmp` was replaced by a tmpfs. See [Security](#security). |
| Starts, but storing or searching fails | Model server unreachable, wrong model name, or **Embedding Dimensions** doesn't match the model. |

## Not in the template

mnemory has many more
[settings](https://github.com/cognisrun/mnemory/blob/main/docs/configuration.md),
including S3 artifact storage, Redis sessions and memory expiry times. Add
any of them with **Add another Path, Port, Variable…**.

## Before you rely on this

Not yet tested: installation on Unraid itself, a real OpenAI or Ollama
model, a reverse proxy, and upgrades. [TESTING.md](TESTING.md) tracks that.
If something doesn't match this page, please
[open an issue](https://github.com/simonlehmann/unraid-templates/issues).

## Links

- Source: <https://github.com/cognisrun/mnemory> (Apache-2.0)
- Documentation: <https://github.com/cognisrun/mnemory/tree/main/docs>
- Template issues: <https://github.com/simonlehmann/unraid-templates/issues>

The icon is cropped from the banner in the upstream repository.
