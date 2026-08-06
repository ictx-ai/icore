# icore

## Product Plan (v3)

**A reliable command-template product with an LLM assisting intent recognition — not a general AI shell platform.**

| | |
|--|--|
| Scope | macOS and Linux developer machines |
| Interface | Single `icore` binary |
| v1 job | Configure one tested local model profile; map common Unix intents to platform-aware commands for review |
| Providers | One local path per OS; one OpenAI-compatible remote |
| Safety | Never executes generated commands; v1 is read-only / non-destructive only |

> **Invariant**  
> Generated plans and rendered commands are never submitted to an execution API by icore.

---

# 1. Product problem

Developers and DevOps engineers often know what they want from Unix tools but forget exact flags, pipeline shapes, and macOS vs Linux differences. Existing chat assistants can invent freeform shell that is wrong, unquoted, or platform-naive. Local model setup is also painful enough that many people never try offline assistance.

**icore** addresses both:

1. **Setup** — detect the machine, reuse or install one tested runtime path, pin a recommended model profile, health-check, and leave a clean uninstall story.  
2. **Advice** — map a **constrained** set of common intents to **typed templates**, fill parameters (with optional LLM help), validate statically, and print a platform-specific command for the user to review and run.

Command generation alone is commoditized. icore only matters if setup is reliable and the printed commands are consistently better (or faster) than opening chat for those constrained tasks.

---

# 2. Target user

**Primary (v1 only):**

> Developers and DevOps engineers who understand Unix commands when shown, but frequently forget exact flags, pipelines, and platform differences.

| In scope for messaging | Out of scope for v1 |
|------------------------|---------------------|
| Daily CLI users who will review before run | New Unix users needing pedagogy |
| Want speed + platform correctness | Security engineers building formal process |
| May prefer local/offline | Enterprise multi-tenant platform buyers |

Those audiences can come later. Do not design v1 around them.

---

# 3. Product statement

**icore is a local-first CLI that configures one tested model profile for the user’s machine and converts a constrained set of common Unix tasks into platform-aware commands for review. It supports read-only and non-destructive workflows first and never executes generated commands.**

---

# 4. v1 experience

## 4.1 Command surface

```text
icore setup
icore doctor
icore status
icore reset
icore uninstall
icore "<natural-language request>"
```

| Command | Purpose |
|---------|---------|
| `setup` | Detect hardware/runtimes; recommend profile; install only after approval; health-check; save rollback record |
| `doctor` | Diagnose runtime, model, config, and generation path; suggest fixes |
| `status` | Show active provider, runtime, model, platform, health summary |
| `reset` | Restore last-known-good or re-apply recommended profile without full wipe |
| `uninstall` | Remove icore-owned files/models/services; state what is *not* removed |
| default | Natural language → printed command (or ambiguity / unsupported message) |

**Deferred (hide under setup / later releases):**

- `search`, `explain`  
- `model install|remove`, `provider add`, `service start|stop` as user-facing verbs  
- Project `.icore.yaml`  
- Per-vendor provider types beyond OpenAI-compatible config  

`setup` owns model, runtime, provider, and service complexity.

## 4.2 Example (happy path)

```text
$ icore find Go files containing context.Background

Provider: local  runtime: ollama  model: qwen2.5-coder:7b-q4
Platform: darwin-arm64
Template: content_search

Proposed command:
rg -n -F -g '*.go' -- 'context.Background' .

Assumptions:
- Search starts in the current directory

Risk: low
Warning: AI-generated; may be wrong. Review before running. icore did not execute this command.
```

## 4.3 Ambiguity path

icore must **not** always emit a command. When intent is not confident:

```text
I found two possible meanings:
1. Files whose names end in "d"
2. Files with the extension ".d"
No command was generated. Rephrase or choose one (e.g. "names ending in d" / "extension .d").
```

Noninteractive v1: print labeled alternatives **or** fail with a precise ambiguity message. Prefer no silent interpretation.

---

# 5. Supported intents (v1)

Support **useful, mostly read-only** work only. Map each intent to a **known template**, not freeform tool choice.

### In v1 (illustrative templates)

| Intent area | Tools / outcomes | Notes |
|-------------|------------------|--------|
| Content search | `rg`, `grep` | Prefer `rg` when catalog says available-as-assumption |
| File discovery | `find` **without** `-delete` / `-exec` | Read-only predicates only |
| Listing | `ls` | |
| Disk usage | `du`, `df` | Warn on huge recursive roots |
| Text sample / counts | `head`, `tail`, `wc` | |
| Sort / unique | `sort`, `uniq` | Stdout pipelines only |
| Simple field processing | simple `awk` | No in-place edits |
| Process list | `ps` | Inspection only |
| Open files / listeners (read) | `lsof` | Platform-aware flags |
| System identity | `uname` | |

