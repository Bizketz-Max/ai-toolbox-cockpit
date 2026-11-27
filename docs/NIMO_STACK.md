# NIMO-STACK profiles

This fork adds curated profiles for the **NIMO-STACK** headless inference box
(Ryzen AI Max+ 395 / Radeon 8060S, gfx1151, 128 GB unified memory). They mirror the aliases in
`NIMO-STACK/deploy/server/llama-swap.yaml`, so the same model names mean the same thing in Cockpit
and in the appliance's own control plane.

## What was added

- Runtime profile `nimo-vulkan`: `/dev/dri`, `video` group, `AMD_VULKAN_ICD=RADV`,
  `RADV_PERFTEST=nogttspill` (coopmat is on by default on Mesa 26; the old `coopmat` override is
  obsolete).
- Toolbox `nimo-strix-halo-llama-vulkan-radv`: pinned by digest to
  `docker.io/kyuz0/amd-strix-halo-toolboxes@sha256:526bf240688c03e6900f6a4367b70286700b1fbd18037aa2196030c6394845b3`.
  The upstream `vulkan-radv` tag tracks llama.cpp master; this entry does not.
- Six llama.cpp models: `nimo-coder`, `nimo-researcher`, `nimo-reasoner`, `nimo-fast`,
  `nimo-vision`, `nimo-embed`. Defaults match the appliance: `--load-mode none`, flash attention
  on, q8_0 KV, 999 GPU layers, and the slot counts from `llama-swap.yaml`. `vision` declares the
  `mmproj-F16.gguf` projector; `embed` uses `server_mode: embedding` with `pooling: last`.
- Each model has two inference profiles: **NIMO baseline** (no prefix cache reuse) and
  **NIMO + cache reuse** (`--cache-reuse 256`). Baseline is the default; use the second only after
  a tool-call canary, since cached state can silently drop tool calls on hybrid Qwen models.
- Halogen model `nimo-halogen-coder-v2`: the pinned v2 HGN checkpoint + n-gram table + fast draft
  head, `served_model_name: coder`, 262,144 context, 524,288-position KV pool and 4 slots — the
  same values as `NIMO-STACK/deploy/halogen/halogen.env.example`.

## How to use it

In Cockpit, select **AMD Strix Halo → NIMO Vulkan RADV (pinned)**, then pick a `NIMO …` model in
Models and start it in Server Mode. For the single-model speed mode, select the NIMO Halogen
coder profile instead.

## Boundaries

Cockpit launches **one** `llama-server` at a time. The appliance's production control plane is
still `llama-swap` (stable aliases, resident tier + one heavy model), Caddy `:8443` auth and
`deploy/nimo-mode.sh` for the mutually exclusive stack/Halogen switch. Do not run a Cockpit-launched
server and the appliance's `llama-swap`/Halogen services against the same GPU at the same time.

After any engine or backend change, run NIMO-STACK's gate:

```bash
./deploy/server/tool-call-canary.sh --url http://127.0.0.1:8443/v1 --count 200
```

## Upstream sync

All fork-specific changes live in `ai_toolbox_cockpit/assets/toolboxes.json`,
`ai_toolbox_cockpit/assets/models.json`, `docs/NIMO_STACK.md` and the README section below.
Everything else is an unchanged mirror of `kyuz0/ai-toolbox-cockpit`, so rebasing on upstream
should be a clean fast-forward plus these few files. The upstream repository has no license file;
these additions are configuration data, not copied source code.
