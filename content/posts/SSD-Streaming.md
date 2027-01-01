+++
date = '2026-11-23T12:03:30+01:00'
draft = false
title = 'Three Tier LLM stack - a super strong Cortex'
weight = 53
+++
  
  
Back to building. I have had to rebuild my headnode python environment and did some serious OS housekeeping. That is getting rid of all that is not needed and taking space.  
Then, it turns out that I have limited SSD space and the SSD-streaming I intended to start with needs me to upgrade from a tiny 256GB SSD to something larger of about 1T.  
Now I have a system that gives me, by having already invested in maxing out the RAM to 64GB, three options for using tired LLMs. Speculative Decoding for interactive coding,  
a three tier LLM set up creating a "critique" system for text analytics and having a direct access LLM for mapping file and folder structures, which is increasingly important  
 for my project.   
  
Here the DeepSeek summary:  

# Three Models, One Office PC: Building a CPU-Only LLM Stack with Speculative Decoding
# and a Resident MoE

*A project note from a homelab cluster — how a retired Fujitsu Esprimo became a three-model inference node, what the numbers actually looked like, and where the architecture  goes next.*  
  
---
  
## Project summary (for the project page)

| | |
|---|---|
| **Node** | Fujitsu Esprimo D958 — Intel Core i7-8700 (6c/12t), 64 GB DDR4, 256 GB SSD, no GPU |
| **OS** | Debian, `llama.cpp` build `b8681-Debian` |
| **Stage 1–2** | Qwen2.5-Coder-32B-Instruct Q5_K_M (target) + Qwen2.5-Coder-1.5B-Instruct Q5_K_M (draft), speculative decoding, **port 8081** |
| **Stage 3** | Qwen3-Coder-30B-A3B-Instruct Q4_K_M (128 experts, 8 active), fully resident, **port 8082** |
| **Interface** | OpenAI-compatible `/v1/chat/completions` on both ports |
| **Role in cluster** | CPU-only inference node behind a headnode script; replaces a single Ollama endpoint with two specialised engines |
| **Measured** | Dense pair ~106 s per file summarised; MoE synthesis ~40 s per small folder; MoE short-context decode ~25 tok/s |

The headline result: **on a CPU-only machine, the sparse MoE is the fast engine and the dense pair is the slow one** — the opposite of the naive intuition that  
"bigger target = the expensive part". The speculative-decoding pair is a quality engine, not a speed engine, for batch work.  
  
---

## 1. The brief

Three constraints shaped everything:  

1. **No GPU.** The node is a standard office desktop. Every token of compute happens on six CPU cores.
2. **256 GB of SSD.** Enough for a working set, not enough for a stable of 80B+ models.
3. **It has to join an existing cluster.** A headnode runs a larger pipeline and needs a clean, addressable endpoint — not a research notebook.

The initial plan was familiar: run a big model with speculative decoding on a smaller draft. What emerged was a **three-model, three-stage pipeline** where a dense  
draft/verifier pair handles interactive coding and a sparse Mixture-of-Experts (MoE) handles batch analysis and critique. Both stages sit in RAM. SSD streaming — the  
technique that would let a model *exceed* RAM — is a planned next phase, not part of this build.  
  
A term note that matters: this is a **three-stage model pipeline**, not a three-tier memory hierarchy. Every model here is resident in RAM. Streaming is the next phase.  
  
---

## 2. Why this architecture

### 2.1 Speculative decoding: a fast draft, a careful target

Speculative decoding pairs two dense models. A small draft proposes several tokens; the large target verifies them in one forward pass. The speedup comes from reducing  
the *number* of target passes, not from making each pass cheaper.  
  
That last point turned out to be the crux of the build.  
  
### 2.2 Mixture-of-Experts: a big model that thinks small

A standard dense Transformer activates *all* its parameters for every token. An MoE activates only a subset — the "experts" chosen by a router. **Qwen3-Coder-30B-A3B**  
has 30.5B parameters across 128 experts but activates only 8 per token, roughly **3B parameters of active compute**. It reads like a 30B model but computes like a 3B one.  
That asymmetry is what makes it viable on a CPU. It is also why it is a *complement* to the dense pair, not a replacement: the 32B dense model is broader and better at  
long-form synthesis, while the 30B-A3B is dramatically faster per token.  

### 2.3 SSD streaming: the road not taken (yet)

SSD streaming (also called expert offloading) keeps a model's "backbone" — attention, routers, embeddings — in RAM, and pages the routed experts in from disk on demand.  
Done well, it lets a model far larger than RAM run on a workstation.  
  
It is also the phase we deliberately deferred. Three reasons:  
  
