# Local LLM Stack on a Single Node

**A 20B-class inference endpoint and a Hermes agent on one small AMD host, behind one private-CA certificate.**

This is an architecture note for a self-hosted LLM stack: a single machine running k3s,
serving a quantized 20B model through llama.cpp on the GPU, plus the Hermes agent
that uses that model and a shared web-search service. Everything — inference,
search, the Webapp, certificates — stays on the LAN. The older OpenClaw agent is
retained on its volume but scaled to zero.

**Current revision (2026-12-16):** the running agent is Hermes Agent v1.0.4 in
namespace `hermes`, with WhatsApp migrated, `<HOST>` routed to its Webapp, Outlook
on the migrated Graph token, Notion on the local token-authenticated MCP server (the
hosted OAuth flow fails inside Notion with `Invalid MCP state`), and OpenClaw retained
at zero replicas. The Webapp is single-owner basic auth; OIDC is the only way to admit
multiple login identities, and they would still act as the same owner.

What the build demonstrates:

- fitting a useful model into a hard memory and bandwidth budget on integrated
  hardware, and knowing when the answer is "change the model" rather than "change the
  backend";
- packaging a GPU workload so the vendor-specific access (device nodes, group IDs)
  is explicit and testable outside Kubernetes first;
- one hostname, path-based routing, and a private CA instead of a public one, with
  the trade-offs that follow;
- treating configuration as state: a seeded file on a volume that becomes
  authoritative after first boot.

---

## Conventions

Host-specific values are placeholders throughout. Numbers that look concrete (group
IDs, image sizes, model dimensions) are the values observed on the original host and
are illustrative.

| Placeholder | Meaning |
|---|---|
| `<HOST>` | The single hostname clients use, published over mDNS (a `.local` name) |
| `<NODE_IP>` | The host's LAN address, also a SAN on the certificate |
| `<NODE_NAME>` | The k3s node name |
| `<MODEL_DIR>` | Host directory holding the GGUF file |
| `<CONFIG_DIR>` | Directory holding the Kubernetes manifests and TLS scripts |
| `<RENDER_GID>` | Group ID that owns the GPU render node (allocated dynamically) |
| `<LAN_CIDR>` | LAN subnet used for the trusted-proxy allowlist |

---

## 1. At a glance

