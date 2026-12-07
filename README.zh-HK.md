# Personal-Homelab-Deployment
A tech-blog on the road to all-in-one homelab

[English](README.md) · **繁體中文**

---

## 用一部舊 mini PC 砌 24/7 個人 AI Agent：OpenClaw、iGPU embedding 同按頁 RAG

*2026-12-07*

我想要一個全日運作嘅私人 AI 助手。佢要記得嘢，可以喺 Telegram 叫佢做嘢，又可以即刻搵到我啲大學筆記。我唔想租雲端伺服器，結果用咗一部舊 mini PC（第 8 代 i5，內置 UHD 630），加上一部平時瞓覺、有 RTX 4080 嘅 Windows 機。呢篇記低整體架構，同埋幾個踩過嘅坑。

### 架構一覽

```
           Telegram / WhatsApp / LocalSend
                        │
┌──────────── Proxmox VE（舊 mini PC）─────────────┐
│ macOS VM ─ OpenClaw Gateway（只聽 localhost）      │
│   ├─ 多個 agent：日常（DeepSeek）、本機模型、生圖、群組 │
│   ├─ rag-library 插件：入庫、睇圖轉寫               │
│   └─ personal-rag MCP：按頁索引 + rerank            │
│ LXC ─ OpenVINO 喺 iGPU：embedding + reranker       │
│ OpenWRT、NAS                                      │
└───────────────────────────────────────────────────┘
          │ 反向 SSH 隧道 + Wake-on-LAN
   Windows（RTX 4080）：Qwen4 35B、Ollama、ComfyUI
```

- **Gateway 唔對外開放**。外出時用 Tailscale：Proxmox 做 subnet router，部手機或手提電腦就好似喺屋企內網咁。
- **按任務揀模型**：日常對話用 DeepSeek Flash，難題轉 V4 Pro。私隱內容同睇圖轉寫，就交畀屋企 GPU 上面嘅 Qwen4 35B（A3B MoE）。
- **Windows 平時瞓覺**：插件發現連唔到，就自動送 Wake-on-LAN，最多等 150 秒。電費同噪音都慳返。

### 個人 RAG：由 PDF 到答案

#### 入庫
1. **有文字層嘅 PDF**：直接抽字。
2. **掃描頁、數學公式、圖表**：交畀 Qwen4 睇圖，轉寫成 Markdown 同 LaTeX；圖表就轉成表格。GPU 機瞓緊嘅時候，先用 macOS 內置 OCR 頂住，標做待處理，醒咗再補做。
3. **Office 檔**：LibreOffice 喺 sandbox 入面轉做 PDF，並且禁止上網；Excel 直接拆成表格；PowerPoint 連講者備註一齊讀。
4. 每份文件存成一個 Markdown 檔，每頁有「## 第 N 頁」標題，另外保留原頁圖片，方便核對。

#### Embedding 同 rerank 用 iGPU 跑
UHD 630 唔算快，但跑 300M 嘅 EmbeddingGemma 同 0.6B 嘅 reranker 已經夠用，又可以將 CPU 留畀其他服務。用 OpenVINO 要留意兩樣嘢：

- **動態形狀會令 GPU kernel cache 無限增長。** 每個新 input 長度都會編譯一次 kernel，再寫入 cache，結果每小時大約多 1 GB，好快就塞滿磁碟。解決方法：將輸入長度分成 7 級（32 至 2048 token），batch 大小分成 4 級，最多只有 28 種形狀。
- **reranker 用固定形狀。** 試過 int8 動態量化，喺 iGPU 上極慢；最後用 fp16 加固定形狀 [8, 256]，每次大約 3.5 秒。
- LXC 入面嘅 GPU 記憶體會計入 cgroup。測試時一定要用 `systemd-run -p MemoryMax=…` 限住，我試過兩次唔小心 OOM，殺咗正式服務。

#### 點樣知道有冇改善：自己整評估集
我由自己啲筆記抽樣，寫咗 55 條題，一半廣東話、一半英文。每條題接受多個正確答案：同一內容喺另一份文件、或者相鄰一頁都計啱。指標用 MRR（答啱位置倒數嘅平均值），容許 ±1 頁：

| 做法 | MRR | 第一名答啱 |
|---|---|---|
| 最基本：向量 0.7 + 關鍵字 0.3 混合搜尋 | 0.71 | 32/55 |
| 加英文改寫（多句搜尋，用 RRF 合併） | 0.81 | 39/55 |
| 改用按頁切嘅索引 | 0.86 | 43/55 |
| **再加 Qwen3-Reranker，同原本排名 RRF 合併** | **0.90** | **47/55** |

幾個發現：