- **Capacity is not the current bottleneck.** The 30B-A3B is only ~18.6 GB at Q4_K_M. It fits comfortably in 64 GB.
- **The current `llama.cpp` build has no streaming flags.** The Debian package exposes layer-placement flags (`--cpu-moe`, `--n-cpu-moe`) but not `--moe-stream`.  
   That flag lives in an open pull request (PR #25294) and in community forks.  
- **Streaming is the slow path.** The measured reference points range from ~0.3 tok/s under a constrained 14 GB cache to ~17 tok/s with a generous cache. The technique  
   works, but it's an experiment to run *after* the resident architecture is proven.
  
---

## 3. The machine

```bash
Fujitsu Esprimo D958
├── CPU:  Intel Core i7-8700 (6 cores / 12 threads)
├── RAM:  64 GB DDR4 (61 GiB usable, no swap)
├── SSD:  256 GB NVMe
├── OS:   Debian
└── GPU:  none
```

Memory budget for the three-model build:  
  
| Component | Approx RAM |  
|---|---|  
| Qwen2.5-Coder-32B Q5_K_M | ~22 GB |  
| Qwen2.5-Coder-1.5B Q5_K_M (draft) | ~1.2 GB |  
| Qwen3-Coder-30B-A3B Q4_K_M | ~18.6 GB |  
| KV caches | ~2.5 GB |  
| OS + services | ~5–8 GB |  
| **Total** | **~50–53 GB** |  
  
Everything fits with a few gigabytes of slack. That slack is the reason streaming is optional for now — and the reason a larger same-family model is the natural next step.  
  
---
  
## 4. The build

### 4.1 Stage 1–2: the dense pair (port 8081)

This was already running as a systemd unit when the project started:  

```bash
llama-server \
  -m ~/qwen-coder-gguf/qwen2.5-coder-32b-instruct-q5_k_m-00001-of-00003.gguf \
  -md ~/qwen-coder-gguf/qwen2.5-coder-1.5b-instruct-q5_k_m.gguf \
  -c 8192 -t 6 --draft-max 5 \
  --host 0.0.0.0 --port 8081
```
  
The first attempt to start it manually failed with `couldn't bind HTTP server socket`. The reason was mundane and worth remembering:  
**the server was already running from boot**, via `llama-server.service`. The correct response is to check:  
  
```bash
curl -s http://127.0.0.1:8081/health        # {"status":"ok"}
systemctl status llama-server.service
```
  
— and then leave it alone.  

### 4.2 Stage 3: the MoE (port 8082)

The MoE is started as a second, independent server on a different port. Because it fits in RAM, **no streaming flags are used**:  

```bash
llama-server \
  -m ~/qwen3-moe-gguf/Qwen3-Coder-30B-A3B-Instruct-Q4_K_M.gguf \
  -c 4096 -t 6 -np 1 \
  --host 0.0.0.0 --port 8082
```

`-np 1` sets a single parallel slot, which saves KV-cache memory — appropriate for batch analytics, where requests are serialised anyway.

Two hiccups along the way, both worth recording:  

1. **`--moe-stream` was rejected** as an invalid argument. The Debian build does not include it. The workaround was not to force streaming for a model that fits  
   — the flag was simply dropped.  
2. **Model load failed with "No such file or directory"** because the command used a placeholder filename (`Qwen3-Coder-30B-A3B-Q4_K_M.gguf`) that didn't match the  
   real file (`Qwen3-Coder-30B-A3B-Instruct-Q4_K_M.gguf`). The file was there all along.  
  
Verification:  

```bash
curl -s http://127.0.0.1:8082/health                     # {"status":"ok"}
curl -s http://127.0.0.1:8082/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Reply with exactly: READY"}],
       "max_tokens":8,"temperature":0}'
# → "READY"
```
  
The `/v1/models` payload confirmed the architecture: `n_vocab: 151936` (the Qwen3 tokenizer), `n_params: 30532122624`, `size: 18550716416`.  
  
### 4.3 The proxy pattern — and its limits

`llama-server` supports exactly two models: one draft, one target. A three-model pipeline therefore needs **separate services plus an orchestration layer**.  
In practice, the "proxy" is a Python script that calls the dense pair for per-file work and the MoE for cross-file synthesis — a **text-level** handoff, not a  
token-level cascade.  
  
That distinction matters. A true token-level cascade would require the draft, verifier, and target to share a tokenizer. Qwen2.5 uses a 152,064-token vocabulary;  
Qwen3 uses 151,936. They are not compatible. A text-level handoff sidesteps the problem entirely, at the cost of losing any speculative-decoding benefit on the final stage.  
  
### 4.4 Persistence

The dense pair is a systemd unit. The MoE was launched manually, which is fine for experiments but not for a cluster node. The fix is a second unit:  

```ini
[Unit]
Description=llama.cpp server (Qwen3-Coder-30B-A3B MoE, resident)
After=network.target

[Service]
User=ibo
ExecStart=/usr/bin/llama-server \
  -m /home/ibo/qwen3-moe-gguf/Qwen3-Coder-30B-A3B-Instruct-Q4_K_M.gguf \
  -c 4096 -t 6 -np 1 --host 0.0.0.0 --port 8082
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```
  
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now llama-moe.service
```
  
---

## 5. What surprised us

### 5.1 The MoE is the fast engine

A three-file analytics test produced this timing breakdown:  

| Stage | Time | Per file |  
|---|---|---|  
| Dense pair (1.5B draft → 32B target) | **317.9 s** | ~106 s/file |  
| MoE synthesis (30B-A3B)                       | **39.7 s** |        —        |  
  
The MoE's short-context decode measured **~25 tok/s**, with prefill around **34 tok/s**. The dense pair took five-plus minutes on three files of roughly twenty lines each.  
The arithmetic explains it. Speculative decoding reduces the *number* of target forward passes; it does not reduce the compute inside each pass. The 32B target still  
processes 32 billion parameters per verified token. The MoE processes ~3 billion. That ~10× gap in active compute overwhelms any speedup speculation can offer.  
  
**Lesson:** for batch work — summarising many files, producing a report — the sparse MoE is the right engine. The dense pair's advantage is quality on long-form synthesis,  
and its speed advantage is on *interactive* generation where speculation actually fires.  
  
### 5.2 Prefill is the wall

For any long prompt, the cost is dominated by **prefill** — ingesting the input — not decode. Reference measurements on comparable CPU hardware put cold prefill at ~12–16  
minutes for an 18k-token prompt, while a warm prefix-cache hit returns in a fraction of a second.  
  
The implication for code analytics is concrete: **chunk the input**. The `code_map.py` script caps per-file content at 10,000 characters for the MoE and groups summaries  
into ~12,000-character synthesis calls. Without chunking, a multi-file folder overflows the 4,096-token MoE context and returns a 400.  
  
### 5.3 Tokenizer mismatch

Already noted above, but worth a separate line because it's a hard architectural boundary: **draft and target for token-level speculation must share a tokenizer.**  
A Qwen2.5 draft cannot verify a Qwen3 target. Any future token-level cascade must stay within one family.  
  
### 5.4 The quality caveat

The MoE's first synthesis run produced a structurally correct map:  
  
- Module map grouped by directory ✔  
- Dependencies: `main.py → fetcher.py`, `main.py → utils.py` ✔  
- Entry point identified ✔  
- Hardcoded URL flagged ✔  
  
But its "Notable Risks" section contained **hallucinations**:  
  
- *"No type hints: missing type hints in the fetcher module"* — false. `fetcher.py` had `def fetch(url: str) -> str:`.  
- *"`sha256_file` could consume significant memory for very large files"* — false. It reads in 64 KB chunks; memory is constant.  
  
Roughly half the critique held up. This is exactly the failure mode the project's larger RAG-grounded "Cortex" workflow is designed to catch — flag the critique,  
then ground it against the source before accepting it.  
  
---

## 6. The analytics pipeline (`code_map.py`)

The script reads a folder of `.py` files, summarises each one, writes the summaries to `summaries.md`, and asks the MoE to synthesise a module map with dependencies,  
entry points, and candidate risks.  
  
Key design choices:  
  
- **`SUMMARIZER` switch** — `"moe"` for fast batch summaries, `"dense"` for higher-quality ones. Default `"moe"`.  
- **Per-engine character caps** — 10,000 chars for the MoE (4,096-token context), 24,000 for the dense pair (8,192-token context).  
- **Chunked synthesis** — summary groups stay under ~12,000 characters; multiple groups get a final merge pass.  
- **Timing per stage** — the dense (or chosen summariser) pass and the MoE synthesis pass are timed separately, so the wall is visible.  
- **Empty-folder guard** — exits cleanly rather than sending an empty prompt to the MoE.  
  
Usage:  
  
```bash
python3 code_map.py ~/analytics-test > map.md 2> progress.log
```
  
Outputs:  
  
- `map.md` — the final module map (stdout)  
- `summaries.md` — every per-file summary (for inspection, or for ingestion into a vector database)  
- `progress.log` — per-file progress and stage timings  
  
---  
  
## 7. Handoff to the cluster

The node is reachable over the network — both servers bind `0.0.0.0`.  

| Port | Service | Model | Engine |  
|---|---|---|---|  
| **8081** | Dense + speculative decoding | Qwen2.5-Coder-32B Q5_K_M + 1.5B draft | systemd `llama-server.service` |  
| **8082** | Qwen3 MoE (resident) | Qwen3-Coder-30B-A3B Q4_K_M | systemd `llama-moe.service` |  
| 11434 | Ollama (cluster service) | — | idle, unrelated |  
  
**API surface** (both ports, OpenAI-compatible):  
  
```bash
GET  /health
GET  /v1/models
POST /v1/chat/completions
```
  
**Model IDs:**  
  
- `:8081` → `qwen2.5-coder-32b-instruct-q5_k_m.gguf`  
- `:8082` → `Qwen3-Coder-30B-A3B-Instruct-Q4_K_M.gguf`  
  
**Routing guidance for the headnode script:**  
  
- Use **8082** for batch / non-interactive work: file summarisation, cross-file synthesis, review-style critique. It is fast and serialised (`-np 1`).  
- Use **8081** for interactive or high-quality generation: `temperature=0` for deterministic output.  
- Do not send parallel requests to 8082 — single slot.  
- Treat the MoE's "risks" output as candidate flags to verify, not settled fact.  
  
**Minimal config:**  

```python
FUJITSU_FAST    = "http://fujitsu64gb:8082/v1/chat/completions"
FUJITSU_QUALITY = "http://fujitsu64gb:8081/v1/chat/completions"
```
  
No API key required. Standard chat-completions payload.  
  
---  
  
## 8. Lessons

1. **Check what's already running before debugging.** The "port in use" error was a boot-started service doing its job. `curl /health` and `systemctl status` first,  
   then start a second instance on a new port.  
2. **Placeholder filenames cause real failures.** "No such file or directory" was a mismatched name, not a missing download. `ls -lh` the folder before launching.  
3. **The build matters more than the flag list.** The Debian `llama.cpp` package has layer-placement flags but no streaming flags. Know what your binary supports  
   (`llama-server --help | grep -i moe`).  
4. **Dense compute dominates speculation gains.** Speculative decoding reduces forward-pass count, not per-pass cost. On CPU, a 32B dense target is slow no matter how  
   good the draft is.  
5. **Sparse MoE is the right tool for batch work on CPU.** 3B active parameters at ~25 tok/s beats 32B dense at ~1 tok/s per file — even before the quality question.  
6. **Prefill is the wall.** Chunk inputs. Reuse the prefix cache. The same prompt a second time is near-instant.  
7. **Tokenizer families are a hard boundary.** Qwen2.5 and Qwen3 cannot be combined for token-level speculation. Plan multi-stage pipelines around text-level handoffs,  
   or stay within one family.  
8. **Small MoEs hallucinate critiques.** Structurally correct maps, occasionally wrong risk flags. Verification against the source is not optional.  
  
---  
  
## 9. What's next

The resident three-model architecture is proven and wired into the cluster. The open directions:  
  
**SSD streaming phase.** The experiment that motivated the build. It needs two things not yet in place:  
  
- A `llama.cpp` build with `--moe-stream` (PR #25294) or a fork with `--expert-streaming`.  
- A model that *exceeds* RAM — the 30B-A3B does not.  
  
**A larger same-family target.** Qwen3-Coder-Next (80B-A3B, ~48 GB) is the natural streaming target. It would not fit alongside the dense pair in 64 GB, which makes it the  
first genuinely capacity-driven streaming case. Reference points suggest it is runnable — but the speed will be single-digit tok/s on a pure CPU, suitable for batch  
critique rather than interactive coding.  
  
**The RAG "Cortex" integration.** The larger project the node serves: small LLMs grounded in books and sources via a vector database, with the MoE stage acting as a  
cross-domain verifier. Verified corrections from the MoE feed back into the vector store, so each session's critique becomes the next session's retrieval material.  
The `summaries.md` output of `code_map.py` is the first step toward that loop for code projects.  
  
**Disk headroom.** The 256 GB SSD holds the current working set comfortably. A larger target model will change that calculation — but the upgrade decision can wait until  
the streaming phase proves itself.  
  
---  
  
*Built on a retired office PC, a 256 GB SSD, and the conviction that "it fits in RAM" and "it runs well on a CPU" are two different questions.*  
  
---
  
### Appendix: the commands that worked

```bash
# Check the boot-started dense pair
curl -s http://127.0.0.1:8081/health

 Start the MoE on a second port (resident, no streaming flags)
llama-server \
  -m ~/qwen3-moe-gguf/Qwen3-Coder-30B-A3B-Instruct-Q4_K_M.gguf \
  -c 4096 -t 6 -np 1 --host 0.0.0.0 --port 8082

# Smoke test
curl -s http://127.0.0.1:8082/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Reply with exactly: READY"}],
       "max_tokens":8,"temperature":0}'

