# Review request: the 10 December packages (Apple/Expo/Android, then Qwen4 and Strata)

Three sets of changes, none installed on the lab yet. Please review both
before Paul deploys anything. `forge/CHANGES.md` has the full list under
"10 December (evening)" and "10 December".

## What to check, and how it was checked here

| Area | Files | Checked here | Not checked here |
|---|---|---|---|
| Qwen4 thinking kind and sampling | forge/forge.py (`LLM_KINDS`, `QWEN4_EFFORT`, `KIND_SAMPLING`, `LLM.template_kwargs/effort/sampling`, `Machine.use`) | unit tests (tests/test_qwen4_dec10.py); Qwen4's own chat_template.jinja read (it raises on unknown levels and on conflicts); llama.cpp b13156's server-common.cpp read (top-level reasoning_effort "off"/"none" sets enable_thinking false) | a real Qwen4 server |
| Catalog fit from GGUF headers | forge/forge.py (`parse_gguf_header`, `hf_gguf_header`, `gguf_footprint`, `validate_entry`) | synthetic GGUFs; live against unsloth/Qwen4-35B-A3B-GGUF (911 + 1 tensors, 3.6 s) | other architectures' expert tensor names beyond `ffn_{up,down,gate,gate_up}_(ch)exps` |
| Pinned catalog entries | forge/forge.py (`pinned_entries`, `pin_catalog`, `prefetch`, `refresh_catalog`), forge_diagnostics.py | fake Hugging Face with /revision/ and Range | Hugging Face's real /revision/ endpoint for this repo |
| coder-models.py | coder-models/coder-models.py | tests incl. a fake llama-server `--help` | a real router restart with the new keys |
| install-qwen4.sh | install-qwen4.sh | shellcheck; `check`, `build` and `rollback` with a fake cmake on a real llama.cpp clone; the smoke script against a fake server; the job JSON against Hugging Face's file list | any GPU: ROCm/Vulkan build, fa-check, download, smoke, tune |
| Strata as a second engine | forge/forge.py (`Machine.use`, `strata_unload`, `unload_router_models`, `release_gpu`, `validate_engine_entry`, `route_coders`, `register_idle_machines`, `run_machine_names`) | tests/test_strata_engine_dec10.py with a fake router and a fake Strata; Strata's docs read for /health, /unload, lazy_load, idle_unload_s (commit 7db5058) | a real Strata on AMD |
| install-strata-amd.sh, engine-bench.py | install-strata-amd.sh, coder-models/engine-bench.py | shellcheck; `check` and `plan` with a fake `strata`; the unit's systemd quoting; engine-bench against fake streaming servers (tests/test_engine_bench.py) | Strata's real `launch --plan` output, its Qwen4 builds on gfx1200/gfx1201, the bench against real servers |
| llama.cpp pin, Open WebUI pin, Strata plan | install-apollo-coder.sh, install-coder-helper.sh, install-gemini-llm.sh, install-vulcan-strata.sh | bash -n, shellcheck (one existing SC2155/SC2034 each, not new); the compose `sed` on a sample | the `webui` phase against a running Open WebUI; Strata's `launch --plan` words for Qwen4 |
| 10 Dec Apple/Expo/Android | forge_mac.py, mac/, forge_extra_helpers.py, forge_targets.py, toolchain-images/ | as in CHANGES "10 December" (swift/apple/expo self-tests in real Docker; expo in a stand-in image) | Xcode on a Mac; the expo Dockerfile's npm step; Gradle for the Android repairs |

`python3 tools/check.py --lint`: 963 forge tests passed (15 skipped),
unittest 68 OK, coder-models + lab-dashboard 78 passed, ruff clean.
`tools/check_docs.py`: OK.

## Questions for the reviewer

1. **Qwen4 direct-call sampling.** forge now uses the model card's
   non-thinking values (0.7 / top_p 0.8 / top_k 20) for `kind = "qwen4"`
   unless the config says otherwise; TielCoder's validated 0.2 stays for
   `tiel`. The card's presence_penalty 1.5 is left off for code. Is 0.7
   right for code generation, or should qwen4 start at 0.2 like TielCoder?
   (llama.cpp #34230 says sampling parameters may have no effect on Qwen4
   at all; unconfirmed.)
2. **#34331 workaround.** Qwen4 presets set `ctx-checkpoints = 0` and
   `cache-ram = 0`, so every prompt is read in full. Correctness over speed
   seemed right while the bug is open; is the cost (no prefix reuse on a
   hybrid model) acceptable, or should it be Vulkan-only (Mercury)?
3. **Unknown-key guard.** coder-models.py runs `llama-server --help` from
   `ensure` and `set-preset` and refuses keys the help does not list. Is
   parsing help text robust enough, and is a synchronous binary run (60 s
   cap) acceptable inside an ssh call from forge?
4. **Lazy-tensor rule.** Bytes count as "read from disk" only for a
   `per_layer_token_embd` tensor over 4 GiB (llama.cpp's `--lazy-mode auto`
   rule; `TENSOR_READ_LAZY` is set only on that tensor in qwen4exp,
   deepseek41, hy-v4-flash and gemma4). Should forge send `lazy-mode = on`
   for smaller ones too, or is mirroring the default right?
5. **Header reads on every refresh.** Each catalog candidate costs 1-64 MB
   of range requests per file. Cache them by (repo, revision, path)?
6. **Pinned models score one point under TielCoder** until `forge models
   eval` has measured them. Is that the right neutral start, given that
   eval grades only a few chunks per language (`eval_cases = 6`)?
7. **Build rollback.** install-qwen4.sh copies `build/bin` (binaries and,
   with llama.cpp's defaults, its shared libraries) to `build-rollback/`
   and restores it whole. Anything else in the build tree a running server
   depends on?
8. **Open WebUI backup.** The `webui` phase stops the container and
   `docker cp`s `/app/backend/data` out before pulling v0.14.0. Enough for
   a schema-changing upgrade, or should it also export the SQLite file with
   `sqlite3 .backup` while stopped?
9. **Two engines, one GPU.** forge unloads the router before using Strata
   and Strata (`POST /unload?wait=1`, up to 300 s) before using the router
   or rendering. Strata also unloads itself after 600 s idle. Is there a
   path where both hold VRAM - e.g. a render while a Strata answer is still
   running past the 300 s wait, or something other than forge (Open WebUI
   is on Gemini only) asking the router?
10. **Machines without a coder seat.** The prefetch and `forge models eval`
   now switch Mercury's models through the [triage] client, and runs lease
   the triage machine. Anything else that assumed only coders hold leases?
11. **engine-bench.py fairness.** Times are the client's own over a
   streamed request; prompts start with a nonce (no cache) except `reuse`.
   llama.cpp's Qwen4 preset has prompt caching off (#34331) while Strata
   keeps its own, so `reuse` favours Strata by design. Is that the right
   comparison for forge's retries?
12. **The 10 Dec Mac worker** (`forge_mac.py` gate on `missing_files()`, the
   restricted ssh key): any way for a project's files to make the Mac run
   something other than xcodegen/xcodebuild?

## Not in scope here

Gemini's own rebuild (it keeps Qwen3.8-27B until Qwen4's 27B), Vulcan's
llama.cpp (Strata is its coder; CUDA issues #33673/#33871 open), ROCm 10.1/10.2.