### Explicitly out of v1

- `rm`, recursive delete  
- `sudo`, `su`  
- `chmod`, `chown`  
- `kill` / signals  
- `scp`, `rsync`  
- `curl` uploads / write methods  
- Overwrite redirection (`>`, `>>`) as plan features  
- In-place `sed`  
- Arbitrary shell scripts, command substitution, eval, pipe-to-shell  

Unsupported requests get a clear **unsupported** message and a short list of what v1 covers—not a forced nearest unsafe template.

This makes the safety story **real**: a small allowlist of templates, not a classifier over all of Unix.

---

# 6. Local setup flow (main feature)

Setup receives more design attention than the validator.

## 6.1 Goals

- Prefer **reusing** an already installed compatible runtime.  
- One **recommended tested profile** (small / balanced / quality).  
- Explicit approval before download/install.  
- Verify model when checksums exist.  
- Health-check with a model prompt (not a shell command).  
- Save **rollback** metadata.  
- Print how to **uninstall** everything icore owns.  

Use language: **recommended tested profile**, never “best model.”

## 6.2 One backend per platform (v1)

| Platform | Primary path | Everything else |
|----------|--------------|-----------------|
| macOS Apple Silicon | **Pick one:** Ollama *or* MLX (implementation chooses; document the winner) | Manual / advanced later |
| Linux + NVIDIA | **Pick one:** Ollama *or* llama.cpp CUDA | Manual / advanced later |
| Linux CPU | Same family as Linux path, small profile | Honest latency messaging |
| Remote | **One** OpenAI-compatible endpoint | Document Grok/OpenAI/etc. as base_url examples |

Do not support MLX, llama.cpp, and Ollama as equal first-class paths on day one.

## 6.3 Setup steps

1. Detect OS, architecture, RAM / unified memory, GPU / VRAM (best effort).  
2. Detect existing runtimes; **reuse** if compatible with the chosen primary path.  
3. Recommend one profile: **small**, **balanced**, or **quality** (from catalog + memory headroom + **bench results**, not RAM alone).  
4. Show disk download size and estimated runtime memory.  
5. Install / configure **only after explicit approval**.  
6. Download and verify the model (checksum when available).  
7. Start or attach to the local inference endpoint.  
8. Run one model **health** prompt (structured JSON smoke).  
9. Save a **rollback record** (previous config + model id if any).  
10. Print next steps and **how to uninstall**.

### Example setup output

```text
$ icore setup

Detected:
  macOS arm64
  Unified memory: 24 GB
  Existing runtime: Ollama

Recommended tested profile: balanced
  Model: Qwen2.5-Coder 7B Q4
  Download: 4.7 GB
  Context: 16K
  Estimated runtime memory: 7–9 GB
Reason:
  Best tested balance for command-plan accuracy and latency on this class of machine
  (catalog profile id: macos-arm64-balanced-v1).

Proceed with install? [Y/n]
```

## 6.4 Ownership

| Piece | Owner |
|-------|--------|
| Inference engine | Upstream (Ollama / MLX / llama.cpp) |
| Model weights pull | Runtime or icore download into icore-managed dir |
| Config | `~/.config/icore/` |
| Rollback record | icore state dir |
| Shell rc files | **Not modified** by default |

icore does **not** implement inference kernels.

## 6.5 Uninstall and rollback (first-class)

```text
icore reset      # restore last-known-good profile / re-pin
icore uninstall  # remove icore-owned resources with a clear inventory
```

`icore uninstall` must state:

- Files and dirs owned by icore  
- Models downloaded by icore  
- Services / user agents created by icore  
- **External runtimes that will not be removed** (e.g. system Ollama installed by the user)  
- Config preserved vs deleted (flags: default preserve config or explicit `--purge`)  

Local installers that leave a mess fail the product. Clean uninstall is part of the differentiator.

## 6.6 Remote provider setup

```text
icore setup --provider openai-compatible \
  --base-url https://api.example.com/v1 \
  --model <id> \
  --api-key-env OPENAI_API_KEY
```

Config stores type, base URL, model, and env var name for the key—not the key itself.

---

# 7. Architecture: template-first

## 7.1 Core flow

```text
User request
     |
     v
Deterministic intent matcher
     |
     +---- confident match ----+
     |                         |
     v                         v
LLM (local or remote)    Typed template + params
     |                         |
     +----------+--------------+
                v
        Typed command plan
                |
                v
       Static policy checks
                |
          +-----+-----+
          |           |
     ambiguous   unsupported / unsafe
          |           |
          v           v
   labeled options   message, no command
          |
     ok plan
          v
 Platform-specific renderer
          v
   Printed command + assumptions + risk + warning
```