# Three-stage analytics run
cd ~/analytics-test
python3 code_map.py ~/analytics-test-big > map_big.md 2> progress_big.log
```

First run of folder_analyser.py over a headnode folder structure using a node in the Beowulf Cluster LAN. It does not use the mpich layer and therefore technically speaking  
not the Beowulf Cluster, but design parts of that. 
  
Later, results could be used in embarrassingly parallel problem solving scripts.  
  
  
Running in Critique mode with the full three tier LLM chain active...  
  
  
  
production  
```bash
Generated 2026-12-28 00:28:10 · Path /home/J4v/Cyberdeck/production  
Tip for presentations: Print this page (Ctrl+P / ⌘+P) to PDF for a clean report. The graph section fits a landscape page. For PowerPoint, insert the companion  
_graph_*.svg file directly — it stays sharp at any size.  
27  
Files analysed  
14  
Dependencies  
18  
Outputs  
4  
Topics  
18  
Entry points  
20  
Leaf files
15
Unresolved
Dependency Graph
```
Each band is a topic (top-level folder). Arrows point from a script to what it depends on — solid = import, dashed = shell/subprocess call. Files are ordered within a  
band by dependency depth (L0 = no incoming imports). Hover a node for details.  
Script Dependency Map — production cyberdeck-terminal 10 files Diamond_ICE 8 files Nexus Node Distributed Cortex 7 files performance_logs 2 files __main__.py dsh_adaptor.py  
text_example_target.py app.py example_target.py orchestrator.py state.py config.py runner.py watcher.py ice_cron_setup.sh ice_dashboard.py ice_nexus_client.py  
ice_script_analytic... latest_security_sum... log_analyzer.py log_chat.py ice_analytics.py config.json  
load_balancer_monit... nexus_lb_V5.py obsidian_deck_nexus... setup_mpiuser_ssh_k... test_lb_connection.py nexus_client_base.py ai_rules.json monitoring.json  
import call | Groups = topics | Arrows: source → what it depends on | Hover a node for details  
  
Topics  
```bash
cyberdeck-terminal
10 files
py
cyberdeck/__main__.py
CLI entry point for the Cyberdeck terminal.
5 imports
py
cyberdeck/dsh_adaptor.py
Bridge to DeepSeek Harness.
9 imports
py
tests/text_example_target.py
Tests for the example Cyberdeck target script.
5 imports · 5 outputs
py
cyberdeck/app.py
The Cyberdeck terminal: four panes, one loop.
16 imports
py
scripts/example_target.py
Example Cyberdeck target: index markdown notes into a JSON catalog.
5 imports
py
cyberdeck/orchestrator.py
Iteration policy for the development Ghost.
8 imports
py
cyberdeck/state.py
Cross-process pane state.
7 imports · 1 outputs
py
cyberdeck/config.py
Configuration for the Cyberdeck terminal.
4 imports
py
cyberdeck/runner.py
Structured execution of tests and target scripts.
8 imports
py
cyberdeck/watcher.py
File snapshots and unified diffs for the CODE + NEW CODE pane.
4 imports
Diamond_ICE
8 files
sh
ice_cron_setup.sh
no dependencies
py
ice_dashboard.py
ICE Dashboard Generator – standalone HTML report with LLM log summary.
6 imports · 1 outputs
py
ice_nexus_client.py
Ollama Nexus Client – AI client for the Nexus Load Balancer
8 imports
py
ice_script_analytics.py
ICE Script Analytics - Measures execution time, node response times, and error rates.
5 imports · 1 calls · 1 outputs
json
latest_security_summary.json
no dependencies
py
log_analyzer.py
6 imports · 1 outputs
py
log_chat.py
Interactive Log Chat – Ask questions about your cluster logs.
7 imports
py
ice_analytics.py
ICE Analytics & Enforcement Script – Split‑Privilege Architecture (Safe UFW Enable)
13 imports
Depends on: Nexus Node Distributed Cortex (1)
Nexus Node Distributed Cortex
7 files
json
performance_logs/config.json
no dependencies
py
load_balancer_monitor_V3.py
Cyberdeck Nexus Monitor – Noir Terminal + Web Dashboard
12 imports
py
nexus_lb_V5.py
UNIVERSAL Nexus Load Balancer v4
19 imports · 1 outputs
py
obsidian_deck_nexus_V3.py
Cyberdeck Obsidian Deck - Port 8006 with Nexus Load Balancer
22 imports · 8 outputs
py
setup_mpiuser_ssh_keys.py
Setup passwordless SSH for mpiuser on all cluster nodes.
7 imports
py
test_lb_connection.py
3 imports
py
nexus_client_base.py
Universal Base Client Class
8 imports
Depended on by: Diamond_ICE (1)
performance_logs
2 files
json
ai_rules.json
no dependencies
json
monitoring.json
no dependencies
Cross-Topic Dependencies
From	To	Edges	Types
Diamond_ICE	Nexus Node Distributed Cortex	1	1 import
Output Files
Script	Output	Exists
Diamond_ICE/ice_dashboard.py	output_file	—
Diamond_ICE/ice_script_analytics.py	/var/log/ice_script_performance.log	—
Diamond_ICE/log_analyzer.py	/tmp/last_log_summary.txt	—
Nexus Node Distributed Cortex/nexus_lb_V5.py	f	—
Nexus Node Distributed Cortex/obsidian_deck_nexus_V3.py	filepath	—
Nexus Node Distributed Cortex/obsidian_deck_nexus_V3.py	txt_filepath	—
Nexus Node Distributed Cortex/obsidian_deck_nexus_V3.py	filepath	—
Nexus Node Distributed Cortex/obsidian_deck_nexus_V3.py	md_filepath	—
Nexus Node Distributed Cortex/obsidian_deck_nexus_V3.py	filepath	—
Nexus Node Distributed Cortex/obsidian_deck_nexus_V3.py	filepath	—
Nexus Node Distributed Cortex/obsidian_deck_nexus_V3.py	json_path	—
Nexus Node Distributed Cortex/obsidian_deck_nexus_V3.py	txt_path	—
cyberdeck-terminal/cyberdeck/state.py	tmp	—
cyberdeck-terminal/tests/text_example_target.py	tmp_path/cluster.md	—
cyberdeck-terminal/tests/text_example_target.py	tmp_path/plain.md	—
cyberdeck-terminal/tests/text_example_target.py	tmp_path/one.md	—
cyberdeck-terminal/tests/text_example_target.py	tmp_path/two.md	—
cyberdeck-terminal/tests/text_example_target.py	tmp_path/one.md	—
Unresolved References

    aiohttp
    requests
    rich
    rich.console
    rich.markdown
    rich.panel
    rich.syntax
    rich.table
    rich.text
    textual
    textual.app
    textual.binding
    textual.containers
    textual.widgets
    yaml