| | |
|---|---|
| **Host** | Single-node k3s on Ubuntu Server LTS, one small AMD APU |
| **GPU** | AMD Radeon 890M iGPU (Strix Point, `gfx1150`), no dedicated VRAM — a 32 GiB aperture onto system RAM (~33 GiB usable) |
| **Model** | gpt-oss-20b, MXFP4 quant (~11.3 GiB), served on llama.cpp **Vulkan** |
| **Serving** | `llama-server` on :9090, OpenAI-compatible `/v1`, two slots (`-np 2`), 131k window per slot (262k total), 12k answer reserve |
| **Agent** | Hermes Agent v1.0.4 (:9120 Webapp, :8642 API): WhatsApp bridge, Webapp, Outlook skill, GitHub and SearXNG MCP, local Notion MCP |
| **Productivity** | Outlook mail/calendar, OneDrive and Word through a Graph-backed skill (Google Workspace/Gmail removed; the Hermes image's default Google Gemini and Google Chat plugins are not configured) |
| **Memory** | 64 GB DDR5 SODIMM, two sticks (dual-channel; the host shipped with one) |
| **Search** | Shared SearXNG + FlareSolverr stack behind one MCP service |
| **Ingress** | k3s Traefik, one hostname, path split `/llm` and `/`, TLS from a private CA |

Two facts drive the whole design:

1. **Inference never crosses the ingress layer.** The Hermes agent calls the llama.cpp
   `ClusterIP` service directly over HTTP inside the cluster. Traefik and TLS exist
   only for humans and external API clients.
2. **The GPU belongs to one namespace.** The agent has no GPU access and no model
   weights; it is a client of the model API.

---

## 2. Architecture

```
                          LAN client (laptop / phone)
                                     │
                    https://<HOST>   (TLS, private CA)
                                     │
                      ┌──────────────▼───────────────┐
                      │ Reverse proxy          :443  │
                      │  /llm/*  → llama-server:9090 │
                      │  /       → hermes:9120       │
                      └───────┬───────────────┬──────┘
        namespace llama-cpp-vulkan                namespace hermes
   ┌──────────────────────────▼─────────┐  ┌──▼─────────────────────────────────┐
   │ Pod llama-cpp-vulkan-*             │  │ Pod hermes-*                       │
   │                                    │  │                                    │
   │  llama-server :9090                │  │  Hermes Webapp :9120 + API :8642   │
   │   ├─ gpt-oss-20b on Vulkan0        │  │  WhatsApp bridge (Baileys)         │
   │   └─ MCP client (stdio bridge)     │  │  outlook skill (exec)              │
   │                                    │  │  github (remote MCP)               │
   │                                    │  │  notion (local stdio MCP)          │
   │                                    │  │  searxng (remote MCP)              │
   │                                    │  │  PVC <state dir> 10 GiB            │
   └─────────────────┬──────────────────┘  └─────────────────┬──────────────────┘
                     │                                       │
                     └───────────────────┬───────────────────┘
                                         │  MCP over HTTP
                                         │  search-mcp.search.svc:3000/mcp
               ┌─────────────────────────▼─────────────────────────┐
               │ namespace search                                  │
               │  Pod search-*                                     │
               │   mcp-searxng :3000  (Service/search-mcp)         │
               │   searxng :8080      (loopback only)              │
               │   flaresolverr :8191 (in-pod only)                │
               └───────────────────────────────────────────────────┘
```

The Hermes agent also calls the model directly over
`http://llama-cpp-vulkan.llama-cpp-vulkan.svc.cluster.local:9090/v1`; the ingress
layer is not in that path. The retired `openclaw` namespace remains at zero replicas
with its PVC and Service intact; it is not a runtime consumer any more.

### 2.1 Request paths

| Path | Serves | Auth |
|---|---|---|
| `https://<HOST>/llm/` | llama.cpp web UI (trailing slash required) | None |
| `https://<HOST>/llm/v1` | OpenAI-compatible API base | None |
| `https://<HOST>/llm/health` | `{"status":"ok"}` once the model is loaded | None |
| `https://<HOST>/` | Hermes Webapp (sign-in gate) | Basic auth or OIDC |
| `http://<HOST>/...` | Redirect to HTTPS | — |
| `http://<NODE_IP>/llm/...` | Redirect to `https://<HOST>/llm/...` | — |
| `http://llama-cpp-vulkan.llama-cpp-vulkan.svc:9090/v1` | In-cluster model API | None |
| `http://127.0.0.1:9120/` | `port-forward` fallback for the Webapp | Basic auth or OIDC |
| `http://127.0.0.1:8642/health` | Hermes API health | None |


### 2.2 Cluster objects

**`llama-cpp-vulkan`** — the GPU namespace

| Object | Notes |
|---|---|
| `Deployment` | 1 replica; `llama-server` plus a one-shot model-download init |
| `Service` | `ClusterIP`, 9090 |
| `ConfigMap` | `mcp.json`: one search entry, reached through a stdio bridge |
| `Secret` (TLS) | Router certificate for `<HOST>` |
| `NetworkPolicy` | Only TCP 9090 reachable from other pods |
| `IngressRoute` ×2 | `websecure` for `/llm`; `web` → HTTPS redirect |
| `Middleware` ×4 | Trailing-slash fix, `/llm` strip, HTTPS redirect, IP redirect |

**`hermes`** — the agent namespace

| Object | Notes |
|---|---|
| `Deployment` | 1 replica, `Recreate`; one seed init container, one Hermes container |
| `PersistentVolumeClaim` | 10 GiB `local-path`, mounted at `/opt/data` |
| `Service` | `ClusterIP`, 9120 (Webapp) and 8642 (API) |
| `ConfigMap` | Seed only: `config.yaml`, `SOUL.md`, `AGENTS.md`, `USER.md`, `MEMORY.md`, `TASKS.md`, `IDENTITY.md` |
| `Secret` | `hermes-secrets`: model-provider key, GitHub token, Monday key, Webapp basic-auth values, Notion token; plus `hermes-outlook-token` |
| `Secret` (TLS) | `hermes-tls`, a namespace-local copy of the `<HOST>` certificate |
| `IngressRoute` ×2 | `websecure` for `/` excluding `/llm`; `web` → HTTPS redirect |
| `NetworkPolicy` | None in this namespace; the old OpenClaw policy remains in the retired `openclaw` namespace |

The **`openclaw`** namespace still exists for rollback: its Deployment is at zero, its
image-refresh CronJob is suspended, its IngressRoutes are deleted and its 10 GiB PVC is
retained. It is no longer an active consumer.

**`search`** — shared by the active consumers

| Object | Notes |
|---|---|
| `Deployment` | 1 replica; MCP server container plus two native sidecars |
| `Service` | `ClusterIP`, 3000 |
| `ConfigMap` | Metasearch settings, JSON output enabled |
| `Secret` | Metasearch secret (lives here, not in the consumer namespaces) |
| `NetworkPolicy` | Port 3000 from `llama-cpp-vulkan` and `hermes` (the policy still names retired `openclaw`) |

### 2.3 Resource envelope

| Workload | Requests | Limits |
|---|---|---|
| `llama-server` | 12 GiB RAM, 8 CPU, 1 GPU | 26 GiB RAM, 12 CPU, 1 GPU |
| `hermes` | 1 GiB, 300m | 4 GiB, 2 CPU |
| `mcp-searxng` | 128 MiB, 100m | 512 MiB, 500m |
| `searxng` | 256 MiB, 100m | 768 MiB, 1 CPU |
| `flaresolverr` | 512 MiB, 500m | 1536 MiB, 1 CPU |

The Hermes container's 4 GiB limit covers the Python gateway, WhatsApp bridge, Webapp
and MCP subprocesses. The earlier OpenClaw gateway used a V8 heap cap below its
container limit; that tuning no longer applies. The Hermes image is ~3.36 GB, much
larger than the OpenClaw slim image because the official image bundles its browser and
runtime dependencies.

The llama limit has the same shape but a different trap: it must clear the **peak** GPU
footprint, not the idle one. The 14.8 GiB idle / **19.93 GiB** peak figures were measured
with a single 131k slot and caused an `OOMKilled` under the old 20 GiB limit. The live
server now runs `-np 2`, so it reserves two 131k KV caches while sharing the weights;
the 26 GiB limit is the guard. Idle `mem_info_gtt_used` understates the requirement;
sample it while generating.

---

## 3. Decisions and why

The system converged on: **single-node k3s, Vulkan rather than ROCm, gpt-oss-20b rather
than a dense 14B, the agent in its own namespace, path routing on one hostname, and a
private CA.**

| # | Decision | Why | Rejected |
|---|---|---|---|
| D1 | Single-node k3s on bare Ubuntu | One box; k3s supplies the service load balancer, Traefik and a local-path provisioner with no control-plane burden | Minikube, kind, kubeadm — each adds a layer without benefit on one host |
| D2 | Abandon Ollama | Its runtime filters this iGPU out of the GPU path; older releases could not pull current models; forcing the Vulkan backend hung or produced zero tokens | Vendor workaround environment variables — none survived |
| D3 | llama.cpp with the **Vulkan** backend | ROCm on this APU was slow and needed unofficial overrides; Vulkan uses the host RADV stack, needs only the DRM device nodes, and cut the image from ~22 GB to ~821 MB | ROCm build — worked, but slow and heavy |
| D4 | **gpt-oss-20b MXFP4** as the served model | ~11.3 GiB fits the 26 GiB container and the 32 GiB GPU aperture with room for the model's full 131k context; MXFP4 is the model's native quant; its chat template carries reasoning effort and tool calls | Dense Qwen3-14B (~4.6 t/s); Qwen3-30B-A3B (18.6 GB, failed to load); Gemma-26B-A4B (evaluated) |
| D5 | Two slots, 131k context each, `--jinja`, low reasoning effort | Two 131k slots fit after the GPU ceiling was raised, and the second slot keeps background, WhatsApp and utility work from queueing behind a long chat. The chat template requires `--jinja`, and reasoning effort is passed as a template argument | One slot — safer, but it serialised chat and utility traffic; four slots — more KV cache for no throughput gain on one iGPU |
| D6 | **No browser in the model path; the Hermes image ships one** | The headless-browser sidecar and its MCP bridge were removed from the llama pod: bare headless shells are blocked by most sites, the reduced tool surface was three verbs, llama.cpp discards image parts of tool results, and the model is text-only. Page text still comes from the search server's URL-read tool. The replacement Hermes image is broader and ships Chromium plus browser-provider plugins by default; the model remains text-only, so this is an accepted image-size and tool-surface cost, not a return to browser-driven page reads | Chromium sidecars in the model pod; a browser-dependent read path |
| D7 | Agent in its own namespace | Isolation boundary: only the Webapp is published, the service stays `ClusterIP`, and the model is reached across namespaces by DNS | Same-pod variant — kept as a reference only, never run alongside |
| D8 | Path routing: Hermes at `/`, model at `/llm` | One hostname, one certificate, no extra DNS names. `/llm` is stripped because the server has no prefix support; the Hermes router excludes `/llm` instead of stripping it | Subdomains (more DNS/cert work); a `/bot` prefix (removed) |
| D9 | Private CA for a `.local` name | Public CAs cannot issue for `.local` (reserved for mDNS) and no public validation method applies; a private root trusted once per client is the practical browser-trusted option | ACME/Let's Encrypt (not issuable); DNS-01 on a public zone (rolled back by choice); public-IP cert (needs a public IP, 6-day lifetime); plain self-signed (browser warnings) |
| D10 | Local model primary; hosted models for fallback, vision and utility | Keeps normal chat and tool use on the LAN and the GPU; hosted models only handle images, titles and failover. There is no difficulty router — "think harder" is a deliberate model switch | A second local model — the two slots are already used by the primary model and background traffic |
| D11 | **Microsoft 365 replaces Google Workspace**, through the `outlook-calendar` skill; WhatsApp is a Hermes bridge channel | One Graph app registration (`MSGRAPH_CLIENT_ID`/`TENANT_ID`) covers mail, calendar, OneDrive and Word, so a single token replaces a CLI-plus-MCP pair. The skill is a documented CLI surface (`calendar.mjs`) behind exec. WhatsApp uses Hermes's built-in Baileys bridge: two allowlisted DM numbers, two allowlisted groups, mention gating, and one owner per number. Google Workspace/Gmail stays removed; the Hermes image's default Google Gemini and Google Chat plugins are present but not configured as Gmail | The `gog` Google Workspace CLI/MCP pair (removed); hosted Google MCP preview; OpenClaw's per-group multi-agent routing (not supported on one Hermes WhatsApp session) |
| D12 | Config lives on the volume after first boot | Hermes keeps `config.yaml`, `SOUL.md`, `AGENTS.md`, `memories/` and its sessions on the `/opt/data` PVC. The ConfigMap seeds those files only when missing; edits through the Webapp or CLI land on the PVC. Deliberate reseeds discard WhatsApp credentials and MCP tokens, so the seed remains a first-boot input, not a live source | Treating the ConfigMap as authoritative — changes are ignored after first boot; re-seeding over a live PVC |
| D13 | **One shared search stack** | Both consumers are MCP clients of one service: one metasearch config, one result cache, and one renderer/solver (the expensive part). Decoupled from the GPU pod's 12 GB model reloads | Two sets of sidecars; calling into the GPU pod's own search sidecar, which coupled search availability to model restarts |
| D14 | **No speculative decoding** | Measured, not assumed: the EAGLE3 Q8 draft gave **7.15 t/s against 13.96** with only 9.2% draft acceptance. Generation here is bandwidth-bound, so the draft competes for the same bytes and low acceptance is a pure loss | EAGLE3 drafts shipped with the model; the build supports `draft-eagle3` |
| D15 | **Rules-only identity and workspace instructions** | Hermes injects `SOUL.md` and `AGENTS.md` each turn. The migrated Hermes `AGENTS.md` is 4,640 bytes and `SOUL.md` 1,521 bytes; explanation remains in `LLAMA.md`. The earlier OpenClaw rules file grew to 19,017 bytes deliberately for its memory/definition-of-done protocol; the Hermes rewrite keeps the same rules in a shorter, tool-specific form. The OpenClaw live turn was measured at 24,111 prompt tokens with 465 new tokens | A prose-heavy rules file — reads better, costs budget on every request; copying OpenClaw-specific tool names into Hermes |
| D16 | **Tools via MCP, procedures via skills** | MCP is kept for tool surfaces with typed schemas: GitHub (hosted, PAT), search (hosted SearXNG) and Notion (local stdio). Microsoft 365 remains a skill because its 40-odd Graph operations are better expressed as one documented CLI than as 40 schemas injected every turn. The Notion server moved from hosted OAuth to the local token server after Notion's hosted OAuth repeatedly failed with `Invalid MCP state`; the tool surface is 24 tools. Hermes's skill IDs and tool IDs are likewise distinct | Every integration as an MCP server — the removed `gog` server carried its own stdio bridge, keyring wrapper and init container; hosted Notion OAuth as the only path |
| D17 | **Hermes replaces OpenClaw** | OpenClaw's SQLite state and plugin dependencies became unreliable enough that the migration cost was lower than continuing to repair it. The running image is `nousresearch/hermes-agent:v1.0.4` plus a thin layer for the existing Outlook skill (~3.36 GB); Webapp, WhatsApp bridge and MCP support are built in. OpenClaw is left at zero replicas with its PVC, Service and suspended refresh CronJob for rollback | Continuing to debug OpenClaw's SQLite/plugin stack; a from-scratch agent image; porting the old multi-agent WhatsApp routing (Hermes supports one agent per number) |
| D18 | **Single-owner Webapp authentication** | Hermes is explicitly single-owner: every authenticated browser sees the same chats, memory and tools. Username/password admits one account (`admin`, password in `hermes-secrets`); Nous Portal also admits one; self-hosted OIDC is the only multi-account provider, and all its accounts still act as the owner. Basic auth can be moved from the Kubernetes Secret to an scrypt hash in `config.yaml`, and OIDC can use a public PKCE client without a client secret. | Per-user accounts and permissions inside one Hermes profile; exposing the Webapp without a sign-in gate; using `admin` as the only long-term identity if multiple people need to sign in |
| D19 | **Broad default plugin set on the Hermes image** | The official image auto-enabled 54 bundled plugins, including Google Gemini (`google`), Google Chat (`google_chat`) and browser-provider plugins. No Gmail or Google Workspace configuration was added; the Outlook skill remains the mail path. This broad default is accepted for now, and is larger than the pruned OpenClaw allowlist; future pruning must preserve the model provider, MCP and WhatsApp plugins | A minimal plugin set without an explicit allowlist; assuming the image's default plugins match the retired OpenClaw configuration |

### 3.1 Why this host

The host is a 64 GB unified-memory APU: a laptop-class CPU with a Radeon 890M iGPU and
no discrete card. That is the whole point — one low-power box, no PCIe GPU, no
separate power/cooling budget — and it sets a hard ceiling. Everything downstream
(model size, backend, context length, slot count) follows from that ceiling rather
than from preference.

It shipped with a single 32 GB stick. Filling the second SODIMM slot was the
highest-impact change in the entire build — generation went from 13.9 to **26.7 t/s**
and prefill from 329 to 417 t/s, with no configuration change at all. The box had been
running at half its memory bandwidth for the whole project, and no amount of backend
tuning could have recovered it.

Three lessons came out of the hardware selection, in order of how much they cost to
learn:

1. **Pick the model for the GPU you have, not the other way round.** A 14B dense model
   and a 20B mixture-of-experts model are both "small", but they are not equivalent on
   a bandwidth-limited iGPU.
2. **Drivers are part of the model.** The GPU stack, the kernel driver and the
   container's userspace loader are three separate things, and any one of them missing
   produces the same useless symptom: silent CPU fallback.
3. **Memory is the real constraint — and channels matter more than capacity.** Unified
   memory means the GPU budget and the system budget are the same pool, and the
   graphics translation table default caps
   what the GPU may take from it.

### 3.2 Why llama.cpp and not Ollama

The APU sits in a gap: the vendor's runtime compiles for the target (`gfx1150`) but
filters integrated GPUs at runtime, with only the larger sibling part allow-listed; the
allow-list change was rejected after crashes during graph reservation. Older releases
recognised the GPU but could not pull current models. Forcing the Vulkan backend
produced hangs, crashes, or 100% GPU utilisation with zero tokens.

llama.cpp has no allow-list and no validation gate, and it compiles for the exact
target. That is why it *replaced* Ollama rather than being added beside it.

### 3.3 Why Vulkan and not ROCm

The ROCm image worked but generated at **4.36–4.64 tokens/second** on a dense 14B,
with prompt processing around 62 t/s. Vulkan raised prompt processing to **191 t/s**
and cut the image from ~22 GB to ~821 MB — but generation stayed ~4.6 t/s, because a
dense 14B model is bandwidth-bound on this iGPU.

That result is the important one: the backend was never the bottleneck. The fix was
architectural — a model that reads far less memory per token.

Two vendor-specific lessons carried over into the final manifests:

- The ROCm tuning variables are ROCm-only and were removed for Vulkan.
- The render node is owned by a **dynamically allocated group**, not by the `video`
  group. If the pod's supplemental groups omit it, llama.cpp silently falls back to
  CPU. This is the single most common way this deployment breaks on a new host.

### 3.4 Why this model

| Model | Size | Outcome |
|---|---|---|
| Qwen2.5-7B Q4 | ~4.7 GB | First test; replaced |
| Qwen3-14B Q4 | ~9 GB | Dense; 4.4–4.6 t/s on both backends; replaced |
| Qwen3-30B-A3B Q4 | ~18.6 GB | Failed to load: GPU out of memory for command submission, device lost; exceeds the default GTT budget |
| Gemma-26B-A4B Q4 | ~16.8 GB | Evaluated as a mixture-of-experts alternative; not deployed |
| **gpt-oss-20b MXFP4** | **~11.3 GiB** | **Final**; the full 131k context fits |

The final model is a mixture-of-experts design: 20.9B parameters stored, a small
fraction active per token. On a bandwidth-bound iGPU that matters more than parameter
count — the bytes read per generated token are what set the token rate.

| Property | Value |
|---|---|
| File size | 12,109,566,624 bytes (~11.3 GiB) |
| Parameters | ~20.9B (mixture of experts) |
| Served context | 131,072 tokens (the model's trained window) |
| Quantization | MXFP4 (the model's native format) |
| Usable GPU memory reported | ~14,600 MiB |

The 30B failure was a host-level memory budget problem, not a manifest bug: the weights
alone exceeded what the GPU was allowed to map. The ceiling is now raised to 32 GiB (the
server reports 33,792 MiB), which is what makes the full 131k context possible — see
[4.3](#43-the-gpu-memory-ceiling) for the knob, its cap and the measured cost.

---

## 4. Serving design

### 4.1 The image

An off-the-shelf image does not satisfy two requirements, so the deployed image is
built from a short multi-stage recipe and imported into the cluster's containerd —
there is no registry in the loop.

1. **Vulkan for this APU.** llama.cpp is compiled from source with the Vulkan backend
   enabled, so the binary is guaranteed to contain the backend plus a matching loader
   and userspace driver set. The host supplies only the kernel driver and device nodes.
2. **A Node runtime for the MCP bridge.** The search MCP server is reached through a
   stdio-to-HTTP bridge that lives in the `llama-server` container. The image therefore
   carries Node 24 at the exact path the MCP config references. A plain llama.cpp image
   has no Node.

Design notes that matter on a rebuild:

- The image is roughly 821 MB, versus ~22 GB for the ROCm equivalent. That difference
  is why the disk layout works at all.
- Fetching the weights at pod start adds minutes of first-start latency, so the model
  is downloaded once by an idempotent one-shot init container into a host directory
  that is mounted at the same path in the pod. Restarts reuse the file.
- The GPU must be proven *outside* Kubernetes before deploying: run the image
  directly with the device node passed through and list devices. If that prints only
  the CPU, the problem is the image or the group mapping, not the manifest.
- Build inputs (the llama.cpp revision, the bridge package version) are the two things
  that must be pinned for a reproducible rebuild; the recipe leaves both floating.

### 4.2 The serving profile

| Choice | Reason |
|---|---|
| All layers offloaded (`-ngl 99`) | The model must sit entirely in GPU-addressed memory |
| Two slots (`-np 2`) | The GPU ceiling now fits two 131k slots; the second gives background, WhatsApp and utility traffic somewhere to run while a chat is in flight |
| 131k context per slot | Matches Hermes's declared window; see [4.3](#43-the-gpu-memory-ceiling) and [5.2](#52-context-budget) |
| Batch and micro-batch 512 | Fastest prompt processing observed on this iGPU |
| Jinja templates + reasoning-effort argument | The model's chat template carries reasoning effort and tool calls; without it, tool use degrades |
| Sampling: temperature 1.0, top-p 1.0, top-k off | The model's recommended sampling |
| MCP server config file | Registers the search server at startup through the stdio bridge |
| CORS pinned to the HTTPS origin | The browser UI and API calls come from one origin |
| No model alias | The API reports the model id as the file path; clients that validate ids strictly need an alias |

Two things that look like misconfiguration and are not:

- **Flash attention reports itself disabled.** On this backend and GPU it is
  unsupported over KV rows. Quantized KV cache attempts make it worse (30–69% slower
  historically), so the default f16 cache is kept.
- **`/health` returns 503 for minutes after start.** The model is being loaded from
  disk; startup probes allow for it.

Speculative decoding was the one speed lever with real promise, and it failed on
measurement: the EAGLE3 Q8 draft produced **7.15 t/s against 13.96** with 9.2% acceptance.
On an iGPU the draft reads the same system memory as the target, so each rejected draft
token is a full memory pass spent for nothing.

### 4.3 The GPU memory ceiling

On an APU the GPU has no memory of its own: it addresses system RAM through the graphics
translation table, and the default ceiling is roughly half of RAM. That ceiling — not the
container limit — is what caps context length, because the weights and the KV cache both
have to fit under it.

| Knob | Default | Deployed | Effect |
|---|---|---|---|
| `amdgpu.gttsize` | ~half of RAM | 32,768 MB | Raises the address space the GPU may map |
| `ttm.pages_limit` | ~half of RAM, in 4 KiB pages | 8,388,608 pages (32 GiB) | The allocator's cap on buffer objects; binds when lower than `gttsize` |

**Set both.** `gttsize` only builds the aperture; the pages behind it come from TTM, so
raising one without the other produces a window that looks bigger than the memory it can
back. The kernel says so plainly, in two lines that are easy to scroll past:

```
amdgpu: GTT size has been set as 21474836480 but TTM size has been set as 15309492224, this is unusual
amdgpu: Configuring gttsize via module parameter is deprecated, please use ttm.pages_limit
```

Give them the same value and the warning disappears. `ttm.pages_limit` is a permission,
not a reservation: it does not take memory at boot, it just lets TTM hand out up to that
much.

Cost, measured rather than estimated: each step of 32k tokens adds 0.85–1.0 GiB, about
**30 KiB per token**. At one full 131k slot the GPU holds 14.8 GiB (13.4 GiB of GTT plus
1.4 GiB of the 2 GiB firmware carve-out), and the server still reports **18,634 MiB free**
of its 33,792 MiB budget. The live server now reserves two 131k slots and shares the
weights; the extra KV cache fits under the raised ceiling. Loading the whole window takes
about five seconds when the model file is in page cache.

Read the total from the server, not from `vulkaninfo`: the driver splits the budget
across two heaps, and llama.cpp sums them. Querying before the ceiling was raised showed
~14,600 MiB; after raising both knobs the same command reports 33,792 MiB.

Raising the ceiling is a boot-time change: edit the kernel command line, regenerate the
boot config, reboot. No pod restart can pick it up — and both steps are required. Editing
`/etc/default/grub` without re-running the generator leaves the old line in the boot
config, and a malformed value takes the GPU away entirely rather than being ignored:
`ttm.pages_limit=12,582,912` is rejected for the comma, `ttm` fails to load, `amdgpu`
depends on it and so cannot load either, and `/dev/dri` never appears — which surfaces as
a `Pending` pod failing a `hostPath` check, several layers away from the real cause.

### 4.4 Rollouts need `Recreate` with one GPU

The deployment requests `amd.com/gpu: 1` and the node advertises exactly one. The default
`RollingUpdate` strategy surges a second pod before terminating the first, and that pod
sits `Pending` forever waiting for a GPU the old pod is still holding. The old revision
keeps serving and the rollout hangs, which reads as a stuck deploy rather than a
scheduling problem.

`strategy: Recreate` is the honest setting for a single-GPU workload: the old pod
terminates, the new one loads in its place. The cost is a gap equal to the model load —
seconds when the file is in page cache, about 20 s cold — which is the right trade for a
single GPU serving two slots.

---

## 5. Hermes agent design

The agent is Hermes Agent v1.0.4, one replica (`Recreate`) on a 10 GiB node-local
volume mounted at `/opt/data`. The official image starts as root, performs its
ownership/setup pass, and runs the gateway and Webapp under s6; the pod has a
writable root filesystem and the default service-account token. That is less
hardened than the retired OpenClaw pod, which ran non-root, read-only and without a
service-account token, and it is the main security regression of the replacement.
The image is `nousresearch/hermes-agent:v1.0.4` plus the Outlook skill; state,
secrets, pairing and MCP tokens live on the PVC.

Hermes serves the Webapp on `:9120` behind a sign-in gate and the API on `:8642`.
Sign-in is currently basic auth with one `admin` account; OIDC is the only provider
that can admit multiple identities, and all identities still act as the same owner.

### 5.1 Init ordering

There is one init container. It seeds the Hermes home from the generated ConfigMap
**only when each file is missing**:

- `config.yaml`, `SOUL.md`, `AGENTS.md`, `TASKS.md`, `IDENTITY.md`;
- `USER.md` and `MEMORY.md` into `memories/`;
- the Microsoft Graph token from the `hermes-outlook-token` Secret into
  `outlook/token.json`;
- ownership of `/opt/data` to the `hermes` uid (10000).

The Microsoft 365 skill is not installed by an init container: it is baked into the
image under `/opt/hermes/skills/productivity/outlook-calendar`, with its Graph token
at `/opt/data/outlook/token.json` on the volume. The Outlook skill still uses the
legacy `OPENCLAW_CONFIG_DIR` environment variable for that state directory; the
Deployment sets it to `/opt/data`.

One lesson from the OpenClaw-era skill work still applies under Hermes: **the
container environment does not propagate to child processes the agent spawns.** Any
CLI a skill wraps must set its own `HOME` and auth path, or it falls back to the image
layer and dies with a permission error.

### 5.2 Context budget and the static floor

The llama.cpp server's `-c 262144` is split across `-np 2`, so each slot is 131,072.
Hermes declares `model.context_length: 131072`. The OpenClaw-era gateway explicitly
subtracted `maxTokens: 12288`; Hermes has no matching field in this config, but the
model still needs output headroom, so the practical prompt target remains about
118,784 tokens per slot:

```
per-slot prompt target ≈ 131072 − 12288 = 118784
```

The original OpenClaw split left the prompt budget a few thousand tokens short of a
typical tool-heavy turn, so turns ran in compaction mode and tool results could be
dropped before the model saw them — which presents as "the page came back empty" even
though the fetch succeeded. Both numbers moved together: to 40,960 in the config,
then to 65,536, and finally to the model's full 131,072 once both GPU knobs were set.

| Setting | Original | Now | Role |
|---|---|---|---|
| Server allocation | 32,768 | **262,144 total / 131,072 per slot** | What the server allocates across `-np 2` |
| Agent context window | 32,768 | **131,072** | What a Hermes turn may fill |
| Answer headroom | 8,192 | ~12,288 | The OpenClaw `maxTokens` reserve, kept as the observed target |
| Prompt target | 24,576 | ~118,784 | What compaction works against |

**Every turn carries a fixed tax before any conversation.** System prompt, tool catalog
and identity/rules are sent on each request. The current Hermes home has a 4,640-byte
`AGENTS.md` and a 1,521-byte `SOUL.md`; the image's default plugin set (54 enabled) and
the GitHub, SearXNG and Notion MCP surfaces add the tool-catalog portion. The old
OpenClaw measurements — a 19,017-byte rules file, 18,805-token and 24,111-token prompt
samples — are historical and are not the current floor.

That tax costs **budget**, not **time**: a live OpenClaw turn reported `promptTokens
24111` while only **465** tokens were new, the other 23,646 served from the prompt
cache. So the floor is paid once per session in prefill and every turn in headroom. At
a 32k working window it left ~5.7k for conversation and compaction ran constantly; at
131k it is noise.

The rules were rewritten for Hermes's actual tool names rather than copied from
OpenClaw's tool-specific instructions. Splitting instructions from explanation still
matters, and keeping the instructions accurate matters more than keeping them short:
the memory protocol, definition of done and secret-handling rules stay in the short
Hermes `AGENTS.md` because they stop the agent from claiming unverified work or
probing credentials. The broad default plugin set is the new fixed tax; it is the
main reason to prune plugins rather than shorten the rules.

**The failure mode is drift between the two sides.** For a while the OpenClaw gateway's
config declared 40,960 while the server still ran 32,768, because the manifest had been
edited and never applied. The gateway then budgeted 34,816 and sent prompts the server
silently truncated; the real budget was 26,624. The number that matters is
`min(server, agent) − answer headroom`, so both sides change in the same pass, and the
check afterwards is the server's own `n_ctx_slot`, not the config file.

**The agent now runs the full 131k per-slot window.** That is a deliberate reversal: at
a 32k working set the OpenClaw agent compacted constantly and lost tool results
mid-task, and the extra room is worth the latency. The OpenClaw gateway's output
reserve was moved to 12,288 at the same time; Hermes no longer exposes that as a
`maxTokens` field, but a tool-calling turn still needs room for its reasoning *and* its
tool-call JSON inside one response.

Prompt length is paid twice: once in prefill before the first token, and again in
attention on every generated token. Measured on this host:

| Context | Generation | Prefill |
|---|---|---|
| ~0 tokens | 13.9 → **26.7 t/s** | — |
| 37k tokens | 10.7 → ~20 t/s (interpolated) | 265–400 t/s |
| 62k tokens | 9.3 → **17.5 t/s** | 329 → 417 t/s |

The second SODIMM was the highest-impact change in the whole build: **1.9× generation and
1.27× prefill**, with no configuration change at all. It is also the one thing the
software tuning could never deliver — the earlier bandwidth probe of ~33 GB/s was a
single-channel figure, and doubling the channels doubles what the iGPU can stream.

Letting the agent accumulate history toward 120k therefore costs speed on every token and
turns any prompt-cache miss into minutes of prefill. Capping the working set keeps turns
in the fast part of the curve; the 131k allocation stays available — and costs memory,
not speed — for occasional long documents sent to the API directly. The 4× move was
verified with a 120,476-token prompt returning 200, which is exactly the case the big
window is for.

When prompts still grow, the levers are the tool catalog and the workspace rules, not
the window: a trimmed search schema, capped result counts and result sizes, and
narrowing the largest remaining toolset (the code-host MCP server, ~30 tools) at the
server rather than in the prompt.

### 5.3 Model lanes

| Purpose | Model | Note |
|---|---|---|
| Chat, tools, general work | Local `gpt-oss-20b` | Primary; on the LAN, on the GPU |
| Failure / overflow | Hosted large model | Fallbacks run only when the primary errors |
| Images, screenshots, PDFs | Hosted vision model | Automatic when the active model is text-only |
| Titles, narration, small tasks | Hosted small model | Deliberate: utility traffic stays off the local slots |

There is no difficulty-based router. Deeper reasoning is a deliberate model switch, and
vision is routed automatically because the local model has no projector.

### 5.4 Configuration is state

The seed only applies when each file is missing. After first boot the volume copy is
authoritative:

- changes made through the Webapp, CLI or agent survive restarts;
- editing the seed ConfigMap alone changes nothing — including the Webapp URL,
  trusted proxies, model providers, channels, MCP servers and identity files.

Hermes does not have the OpenClaw workspace-snapshot layer in its state database: the
identity/rules files on the PVC are loaded directly. Deliberate reseeds still discard
WhatsApp credentials and MCP OAuth/token state, so the seed is a first-boot input, not
an update mechanism. For a single key, editing the volume copy is the lower-risk path.

### 5.5 Trusted proxies

Traffic arrives from Traefik inside the cluster's pod network. The Hermes Webapp trusts
the pod CIDR (`dashboard.trusted_proxies: ["10.42.0.0/24"]`) so it accepts
`X-Forwarded-Proto` and `X-Forwarded-For`; without that, secure-cookie handling,
password-login rate limits and audit IPs see the proxy instead of the client.

---

## 6. Networking, TLS and search

### 6.1 One hostname, path split

A single hostname and a single certificate serve both the Hermes Webapp and the model:

- `/llm` → model service, after the prefix is stripped;
- everything else → Hermes Webapp on `:9120`, unchanged, including assets and WebSocket.

Two routing details are load-bearing rather than cosmetic:

- **The trailing slash on `/llm/`.** The model's web UI is a SvelteKit build that
  computes its base path from the current location. At `/llm` that base is empty, so
  its own asset and API requests hit the host root and the page renders blank. A
  redirect middleware rewrites bare `/llm` to `/llm/`. The regex matches only the bare
  path, so API traffic is untouched.
- **The Hermes router must exclude `/llm`.** Because it adds no strip rule, a plain
  catch-all would swallow the model path.

### 6.2 Why a private CA

`.local` is reserved for mDNS: public CAs are barred from issuing for it and no public
validation method can complete. A public IP certificate would need a public address and
a 6-day renewal cycle. The chosen path is a local CA:

| Item | Value |
|---|---|
| Root | RSA-4096, ~10 years, trusted once per client |
| Leaf | RSA-2048, 820 days, `DNS:<HOST>` and `IP:<NODE_IP>` SANs |
| Termination | At the ingress controller; both workloads keep serving plain HTTP inside the cluster |
| Secrets | One per namespace — TLS secrets do not cross namespace boundaries |

The leaf lifetime is deliberately under 825 days because Apple rejects longer-lived
leaves. Rotation re-issues only the leaf: the root and every client's trust stay put,
so a roughly two-yearly re-issue is the whole chore — a good candidate for a scheduled
system job.

Ordering matters: the TLS secret must exist before the routes, or the ingress
controller logs a missing-certificate warning and serves its default certificate.

Access control is a separate problem from transport security, and it is not solved
here: the model endpoint accepts anonymous requests. The documented options are edge
basic auth or an API key on the server itself — the latter also protects the port from
other pods, which edge auth does not.

### 6.3 Search as shared infrastructure

Search started life as a sidecar in the GPU pod, which coupled search availability to
model restarts and duplicated the expensive component. It is now one stack for the
cluster, consumed by the active `llama-cpp-vulkan` and `hermes` namespaces as ordinary
MCP clients (the retired `openclaw` namespace is still named in the policy):

| Container | Role |
|---|---|
| MCP server | Exposes search and URL-read tools over HTTP on :3000 |
| Metasearch | Loopback-bound, JSON output |
| Renderer/solver | Renders JavaScript pages and clears challenge pages for URL reads |

The two supporting containers run as native sidecars, so the MCP server starts only
after both are healthy. The pod is addressable, but the policy admits only the active
consumer namespaces (plus the retired OpenClaw entry).

Details that are easy to get wrong, and cost real debugging time:

- **The MCP endpoint runs stateless.** In the default stateful mode, clients open a
  notification stream and the handshake never completes, leaving an empty tool list.
  Stateless mode makes each request self-contained and returns "method not allowed" for
  the stream, which both clients treat as "no server stream".
- **The stdio bridge refuses plain HTTP** unless explicitly allowed, and the shared
  endpoint is HTTP inside the cluster. Without that flag, the tool list silently comes
  back empty.
- **Tool-call timeouts must exceed solver time.** The server's default per-call timeout
  is shorter than one solver acquisition, so the MCP entry carries its own larger
  timeout.
- **The tool list is built once at startup.** Changing the search endpoint requires
  restarting the consumer pod, not just the search pod.

The cost of sharing is one common failure mode: while the search pod is unhealthy, both
active consumers lose search — but the model and the Hermes agent keep running. That
was the intended trade.

---

## 7. Security posture

| Control | State |
|---|---|
| Transport | TLS from a private CA on the ingress path; plain HTTP inside the cluster |
| Model endpoint | **Unauthenticated** — TLS encrypts the hop, not the caller |
| Agent UI | Hermes Webapp sign-in gate: basic auth with one `admin` account (or self-hosted OIDC). Any authenticated browser acts as the owner and can execute commands in the container |
| Pod | Hermes official image starts as root and drops to uid 10000; writable root filesystem and the default service-account token. The pod has no hostPath and no GPU |
| Network policy | The `hermes` namespace has no NetworkPolicy yet; the search policy admits it. Policies are **not enforced** by the default CNI on stock k3s — treat them as documentation until the CNI is verified |
| Egress | Open, because plugin and tool installation needs package registries. A deny-by-default policy is documented but not applied |
| Secrets at rest | k3s secret has encryption at rest enabled |
| Agent guardrails | A workspace rule forbids installing software — a rule, not a sandbox |

The most sensitive asset is the mailbox grant: the Microsoft 365 app registration can
send mail and read OneDrive, its refresh token sits at `/opt/data/outlook/token.json`
on the Hermes volume, and the same CLI is reachable by the agent's exec tool, which
bypasses any tool allowlist. Narrowing it means removing `Mail.Send` at the app
registration, not editing instructions.

MCP credentials use the same Secret-backed pattern at a smaller scale: the GitHub PAT
and Monday API key are header substitutions, and the Notion integration token is passed
to the local stdio server from `hermes-secrets`. None appears in the config or this
document. The Notion token is a valid integration token rather than a hosted OAuth
grant; rotate it in Notion if it is ever exposed and update the Secret.

---

## 8. Rebuild outline

Ten phases, numbered 0–9, each with the gate that must pass before the next. The order
is not arbitrary: several steps fail confusingly if run out of sequence.

| # | Phase | Gate |
|---|---|---|
| 0 | **Baseline** — Ubuntu Server LTS on the host; note the kernel must provide the in-kernel AMD driver | `lspci` shows the display device |
| 1 | **Storage** — grow the root logical volume across the whole NVMe (the installer allocates a fraction), online | Root filesystem is nearly the full disk |
| 2 | **GPU userspace** — Mesa Vulkan drivers plus tools; add the user to the render and video groups; discover the render node's group ID numerically; raise the GPU memory ceiling on the kernel command line (aperture *and* allocator limit) | `vulkaninfo` reports the RADV device, **not** llvmpipe; the kernel log reports the expected GTT size |
| 3 | **Host identity** — publish a stable `.local` name over mDNS, pinned to the LAN interface; open 80/443 and the mDNS port | The name resolves to the LAN address, not a cluster address |
| 4 | **k3s** — write the config before installing: keep Traefik and the service load balancer, set kubeconfig mode, optional node labels; optionally enable secrets encryption | Node ready, load balancer has the node IP, local-path storage class present |
| 5 | **Model** — place the GGUF on the host model directory; the init container will also fetch it | File size matches the expected bytes |
| 6 | **Images** — build the Vulkan + Node model image, import it and the Hermes image into containerd (no registry); prove GPU visibility from the model image | The model image lists `Vulkan0` with the iGPU; `hermes-agent-outlook:v1.0.4` is present in containerd |
| 7 | **Foundations** — namespaces `llama-cpp-vulkan`, `search` and `hermes`; the search secret in the search namespace; Hermes secrets; private CA and one leaf pushed into **both** `llama-cpp-vulkan` and `hermes` | Both TLS secrets present before any route is applied |
| 8 | **Workloads** — search first, then the model (wait for the load), then Hermes; import the Hermes image into containerd first | Search pod healthy; `/health` returns ok; Hermes Webapp/API ready |
| 9 | **First boot** — configure the model provider, MCP servers and channels; migrate or pair WhatsApp; register the Microsoft 365 app and complete the device-code auth so the Graph token lands on `/opt/data/outlook/token.json`; supply the Notion integration token; understand that the volume wins afterwards | A prompt is answered by the local model; the Outlook skill reads the calendar; WhatsApp is connected; the Notion local MCP discovers its tools |

Constraints worth writing down before starting:

- **Image before pod.** The pull policy is "never", so the node must hold the image
  before the manifest is applied.
- **Secret before route.** Otherwise the ingress layer serves its default certificate
  and clients see a name mismatch rather than a missing-secret error.
- **Search before consumers.** Both active consumers build their tool list at startup.
- **First model load is slow.** The init container downloads ~12 GB, then the server
  loads it; first start takes minutes, and the health endpoint is unavailable until
  then.
- **Group IDs are host-specific.** The render group is allocated dynamically, so the
  numeric IDs in the manifest travel with the host, not with the code.
- **One GPU means `Recreate`.** A rolling update cannot place the replacement pod while
  the old one holds the device, so the rollout hangs instead of failing loudly.

---

## 9. Verification layers

Each layer was proven independently, bottom-up, so a failure is attributable rather
than ambiguous.

| Layer | What proves it |
|---|---|
| Host | Device nodes present; render node group ownership matches the pod's supplemental groups |
| GPU in the image | Listing devices from the image shows the iGPU; inside the pod the same command shows the same |
| Model server, direct | Health endpoint OK; model list reports the loaded file and context size; a short completion returns a valid response |
| Context budget | A 120,476-token prompt returns 200 instead of being truncated |
| Ingress | `/llm/health` and `/llm/v1/models` over the hostname; IP URLs redirect; bare `/llm` redirects to `/llm/`; the Hermes root returns `302 /login` |
| TLS | Handshake against the hostname verifies against the installed CA; issuer and SANs are as issued; a bare-IP handshake fails by design |
| Webapp | Sign-in gate reports `auth_required: true` with the configured provider; a signed-in session reaches the chat; `/health` on 8642 returns 200 |
| Search | MCP health reports its transport; the Hermes MCP test discovers the search tools; a JavaScript-only page returns text |
| Integrations | Mail authorization check passes; WhatsApp reports connected; Notion's local MCP discovers its 24 tools; GitHub's MCP test succeeds |

Distinguishing two identical-looking 404s was worth learning: a plain-text 404 is the
ingress layer finding no route, while a JSON 404 carrying the server's own header means
the route worked and the request reached the model server with the wrong method or
path.

---

## 10. Known gaps and maintenance

| Gap | Consequence |
|---|---|
| No generation benchmark for the final model | The 4.4–4.6 t/s figures belong to the earlier dense model. Prompt processing was measured at ~630 t/s at 57k tokens and ~227 t/s at 120k; generation rate near a full window is still unmeasured |
| Container tags still matter | The Hermes and llama images are local builds and the search images float; a byte-reproducible rebuild needs the Hermes base pinned and the search digests recorded. The Hermes image is ~3.36 GB |
| Certificates, tokens and OAuth clients are operator-held | A fresh install re-authorizes the mail integration, re-pairs WhatsApp and supplies the Notion integration token |
| Interactive integration state is not in files | Graph refresh tokens, WhatsApp session files and MCP OAuth/token state live on the volume; back it up or re-do them |
| Search is a shared dependency | Its pod restarting removes search from both active consumers at once |
| The GPU ceiling is set in the kernel command line | It is a boot-time setting; changing it means editing GRUB, regenerating the boot config and rebooting — not a pod restart |
| Two slots | Concurrency now folds into two queues; utility traffic is still deliberately routed to a hosted model to keep the local slots free |
| Device-code auth needs a human with a browser | A fresh install cannot complete Microsoft 365 setup unattended; the code/URL must be entered once, then the token lives on the volume |
| Skills are not MCP tools | Tools and procedures remain separate surfaces; instructions must name the skill or CLI path. The old OpenClaw `dispatch_action` caveat was agent-specific; Hermes has its own skill/tool split |
| Hermes Webapp auth is single-owner | Basic auth admits one account; users share every chat, memory and tool. OIDC can admit multiple identities but they still act as the same owner. Separate people need separate profiles or instances |
| The Hermes pod is less hardened than the retired OpenClaw pod | The official image starts as root, writes outside the data volume and receives the default service-account token; no NetworkPolicy exists in the `hermes` namespace |
| The Hermes image has a broad default plugin set | 54 plugins are enabled, including Google Gemini, Google Chat and browser providers. No Gmail or Google Workspace configuration exists, but the default surface is larger than the pruned OpenClaw allowlist |
| The OpenClaw PVC is retained | It consumes 10 GiB and its Service/CronJob objects remain; remove them once Hermes's Notion/WhatsApp behavior is confirmed |

Maintenance cadence:

| Cadence | Task |
|---|---|
| Monthly | Check the certificate timer and its logs |
| Quarterly | Back up the CA key and the agent volume; verify a restore |
| On Hermes upgrade | Back up the PVC, bump the official image tag in the derived image, rebuild/import, roll out, run `hermes doctor`, re-check MCP status and WhatsApp pairing |
| On model server upgrade | Rebuild with a pinned revision, import, roll out, re-list devices and re-check health |
| On model change | Check the GGUF against the memory budget, and update context length, provider window and download path together |
| On address or hostname change | Re-issue the certificate, update host rules, redirects, CORS origins and allowed origins |
| After editing a manifest | Apply and confirm the object count — apply does not prune removed objects |

---

## 11. Note on provenance and redaction

This document consolidates decisions from a series of working sessions that produced
the manifests, plus the failures that shaped them. It replaces a much longer
reconstruction guide that included every command, both certificate scripts, an
acceptance-test command list and a session-by-session audit.

Removed for publication: the LAN address, the hostname and any public zone name, the
k3s node name, personal phone numbers and chat-group identifiers, the mailbox address,
home-directory paths, session identifiers, and the repository layout of the original
deployment. Retained: the architecture, the decision record and its rejected
alternatives, the measurements that justified the model and backend choice, the
operational failure modes, and the shape of the rebuild.

Where a value is genuinely host-specific — group IDs, image sizes, memory budgets — the
observed number is kept and flagged as illustrative, because the *reasoning* about that
number is the useful part.
