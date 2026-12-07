# Personal-Homelab-Deployment
A tech-blog on the road to all-in-one homelab

**English** · [繁體中文](README.zh-HK.md)

---

## Building a 24/7 personal AI agent on an old mini PC: OpenClaw, iGPU embedding and page-level RAG

*2026-12-07*

I wanted a private AI assistant that runs around the clock. It has to remember things, take instructions over Telegram, and instantly find my university notes. I didn't want to rent a cloud server, so I ended up using an old mini PC (8th-gen i5 with integrated UHD 630), plus a Windows machine that usually sleeps but has an RTX 4080. This post records the overall architecture and a few pitfalls I ran into.

### Architecture at a glance

```text
             Telegram / WhatsApp / LocalSend
                          │
┌────────────────── Proxmox VE (old mini PC) ───────────────────┐
│ macOS VM ─ OpenClaw Gateway (listens on localhost only)       │
│   ├─ agents: daily (DeepSeek), local model, image gen, groups │
│   ├─ rag-library plugin: ingest + image transcription         │
│   └─ personal-rag MCP: page-level index + rerank              │
│ LXC ─ OpenVINO on the iGPU: embedding + reranker              │
│ OpenWRT, NAS                                                  │
└───────────────────────────────────────────────────────────────┘
                    │ reverse SSH tunnel + Wake-on-LAN
        Windows (RTX 4080): Qwen4 35B, Ollama, ComfyUI
```

- **The gateway is not exposed to the internet.** When I'm away from home I use Tailscale: Proxmox acts as a subnet router, so my phone or laptop behaves as if it were on the home LAN.
- **Pick the model per task**: DeepSeek Flash for everyday chat, switching to V4 Pro for hard problems. Private content and image transcription go to Qwen4 35B (A3B MoE) on the home GPU.
- **The Windows box sleeps most of the time**: when the plugin finds it unreachable it sends Wake-on-LAN automatically and waits up to 150 seconds. That saves both power and noise.

### Personal RAG: from PDF to answer

#### Ingestion

1. **PDFs with a text layer**: extract the text directly.
2. **Scanned pages, math and charts**: hand them to Qwen4 to transcribe into Markdown and LaTeX; charts become tables. While the GPU machine is asleep, fall back to macOS's built-in OCR, mark the item as pending, and redo it once the machine wakes up.
3. **Office files**: LibreOffice converts them to PDF inside a sandbox with networking disabled; Excel is unpacked directly into tables; PowerPoint is read together with the speaker notes.
4. Each document becomes a single Markdown file with one `## 第 N 頁` ("Page N") heading per page, and the original page images are kept alongside for cross-checking.

#### Embedding and rerank on the iGPU

The UHD 630 isn't fast, but it's enough for a 300M EmbeddingGemma plus a 0.6B reranker, and it leaves the CPU free for other services. With OpenVINO, two things to watch:

- **Dynamic shapes make the GPU kernel cache grow without bound.** Every new input length compiles a kernel and writes it to the cache — roughly 1 GB more per hour, which fills the disk fast. The fix: bucket input lengths into 7 levels (32–2048 tokens) and batch sizes into 4 levels, giving at most 28 shapes.
- **Use a fixed shape for the reranker.** I tried int8 dynamic quantization and it was extremely slow on the iGPU; in the end I used fp16 with a fixed shape of `[8, 256]`, about 3.5 seconds per call.
- GPU memory inside an LXC counts against the cgroup. Always bound tests with `systemd-run -p MemoryMax=…`; I OOM-killed the production service twice by accident.

#### Knowing whether it got better: build your own eval set

I sampled my own notes and wrote 55 questions, half Cantonese and half English. Each question accepts several correct answers: the same content in another document, or on an adjacent page, counts. The metric is MRR (mean reciprocal rank of the correct location), with a ±1 page tolerance:

| Approach | MRR | Correct at #1 |
|---|---|---|
| Baseline: hybrid search, vector 0.7 + keyword 0.3 | 0.71 | 32/55 |
| + English rewrite (multi-query search, merged with RRF) | 0.81 | 39/55 |
| Switch to a page-level index | 0.86 | 43/55 |
| **+ Qwen3-Reranker merged with the original ranking via RRF** | **0.90** | **47/55** |

A few findings:

1. **For Cantonese questions over English notes, one English rewrite is the best value.** It costs almost no extra time, and MRR on Chinese questions rises from 0.66 to 0.86.
2. **The reranker on its own is actually worse.** It only helps when merged with the original ranking via RRF. A small cross-encoder (gte-multilingual-base) gave limited gains; switching to Qwen3-Reranker-0.6B was where it became obvious, especially on Chinese questions.
3. **Page-level chunking beats a fixed 400 tokens.** OpenClaw's built-in chunker ignores page boundaries, so a chunk usually spans 3–4 pages: the page numbers are wrong and it adds noise. One chunk per page, with the repeated copyright footer and transcription notice removed, gained 4–6 more correct #1 answers.
4. **The eval set itself can be wrong.** The first version accepted only one answer per question, which underestimated every approach. Once I accepted multiple answers, the ranking made sense.

#### Sharing it with every AI over MCP

RAG is wrapped in a read-only MCP server exposing three tools — `rag_search`, `rag_read` and `rag_list` — so every AI shares the same library:

- Home agents: run directly on the VM, locally;
- Coding agents such as Claude Code and Codex: via SSH over stdio;
- ChatGPT, plus web and mobile Claude: through a Streamable HTTP endpoint on Cloudflare Tunnel, signing in with OAuth (details in the next section).

Now, when I ask about coursework, I no longer drag PDFs into the chat one by one. Pasting in a whole document can easily cost tens of thousands to over a hundred thousand tokens; with `rag_search` I only pull the few most relevant pages, usually a few thousand tokens.

#### For ChatGPT and Claude: OAuth via Cloudflare Access

The first version used a static token in the `x-api-key` header. Claude supports that, but ChatGPT's custom connectors only accept OAuth or no authentication at all — there's nowhere to put an API key. I didn't want to write my own OAuth server, so I ended up using Cloudflare Access's **Managed OAuth** (beta):

```text
ChatGPT / Claude (their cloud servers)
  → public domain (Cloudflare Access: OAuth, my email only, one-time-code login)
  → Cloudflare Tunnel (cloudflared on the NAS)
  → MCP server on the VM (verifies the JWT Access issues)
```

- **Access handles the whole OAuth flow**: it serves discovery metadata, supports dynamic client registration (DCR) and PKCE S256, and then issues tokens. Requests without a login get a 401 at Cloudflare and never reach the house.
- **Check ChatGPT's requirements before switching it on**: curl the metadata and confirm S256 is there, that there's a `registration_endpoint`, and that `issuer` and `authorization_servers` match exactly — only then change the backend.
- **Tighten the config**: redirect URIs only allow the ChatGPT and Claude callbacks; localhost and loopback clients are disabled.
- **Still verify it yourself at the backend**: Access forwards `Cf-Access-Jwt-Assertion` to the origin. My MCP server checks the signature, `aud`, `iss`, expiry and the email allowlist.
- **No extra packages**: the VM runs macOS's built-in Python 3.9, which has no JWT library. RS256 verification is really just RSA PKCS#1 v1.5: recover the value with `pow(sig, e, n)`, then compare it against the expected padding plus SHA-256 DigestInfo — about 30 lines. I signed 9 test tokens with openssl (valid, wrong aud, wrong iss, expired, other email, tampered content, `alg: none`, unknown kid, garbage); all were judged correctly before I shipped.
- **One trap**: I originally planned a WAF rule allowing only Anthropic's IP ranges. That would have blocked ChatGPT. With Access blocking unauthenticated requests, the rule is no longer needed.

Both work now: ask ChatGPT how to differentiate from first principles and it calls `rag_search` itself, then answers by quoting the original problem from my tutorial; ask Claude for an example of integration by parts and it gets a result in about 4 seconds.

Note that content retrieved through this endpoint is sent to OpenAI or Anthropic, so private documents were filtered out at ingestion time and never indexed.

### What I learned

- **Measure first, optimise second.** Without an eval set, "it feels better" is often an illusion.
- **Spread big batch changes out.** Each agent has its own index, so changing dozens of documents in one go re-embeds them several times over. I did that once, saturated the iGPU, and the agents looked stuck.
- **A small model with a good pipeline beats a big model used carelessly.** The most expensive part of this setup is just a gaming GPU that sleeps most of the time.