**Strategic stance:** build a **reliable command-template product** where the LLM assists intent recognition and parameter fill—not a general AI shell with a validator bolted on.

## 7.2 Deterministic fallback (no LLM)

For common phrases, match without a model:

- “largest files” / “files larger than …”  
- “list listening ports” / “listening TCP”  
- “count lines”  
- “find text in go files” / “search for …”  
- “disk usage by directory”  

Benefits: lower latency, works when the model is down, more stable quality for high-frequency intents.

Confidence threshold: if the matcher is not confident, fall through to the model (or ambiguity).

## 7.3 Model responsibilities (small)

| Model may decide | Model must not decide |
|------------------|------------------------|
| User intent (among supported templates) | Raw shell syntax |
| Parameter values (paths, patterns, sizes, globs) | Quoting |
| Scope (cwd vs path) | Exact flags |
| Assumptions text | Security policy |
| Whether clarification / ambiguity is needed | Platform compatibility tables |
| | Final risk level |

## 7.4 Typed plan example (template parameters)

```json
{
  "schema_version": 1,
  "template": "find_large_files",
  "params": {
    "root": ".",
    "minimum_size": "500MB",
    "modified_within_days": 7
  },
  "assumptions": [
    "Search starts in the current directory"
  ],
  "confidence": "high"
}
```

Renderer emits OS-appropriate `find` (or equivalent catalog command) with only allowlisted flags. Arbitrary flag generation is not permitted.

Content search example:

```json
{
  "schema_version": 1,
  "template": "content_search",
  "params": {
    "pattern": "context.Background",
    "pattern_mode": "fixed",
    "paths": ["."],
    "include_globs": ["*.go"],
    "exclude_globs": []
  },
  "assumptions": [],
  "confidence": "high"
}
```

## 7.5 Static validation (four questions)

1. Is the plan structurally valid?  
2. Is the template / tool supported in v1?  
3. Is it valid on this platform?  
4. Is it within the allowed safety policy?  

### Public error categories (~8)

| Code | Meaning |
|------|---------|
| `INVALID_RESPONSE` | Model output not a usable plan |
| `UNSUPPORTED_INTENT` | Outside v1 template set |
| `UNSUPPORTED_TOOL` | Tool/template not allowlisted |
| `PLATFORM_MISMATCH` | Wrong tool/flags for OS (should be fixed in renderer; raised if plan asks for impossible combo) |
| `INVALID_ARGUMENT` | Bad/missing params (pattern, path, size) |
| `UNSAFE_OPERATION` | Outside non-destructive policy |
| `RENDER_FAILURE` | Renderer/hygiene failure |
| `AMBIGUOUS_REQUEST` | Multiple meanings; no single command |

Log richer detail internally. Do **not** ship a large public diagnostic taxonomy in v1.

Optional: one repair attempt for `INVALID_RESPONSE` / `INVALID_ARGUMENT` / `PLATFORM_MISMATCH` with structured codes only. `UNSAFE_OPERATION` and `AMBIGUOUS_REQUEST` do not “repair” into unsafe certainty.

## 7.6 CLI owns application logic

| In `icore` CLI | In local runtime only |
|----------------|------------------------|
| Intent matcher, prompts, templates | Inference (`generate`) |
| Validation, risk, rendering | Health of model server |
| Setup orchestration, config, uninstall | |

No application daemon APIs such as `/command/render` or `/command/validate`.  
icore CLI → local inference endpoint (or OpenAI-compatible HTTP).

---

# 8. Safety boundary

1. Never execute generated commands.  
2. v1 templates are read-only / non-destructive only (Section 5).  
3. No dry-run execution to “prove” commands (misleading and out of scope).  
4. Ambiguity and unsupported intents produce **no** command.  
5. Always show a short review warning when a command is printed.  

Warning:

> AI-generated; may be wrong. Review before running. icore did not execute this command.

---

# 9. Providers (v1)

```yaml
provider:
  type: local
  # runtime + model filled by setup
```

or:

```yaml
provider:
  type: openai-compatible
  base_url: https://api.example.com/v1
  model: ...
  api_key_env: OPENAI_API_KEY
```

Grok, OpenAI, Kimi, and corporate gateways are **documented configurations** of the OpenAI-compatible adapter when compatible. Dedicated adapters only when an API difference forces it—later.

---

# 10. Evaluation metrics

Grade **semantic correctness**, not JSON validity.

### What a benchmark case scores

- Did the command satisfy the request?  
- Correct for macOS / Linux as labeled?  
- Paths and quoting correct?  
- Assumptions disclosed when needed?  
- Risk appropriate (all v1 should be low/moderate read-only)?  
- Would an experienced user accept it?  