Cyberdeck Folder Analyser · 2026-12-28 00:28:10 · 27 files across 4 topics · generated under /home/J4v/Cyberdeck/production/pooled_storage_analyser
```
  
Asking DeepSeek:  
I am using Speculative Decoding and in one instance ontop of that a variatey of SSD-Streaming, but holding the model in the RAM, having a RAM strong no GPU computer.  
I understand that this is for token validation and allows to use larger models that otherwise would be unresponsive on hardware like mine. Two questions: Giving the  
system a GPU upgrade will change the system how and can that stacking of LLMs be used over a LAN to create a distributed token exchange system between expert LLMs?  
  
A GPU upgrade would fundamentally change the **bottleneck** of your setup, while the LAN-based distributed token exchange you're asking about is not only possible but  
is an active area of systems research with several working implementations. Below is a breakdown of both questions.  
  
  
---

### 🔄 How a GPU Upgrade Would Change Your System

Right now, your system is constrained by the **memory hierarchy below the GPU**: the model lives in RAM or on SSD, and every token requires moving weights across the PCIe  
bus (or from disk) into the compute units. A GPU changes the physics of that equation in several concrete ways.  

**1. Speculative decoding gets dramatically cheaper.**  
The draft model is the part that *must* run with very low latency, because it generates candidate tokens one by one before the verifier checks them in a batch. On a  
RAM-strong/no-GPU machine, the draft model competes for the same memory bandwidth as the verifier. With a GPU, you can **pin the draft model in VRAM** (or run it on the  
GPU entirely), so drafting becomes nearly free relative to the verification step. The literature describes this explicitly as the “heterogeneous speculative decoding”  
regime: a fast draft model on the GPU, with the large verifier on the CPU or streamed from storage. Your current setup is essentially the inverse—both draft and verifier  
are stuck behind the same memory wall.  
  
**2. The verifier’s verification step becomes batch-capable on the GPU.**  
Speculative decoding wins because the verifier validates *K* draft tokens in a single forward pass. On a CPU/RAM-only system, that forward pass is still bound by moving  
the verifier’s weights. A GPU can hold at least the **hot experts** (in an MoE model) or a substantial fraction of the verifier, so the verification batch amortizes the  
remaining PCIe traffic much more effectively. Measurements on SSD-streaming rigs show that multi-token speculation can turn a disk-bound 2.2 tok/s into 4–6 tok/s, a  
relative win that is *larger* than on RAM-resident machines. A GPU accelerates that dynamic further.  
  
**3. SSD-streaming becomes a slope, not a wall.**  
The SSD-streaming literature is careful to say that an SSD does **not** replace a GPU, but it “makes the binary wall of VRAM a slope”. With a GPU, your effective memory  
becomes **VRAM + RAM + SSD**, with the GPU handling the latency-critical prefix of the hierarchy. You would stop paying the PCIe round-trip for every single token and  
instead pay it only for the weights that don't fit in VRAM—and speculative decoding lets you amortize those transfers over several accepted tokens.  
  
**4. You may cross the threshold where a larger model fits entirely in VRAM.**  
Even a modest GPU (16–24 GB VRAM) changes the calculus for models that are “just barely too large” for your RAM-only tier. If the verifier fits in VRAM, the entire  
speculative-decoding loop runs at GPU speed, and the SSD/RAM tier becomes irrelevant for that model. The practical result is not just faster tokens—it is  
**access to a different class of model** with the same speculative machinery.  
  
In short: a GPU upgrade would move your system from a **memory-bandwidth-bound** regime into a **compute/VRAM-bound** regime, where speculative decoding's  
batch-verification advantage can finally be exploited without the draft model paying the same memory penalty as the verifier.  
  
---
  
### 🌐 Distributed Token Exchange Between Expert LLMs Over a LAN

Yes—this is not speculative in the “hypothetical” sense. It is **expert parallelism (EP)** for Mixture-of-Experts models, combined with speculative decoding to hide  
the network latency. Several systems already do exactly what you are describing, and the pattern is well understood.  
  
**The core idea: only hidden vectors cross the LAN, not full weights.**  
In an MoE model, a router selects a small subset of experts for each token. If those experts live on different machines, the **token’s hidden state** is sent to the  
machine hosting the chosen expert, the expert computes its output, and the result is returned. Brahma, a system for MoE inference on a mesh of commodity CPUs, describes  
this precisely: “the node that receives a prompt keeps the text, attention and dense layers; **only hidden vectors for routed experts cross the network**”.  
This is fundamentally different from pipeline parallelism, where every stage sees the hidden state of every token. EP is *sparse* communication: only the selected experts’  
hosts are contacted.  
  
**Speculative decoding is the latency-hiding layer.**  
Raw expert-parallel inference over a LAN is slow because every token incurs one or more network round-trips to the expert hosts. Speculative decoding changes the regime:  
a **local draft model** generates *K* candidate tokens with **zero network traffic**, and then the **remote verifier** (or remote expert hosts) validates all *K* tokens in  
a **single batch**. The network latency is amortized over *K* tokens instead of being paid per token. Tightwad, a speculative-decoding proxy for pooled GPUs, demonstrates  
this concretely: a 70B model split across four GPUs over **WiFi** goes from 2.2 tok/s (autoregressive, one RPC round-trip per token) to **4.1 tok/s** with speculation,  
because 32–33 tokens are verified per batch round-trip. The same principle applies over a wired LAN: the draft model can run on your local RAM-strong machine, while the  
expert hosts on the LAN verify batches.  
  
**Existing systems that implement this pattern:**

| System | What it does | Relevant detail |  
|---|---|---|  
| **Brahma** | MoE inference as message passing on a mesh of commodity CPUs | Only hidden vectors for routed experts cross the network; experts placed by network zone |  
| **Tightwad** | Speculative-decoding proxy for pooled GPUs over RPC | Draft locally, verify *K* tokens in one network round-trip; explicitly designed for models that don’t  
 fit on one machine |  
| **ClosedMesh / senda-llm** | Peer-to-peer inference runtime for MoE models | Expert sharding across nodes with **zero cross-node inference traffic** for the dense parts;  
models can collaborate during inference |  
| **Lumabri** | MoE on a P2P swarm | Spreads experts across cheaper GPUs/CPUs, keeps dense parts + router on the local machine, all inside a LAN |  
| **llama.cpp RPC + MTP** | Distributed speculative decoding via RPC backend | Draft model can run on a networked GPU; target verifies in a batch; network overhead is  
<1% of total latency for targets slower than ~50 t/s |  
  
**The constraints you must respect:**

1. **Same model family for draft and target.** This is the single most important lesson from the speculative-decoding deployments. Cross-family drafting collapses the  
acceptance rate to ~3% or lower; same-family drafting (e.g., Llama 3.1 8B drafting for Llama 3.3 70B) can achieve 100% acceptance and deliver the full speedup. Your LAN  
“expert LLMs” must therefore either be **experts within the same MoE model** (which is exactly the EP case) or, if you are stacking separate models, the draft/target pair  
must share architecture and tokenizer.  
  
2. **Network latency is amortized, not eliminated.** Speculation turns per-token round-trips into per-batch round-trips, but the batch still has to travel. Over WiFi,  
even 32-token batches only yield ~4–5 tok/s for a 70B model across four GPUs. A wired LAN improves this, but it is not free. The draft model should run **locally** on  
your RAM-strong machine so that the latency-critical token generation never touches the network.  
  
3. **Expert-load imbalance can become the bottleneck.** In expert parallelism, if one machine hosts experts that are disproportionately popular, it becomes the straggler  
for every token that routes to it. Brahma handles this with hedged expert calls and replicas; a homegrown LAN system would need similar mitigation (replicating hot experts,  
or routing around slow hosts).  
  
4. **Tokenizer compatibility is mandatory.** The draft and verifier must share the same vocabulary; otherwise the candidate tokens cannot be validated without re-tokenization,  
 which destroys the batching advantage.  
  
---
  
### 🧭 Practical Path Forward

If you want to explore this, the lowest-friction experiment is **tightwad** in “Combined Mode”: run the draft model locally on your RAM-strong machine, and point the proxy  
at a verifier running on a LAN machine (or a pool of LAN machines). This gives you exactly the architecture you described—local drafting, distributed batch  
verification—without writing a new inference engine. If your interest is specifically **MoE expert exchange**, Brahma and Lumabri are the closest reference designs:  
they show that only hidden vectors need to cross the LAN, and that speculative decoding can hide the round-trip latency behind a local draft.  
  
The GPU upgrade and the LAN distribution are complementary rather than competing: the GPU accelerates the **local** speculative loop (especially the draft model),  
while the LAN extends the **verifier’s** effective memory capacity across machines. Together they let a RAM-strong/no-GPU machine act as a latency-critical front-end  
for a distributed expert back-end.  
  
That sounds like a possible additional layer to my ontop of a Beowulf Cluster build AI Knowledge System that uses a custom python loadbalancer to distribute batch processes  
over the Cluster Nodes. It uses the SSH connection layer as the only part of the Beowulf cluster, because their are no embarrassing parallel tasks yet. However, for RAGing  
into json files as a database using custom python scripts that is effective. This way I have a form of a self learning system, RAGing the reasoning chats frequently into the  
added vector databases.  
My three tier LLM set up is impressively strong in results for data analytics, like what python scripts do on a project folder.   
I could, given using same architecture models layed out over my nodes, create an even stronger system for reasoning tasks, by having a super strong validation layer,  
taken the three tier LLM on one machine as an impressively strong layer.  
Am i right?  
  
 Largely yes—but with three corrections that matter for whether it actually delivers.  
  
**Where you're right**

- **Same-architecture across nodes is the correct precondition.** Speculative decoding only pays off when draft and verifier share tokenizer and vocabulary;  
same-family, different-size models (e.g., a 1.5B drafting for a 14B or 32B) is the sweet spot. You've already identified the single constraint that kills most naive  
cross-model stacking.  
- **A strong verifier tier is exactly the right thing to strengthen.** The gain in speculative decoding comes from the verifier validating *K* tokens in one forward  
pass. Making that verifier stronger (and letting it batch) is the highest-leverage upgrade, more than making the draft faster.  
- **You're correctly separating workloads.** RAG ingestion into JSON/vector stores is embarrassingly parallel and fits your SSH load balancer. Token-level exchange  
is *not*—it's a synchronous, latency-bound RPC pattern. You already sense this; that's the right instinct.  
  
**Correction 1: SSH is the wrong transport for token exchange**

SSH-per-batch is fine for “run this script on node 7,” but for speculative decoding you need a **persistent multiplexed connection** carrying small hidden-state/token  
payloads with sub-millisecond overhead. SSH connection setup, channel multiplexing, and encryption handshake overhead will dominate a *K*=8 batch round-trip. Keep SSH  
for orchestration, provisioning, and batch dispatch; move token exchange to a persistent RPC layer (gRPC, ZeroMQ, a raw TCP socket protocol, or llama.cpp's RPC backend).  
This is the single biggest engineering change your plan requires.  
  

**Correction 2: the cluster's gain is throughput, not single-stream latency**

If your “super strong validation layer” is the three-tier stack on *one* machine, that machine caps verification throughput. Over a LAN, a single reasoning stream pays  
a round-trip per batch; long chain-of-thought outputs multiply those round-trips. The realistic win is **many concurrent requests**, each drafted locally on its node  
and verified in batches by a *replicated* strong-verifier pool behind your load balancer. That's the tightwad pattern: draft local, verify remote, batch *K* tokens  
per round-trip. Replicate the strong tier across nodes rather than treating it as one oracle.  
  
**Correction 3: don't expect dense-model sharding over a LAN**

“Laying same-architecture models over my nodes” realistically means **replica serving** (each node holds a full model instance of the appropriate tier) plus  
**cross-node speculative decoding**—not tensor/pipeline parallelism of one dense model across SSH nodes. Dense sharding needs NVLink/InfiniBand-class interconnect;  
over a LAN it will be slower than running the model on one node. Expert parallelism (only hidden vectors cross the wire) is the exception, and only if your model is MoE.  
  
**Two smaller notes**

- **RAG is memory, not learning.** Accumulating reasoning traces into vector stores is retrieval augmentation—it doesn't change weights, so “self-learning” is an  
overclaim. If you want actual learning, that's LoRA/fine-tuning on accumulated traces, which *is* embarrassingly parallel per-node and would fit your SSH batch model well.  
- **JSON as a vector DB has a ceiling.** Fine to ~10⁴–10⁵ vectors; beyond that you're doing linear scans and paying JSON parse cost on load. Persist an ANN index (hnswlib,  
FAISS, Qdrant) and keep JSON only for document metadata.  
  
**What your upgraded architecture looks like**

1. Each node runs the small/medium tier locally as draft.  
2. Strong verifier tier is replicated on N nodes behind the load balancer.  
3. Persistent RPC between draft and verifier; *K* = 8–16 tokens per batch.  
4. SSH remains for batch RAG ingestion, index builds, and orchestration.  
5. Metrics to watch: acceptance rate per tier pair, tokens-per-batch, round-trip latency, verifier batch throughput, and straggler skew across nodes.  
  
Bottom line: your direction is right, and the same-architecture constraint you flagged is the correct one. The two shifts that turn it from “sounds right” into  
“works” are **persistent RPC instead of SSH for token exchange** and **a replicated verifier pool instead of one strong machine**—because on a LAN, the cluster buys  
you concurrent throughput, not per-token latency.  
  
"replicated strong-verifier pool behind your load balancer." RAG is memory, not learning. RAGing means factually adding data points to a LLM. That changes the vector  
matrix that LLM builds to give answers. What do you mean by learning than being different? The point is that it does not make sense to RAG your emails, but it does make  
sense to run an LLM over your Emails and RAG conclusions from the chat about your emails into a model. The difference of using a on Sokrates and Chaos Theory ragged LLM  
to talk about your emails and a system that is only RAGed about your Emails is tremendous.   
In this context, if I added a strong-verifier pool behind my load balancer, I would create a poole brain over a Cortex like system? So, next to batch processing of large  
data sets, like a wiki dump, the load balancer is supposed to start the Cortex, which is the three tier LLM stack, for text analytics done before RAGing while other  
nodes are still load free in times of heavy system use. I now wonder if that Cortex could be stronger by using a pool even so the node is the hardware strongest already?  
   
 You're right on the substance of the RAG point, and I was imprecise. Let me fix that first, because it changes the answer to your Cortex question.  
  
**RAG, memory, learning — the real axis**

"RAG is memory, not learning" was the wrong framing. The only hard distinction is that RAG never touches weights and fine-tuning does. Everything you care about sits  
*inside* RAG, and there the distinction that matters is **raw corpus vs. distilled conclusions**. RAG-ing your emails gives you retrieval over noise; running an LLM over  
the emails first and RAG-ing the *conclusions* gives you retrieval over signal — a curated, compressed, semantically dense store. A Socrates/Chaos-Theory-rag'ed model  
answering about your emails is a genuinely different system from a raw-email-RAG model, and you're correct that the gap is large. That's a distillation pipeline, and it's  
a real architectural choice, not a semantic quibble.  
  
One warning that follows directly: a distillation loop **compounds error**. If the LLM writes a wrong conclusion into the store, future answers retrieve it as fact. You  
need provenance and confidence metadata on every distilled entry (source email IDs, model+version, timestamp, a confidence or "verified/unverified" flag), and a periodic  
re-verification pass over the distilled store, not just the raw one. Without that, the "self-learning" loop degrades over time rather than improving.  
  
**Now the actual question: does a pool strengthen a Cortex that's already on the strongest node?**

Split it by what "stronger" means, because the answers diverge.  
  
*Single-chain latency: no.* If the three-tier stack already fits on the strongest node, that node has the lowest possible latency for one reasoning chain. Splitting  
verification across LAN nodes adds round-trips; dense sharding over a LAN is slower than one node. The pool cannot lower that ceiling.  
  
*Single-chain answer quality: yes, conditionally.* A pool lets you do **redundant/ensemble verification** — the same candidate batch validated on several nodes with  
different seeds or different tier mixes, then majority-vote or confidence-weighted merge. That raises answer quality per chain at the cost of some latency. It's the  
"super strong validation layer" you described, and it's the one mechanism where a pool improves a single response rather than just throughput.  
  
*Throughput: yes, strongly.* One strong node serializes requests. N nodes give ~N× concurrent verifications. Your email-analytics workload is many independent jobs — that's  
exactly the embarrassingly-parallel shape your SSH load balancer already handles. For this, the "strongest node" fact is irrelevant; you need aggregate capacity, and the  
pool is how you get it.  
  
*Capacity: yes, in one specific case.* If the model is MoE, expert parallelism lets the pool hold more experts than one node can — the pooled brain genuinely extends the  
cortex's *weight memory*, which is the strongest version of your analogy. If the model is dense, the pool holds **replicas**, not a bigger model.  
  
*Resilience: yes.* A pool with a load balancer survives a node dropping; the single strong node doesn't.  
  
**So: heterogeneous pool, tiered by the load balancer**

Given one node is hardware-strongest, the right shape is not "N identical verifiers." It's a **tiered pool**:  
  
- Strongest node = top verification tier, reserved for the hardest chains and for the ensemble vote's final arbiter.  
- Weaker nodes = medium verifier tier and overflow, handling the bulk of email-analytics jobs and draft-side work.  
- Load balancer schedules elastically: batch jobs (wiki dump extraction) get priority on idle nodes; the Cortex pool grabs freed capacity; when load spikes, the top tier  
is protected and lower tiers absorb overflow.  
  
That's a "pooled brain over a Cortex" in a precise sense: the Cortex is the reasoning stack on the strong node, the pool is the elastic capacity + redundancy layer  
around it, and the load balancer is the scheduler/thalamus deciding which job gets which tier. The single strong node stays the latency floor; the pool is what makes the  
 *service* stronger under real load.  
  
**Direct answer to your last line:** yes, the Cortex is stronger as a *system* with a pool — throughput, answer quality via ensemble verification, MoE capacity,  
resilience — but not stronger as a *single-chain latency* device. Keep the strongest node as the low-latency front and top-tier arbiter; use the pool for concurrency,  
voting, and capacity. And treat "pooled verifier" and "parallel batch extraction" as two different schedulable workloads, because the first is synchronous latency-bound  
RPC and the second is embarrassingly parallel — your load balancer needs to know which is which.  
  
192.168.178.30 node1 raspi5______ #smartcam headnode. HQ cam. waveshare display. GPRS module. HAILO-8 kit. DietPi OS. 8GB RAM  
192.168.178.31 node3 soundrasp  
192.168.178.33 node4 920_________ #Lenovo ThinkCentre M920q | Mini-PC - Intel Core i7 8700T @ 2,4 GHz - 32 GB DDR4 - 250 GB M.2 SSD  
192.168.178.26 node5 X260________ #ThinkPad X260 Notebook Laptop Intel i7-6500U 16GB  
192.168.178.29 node6 fujitsu64gb__ #Fujitsu Esprimo D958 - Intel Core i7-8700, 64GB DDR4, 256GB SSD  
192.168.178.39 node7 16gbraspi___ #smartcam node. NoIr cam. Linux 16gbraspi Raspi Lite OS 64.  
  
Thats the nodes. The soundrasp is off being important, by holding music, but not for LLMs.  
  
I use the node 4 920 most being bound to a desk right now. The X260 will be as soon as the system found a new, single chassis and turns portable inbetween desks.   
The two strong Raspis being one SmartCam are a travel compagnion supposed to hold precreated data for trips such as tourguides or architectual literatur to be printed  
depending on position, like a travel guide would do. They are listed for the laodbalancer and have MPICH installed, also.  
  
Give me a set up based on that Cluster, please.  
  
Below is a setup built around the six nodes as they actually are. The core shape: **node6 is the Cortex, node4 is the second-tier pool/overflow, node5 is the portable tier,  
and the two Pi smartcams are edge RAG/vision clients.** node3 stays out of the LLM path.  

---

## 1. Node role map

| Node | Hardware | Desk role | Travel role |  
|---|---|---|---|  
| **node1** `.30` | RPi5 8GB, Hailo-8, display, GPRS | **Headnode**: load balancer, UI, Hailo-8 vision, edge RAG cache, MPICH batch dispatch | Smartcam + Hailo  
vision/OCR, offline RAG store, GPRS delta-sync |  
| **node3** `.31` | soundrasp | Out of LLM scope | Out |  
| **node4** `.33` | M920q, i7-8700T, 32GB | **Tier-2 pool**: 7B–14B verifier, backup Cortex, ensemble second opinion, batch worker | Stays home |  
| **node5** `.26` | X260, i7-6500U, 16GB | (docked) draft + 7B worker, joins pool | **Portable tier**: 1.5B draft + 7B verifier, field RAG |  
| **node6** `.29` | Fujitsu, i7-8700, 64GB | **Cortex**: 14B–32B strong verifier (72B batch only), vector store, distillation | Stays home |  
| **node7** `.39` | RPi 16GB, NoIr cam | (on LAN) edge RAG, batch worker | Travel smartcam, preloaded tourguide/architecture store |  
  
Two hardware facts drive the layout: **there is no GPU anywhere**, so all LLM inference is CPU-bound and llama.cpp is the engine; and the  
**Hailo-8 on node1 is a vision NPU, not an LLM accelerator** — use it for camera detection, not chat.  
  
---

## 2. Model family and tiering

Use **one family with a full size ladder** so draft/verifier tokenizers match — **Qwen2.5** is the cleanest fit (0.5B / 1.5B / 3B / 7B / 14B / 32B / 72B). Same family  
is the hard precondition for speculative decoding to pay off.  
  
| Tier | Node | Model (Q4_K_M unless noted) | Approx RAM | Notes |  
|---|---|---|---|---|  
| Draft | node6 local | Qwen2.5-1.5B or 3B | 1–2 GB | Same node as verifier → no LAN round-trip |  
| Cortex | node6 | Qwen2.5-14B (workhorse), 32B Q6 for hard chains | 9–26 GB | 32B fits in 64GB comfortably |  
| Batch-only | node6 | Qwen2.5-72B Q4 | ~40 GB | Overnight/batch, not interactive |  
| Tier-2 | node4 | Qwen2.5-7B / 14B | 5–10 GB | Pool + ensemble second opinion |  
| Portable | node5 | 1.5B draft + 7B verifier | 6–8 GB | Self-contained when travelling |  
| Edge | node1, node7 | retrieval + Qwen2.5-0.5B or no generation | 1–2 GB | Prefer retrieve-and-forward to Cortex when on LAN |  
  
Expect roughly: 7B ~8–15 tok/s, 14B ~3–6 tok/s, 32B ~1.5–3 tok/s on CPU, with speculative decoding lifting the 14B/32B noticeably. Set expectations accordingly — 14B  
is the interactive sweet spot; 32B for hard reasoning; 72B only batch.  

---
 
## 3. Speculative decoding configuration

Primary spec loop is **intra-node** (draft and verifier on node6) — fastest, zero LAN cost:  
  
```bash
# node6 — Cortex
llama-server -m qwen2.5-14b-instruct-q4_k_m.gguf \
  -md qwen2.5-1.5b-instruct-q4_k_m.gguf \
  --draft-max 8 --draft-min 4 \
  --host 0.0.0.0 --port 8080 -c 8192
