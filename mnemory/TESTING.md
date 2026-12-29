# mnemory template — pre-submission validation checklist

Tracks validation of this template before submitting it to Community
Applications. Not part of the published app documentation.

## Done with Docker, not Unraid (2026-12-29)

Docker Desktop on arm64, image `latest` (built 2026-12-20, release 1.17.2),
using the template's own variables and Extra Parameters, blank fields
passed as empty strings, a mock model server and no internet access.

- [x] Starts as 99:100 with all capabilities dropped; all files in `/data`
      owned by 99:100.
- [x] Health check command passes with client keys set.
- [x] `/ui/` loads; the API gives 401 without a key and 200 with one; MCP
      `initialize` succeeds.
- [x] A memory (`infer=false`) survives removing and recreating the container.
- [x] Local-model settings (key `none`, 768 dimensions) store and search.
- [x] The bundled search model loads offline.
- [x] `TZ`, which Unraid sets, is honoured.
- [x] Confirmed failures: `--read-only`, `--read-only --tmpfs /tmp`, a
      root-owned data folder, invalid client key JSON, no LLM key, and blank
      `EMBED_DIMS`, `MGMT_PORT`, `INSTRUCTION_MODE` or `LOG_LEVEL`.

## On Unraid

- [ ] Fresh install needs no manual `chown`.
- [ ] The Client API Keys JSON survives saving, and editing the container again.
- [ ] Required fields can't be left blank in the form.
- [ ] WebUI button opens `/ui/`, and a client key signs in.
- [ ] Docker tab shows the container as healthy.
- [ ] Icon renders in the Docker tab and in CA.
- [ ] Memories survive an array stop/start and a container update.
- [ ] Appdata Backup backup and restore works.

## Real models and clients

- [ ] OpenAI: "remember" extracts facts, and a new conversation recalls them.
- [ ] Ollama: the same, with a chat model and `nomic-embed-text`.
- [ ] Claude Code connects with the README's command.
- [ ] Web UI and MCP work through Nginx Proxy Manager over HTTPS.
- [ ] Upgrade from a pinned release to a newer one keeps memories.