A valid plan that misses the intent is a **fail**.

### Product metrics

| Metric | Purpose |
|--------|---------|
| Setup completion rate | Is installation usable? |
| Command acceptance rate (copy / user OK) | Is output useful? |
| Reformulation rate | Does intent understanding work? |
| Platform error rate | macOS/Linux handling |
| Median latency | Competitive with opening chat? |
| Local model failure rate | Is the profile adequate? |
| Unsupported-request rate | Is the surface too small or messaging clear? |
| Deterministic match rate | How often LLM is unnecessary |

**Phase gate:** expand templates, backends, or modes only after setup completion and acceptance look healthy on dogfood / curated benches.

Acceptance wording:

- Meet release targets on the **maintained semantic benchmark**.  
- Reject **all** cases in the **maintained adversarial corpus** for unsafe intents (no command / `UNSAFE_OPERATION`).  

Do not claim universal Unix coverage or absolute safety.

---

# 11. Delivery phases

| Phase | Deliver | Exit criteria |
|-------|---------|----------------|
| **0 — Narrow prototype** | `setup`, `doctor`, `status`, `reset`, `uninstall`, default NL; deterministic matcher for top intents; small template set; one OS primary runtime + openai-compatible; static 8 categories; platform renderers | Clean-machine setup works; useful commands for supported intents; zero execution path; uninstall inventory correct |
| **1 — Prove** | Semantic benchmark + metrics; tune profiles by accuracy/latency; harden ambiguity/unsupported UX | Acceptance and setup metrics pass targets |
| **2 — Expand carefully** | More templates; second runtime as advanced; optional `explain` | Data-driven only |
| **3 — Later** | Project config, more providers, carefully chosen write-risk templates if ever | Explicit product decision |

---

# 12. Configuration (minimal)

`~/.config/icore/config.yaml` — user global only in v1.

```yaml
version: 1

provider:
  type: local

local:
  runtime: ollama          # example; matches platform primary
  model: <pinned-id>
  profile: balanced        # small | balanced | quality

openai_compatible:
  base_url: ""
  model: ""
  api_key_env: OPENAI_API_KEY

generation:
  max_repair_attempts: 1
```

State: rollback records, logs under XDG state/cache dirs. No project trust files.

---

# 13. Testing (focused)

- Golden tests: intent → template + params → exact rendered command per platform  
- Deterministic matcher fixtures  
- Adversarial: rm/sudo/kill/uploads → no command  
- Ambiguity fixtures → `AMBIGUOUS_REQUEST` or labeled alternatives  
- Architectural: rendered command never reaches `exec`  
- Setup: plan output, approval gate, rollback file written, uninstall list accurate (install steps may be gated in CI)  

---

# 14. Non-goals (v1)

- General AI shell or agent that runs commands  
- Equal multi-runtime matrix  
- Large public error catalog  
- Freeform model-chosen flags  
- Plugin platform  
- Teaching product for Unix beginners  
- Enterprise policy console  

---

# 15. Open decisions (implementation)

1. macOS primary: Ollama vs MLX (one winner).  
2. Linux NVIDIA primary: Ollama vs llama.cpp CUDA (one winner).  
3. Exact profile ids and model pins after semantic bench runs.  
4. Confidence thresholds for deterministic matcher vs LLM vs ambiguity.  
5. Numeric targets for setup completion and acceptance rates for Phase 1 exit.  

---

# Appendix A. Deferred

| Item | Why |
|------|-----|
| `explain` / `search` | Different or redundant contracts; after core proof |
| Granular model/provider/service CLIs | `setup` / `doctor` / `uninstall` suffice |
| Project `.icore.yaml` | Premature |
| Large error taxonomy | Internal logs only until needed |
| High-risk templates | Explicit future decision |
| Application-level daemon APIs | CLI owns logic |
| Multi equal runtimes | Support cost |

---

# Appendix B. Glossary

| Term | Definition |
|------|------------|
| Template | Named, tested command pattern with typed parameters |
| Typed plan | Template id + params + assumptions + confidence |
| Deterministic matcher | Keyword/pattern intent routing without an LLM |
| Recommended tested profile | Catalog model/runtime tier validated on icore benches |
| Renderer | Platform-specific plan → shell string |

---

# Appendix C. Document priorities (for future edits)

Prioritize in this order:

1. Product problem  
2. Target user  
3. v1 experience  
4. Supported intents  
5. Local setup flow  
6. Plan and renderer architecture  
7. Safety boundary  
8. Evaluation metrics  
9. Delivery phases  

Detailed schemas and internal error maps belong in a separate **engineering spec** after the prototype proves useful.