1. **廣東話問英文筆記，加一句英文改寫最抵。** 幾乎唔使額外時間，中文題嘅 MRR 由 0.66 升到 0.86。
2. **reranker 單獨用反而更差。** 一定要同原本排名用 RRF 合併先有效。小型 cross-encoder（gte-multilingual-base）幫助有限；換成 Qwen3-Reranker-0.6B 先明顯見效，尤其係中文題。
3. **按頁切比固定 400 token 好。** OpenClaw 內置嘅切法唔理頁數，一段通常夾住 3–4 頁，頁碼唔準，又有雜訊。改成一頁一段，再刪走每頁重複嘅版權頁腳同轉寫聲明，第一名答啱多咗 4–6 條題。
4. **評估集本身都會錯。** 第一版每條題只接受一個答案，結果低估咗所有方法。改成接受多個答案之後，排名先合理。

#### 用 MCP 畀所有 AI 共用
RAG 包裝成一個唯讀 MCP server，提供 `rag_search`、`rag_read`、`rag_list` 三個工具，所有 AI 共用同一個文件庫：

- 屋企嘅 agent：喺 VM 本機直接行；
- Claude Code、Codex 等 coding agent：經 SSH 用 stdio；
- ChatGPT 同網頁版、手機版 Claude：經 Cloudflare Tunnel 嘅 Streamable HTTP 入口，用 OAuth 登入（詳見下一節）。

咁樣問功課嗰陣，唔使再逐份 PDF 拖入對話。成份筆記塞入去隨時用幾萬至十幾萬 token；用 `rag_search` 每次只攞最相關嗰幾頁，通常幾千 token 就夠。

#### 畀 ChatGPT 同 Claude 用：Cloudflare Access 做 OAuth
第一版用固定 token 放喺 `x-api-key` header。Claude 支援呢種做法，但 ChatGPT 嘅自訂 connector 只接受 OAuth 或者完全唔驗證，冇地方填 API key。我唔想自己寫一個 OAuth 伺服器，最後用咗 Cloudflare Access 嘅 **Managed OAuth**（測試版）：

```
ChatGPT / Claude（佢哋嘅雲端伺服器）
  → 公開網域（Cloudflare Access：OAuth，只准我個 email，一次性驗證碼登入）
  → Cloudflare Tunnel（NAS 上面嘅 cloudflared）
  → VM 上面嘅 MCP server（驗 Access 簽發嘅 JWT）
```

- **Access 負責成個 OAuth 流程**：佢會提供 discovery metadata，支援 client 自動登記（DCR）同 PKCE S256，之後簽發 token。冇登入嘅請求喺 Cloudflare 已經回 401，根本去唔到屋企。
- **開之前先核對 ChatGPT 嘅要求**：用 curl 讀 metadata，確認有 S256、有 `registration_endpoint`、`issuer` 同 `authorization_servers` 完全一樣，先至改後端。
- **收窄設定**：redirect URI 只准 ChatGPT 同 Claude 嘅 callback，localhost 同 loopback client 都閂咗。
- **後端仍然要自己驗**：Access 會將 `Cf-Access-Jwt-Assertion` 轉送到 origin。我喺 MCP server 檢查簽名、`aud`、`iss`、過期時間同 email 白名單。
- **唔加套件**：VM 用 macOS 內置嘅 Python 3.9，冇 JWT 函式庫。RS256 驗證其實只係 RSA PKCS#1 v1.5：用 `pow(sig, e, n)` 還原，再同預期嘅 padding 加 SHA-256 DigestInfo 比較，大約 30 行。我用 openssl 簽咗 9 個測試 token（正確、錯 aud、錯 iss、過期、其他 email、改過內容、`alg: none`、未知 kid、亂碼），全部判斷正確先上線。
- **一個陷阱**：原本計劃加 WAF 規則，只准 Anthropic 嘅 IP 段。但咁做會擋走 ChatGPT。有 Access 擋住未登入嘅請求，就唔再需要呢條規則。

結果兩邊都用到：喺 ChatGPT 問「first principle 點計」，佢會自己叫 `rag_search`，然後引用我 tutorial 嘅原題作答；Claude 搵分部積分嘅例題，大約 4 秒有結果。

要留意，經呢個入口查到嘅筆記內容會傳去 OpenAI 或者 Anthropic，所以私人文件喺入庫嗰陣已經剔走，唔會入索引。

### 學到嘅嘢
- **先量度，後優化。** 冇評估集嘅話，「感覺好咗」好多時係錯覺。
- **大批改動要排開做。** 每個 agent 都有自己嘅索引，一次過改幾十份文件，就會同時重新 embed 幾次。我試過咁做，塞爆咗 iGPU，令 agent 好似卡住咗。
- **細模型配合好嘅流程，比大模型亂用更有效。** 呢套嘢最貴嘅部件只係一張平時瞓覺嘅遊戲顯示卡。