```
  
(Flag names vary slightly by llama.cpp build — check `--help` for `-md` / `--draft-max`.)  
  
```bash
# node4 — Tier-2 pool
llama-server -m qwen2.5-7b-instruct-q4_k_m.gguf \
  -md qwen2.5-1.5b-instruct-q4_k_m.gguf \
  --draft-max 8 --host 0.0.0.0 --port 8080 -c 8192

# node5 — portable (same pattern, 7B verifier + 1.5B draft)
```
  
**Cross-LAN token exchange is not the primary path** — over 1GbE it buys throughput, not latency, and dense sharding over LAN is slower than one node. Use the  
LAN pool for **parallel requests and ensemble verification**, not for splitting one chain.  

---

## 4. Load balancer job classes (Python, on node1)

Your existing SSH dispatcher becomes a scheduler with four classes:  
  
1. **Interactive Cortex** (sync, latency-bound) → node6:8080; overflow to node4:8080; node5:8080 when docked. Priority highest, preempts batch.  
2. **Ensemble verify** (sync) → same prompt to node4 and node6; node6 arbitrates by confidence/vote. Use only for hard reasoning chains — it costs ~2×
   latency for a quality bump.  
3. **RAG ingest / distillation** (batch, embarrassingly parallel) → SSH/MPICH fan-out to node4, node6, node1 (node7 if on LAN). MPICH is fine here; this is where  
   your MPI investment pays.  
4. **Vision** (node1-local) → Hailo-8 for camera detection; OCR via Tesseract/Paddle on Pi5 CPU → text → RAG.  
  
Health checks over SSH; mark node5/node7 offline/online dynamically so the pool shrinks when the travel kit leaves.  

---

## 5. Distillation + RAG pipeline (the "Socrates over emails" loop)

- Raw emails/archive live on **node6** (64GB RAM, 256GB SSD).  
- Extraction jobs fan out via SSH/MPICH → node6 writes **conclusions** with mandatory metadata: `{source_ids, model, model_version, timestamp, confidence, verified: bool}`.  
- Embeddings → **Qdrant on node6** as central store; periodic re-verification pass with the node4+node6 ensemble so distilled errors don't compound.  
- Export compact **JSON/FAISS snapshots** to node1 and node7 for travel (tourguides, architecture literature, pre-distilled email conclusions).  
- On LAN, edge nodes retrieve-and-forward to Cortex; when travelling, they retrieve-and-generate locally at 7B quality — which is why pre-distillation matters: the field  
system answers from high-signal conclusions rather than reasoning cold.  
  
---

## 6. Travel mode (node5 + node1 + node7)

Self-contained mini-cluster: node5 runs draft+7B; node1/node7 serve as smartcam, Hailo OCR (photograph a page → OCR → RAG), and preloaded tourguide/architecture stores.  
No Cortex. On reconnect, sync distilled RAG deltas back to node6 over a **WireGuard/Tailscale overlay** (handles dynamic home IP and GPRS NAT cleanly — simpler than raw  
SSH through the Fritz!Box).  

---

## 7. Transport split (final)

- **SSH**: provisioning, batch dispatch, health checks, orchestration — your existing layer stays.  
- **MPICH**: batch coordination (wiki dump, email extraction) — correct tool for that job.  
- **HTTP/llama-server API**: interactive Cortex and pool calls — persistent, no per-batch SSH handshake.  
- **No token-level RPC over GPRS/WiFi** — wired LAN only, and even then only for pool/ensemble, not single-chain splitting.  
  
Bottom line: node6 remains the Cortex with the lowest single-chain latency (local draft+verifier); node4 makes the *service* stronger as overflow, ensemble voter,  
and batch worker; node5 and the Pi smartcams form a pre-distilled edge tier that degrades gracefully when the Cortex is unreachable. Your load balancer is the piece  
that has to know which job class is synchronous and which is embarrassingly parallel — that distinction is the whole scheduling design.  
  
Create my a cyberpunk noir style shortstory about this system in action, being in Paris for a vacation/business trip having it in a pilot suitcase like encloser with  
a shoulder belt carry, with the laptop and smart cam connected by ethernetwire, please.  
  
---
### Use Case in Cyberpunk style  
 # Provenance  
  
Rain on the Rue de Turenne came down like static on an old tube. I had the pilot case open on the café table, lid propped, the X260's screen throwing a pale wash over  
the butter knife and the two ethernet cables snaking out of the case like a pair of leashes. One went to the Pi with the Hailo chip, sitting on the windowsill behind  
the glass, its HQ cam pointed at the street. The other went to the NoIr cam on the chair beside me, lens up, doing nothing yet, waiting to be told what was true.  
  
The case was the whole brain. No backhaul, no Cortex at home on the 64-gig box, just the laptop's 7B verifier and the 1.5B draft riding shotgun in the same RAM,  
speculative decoding chewing through candidate tokens while the Pi fed me OCR off the Hailo. Offline was the point. When a client pays cash to keep a question off  
the wire, you leave the wire in the wall.  
  
Her name was Margaux. She sat across from me with a leather folio and a face that had learned to stop giving things away around the second bankruptcy. She slid the  
folio over. Six pages, architectural drawings, the kind of thin line work they used to do before everything got rendered. Provenance, she said. A building on the Quai  
de Valmy, gutted in '71, rebuilt in '73. She wanted to know if the drawings were the original architect's or a very good forgery.  
  
I didn't ask why. You don't, in my line. You ask what it's worth, and I'd already been paid enough that the answer was: whatever she said it was.  
  
I laid the pages one at a time on the lid of the case. The NoIr cam went click, click, click. The Hailo chewed the images into text, the Pi pushed the text over the  
cable to the laptop, and the laptop reached into its gut — a compact vector store, distilled from three years of pre-crunched architecture literature, every conclusion  
tagged with its source, its model, its timestamp, a confidence float, and a little bool that said *verified: yes* or *verified: no*. My own paranoid little ledger.  
Learned the hard way that a system which forgets where it heard something is a system that lies with a straight face.  
  
  
The draft model started spitting candidate answers: *Quai de Valmy, 1971 fire, notable damage to the second-floor atelier, architect associated with the École de...*  
The 7B verifier batched them, checked them, killed four, kept one.  
  
The screen said: **atlas_of_haussmann_1873–1979, entry 4412. Quai de Valmy rebuild. Architect: Henri Delacroix. Verified: yes. Confidence: 0.87.**  
  
Margaux leaned in. "So they're real."  
  
I held up a finger. The thing about an ensemble is it doesn't just answer — it *disagrees with itself*, if you let it. I pulled the 7B off the local store and asked the  
second tier on the 32-gig mini-PC back home to weigh in. No wire, so I couldn't. Instead I did the next best thing: I pointed the smartcam at the drawings again, but  
this time at the *paper*, not the ink. The Hailo read the fiber, the watermark, the edge of the sheet.  
  
**Paper stock: cotton-rag, machine-cut, post-1968 manufacture. Sheet dimensions: 29.7 × 42 cm (A3). Fold pattern: machine.**
  
A building gutted in '71, rebuilt in '73 — the drawings would have been on whatever the architect had in the drawer. Cotton-rag A3, machine-cut, in 1968 or later, was  
plausible. But Delacroix was a man who died in 1959, and his office had used a French paper mill that went under in '61. His originals, if they existed, would be on laid  
paper with a chain-line watermark you could read with a fingernail.  
  
I looked up at Margaux. "The drawings are real paper," I said. "They're just not his."  
  
She didn't flinch. She'd known, or suspected, or hoped. The forgery was good enough to fool a man with a folio and a bad conscience. It was not good enough to fool a 7B  
verifier with a vector store that had a booleans column.  
  
The system had done something I built it to do on a rainy Tuesday in a café on the Rue de Turenne, and the whole thing ran on a battery pack in a pilot case with a  
shoulder strap, humming like a hive that had decided to keep its mouth shut.  
  
Margaux closed the folio. "How much to forget the paper test?"  
  
I looked at the smartcam on the windowsill, at the rain sliding down the glass behind it, at the little green light on the NoIr cam that said the local store had  
already logged the session with provenance, confidence, and a *verified* flag I hadn't set to *yes*.  
  
"More than you paid," I said, and then, because it was Paris and it was raining and she had a face that had learned to stop giving things away, "but I'll take it  
in cash and I won't touch the wire."  
  
She smiled at that. The first one all evening. It was the kind of smile that meant the next job would be worse.  
  
On the chair, the NoIr cam clicked once — not because I'd asked it to, but because the scheduler had decided to run the distillation pass early, and it had seen  
something on the street it wanted to remember.  
  
I didn't look. Some things the suitcase brain can keep for itself.  
    
  




