# Complete index — 2026-11-27 → 2026-12-04

Every cached item, unfiltered and unranked, for completeness. The curated digest is the separate file.

### aiter — Merged / closed (278 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| - | [#1223](https://github.com/ROCm/aiter/issues/1223) `how to benchmark the triton kernels` | perf,rocm | ? | - |
| - | [#2370](https://github.com/ROCm/aiter/issues/2370) `[Feature]: MI450 FAv3 fwd mxfp8 hd64 poc asm kernels` | perf,quant | ? | - |
| - | [#4423](https://github.com/ROCm/aiter/issues/4423) `[Documentation]: CONTRIBUTE.md specifies `ruff==0.15.7` but CI uses a newer version that enforces additional r` | infra | ? | - |
| - | [#4455](https://github.com/ROCm/aiter/issues/4455) `[Issue]: [FMHA][gfx950] flash_attn_varlen_func with block_table GPU-faults on bf16 paged KV` | nvidia,rocm | ? | - |
| - | [#4612](https://github.com/ROCm/aiter/pull/4612) `[HIP] [CK] [BUG][MHA] Fix for MHA with softmax-sink` | bug,rocm | ? | - |
| - | [#4665](https://github.com/ROCm/aiter/issues/4665) `[Perf][gfx950] Validate SGLang Kimi-K3 TP8 BF16 GEMM coverage on MI350X; conditionally tune one FlyDSL row` | perf,rocm | ? | - |
| - | [#4676](https://github.com/ROCm/aiter/pull/4676) `[Triton/Gluon] [FlyDSL] [CI] fp8 unified attention for gfx950` | infra,quant,rocm | ? | - |
| P0 | [#4743](https://github.com/ROCm/aiter/issues/4743) `gemm_a16w16_asm silently returns wrong results past 2**31 elements (32-bit buffer addressing)` | risk | ? | - |
| P1 | [#5086](https://github.com/ROCm/aiter/issues/5086) `[Bug] BF16 FMHA returns zero for finite extreme negative logits` |  | ? | - |
| - | [#5263](https://github.com/ROCm/aiter/issues/5263) `GEMM tuners: an interrupted run loses everything (results are only written at the end)` | perf | ? | - |
| - | [#5502](https://github.com/ROCm/aiter/issues/5502) `[Bug] gfx942 CK SiLU MoE drops positive swiglu_limit in BF16/block-FP8 paths` | quant,rocm | ? | - |
| P0 | [#5646](https://github.com/ROCm/aiter/issues/5646) `dsv4_bf16_tuned_gemm.csv contains only DeepSeek-V3 shapes; every DeepSeek-V4.1 dense GEMM lookup misses and fa` | perf | ? | - |
| - | [#5930](https://github.com/ROCm/aiter/issues/5930) `[HIP] Duplicate hip_bfloat16 template specialization in quant_mxfp6_gemm.cu` | quant,rocm | ? | - |
| - | [#5946](https://github.com/ROCm/aiter/issues/5946) `[Task]: Tune DSr1 GEMMs on gfx1250` | perf,rocm | ? | - |
| - | [#5951](https://github.com/ROCm/aiter/issues/5951) `gdr_decode_packed_bf16 accepts NaN fixed scale and returns NaN output` | bug,quant,risk | ? | - |
| - | [#6012](https://github.com/ROCm/aiter/issues/6012) `[Kimik3] Accumulate the latent-MoE up-projection in aiter a16w16 atomic` | rocm | ? | - |
| - | [#6167](https://github.com/ROCm/aiter/pull/6167) `[Triton/Gluon] unified_attention_sparse_mla: read launch values from per-arch config, tuned for gfx1101 and gf` | infra,perf,rocm | ? | - |
| P1 | [#6247](https://github.com/ROCm/aiter/pull/6247) `[CK] [FlyDSL] [JIT] gfx942 a8w4 MoE stage1 fp8 kernel` | infra,perf,quant,rocm | main | - |
| P0 | [#6277](https://github.com/ROCm/aiter/pull/6277) `[ASM] [HIP] [CI] [MLA] [Bugfix] Fix and optimize the gfx942 MLA decode/prefill kernels` | bug,infra,perf,rocm | main | - |
| - | [#6337](https://github.com/ROCm/aiter/pull/6337) `[Triton/Gluon] Restructure Unified Attention Kernel (merging 2d/3d and modularization)` | perf,rocm | ? | - |
| - | [#6403](https://github.com/ROCm/aiter/pull/6403) `[FlyDSL] Two-launch FlyDSL delayed mHC seam for gfx942` | infra,rocm | ? | - |
| P1 | [#6414](https://github.com/ROCm/aiter/issues/6414) `[mha_v4] Suspected correctness issue: MXFP6 / MXFP4 V recipes are wrong when the KV length is not a multiple o` | bug,quant,rocm | ? | - |
| - | [#6417](https://github.com/ROCm/aiter/pull/6417) `[HIP] [JIT] Add fused_indexed_gated_residual for diffusion transformer blocks` | perf,rocm | ? | - |
| - | [#6452](https://github.com/ROCm/aiter/issues/6452) ``fused_moe` JIT (`preshuffle_off`) CK GEMM dispatch failure on gfx950 (MI355) for fp8 (non-block) quant at `in` | perf,quant,rocm | ? | - |
| - | [#6522](https://github.com/ROCm/aiter/pull/6522) `[FlyDSL] generalize gfx942 FMHA varlen backward to head dims 64..192` | rocm | ? | - |
| - | [#6529](https://github.com/ROCm/aiter/pull/6529) `[MoE] Add MiniMax-M3 TP2 a16w4 decode rows for gfx950` | quant,rocm | ? | - |
| - | [#6531](https://github.com/ROCm/aiter/pull/6531) `[Config] [Perf] Add MiniMax-M3 BF16 GEMM rows for gfx950` | perf,rocm | ? | - |
| - | [#6543](https://github.com/ROCm/aiter/pull/6543) `[FlyDSL] [JIT] Optimize FlyDSL Kimi K2 Thinking Kernel` | perf,rocm | ? | - |
| - | [#6585](https://github.com/ROCm/aiter/pull/6585) `[Config] [Perf] Add MiniMax-M3 FP8-attention A8W8 GEMM rows for gfx950` | perf,quant,rocm | ? | - |
| - | [#6586](https://github.com/ROCm/aiter/pull/6586) `[HIP] [Fix][Perf] topk_plain: correct multi-block fp16/bf16 results, graph-capturable and faster small-batch m` | bug,perf,rocm | ? | - |
| - | [#6590](https://github.com/ROCm/aiter/issues/6590) `[Feature]:  [Kimik3][vllm] get router gemm fp32 output enabled in VLLM` |  | ? | - |
| - | [#6707](https://github.com/ROCm/aiter/pull/6707) `[Triton/Gluon] gemm_a16w16_gated: add bias and a gate_first option for diffusers GEGLU` | perf,rocm | ? | - |
| P1 | [#6740](https://github.com/ROCm/aiter/pull/6740) `[Triton/Gluon] [Config] [Perf] gfx950 a16w16 M_LEQ_8: avoid Triton 3.8 VGPR spill in DEFAULT.json and 16 per-s` | perf,rocm | main | - |
| - | [#6765](https://github.com/ROCm/aiter/pull/6765) `[Triton/Gluon] [Perf] Floor the gfx942 bf16 unified-attention decode tile at 32` | infra,perf,rocm | ? | - |
| - | [#6774](https://github.com/ROCm/aiter/issues/6774) `track Upstream vs Internal triton regressions` | bug,rocm | ? | - |
| - | [#6838](https://github.com/ROCm/aiter/pull/6838) `[Triton/Gluon] : (CHUNK_KDA) Add RotatingBufferBench support` | perf,rocm | ? | - |
| - | [#6840](https://github.com/ROCm/aiter/pull/6840) `[Triton/Gluon] : (QSA) Add RotatingBufferBench support` | perf,rocm | ? | - |
| - | [#6893](https://github.com/ROCm/aiter/pull/6893) `[MHA] Test that a varlen attention sink does not take the v3 ASM kernel` | perf | ? | - |
| - | [#6964](https://github.com/ROCm/aiter/issues/6964) `[Bug] gfx950 fmha_v3_bwd hd128 a32 psskddv kernel returns wrong dq/dk/dv when seqlen_q == 1` | perf,rocm | ? | - |
| - | [#6968](https://github.com/ROCm/aiter/pull/6968) `[Test] Cover 192x128, 128x64, and 256x256 in the FP8 MHA harnesses.` | quant | ? | - |
| - | [#6973](https://github.com/ROCm/aiter/pull/6973) `[Triton/Gluon] [Config] Add gfx1151 Conv3D configs` | rocm | ? | - |
| - | [#6987](https://github.com/ROCm/aiter/pull/6987) `[FlyDSL] FlyDSL MoE RMSNorm Support` | rocm | ? | - |
| - | [#6998](https://github.com/ROCm/aiter/pull/6998) `[FlyDSL] [CI] Support wave32 (gfx1250) in the DCP decode top-k merge` | infra,rocm | ? | - |
| - | [#7030](https://github.com/ROCm/aiter/pull/7030) `[Triton/Gluon] [Config] Tune the gfx1150 gemm_a16w16 DEFAULT.json` | perf,rocm | ? | - |
| - | [#7037](https://github.com/ROCm/aiter/issues/7037) `Triton nightly status` | rocm | ? | - |
| - | [#7078](https://github.com/ROCm/aiter/pull/7078) `[Triton/Gluon] [Config] Add gfx1150 gemm_a16w16_gated DEFAULT.json` | rocm | ? | - |
| - | [#7093](https://github.com/ROCm/aiter/pull/7093) `[FlyDSL] QuickAllReduce INT4: faster poll and codec, kernel-arg peers, gfx950 engine plans` | infra,perf,quant,rocm | ? | - |
| - | [#7137](https://github.com/ROCm/aiter/pull/7137) `[HIP] [Perf] topk sampled: a stable mode for topk_select's tie='low' and deterministic (gfx950)` | perf,rocm | ? | - |
| - | [#7139](https://github.com/ROCm/aiter/pull/7139) `[CK] aiter#6643: relu2 for legacy ck_gemm_moe_2stages kernel` | infra,perf,rocm | ? | - |
| P1 | [#7152](https://github.com/ROCm/aiter/pull/7152) `[HIP] [Perf] Several rows per block in dynamic_per_token_scaled_quant for cols <= 2048` | perf,quant,rocm | main | - |
| - | [#7170](https://github.com/ROCm/aiter/pull/7170) `[Config] [Perf] Add MiniMax-M3-EAGLE3.1 BF16 GEMM rows for gfx950` | perf,rocm | ? | - |
| - | [#7225](https://github.com/ROCm/aiter/pull/7225) `[Triton/Gluon] KDA packed decode: accept the fused conv1d weight` | perf,rocm | ? | - |
| - | [#7233](https://github.com/ROCm/aiter/pull/7233) `[Config] [Perf] Add gfx942 a8w8 blockscale B-preshuffle rows for Qwen3.8-27B` | infra,perf,quant,rocm | ? | - |
| - | [#7249](https://github.com/ROCm/aiter/pull/7249) `[Triton/Gluon] Add gfx1151 gemm_a16w4 configs` | quant,rocm | ? | - |
| P1 | [#7337](https://github.com/ROCm/aiter/pull/7337) `[HIP] [Perf] Route large gfx942 MoE sorts to multi-phase` | infra,perf,rocm | main | - |
| P1 | [#7338](https://github.com/ROCm/aiter/pull/7338) `[HIP] [Perf] MoE routing top-k: readlane/DPP instead of ds_bpermute` | perf,rocm | main | - |
| P0 | [#7349](https://github.com/ROCm/aiter/pull/7349) `[FlyDSL] Fix LDS race in MoE sorting p23 kernel` | bug,perf,risk,rocm | main | - |
| - | [#7352](https://github.com/ROCm/aiter/issues/7352) `[Issue]: FlyDSL MoE sorting p23_kernel reuses cumsum LDS without a barrier (unmasked read/reuse race)` | bug,risk,rocm | ? | - |
| - | [#7415](https://github.com/ROCm/aiter/pull/7415) `[HIP] [OPUS] [JIT] [MLA] gfx950 fp8 flat-row MTP decode: host planner, stage 1 and bf16 merge` | quant,rocm | ? | - |
| - | [#7449](https://github.com/ROCm/aiter/pull/7449) `[FlyDSL] [Perf] Let the consumer finish a gfx1250 PTPC split-K GEMM` | perf,rocm | ? | - |
| - | [#7455](https://github.com/ROCm/aiter/pull/7455) `[Triton/Gluon] Sparse attention block mask to LUT optimization` | infra,perf,rocm | ? | - |
| - | [#7474](https://github.com/ROCm/aiter/pull/7474) `[MHA] Fix flash_attn_varlen_func with block_table (paged KV)` | bug,infra,nvidia,rocm | ? | - |
| - | [#7479](https://github.com/ROCm/aiter/pull/7479) `[Config] [Perf] Retune Llama-3.1-405B BF16 GEMM config for gfx950` | perf,rocm | ? | - |
| - | [#7480](https://github.com/ROCm/aiter/pull/7480) `[HIP] [CK] [Tuner] Sample package power by CUDA graph replay` | nvidia,perf,rocm | ? | - |
| P0 | [#7509](https://github.com/ROCm/aiter/pull/7509) `[OPUS] [Bugfix] Fix LDS race in gfx942 A8W8 blockscale B-preshuffle GEMM` | bug,infra,quant,risk,rocm | main | - |
| - | [#7516](https://github.com/ROCm/aiter/pull/7516) `[Triton/Gluon] Add gfx942 FP8 head-dim-256 MHA config` | infra,quant,rocm | ? | - |
| - | [#7525](https://github.com/ROCm/aiter/pull/7525) `validate-kernel-pr: read the identity gate after fetch.sh's stderr redirect` | perf | ? | - |
| - | [#7532](https://github.com/ROCm/aiter/pull/7532) `[Triton/Gluon] [Hardware] Enable gemm_a16wfp4 and gemm_a8wfp4 on software-emulated FP4 (gfx1101)` | quant,rocm | ? | - |
| - | [#7536](https://github.com/ROCm/aiter/issues/7536) `[Issue]: grouped MoE GEMM tests require an AOT entry for moe_fused_route_quant_scatter that run_aot does not b` | infra,perf,quant | ? | - |
| - | [#7625](https://github.com/ROCm/aiter/pull/7625) `[Triton/Gluon] [Config] gfx1151 sparse_mla_dsv4_train: forward num_warps 2` | rocm | ? | - |
| - | [#7626](https://github.com/ROCm/aiter/pull/7626) `[Triton/Gluon] [Config] gfx1151 SonicMoE: measured grouped-GEMM buckets` | rocm | ? | - |
| - | [#7679](https://github.com/ROCm/aiter/pull/7679) `[FlyDSL][gfx1250] moe_topk_route_quant_prefill: TDM gather payload store, 16 waves` | quant,rocm | ? | - |
| - | [#7699](https://github.com/ROCm/aiter/pull/7699) `[FlyDSL] MegaMoEV2: enable, tune and speed up small_m / large_m for Kimi-K2.6 EP8 A8W4` | perf,rocm | ? | - |
| - | [#7718](https://github.com/ROCm/aiter/pull/7718) `[Triton/Gluon] [Perf] gfx950: tune the act_mul_and_fp8_group_quant launch` | infra,perf,quant,rocm | ? | - |
| - | [#7733](https://github.com/ROCm/aiter/pull/7733) `[Triton/Gluon] [HIP] [Perf] gfx1250: wave32 register top-k for MoE routing` | infra,perf,rocm | ? | - |
| - | [#7779](https://github.com/ROCm/aiter/issues/7779) `[Issue]: test_mla_decode_pagesize64 fails instead of skipping on MI450 A0 (B0-only ASM)` |  | ? | - |
| - | [#7937](https://github.com/ROCm/aiter/pull/7937) `[HIP] perf(custom_ar): one gfx1250 Lamport two-shot replaces the LL two-shot, on every transport` | perf,rocm | ? | - |
| - | [#7938](https://github.com/ROCm/aiter/pull/7938) `[HIP] [CI] Generate MXFP4 MoE aux kernels for (64, 4096, 4096, 2)` | infra,perf,quant,rocm | ? | - |
| P1 | [#7949](https://github.com/ROCm/aiter/pull/7949) `[FlyDSL] MoE stage 2: fix the fp8 route-out scale group for tile_n=128` | bug,quant,rocm | main | - |
| - | [#7967](https://github.com/ROCm/aiter/issues/7967) `[FlyDSL gfx950] bmm_a8w8_mxscale_gfx950: support a K of 32 mod 64 (DeepSeek-V4.1 shared-expert down projection` | quant,rocm | ? | - |
| - | [#8019](https://github.com/ROCm/aiter/pull/8019) `[Config] Qwen3.5-397B AttnFP8: tune the merged GDN in_proj and TP4 attention bpreshuffle rows on gfx950` | perf,rocm | ? | - |
| - | [#8031](https://github.com/ROCm/aiter/pull/8031) `[FlyDSL] [gfx1250] TDM HGEMM: FP32 cluster split-K, and DSV4.1 BF16 rows where TDM measures faster` | perf,rocm | ? | - |
| - | [#8043](https://github.com/ROCm/aiter/pull/8043) `[Triton/Gluon] [gfx950/1250] FlashKDA updates` | rocm | ? | - |
| - | [#8047](https://github.com/ROCm/aiter/pull/8047) `[Config] [gfx1250] DSv4.1 indexer wq_b MXFP8 rows at decode M 1088..1536` | quant,rocm | ? | - |
| - | [#8048](https://github.com/ROCm/aiter/pull/8048) `[Config] [gfx1250] DSv4.1 engram wkv / main_proj MXFP8 compute-kernel rows at decode M 928..1536 (after #7827)` | perf,quant,rocm | ? | - |
| - | [#8049](https://github.com/ROCm/aiter/pull/8049) `[Triton/Gluon] [Config] [gfx1250] DSv4.1 router GEMM (N=384, K=5120): Gluon buckets and bf16 rows for M 1344 /` | rocm | ? | - |
| - | [#8074](https://github.com/ROCm/aiter/pull/8074) `[Triton/Gluon] gfx1250 MLA decode: accept a KV cache with strided blocks` | perf,rocm | ? | - |
| - | [#8085](https://github.com/ROCm/aiter/pull/8085) `[ASM] [HIP] Enable BF16 split partials and 4-wave reduction in gfx950 paged attention` | rocm | ? | - |
| - | [#8106](https://github.com/ROCm/aiter/pull/8106) `[Triton/Gluon] [Tune] gfx950 gemm_a16w8_blockscale: add N=1280 K=8192 config` | perf,quant,rocm | ? | - |
| - | [#8161](https://github.com/ROCm/aiter/pull/8161) `[Config] [gfx1250] Tune MiniMax-M3.1 TP4 DSpark BF16 FC and routed MXFP4 MoE` | perf,quant,rocm | ? | - |
| - | [#8187](https://github.com/ROCm/aiter/pull/8187) `[Triton/Gluon] [Config] gfx950: tune gemm_a8w8_per_token_scale for Muse Spark Open dense shapes` | infra,perf,quant,rocm | ? | - |
| - | [#8189](https://github.com/ROCm/aiter/pull/8189) `[FlyDSL] [gfx1250][MegaMoE] EP8 and EP16 mega tuning + stage1-fused flag-tile fix` | bug,perf,rocm | ? | - |
| P0 | [#8190](https://github.com/ROCm/aiter/pull/8190) `[Triton/Gluon] [Bugfix] [gfx950] Avoid a packed head-fold form that gives intermittent wrong logits in paged_m` | quant,rocm | main | - |
| - | [#8202](https://github.com/ROCm/aiter/pull/8202) `[ASM] [HIP] [JIT] [gfx1250] Mega-MHC: add asm kernels, on by default for validated configs` | perf,rocm | ? | - |
| P1 | [#8211](https://github.com/ROCm/aiter/pull/8211) `[ASM] [HIP] gfx942: 1-stage ASM MXFP4 x MXFP8 SiTUv2 MoE kernel for M ≥ 1024` | infra,perf,quant,rocm | main | - |
| - | [#8216](https://github.com/ROCm/aiter/pull/8216) `[Triton/Gluon] [Config] gemm_a8w8, gemm_a16w16: retune five gfx1101 entries for Triton 3.9` | perf,quant,rocm | ? | - |
| - | [#8245](https://github.com/ROCm/aiter/pull/8245) `[Config] [Bugfix] Add Kimi-K3.1 gfx950 TP1 BF16 GEMM rows so PP prefill stops falling back to hipBLASLt stream` | rocm | ? | - |
| - | [#8293](https://github.com/ROCm/aiter/pull/8293) `[Config] [MoE] Add gfx950 MXFP4 FMoE rows for Muse Spark Open at EP4 (64 local experts)` | quant,rocm | ? | - |
| P0 | [#8297](https://github.com/ROCm/aiter/pull/8297) `[FlyDSL] [CI] [Bugfix] MoE: re-base each expert's MXFP4 weights past 4 GiB` | infra,quant,rocm | main | - |
| - | [#8310](https://github.com/ROCm/aiter/pull/8310) `[Triton/Gluon] [HIP] [Perf] Fuse gfx1250 AR RMSNorm native MXFP8` | perf,quant,rocm | ? | - |
| - | [#8314](https://github.com/ROCm/aiter/pull/8314) `[Triton/Gluon] [FlyDSL] [CI] Make the lint versions in CONTRIBUTE.md the same as the CI versions (black==26.10` | infra,rocm | ? | - |
| - | [#8316](https://github.com/ROCm/aiter/pull/8316) `[HIP] Perf/opus moe sort latency` | perf,rocm | ? | - |
| - | [#8318](https://github.com/ROCm/aiter/pull/8318) `[Triton/Gluon] [Perf] mla_gluon: fp8 query for the bh16bn128 decode` | perf,quant,rocm | ? | - |
| - | [#8325](https://github.com/ROCm/aiter/pull/8325) `[Config] [Perf] MiniMax-M3.1-Flash TP2: tuned a8w8 block-scale GEMM rows for N=4608 and N=4992 on gfx950` | perf,quant,rocm | ? | - |
| - | [#8326](https://github.com/ROCm/aiter/pull/8326) `[Config] [Perf] MiniMax-M3.1-Flash: tuned a8w8 PTPC FlyDSL GEMM rows on gfx950` | perf,quant,rocm | ? | - |
| - | [#8391](https://github.com/ROCm/aiter/pull/8391) `[Config] [gfx942] Mistral Large 4 FP8 block-scale GEMM rows for 304 CUs` | quant,rocm | ? | - |
| - | [#8398](https://github.com/ROCm/aiter/pull/8398) `[Config] Add MiMo-V2.6-Pro FP8 block-scale GEMM tunings for gfx950` | perf,quant,rocm | ? | - |
| - | [#8405](https://github.com/ROCm/aiter/issues/8405) `[OPUS] gfx942 a8w8_blockscale_bpreshuffle kid 0 sometimes returns wrong results` | quant,rocm | ? | - |
| - | [#8460](https://github.com/ROCm/aiter/pull/8460) `[FlyDSL] [CI] [Build] Pin FlyDSL to v0.5.5` | infra,rocm | ? | - |
| - | [#8463](https://github.com/ROCm/aiter/pull/8463) `[HIP] [JIT] [Perf] aiter.add/sub/mul/div: flat vector kernels and host-scalar suppor` | perf,rocm | ? | - |
| - | [#8472](https://github.com/ROCm/aiter/pull/8472) `[HIP] [Perf] fused_qknorm_idxrqknorm: early loads, hardware converts, DPP exchanges, xor-atomic V nibbles and ` | bug,perf,rocm | ? | - |
| - | [#8480](https://github.com/ROCm/aiter/pull/8480) `[Triton/Gluon] [gfx1250] Add fused BF16 BMM with NVFP4 MLA query quan…` | perf,quant,rocm | ? | - |
| - | [#8488](https://github.com/ROCm/aiter/pull/8488) `[HIP] [gfx9] Fuse the add of tensor_model_parallel_all_reduce_add into the lamport all-reduce` | perf,rocm | ? | - |
| - | [#8497](https://github.com/ROCm/aiter/pull/8497) `[HIP] [Bugfix] Activation: keep the gate ops and gelu_fast inside their tensors` | infra,rocm | ? | - |
| - | [#8516](https://github.com/ROCm/aiter/pull/8516) `[ASM] MHA v4 gfx950: XCD relabel on every grid` | infra,rocm | ? | - |
| - | [#8524](https://github.com/ROCm/aiter/pull/8524) `[Triton/Gluon] : (ATTN_MISC) Add RotatingBufferBench support` | perf,rocm | ? | - |
| - | [#8525](https://github.com/ROCm/aiter/pull/8525) `[Triton/Gluon] : (FUSED) Add RotatingBufferBench support` | perf,rocm | ? | - |
| - | [#8526](https://github.com/ROCm/aiter/pull/8526) `[Triton/Gluon] : (QUANT_HADAMARD) Add RotatingBufferBench support` | perf,quant,rocm | ? | - |
| - | [#8527](https://github.com/ROCm/aiter/issues/8527) `[FlyDSL] [gfx1250-strict] grouped FP4 MoE (mxfp4_preshuffle_gfx1250_tdm) emits wmma_scale_f32_32x16x128_f4 on ` | quant,rocm | ? | - |
| - | [#8550](https://github.com/ROCm/aiter/pull/8550) `[FlyDSL] [Bugfix] MoE stage 1: wait for the A LDS-DMA before the half-step barrier` | rocm | ? | - |
| - | [#8556](https://github.com/ROCm/aiter/pull/8556) `[FlyDSL] MoE: one-workgroup E128 expert sort and routed-slots + shared-expert reduce` | rocm | ? | - |
| - | [#8559](https://github.com/ROCm/aiter/pull/8559) `[HIP] fea: gfx1250 Lamport AR + RMSNorm: split sends, preloaded arguments, faster reductions` | perf,rocm | ? | - |
| - | [#8571](https://github.com/ROCm/aiter/issues/8571) `[CI]: C++ interface Test is broken on main ` | infra | ? | - |
| - | [#8574](https://github.com/ROCm/aiter/pull/8574) `[FlyDSL] [CI] fused all-reduce + Gemma RMSNorm: exact bf16 pull schedule (TP4 gfx950, H=6144)` | infra,perf,rocm | ? | - |
| - | [#8575](https://github.com/ROCm/aiter/pull/8575) `[FlyDSL] [Perf] sparse_pa_nvfp4_decode: all-wave merge, in-kernel index top-16 selection, MXFP8 o_proj output` | perf,quant,rocm | ? | - |
| - | [#8581](https://github.com/ROCm/aiter/pull/8581) `[FlyDSL] [Perf] topk_per_row_small_k: one-wave k=16 path for prefill rows (gfx950)` | perf,rocm | ? | - |
| - | [#8583](https://github.com/ROCm/aiter/pull/8583) `[FlyDSL] MegaMoEInternode.prepare_weights: expose the op's weight layouts` | rocm | ? | - |
| - | [#8587](https://github.com/ROCm/aiter/pull/8587) `[HIP] comms: general all_to_all (MXFP8 codes + e8m0 scales, registered buffers, graph-capturable) in the custo` | infra,quant,rocm | ? | - |
| P1 | [#8607](https://github.com/ROCm/aiter/pull/8607) `[FlyDSL] [Perf] MiniMax-M3.1 TP4 decode QKV front as one op: one-launch (1-64 rows) + split-K (65-128 rows) GE` | perf,quant,rocm | main | - |
| - | [#8612](https://github.com/ROCm/aiter/pull/8612) `Reject NaN scale in packed BF16 GDR decode` | bug,quant,risk | ? | - |
| - | [#8613](https://github.com/ROCm/aiter/issues/8613) `[HIP] `fused_qk_rmsnorm`: LDS race between rows when m >= 4096 (no barrier between two `block_reduce` calls)` | bug,perf,risk,rocm | ? | - |
| - | [#8620](https://github.com/ROCm/aiter/issues/8620) `[HIP] `rope_2d_fwd` / `rope_2d_bwd` with `reuse_freqs_front_part=True` rotate across the whole head and read/w` | rocm | ? | - |
| - | [#8621](https://github.com/ROCm/aiter/issues/8621) `[HIP] `fused_qk_rope_concat_and_cache_mla` GQA prefill: fp32 inputs leave half of every q_out row and kv cache` | perf,rocm | ? | - |
| - | [#8623](https://github.com/ROCm/aiter/pull/8623) `[FlyDSL] [CI] [MoE] MegaMoEV2: fully fused A4W4 routes, A8W4 performance optimizations, capacity 32768, rank-s` | infra,perf,quant,rocm | ? | - |
| - | [#8638](https://github.com/ROCm/aiter/pull/8638) `[Triton/Gluon] [HIP] Fix C++ interface JIT import path` | bug,rocm | ? | - |
| - | [#8647](https://github.com/ROCm/aiter/pull/8647) `[HIP] [Bugfix] fused_qk_rmsnorm: add a barrier between the rows of a block` | perf,rocm | ? | - |
| - | [#8648](https://github.com/ROCm/aiter/pull/8648) `[HIP] [QuickReduce] Clamp fp16 overflow on gfx950 and accumulate the FP codec in fp32` | infra,risk,rocm | ? | - |
| - | [#8652](https://github.com/ROCm/aiter/pull/8652) `[HIP] [Bugfix] rope_2d: use d/4 frequencies per half with reuse_freqs_front_part` | rocm | ? | - |
| - | [#8653](https://github.com/ROCm/aiter/pull/8653) `[HIP] [JIT] [Bugfix] Round mHC outputs to nearest even on gfx942` | rocm | ? | - |
| - | [#8655](https://github.com/ROCm/aiter/pull/8655) `[HIP] [Bugfix] MLA prefill: derive kv_lora_vec from the vector size` | rocm | ? | - |
| P1 | [#8665](https://github.com/ROCm/aiter/pull/8665) `[Config] [Perf] DSv4.1 TP4 a8w4: fused-quant stage 1 for the 32/64/128 decode rows` | perf,quant | main | - |
| - | [#8675](https://github.com/ROCm/aiter/pull/8675) `[HIP] [FlyDSL] [CI] [Perf] gfx950 small-M BF16 ring GEMM policies (rg lm_head, rk DSpark FC) in the hgemm cata` | infra,perf,rocm | ? | - |
| - | [#8678](https://github.com/ROCm/aiter/pull/8678) `[FlyDSL] [gfx1250] Launch the GEMM and grouped-MoE kernels through the AOT cache` | perf,rocm | ? | - |
| - | [#8696](https://github.com/ROCm/aiter/pull/8696) `[Triton/Gluon] Fix model benchmark scripts - part 2` | bug,perf,rocm | ? | - |
| - | [#8699](https://github.com/ROCm/aiter/pull/8699) `[FlyDSL] MiniMax-M3 MXFP4 prefill MoE kernels for SP prefill` | perf,quant,rocm | ? | - |
| - | [#8704](https://github.com/ROCm/aiter/pull/8704) `[MHA] Route flash_attn_varlen_func gfx950 hd256 BF16 THD forward to mha_v4` | infra,nvidia,rocm | ? | - |
| - | [#8708](https://github.com/ROCm/aiter/pull/8708) `[HIP] [Sample] spec_verify_pick: a sampled spec-verify step's picks in one launch` | infra,rocm | ? | - |
| - | [#8718](https://github.com/ROCm/aiter/pull/8718) `[Config] [gfx1250] Qwen3.6-35B-A3B grouped MoE, 257-512 rows: stage-1 tile back to 32x256x128` | rocm | ? | - |
| - | [#8719](https://github.com/ROCm/aiter/pull/8719) `[Gluon] [gfx1250] GDN verify: register replay with the FP32 flush (LDS_OPT=2), relaxed split-form ticket (opt-` | rocm | ? | - |
| - | [#8720](https://github.com/ROCm/aiter/pull/8720) `[FlyDSL] [gfx1250] Grouped MoE: expert lookup in one memory round trip (opt-in AITER_MOE_EXPERT_VEC)` | rocm | ? | - |
| - | [#8721](https://github.com/ROCm/aiter/pull/8721) `[Gluon] [gfx1250] Router + shared-expert decode kernel (wide, >48 rows): per-XCD weight prefetch, late counter` | perf,rocm | ? | - |
| - | [#8722](https://github.com/ROCm/aiter/pull/8722) `[Gluon] [gfx1250] Top-k / top-p sampling kernels: draft advance in the select epilogue, presence penalty in th` | perf,rocm | ? | - |
| - | [#8724](https://github.com/ROCm/aiter/pull/8724) `[FlyDSL] [gfx1250] grouped MoE: read the live GPU, not GPU_ARCHS` | rocm | ? | - |
| - | [#8730](https://github.com/ROCm/aiter/pull/8730) `[Config] [gfx1250] MiniMax-M3.1 TP1 routed MXFP4 MoE rows (1-512, 4096-32768 tokens)` | quant,rocm | ? | - |
| - | [#8737](https://github.com/ROCm/aiter/pull/8737) `[FlyDSL] Work around gfx1250 LDS-to-TDM store corruption` | risk,rocm | ? | - |
| - | [#8746](https://github.com/ROCm/aiter/pull/8746) `[Config] [Tune] Add gfx950 128-CU (MI350P) BF16 and a4w4 GEMM rows for Qwen3.8-Flash-Next` | perf,quant,rocm | ? | - |
| - | [#8747](https://github.com/ROCm/aiter/pull/8747) `[HIP] [JIT] gfx1250 markov_argmax_chain: K greedy steps of a low-rank Markov bias in one launch` | rocm | ? | - |
| - | [#8748](https://github.com/ROCm/aiter/pull/8748) `[ASM] add 64 bit address pointer support for FMHA BWD HD256` |  | ? | - |
| - | [#8753](https://github.com/ROCm/aiter/pull/8753) `[Bugfix] Keep non-float all-reduces off custom all-reduce` | infra | ? | - |
| - | [#8758](https://github.com/ROCm/aiter/pull/8758) `[FlyDSL] [MoE] MegaMoEV2: per-bucket small-input knobs for EP8 V4.1-Flash (48 experts a rank, on #8633)` | rocm | ? | - |
| - | [#8759](https://github.com/ROCm/aiter/pull/8759) `[FlyDSL] [MoE] MegaMoEV2: EP8 V4.1-Flash DSpark draft MoE on the small-input route, BF16 return on every draft` | rocm | ? | - |
| - | [#8782](https://github.com/ROCm/aiter/pull/8782) `Mha v4: name the per-batch key-length gate after key lengths, not varlen` |  | ? | - |
| - | [#8783](https://github.com/ROCm/aiter/pull/8783) `[HIP] fused_norm_rope_attn_rope_cast: reduce H64 two-way splits in-kernel (bitwise identical, T66 -2.4~-4.2 us` | perf,rocm | ? | - |
| - | [#8790](https://github.com/ROCm/aiter/pull/8790) `[MoE] Refresh the legacy dispatch golden for #7611's intermediate_pad` |  | ? | - |
| - | [#8795](https://github.com/ROCm/aiter/pull/8795) `bench: improve attn-res metrics and restore millisecond timing flags` | perf | ? | - |
| - | [#8796](https://github.com/ROCm/aiter/pull/8796) `[HIP] [QuickReduce] Rotate the two-shot send order per wave` | infra,rocm | ? | - |
| - | [#8806](https://github.com/ROCm/aiter/pull/8806) `[FlyDSL] [MoE] MegaMoEV2: fused large-input route at capacity 32768, rank as a kernel argument (stacked on #86` | perf,rocm | ? | - |
| - | [#8809](https://github.com/ROCm/aiter/pull/8809) `[ASM] [HIP] Fuse Q/O RoPE and quantization into gfx1250 MLA v4.1 A8W4` | perf,quant,rocm | ? | - |
| - | [#8820](https://github.com/ROCm/aiter/pull/8820) `[Config] Add MiMo-V2.6-Flash-MOPD FP8 a8w8 blockscale GEMM tunings for gfx950` | perf,quant,rocm | ? | - |
| - | [#8827](https://github.com/ROCm/aiter/pull/8827) `[dist] deferred MoE tail: a registered tail launch (GEMM2 in the all-reduce) and residual taps` |  | ? | - |
| - | [#8830](https://github.com/ROCm/aiter/pull/8830) `[Config] [gfx1250] Tune Kimi-K2 TP8 dense block FP8 GEMMs (mxfp8_128 bpreshuffle)` | perf,quant,rocm | ? | - |
| - | [#8832](https://github.com/ROCm/aiter/pull/8832) `[HIP] Fix cross-GPU flag polling in custom all-reduce` | bug,infra,rocm | ? | - |
| - | [#8839](https://github.com/ROCm/aiter/pull/8839) `[CK] [FlyDSL] AOT build: budget fork-pool workers by private memory; replay the stages side by side` | infra,rocm | ? | - |
| - | [#8840](https://github.com/ROCm/aiter/pull/8840) `[HIP] [FlyDSL] DSV4.1 decode: FlyDSL sqrtsoftplus router (E384 top-6 / E128 top-3) and Mega-MHC small-M launch` | rocm | ? | - |
| - | [#8841](https://github.com/ROCm/aiter/pull/8841) `[FlyDSL] AOT build: replay the stages side by side within one worker budget` | infra,rocm | ? | - |
| - | [#8849](https://github.com/ROCm/aiter/pull/8849) `[Triton/Gluon] gfx942 unified_attention: large-prefill configs for head 256/512 (Gemma-4)` | infra,rocm | ? | - |
| P1 | [#8852](https://github.com/ROCm/aiter/pull/8852) `[Triton/Gluon] [Bugfix] mla_gluon: add attn_sink once per sequence with several KV splits` | rocm | main | - |
| - | [#8859](https://github.com/ROCm/aiter/pull/8859) `[Triton/Gluon] gfx1250 96cu gemm_a16w16: GPT-OSS TP2 decode M 129..256` | rocm | ? | - |
| - | [#8862](https://github.com/ROCm/aiter/pull/8862) `[OPUS][Config] gfx1250 96cu bf16 GEMM: GPT-OSS TP2 LM head, M 33..256` | rocm | ? | - |
| - | [#8864](https://github.com/ROCm/aiter/pull/8864) `[JIT] [Bugfix] Add hipccl include path for libhipcxx` |  | ? | - |
| P1 | [#8871](https://github.com/ROCm/aiter/pull/8871) `[HIP] silu_and_mul_mxfp8: silu_and_mul with a group-32 MXFP8 output in module_activation (bit for bit silu_and` | quant,rocm | main | - |
| - | [#8875](https://github.com/ROCm/aiter/pull/8875) `[CI] [gfx1250] Drop the two MI450 P1 selectors that #8036 removed` | infra,rocm | ? | - |
| - | [#8877](https://github.com/ROCm/aiter/pull/8877) `[FlyDSL] [Perf] gfx950 stable decode top-k: index sort from 4096 keys, one-block on 8193..20000-wide planes, 3` | perf,rocm | ? | - |
| - | [#8878](https://github.com/ROCm/aiter/pull/8878) `[FlyDSL] MegaMoEV2 DeepSeek-V4.1-Flash: FP8 shared expert computed inside the MegaMoE kernels (shared_in), sta` | perf,quant,rocm | ? | - |
| - | [#8889](https://github.com/ROCm/aiter/pull/8889) `[FlyDSL] [gfx1250] MegaMoE S1F: packed A only where its stores fit storecnt` | rocm | ? | - |
| P1 | [#8897](https://github.com/ROCm/aiter/pull/8897) `[ASM] [gfx950] Fix a V-buffer race in the FP8 hd128 FMHA prefill kernels` | bug,perf,quant,risk,rocm | main | - |
| - | [#8902](https://github.com/ROCm/aiter/pull/8902) `[k3-455-dev] FlyDSL gfx1250 FP8 prefill FMHA: carry_state, persistent split-KV, inner-loop issue cuts` | quant,rocm | ? | - |
| - | [#8903](https://github.com/ROCm/aiter/pull/8903) `[k3-455-dev] FlyDSL gfx1250 gather_kv_b_proj: A-resident head-loop kernel, non-temporal stores, AOT` | perf,rocm | ? | - |
| - | [#8904](https://github.com/ROCm/aiter/pull/8904) `[k3-455-dev] Kimi-K3 gfx1250 grouped MoE: retune EP1 8192 / 16384 buckets` | perf,rocm | ? | - |
| - | [#8905](https://github.com/ROCm/aiter/pull/8905) `[CI] CI: auto-update split test times` | infra | ? | - |
| - | [#8908](https://github.com/ROCm/aiter/pull/8908) `[Config] Kimi-K3 gfx1250 grouped MoE: retune EP1 8192 / 16384 buckets` | perf,rocm | ? | - |
| - | [#8911](https://github.com/ROCm/aiter/pull/8911) `[FlyDSL] [AOT] Port the remaining AOT-replayed launchers to export_to_c` | rocm | ? | - |
| - | [#8912](https://github.com/ROCm/aiter/pull/8912) `[FlyDSL] [CI] Moev2 pr2` | infra,rocm | ? | - |
| - | [#8914](https://github.com/ROCm/aiter/pull/8914) `[FlyDSL] MiniMax-M3 MXFP4 prefill: arch and token-bound queries` | quant,rocm | ? | - |
| - | [#8915](https://github.com/ROCm/aiter/pull/8915) `[Config] [Perf] Use non-temporal B loads in twelve Kimi-K3 decode BF16 GEMM rows on gfx950` | perf,rocm | ? | - |
| - | [#8920](https://github.com/ROCm/aiter/pull/8920) `[FlyDSL] MegaMoEV2: SwiGLU-OAI GEMM1 activation` | rocm | ? | - |
| - | [#8925](https://github.com/ROCm/aiter/pull/8925) `[ASM] [HIP] Add mha gfx950 hd128 BF16 page-128 paged asm prefill` | rocm | ? | - |
| - | [#8926](https://github.com/ROCm/aiter/issues/8926) `[Bug] Missing third __syncthreads() in 2-stage all-reduce loop causes shared-memory WAR race across 4 kernels ` | bug,perf,risk | ? | - |
| - | [#8927](https://github.com/ROCm/aiter/pull/8927) `[Triton/Gluon] [Config] [gfx1250] Gluon A16W16 GEMM config for the MiniMax-M3.1 LM head (N=200064, K=6144)` | rocm | ? | - |
| - | [#8928](https://github.com/ROCm/aiter/pull/8928) `[Bugfix] fused_qk_rmsnorm_group_quant / inverse_rope_group_quant: pass E8M0 scales as uint8 so torch.compile w` | perf,quant | ? | - |
| - | [#8929](https://github.com/ROCm/aiter/pull/8929) `[FlyDSL] [Bugfix] Fix gfx950 FlyDSL HGEMM output offset overflow` | bug,risk,rocm | ? | - |
| - | [#8930](https://github.com/ROCm/aiter/pull/8930) `HSTU bwd: fix the lds race by retiring g1's dQ exchange write before the phase barrier` | bug,risk | ? | - |
| - | [#8931](https://github.com/ROCm/aiter/pull/8931) `[Triton/Gluon] Add support for 64bit pointer addresses in bwd_preprocess kernels` | perf,rocm | ? | - |
| - | [#8939](https://github.com/ROCm/aiter/pull/8939) `[FlyDSL] [CI] AOT cache: build a missed entry at launch, and say why it missed` | infra,perf,rocm | ? | - |
| - | [#8943](https://github.com/ROCm/aiter/pull/8943) `[Config] [gfx950] Llama-3.1-405B / Llama-3.3-70B TP8 lm_head BF16 (N16032, K16384 / K8192): FlyDSL rows to avo` | rocm | ? | - |
| - | [#8947](https://github.com/ROCm/aiter/pull/8947) `[Config] [Perf] MiniMax-M3.1-Flash tuned a8w8 block-scale GEMM rows on gfx950` | perf,quant,rocm | ? | - |
| - | [#8949](https://github.com/ROCm/aiter/pull/8949) `[HIP] [Fix] Provide __syncwarp() on ROCm 6.x` | bug,rocm | ? | - |
| - | [#8954](https://github.com/ROCm/aiter/pull/8954) `[Backport - 0.1.24] [JIT] [Bugfix] Add hipccl include path for libhipcxx` |  | ? | - |
| - | [#8956](https://github.com/ROCm/aiter/pull/8956) `[Backport - 0.1.28] [JIT] [Bugfix] Add hipccl include path for libhipcxx` |  | ? | - |
| - | [#8958](https://github.com/ROCm/aiter/issues/8958) `gemm_a16w16 raises on M=0 (empty batch); hangs DP-attention serving on gfx1250 after #8031` | bug,rocm | ? | - |
| - | [#8960](https://github.com/ROCm/aiter/pull/8960) `[GEMM] gemm_a16w16: return the empty result for M=0 before backend dispatch` |  | ? | - |
| - | [#8961](https://github.com/ROCm/aiter/pull/8961) `[Backport] [release/v0.1.22] [JIT] [Bugfix] Add hipccl include path for
  libhipcxx (ROCM-35101)` | infra,rocm | ? | - |
| - | [#8964](https://github.com/ROCm/aiter/pull/8964) `[Config] [Perf] MiniMax-M3.1-Flash: tuned a8w8 PTPC GEMM rows for decode shapes on gfx950` | perf,quant,rocm | ? | - |
| - | [#8966](https://github.com/ROCm/aiter/pull/8966) `Fix small legacy MoE bugs: block_size_M=0 on direct calls, test env r…` | bug | ? | - |
| - | [#8969](https://github.com/ROCm/aiter/pull/8969) `[HIP] [Bugfix] Add the missing LDS barrier in 2-stage all-reduce` | rocm | ? | - |
| - | [#8970](https://github.com/ROCm/aiter/pull/8970) `[Bugfix] Exclude PR authors from aiter-bot design routing` | rocm | ? | - |
| - | [#8971](https://github.com/ROCm/aiter/pull/8971) `[FlyDSL] AOT: fix 350P. replay one CU count per GEMM worker` | bug,rocm | ? | - |
| - | [#8974](https://github.com/ROCm/aiter/issues/8974) `[gfx950] ASM MoE stage-1 per-token kernels (`fmoe_stage1_bf16_pertoken{Fp8,Int8}_g1u1_*`) race: LDS prefetch o` | bug,perf,quant,risk,rocm | ? | - |
| - | [#8975](https://github.com/ROCm/aiter/pull/8975) `[HIP] [FlyDSL] [Perf] gfx950: 4-wave MXFP8 for DSv4.1 32x32 dense and batched wo_a GEMMs` | perf,quant,rocm | ? | - |
| - | [#8976](https://github.com/ROCm/aiter/pull/8976) `[Gluon][gfx1250] 3D decode attention: opt-in cache modifier for the K/V page loads` | perf,rocm | ? | - |
| - | [#8978](https://github.com/ROCm/aiter/pull/8978) `[K3][gfx1250] Bring c997 TP1 FP8 GEMM and exact-M tuning to k3-455-dev` | perf,quant,rocm | ? | - |
| - | [#8981](https://github.com/ROCm/aiter/pull/8981) `chore(review-bot): sync authorized.txt with TEAM_AITER and active aiter reviewers` | rocm | ? | - |
| - | [#8982](https://github.com/ROCm/aiter/pull/8982) `[FlyDSL][gfx1250] FP8 prefill FMHA: f32 row sum on every call (fix cached-prefix attention)` | bug,quant,rocm | ? | - |
| - | [#8983](https://github.com/ROCm/aiter/pull/8983) `[HIP] Optimize wide-pool H64 fused attention decode with KV32 and tail splitting on MI355X` | perf,rocm | ? | - |
| - | [#8985](https://github.com/ROCm/aiter/pull/8985) `[FlyDSL] optimize mega moe ep perf` | perf,rocm | ? | - |
| - | [#8990](https://github.com/ROCm/aiter/pull/8990) `[CK] [Bugfix] Filter oversized CK-Tile bpreshuffle tuning candidates` | perf | ? | - |
| - | [#8991](https://github.com/ROCm/aiter/pull/8991) `[CI] Gate AITER heavy PR CI on review approval` | infra,rocm | ? | - |
| - | [#8992](https://github.com/ROCm/aiter/pull/8992) `Return an empty result for M=0 in a16w8/a4w6/a6w4/a6w6/a8w4 GEMMs` | quant | ? | - |
| - | [#8993](https://github.com/ROCm/aiter/pull/8993) `[FlyDSL][gfx1250] FP8 prefill FMHA: no NaN from raw split parts under carry_state` | bug,quant,risk,rocm | ? | - |
| - | [#8996](https://github.com/ROCm/aiter/pull/8996) `Return an empty result for a zero batch/row count in batched GEMMs` |  | ? | - |
| - | [#8997](https://github.com/ROCm/aiter/pull/8997) `[FlyDSL] [gfx1250] MegaMoE S1F: per-XCC GEMM1 queues on IOD-placed W1 at decode tiles` | rocm | ? | - |
| - | [#8999](https://github.com/ROCm/aiter/pull/8999) `[FlyDSL] [CI] AOT cache: keep the export_to_c entries in FlyDSL's cache directory` | infra,perf,rocm | ? | - |
| - | [#9004](https://github.com/ROCm/aiter/pull/9004) `[HIP] Treat k <= 0 as disabled top-k in sampling ops` | infra,rocm | ? | - |
| - | [#9008](https://github.com/ROCm/aiter/pull/9008) `[CI] Restore weekly AITER releases` | infra,rocm | ? | - |
| - | [#9009](https://github.com/ROCm/aiter/pull/9009) `[CI] Avoid duplicate AITER release wheel builds` | infra,rocm | ? | - |
| - | [#9011](https://github.com/ROCm/aiter/pull/9011) `[HIP] Fix BF16 scatter reduction rounding on gfx942` | bug,rocm | ? | - |
| - | [#9013](https://github.com/ROCm/aiter/pull/9013) `[Backport - 0.1.30] [JIT] [Bugfix] Add hipccl include path for libhipcxx` |  | ? | - |
| - | [#9020](https://github.com/ROCm/aiter/pull/9020) `[Release v0.1.30] Bump FlyDSL to 0.5.3 for post1` | infra,rocm | ? | - |
| - | [#9023](https://github.com/ROCm/aiter/pull/9023) `[ASM] [HIP] gfx1250 mha bwd: XCD swizzle of the batch dqdkdv workgroups, dS barrier` | rocm | ? | - |
| - | [#9024](https://github.com/ROCm/aiter/pull/9024) `[CK] Fix legacy MoE tuner candidate generation` | bug,perf | ? | - |
| - | [#9026](https://github.com/ROCm/aiter/pull/9026) `[Triton/Gluon] FA dao_ai backward: use int64 strides only for tensors above 2**31 - 1 elements` | rocm | ? | - |
| - | [#9031](https://github.com/ROCm/aiter/pull/9031) `[Fix] mha_v4: pass None for a BF16 operand's own descale to the launch ops` | bug | ? | - |
| - | [#9037](https://github.com/ROCm/aiter/pull/9037) `[CI] Serve N parallel reviews with a runner pool` | infra | ? | - |
| P1 | [#9040](https://github.com/ROCm/aiter/pull/9040) `[FlyDSL] mxfp8 8-wave GEMM: cover the padded rows of preshuffled e8m0 scales` | quant,rocm | main | - |
| - | [#9041](https://github.com/ROCm/aiter/pull/9041) `[FlyDSL] MiniMax-M3.1 TP1: MXFP8 linear rows (8-wave, mxpsh and bmm) in the MiniMax-M3 table` | quant,rocm | ? | - |
| P0 | [#9042](https://github.com/ROCm/aiter/pull/9042) `[ASM] [Bugfix] Guard MoE stage1 LDS reuse and short-K prefetch` |  | main | - |
| - | [#9045](https://github.com/ROCm/aiter/pull/9045) `[Backport - 0.1.30] Fix gfx942 FlyDSL and ROCm 10.3 hipCCL for post2` | bug,rocm | ? | - |
| - | [#9052](https://github.com/ROCm/aiter/pull/9052) `[Config] [Perf] MiniMax-M3.1-Flash FlyDSL block-scale rows on gfx950` | perf,quant,rocm | ? | - |
| - | [#9054](https://github.com/ROCm/aiter/pull/9054) `[FlyDSL] [gfx1250] MiniMax-M3.1 C4: #8273's decode / skdec / full-M 1x32 kernels, full-M ks 3, DP-attention de` | perf,rocm | ? | - |
| - | [#9057](https://github.com/ROCm/aiter/pull/9057) `[CI] plugin: add read-only CLI for inspecting kernel providers` | infra,perf | ? | - |
| - | [#9058](https://github.com/ROCm/aiter/pull/9058) `[FlyDSL] [gfx1250] Split 32x16x128 f4 WMMA into two 16x16x128 on gfx1250-strict` | rocm | ? | - |
| - | [#9059](https://github.com/ROCm/aiter/pull/9059) `[HIP] [CK] [FlyDSL] [MoE] MXMOE GEMM1 _bf16q: round to bf16 before the fused MXFP4 quant, as the two-stage pat` | infra,perf,quant,rocm | ? | - |
| - | [#9066](https://github.com/ROCm/aiter/pull/9066) `[Triton/Gluon] [Config] gfx942 unified_attention: drop duplicate shuffled bf16 attn_2d rows` | infra,rocm | ? | - |
| - | [#9067](https://github.com/ROCm/aiter/pull/9067) `[ASM] [gfx950] Faster FP8 hd128 FMHA prefill kernels (two-phase sched…` | perf,quant,rocm | ? | - |
| - | [#9072](https://github.com/ROCm/aiter/pull/9072) `[ASM] [CI] [gfx1250] Skip B0-only ASM op tests on MI450 A0 instead of failing` | infra,rocm | ? | - |
| - | [#9073](https://github.com/ROCm/aiter/pull/9073) `[ASM] Improve performance for bwd fmha hd256` | perf | ? | - |
| - | [#9074](https://github.com/ROCm/aiter/pull/9074) `[FlyDSL] qkv chain: one counter set per (device, stream), as the split-K GEMM semaphore (fixes recapture exhau` | rocm | ? | - |
| - | [#9076](https://github.com/ROCm/aiter/pull/9076) `[HIP] [FlyDSL] DeepSeek-V4.1-Flash: MegaMoEV2 DSpark draft BF16 return and small-input route, EP8 / EP4 small-` | rocm | ? | - |
| - | [#9096](https://github.com/ROCm/aiter/pull/9096) `[k3-455-dev] Kimi-K3 c192 (MI455X): MegaMoE #7345 port + #8880, LM / DSpark draft head BF16 tuning, empty-row ` | bug,perf | ? | - |
| - | [#9097](https://github.com/ROCm/aiter/pull/9097) `[Triton/Gluon] FlashKDA: allow the pinned table upload inside a CUDA graph capture` | infra,nvidia,rocm | ? | - |
| - | [#9098](https://github.com/ROCm/aiter/pull/9098) `[Triton/Gluon] FA dao_ai backward: bound the int64 stride check in bytes, include ALiBi and descales` | rocm | ? | - |
| - | [#9104](https://github.com/ROCm/aiter/pull/9104) `[FlyDSL] [Perf] Compute relu as maximum in the FP4 MQA row-group logits kernel (Hyperloom)` | perf,quant,rocm | ? | - |
| - | [#9112](https://github.com/ROCm/aiter/pull/9112) `[gfx1250] Port K128 MXFP8 sweep and measured K3 dispatch to dev` | quant,rocm | ? | - |
| - | [#9118](https://github.com/ROCm/aiter/pull/9118) `[CI] Reuse heavy CI gate for GPU PR workflows` | infra | ? | - |
| - | [#9128](https://github.com/ROCm/aiter/pull/9128) `[Docs] Mark heavy CI gate update in PR welcome comment` | infra | ? | - |
| - | [#9129](https://github.com/ROCm/aiter/pull/9129) `[Hotfix] Align ReLU2 dispatch with legacy and refresh snapshots` |  | ? | - |
| - | [#9132](https://github.com/ROCm/aiter/pull/9132) `[CI] Add Aiter heavy CI aggregate status` | infra,rocm | ? | - |
| - | [#9140](https://github.com/ROCm/aiter/pull/9140) `[Fix] Correct an over-broad Relu2 exclusion from #9129, plus a differential.py gap` | bug | ? | - |
| - | [#9150](https://github.com/ROCm/aiter/issues/9150) `[ASM] gemm_a4w4 deterministic mode: split K with a fixed reduction order, to recover up to 1.29x at small M` | quant | ? | - |
| P1 | [#9151](https://github.com/ROCm/aiter/issues/9151) `[ASM] gfx950 f4gemm 256x256 / 128x512 / 192x256 / 224x256 BpreShuffle kernels store the whole last N tile: wro` | perf,risk,rocm | ? | - |
| P1 | [#9152](https://github.com/ROCm/aiter/issues/9152) `[Config] gfx950 a4w4 tuned rows for N=7168 K=2048 (M 2048..20480) name CK kernels 1.31-1.47x slower than the a` | perf,quant,rocm | ? | - |
| - | [#9154](https://github.com/ROCm/aiter/pull/9154) `[CI] Fix Aiter Heavy CI Status PR lookup` | bug,infra,rocm | ? | - |
| - | [#9190](https://github.com/ROCm/aiter/pull/9190) `[FlyDSL] [CI] [gfx1250] Stop requiring AOT coverage in the grouped MoE unit tests` | infra,rocm | ? | - |
| - | [#9195](https://github.com/ROCm/aiter/issues/9195) `[Triton/Gluon][CI] FlashKDA pinned allocation fails during graph capture on MI35X` | infra,rocm | ? | - |
| - | [#9197](https://github.com/ROCm/aiter/pull/9197) `[CI] Fix Aiter Heavy CI Status duplicate run handling` | bug,infra,rocm | ? | - |
| - | [#9201](https://github.com/ROCm/aiter/pull/9201) `review-bot: read WORK out of a binary fetch log, retry a stalled or truncated watchdog read, size the agent ti` | risk | ? | - |
| - | [#9202](https://github.com/ROCm/aiter/pull/9202) `[CI] Skip torchrun CLI test in Multi-GPU suite; auto-label multigpu PRs` | infra | ? | - |
| - | [#9216](https://github.com/ROCm/aiter/pull/9216) `[CI] Prevent empty Aiter gate runs from satisfying heavy CI` | infra,rocm | ? | - |

### aiter — Open / submitted (266 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| - | [#8788](https://github.com/ROCm/aiter/pull/8788) `[Triton/Gluon] [Config] Add gfx1100 gemm_a16w16_gated DEFAULT.json` | rocm | ? | - |
| - | [#8789](https://github.com/ROCm/aiter/pull/8789) `[Triton/Gluon] [Config] Add gfx1100 batched_gemm_a16w16 DEFAULT.json` | rocm | ? | - |
| - | [#8791](https://github.com/ROCm/aiter/pull/8791) `[Triton/Gluon] [gfx942] GDN chunk_o opt_vk: default tile for 80-CU parts` | infra,rocm | ? | - |
| - | [#8792](https://github.com/ROCm/aiter/pull/8792) `[FlyDSL] [gfx942] Fused GDN decode and MTP verify with an fp32 SSM state` | infra,perf,rocm | ? | - |
| P0 | [#8797](https://github.com/ROCm/aiter/issues/8797) `[Issue]: fused_moe stage 2 adds the top-k expert outputs with atomics: output is not repeatable for topk >= 3 ` | perf,quant,rocm | ? | - |
| - | [#8798](https://github.com/ROCm/aiter/pull/8798) `[Triton/Gluon] [Config] Add gfx1100 gemm_a8w8 DEFAULT.json` | quant,rocm | ? | - |
| - | [#8799](https://github.com/ROCm/aiter/pull/8799) `[Config] [Perf] Qwen3.8-Flash-Next FP8 gfx950: tuned MoE (513 experts, top-11) and BF16 router / in_proj rows` | perf,quant,rocm | ? | - |
| - | [#8800](https://github.com/ROCm/aiter/pull/8800) `[Triton/Gluon] [Fix] Sol-Attn: back pooled E8M0 K scales with lookahead rows` | bug,quant,rocm | ? | - |
| - | [#8801](https://github.com/ROCm/aiter/pull/8801) `[HIP] [Fix] MHAv4: refuse pooled K scales in 64x64 MXFP8 Sol-Attn` | bug,perf,quant,rocm | ? | - |
| - | [#8803](https://github.com/ROCm/aiter/pull/8803) `[Triton/Gluon] [Config] Add gfx1100 gemm_a8w8_preshuffled DEFAULT.json` | quant,rocm | ? | - |
| - | [#8804](https://github.com/ROCm/aiter/pull/8804) `[FlyDSL] [gfx942] GDN prefill front: conv + split + q/k L2 norm in one launch` | infra,rocm | ? | - |
| P1 | [#8808](https://github.com/ROCm/aiter/issues/8808) `[Issue]: mla_prefill_ps_asm_fwd (gfx950, qh192/vh128 causal) writes different partial results for identical in` | rocm | ? | - |
| - | [#8810](https://github.com/ROCm/aiter/pull/8810) `[HIP] [Bugfix] mrope cache-quant: stop GPT-J cos/sin loads reading past positions` | perf,quant,rocm | ? | - |
| - | [#8811](https://github.com/ROCm/aiter/pull/8811) `[Triton/Gluon] MHA v4: quantize strided BSHD views in the Triton per-tensor and V quantizers` | quant,rocm | ? | - |
| - | [#8815](https://github.com/ROCm/aiter/pull/8815) `[HIP] MHA v4: read strided BSHD rows in the HIP quantizers and accept packed QKV crops` | quant,rocm | ? | - |
| - | [#8817](https://github.com/ROCm/aiter/pull/8817) `[FlyDSL] gfx1250 MiniMax-M3 decode indexer over the NVFP4 index cache: flat-plan scorer + top-k` | perf,quant,rocm | ? | - |
| - | [#8818](https://github.com/ROCm/aiter/pull/8818) `[HIP] [Bugfix] Never launch a split-K bf16 asm GEMM kernel on one K block or without a semaphore (#5781)` | perf,rocm | ? | - |
| - | [#8819](https://github.com/ROCm/aiter/pull/8819) `[FlyDSL] [Perf] gfx1250 NVFP4 sparse prefill v3 kernel: tile rows over waves, 1.69x on M3.1 prefill` | perf,quant,rocm | ? | - |
| - | [#8822](https://github.com/ROCm/aiter/pull/8822) `[CI] [Misc] Log GEMM tuned-config misses once per N/K unless AITER_LOG_TUNED_CONFIG=1` | infra,perf,rocm | ? | - |
| - | [#8823](https://github.com/ROCm/aiter/pull/8823) `[HIP] [CI] [JIT] [Bugfix] gemm_a16w16: select the ASM kernel only on arches that ship bf16gemm kernels` | infra,perf,rocm | ? | - |
| - | [#8824](https://github.com/ROCm/aiter/pull/8824) `[Tune][MoE] gfx1250 grouped tuner: search both GEMMs' knobs, time the row it writes` | perf,rocm | ? | - |
| - | [#8825](https://github.com/ROCm/aiter/pull/8825) `[CK] [CI] [Feature] a4w4 blockscale tuner: add --libtype backend selection` | infra,perf,quant | ? | - |
| - | [#8826](https://github.com/ROCm/aiter/pull/8826) `[OPUS] [Bugfix] Mask the K tail of A and B in gfx950 a16w16 pipelines (partial K, kid 30)` | rocm | ? | - |
| - | [#8828](https://github.com/ROCm/aiter/pull/8828) `[Triton/Gluon] [Config] Add gfx1100 fused_sigmoid_mul DEFAULT.json` | perf,rocm | ? | - |
| - | [#8829](https://github.com/ROCm/aiter/pull/8829) `[FlyDSL] [MoE] Read the stage2 FP8 row table also for AITER_MXFP4_INTERMEDIATE=1` | quant,rocm | ? | - |
| - | [#8833](https://github.com/ROCm/aiter/pull/8833) `[HIP] [Bugfix] gated RMSNorm FP8 per-token quant: reduce the token amax over the hardware wave size` | quant,rocm | ? | - |
| - | [#8834](https://github.com/ROCm/aiter/pull/8834) `[HIP] [OPUS] [JIT] [Bugfix] Fall back when a tuned row names an OPUS kid the loaded module lacks` | perf,rocm | ? | - |
| - | [#8835](https://github.com/ROCm/aiter/pull/8835) `[Kernel] Add gfx1151 FlyDSL dense MXFP4 W4A16 GEMM` | perf,quant,rocm | ? | - |
| - | [#8836](https://github.com/ROCm/aiter/pull/8836) `[Triton/Gluon] [Config] Add gfx1100 fused_indexed_gated_residual DEFAULT.json` | perf,rocm | ? | - |
| - | [#8837](https://github.com/ROCm/aiter/pull/8837) `[Config] Add gfx942 Qwen3-14B-FP8 a8w8 blockscale bpreshuffle decode rows` | quant,rocm | ? | - |
| - | [#8842](https://github.com/ROCm/aiter/pull/8842) `[FlyDSL] Fix >2 GiB and >4 GiB KV cache addressing in gfx950 fp8_paged_mqa_logits` | bug,perf,rocm | ? | - |
| - | [#8843](https://github.com/ROCm/aiter/pull/8843) `[Triton/Gluon] [Config] Add gfx1100 batched_gemm_a8w8_a_per_token_group_prequant_w_per_batched_tensor_quant DE` | quant,rocm | ? | - |
| - | [#8845](https://github.com/ROCm/aiter/pull/8845) `[Triton/Gluon] [Config] Add gfx1100 batched_gemm_a8w8 prequant y_per_token_quant DEFAULT.json` | quant,rocm | ? | - |
| - | [#8846](https://github.com/ROCm/aiter/pull/8846) `[Triton/Gluon] [Config] Add gfx1100 sparse_mla_dsv4_train DEFAULT.json` | rocm | ? | - |
| - | [#8847](https://github.com/ROCm/aiter/pull/8847) `[ASM] [Bugfix] a4w4: skip f4gemm kernels wrong at a partial N tile (full_n_tile table flag)` | perf,quant | ? | - |
| - | [#8848](https://github.com/ROCm/aiter/pull/8848) `[Triton/Gluon] [Config] Add gfx1100 mla_decode launch values (BF16 KV)` | rocm | ? | - |
| - | [#8850](https://github.com/ROCm/aiter/pull/8850) `[FlyDSL] gfx942 FP8 MoE: keep the build directory out of the prefill kernel's IR` | infra,perf,quant,rocm | ? | - |
| - | [#8851](https://github.com/ROCm/aiter/pull/8851) `[FlyDSL] TP2 multi-relay (K=1..3) and TP4 sender-owned xGMI relay` | rocm | ? | - |
| - | [#8854](https://github.com/ROCm/aiter/pull/8854) `[Triton] [Config] Add gfx1100 gemm_a16w16_persistent DEFAULT.json` | rocm | ? | - |
| - | [#8855](https://github.com/ROCm/aiter/pull/8855) `[HIP] [Bugfix] grouped_topk: score and mask every expert of a group` | rocm | ? | - |
| - | [#8856](https://github.com/ROCm/aiter/pull/8856) `[Triton] [Config] Add gfx1100 fused_reduce_add_rmsnorm DEFAULT.json` | perf,rocm | ? | - |
| - | [#8857](https://github.com/ROCm/aiter/pull/8857) `[Tune] [Bugfix] --run_config <tuned_csv> runs without the default untuned CSV` | perf | ? | - |
| - | [#8858](https://github.com/ROCm/aiter/pull/8858) `[Triton/Gluon] gfx1250 KDA decode updates` | rocm | ? | - |
| - | [#8860](https://github.com/ROCm/aiter/pull/8860) `[Triton] [Config] Add gfx1100 grouped GEMM (gmm / ptgmm / nptgmm) DEFAULT.json` | rocm | ? | - |
| - | [#8861](https://github.com/ROCm/aiter/pull/8861) `[Triton] [Config] Add gfx1100 SonicMoE (sonicmoe_bf16) DEFAULT.json` | rocm | ? | - |
| - | [#8863](https://github.com/ROCm/aiter/pull/8863) `[Triton/Gluon] [GFX12] Add a gfx1250 Gluon AttnRes path` | rocm | ? | - |
| - | [#8865](https://github.com/ROCm/aiter/pull/8865) `[Test] Seed test_grouped_topk inputs in test_moeTopkSoftmax` |  | ? | - |
| - | [#8866](https://github.com/ROCm/aiter/pull/8866) `[Triton] [Config] Add gfx1100 extend_attention DEFAULT.json` | rocm | ? | - |
| P1 | [#8867](https://github.com/ROCm/aiter/pull/8867) `[Config] [MoE] Qwen3.8-Flash-Next MXFP4: FlyDSL rows at M=32768 for inter_dim 384/256/640` | quant,rocm | main | - |
| - | [#8868](https://github.com/ROCm/aiter/pull/8868) `[FlyDSL] gfx11 paged attention (unified_attention form): prefill and split-KV decode kernels` | perf,rocm | ? | - |
| - | [#8869](https://github.com/ROCm/aiter/pull/8869) `[Triton/Gluon] [Bugfix] mla_gluon: write o and lse for an empty sequence with one KV split` | rocm | ? | - |
| - | [#8872](https://github.com/ROCm/aiter/pull/8872) `[Triton] [Config] Add gfx1100 mla_decode_rope DEFAULT.json` | rocm | ? | - |
| - | [#8873](https://github.com/ROCm/aiter/pull/8873) `[Triton/Gluon] Optimize GFX1250 A4W4 MoE` | perf,quant,rocm | ? | - |
| - | [#8874](https://github.com/ROCm/aiter/pull/8874) `[JIT] Specify target arch to CK blob generator` |  | ? | - |
| - | [#8876](https://github.com/ROCm/aiter/pull/8876) `[MoE] Use the full-chip tuned rows for MoE v2 on compute partitions` | perf,rocm | ? | - |
| - | [#8880](https://github.com/ROCm/aiter/pull/8880) `[FlyDSL] [gfx1250] MegaMoE compact plan: re-seal the hist row head from each issuing wave before its TDM store` | rocm | ? | - |
| - | [#8882](https://github.com/ROCm/aiter/pull/8882) `[Triton] [Config] Add gfx1100 gemm_afp4wfp4 config and enable the software-emulated FP4 path on gfx1100` | quant,rocm | ? | - |
| - | [#8883](https://github.com/ROCm/aiter/pull/8883) `[Triton/Gluon] [Perf] [gfx1250] unified attention: two-KV-head split-KV decode producer (GQA 8, head 64)` | perf,rocm | ? | - |
| - | [#8884](https://github.com/ROCm/aiter/pull/8884) `[Triton/Gluon] [Perf] [gfx1250] unified attention 3D decode: KV-head-major grid from the attn_3d table` | perf,rocm | ? | - |
| - | [#8885](https://github.com/ROCm/aiter/pull/8885) `[Triton/Gluon] [Perf] [gfx1250] unified attention 3D decode: hoist the K/V page offsets` | perf,rocm | ? | - |
| - | [#8886](https://github.com/ROCm/aiter/pull/8886) `[OPUS] [JIT] [Feature] Add fp8-folded A8W8 GEMM for gfx1201` | quant,rocm | ? | - |
| - | [#8887](https://github.com/ROCm/aiter/pull/8887) `[Triton/Gluon] attn_res benchmark: separate timing and reporting improvements` | perf,rocm | ? | - |
| - | [#8888](https://github.com/ROCm/aiter/pull/8888) `[Triton] [Config] Add gfx1100 fused_gemm_a16w16_mul_add config and read the fused family on gfx1100` | perf,rocm | ? | - |
| - | [#8890](https://github.com/ROCm/aiter/issues/8890) `[Bug][gfx942][fmha_v3_bwd] Missing s_waitcnt lgkmcnt(0) between ds_read_b32 and buffer_store_dword in all 24 b` | perf,rocm | ? | - |
| - | [#8891](https://github.com/ROCm/aiter/issues/8891) `[Bug][gfx942][fmha_v4_fwd] Missing vmcnt(0) on 0-KV-block path into label_anti_drain0_shared causes VMEM RAW/W` | bug,perf,quant,risk,rocm | ? | - |
| - | [#8892](https://github.com/ROCm/aiter/issues/8892) `[Bug][gfx942][fmoe] Off-by-one VGPR allocation collision on v44 causes unawaited VMEM->VALU WAW race in 88 192` | bug,perf,risk,rocm | ? | - |
| - | [#8893](https://github.com/ROCm/aiter/issues/8893) `[Bug][gfx942] Missing software s_nop wait states for VALU->SGPR->VMEM (allreduce_*_N8192), VGPR->DPP & MFMA->V` | rocm | ? | - |
| - | [#8894](https://github.com/ROCm/aiter/issues/8894) `[Bug][gfx942][fmoe] Hardcoded 0x1100 kernel_code_entry_byte_offset in 2 16x128_*_pf3.co .kd descriptors violat` | perf,rocm | ? | - |
| P1 | [#8895](https://github.com/ROCm/aiter/pull/8895) `[FlyDSL] [MoE] [Perf] Decode-only 128-block-scale MoE backend for GLM-5.3` | perf,quant,rocm | main | - |
| P1 | [#8896](https://github.com/ROCm/aiter/pull/8896) `[FlyDSL] [MoE] [Perf] Add the fp8 32x32-block MoE layer` | perf,quant,rocm | main | - |
| - | [#8898](https://github.com/ROCm/aiter/pull/8898) `[ASM] [Bugfix] gemm_a4w4: opt-in batch-invariant mode` | quant | ? | - |
| - | [#8899](https://github.com/ROCm/aiter/pull/8899) `[HIP] [MC] gfx1250 Lamport AR + RMSNorm: any hidden size that is a multiple of 8` | infra,rocm | ? | - |
| - | [#8900](https://github.com/ROCm/aiter/pull/8900) `[CK] [Tune] [Bugfix] a4w4: whole CK N tiles only, CK rows illegal or missing fall back to ASM (stacked on #884` | perf,quant | ? | - |
| - | [#8901](https://github.com/ROCm/aiter/issues/8901) `[Issue]: gemm_a4w4 on gfx950 gives a row different bits depending on M` | quant,rocm | ? | - |
| - | [#8906](https://github.com/ROCm/aiter/pull/8906) `[FlyDSL] [gfx1250] FP8 prefill FMHA: carry_state, persistent split-KV, inner-loop issue cuts` | quant,rocm | ? | - |
| - | [#8907](https://github.com/ROCm/aiter/pull/8907) `[FlyDSL] [gfx1250] gather_kv_b_proj: A-resident head-loop kernel, non-temporal stores, AOT` | perf,rocm | ? | - |
| - | [#8909](https://github.com/ROCm/aiter/pull/8909) `[Triton/Gluon] attn_res_gate gfx1250: chunked rows, prefetched and persistent TDM kernels` | perf,rocm | ? | - |
| - | [#8910](https://github.com/ROCm/aiter/pull/8910) `[FlyDSL] [Bugfix] pa_decode: order the first tile's V page-id reads before the restage` | rocm | ? | - |
| - | [#8913](https://github.com/ROCm/aiter/pull/8913) `[HIP] [CK] [OPUS] [Perf] MoE stage2: persist-es layout GEMM2 as the _es tune variant` | perf,rocm | ? | - |
| - | [#8919](https://github.com/ROCm/aiter/pull/8919) `[Test] Config collision guard: check every runtime-registered config family` |  | ? | - |
| - | [#8921](https://github.com/ROCm/aiter/pull/8921) `[FlyDSL] MegaMoEV2: MiniMax-M3.1 EP4 layout on the fused small-input route` | perf,rocm | ? | - |
| - | [#8922](https://github.com/ROCm/aiter/pull/8922) `[FlyDSL] MegaMoEV2: combine_wire option that every route honours` | rocm | ? | - |
| - | [#8924](https://github.com/ROCm/aiter/pull/8924) `[Triton/Gluon] fused_indexed_gated_residual: make column blocks the fastest grid index` | perf,rocm | ? | - |
| - | [#8932](https://github.com/ROCm/aiter/pull/8932) `[Config] Tune gfx950 Kimi BF16 GEMM at M16384` | perf,rocm | ? | - |
| - | [#8933](https://github.com/ROCm/aiter/issues/8933) `[FlyDSL] INT8 4-wave GEMM: the bias as its own operand` | quant,rocm | ? | - |
| - | [#8934](https://github.com/ROCm/aiter/issues/8934) `[FlyDSL] One 128-point Hadamard transform for the Q/K prep, the attention A2A and rot_quant` | quant,rocm | ? | - |
| - | [#8935](https://github.com/ROCm/aiter/pull/8935) `[Triton/Gluon] [Config] Add gfx1100 gemm_a16w16_atomic configs` | rocm | ? | - |
| - | [#8936](https://github.com/ROCm/aiter/pull/8936) `[MoE] gfx942: enable end-to-end MXFP4 a16w4 MoE via FlyDSL` | quant,rocm | ? | - |
| - | [#8942](https://github.com/ROCm/aiter/pull/8942) `[FlyDSL] MXFP6 grouped MoE (W6A6 / W6A8) for gfx950` | quant,rocm | ? | - |
| - | [#8944](https://github.com/ROCm/aiter/pull/8944) `[Config] [Perf] gfx942: MiniMax-M3.1-Flash a8w8_blockscale TP4 tuned GEMM rows` | perf,quant,rocm | ? | - |
| P0 | [#8945](https://github.com/ROCm/aiter/pull/8945) `[CI] [MoE] [Bugfix] CK-Tile split-k stage 1: trim only up's intermediate padding on the standard [gate \| up] l` | infra | main | - |
| - | [#8946](https://github.com/ROCm/aiter/pull/8946) `[FlyDSL] [MoE] MegaMoEV2 large_m: GEMM2 in GEMM1 completion order under skewed routing` | infra,rocm | ? | - |
| - | [#8948](https://github.com/ROCm/aiter/pull/8948) `[CI] PR self-review: read check runs past the first page` | infra | ? | - |
| - | [#8950](https://github.com/ROCm/aiter/pull/8950) `[HIP] [OPUS] [Kernels] Fix clang<20 BF16 value conversions across HIP kernels` | bug,perf,rocm | ? | - |
| - | [#8952](https://github.com/ROCm/aiter/pull/8952) `[Triton/Gluon] gfx942 unified_attention: configs for head 64 GQA 8 long windows and head 256/512 prefill` | infra,rocm | ? | - |
| - | [#8953](https://github.com/ROCm/aiter/pull/8953) `[Config] [Perf] [AMD] Add Gemma 4 26B padded BF16 CK MoE tuning on gfx942` | perf,rocm | ? | - |
| - | [#8955](https://github.com/ROCm/aiter/pull/8955) `[Backport] [JIT] [Bugfix] Add hipccl include path for libhipcxx (SGLang v0.5.21 / ROCM-35101)` | rocm | ? | - |
| - | [#8957](https://github.com/ROCm/aiter/pull/8957) `[Triton/Gluon] [Feature] Sol tilt: build the e4m3 planes in either e4m3 flavor` | infra,quant,rocm | ? | - |
| - | [#8959](https://github.com/ROCm/aiter/pull/8959) `[ASM] [Feature] MHA v4: low-rank pooled value tilt on the gfx942 Sol rows` | rocm | ? | - |
| P1 | [#8963](https://github.com/ROCm/aiter/pull/8963) `[Triton/Gluon] [Perf] Paged MQA persistent schedule: keep a K range's next_n rows on one XCD` | perf,rocm | main | - |
| - | [#8965](https://github.com/ROCm/aiter/pull/8965) `[FlyDSL] [MoE] [Perf] Skip the sorted-layout padding in the MXFP4 GEMM2 prefill` | perf,quant,rocm | ? | - |
| - | [#8967](https://github.com/ROCm/aiter/pull/8967) `[CK] [Bugfix] Key the A8W8 tuned lookup by weight dtype` | perf,quant | ? | - |
| P1 | [#8968](https://github.com/ROCm/aiter/pull/8968) `[HIP] QuickReduce reduce-scatter: support 8 ranks and ragged input` | infra,rocm | main | - |
| - | [#8972](https://github.com/ROCm/aiter/pull/8972) `[Triton/Gluon] [Config] Tune gfx1100 pa_decode launch and dispatch` | perf,rocm | ? | - |
| - | [#8973](https://github.com/ROCm/aiter/pull/8973) `[HIP] [OPUS] Qr reduce scatter route fold` | rocm | ? | - |
| - | [#8977](https://github.com/ROCm/aiter/pull/8977) `[Triton/Gluon] [Config] Re-select the gfx1100 fav3_sage table on the video-DiT shapes` | rocm | ? | - |
| - | [#8979](https://github.com/ROCm/aiter/pull/8979) `[Triton/Gluon] RMSNorm backward: compute dx without rsigma and skip dgamma for a frozen weight` | infra,rocm | ? | - |
| - | [#8980](https://github.com/ROCm/aiter/pull/8980) `[Triton/Gluon] AdaLN: add a LayerNorm mode and a backward to fused_rmsnorm_indexed_adaln` | infra,perf,rocm | ? | - |
| - | [#8984](https://github.com/ROCm/aiter/issues/8984) `[Tracking] Zero-size GEMM inputs (M=0/N=0) across AITER: empty = no-op, never hang` | bug,rocm | ? | - |
| - | [#8987](https://github.com/ROCm/aiter/pull/8987) `[Triton/Gluon] [Config] Tune gfx1100 unified_attention configs` | perf,rocm | ? | - |
| - | [#8988](https://github.com/ROCm/aiter/issues/8988) `[Aiter Test] Low-confidence culprit candidate fa69a39e53: [OPUS] [Bugfix] Fix LDS race in gfx942 A8W8 blocksca` | bug,quant,risk,rocm | ? | - |
| - | [#8989](https://github.com/ROCm/aiter/pull/8989) `[FlyDSL] [MoE] MegaMoEV2 large_m: pre-reduce the combine per (token, destination rank) (opt-in)` | rocm | ? | - |
| - | [#8995](https://github.com/ROCm/aiter/pull/8995) `Return an empty result for M=0 in the a8w8 GEMM family` | infra,quant | ? | - |
| - | [#8998](https://github.com/ROCm/aiter/pull/8998) `Return an empty result for a zero token count in MoE entry points` |  | ? | - |
| - | [#9001](https://github.com/ROCm/aiter/pull/9001) `[Triton/Gluon] RoPE cached sbhd forward: share cos and sin over heads, GPT-J without a shuffle` | infra,rocm | ? | - |
| - | [#9005](https://github.com/ROCm/aiter/pull/9005) `[ROCm][Perf] gfx942 prefill launch configs for hd512/hd256 unified attention (port aiter#8849, or the same ban` | perf,rocm | ? | - |
| - | [#9006](https://github.com/ROCm/aiter/pull/9006) `[FlyDSL] MegaMoE: m_tile() returns the M-tile a forward call uses (V2 and gfx1250)` | rocm | ? | - |
| - | [#9007](https://github.com/ROCm/aiter/pull/9007) `[Triton/Gluon] [Bugfix] Mask padded heads in the RoPE 2c equal-head kernels` | perf,rocm | ? | - |
| - | [#9010](https://github.com/ROCm/aiter/pull/9010) `[gfx1250][MegaMoE] bench_mega_moe: stage-1 / total overlap rates, S1F…` | perf,rocm | ? | - |
| - | [#9012](https://github.com/ROCm/aiter/issues/9012) `sparse_pa_nvfp4_decode in-kernel top-16 select: bound the tied-score exact fallback (465-1321 us vs 11-20 us)` | perf,quant | ? | - |
| - | [#9014](https://github.com/ROCm/aiter/pull/9014) `[Triton/Gluon] [Config] [gfx1201] Add missing gemm_a16w16/DEFAULT.json config` | rocm | ? | - |
| - | [#9015](https://github.com/ROCm/aiter/pull/9015) `[Triton/Gluon] [Attention][gfx1201] Add config-driven 2D/3D decode crossover gate in unified_attention` | rocm | ? | - |
| - | [#9016](https://github.com/ROCm/aiter/pull/9016) `[Triton/Gluon] [gfx1201] Add D_LEQ_256 decode buckets and tune kv_split in unified_attention/DEFAULT.json` | perf,rocm | ? | - |
| - | [#9017](https://github.com/ROCm/aiter/pull/9017) `[Triton/Gluon] [Conv][gfx1201] Load causal_conv1d_update_single_token config via get_conv_config() with gfx120` | infra,perf,rocm | ? | - |
| - | [#9018](https://github.com/ROCm/aiter/pull/9018) `[Triton/Gluon] [Config] [gfx1201] Add tuned gemm_a8w8 configs for Qwen3.5-9B shapes (incl. ATOM N=12352)` | perf,quant,rocm | ? | - |
| - | [#9019](https://github.com/ROCm/aiter/pull/9019) `Compare fp8 GEMM tolerance rules on identical kernel outputs: fixed, K-aware and derived` | perf,quant | ? | - |
| - | [#9021](https://github.com/ROCm/aiter/pull/9021) `[Triton/Gluon] [Perf] gfx1250 unified attention: token-blocked NVFP4 V cache` | perf,quant,rocm | ? | - |
| - | [#9022](https://github.com/ROCm/aiter/pull/9022) `[HIP] Add check for has_sink when decide V3 FWD attn eligibility` | rocm | ? | - |
| - | [#9025](https://github.com/ROCm/aiter/pull/9025) `[ASM] [HIP] [Perf] Fuse output inverse RoPE + MXFP8 quant into gfx1250 MLA v4 sparse prefill` | perf,quant,rocm | ? | - |
| - | [#9027](https://github.com/ROCm/aiter/pull/9027) `[Triton/Gluon] [MHA] bench_mha: time the backward with do_bench on PyTorch < 2.13` | perf,rocm | ? | - |
| P1 | [#9028](https://github.com/ROCm/aiter/pull/9028) `[FlyDSL] sparse_mla_fwd: route rope-free prefill to an 8-wave ping-pong kernel on gfx942` | infra,perf,rocm | main | - |
| - | [#9029](https://github.com/ROCm/aiter/pull/9029) `[HIP] [JIT] Build on ROCm 6.x: read the PCI chip id from KFD before ROCm 7` | infra,rocm | ? | - |
| - | [#9030](https://github.com/ROCm/aiter/pull/9030) `[FlyDSL] [CI] [MoE] [Bugfix] MegaMoE TP big-M: reject a MORI bitcode without the SDMA device functions before ` | infra,rocm | ? | - |
| - | [#9033](https://github.com/ROCm/aiter/pull/9033) `[Triton/Gluon] [Config] Retune the gfx1100 gemm_a16w16 per-shape configs` | perf,rocm | ? | - |
| - | [#9034](https://github.com/ROCm/aiter/pull/9034) `[Triton/Gluon] [Config] Retune the gfx1100 gemm_a16w4 per-shape configs` | perf,quant,rocm | ? | - |
| - | [#9035](https://github.com/ROCm/aiter/pull/9035) `[Triton/Gluon] [Config] Tune the gfx1100 conv2d configs` | perf,rocm | ? | - |
| - | [#9036](https://github.com/ROCm/aiter/pull/9036) `[ROCm][Perf] Integrate iter-05-mi350p-fmoe-tuned-rows into the plugin` | perf,rocm | ? | - |
| - | [#9038](https://github.com/ROCm/aiter/pull/9038) `kimi-k31 pd megamoe ep` |  | ? | - |
| - | [#9039](https://github.com/ROCm/aiter/pull/9039) `[CI] Add a ROCm hipCCL compile smoke test` | infra,rocm | ? | - |
| - | [#9043](https://github.com/ROCm/aiter/pull/9043) `[HIP] gfx1201 Sage attention: hand-scheduled core kernel in HIP (stacked on #6390)` | perf,rocm | ? | - |
| - | [#9044](https://github.com/ROCm/aiter/pull/9044) `[Triton/Gluon] Reduce the tuning search space` | perf,rocm | ? | - |
| - | [#9046](https://github.com/ROCm/aiter/pull/9046) `topk_select: enable gfx1100` | rocm | ? | - |
| - | [#9047](https://github.com/ROCm/aiter/pull/9047) `[FlyDSL] Add FP8 shared experts to gfx1250 MegaMoE` | quant,rocm | ? | - |
| P1 | [#9048](https://github.com/ROCm/aiter/pull/9048) `[Triton/Gluon] MoE: Gluon kernels for 1- and 2-token DeepSeek-V4-Pro a8w4 MXFP4 fused_moe (gfx950)` | perf,quant,rocm | main | - |
| - | [#9050](https://github.com/ROCm/aiter/pull/9050) `[ASM] [HIP] [JIT] [gfx1250] Add Muse Spark FP8 paged attention asm (pa_muse_fp8_asm)` | quant,rocm | ? | - |
| - | [#9051](https://github.com/ROCm/aiter/pull/9051) `[Triton/Gluon] gfx950: small-M Gluon gemm_a16w16 kernel for the DeepSeek-V4-Pro decode GEMMs (K=7168)` | perf,rocm | ? | - |
| - | [#9053](https://github.com/ROCm/aiter/pull/9053) `[FlyDSL] [gfx1250] 1x32 full-M: 3-rank K split; MiniMax-M3 DP-attention decode rows` | rocm | ? | - |
| - | [#9056](https://github.com/ROCm/aiter/pull/9056) `[ROCm][Perf] Global hd512 decode attention on gfx942: XCD-aware program mapping in AITER kernel_unified_attent` | perf,rocm | ? | - |
| - | [#9060](https://github.com/ROCm/aiter/pull/9060) `[Config] MiniMax-M3 / M3.1 TP1: MXFP4 MoE prefill rows (128 experts, top-4, inter 3072)` | quant | ? | - |
| - | [#9068](https://github.com/ROCm/aiter/pull/9068) `[Triton/Gluon] Add fused cluster split-K for gfx1250 A16W16 GEMM` | perf,rocm | ? | - |
| - | [#9069](https://github.com/ROCm/aiter/issues/9069) `[FlyDSL] a16w16 GEMM: about 32 µs of host time per call on gfx950, 2.8x `F.linear`; 4 DLPack conversions per c` | rocm | ? | - |
| P0 | [#9070](https://github.com/ROCm/aiter/issues/9070) `[Bug] MI355X (gfx950): fused MoE 2-stage drops the addend — accumulating stage2 returns wrong result (bf16)` | bug,perf,rocm | ? | - |
| P1 | [#9071](https://github.com/ROCm/aiter/issues/9071) `[Bug] MI355X (gfx950): asm_gemm_a16w16 get_heuristic_kernel cannot find bf16gemm kernel → CUDA graph capture f` | bug,nvidia,perf,rocm | ? | - |
| - | [#9075](https://github.com/ROCm/aiter/pull/9075) `Integration of the small-M decode GEMM kernels as the policy` | perf | ? | - |
| - | [#9078](https://github.com/ROCm/aiter/pull/9078) `[HIP] [Feature] Support H2560 in fused MXFP4 MoE sort and quantization` | perf,quant,rocm | ? | - |
| - | [#9079](https://github.com/ROCm/aiter/pull/9079) `[Triton/Gluon] [Feature] Add shared MXFP4 Wgrad metadata helpers` | quant,rocm | ? | - |
| - | [#9084](https://github.com/ROCm/aiter/pull/9084) `[Triton/Gluon] [Kernel] Pack dual-orientation MXFP4 expert weights` | perf,quant,rocm | ? | - |
| - | [#9092](https://github.com/ROCm/aiter/pull/9092) `[Triton/Gluon] [Kernel] Fuse MORI receive-side local routing` | perf,rocm | ? | - |
| - | [#9094](https://github.com/ROCm/aiter/pull/9094) `[Triton/Gluon] [Bugfix] Zero dK/dV before the fused MHA backward` | perf,rocm | ? | - |
| - | [#9099](https://github.com/ROCm/aiter/issues/9099) `[Bug] gfx950: CK-Tile a8w4 MoE stages (MXFP8 x MXFP4) return wrong results / NaN at block_m=64 (stage 1 and st` | bug,quant,risk,rocm | ? | - |
| P0 | [#9100](https://github.com/ROCm/aiter/pull/9100) `[CK] [CI] Reject a8w4 MoE block_m=64: wrong results on gfx950 (#9099)` | infra,rocm | main | - |
| P0 | [#9101](https://github.com/ROCm/aiter/pull/9101) `[Bugfix] MLA decode: merge only the splits gfx950 bf16 gqa128 stage 1 writes` | rocm | main | - |
| - | [#9102](https://github.com/ROCm/aiter/pull/9102) `[Fix] mha_v4: K smoothing mean independent of the batch` | bug | ? | - |
| - | [#9103](https://github.com/ROCm/aiter/pull/9103) `HSTU bwd: fix the prologue LDS race by zeroing the Q/dO tiles in the DMA's own lane-to-byte map` | bug,risk | ? | - |
| - | [#9105](https://github.com/ROCm/aiter/pull/9105) `[JIT] [Bugfix] Keep symlinks in executable_path so a symlinked hipconfig works` |  | ? | - |
| - | [#9106](https://github.com/ROCm/aiter/pull/9106) `[FlyDSL] [Perf] Speed up decode and MTP verify with strided K chunks (Hyperloom)` | perf,rocm | ? | - |
| - | [#9107](https://github.com/ROCm/aiter/pull/9107) `[FlyDSL] [MoE] [Perf] Decode kernels for the fp8 32x32-block MoE layer` | perf,quant,rocm | ? | - |
| - | [#9108](https://github.com/ROCm/aiter/pull/9108) `[CI]Skip B0 code objects on gfx1250 A0 and route PS1 decode to FlyDSL JIT` | infra,rocm | ? | - |
| - | [#9110](https://github.com/ROCm/aiter/pull/9110) `[Triton/Gluon] [Feature] Add block-local dynamic Conv1d` | rocm | ? | - |
| - | [#9111](https://github.com/ROCm/aiter/pull/9111) `[Triton/Gluon] [Bugfix] ep_sort_routing: keep padding and out-of-range expert ids invalid` | rocm | ? | - |
| - | [#9114](https://github.com/ROCm/aiter/pull/9114) `[Triton/Gluon] [Feature] Add bidirectional query blocks to unified attention` | rocm | ? | - |
| - | [#9115](https://github.com/ROCm/aiter/pull/9115) `[HIP] Add opt-in GPU work plans for gfx950 H64 sparse attention` | rocm | ? | - |
| - | [#9116](https://github.com/ROCm/aiter/pull/9116) `[FlyDSL] optimizations2` | perf,rocm | ? | - |
| - | [#9117](https://github.com/ROCm/aiter/pull/9117) `[ROCm][Perf] Integrate iter-27-spec-decode-dspark-pp2 into the plugin` | perf,rocm | ? | - |
| P1 | [#9121](https://github.com/ROCm/aiter/pull/9121) `[ASM] [Bugfix] Add the missing barrier before the P write in the gfx950 QH16 MLA tail blocks` | rocm | main | - |
| - | [#9122](https://github.com/ROCm/aiter/issues/9122) `[Aiter Test] Low-confidence culprit candidate e1bc1420fd: [gfx9] Fuse the add of tensor_model_parallel_all_red` | perf,rocm | ? | - |
| P1 | [#9123](https://github.com/ROCm/aiter/pull/9123) `[FlyDSL] [MoE][Perf] MXMOE GEMM1 K split for BM16 inline quant` | perf,quant,rocm | main | - |
| - | [#9124](https://github.com/ROCm/aiter/pull/9124) `[gfx1250][MegaMoE] DSv4.1-Flash EP16: decode tiles + compact-plan LDS cap` | rocm | ? | - |
| - | [#9125](https://github.com/ROCm/aiter/pull/9125) `[FlyDSL] AOT cache: warm a tuned GEMM table up on its first lookup` | perf,rocm | ? | - |
| - | [#9126](https://github.com/ROCm/aiter/pull/9126) `[Config] [Perf] Tune Muse Spark Open BF16 GEMMs on gfx1250` | perf,rocm | ? | - |
| - | [#9127](https://github.com/ROCm/aiter/pull/9127) `[Triton/Gluon] Optimize gfx1250 MXFP8 MHA` | perf,quant,rocm | ? | - |
| - | [#9130](https://github.com/ROCm/aiter/pull/9130) `[HIP] [OPUS] [JIT] Add gfx950 MXFP4 K-grouped gemm (grouped wgrad)` | quant,rocm | ? | - |
| - | [#9133](https://github.com/ROCm/aiter/pull/9133) `[ASM] [HIP] MHA v4: BSHD causal and block-causal for hd256 MXFP4/6/8 on gfx950` | quant,rocm | ? | - |
| - | [#9134](https://github.com/ROCm/aiter/pull/9134) `[HIP] [FlyDSL] [Feature] custom all-reduce: release_graph_buffers() so CUDA graphs can be re-captured without ` | infra,nvidia,rocm | ? | - |
| - | [#9136](https://github.com/ROCm/aiter/pull/9136) `[HIP] [gfx1250] Add mla_nvfp4_prefill_update_cache, the prefill write of the NVFP4 MLA cache` | infra,perf,quant,rocm | ? | - |
| - | [#9137](https://github.com/ROCm/aiter/pull/9137) `[FlyDSL] gfx950 H32 FP8 sparse MLA forward` | quant,rocm | ? | - |
| - | [#9138](https://github.com/ROCm/aiter/pull/9138) `[FlyDSL] [CI] [Feature] MegaMoEV2: EP8 Muse Spark on the large-input A4W4 route` | infra,quant,rocm | ? | - |
| P0 | [#9141](https://github.com/ROCm/aiter/pull/9141) `[FlyDSL] [Bugfix] MoE stage 1: fix wrong output for hidden sizes not a multiple of 256` | bug,risk,rocm | main | - |
| - | [#9142](https://github.com/ROCm/aiter/issues/9142) `Add SplitK support for BF16 gluon GEMM` | rocm | ? | - |
| - | [#9143](https://github.com/ROCm/aiter/issues/9143) `[Perf] No fast path for bf16 head dim 32 on MI300X: `aiter.flash_attn_func` is slower than torch SDPA (CK back` | nvidia,perf,rocm | ? | - |
| - | [#9144](https://github.com/ROCm/aiter/issues/9144) `gfx950 Gluon gemm_afp4wfp4 compiles only one tile` | rocm | ? | - |
| P1 | [#9146](https://github.com/ROCm/aiter/pull/9146) `[Triton] unified_attention: one query block per short verify query on gfx942` | rocm | main | - |
| - | [#9147](https://github.com/ROCm/aiter/pull/9147) `[HIP] [JIT] [Perf] Add bf16 head-dim-32 FMHA forward kernel for gfx942 (1.1-4.5x faster)` | perf,rocm | ? | - |
| - | [#9148](https://github.com/ROCm/aiter/pull/9148) `[FlyDSL] MegaMoEV2 DeepSeek-V4.1-Flash: fused routes with EPLB redundant experts (EP2/EP4/EP8)` | infra,perf,rocm | ? | - |
| - | [#9149](https://github.com/ROCm/aiter/pull/9149) `MHA v4: dense hd256 MX calls slice their keys with kv_splits` |  | ? | - |
| - | [#9153](https://github.com/ROCm/aiter/pull/9153) `[JIT] [Bugfix] Config merge: leave _tag blank for tables without the column` |  | ? | - |
| - | [#9155](https://github.com/ROCm/aiter/pull/9155) `[Triton/Gluon] mla_gluon: move the split metadata kernel to _gluon_kernels/gfx950/attention` | perf,rocm | ? | - |
| P1 | [#9156](https://github.com/ROCm/aiter/pull/9156) `[CK] [FlyDSL] [Perf] MXFP8 x MXFP4 MoE stage 1 for prefill, tuned for DSv4.1` | perf,quant,rocm | main | - |
| - | [#9157](https://github.com/ROCm/aiter/pull/9157) `[FlyDSL] [Bugfix] MegaMoEInternode: read peer expert_tile_map slots with a system load` | rocm | ? | - |
| - | [#9158](https://github.com/ROCm/aiter/pull/9158) `[CK] [Bugfix] gemm_a8w8: add the bias once when splitK > 0` | infra,quant,rocm | ? | - |
| P1 | [#9159](https://github.com/ROCm/aiter/issues/9159) `[ASM] [MLA] gfx950 FP8 QH16 qseqlen2 decode reads KV slot 0 when no index points to it` | bug,quant,rocm | ? | - |
| - | [#9160](https://github.com/ROCm/aiter/issues/9160) `[Triton/Gluon] [Tune] gfx1250: GLM-5.3 gemm_a8w8_blockscale_preshuffled configs` | perf,quant,rocm | ? | - |
| - | [#9161](https://github.com/ROCm/aiter/issues/9161) `[Triton/Gluon] [Tune] gfx1250: GLM-5.3 gemm_a16w16 configs` | perf,rocm | ? | - |
| - | [#9162](https://github.com/ROCm/aiter/issues/9162) `[Triton/Gluon] [Tune] gfx1250: Qwen3.5-397B gemm_a16w16 configs` | perf,rocm | ? | - |
| - | [#9163](https://github.com/ROCm/aiter/issues/9163) `[Triton/Gluon] [Tune] gfx1250: Qwen3.8-Flash-Next gemm_a16w16 configs` | perf,rocm | ? | - |
| - | [#9164](https://github.com/ROCm/aiter/issues/9164) `[Triton/Gluon] [Tune] gfx1250: MiniMax-M3.1-Flash gemm_a16w16 configs` | perf,rocm | ? | - |
| - | [#9165](https://github.com/ROCm/aiter/issues/9165) `[Triton/Gluon] [Tune] gfx1250: Muse-Spark-Open gemm_a16w16 configs` | perf,rocm | ? | - |
| - | [#9166](https://github.com/ROCm/aiter/issues/9166) `[Triton/Gluon] [Tune] gfx1250: DeepSeek-V4.1-Flash gemm_a16w16 configs` | perf,rocm | ? | - |
| - | [#9167](https://github.com/ROCm/aiter/issues/9167) `[Triton/Gluon] [Tune] gfx1250: GLM-5.3 gemm_afp4wfp4_preshuffle configs` | perf,rocm | ? | - |
| - | [#9168](https://github.com/ROCm/aiter/issues/9168) `[Triton/Gluon] [Tune] gfx1250: Qwen3.8-Flash-Next gemm_afp4wfp4_preshuffle configs` | perf,rocm | ? | - |
| - | [#9169](https://github.com/ROCm/aiter/issues/9169) `[Triton/Gluon] [Tune] gfx1250: GLM-5.3 Gluon MoE a4w4 configs` | perf,quant,rocm | ? | - |
| - | [#9170](https://github.com/ROCm/aiter/issues/9170) `[Triton/Gluon] [Tune] gfx1250: DeepSeek-V4.1-Flash Gluon MoE a8w4 configs` | perf,rocm | ? | - |
| - | [#9171](https://github.com/ROCm/aiter/issues/9171) `[Triton/Gluon] [Tune] gfx1250: Qwen3.8-Flash-Next Gluon MoE a4w4 configs` | perf,quant,rocm | ? | - |
| - | [#9172](https://github.com/ROCm/aiter/issues/9172) `[Triton/Gluon] [Tune] gfx1250: Qwen3.5-397B Triton gemm_a8w8 configs` | perf,quant,rocm | ? | - |
| - | [#9173](https://github.com/ROCm/aiter/issues/9173) `[Triton/Gluon] [Tune] gfx1250: Qwen3.8-Flash-Next Triton gemm_a8w8 configs` | perf,quant,rocm | ? | - |
| - | [#9174](https://github.com/ROCm/aiter/issues/9174) `[Triton/Gluon] [Tune] gfx1250: DeepSeek-R1 gemm_a8w8_blockscale configs` | perf,quant,rocm | ? | - |
| - | [#9175](https://github.com/ROCm/aiter/issues/9175) `[Triton/Gluon] [Tune] gfx1250: DeepSeek-R1 gemm_a8w8_blockscale_preshuffled configs` | perf,quant,rocm | ? | - |
| - | [#9176](https://github.com/ROCm/aiter/issues/9176) `[Triton/Gluon] [Tune] gfx1250: DeepSeek-R1 gemm_afp4wfp4_preshuffle configs` | perf,rocm | ? | - |
| - | [#9177](https://github.com/ROCm/aiter/pull/9177) `[Config] Kimi-K3 gfx950 TP1 (DP-attention decode) a8w8_bpreshuffle and BF16 GEMM rows` | quant,rocm | ? | - |
| - | [#9178](https://github.com/ROCm/aiter/pull/9178) `[OPUS] [MLA] mla_flat: supports(), min_batch() and capacity sizing` |  | ? | - |
| - | [#9179](https://github.com/ROCm/aiter/pull/9179) `Omuhamma/a16w16 tail` |  | ? | - |
| - | [#9180](https://github.com/ROCm/aiter/issues/9180) `gfx950: gemm_a8w8_CK and ASM gemm_a8w8_blockscale_bpreshuffle are run-to-run nondeterministic (split-K bf16 at` | quant,rocm | ? | - |
| - | [#9181](https://github.com/ROCm/aiter/pull/9181) `[Config] [Perf] Kimi-K3.1 TP8/DCP8 decode and mixed-step BF16 GEMM Tuning` | perf | ? | - |
| - | [#9182](https://github.com/ROCm/aiter/pull/9182) `[ROCm][Perf] Integrate iter-13-fp8-kv-cache into the plugin` | perf,quant,rocm | ? | - |
| - | [#9183](https://github.com/ROCm/aiter/pull/9183) `[FlyDSL] W4A16 RDNA MoE: enable gfx1152 and gfx1153` | quant,rocm | ? | - |
| P0 | [#9184](https://github.com/ROCm/aiter/issues/9184) `gemm_a8w8 (per-token): tuned CK split-K configs on gfx950 add partials in the output dtype, 2.5x error and non` | perf,quant,rocm | ? | - |
| - | [#9185](https://github.com/ROCm/aiter/pull/9185) `aiter#6643: enable Relu2 for static per-tensor FP8 MoE` | quant,rocm | ? | - |
| - | [#9186](https://github.com/ROCm/aiter/pull/9186) `[Triton] [Bugfix] normalization: Cap the rmsnorm block size on gfx12` | rocm | ? | - |
| - | [#9187](https://github.com/ROCm/aiter/pull/9187) `[FlyDSL] One-stage fused MoE for many small experts: bf16, MXFP8 and MXFP6 (gfx950)` | perf,quant,rocm | ? | - |
| - | [#9188](https://github.com/ROCm/aiter/issues/9188) `[fused_moe] MXFP4 stage-1 silently drops an active swiglu_limit for non-SiLU/non-SwiGLU activations` | perf,quant,risk | ? | - |
| P0 | [#9189](https://github.com/ROCm/aiter/issues/9189) `[Triton] clip() inline-asm v_min_f32 reads an MFMA result too early on gfx942 (a16w4 MoE SwiGLU clamp)` | quant,rocm | ? | - |
| - | [#9191](https://github.com/ROCm/aiter/issues/9191) `FlyDSL: add ReLU2/gate-only support for a8w4 (MXFP8xMXFP4) MoE to enable CK fallback` | quant,rocm | ? | - |
| - | [#9192](https://github.com/ROCm/aiter/pull/9192) `[k3-455-dev] fix(rope): RotaryEmbedding.forward_triton with a lone tensor (key=None)` | bug | ? | - |
| - | [#9193](https://github.com/ROCm/aiter/pull/9193) `[FlyDSL] Support native Int64 addressing in MXFP8 8-wave GEMM` | quant,rocm | ? | - |
| P1 | [#9194](https://github.com/ROCm/aiter/pull/9194) `[FlyDSL] gfx950 batch prefill: replace CK as the default for bf16/fp16 linear KV (1.41x geomean)` | rocm | main | - |
| - | [#9196](https://github.com/ROCm/aiter/pull/9196) `[Fix] graph_capture: one capture stream per device when no context is passed (stream-keyed caches grew on ever` | bug | ? | - |
| - | [#9198](https://github.com/ROCm/aiter/pull/9198) `[Config] [Perf] Add gfx950 BF16 FMoE rows for Qwen4-35B-A3B (257 experts, top-9 with the shared expert)` | perf,rocm | ? | - |
| - | [#9199](https://github.com/ROCm/aiter/pull/9199) `[FlyDSL] gfx1250 grouped a8w4 MoE: return unweighted TP expert slots` | rocm | ? | - |
| - | [#9200](https://github.com/ROCm/aiter/pull/9200) `[FlyDSL] [gfx1250] Fuse a SwiGLU epilogue into the BF16/FP16 TDM GEMM` | perf,rocm | ? | - |
| P1 | [#9204](https://github.com/ROCm/aiter/pull/9204) `[FlyDSL] [Perf] gfx942 MoE: GELU, doweight_stage1 and num_local_tokens on the whole-MoE backend; move bf16 and` | perf,quant,rocm | main | - |
| - | [#9205](https://github.com/ROCm/aiter/pull/9205) `[Triton/Gluon] [OPUS] Register sp_qkv_fused, mla_sparse_prefill_v4, causal_conv1d_split_qkv with kernel provid` | perf,rocm | ? | - |
| - | [#9206](https://github.com/ROCm/aiter/pull/9206) `Register mla_decode_fwd_v4_nm_ps, mla_decode_fwd_v4_nm, mla_decode_fwd with kernel provider interface` | perf | ? | - |
| - | [#9207](https://github.com/ROCm/aiter/pull/9207) `Add local telemetry persistence sink for the kernel provider interface` | perf | ? | - |
| - | [#9208](https://github.com/ROCm/aiter/pull/9208) `[ASM] [HIP] [JIT] [gfx1250] add Muse Spark PS8 attention on main` | rocm | ? | - |
| - | [#9209](https://github.com/ROCm/aiter/pull/9209) `[FlyDSL] [MoE] moev2 step 4: MoeEngine and the multi-GPU MoE classes as v2 segments (not graduated)` | rocm | ? | - |
| - | [#9210](https://github.com/ROCm/aiter/pull/9210) `[FlyDSL] Add opt-in vector softmax for gfx1250 16-bit FMHA` | rocm | ? | - |
| - | [#9211](https://github.com/ROCm/aiter/pull/9211) `[Config] Muse Spark Open gfx950 tuned rows: EP prefill FMoE, pooler GEMM bucket, draft FP8 bpreshuffle, BF16 o` | perf,quant,rocm | ? | - |
| - | [#9212](https://github.com/ROCm/aiter/pull/9212) `[FlyDSL] [Perf] Fuse Muse residual gating and expert combine on gfx1250` | perf,rocm | ? | - |
| - | [#9213](https://github.com/ROCm/aiter/pull/9213) `[HIP] [Perf] Tune the HIP BF16 prefill RMSNorm on gfx1250` | perf,rocm | ? | - |
| - | [#9214](https://github.com/ROCm/aiter/pull/9214) `[Triton/Gluon] [Perf] Fuse grouped RMSNorm and the attention output gate` | perf,rocm | ? | - |
| - | [#9215](https://github.com/ROCm/aiter/pull/9215) `[HIP] [Perf] Fuse split router logits into HIP biased grouped top-k` | perf,rocm | ? | - |
| - | [#9217](https://github.com/ROCm/aiter/pull/9217) `[FlyDSL] MiniMax-M3 NVFP4 decode index scorer on the four TP4 GPUs (split4)` | infra,quant,rocm | ? | - |
| - | [#9218](https://github.com/ROCm/aiter/issues/9218) `Triton nightly status` | rocm | ? | - |
| - | [#9219](https://github.com/ROCm/aiter/pull/9219) `Add gfx1250 paged attention decode kernel and optimizations` | perf,rocm | ? | - |
| - | [#9220](https://github.com/ROCm/aiter/pull/9220) `[FlyDSL] Fix ROCDL attribute syntax for wmma_c_modifier` | bug,rocm | ? | - |
| - | [#9221](https://github.com/ROCm/aiter/pull/9221) `[FlyDSL] [Perf] gfx950: DSv4.1 decode MXFP8 GEMM speedups` | perf,quant,rocm | ? | - |
| - | [#9222](https://github.com/ROCm/aiter/pull/9222) `[FlyDSL] [gfx1250] MegaMoE compact plan: decode keeps its routes in LDS at any arena size` | rocm | ? | - |
| - | [#9223](https://github.com/ROCm/aiter/pull/9223) `[FlyDSL] [CI] MegaMoeTP: act_dtype auto takes its a16w4 range from the small-M tuned table` | infra,perf,quant,rocm | ? | - |
| - | [#9224](https://github.com/ROCm/aiter/pull/9224) `[CI] [Experiment] Multi-GPU tests on amd-mori-nightly with MORI_FLUSH_L2_ON_UNCACHED_FREE (A/B)` | infra,rocm | ? | - |
| - | [#9225](https://github.com/ROCm/aiter/pull/9225) `[Perf] gfx1250 TP4 AR + RMSNorm: Lamport two-shot AR + RMSNorm above 1.25 MiB` | infra,perf,rocm | ? | - |
| - | [#9226](https://github.com/ROCm/aiter/pull/9226) `[FlyDSL] [gfx1250] TP grouped MoE: honour the real token count in route, quant and gather` | quant,rocm | ? | - |
| - | [#9227](https://github.com/ROCm/aiter/pull/9227) `[FlyDSL] MLA: 8-wave split-N ping-pong kernel (PP8) for gfx950` | perf,rocm | ? | - |
| P1 | [#9228](https://github.com/ROCm/aiter/pull/9228) `[FlyDSL] [Perf] unified attention: serve strided paged K/V and route low-occupancy prefill to Triton` | perf,rocm | main | - |
| - | [#9229](https://github.com/ROCm/aiter/pull/9229) `[FlyDSL] [Perf] unified attention: serve 16- and 32-token KV pages and broadcast descales` | perf,rocm | ? | - |
| - | [#9230](https://github.com/ROCm/aiter/pull/9230) `[ASM] Restore FP8-Q/BF16-O MLA v4.1 alongside fused Q/O` | perf,quant,rocm | ? | - |
| - | [#9231](https://github.com/ROCm/aiter/pull/9231) `[Config] [Perf] Mistral Large 4 TP8 gfx950 tuned a8w8 block-scale bpreshuffle GEMM and small-M a4w4 MoE rows` | perf,quant,rocm | ? | - |

### vLLM — Merged / closed (670 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| - | [#19623](https://github.com/vllm-project/vllm/issues/19623) `[Feature]: Add support for multi-lora and single lora for classification tasks` |  | ? | - |
| - | [#23719](https://github.com/vllm-project/vllm/issues/23719) `[Usage]: CLS Fine-Tuned Model Fails to Launch with Multi-LoRA` | perf | ? | - |
| - | [#26533](https://github.com/vllm-project/vllm/issues/26533) `[Feature]: Fix all of the mypy check` | bug | ? | - |
| - | [#34186](https://github.com/vllm-project/vllm/issues/34186) `[Bug]: LoRA adapters with mismatched module name prefixes silently produce base-model output` | risk | ? | - |
| - | [#40444](https://github.com/vllm-project/vllm/issues/40444) `[Bug]: Per-attention-head quantization is currently available only with the Flash Attention backend and requir` | bug,quant | ? | - |
| - | [#43713](https://github.com/vllm-project/vllm/issues/43713) `[Bug]: qwen3_xml tool parser emits invalid JSON for multiple <function=...> blocks inside one <tool_call>` |  | ? | - |
| - | [#46937](https://github.com/vllm-project/vllm/issues/46937) `[RFC]: TorchComms DeviceCommunicator for VLLM` | rocm | ? | - |
| P0 | [#47159](https://github.com/vllm-project/vllm/issues/47159) `[Bug]: triton_w4a16_gemm assert qzeros.shape == (K // group_size, N // 8) fails on GPTQ models` | bug,quant,rocm | ? | - |
| - | [#47292](https://github.com/vllm-project/vllm/issues/47292) `[Bug]: RuntimeError: UVA is not available` | bug | ? | - |
| - | [#47365](https://github.com/vllm-project/vllm/issues/47365) `[Bug] NVFP4 flashinfer_b12x MoE produces empty/garbage output under pipeline or tensor parallel on SM120 — reg` | bug,nvidia,quant,risk | ? | - |
| - | [#47367](https://github.com/vllm-project/vllm/issues/47367) `[Bug]: Deploying the GLM5.2-nvfp4 model using the 0.24.0 image , the model occasionally outputs "!!!!!!!!!!!!!` | bug,quant | ? | - |
| - | [#47456](https://github.com/vllm-project/vllm/issues/47456) `[RFC]: Design a shared warmup infrastructure for JITs` |  | ? | - |
| - | [#47753](https://github.com/vllm-project/vllm/issues/47753) `[Rust Frontend][RFC] Anthropic Messages API: /v1/messages and /v1/messages/count_tokens` |  | ? | - |
| P1 | [#47769](https://github.com/vllm-project/vllm/issues/47769) `[Bug]: MXFP4 MoE Marlin fallback crashes with illegal memory access on Hopper (DeepSeek V4, TP+EP) — non-tile-` | bug,nvidia,quant,risk | ? | - |
| - | [#48035](https://github.com/vllm-project/vllm/issues/48035) `[Performance]: Official FP8 checkpoint ~40% slower at bs=1 than runtime fp8 quant of same model (Qwen3-4B, RTX` | perf,quant | ? | - |
| - | [#48054](https://github.com/vllm-project/vllm/issues/48054) `[Bug]: DeepSeek-V4 sparse-SWA decode passes flashinfer 0.6.14-only kwargs, but the pin is 0.6.13` | infra,nvidia | ? | - |
| - | [#48099](https://github.com/vllm-project/vllm/issues/48099) `[Feature]: Make kv cache dtype releated to platform` | perf | ? | - |
| - | [#48194](https://github.com/vllm-project/vllm/issues/48194) `[Performance]: Model download at CLI entry: prior art, a first measurement, and a go/no-go protocol` | perf | ? | - |
| - | [#48234](https://github.com/vllm-project/vllm/issues/48234) `SIGSEGV in torch::jit::invokeOperatorFromPython (transpose) with NVFP4 + DFlash + torch.compile on Blackwell S` | nvidia,quant | ? | - |
| - | [#48297](https://github.com/vllm-project/vllm/issues/48297) `[RFC] LoRA Correctness and Lifecycle for RL Training` | bug | ? | - |
| - | [#48395](https://github.com/vllm-project/vllm/issues/48395) `[Bug]: can not start vllm 0.25.0 natively in jetson agx orin 64G jetpack 6.2.2` | bug | ? | - |
| - | [#48396](https://github.com/vllm-project/vllm/issues/48396) `[Bug]: ~11% long-prefill regression v0.24.0 -> v0.25.x on SM120, traced to the FlashInfer 0.6.13 bump (#46683)` | bug,infra,nvidia | ? | - |
| - | [#48445](https://github.com/vllm-project/vllm/issues/48445) `[RFC]: Support SparDA-style decoupled Forecast projection for lookahead KV prefetch in sparse attention` |  | ? | - |
| - | [#48449](https://github.com/vllm-project/vllm/issues/48449) `[Bug]: MiniCPM-V-4.6 fails to load on vLLM 0.25.0 — ValueError: There is no module or parameter named 'qkqkv_p` | bug | ? | - |
| - | [#48466](https://github.com/vllm-project/vllm/issues/48466) `[Bug]: deepseek-v4-pro with --max-num-batched-tokens 16384  custom-all-reduce failed` | bug | ? | - |
| - | [#48480](https://github.com/vllm-project/vllm/issues/48480) `[RFC]: Make Triton kernel unit tests hardware-agnostic and cover untested kernels` | perf,rocm | ? | - |
| - | [#48491](https://github.com/vllm-project/vllm/issues/48491) `[Bug]: cuBLAS NVFP4 GEMM silently rejects M < 128, impacts speech model decode` | bug,quant,risk | ? | - |
| - | [#48504](https://github.com/vllm-project/vllm/issues/48504) `[RFC]: GDS support for filesystem KV-cache offloading` | perf | ? | - |
| - | [#48540](https://github.com/vllm-project/vllm/issues/48540) `[RFC]: manylinux compatibility baseline for aarch64 binary dependencies` |  | ? | - |
| - | [#48541](https://github.com/vllm-project/vllm/issues/48541) `[Bug]: FlashInfer CUTLASS MoE selected on fp4-less builds (CUDA toolkit < 12.8); gpt-oss dies at engine start` | bug,nvidia,quant | ? | - |
| - | [#48570](https://github.com/vllm-project/vllm/issues/48570) `[Usage]:` |  | ? | - |
| P0 | [#48576](https://github.com/vllm-project/vllm/issues/48576) `[Perf][ROCm] Optimize DSA lightning-indexer fp8_mqa_logits scoring kernel on MI300X (gfx942)` | perf,rocm | ? | - |
| - | [#48591](https://github.com/vllm-project/vllm/issues/48591) `还不支持[Usage]: vllm 0.25版本在tp=8并行的时候走dflash 和dspark 命中 attention后端的时候出现错误报错定位 CUDA error (/workspace/.deps/vllm-` | nvidia | ? | - |
| - | [#48602](https://github.com/vllm-project/vllm/issues/48602) `[Bug]: DeepSeekv4 flash on RTXpro6000 vllm benchmark input 8192 output 1024 encounter a err` | bug,perf | ? | - |
| - | [#48620](https://github.com/vllm-project/vllm/issues/48620) `V1 EngineCore: SIGTERM teardown runs two full-heap gen-2 GC passes (~4-7 s) to collect a few hundred objects` |  | ? | - |
| - | [#48621](https://github.com/vllm-project/vllm/issues/48621) `[Bug]: Ministral3 RoPE scaling ignores YaRN mscale and nested Llama 4 fields` | bug | ? | - |
| - | [#48650](https://github.com/vllm-project/vllm/issues/48650) `[Bug]: Runtime-varying tl.constexpr params force Triton kernel recompiles on the serving path (unified attenti` | perf,rocm | ? | - |
| - | [#48651](https://github.com/vllm-project/vllm/issues/48651) `transformers backend: per_token_group_quant_8bit not implemented for Float8_e4m3fn (FP8 MoE models)` | quant | ? | - |
| - | [#48680](https://github.com/vllm-project/vllm/issues/48680) `[Bug]: `--enable-sleep-mode` OOMs loading an NVFP4 (modelopt) 30B on 16GB SM120 cards where the identical mode` | nvidia,quant | ? | - |
| - | [#48689](https://github.com/vllm-project/vllm/issues/48689) `[Bug]: GLM-5.2 nvpf4 quantization not loading with TP` | bug,quant | ? | - |
| - | [#48707](https://github.com/vllm-project/vllm/issues/48707) `[Bug]:  vLLM 0.25.0 crashed` | bug | ? | - |
| - | [#48720](https://github.com/vllm-project/vllm/issues/48720) `[RFC] TP-wide step-consensus guard with NCCL RAS integration — field-validated, two live deadlock captures` | nvidia,risk | ? | - |
| - | [#48721](https://github.com/vllm-project/vllm/issues/48721) `[Bug]: v0.25.1 int4_per_token_head crashes with SWA models` | bug | ? | - |
| - | [#48747](https://github.com/vllm-project/vllm/issues/48747) `[Feature]: Can we add base PCP support for hybrid attention?` |  | ? | - |
| - | [#48766](https://github.com/vllm-project/vllm/issues/48766) `[Performance]: Hy3 MTP speculative decoding is slower than plain decode — HYV3MTP is missing `@support_torch_c` | perf | ? | - |
| - | [#48803](https://github.com/vllm-project/vllm/issues/48803) `[Bug]: "There are significant spike issues in TTFT" with Kimi-K2.6-NVFP4` | bug,quant | ? | - |
| - | [#48819](https://github.com/vllm-project/vllm/issues/48819) `[Bug] Optional Transformers model submodules can break vLLM model imports` |  | ? | - |
| - | [#48823](https://github.com/vllm-project/vllm/issues/48823) `[Bug]: Failed to initialize FlashInfer All Reduce workspace: CUDA driver error: invalid device ordinal` | bug,nvidia | ? | - |
| - | [#48827](https://github.com/vllm-project/vllm/issues/48827) `[Bug]: enable_multithread_load silently disables EP weight filtering (local_expert_ids never reaches multi_thr` | risk | ? | - |
| P1 | [#48904](https://github.com/vllm-project/vllm/issues/48904) `[Bug]: VLLM_MARLIN_INPUT_DTYPE=int8 silently ignored for auto-round (INC) checkpoints` | quant,risk | ? | - |
| - | [#48919](https://github.com/vllm-project/vllm/issues/48919) `[Bug]: CPU offloading fails with block_size=256 + speculative decoding due to eagle group block_size mismatch` | bug | ? | - |
| - | [#48921](https://github.com/vllm-project/vllm/issues/48921) `[Feature]: FlashInfer-CUTLASS NVFP4 MoE lacks SWIGLUSTEP activation (blocks Step-3.7-Flash-NVFP4 at TP=8)` | nvidia,quant | ? | - |
| - | [#49005](https://github.com/vllm-project/vllm/issues/49005) `[Bug]: Minimax MSA - AttributeError: module 'cutlass.cute.core' has no attribute 'ThrMma'` | bug,nvidia | ? | - |
| - | [#49041](https://github.com/vllm-project/vllm/issues/49041) `[Bug]: Nemotron model CUDA error: an illegal memory access was encountered` | bug,nvidia,risk | ? | - |
| - | [#49049](https://github.com/vllm-project/vllm/issues/49049) `[Bug] Inkling on sm_121a (GB10): unclamped q-row in rel-bias score-mod gather causes deterministic illegal add` | bug,perf,risk | ? | - |
| - | [#49061](https://github.com/vllm-project/vllm/issues/49061) `[Bug]: `all_gather_interleave()` in PaddleOCR-VL/Ernie4.5-VL/GLM-4.1V bypasses vLLM's collective API and crash` | bug,rocm | ? | - |
| P1 | [#49063](https://github.com/vllm-project/vllm/issues/49063) `[Bug] enable_lora on hybrid-MoE model perturbs outputs of requests WITHOUT lora_request (greedy repetition loo` | perf | ? | - |
| P0 | [#49070](https://github.com/vllm-project/vllm/issues/49070) `[Bug]: MiniMax-M3 NVFP4 produces garbage output + CUDA illegal memory access on Hopper (sm90) via Marlin FP4-M` | bug,nvidia,quant,risk | ? | - |
| - | [#49079](https://github.com/vllm-project/vllm/issues/49079) `[Bug]: --moe-backend flashinfer_b12x roughly doubles peak activation memory vs default, cutting available KV c` | bug,nvidia,perf | ? | - |
| - | [#49089](https://github.com/vllm-project/vllm/issues/49089) `[Bug]: assert req_id in self.requests in Scheduler._update_from_kv_xfer_finished kills the engine on late KV x` |  | ? | - |
| - | [#49090](https://github.com/vllm-project/vllm/issues/49090) `[RFC][SpecDecode] Move MTP completeness validation to the weight-update transaction boundary` |  | ? | - |
| - | [#49101](https://github.com/vllm-project/vllm/issues/49101) `[Bug]: Failed: Cuda error /workspace/csrc/custom_all_reduce.cuh:455 'invalid argument'` | bug,nvidia | ? | - |
| - | [#49112](https://github.com/vllm-project/vllm/issues/49112) `[Bug]: Speculative decoding with a hybrid draft model (LFM2/LFM2.5 short_conv) fails — drafter requires all dr` | perf | ? | - |
| - | [#49116](https://github.com/vllm-project/vllm/issues/49116) `[Bug]: Transcription streaming uses Chat Completions SSE format instead of OpenAI transcript events` | bug | ? | - |
| - | [#49137](https://github.com/vllm-project/vllm/issues/49137) `[Bug]: auto_round (INC) path hardcodes lm_head_quantized=False, crashing on checkpoints with quantized lm_head` | bug,quant | ? | - |
| - | [#49147](https://github.com/vllm-project/vllm/issues/49147) `[Bug]: Minimax-M3 running crase` | bug | ? | - |
| - | [#49157](https://github.com/vllm-project/vllm/issues/49157) `[Bug]: MiniMax M3 decode index kernel fails when num_idx_heads is not a power of two` | bug,perf | ? | - |
| - | [#49158](https://github.com/vllm-project/vllm/issues/49158) `[Bug]: Regression ; v0.24.0 -> v0.25.1 / v0.26.0 breaks MinimaxM2.7 TP2 on NVIDIA GH200NVL2` | bug,nvidia | ? | - |
| - | [#49182](https://github.com/vllm-project/vllm/issues/49182) `[Bug]: vLLM serving Qwen3.6-27B with multimodal inputs causes InternalServerError due to CUDA OOM despite suff` | bug,nvidia | ? | - |
| - | [#49198](https://github.com/vllm-project/vllm/issues/49198) `[Feature]: Recency-based progressive mixed-precision KV cache` | perf | ? | - |
| - | [#49215](https://github.com/vllm-project/vllm/issues/49215) `[Enhancement]: Expose git commit hash in version metadata for reliable fix-containment checks` | bug | ? | - |
| - | [#49271](https://github.com/vllm-project/vllm/issues/49271) `[Feature]: Opt-in DeepGEMM BF16 grouped-GEMM MoE backend (unquantized bf16)` | quant | ? | - |
| - | [#49276](https://github.com/vllm-project/vllm/issues/49276) `[Bug]: cuMemcpyBatchAsync segfaults or hangs on large/repeated compact scatter submissions` | bug,risk | ? | - |
| P0 | [#49290](https://github.com/vllm-project/vllm/issues/49290) `[Bug]: [kernel] MRotaryEmbedding Triton kernel hardcodes Neox-style rotation, producing wrong results for GPT-` | bug,perf,rocm | ? | - |
| - | [#49310](https://github.com/vllm-project/vllm/issues/49310) `[Bug]: ExampleHiddenStatesConnector full gather causes long-context OOM` | bug | ? | - |
| - | [#49319](https://github.com/vllm-project/vllm/issues/49319) `[Bug]: logprob_token_ids: [] silently bypasses validation and is discarded, on both Chat Completions and Compl` | bug,risk | ? | - |
| - | [#49421](https://github.com/vllm-project/vllm/issues/49421) `[Feature]: Support for GLM-5.2 NVFP4 on NVIDIA RTX PRO 6000 (SM120 Architecture)` | nvidia,quant | ? | - |
| - | [#49569](https://github.com/vllm-project/vllm/issues/49569) `[Feature]: Plan for enabling mypy in tests directory` | quant | ? | - |
| - | [#49752](https://github.com/vllm-project/vllm/issues/49752) `[RFC]: vLLM Agentic Coding Readiness Survey` |  | ? | - |
| - | [#49783](https://github.com/vllm-project/vllm/issues/49783) `[Bug]: DeepGEMM 2.6.x UE8M0 assert - vLLM passes uninitialized FP32 scale-factor padding to the packing kernel` | perf,quant | ? | - |
| - | [#49810](https://github.com/vllm-project/vllm/issues/49810) `[Bug]: PCP (#46570) broken for non-compress models (GLM-5.2, compress_ratio=1) — multiple crash paths` | bug | ? | - |
| - | [#49816](https://github.com/vllm-project/vllm/issues/49816) `[Feature]: per gpu gpu-memory-utilization` |  | ? | - |
| - | [#49826](https://github.com/vllm-project/vllm/issues/49826) `[Bug]: Cross-node Pipeline Parallelism (PP) fails with "invalid device ordinal" at PyNccl warmup on ROCm (AMD ` | bug,risk,rocm | ? | - |
| - | [#49861](https://github.com/vllm-project/vllm/issues/49861) `[Bug]: VLLM_WSL2_ENABLE_PIN_MEMORY=1 is silently ignored on the ROCm platform` | risk,rocm | ? | - |
| - | [#49886](https://github.com/vllm-project/vllm/issues/49886) `[Bug]: GLM-5.2-NVFP4 produces garbled/incorrect output and hits NotImplementedError in forward_mha on GB10 (SM` | bug,nvidia,quant | ? | - |
| - | [#49972](https://github.com/vllm-project/vllm/issues/49972) `[Bug]: FT recovery reads residual responses from unconsumed response_mqs after worker failure` | bug | ? | - |
| - | [#49983](https://github.com/vllm-project/vllm/issues/49983) `[Bug]: /metrics returns 500 when PROMETHEUS_MULTIPROC_DIR resolves to a network-backed/mounted volume (TP>1)` | bug | ? | - |
| - | [#50012](https://github.com/vllm-project/vllm/issues/50012) `DSpark: num_speculative_tokens < dspark_block_size guard (from #47419) has no corresponding code path — should` |  | ? | - |
| - | [#50018](https://github.com/vllm-project/vllm/issues/50018) `[CI Failure]: LM Eval Qwen3.5 Models Accuracy issues` | infra,risk | ? | - |
| - | [#50031](https://github.com/vllm-project/vllm/issues/50031) `[RFC]: Back-pressure detection for KV cache offloading tiers` | perf | ? | - |
| - | [#50084](https://github.com/vllm-project/vllm/issues/50084) `[Bug]: NVFP4 KV writes V block scales in the SM100 trtllm-gen swizzle unconditionally, silently corrupting the` | nvidia,quant,risk | ? | - |
| - | [#50102](https://github.com/vllm-project/vllm/issues/50102) `[Usage]: It seems that there is no kimi-k3-cu129 docker.` | infra | ? | - |
| - | [#50142](https://github.com/vllm-project/vllm/issues/50142) `[Bug]: Qwen3-Omni does not propagate effective sampled FPS to audio/video interleaving` |  | ? | - |
| - | [#50143](https://github.com/vllm-project/vllm/issues/50143) `[Bug/Feature]: w8a8_block_int8_matmul kernel is dormant` | perf,quant | ? | - |
| - | [#50149](https://github.com/vllm-project/vllm/issues/50149) `[Feature]: remove vllm user from docker containers` | infra | ? | - |
| - | [#50151](https://github.com/vllm-project/vllm/issues/50151) `[Feature]: Balanced MoE routing between GPUs` | rocm | ? | - |
| P0 | [#50154](https://github.com/vllm-project/vllm/issues/50154) `[Bug]: GLM 5.2; Garbled output with sequence-parallel MoE on small decode batches (TP+EP+DP)` |  | ? | - |
| P1 | [#50158](https://github.com/vllm-project/vllm/issues/50158) `[Bug]: EAGLE embed_tokens sharing decision is made per-rank without cross-rank agreement — TP ranks build diff` | infra | ? | - |
| - | [#50159](https://github.com/vllm-project/vllm/issues/50159) `[Bug]: Model Runner V2 + Gemma-4: memory profiler reports ~0.9 GiB more "available KV" than MRv1 → no runtime ` | bug,nvidia | ? | - |
| - | [#50179](https://github.com/vllm-project/vllm/issues/50179) `[Bug]: Multicast check disables the symmetric memory two-shot all-reduce path, which never uses multicast` | bug | ? | - |
| - | [#50184](https://github.com/vllm-project/vllm/issues/50184) `[CI Failure]: test_deep_ep_v2_moe FP8 output tolerance failure` | infra,quant | ? | - |
| - | [#50206](https://github.com/vllm-project/vllm/issues/50206) `[New Model]: Support GLM-5.2-Vision-NVFP4` | quant | ? | - |
| - | [#50215](https://github.com/vllm-project/vllm/issues/50215) `[Installation]: VLLM_PRECOMPILED_WHEEL_COMMIT=nightly is rejected` |  | ? | - |
| - | [#50217](https://github.com/vllm-project/vllm/issues/50217) `[Cleanup] Orphaned SamplingParams.output_text_buffer_length and stale spec-decode startup warning after V0 rem` |  | ? | - |
| - | [#50235](https://github.com/vllm-project/vllm/issues/50235) `[Bug]: Kimi-K3 prefix cache miss when prompt length is exactly a 1536-token boundary` | bug,perf | ? | - |
| - | [#50245](https://github.com/vllm-project/vllm/issues/50245) `[Feature]: Add DFly speculative decoding and D-Cut support` |  | ? | - |
| - | [#50271](https://github.com/vllm-project/vllm/issues/50271) `[Bug]:  Rust HF benchmark hard-codes the Dataset Viewer endpoint and can stall when it is unreachable` | bug,perf | ? | - |
| - | [#50292](https://github.com/vllm-project/vllm/issues/50292) `VLLM_ATTENTION_BACKEND env var is silently ignored — attention_backend= LLM()/EngineArgs kwarg is the only mec` | risk | ? | - |
| - | [#50309](https://github.com/vllm-project/vllm/issues/50309) `[Installation]: Regarding unsafe use of pickle` |  | ? | - |
| - | [#50425](https://github.com/vllm-project/vllm/issues/50425) `[Bug][PD][Mooncake] Client disconnect on decode node does not release prefill KV cache` | bug,infra,perf | ? | - |
| - | [#50427](https://github.com/vllm-project/vllm/issues/50427) `[Bug]: FlexAttention paged K/V offsets overflow int32 once `num_gpu_blocks ≥ 2**31 / (block_size · 2 · num_kv_` | bug,risk | ? | - |
| - | [#50430](https://github.com/vllm-project/vllm/issues/50430) `[Bug]: vllm hangs at using NCCL message on 8xB200` | bug,nvidia,quant | ? | - |
| - | [#50433](https://github.com/vllm-project/vllm/issues/50433) `[Performance][MooncakeStoreConnector] Overlapping async cold-prefix loads cause duplicate Gets into distinct G` | perf | ? | - |
| - | [#50438](https://github.com/vllm-project/vllm/issues/50438) `[RFC]: Lookahead-aware prefix-cache hashing for EAGLE-style draft models` | perf | ? | - |
| - | [#50442](https://github.com/vllm-project/vllm/issues/50442) `[Feature]: k3 kvcache-dtype fp8 support on hopper` | nvidia,quant | ? | - |
| - | [#50454](https://github.com/vllm-project/vllm/issues/50454) `[Bug]: EngineCore crash: AssertionError at num_locally_computed_tokens in OffloadingConnector (kv offloading +` | bug | ? | - |
| - | [#50509](https://github.com/vllm-project/vllm/issues/50509) `[Feature]: Allow an explicit expert override of the startup KV capacity check` |  | ? | - |
| - | [#50557](https://github.com/vllm-project/vllm/issues/50557) `[Bug]: MiniMax-M3-NVFP4 illegal memory access` | bug,quant,risk | ? | - |
| - | [#50577](https://github.com/vllm-project/vllm/issues/50577) `[Bug]: AxionML/Gemma-4-12B-NVFP4 fails with shape mismatch in flashinfer_scaled_fp4_mm on RTX 5060 Ti (sm_120)` | bug,nvidia,quant | ? | - |
| - | [#50616](https://github.com/vllm-project/vllm/issues/50616) `[Bug]: runai_streamer multi-node: aux (non-tensor) files are not pulled on peer nodes` | bug | ? | - |
| - | [#50623](https://github.com/vllm-project/vllm/issues/50623) `[Bug] gdn_attn: cudagraph padding branch guards on num_decodes but slices by batch_size` | rocm | ? | - |
| - | [#50677](https://github.com/vllm-project/vllm/pull/50677) `[Bugfix][Benchmarks] Count tokens, not chunks, in peak output throughput` | bug,perf | ? | - |
| - | [#50708](https://github.com/vllm-project/vllm/issues/50708) `[Bug] Speculative decoding with a large num_speculative_tokens fails with a bare negative max_num_scheduled_to` | bug | ? | - |
| - | [#50714](https://github.com/vllm-project/vllm/issues/50714) `[Bug]: NixlConnector rejects packed hybrid KV cache after HMA rewrites block size` | perf | ? | - |
| - | [#50781](https://github.com/vllm-project/vllm/issues/50781) `FlashInfer MLA decode workspace buffer overflow with decode-context-parallel` | nvidia,risk | ? | - |
| - | [#50821](https://github.com/vllm-project/vllm/issues/50821) `[Bug]: Native CPU offloading can compute inconsistent num_cpu_blocks across PP ranks` | bug | ? | - |
| - | [#50856](https://github.com/vllm-project/vllm/issues/50856) `[Doc]: recipe for MiniMax-M3- crushes on 8xH200` |  | ? | - |
| - | [#50860](https://github.com/vllm-project/vllm/issues/50860) `[Bug]: Resumable (realtime) sessions retain raw mm_feature.data for every committed frame → unbounded engine-c` | bug | ? | - |
| - | [#50881](https://github.com/vllm-project/vllm/issues/50881) `[Bug]: MiniMax-M3 fp8 KV cache on SM80 (A100/A800): coherent with --enforce-eager, garbage under CUDA graphs —` | bug,nvidia,perf,quant,risk | ? | - |
| - | [#50925](https://github.com/vllm-project/vllm/issues/50925) `[Bug]: NVFP4 MoE falls back to Marlin on sm_121 (GB10) in published builds, making the model unservable on a u` | quant | ? | - |
| P1 | [#50953](https://github.com/vllm-project/vllm/issues/50953) `[Bug][Rocm] LMcache running issues for the kimik3 Dspark` | rocm | ? | - |
| - | [#50954](https://github.com/vllm-project/vllm/issues/50954) `[Bug]: System crash: Rust panic loading a tiktoken vocab file with duplicate ranks` | bug | ? | - |
| - | [#50963](https://github.com/vllm-project/vllm/issues/50963) `[Feature]: shared expert fusion via Flashinfer kernels` | nvidia,perf | ? | - |
| - | [#50968](https://github.com/vllm-project/vllm/issues/50968) `[Bug]: Kimi-K2.6 TP=4 segfaults in gptq_marlin_repack on GB200 ARM64 with vLLM 0.26.0` | bug,nvidia,quant,risk | ? | - |
| P1 | [#51028](https://github.com/vllm-project/vllm/issues/51028) `[Bug]: `SWIGLUOAI_UNINTERLEAVE requires clamp_limit` crash for compressed-tensors W4A4 MXFP4 MoE (blocks MiniM` | bug,quant | ? | - |
| - | [#51106](https://github.com/vllm-project/vllm/issues/51106) `[Bug]: DeepSeek-V4-Flash-0731 crashes on RTX PRO 5000 because FlashInfer cannot reshape a tensor with 0 elemen` | bug,nvidia | ? | - |
| - | [#51122](https://github.com/vllm-project/vllm/issues/51122) `[Bug]: `enable_prompt_embeds` + `enable_lora` on Llama crashes with `illegal memory access` under concurrency` | bug,risk | ? | - |
| - | [#51163](https://github.com/vllm-project/vllm/issues/51163) `[Bug]: cache_config_info reports block_size=4 despite --block-size 256, and num_gpu_blocks × block_size ≠ kv_c` |  | ? | - |
| - | [#51188](https://github.com/vllm-project/vllm/issues/51188) `[Bug]: compressed-tensors models with format: dense sparsity_config fail to load` | quant | ? | - |
| - | [#51211](https://github.com/vllm-project/vllm/issues/51211) `Question: content-based LoRA adapter selection (routing from the query, not the request naming the adapter)` |  | ? | - |
| - | [#51220](https://github.com/vllm-project/vllm/issues/51220) `[RFC][Rust Frontend] Complete RL control-plane endpoint parity` |  | ? | - |
| - | [#51409](https://github.com/vllm-project/vllm/issues/51409) `[Bug]: LoRA set_lora on merged QKV/gate_up raises IndexError when lora_a is a single tensor` |  | ? | - |
| - | [#51429](https://github.com/vllm-project/vllm/issues/51429) `[Bug]: verify_with_parallel_config rejects DCP-over-PCP topologies that ParallelConfig accepts` |  | ? | - |
| - | [#51594](https://github.com/vllm-project/vllm/issues/51594) `[Bug]: LoRA lm_head delta is silently dropped from prompt_logprobs` | risk | ? | - |
| - | [#51621](https://github.com/vllm-project/vllm/pull/51621) `[Misc] Remove stale level reference from CompilationConfig validator` |  | ? | - |
| - | [#51626](https://github.com/vllm-project/vllm/pull/51626) `[Bugfix] Fix common_broadcastable_dtype returning a lossy dtype` | bug | ? | - |
| - | [#52568](https://github.com/vllm-project/vllm/issues/52568) `[Bug]: Qwen3.5-9B hybrid-GDN + dynamic LoRA on H20 produces NaN output ("!" tokens) for long sequences — punic` | bug,perf,risk,rocm | ? | - |
| - | [#53013](https://github.com/vllm-project/vllm/issues/53013) `[Bug]: CUDA graph memory profiling estimation is too huge` | bug,nvidia | ? | - |
| - | [#53273](https://github.com/vllm-project/vllm/pull/53273) `[Model][Gemma4] Fuse post-attention residual add into pre-FFN RMSNorm` | perf | ? | - |
| - | [#53918](https://github.com/vllm-project/vllm/pull/53918) `[ROCm][Perf] Enable AITER fuse_qk_norm_rope_kvcache for Gemma4 (head_dim 512 + V-norm)` | perf,rocm | ? | - |
| - | [#54652](https://github.com/vllm-project/vllm/issues/54652) `WSL2: GPUModelRunnerV2 hard-requires UVA at init_device, so default-config GPU serving fails at startup (Runti` |  | ? | - |
| - | [#54777](https://github.com/vllm-project/vllm/issues/54777) `[RFC]: GDS kv offloading` |  | ? | - |
| - | [#55439](https://github.com/vllm-project/vllm/issues/55439) `[Doc]: multi_modal_uuids / per-item uuid caching needs a multi-tenant security note` |  | ? | - |
| - | [#55742](https://github.com/vllm-project/vllm/pull/55742) `[ROCm] W4A16: add group size and sym/asym to profiler scope labels` | quant,rocm | ? | - |
| - | [#56350](https://github.com/vllm-project/vllm/pull/56350) `[CI/Build] Broaden model-family labeling and add regression checks` | bug,infra | ? | - |
| - | [#56892](https://github.com/vllm-project/vllm/issues/56892) `[Bug/Perf] DeepSeek-V4.1-Flash on SM120 (RTX PRO 6000 Blackwell, 8xTP): extremely low decode throughput with -` | bug,nvidia,perf | ? | - |
| - | [#57117](https://github.com/vllm-project/vllm/issues/57117) `[Doc]: security.md miscategorizes dev-only endpoints as production and omits /fault_tolerance/*, /metrics` |  | ? | - |
| - | [#57153](https://github.com/vllm-project/vllm/pull/57153) `[Doc] Fix security endpoint inventory: dev-only RL routes, fault_tolerance, metrics` | bug | ? | - |
| - | [#57968](https://github.com/vllm-project/vllm/pull/57968) `[RL] Deliver routed experts through shared objects scoped by cache_salt` | infra,perf | ? | - |
| - | [#58246](https://github.com/vllm-project/vllm/issues/58246) `[Bug]: An Anthropic messages test is not compatible with Anthropic SDK 1.x` | bug | ? | - |
| - | [#58375](https://github.com/vllm-project/vllm/pull/58375) `Add Mooncake EP all-to-all backend` | nvidia | ? | - |
| - | [#58449](https://github.com/vllm-project/vllm/pull/58449) `[Spec Decode][Qwen3.8] Enable fused draft metadata updates for the QSA side cache` | perf | ? | - |
| - | [#58841](https://github.com/vllm-project/vllm/issues/58841) `[Tracking] Gemma4 AITER QK-norm+RoPE+KVCache fusion + RoPE IR-op migration (ROCm)` | perf,rocm | ? | - |
| - | [#59573](https://github.com/vllm-project/vllm/pull/59573) `[Bugfix][KV Offload] Preserve other writers temporary files on open failure` | bug | ? | - |
| - | [#60004](https://github.com/vllm-project/vllm/issues/60004) `[Bug]: OffloadingConnector with LHBNC returns wrong output on CPU hits` | risk | ? | - |
| - | [#60025](https://github.com/vllm-project/vllm/pull/60025) `[XPU] Enable UCX ze_ipc for NIXL KV transfer` | infra,nvidia | ? | - |
| - | [#60042](https://github.com/vllm-project/vllm/pull/60042) `[ROCm] Use aiter.paged_mqa_logits for the sparse indexer decode logits` | rocm | ? | - |
| P1 | [#60294](https://github.com/vllm-project/vllm/pull/60294) `[ROCm] gfx950: use aiter.mqa_logits for the sparse indexer prefill` | rocm | main | - |
| P1 | [#60358](https://github.com/vllm-project/vllm/pull/60358) `[ROCm] [Feat] Enable HiSparse on ROCm` | infra,perf,rocm | main | - |
| - | [#60914](https://github.com/vllm-project/vllm/issues/60914) `[Bug]: compressed-tensors MXFP4 MoE (`CutlassExpertsMxfp4`) crashes with an illegal memory access on GB200 (SM` | bug,nvidia,quant,risk | ? | - |
| - | [#61112](https://github.com/vllm-project/vllm/issues/61112) `[Bug]: V2 rejection_sample drops target tokens with ids >= draft vocab width (probabilistic drafts from a narr` |  | ? | - |
| - | [#61131](https://github.com/vllm-project/vllm/issues/61131) `[Bug]: CPU without Triton: slot-mapping fallback has a stale signature after #57169, V1 inference fails on the` | rocm | ? | - |
| - | [#61152](https://github.com/vllm-project/vllm/pull/61152) `[Bugfix][Spec Decode] Preserve target-only tokens with narrower draft vocabularies` | bug,infra | ? | - |
| - | [#61276](https://github.com/vllm-project/vllm/pull/61276) `[Transformers backend] Run the output head of causal models` |  | ? | - |
| - | [#61310](https://github.com/vllm-project/vllm/pull/61310) `[XPU][LoRA] Support FP8 and W4A16 MoE LoRA via XpuFusedMoe hooks` | nvidia,perf,quant | ? | - |
| - | [#61336](https://github.com/vllm-project/vllm/pull/61336) `[Bugfix][Kernel] MXFP4 cutlass MoE: fix experts quant out-of-bounds read for expert counts not divisible by 4 ` | bug,nvidia,perf,quant | ? | - |
| - | [#61584](https://github.com/vllm-project/vllm/pull/61584) `[Bugfix] Reserve peer microbatch workspaces after profiling` | bug,infra,nvidia,rocm | ? | - |
| - | [#61730](https://github.com/vllm-project/vllm/issues/61730) `[Bug]: `lightning_attention` prefill applies one decay step too few to the stored state (tokens after position` | bug | ? | - |
| - | [#61735](https://github.com/vllm-project/vllm/pull/61735) `[Bugfix] Apply the missing prefill decay step in lightning attention` | bug | ? | - |
| - | [#61799](https://github.com/vllm-project/vllm/pull/61799) `[Bugfix][LoRA] Account for CLIP CLS rows in LLaVA tower mappings` | bug | ? | - |
| P1 | [#61962](https://github.com/vllm-project/vllm/pull/61962) `[AMD][DSV4.1Flash] Quantize MoE activations to MXFP8 before the MoRI dispatch` | infra,quant,rocm | main | - |
| - | [#62160](https://github.com/vllm-project/vllm/pull/62160) `[Bugfix][KV Offload] Deduplicate replicated GQA heads in canonical storage` | bug | ? | - |
| - | [#62530](https://github.com/vllm-project/vllm/pull/62530) `[ROCm][CI] Bump the ROCm 10.1 image to torch 2.14` | infra,rocm | ? | - |
| - | [#62536](https://github.com/vllm-project/vllm/pull/62536) `[ROCm] Update ROCm to 10.1 and MORI to v1.2.4 and amd-smi fixes` | infra,rocm | ? | - |
| - | [#62666](https://github.com/vllm-project/vllm/pull/62666) `[ROCm][Perf] Extend ROCM_SEGMENTED_ATTN to D=512 for Gemma 4` | perf,rocm | ? | - |
| - | [#62861](https://github.com/vllm-project/vllm/pull/62861) `[Test][KV Offload] Cover sliding-window canonical TP round trips` |  | ? | - |
| - | [#62891](https://github.com/vllm-project/vllm/pull/62891) `[MyPy][9/N] Parent rollups and enable `tests/`` | nvidia | ? | - |
| - | [#63074](https://github.com/vllm-project/vllm/pull/63074) `[Model] dots.ocr: support encoder CUDA graph` | nvidia | ? | - |
| - | [#63353](https://github.com/vllm-project/vllm/pull/63353) `[Bugfix] Honor child engine IDs in MultiConnector` | bug | ? | - |
| - | [#63674](https://github.com/vllm-project/vllm/pull/63674) `[Feature][ROCm] Add MoRI-IO data transport for the EC CPU connector` | rocm | ? | - |
| - | [#63729](https://github.com/vllm-project/vllm/pull/63729) `[ROCm][Muse Spark] Support EPLB with FP8 and BF16 experts` | quant,rocm | ? | - |
| - | [#63916](https://github.com/vllm-project/vllm/pull/63916) `[Bugfix][Multimodal] Return 422 when a media URL is unreachable after retries` | bug | ? | - |
| - | [#63945](https://github.com/vllm-project/vllm/issues/63945) `[Bug]: FLEX_ATTENTION fails on EmbeddingGemma 2 (encoder-only): create_block_mask compiled with mode="reduce-o` |  | ? | - |
| - | [#63985](https://github.com/vllm-project/vllm/pull/63985) `[Bugfix] Preserve FlexAttention block masks across compiled builds` | bug | ? | - |
| P1 | [#64089](https://github.com/vllm-project/vllm/pull/64089) `[ROCm][Kernel] Add AITER Triton MXFP8 linear kernel for CDNA4` | perf,quant,rocm | main | - |
| - | [#64335](https://github.com/vllm-project/vllm/pull/64335) `[Bugfix][RL] Destroy the previous NCCL communicator when the weight-transfer engine is re-initialized` | bug,nvidia | ? | - |
| - | [#64435](https://github.com/vllm-project/vllm/pull/64435) `[DSv4.1][PCP] Support image input` | infra | ? | - |
| - | [#64493](https://github.com/vllm-project/vllm/pull/64493) `[Bugfix][Tokenizer] Honor generation controls in DeepSeek V3.2` | bug,infra | ? | - |
| - | [#64621](https://github.com/vllm-project/vllm/pull/64621) `[Perf][GDN] Use FlashInfer's regular prefill route for short batches` | nvidia,perf | ? | - |
| P1 | [#64662](https://github.com/vllm-project/vllm/pull/64662) `[ROCm][Perf] Add MI325X TP4 FP8 fused MoE config for Qwen3.8-Flash-Next` | perf,quant,rocm | main | - |
| - | [#64676](https://github.com/vllm-project/vllm/pull/64676) `[Bugfix][UMBP] Reject DRAM watermarks that keep MORI from evicting` | bug,infra,rocm | ? | - |
| P1 | [#64722](https://github.com/vllm-project/vllm/pull/64722) `[ROCm][MoRIIO] Support DCP for decode instance in PD disaggregated serving with MoRI WRITE mode` | rocm | main | - |
| - | [#64752](https://github.com/vllm-project/vllm/pull/64752) `[ROCm] Skip RTLD_GLOBAL libtorch_cpu.so promotion when HSA_TOOLS_LIB is set` | rocm | ? | - |
| - | [#64847](https://github.com/vllm-project/vllm/pull/64847) `[XPU] Add tests for DCP and cache op` | infra,nvidia,perf | ? | - |
| - | [#64878](https://github.com/vllm-project/vllm/pull/64878) `[Bugfix][MRV2] Preserve MTP query lengths in idle DP batches` | bug,infra | ? | - |
| - | [#64998](https://github.com/vllm-project/vllm/pull/64998) `[Rust Frontend] Add `/v1/messages` support` | infra | ? | - |
| - | [#65021](https://github.com/vllm-project/vllm/pull/65021) `[Doc][ROCm] Add verified MI300X and MI325X entries to Qwen3.8-27B recipe` | infra,rocm | ? | - |
| - | [#65182](https://github.com/vllm-project/vllm/pull/65182) `[Perf][MRV2][Mamba2] Fuse aligned metadata CUDA graph inputs` | nvidia,perf | ? | - |
| - | [#65192](https://github.com/vllm-project/vllm/pull/65192) `[Bugfix][Distributed] Raise a clear error when FlashInfer PCIe IPC all-reduce lacks CUDA peer access` | bug,nvidia | ? | - |
| - | [#65391](https://github.com/vllm-project/vllm/issues/65391) `[Bug]: Resolve Triton kernel block sizes per platform instead of hardcoding them` | bug,perf,rocm | ? | - |
| P1 | [#65427](https://github.com/vllm-project/vllm/pull/65427) `[Kernel][Perf] Do not split rows no longer than k in `top_k_per_row_decode`` | infra,perf,rocm | main | - |
| - | [#65510](https://github.com/vllm-project/vllm/pull/65510) `[Mamba] Store ReplaySSM ring trackers in the Mamba page for Mamba2 and GDN; put the dt ring last` | infra,perf | ? | - |
| - | [#65690](https://github.com/vllm-project/vllm/pull/65690) `[Bugfix][ROCm][MoRIIO] READ: fail only the requests of a failed handshake, not the decode engine` | bug,rocm | ? | - |
| - | [#65708](https://github.com/vllm-project/vllm/pull/65708) `[Triton] Enable tunable BLOCK_SIZEs based on current plarform` | rocm | ? | - |
| - | [#65764](https://github.com/vllm-project/vllm/pull/65764) `[Model] Add LoRA support for Reflection Beam` |  | ? | - |
| - | [#65783](https://github.com/vllm-project/vllm/pull/65783) `[Bugfix][MM] Do not offer cuDNN FP8 ViT attention on SM 12x` | bug,nvidia,quant | ? | - |
| - | [#65865](https://github.com/vllm-project/vllm/pull/65865) `[Recipe] Update Zhenwu Kimi-K3.1-Pro settings` | infra | ? | - |
| - | [#65894](https://github.com/vllm-project/vllm/pull/65894) `[Docs] Prepare PaddleOCR-VL recipe for the Ascend owner overlay` | infra | ? | - |
| P1 | [#65958](https://github.com/vllm-project/vllm/pull/65958) `[Recipe] Kimi-K3.1-Pro: add MI325X (gfx942) single-node TP8 with DCP8` | infra,rocm | main | - |
| - | [#66013](https://github.com/vllm-project/vllm/pull/66013) `[Bugfix][EPLB] Fix startup hangs with a pipeline stage that has no MoE layers` | bug,infra | ? | - |
| - | [#66041](https://github.com/vllm-project/vllm/pull/66041) `[Perf][DSA] Keep ShardQ projections sequence-sharded under SP` | perf | ? | - |
| - | [#66192](https://github.com/vllm-project/vllm/issues/66192) `[Bug]: SM100 default prefill CUDA-graph grid (up to 8192 tokens, #63406) adds ~5 GiB/GPU graph memory and brea` | nvidia,quant | ? | - |
| P0 | [#66200](https://github.com/vllm-project/vllm/pull/66200) `[Bugfix] Use 64-bit row offsets in the block-FP8 Triton GEMM` | bug,perf,quant,rocm | main | - |
| - | [#66352](https://github.com/vllm-project/vllm/pull/66352) `[Perf][DSA] Rank BF16 prefill indexer logits with DeepSelect by default on SM100` | infra,nvidia,perf | ? | - |
| - | [#66438](https://github.com/vllm-project/vllm/pull/66438) `[−0.2 min][CI] Speed up image builds: arm64 CPU registry cache + sccache, uncapped Rust relink` | infra,perf | ? | - |
| P0 | [#66484](https://github.com/vllm-project/vllm/pull/66484) `[ROCm][Perf] Tune MXFP4 MoE tiles on gfx942` | perf,quant,rocm | main | - |
| P0 | [#66485](https://github.com/vllm-project/vllm/pull/66485) `[ROCm][Perf] Use 64 split-KV segments for small decode batches on gfx942` | perf,rocm | main | - |
| - | [#66502](https://github.com/vllm-project/vllm/pull/66502) `[Feature][KV Connector][Mooncake] Support HiSparse host-pool imports` |  | ? | - |
| - | [#66562](https://github.com/vllm-project/vllm/pull/66562) `[Perf][MoE] Raise the SM100 Triton fallback bound in TritonOrCutlassExperts to 32 tokens` | nvidia,perf,rocm | ? | - |
| - | [#66621](https://github.com/vllm-project/vllm/pull/66621) `[Kernel][Perf] Add fused MoE FP8 config for DeepSeek-V2-Lite on RTX 5090` | perf,quant | ? | - |
| P1 | [#66736](https://github.com/vllm-project/vllm/pull/66736) `[ROCm][Perf][Kimi-K3] Merge the MoE router, latent, and shared gate_up bf16 GEMMs` | perf,rocm | main | - |
| P1 | [#66792](https://github.com/vllm-project/vllm/pull/66792) `[Perf][Sampler] Exact Triton top-k/top-p kernel, ~3x faster` | perf,rocm | main | - |
| - | [#66820](https://github.com/vllm-project/vllm/pull/66820) `[Perf] Packed varlen audio encoder for fixed-window audio encoder (Qwen2-Audio)` | infra,perf | ? | - |
| - | [#66923](https://github.com/vllm-project/vllm/pull/66923) `[Docs][Multimodal] Point the UUID docs at the security guidance and fix a stale note` | bug | ? | - |
| - | [#66959](https://github.com/vllm-project/vllm/pull/66959) `[Bugfix][KV Offload] Keep shared sliding-window blocks offloadable` | bug | ? | - |
| - | [#66991](https://github.com/vllm-project/vllm/issues/66991) `[Feature]: EC events: publish encoder cache presence and eviction from the EC connector` | perf | ? | - |
| - | [#66993](https://github.com/vllm-project/vllm/pull/66993) `[Bugfix] Fix FlashAttention DiffKV DCP output shape` | bug | ? | - |
| - | [#67084](https://github.com/vllm-project/vllm/pull/67084) `[Bugfix] Keep warmup block IDs within each KV block pool` | bug,nvidia | ? | - |
| - | [#67112](https://github.com/vllm-project/vllm/pull/67112) `[Bugfix][Multimodal] Size the Gemma 4 profiling dummies to their token budgets` | bug | ? | - |
| P1 | [#67145](https://github.com/vllm-project/vllm/pull/67145) `[ROCm][Attention] AITER FA: FP8-query prefill attention (use_prefill_query_quantization)` | quant,rocm | main | - |
| - | [#67218](https://github.com/vllm-project/vllm/pull/67218) `[Bugfix][ROCm][MoRIIO] WRITE mode free prefill blocks released during prefill or under reused transfer id` | bug,infra,rocm | ? | - |
| - | [#67274](https://github.com/vllm-project/vllm/pull/67274) `[Bugfix][Docker] Keep vLLM's OpenTelemetry versions when installing KV connectors` | bug,infra | ? | - |
| - | [#67300](https://github.com/vllm-project/vllm/pull/67300) `[Spec Decode] Hierarchical LM head for drafters` | infra,nvidia,perf,quant,rocm | ? | - |
| - | [#67380](https://github.com/vllm-project/vllm/pull/67380) `[ROCm][Muse Spark] Ulysses sequence parallelism for TEP prefill` | infra,rocm | ? | - |
| - | [#67392](https://github.com/vllm-project/vllm/pull/67392) `[ROCm][Perf][Muse Spark] Run the PTPC FP8 routed experts through AITER with `--moe-backend aiter`` | perf,quant,rocm | ? | - |
| - | [#67428](https://github.com/vllm-project/vllm/pull/67428) `[XPU][CI] Build and reuse XPU base image across CI runs` | infra,nvidia | ? | - |
| - | [#67506](https://github.com/vllm-project/vllm/pull/67506) `[Perf] Batch per-output sample logprobs in EngineCoreOutputs for transport` | perf | ? | - |
| - | [#67515](https://github.com/vllm-project/vllm/pull/67515) `[Bugfix][Spec Decode] Isolate Mistral EAGLE draft configuration` | bug | ? | - |
| - | [#67532](https://github.com/vllm-project/vllm/pull/67532) `[KV Connector][Mooncake] Support KV cache reuse across different PP sizes or layer partitions` | perf | ? | - |
| - | [#67535](https://github.com/vllm-project/vllm/pull/67535) `[KV Offload] Add tiering lookup sync time counters, deprecate the sync delay histogram` |  | ? | - |
| - | [#67580](https://github.com/vllm-project/vllm/pull/67580) `[ROCm][Perf][Muse Spark] Add MI350P fused-MoE config for E=64,N=4096` | perf,rocm | ? | - |
| - | [#67585](https://github.com/vllm-project/vllm/pull/67585) `[Model] Add Alpamayo 2 Edge (reasoning model)` |  | ? | - |
| - | [#67613](https://github.com/vllm-project/vllm/issues/67613) `[Bug][Rust Frontend]: Tokenization endpoints return 404 for loaded LoRA adapters` |  | ? | - |
| - | [#67616](https://github.com/vllm-project/vllm/pull/67616) `[Bugfix][Rust Frontend] Accept LoRA adapter IDs for tokenization` | bug | ? | - |
| - | [#67685](https://github.com/vllm-project/vllm/pull/67685) `[ROCm][Model] Add Inkling 2 Small support on ROCm` | infra,nvidia,quant,rocm | ? | - |
| - | [#67686](https://github.com/vllm-project/vllm/pull/67686) `[Bugfix][Compile] Keep instances built before support_torch_compile decoration callable` | bug | ? | - |
| P1 | [#67704](https://github.com/vllm-project/vllm/pull/67704) `[ROCm][Spec Decode] Add get_top_tokens to the GLM-5.2 / DeepSeek-V3.2 AMD MTP drafter` | infra,rocm | main | - |
| - | [#67782](https://github.com/vllm-project/vllm/pull/67782) `[Bugfix][CPU] Skip unused embedding packs and refresh tied LM heads` | bug,infra | ? | - |
| - | [#67844](https://github.com/vllm-project/vllm/pull/67844) `[ROCm] Enable Octave KV on RDNA4 with native HIP kernels` | infra,perf,rocm | ? | - |
| - | [#67851](https://github.com/vllm-project/vllm/issues/67851) `Race in auto NUMA binding when workers start concurrently: AssertionError in _mp_set_executable` | bug,risk | ? | - |
| - | [#67859](https://github.com/vllm-project/vllm/pull/67859) `[Bugfix] Run FlexAttention on hybrid models with large KV blocks` | bug | ? | - |
| - | [#67865](https://github.com/vllm-project/vllm/issues/67865) `[RFC]: Opt-in online quantization of the target model LM head` | quant | ? | - |
| - | [#67891](https://github.com/vllm-project/vllm/pull/67891) `[XPU] Prefer W8A8 FP8 linear kernel on Xe3p, W8A16 elsewhere (non-block and block FP8)` | nvidia,perf,quant | ? | - |
| - | [#67930](https://github.com/vllm-project/vllm/pull/67930) `[Doc][ROCm] DeepSeek-V4.1-Flash: enable adaptive DSpark verification on MI300X, MI325X, MI350X and MI355X` | infra,rocm | ? | - |
| - | [#67934](https://github.com/vllm-project/vllm/issues/67934) `[RFC]: Expose EPLB expert topology and per-expert token load metrics` |  | ? | - |
| - | [#67942](https://github.com/vllm-project/vllm/pull/67942) `[Bugfix][UMBP] Restore Mamba hybrid prefixes at boundaries inside attention blocks` | bug | ? | - |
| - | [#67943](https://github.com/vllm-project/vllm/pull/67943) `[Perf][UMBP] Ask the other ranks only about objects the first rank holds` | perf | ? | - |
| P1 | [#67944](https://github.com/vllm-project/vllm/pull/67944) `[Perf][UMBP] Default the embedded DRAM pool to 0.99/0.97 eviction watermarks` | perf | main | - |
| P1 | [#68033](https://github.com/vllm-project/vllm/pull/68033) `[ROCm][DSv4.1] gfx942 large-step MoE for decode steps above the mono limit` | infra,rocm | main | - |
| - | [#68038](https://github.com/vllm-project/vllm/pull/68038) `[RL] Sharded RDT on the load plan` | infra | ? | - |
| - | [#68083](https://github.com/vllm-project/vllm/pull/68083) `[Bugfix][Multimodal] Pass FlashInfer metadata in the Qwen3-Omni audio encoder` | bug,nvidia | ? | - |
| P0 | [#68150](https://github.com/vllm-project/vllm/pull/68150) `[ROCm][Quantization] Re-quantize block-FP8 MoE experts to int4 on gfx942` | quant,rocm | main | - |
| - | [#68165](https://github.com/vllm-project/vllm/issues/68165) `[Bug]: DeepSeek V4.1 eager image span assembly triggers GPU sync guard on SM80` |  | ? | - |
| - | [#68178](https://github.com/vllm-project/vllm/pull/68178) `[KV Offload] Report CPU chunk eviction metrics` |  | ? | - |
| P0 | [#68189](https://github.com/vllm-project/vllm/pull/68189) `[Bugfix][ROCm][DSv4.1] Fix online fp8_per_channel on gfx942 with and without --monokernel` | bug,infra,quant,rocm | main | - |
| - | [#68262](https://github.com/vllm-project/vllm/pull/68262) `[KV Connector][Bugfix] Mooncake store: do not count scheduled spec-decode drafts in a new request's save lengt` | bug | ? | - |
| - | [#68273](https://github.com/vllm-project/vllm/issues/68273) `[Feature][Rust Frontend]: Support mm_payload "metadata" in render and metadata-only features in generate` |  | ? | - |
| - | [#68274](https://github.com/vllm-project/vllm/pull/68274) `[Feature][Rust Frontend] Support mm_payload "metadata" in render and metadata-only features in generate` |  | ? | - |
| - | [#68320](https://github.com/vllm-project/vllm/pull/68320) `[Refactor] Allow worker subclasses to override Triton validation` | rocm | ? | - |
| P1 | [#68374](https://github.com/vllm-project/vllm/pull/68374) `[Bugfix][ROCm][MoRIIO] Skip layers sharing another layer's KV cache in WRITE mode` | bug,perf,rocm | main | - |
| - | [#68396](https://github.com/vllm-project/vllm/pull/68396) `[CI][Test] Make Inductor deterministic in the PP equivalence test (Cohere norms)` | infra | ? | - |
| - | [#68467](https://github.com/vllm-project/vllm/pull/68467) `[Perf][BatchInvariant] Use breakable CUDA graphs for MXFP4 models` | nvidia,perf,quant | ? | - |
| - | [#68468](https://github.com/vllm-project/vllm/pull/68468) `[Bugfix][DeepSeek v4.1] Align with `deepseek-recipe`: treat special tokens as plain text when part of user mes` | bug | ? | - |
| - | [#68476](https://github.com/vllm-project/vllm/pull/68476) `[2/4][Rust Frontend] Add basic shm mm cache support` | perf | ? | - |
| - | [#68477](https://github.com/vllm-project/vllm/pull/68477) `[Frontend][Multimodal] Load processed multimodal tensors from S3 in /inference/v1/generate` |  | ? | - |
| - | [#68488](https://github.com/vllm-project/vllm/pull/68488) `[Bugfix][Rust Frontend] Keep the most likely candidate's logprob when /v1/completions top_logprobs keys collid` | bug | ? | - |
| - | [#68577](https://github.com/vllm-project/vllm/pull/68577) `[Model][LoRA] Enable LoRA for Nomic BERT embedding models` |  | ? | - |
| - | [#68578](https://github.com/vllm-project/vllm/pull/68578) `[RL][Weight Transfer] IPC: sync the trainer before an unpacked send on one rank` |  | ? | - |
| - | [#68583](https://github.com/vllm-project/vllm/pull/68583) `[Bugfix][Multimodal] Size video placeholders from the processor's sampled output in LLaVA, Qwen3-VL, Molmo2 an` | bug | ? | - |
| - | [#68598](https://github.com/vllm-project/vllm/pull/68598) `[XPU] Enable DSpark batch-sharded sequential sampling` | infra,nvidia | ? | - |
| - | [#68606](https://github.com/vllm-project/vllm/pull/68606) `[Feature][EPLB] Run async policy computation in a persistent subprocess` | infra,perf | ? | - |
| - | [#68623](https://github.com/vllm-project/vllm/pull/68623) `[Bugfix][Multimodal] Match multimodal token counts to the processor for Unlimited-OCR, DeepSeek-OCR, MiniCPM-V` | bug | ? | - |
| - | [#68627](https://github.com/vllm-project/vllm/issues/68627) `[Bug]: KeyError loading a w4afp8 checkpoint with --speculative-config.method mtp (MTP loader skips the quantiz` | quant | ? | - |
| P1 | [#68632](https://github.com/vllm-project/vllm/pull/68632) `[Bugfix][Quantization][Model] Apply the quantization checkpoint mapper in the DeepSeek-V3.2 MTP loaders` | bug,quant | main | - |
| - | [#68635](https://github.com/vllm-project/vllm/pull/68635) `[Feature][DP] Make coordinator startup timeout configurable` |  | ? | - |
| P1 | [#68646](https://github.com/vllm-project/vllm/pull/68646) `[ROCm][MiniMax] Enable UMBP KV offloading with M3 and M3.1 mono decode` | infra,rocm | main | - |
| - | [#68664](https://github.com/vllm-project/vllm/pull/68664) `[Bugfix][Pooling] Apply --default-chat-template-kwargs to pooling chat requests` | bug | ? | - |
| - | [#68666](https://github.com/vllm-project/vllm/pull/68666) `[ROCm][Recipe] Mistral Large 4: MI325X block-FP8 path with greedy DSpark` | infra,quant,rocm | ? | - |
| - | [#68680](https://github.com/vllm-project/vllm/pull/68680) `[ROCm][Recipe] Llama-3.3-70B-Instruct: add AMD FP8 variant (MI300X/MI325X/MI350X/MI355X, TP1)` | infra,quant,rocm | ? | - |
| - | [#68681](https://github.com/vllm-project/vllm/pull/68681) `[ROCm][Recipe] Qwen3-235B-A22B-Instruct-2507: add AMD MXFP4 variant (MI350X/MI355X, TP1)` | infra,quant,rocm | ? | - |
| - | [#68682](https://github.com/vllm-project/vllm/pull/68682) `[ROCm][Recipe] Add Qwen3-30B-A3B-Thinking-2507 with an AMD PTPC FP8 variant (MI300X/MI325X/MI350X/MI355X, TP1)` | infra,quant,rocm | ? | - |
| - | [#68753](https://github.com/vllm-project/vllm/pull/68753) `[XPU][Tests] Enable 4 new tests on XPU` | nvidia | ? | - |
| P0 | [#68806](https://github.com/vllm-project/vllm/pull/68806) `[Bugfix][ROCm][MiniMax-M3] Drop the gfx942 native QK-norm/RoPE fallback` | bug,rocm | main | - |
| - | [#68817](https://github.com/vllm-project/vllm/issues/68817) `[Bug]: SM120 FlashInfer sparse MLA cannot select dense-MHA prefill` | bug,nvidia | ? | - |
| - | [#68818](https://github.com/vllm-project/vllm/pull/68818) `[Bugfix][SM120][MLA] Enable dense prefill for FlashInfer sparse MLA` | bug,nvidia | ? | - |
| - | [#68845](https://github.com/vllm-project/vllm/pull/68845) `[Perf][KV Offload] Coalesce adjacent hit source ranges` | perf | ? | - |
| - | [#68860](https://github.com/vllm-project/vllm/pull/68860) `[Perf][KV Offload] Avoid unnecessary store fences during async loads` | bug,perf | ? | - |
| - | [#68918](https://github.com/vllm-project/vllm/pull/68918) `[CPU][Zen] Pass f32 weight scales to zentorch dynamic qlinear` | infra,quant | ? | - |
| P1 | [#68968](https://github.com/vllm-project/vllm/pull/68968) `[MoE][FP8] Let out-of-tree platforms register FP8 MoE experts` | quant | main | - |
| - | [#68978](https://github.com/vllm-project/vllm/pull/68978) `[LoRA][MoE] Match plain checkpoint names on LoRA-wrapped experts` |  | ? | - |
| - | [#68988](https://github.com/vllm-project/vllm/pull/68988) `[Bugfix][Rust Frontend] Cap batched completion prompts at VLLM_MAX_COMPLETION_PROMPTS, like Python` | bug | ? | - |
| - | [#69010](https://github.com/vllm-project/vllm/issues/69010) `[Feature]: Use Ruff banned-api to block torch.cuda calls` | nvidia | ? | - |
| - | [#69020](https://github.com/vllm-project/vllm/pull/69020) `[Perf] Use Humming instead of per-forward dequantization for WNA16 linear layers, 1.1~3.4x E2E throughput impr` | perf,quant | ? | - |
| - | [#69064](https://github.com/vllm-project/vllm/pull/69064) `[Feature][Spec Decode] Enable VLM hidden states extraction` | bug | ? | - |
| - | [#69078](https://github.com/vllm-project/vllm/pull/69078) `[Bugfix][Multimodal] Validate image file sizes before loading` | bug | ? | - |
| P0 | [#69090](https://github.com/vllm-project/vllm/pull/69090) `[ROCm][Perf][DSv4] gfx942 sparse MLA decode: one workgroup per 32 heads` | perf,rocm | main | - |
| - | [#69125](https://github.com/vllm-project/vllm/pull/69125) `[Perf][Attention] Enable ShardQ for Hopper native sparse FA3` | nvidia,perf | ? | - |
| - | [#69127](https://github.com/vllm-project/vllm/pull/69127) `[Model] Add MiniCPM5-15B-A2.5B support` | infra | ? | - |
| - | [#69128](https://github.com/vllm-project/vllm/pull/69128) `[Tool Parser] Fix MiniCPM5 XML tool calls` | bug | ? | - |
| P1 | [#69142](https://github.com/vllm-project/vllm/pull/69142) `[ROCm][Perf] wvSplitK: packed bf16 dot on gfx950, YTILE=2 fallback for partial tiles` | perf,rocm | main | - |
| - | [#69143](https://github.com/vllm-project/vllm/pull/69143) `[Bugfix] Defer Nemotron diffusion prompt logprobs until first token output` | bug,perf | ? | - |
| - | [#69165](https://github.com/vllm-project/vllm/pull/69165) `[Model][Hardware] Inkling 2: run on Ampere and Ada (SM80/SM86/SM89)` | infra | ? | - |
| P0 | [#69179](https://github.com/vllm-project/vllm/pull/69179) `[ROCm][MoE] Support MiniMax MXFP4 checkpoints in the AITER Triton W4A16 backend` | quant,rocm | main | - |
| - | [#69184](https://github.com/vllm-project/vllm/pull/69184) `[Perf][MoE] Tune batch-invariant Qwen3-30B FP8 on Blackwell` | nvidia,perf,quant | ? | - |
| - | [#69211](https://github.com/vllm-project/vllm/pull/69211) `[Frontend][Responses] Support client-executed tool search` |  | ? | - |
| - | [#69244](https://github.com/vllm-project/vllm/pull/69244) `[Perf][Model] Export Bailing V2.5 linear attention prefill checkpoints` | perf | ? | - |
| - | [#69317](https://github.com/vllm-project/vllm/pull/69317) `[KV Offload] Register KVCR's kvcr_unserved_blocks metric` | infra | ? | - |
| - | [#69334](https://github.com/vllm-project/vllm/pull/69334) `[Bugfix][Frontend] Reject non-integer logprobs values in CompletionRequest` | bug | ? | - |
| - | [#69348](https://github.com/vllm-project/vllm/pull/69348) `[Bugfix][KV Offloading] Size CPU offload chunks by the largest pipeline stage` | bug | ? | - |
| - | [#69354](https://github.com/vllm-project/vllm/pull/69354) `[LoRA] Make embedding and lm_head LoRA opt-in` |  | ? | - |
| - | [#69357](https://github.com/vllm-project/vllm/pull/69357) `[Frontend] Add multimodal options to offline pooling APIs.` |  | ? | - |
| - | [#69369](https://github.com/vllm-project/vllm/pull/69369) `[NIXL] Allow Mamba/SSM hybrids under PP and DCP in push mode` |  | ? | - |
| P1 | [#69378](https://github.com/vllm-project/vllm/pull/69378) `[ROCm][Perf] AITER FA: build the extend metadata without a host sync` | infra,perf,rocm | main | - |
| - | [#69388](https://github.com/vllm-project/vllm/issues/69388) `[Bug]: FBGEMM & ModelOpt per-channel FP8 emit kFp8StaticTokenSym, bypassing ROCm AITER linear kernels` | perf,quant,rocm | ? | - |
| P0 | [#69390](https://github.com/vllm-project/vllm/pull/69390) `[Bugfix][ROCm][Quantization] Use kFp8StaticChannelSym for FBGEMM & ModelOpt per-channel FP8` | bug,quant,rocm | main | - |
| - | [#69392](https://github.com/vllm-project/vllm/pull/69392) `[Bugfix][MM] Bypass receiver MM cache for pre-rendered features items` | bug,perf | ? | - |
| - | [#69403](https://github.com/vllm-project/vllm/issues/69403) `[Bug]: Hy4-flash Engram hashes padded-vocab ids wrongly; microbatching is not rejected` |  | ? | - |
| - | [#69404](https://github.com/vllm-project/vllm/pull/69404) `[Bugfix] Hy4-flash Engram: hash padded-vocab ids as pad, reject microbatching` | bug,infra | ? | - |
| - | [#69422](https://github.com/vllm-project/vllm/pull/69422) `[Perf][Gemma4] Run attention and FFN only for logit rows in the last KV-producing layer` | infra,perf | ? | - |
| - | [#69435](https://github.com/vllm-project/vllm/pull/69435) `[LoRA][Perf] Route absorbed MLA kv_b_proj through Punica` | perf | ? | - |
| - | [#69436](https://github.com/vllm-project/vllm/pull/69436) `[Bugfix][Model] MiMo-V2.6: apply ViT attention sink as a softmax-only logit` | bug | ? | - |
| - | [#69451](https://github.com/vllm-project/vllm/issues/69451) `[Bug]: Inkling 2: Triton %16 recompiles of prefill attention and attention prologue stall the engine for secon` | rocm | ? | - |
| - | [#69452](https://github.com/vllm-project/vllm/pull/69452) `[Bugfix][Model] Inkling 2: stop Triton %16 recompiles in prefill attention` | bug,rocm | ? | - |
| - | [#69490](https://github.com/vllm-project/vllm/issues/69490) `[XPU][INC] Should `VLLM_XPU_INC_WNA16_BACKEND=auto` keep selecting ARK for sym int4 on Arc Pro B70? w4a16 deco` | nvidia,perf,quant | ? | - |
| - | [#69504](https://github.com/vllm-project/vllm/pull/69504) `[Perf][MoE] Cut per-layer host overhead in Humming MoE experts` | perf | ? | - |
| - | [#69521](https://github.com/vllm-project/vllm/pull/69521) `[Perf][ROCm][Attention] gfx115x: 16-token tiles for wide heads in kernel_paged_attention_2d` | perf,rocm | ? | - |
| - | [#69539](https://github.com/vllm-project/vllm/pull/69539) `[Rust Frontend][gRPC] Stream KV cache events` | infra,perf | ? | - |
| - | [#69540](https://github.com/vllm-project/vllm/pull/69540) `[KV Offload] Remove O(n) heap compaction stalls in CPU LRU policy` |  | ? | - |
| P1 | [#69541](https://github.com/vllm-project/vllm/pull/69541) `[ROCm][Perf] Skip chunked-context metadata in ROCM_AITER_FA builders whose layers are all sliding-window` | perf,rocm | main | - |
| - | [#69573](https://github.com/vllm-project/vllm/pull/69573) `[Bugfix][Model] Hy4 VL: emit encoder graph axis keys only with video` | bug,infra,nvidia,rocm | ? | - |
| - | [#69581](https://github.com/vllm-project/vllm/pull/69581) `[CI][XPU] Re-enable KV and EC connector tests in Intel GPU CI` | infra,nvidia | ? | - |
| - | [#69603](https://github.com/vllm-project/vllm/pull/69603) `[ROCm][CI] Bound the logprob shift in the per-token-head KV accuracy test; run all prompts for int4` | infra,quant,risk,rocm | ? | - |
| - | [#69622](https://github.com/vllm-project/vllm/pull/69622) `[Bugfix][Frontend] Kimi K3: accept strict tool schemas with a `$ref` into their own property tree` | bug | ? | - |
| - | [#69660](https://github.com/vllm-project/vllm/issues/69660) `[Bug]: Inkling-2-Mini fails with Triton 3.9 in cu135-nightly: missing _reinterpret` | bug,rocm | ? | - |
| - | [#69666](https://github.com/vllm-project/vllm/pull/69666) `[Bugfix] Use the public Gluon reinterpret API for Inkling 2` | bug,rocm | ? | - |
| - | [#69678](https://github.com/vllm-project/vllm/pull/69678) `[Perf][Model] FireRedASR2: pad audio features to the batch's longest audio instead of 30 s` | perf | ? | - |
| - | [#69701](https://github.com/vllm-project/vllm/pull/69701) `[KV Connector] Poll for finished KV transfers between steps` |  | ? | - |
| - | [#69766](https://github.com/vllm-project/vllm/issues/69766) `[CI Failure]: test_per_token_head_kv_cache_accuracy[int4_per_token_head] on MI355 DPX since #66547 (int4 not s` | infra,quant,risk,rocm | ? | - |
| - | [#69771](https://github.com/vllm-project/vllm/pull/69771) `[RL] Aux outputs: release the samples that share a cache salt one by one` | infra,perf | ? | - |
| P1 | [#69778](https://github.com/vllm-project/vllm/pull/69778) `[Perf] Fuse SiLU-and-mul with group-128 FP8 input quant for the CUTLASS block-FP8 linear` | nvidia,perf,quant | main | - |
| - | [#69793](https://github.com/vllm-project/vllm/pull/69793) `[Bugfix] Reject boolean values for model loader num_threads` | bug | ? | - |
| P1 | [#69819](https://github.com/vllm-project/vllm/pull/69819) `[Bugfix][MoRIIO] Support grouped 4D KV cache blocks` | bug,perf,rocm | main | - |
| - | [#69826](https://github.com/vllm-project/vllm/pull/69826) `[XPU][MoE][GDN]  bump up kernel to 0.1.18 and change API interface` | bug,infra,nvidia,perf,quant | ? | - |
| - | [#69838](https://github.com/vllm-project/vllm/pull/69838) `[Kimi K3][Bugfix] Honor indexer_logits_dtype in the DSA indexer` | bug | ? | - |
| - | [#69842](https://github.com/vllm-project/vllm/pull/69842) `[Renderer] Pass media_io_kwargs to renderer via prompt_extras` |  | ? | - |
| - | [#69883](https://github.com/vllm-project/vllm/pull/69883) `[KV Offload] Support the LHBNC KV cache layout in OffloadingConnector` | perf | ? | - |
| - | [#69889](https://github.com/vllm-project/vllm/pull/69889) `[CPU] Support DeepSeekV3 routing in x86 int4/int8 MoE experts` | quant | ? | - |
| - | [#69914](https://github.com/vllm-project/vllm/issues/69914) `[CI][ROCm] Cut the ROCm image build from 7 to ~4 min with build-agent changes` | bug,infra,rocm | ? | - |
| - | [#69917](https://github.com/vllm-project/vllm/pull/69917) `[Bugfix][Frontend] Honor reasoning_effort and documents in /tokenize` | bug,infra | ? | - |
| - | [#69934](https://github.com/vllm-project/vllm/pull/69934) `[Transformers backend] Use the flat `get_*_embeddings` when models have them` |  | ? | - |
| - | [#69936](https://github.com/vllm-project/vllm/pull/69936) `[Kernel][Perf] Add fused MoE FP8 config for Kimi-VL-A3B-Thinking-2506/Moonlight-16B-A3B/DeepSeek-V2-Lite/DeepS` | perf,quant | ? | - |
| - | [#69939](https://github.com/vllm-project/vllm/pull/69939) `[Security] Bound scoring text before tokenization` |  | ? | - |
| - | [#69960](https://github.com/vllm-project/vllm/pull/69960) `[Model][Hardware] Inkling: relative attention on SM8x via Inkling 2's Triton kernel` | bug,infra,perf,rocm | ? | - |
| - | [#69978](https://github.com/vllm-project/vllm/pull/69978) `[Bugfix] Resolve automatic NUMA binding before starting workers concurrently` | bug | ? | - |
| - | [#69995](https://github.com/vllm-project/vllm/pull/69995) `[Bugfix][Transformers backend] Apply checkpoint converters to the renamed weights` | bug | ? | - |
| - | [#69996](https://github.com/vllm-project/vllm/pull/69996) `[CI] Leave the shard coverage check out of /ci retry on a new commit` | infra | ? | - |
| - | [#69998](https://github.com/vllm-project/vllm/pull/69998) `[Kimi K3][Specialized decode] Low-latency TP8 x DCP8 and DCP16 decode paths, wide steps to 480 rows, hybrid Ep` | perf | ? | - |
| - | [#70003](https://github.com/vllm-project/vllm/pull/70003) `[Perf][GLM-5.3-Flash] Enable full specialized decode on Hopper, 11.8%~12.0% E2E Throughput Improvement` | infra,nvidia,perf | ? | - |
| - | [#70011](https://github.com/vllm-project/vllm/pull/70011) `[Frontend][EPD] Allow KV-only decode through Python Generate` |  | ? | - |
| P1 | [#70018](https://github.com/vllm-project/vllm/pull/70018) `[Bugfix][MoE] Skip non-local experts before parameter lookup during EP requantization` | bug,quant | main | - |
| - | [#70020](https://github.com/vllm-project/vllm/pull/70020) `[Bugfix] Correct /v1/decisions score probabilities` | bug | ? | - |
| - | [#70036](https://github.com/vllm-project/vllm/pull/70036) `[MyPy][7/N] Enforce mypy for remaining standalone test directories` |  | ? | - |
| - | [#70052](https://github.com/vllm-project/vllm/pull/70052) `[Perf][KV Offload][P2P] Release unused prefiller stores on local decoder hits` | infra,perf | ? | - |
| - | [#70061](https://github.com/vllm-project/vllm/issues/70061) `[Feature]: Opt-in fixed-order LoRA shrink reduction without global batch-invariant mode` |  | ? | - |
| - | [#70067](https://github.com/vllm-project/vllm/pull/70067) `[Bugfix][DSv4.1] Avoid GPU<->CPU sync in eager _build_image_span` | bug,nvidia | ? | - |
| - | [#70069](https://github.com/vllm-project/vllm/pull/70069) `[Bugfix][HARDWARE][POWER] Restore fp16 dispatch on VSX, block it for INT8 W8A8 MoE` | bug,quant | ? | - |
| - | [#70075](https://github.com/vllm-project/vllm/pull/70075) `[Dependency] Upgrade FlashInfer to 0.7.6` | infra,nvidia | ? | - |
| - | [#70077](https://github.com/vllm-project/vllm/pull/70077) `[Rust Frontend] Serve /v1/systemone with next-token reads` | infra | ? | - |
| - | [#70086](https://github.com/vllm-project/vllm/pull/70086) `[ROCm][CI] Wake the ROCm image cache bot on its two jobs' statuses` | infra,perf,rocm | ? | - |
| - | [#70108](https://github.com/vllm-project/vllm/pull/70108) `[Perf][HY V4] Make iHC sequence parallelism threshold configurable` | perf | ? | - |
| - | [#70109](https://github.com/vllm-project/vllm/pull/70109) `[Bench] Add PrefillBenchConnector for long-prefix prefill` | perf | ? | - |
| - | [#70114](https://github.com/vllm-project/vllm/pull/70114) `[ROCm][Qwen4Exp] Declare and test UMBP KV offloading support for Qwen3.8-Flash-Next` | infra,rocm | ? | - |
| - | [#70119](https://github.com/vllm-project/vllm/issues/70119) `[Bug][Frontend]: /v1/completions echo returns the untruncated text prompt when truncate_prompt_tokens is set w` | risk | ? | - |
| - | [#70121](https://github.com/vllm-project/vllm/pull/70121) `[Bugfix][Frontend] Rebuild echoed text when the tokenizer truncates the prompt` | bug,risk | ? | - |
| - | [#70136](https://github.com/vllm-project/vllm/pull/70136) `[Performance][Multimodal] Cache interpolated get_abs_pos embeddings in vision encoders` | nvidia,perf,rocm | ? | - |
| - | [#70140](https://github.com/vllm-project/vllm/pull/70140) `[Bugfix][Transformers backend] Count image rows with the request's processor kwargs` | bug | ? | - |
| - | [#70151](https://github.com/vllm-project/vllm/pull/70151) `[KV Offload] Add best-effort CPU KV hint retention leases` |  | ? | - |
| - | [#70152](https://github.com/vllm-project/vllm/pull/70152) `[Misc] Explain the non-Linux early return in collect_env.get_pkg_version` |  | ? | - |
| - | [#70160](https://github.com/vllm-project/vllm/pull/70160) `[Perf][Qwen4Exp] Add SM100 tcgen05 fused HC down+inject+SiLU kernel` | infra,nvidia,perf | ? | - |
| - | [#70161](https://github.com/vllm-project/vllm/pull/70161) `[Quantization] Add pre-processed support for compressed W8A8 INT8` | quant | ? | - |
| - | [#70166](https://github.com/vllm-project/vllm/pull/70166) `[Bugfix][Frontend] Clear AsyncMultiModalItemTracker callbacks in resolve_items to break reference cycle` | bug | ? | - |
| - | [#70167](https://github.com/vllm-project/vllm/pull/70167) `[Bugfix][EPD] Preserve per-video processor kwargs during encoder fan-out` | bug | ? | - |
| - | [#70179](https://github.com/vllm-project/vllm/pull/70179) `[Quantization] Forward pre-processed support for INC FP8` | quant | ? | - |
| - | [#70185](https://github.com/vllm-project/vllm/pull/70185) `[Bugfix][Model] Enable Inkling 2 expert GEMMs on Rubin (SM107)` | bug,nvidia | ? | - |
| - | [#70187](https://github.com/vllm-project/vllm/pull/70187) `[Perf][Qwen4Exp] Split-K, fused tiny-M slots, PDL, and cvt.rn.bf16x2.e4m3x2 for Blackwell FP8 QSA` | nvidia,perf,quant | ? | - |
| - | [#70188](https://github.com/vllm-project/vllm/pull/70188) `[Recipe] Kimi-K3.1-Pro: B300 PD preset points 64, 264 and 640, align with InferenceX#5175` | infra | ? | - |
| - | [#70190](https://github.com/vllm-project/vllm/pull/70190) `[Refactor][MRV2] Remove the unused warmup flag and separate graph warmup` | nvidia | ? | - |
| - | [#70192](https://github.com/vllm-project/vllm/pull/70192) `[KV Offload] Report pending work, events and stats from on_step_end` |  | ? | - |
| - | [#70197](https://github.com/vllm-project/vllm/pull/70197) `[LoRA] Add --lora-split-k-reduction for LoRA BI` | infra | ? | - |
| - | [#70198](https://github.com/vllm-project/vllm/pull/70198) `Title: [Test] Fix Kimi MLA TokenSpeed comparison capacity on Rubin` | bug,perf | ? | - |
| - | [#70200](https://github.com/vllm-project/vllm/pull/70200) `[Bugfix][Model] Inkling 2: observe every mbarrier phase in SM100 decode attention` | bug,nvidia | ? | - |
| - | [#70214](https://github.com/vllm-project/vllm/pull/70214) `[Model][Qwen4Exp] Apply an online quantization target to the lm_head` | quant | ? | - |
| - | [#70216](https://github.com/vllm-project/vllm/pull/70216) `[Frontend] Honor return_documents in rerank responses` |  | ? | - |
| - | [#70224](https://github.com/vllm-project/vllm/pull/70224) `[Rust Frontend] Add `GrpcLlm`` |  | ? | - |
| - | [#70226](https://github.com/vllm-project/vllm/pull/70226) `[Rust Frontend] Make LlmInfo.fingerprint optional` |  | ? | - |
| - | [#70228](https://github.com/vllm-project/vllm/pull/70228) `[Rust Frontend] Build ServerConfig before choosing the LLM` | infra | ? | - |
| - | [#70232](https://github.com/vllm-project/vllm/issues/70232) `[Bug]: Gemma 4 falls back to FA2 and fails warmup with batch invariance on H100` | nvidia | ? | - |
| - | [#70234](https://github.com/vllm-project/vllm/pull/70234) `[Bugfix][Attention] Use Triton for Gemma 4 batch invariance` | bug,infra,rocm | ? | - |
| - | [#70246](https://github.com/vllm-project/vllm/pull/70246) `[Bugfix][Inkling2] Read the conv cache in short_conv prefill tiles that end in padding` | bug,perf | ? | - |
| - | [#70253](https://github.com/vllm-project/vllm/pull/70253) `[Kernel][Perf] Fused GDN MTP: support 16-token verify windows` | perf | ? | - |
| P1 | [#70258](https://github.com/vllm-project/vllm/pull/70258) `[ROCm][Perf][DSv4.1] Support dynamic EPLB with AITER MegaMoE` | perf,rocm | main | - |
| - | [#70271](https://github.com/vllm-project/vllm/pull/70271) `[Rust Frontend][DeepSeek V4.1] Encode special-token spellings in client text as plain text` |  | ? | - |
| - | [#70277](https://github.com/vllm-project/vllm/pull/70277) `[Bugfix][CuTe DSL] Use inline PTX in cute_utils.mbarrier` | bug | ? | - |
| - | [#70285](https://github.com/vllm-project/vllm/pull/70285) `[Recipe] Kimi-K3.1-Pro: GB200 AgentX presets, align with InferenceX#5199` | infra,nvidia | ? | - |
| - | [#70286](https://github.com/vllm-project/vllm/pull/70286) `[LoRA] Support a separate slot rank for MoE experts` |  | ? | - |
| - | [#70289](https://github.com/vllm-project/vllm/pull/70289) `[Refactor][Mamba] Unify MambaBase prefill checkpoint alignment interface` |  | ? | - |
| - | [#70293](https://github.com/vllm-project/vllm/pull/70293) `[Bugfix][Frontend] Return 400 for non-iterable message tool_calls` | bug | ? | - |
| - | [#70295](https://github.com/vllm-project/vllm/pull/70295) `[MoE oracle][1/N] Move weight conversion onto the experts classes for the FP8 oracle` | nvidia,quant,rocm | ? | - |
| - | [#70300](https://github.com/vllm-project/vllm/pull/70300) `[Model] HY4 Flash: support pipeline parallelism and DFly with PD disaggregation` |  | ? | - |
| - | [#70305](https://github.com/vllm-project/vllm/pull/70305) `[ROCm][CI] Fix HY4 sequence parallel test on the ROCm decoder layer` | bug,infra,rocm | ? | - |
| - | [#70307](https://github.com/vllm-project/vllm/pull/70307) `[Renderer] Move merging model-level media I/O defaults into renderer.` |  | ? | - |
| - | [#70319](https://github.com/vllm-project/vllm/pull/70319) `[Rust Frontend] Reject media the prompt has no placeholder for as a request error` |  | ? | - |
| - | [#70320](https://github.com/vllm-project/vllm/pull/70320) `[Rust Frontend] Report a malformed message content part's own error` |  | ? | - |
| - | [#70321](https://github.com/vllm-project/vllm/pull/70321) `[Rust Frontend] Log --enable-logging-iteration-details records like Python` |  | ? | - |
| - | [#70322](https://github.com/vllm-project/vllm/pull/70322) `[Rust Frontend] Name the engine's device in the KV cache usage log lines` | perf | ? | - |
| - | [#70323](https://github.com/vllm-project/vllm/pull/70323) `[Rust Frontend] Classify output stream errors like submit errors` |  | ? | - |
| - | [#70325](https://github.com/vllm-project/vllm/pull/70325) `[Rust Frontend] Prefix /inference/v1/generate request IDs with generate-tokens- like Python` |  | ? | - |
| - | [#70327](https://github.com/vllm-project/vllm/pull/70327) `[CI][LoRA] Enable embedding module LoRA in test_mixtral_lora` | infra | ? | - |
| - | [#70329](https://github.com/vllm-project/vllm/pull/70329) `[Perf][Qwen4Exp] HC up-gate kernel restructure, early PDL trigger, SM100 down from M = 9` | infra,nvidia,perf | ? | - |
| - | [#70332](https://github.com/vllm-project/vllm/pull/70332) `[Rust Frontend] Refuse env-only settings the Rust frontend does not implement` | perf | ? | - |
| - | [#70333](https://github.com/vllm-project/vllm/pull/70333) `[CI][Kimi-K3] Expect prefiller prefix hits one unit lower under P/D` | infra | ? | - |
| - | [#70340](https://github.com/vllm-project/vllm/pull/70340) `[Doc] Be less strict with Documenting User-Visible Changes` | bug | ? | - |
| - | [#70341](https://github.com/vllm-project/vllm/pull/70341) `[Refactor][Weight Transfer] Expose transport hooks on sparse NCCL engines` | nvidia | ? | - |
| - | [#70342](https://github.com/vllm-project/vllm/pull/70342) `[Model] Inkling2: support batch-sharded sampling` | infra | ? | - |
| P1 | [#70343](https://github.com/vllm-project/vllm/pull/70343) `[ROCm][Bugfix] Gate EPLB rearrangement on per-layer rank load imbalance` | bug,rocm | main | - |
| - | [#70344](https://github.com/vllm-project/vllm/pull/70344) `[XPU][CI] Run Intel V1 test on 24+ GiB GPUs` | infra,nvidia | ? | - |
| - | [#70345](https://github.com/vllm-project/vllm/pull/70345) `[Bugfix][Transformers backend] Load quantized checkpoints of modules the converters split` | bug,quant | ? | - |
| - | [#70347](https://github.com/vllm-project/vllm/pull/70347) `[Bugfix][Metrics] Keep stat logger settings on elastic EP scale-up` | bug,quant | ? | - |
| - | [#70348](https://github.com/vllm-project/vllm/pull/70348) `[CI] Use SingleRankGroup instead of dist_init in single-GPU kernel tests` | infra,perf | ? | - |
| - | [#70349](https://github.com/vllm-project/vllm/pull/70349) `[Perf][Qwen4Exp] Use FP8 Q for QSA attention with an FP8 KV cache` | nvidia,perf,quant | ? | - |
| - | [#70355](https://github.com/vllm-project/vllm/pull/70355) `[CI] Skip the MoE entry cleanup after tests that skipped themselves` | infra | ? | - |
| - | [#70356](https://github.com/vllm-project/vllm/pull/70356) `[CI]  Size torch CPU threads in tests to the container CPU quota` | infra | ? | - |
| - | [#70361](https://github.com/vllm-project/vllm/pull/70361) `[Rust Frontend] Support /health_generate` |  | ? | - |
| - | [#70362](https://github.com/vllm-project/vllm/pull/70362) `[Cleanup] Remove unused MiniMaxText01 linear attention code` | infra | ? | - |
| - | [#70363](https://github.com/vllm-project/vllm/pull/70363) `[CI][KV Events] Hold test ports until the publishers bind them` | infra | ? | - |
| - | [#70365](https://github.com/vllm-project/vllm/pull/70365) `[EPD] Partition per-video kwargs in the multimodal processor` |  | ? | - |
| - | [#70374](https://github.com/vllm-project/vllm/pull/70374) `[Misc] Move Hugging Face references from `vllm-project` to `vllm` org` | infra,nvidia | ? | - |
| - | [#70397](https://github.com/vllm-project/vllm/pull/70397) `[Bugfix][Multimodal] Preserve dtype promotion when batching tensor fields` | bug | ? | - |
| - | [#70406](https://github.com/vllm-project/vllm/issues/70406) `[Bug]: VLLM_BATCH_INVARIANT=1 loads tuned LoRA shrink configs since #70197` | perf | ? | - |
| - | [#70412](https://github.com/vllm-project/vllm/pull/70412) `[CI] Make the DGX Spark MoE Kernels step optional` | infra,perf | ? | - |
| - | [#70418](https://github.com/vllm-project/vllm/issues/70418) `[Bug]: Mistral Large 4 fused Triton kernels turn NaN/inf into -0.0 (`_round_bf16` carries a NaN into the sign ` | bug,perf,risk,rocm | ? | - |
| - | [#70420](https://github.com/vllm-project/vllm/issues/70420) `[Bug]: TRITON_MLA returns its decode LSE in bf16, so the decode-context-parallel (DCP) combine loses precision` |  | ? | - |
| - | [#70421](https://github.com/vllm-project/vllm/pull/70421) `[Bugfix][Core] Keep the multimodal processor cache across a keep pause` | bug,perf | ? | - |
| P0 | [#70435](https://github.com/vllm-project/vllm/pull/70435) `[Bugfix][MLA] Return fp32 decode LSE from TRITON_MLA` | bug | main | - |
| - | [#70456](https://github.com/vllm-project/vllm/pull/70456) `[ROCm][CI] Allow for BF16 reference rounding in scheduling accuracy checks` | infra,risk,rocm | ? | - |
| - | [#70459](https://github.com/vllm-project/vllm/pull/70459) `[Bugfix][EC] Bound Mooncake control connections and evict disconnected peers` | bug,infra | ? | - |
| - | [#70474](https://github.com/vllm-project/vllm/pull/70474) `[LoRA][XPU] Select Triton automatically for batch invariance` | nvidia,rocm | ? | - |
| - | [#70480](https://github.com/vllm-project/vllm/pull/70480) `[Bugfix][Multimodal] Keep placeholders in item order when items match out of order` | bug | ? | - |
| - | [#70488](https://github.com/vllm-project/vllm/pull/70488) `[XPU][BI] Enable block-wise FP8 W8A8 batch invariance` | infra,nvidia,quant | ? | - |
| - | [#70489](https://github.com/vllm-project/vllm/pull/70489) `[Bugfix][Rust Frontend] Keep dotted Kimi K2 tool names whole, like Python` | bug | ? | - |
| - | [#70493](https://github.com/vllm-project/vllm/pull/70493) `[Bugfix][Rust Frontend] Reject Responses max_output_tokens above max_model_len, like Python` | bug | ? | - |
| - | [#70511](https://github.com/vllm-project/vllm/pull/70511) `[Bugfix][Frontend] Render image_pil parts in the Inkling chat renderers` | bug | ? | - |
| - | [#70512](https://github.com/vllm-project/vllm/pull/70512) `[Bugfix][OpenAI] Validate integer logprobs across Chat and Responses APIs` | bug | ? | - |
| - | [#70521](https://github.com/vllm-project/vllm/pull/70521) `[Bugfix] Qwen3-VL video: replace the placeholder transformers replaces (huggingface/transformers#51229)` | bug | ? | - |
| - | [#70522](https://github.com/vllm-project/vllm/pull/70522) `[XPU][KV Offload] Allow async_init on XPU` | nvidia | ? | - |
| - | [#70532](https://github.com/vllm-project/vllm/pull/70532) `[Preload][Refactor] Simplify rank placement and launcher readiness` |  | ? | - |
| - | [#70533](https://github.com/vllm-project/vllm/pull/70533) `[Preload][Refactor] Simplify compile-cache bundling and deduplicate atomic writes` | nvidia,perf | ? | - |
| - | [#70534](https://github.com/vllm-project/vllm/pull/70534) `[Preload][Refactor] Remove internal peer_cache load format in favor of load_peer_model` |  | ? | - |
| - | [#70537](https://github.com/vllm-project/vllm/issues/70537) `[Bug]:  Qwen3.8-Flash-Next BF16 fails to load on v0.34.0 (input_mix_weight_down_block_inject.weight.2 not init` | bug | ? | - |
| P1 | [#70540](https://github.com/vllm-project/vllm/pull/70540) `[ROCm][Perf] Launch the per-token-head KV cache write with one wave on gfx950` | perf,quant,rocm | main | - |
| P0 | [#70549](https://github.com/vllm-project/vllm/pull/70549) `[ROCm][Bugfix] Stop post-warmup Triton recompiles and bound kpool tail indices in the GLM sparse indexer` | bug,rocm | main | - |
| P1 | [#70551](https://github.com/vllm-project/vllm/pull/70551) `[ROCm][Misc] Report AITER untuned GEMM shapes once at startup` | infra,perf,rocm | main | - |
| - | [#70553](https://github.com/vllm-project/vllm/pull/70553) `[Bugfix][Kimi K3] Fix a shared-memory race in the native AttnRes kernel` | bug,perf,risk | ? | - |
| - | [#70558](https://github.com/vllm-project/vllm/pull/70558) `[CI] Fix flaky DeepCLIP and Step3 position embedding cache test` | bug,infra,perf | ? | - |
| - | [#70564](https://github.com/vllm-project/vllm/pull/70564) `[Perf][MoE] Bootstrap FlashInfer's CuTeDSL megakernels over the EP group's CPU process group` | nvidia,perf | ? | - |
| - | [#70578](https://github.com/vllm-project/vllm/issues/70578) `[Bug]: Logprob token strings drop the leading space for Phi-3, Zephyr and LLaVA-1.5 tokenizers` |  | ? | - |
| - | [#70581](https://github.com/vllm-project/vllm/pull/70581) `[Model][Hardware] Inkling 2: enable FP8 (E4M3) KV cache on Ampere and Ada (SM80/SM86/SM89)` | infra,perf,quant | ? | - |
| - | [#70583](https://github.com/vllm-project/vllm/pull/70583) `[Bugfix] Keep the leading space in logprob tokens for normalizer-marked SentencePiece tokenizers` | bug | ? | - |
| - | [#70598](https://github.com/vllm-project/vllm/pull/70598) `[Recipes][XPU] Fix Qwen3.5 GPTQ-Int4 serving configurations on Intel Arc Pro B70` | bug,infra,nvidia,quant | ? | - |
| - | [#70610](https://github.com/vllm-project/vllm/pull/70610) `[Bugfix][Config] Apply GQA/MQA DCP TP checks only when DCP > PCP` | bug | ? | - |
| - | [#70615](https://github.com/vllm-project/vllm/pull/70615) `[MM] Support mm_device_do_normalize for LLaVA-NeXT` |  | ? | - |
| - | [#70628](https://github.com/vllm-project/vllm/issues/70628) `[Bug]: LoRA on NemotronH latent-MoE projections (fc1_latent_proj / fc2_latent_proj) loads silently and is neve` | risk | ? | - |
| - | [#70634](https://github.com/vllm-project/vllm/pull/70634) `[Bugfix][LoRA] Rewire module aliases before target filtering so LoRA is applied` | bug | ? | - |
| - | [#70636](https://github.com/vllm-project/vllm/issues/70636) `[Bug][KV Offload]: GDS offload (FSOffloadingSpec) with canonical_layout and TP>=2 silently loads another rank'` | risk | ? | - |
| - | [#70637](https://github.com/vllm-project/vllm/pull/70637) `[Bugfix][KV Offload] Reject canonical_layout for specs that don't support it` | bug | ? | - |
| - | [#70646](https://github.com/vllm-project/vllm/pull/70646) `[Bugfix][Frontend] Support image_pil chat content in MistralTokenizer` | bug | ? | - |
| - | [#70649](https://github.com/vllm-project/vllm/pull/70649) `[MM] Support mm_device_do_normalize for LLaVA` |  | ? | - |
| - | [#70662](https://github.com/vllm-project/vllm/pull/70662) `[Rust Frontend] Support per-request stream_interval over gRPC` |  | ? | - |
| - | [#70664](https://github.com/vllm-project/vllm/pull/70664) `[Perf][KDA] Export internal prefill checkpoints for FlashInfer KDA` | nvidia,perf | ? | - |
| - | [#70674](https://github.com/vllm-project/vllm/pull/70674) `[Rust Frontend] Return weight-version spans over gRPC` |  | ? | - |
| - | [#70699](https://github.com/vllm-project/vllm/pull/70699) `[Docs] Mark ExampleConnector as testing only` |  | ? | - |
| - | [#70710](https://github.com/vllm-project/vllm/pull/70710) `[Fix] Use current_platform instead of torch.cuda for device abstraction` | bug,nvidia | ? | - |
| - | [#70737](https://github.com/vllm-project/vllm/pull/70737) `[Rust Frontend] Encode ordinary text with fastokens' own encode_ordinary` |  | ? | - |
| - | [#70738](https://github.com/vllm-project/vllm/pull/70738) `[XPU][Docker] Install Python from deadsnakes PPA to match the main Dockerfile` | infra,nvidia | ? | - |
| - | [#70748](https://github.com/vllm-project/vllm/pull/70748) `[Benchmark][Rust] Support `--prompt-token-ids` for the speed-bench dataset` | perf | ? | - |
| - | [#70750](https://github.com/vllm-project/vllm/pull/70750) `[Perf][Qwen4Exp] Fuse small-M HC up-projection and gate mix in CuTe-DSL` | perf | ? | - |
| - | [#70756](https://github.com/vllm-project/vllm/pull/70756) `[XPU][CI] Reenable two cases in test_derender_parity for Intel CI` | infra,nvidia | ? | - |
| - | [#70759](https://github.com/vllm-project/vllm/pull/70759) `[KV Offload] Replace get_load_source with commit_hits` |  | ? | - |
| - | [#70765](https://github.com/vllm-project/vllm/issues/70765) `[Bug]: Responses benchmark drops SSE frames when the server uses CRLF or CR` | perf | ? | - |
| - | [#70775](https://github.com/vllm-project/vllm/pull/70775) `[Perf][UMBP] Copy a block-outer page as one range per block` | perf | ? | - |
| - | [#70784](https://github.com/vllm-project/vllm/pull/70784) `[Bugfix][Model] Initialize video pruning state for Qwen3.5` | bug | ? | - |
| - | [#70786](https://github.com/vllm-project/vllm/pull/70786) `[Fast Start] Support DP-shared pinned Qwen4Exp PLE tables in preload daemon` | infra | ? | - |
| - | [#70788](https://github.com/vllm-project/vllm/pull/70788) `[KV Connector] Update FlexKVConnectorV1 to the current connector API` |  | ? | - |
| P1 | [#70791](https://github.com/vllm-project/vllm/pull/70791) `[Bugfix][LoRA] Fix MoE LoRA batch invariance` | bug | main | - |
| - | [#70792](https://github.com/vllm-project/vllm/pull/70792) `[Bugfix] Force spawn in a process forked from one with CUDA initialized` | bug,nvidia | ? | - |
| - | [#70796](https://github.com/vllm-project/vllm/pull/70796) `[Rust Frontend] Share one special-token prompt writer between GLM-5 and DeepSeek` |  | ? | - |
| - | [#70797](https://github.com/vllm-project/vllm/pull/70797) `[Rust Frontend] Resolve tool argument $refs into the property tree` |  | ? | - |
| - | [#70798](https://github.com/vllm-project/vllm/pull/70798) `[Rust Frontend] Merge chat_template_kwargs like Python` |  | ? | - |
| - | [#70800](https://github.com/vllm-project/vllm/pull/70800) `[Model] Remove `JinaEmbeddingsV5Model` and the `jina_task` override` | infra | ? | - |
| - | [#70801](https://github.com/vllm-project/vllm/pull/70801) `[XPU] Refactor XPU_MLA_SPARSE onto the common sparse MLA classes` | infra,nvidia | ? | - |
| - | [#70814](https://github.com/vllm-project/vllm/pull/70814) `[Recipe] Beam 1.0: add Iris Cyber Probe and Content Guard` | infra | ? | - |
| - | [#70822](https://github.com/vllm-project/vllm/pull/70822) `[Docs] Clarify reviewer review-request routing via CODEOWNERS` | infra | ? | - |
| - | [#70825](https://github.com/vllm-project/vllm/pull/70825) `[Misc] Narrow @aoshen02 frontend CODEOWNERS to RL generate paths` | infra | ? | - |
| - | [#70828](https://github.com/vllm-project/vllm/pull/70828) `[XPU][CI] Enable ViT CUDA graph tests on XPU` | infra,nvidia | ? | - |
| - | [#70836](https://github.com/vllm-project/vllm/pull/70836) `[Bugfix][CPU] Allow DeepSeekV3 routing in CPUExpertsMxfp4` | bug,quant | ? | - |
| - | [#70837](https://github.com/vllm-project/vllm/pull/70837) `[Bugfix] Include PCP rank in profiler worker names` | bug | ? | - |
| - | [#70838](https://github.com/vllm-project/vllm/pull/70838) `[Core][Mamba] Retain decode states at common cache-block boundaries` | infra,perf | ? | - |
| - | [#70858](https://github.com/vllm-project/vllm/pull/70858) `[CI] Add pre-commit dead code check using unref` | infra,nvidia,quant,rocm | ? | - |
| - | [#70859](https://github.com/vllm-project/vllm/pull/70859) `[ROCm][Bugfix] Fix RDNA4 Octave build with a GCC host compiler` | bug,infra,rocm | ? | - |
| - | [#70867](https://github.com/vllm-project/vllm/pull/70867) `[Bugfix][DeepSeek-V4.1] Use Rubin's K=64 block-scaled MMA in specialized-decode routed-expert GEMMs` | bug,quant | ? | - |
| - | [#70868](https://github.com/vllm-project/vllm/pull/70868) `[Docs] Rework `AGENTS.md`` |  | ? | - |
| - | [#70869](https://github.com/vllm-project/vllm/pull/70869) `[Doc] Import each AGENTS.md from a CLAUDE.md stub` |  | ? | - |
| - | [#70884](https://github.com/vllm-project/vllm/pull/70884) `[Docs] Rework PR template` | infra | ? | - |
| - | [#70885](https://github.com/vllm-project/vllm/issues/70885) `[Bug]: Transformers backend breaks transformers models created earlier in the same process ('Qwen2Model' objec` |  | ? | - |
| - | [#70888](https://github.com/vllm-project/vllm/pull/70888) `[Bugfix][Cohere] Select RMSNorm for EAGLE drafts` | bug | ? | - |
| P0 | [#70889](https://github.com/vllm-project/vllm/pull/70889) `[ROCm][MoE] Support routed-experts capture on monolithic MXFP4 experts` | quant,rocm | main | - |
| - | [#70906](https://github.com/vllm-project/vllm/pull/70906) `[Core] PP microbatch cap: count waiting requests' computed tokens` |  | ? | - |
| - | [#70912](https://github.com/vllm-project/vllm/pull/70912) `[Doc][Test] Add Azure Blob Storage LoRAResolver example and az:// profiler URI test` |  | ? | - |
| - | [#70913](https://github.com/vllm-project/vllm/pull/70913) `[Frontend][Multimodal] Support Azure Blob Storage in features.kwargs_refs` |  | ? | - |
| - | [#70919](https://github.com/vllm-project/vllm/pull/70919) `[Perf][PP] Move sampled-token broadcast to copy engines to avoid SM contention on non-last stages` | perf | ? | - |
| - | [#70922](https://github.com/vllm-project/vllm/pull/70922) `[MyPy] Replace `tools/pre_commit/mypy.py` with the `mirrors-mypy` hook` |  | ? | - |
| - | [#70925](https://github.com/vllm-project/vllm/pull/70925) `[Docs] Fix griffe indentation warning in SimpleCPUOffloadWorker docstring` | bug,infra | ? | - |
| - | [#70930](https://github.com/vllm-project/vllm/pull/70930) `[Bugfix][KV Offload] Warn and skip unregistered Prometheus metrics` | bug | ? | - |
| - | [#70932](https://github.com/vllm-project/vllm/pull/70932) `[Feature][EC] Publish CPU-tier encoder cache events from ECCPUConnector` | perf | ? | - |
| - | [#70934](https://github.com/vllm-project/vllm/pull/70934) `[CI][Test] Stub _pop_done_transfers in test_moriio_dcp_write` | infra,rocm | ? | - |
| - | [#70936](https://github.com/vllm-project/vllm/pull/70936) `[Bugfix][KV Offload] Pin shared-prefix junction from SimpleCPUOffload hits` | bug,infra | ? | - |
| - | [#70941](https://github.com/vllm-project/vllm/pull/70941) `[KV Connector][Mooncake] Cut P/D loads at the Mamba prefix-cache checkpoint` | perf | ? | - |
| P1 | [#70949](https://github.com/vllm-project/vllm/pull/70949) `[Bugfix][EC] Invalidate CPU embeddings on encoder cache reset` | bug,perf | main | - |
| - | [#70955](https://github.com/vllm-project/vllm/pull/70955) `[Feature][LoRA] Add SupportsLoRA and tower/connector LoRA for PaddleOCR-VL` |  | ? | - |
| - | [#70957](https://github.com/vllm-project/vllm/pull/70957) `[CI/Build] Install `libturbojpeg` and `libwebp` for `vllm-rs` in Docker images` | infra,rocm | ? | - |
| P1 | [#70961](https://github.com/vllm-project/vllm/pull/70961) `[Bugfix][Attention] Avoid invalid or draft-inherited skip_page_size_padded on SWA` | bug,perf | main | - |
| - | [#70963](https://github.com/vllm-project/vllm/pull/70963) `[CI][ROCm] Fix mypy in Muse Spark Ulysses tests` | bug,infra,rocm | ? | - |
| - | [#70972](https://github.com/vllm-project/vllm/pull/70972) `[Misc] Add @pisceskkk to context parallel CODEOWNERS and Active Reviewers` | infra | ? | - |
| - | [#70974](https://github.com/vllm-project/vllm/pull/70974) `[MM] Support mm_device_do_normalize for CLIP` |  | ? | - |
| - | [#70978](https://github.com/vllm-project/vllm/pull/70978) `[XPU][UT] Skip test_basic_cumem on XPU` | infra,nvidia | ? | - |
| P1 | [#70981](https://github.com/vllm-project/vllm/pull/70981) `[ROCm][Docker] Install amd-kernels v20261201.00+f59db57 in the vllm-openai image` | infra,perf,rocm | main | - |
| - | [#70982](https://github.com/vllm-project/vllm/pull/70982) `[Recipe][XPU] Exclude unsupported AMD GPT-OSS-120B variant from Intel Arc GPUs` | infra,nvidia,rocm | ? | - |
| - | [#70985](https://github.com/vllm-project/vllm/pull/70985) `[MM] Support mm_device_do_normalize for SigLIP` |  | ? | - |
| - | [#70990](https://github.com/vllm-project/vllm/pull/70990) `[Recipe] Add MiniCPM5-15B-A2.5B deployment recipe` | infra | ? | - |
| - | [#70991](https://github.com/vllm-project/vllm/pull/70991) `[XPU][CI] Add authorized Intel CI commands for pull requests` | infra,nvidia | ? | - |
| - | [#70996](https://github.com/vllm-project/vllm/pull/70996) `[Bugfix][LoRA] Let platforms defer row-parallel bias until after all-reduce` | bug | ? | - |
| - | [#71005](https://github.com/vllm-project/vllm/pull/71005) `[Bugfix][UMA] Read the corrected free memory at capacity-dependent call sites` | bug | ? | - |
| - | [#71018](https://github.com/vllm-project/vllm/pull/71018) `[Rust Frontend] Add lossless JSON forms for gRPC `Struct` fields` |  | ? | - |
| - | [#71019](https://github.com/vllm-project/vllm/pull/71019) `[Rust Frontend][DeepSeek V4] Encode special-token spellings in client text as plain text` |  | ? | - |
| - | [#71022](https://github.com/vllm-project/vllm/pull/71022) `[Refactor][OpenAI] Extract shared integer input validation helper` |  | ? | - |
| - | [#71023](https://github.com/vllm-project/vllm/pull/71023) `[Attention] Add --attention-backend CAKE (FlashInfer Cake FMHA)` | nvidia | ? | - |
| P1 | [#71026](https://github.com/vllm-project/vllm/issues/71026) `[Bug]: Qwen3.8-27B (qwen3_5, hybrid GDN) greedy decode emits constant repeated garbage on sm120; MTP acceptanc` | bug,nvidia,quant,risk | ? | - |
| - | [#71029](https://github.com/vllm-project/vllm/pull/71029) `[Rust Frontend] Accept metadata-only generate features with remote prefill KV` |  | ? | - |
| - | [#71032](https://github.com/vllm-project/vllm/pull/71032) `[KV Offload] Allow fine-grained CPU hits with lazy SimpleCPUOffload` |  | ? | - |
| - | [#71039](https://github.com/vllm-project/vllm/pull/71039) `[Bugfix][Rust Frontend] Match rendered video markers in tokenized prompts` | bug,infra | ? | - |
| P0 | [#71056](https://github.com/vllm-project/vllm/pull/71056) `[ROCm][Bugfix][MoRIIO] Allow circular-buffer groups without mamba in WRITE mode` | bug,rocm | main | - |
| - | [#71061](https://github.com/vllm-project/vllm/pull/71061) `[Bugfix][Frontend] Reject out-of-range top_k and stream_interval with 400, bound n in the OpenAPI schema test` | bug | ? | - |
| - | [#71072](https://github.com/vllm-project/vllm/pull/71072) `[Bugfix][Perf] Ignore non-shape EPLB config fields in FlashInfer autotune cache hash` | bug,nvidia,perf | ? | - |
| - | [#71076](https://github.com/vllm-project/vllm/pull/71076) `[Perf][EPLB] Avoid duplicate profile buffer allocation and skip NCCL profile reservation for `torch_gloo`` | bug,nvidia,perf | ? | - |
| P1 | [#71088](https://github.com/vllm-project/vllm/pull/71088) `[Bugfix][Mistral] Skip KV-cache quantization params in the Mistral Large 4 loader check` | bug,perf,quant | main | - |
| - | [#71094](https://github.com/vllm-project/vllm/pull/71094) `[Rust Frontend] Render gpt-oss Harmony prompts with a native token writer` |  | ? | - |
| - | [#71095](https://github.com/vllm-project/vllm/pull/71095) `[Rust Frontend] Parse gpt-oss output with a Harmony unified parser and drop `oss-harmony`` | infra,nvidia,rocm | ? | - |
| - | [#71113](https://github.com/vllm-project/vllm/pull/71113) `[Recipe] Add Ergo` | infra | ? | - |
| - | [#71117](https://github.com/vllm-project/vllm/pull/71117) `[Model] Add Ergo support` | infra,nvidia,quant | ? | - |
| - | [#71118](https://github.com/vllm-project/vllm/pull/71118) `[Recipe] Ergo: use the official vllm/vllm-openai:amazon-fmr-ergo image` | infra | ? | - |
| - | [#71120](https://github.com/vllm-project/vllm/pull/71120) `[CI] Bump Transformers version to 5.25.1` | infra,nvidia | ? | - |
| - | [#71130](https://github.com/vllm-project/vllm/pull/71130) `[CI] Run tests from the repository root` | infra,nvidia | ? | - |
| - | [#71137](https://github.com/vllm-project/vllm/pull/71137) `[Bugfix][Tracing] Make is_tracing_available() call the backend checks` | bug | ? | - |
| - | [#71138](https://github.com/vllm-project/vllm/pull/71138) `[CI][ROCm] Clean up once per file instead of after every test in compile/passes` | infra,rocm | ? | - |
| P1 | [#71149](https://github.com/vllm-project/vllm/pull/71149) `[ROCm][Misc] Keep the indexer gather despecialization to the per-chunk sizes` | rocm | main | - |
| - | [#71155](https://github.com/vllm-project/vllm/pull/71155) `[Spec Decode] Keep Laguna DFlash SWA layers on a sliding-window KV cache` | perf | ? | - |
| - | [#71179](https://github.com/vllm-project/vllm/pull/71179) `[KV Offload] Expose CPU cache resident and retained gauges` | perf | ? | - |
| - | [#71190](https://github.com/vllm-project/vllm/pull/71190) `[Inkling2] Warn when sharing KV across loop passes` |  | ? | - |
| - | [#71191](https://github.com/vllm-project/vllm/pull/71191) `[Frontend] Support min_tokens in Responses API` |  | ? | - |
| - | [#71194](https://github.com/vllm-project/vllm/pull/71194) `[Rust Frontend] Check composed structured-output constraints against xgrammar` |  | ? | - |
| - | [#71198](https://github.com/vllm-project/vllm/issues/71198) `Leonardo ` |  | ? | - |
| - | [#71201](https://github.com/vllm-project/vllm/pull/71201) `[Bugfix][LoRA] Avoid leaking CPU cache pin when GPU pin_adapter fails` | bug,infra,perf | ? | - |
| - | [#71207](https://github.com/vllm-project/vllm/pull/71207) `[CI][Multimodal] Re-enable the Ultravox audio comparison on Transformers v5` | infra | ? | - |
| - | [#71212](https://github.com/vllm-project/vllm/pull/71212) `[Spec Decode] Give HY-V4 DFly draft layers a construction-time writable KV alias` |  | ? | - |
| - | [#71214](https://github.com/vllm-project/vllm/issues/71214) `[Bug]: Anthropic /v1/messages/count_tokens uses the generation cache for images` | perf | ? | - |
| P0 | [#71219](https://github.com/vllm-project/vllm/issues/71219) `[Bug]: MiniMax-M3.1-Flash default image resize diverges from the checkpoint after #64111, affecting RL rollout` |  | ? | - |
| - | [#71226](https://github.com/vllm-project/vllm/pull/71226) ` [Model][Muse Spark] Run online-quantized experts on TRT-LLM MoE under MegaMoE` | quant | ? | - |
| - | [#71227](https://github.com/vllm-project/vllm/pull/71227) `[CI][XPU][Test] Cap max_num_seqs for the watermarked function-calling server` | infra,nvidia | ? | - |
| P1 | [#71237](https://github.com/vllm-project/vllm/pull/71237) `[Quantization] Support pre-processed AutoRound MXFP8 weights` | quant | main | - |
| - | [#71242](https://github.com/vllm-project/vllm/pull/71242) `[Bugfix][Qwen4Exp] Align QSA raw-key ring capacity to a power of two` | bug | ? | - |
| - | [#71243](https://github.com/vllm-project/vllm/pull/71243) `[Rust Frontend] Classify unfetchable media as `ErrorKind::Unprocessable`` |  | ? | - |
| - | [#71250](https://github.com/vllm-project/vllm/pull/71250) `[Bugfix][Multimodal] Add image/video patch features to token embeddings in Molmo2` | bug | ? | - |
| - | [#71252](https://github.com/vllm-project/vllm/pull/71252) `[Rust Frontend] Fit the shm mm cache name within macOS's limit` | perf | ? | - |
| - | [#71256](https://github.com/vllm-project/vllm/issues/71256) `[Bug]: MiniCPM-V 4.7 crashes on startup with RuntimeError (cuda:0 vs cpu) in minicpmv4_6.py varlen vit_merger ` | bug,nvidia,rocm | ? | - |
| - | [#71257](https://github.com/vllm-project/vllm/pull/71257) `[Bugfix][Multimodal] Fix MiniCPM-V 4.7 startup crash (cuda/cpu mismatch) in varlen vit_merger` | bug,nvidia | ? | - |
| - | [#71266](https://github.com/vllm-project/vllm/pull/71266) `[XPU][UT] Skip CUDA-only Inkling2 MNNVL allreduce tests on non-CUDA platforms` | nvidia | ? | - |
| - | [#71267](https://github.com/vllm-project/vllm/pull/71267) `[Bugfix][HiSparse] Keep residency scatter inputs contiguous` | bug | ? | - |
| - | [#71270](https://github.com/vllm-project/vllm/pull/71270) `[Rust Frontend] Generalize `Tokenizer` encoding over an added-token policy` |  | ? | - |
| - | [#71276](https://github.com/vllm-project/vllm/pull/71276) `[Feature][Nemotron Shortcut] Long-context BF16 serving: bounded SDSA workspaces and SDSA decode context parall` |  | ? | - |
| - | [#71279](https://github.com/vllm-project/vllm/pull/71279) `[Rust Frontend] Forward transfer params on /v1/messages for disaggregated serving` |  | ? | - |
| - | [#71285](https://github.com/vllm-project/vllm/pull/71285) `[Bugfix][MoE] Support Nemotron Shortcut BF16 without an explicit backend flag` | bug,infra | ? | - |
| P1 | [#71302](https://github.com/vllm-project/vllm/pull/71302) `[Bugfix][Elastic EP] Pass defer_finalize when rebuilding Triton experts on scale` | bug,quant,rocm | main | - |
| - | [#71316](https://github.com/vllm-project/vllm/pull/71316) `[Bugfix][Model] Nemotron Shortcut: remove GPU syncs from ragged MTP verify in GDP` | bug | ? | - |
| - | [#71317](https://github.com/vllm-project/vllm/pull/71317) `[Perf][EC Connector] Send compact NIXL memory descriptors in transfer ACKs` | perf | ? | - |
| - | [#71319](https://github.com/vllm-project/vllm/pull/71319) `[Misc] Ignore docstring backtick reformatting in `git blame`` |  | ? | - |
| - | [#71321](https://github.com/vllm-project/vllm/pull/71321) `[Perf][Model Loader] Stream runai_streamer weights to the GPU on one rank` | perf | ? | - |
| - | [#71323](https://github.com/vllm-project/vllm/pull/71323) `[Transformers backend] Infer the attention layer of modules without `layer_idx`` |  | ? | - |
| - | [#71324](https://github.com/vllm-project/vllm/issues/71324) `[Feature]: Machine-readable collect-env reports for benchmark artifacts` | perf | ? | - |
| - | [#71330](https://github.com/vllm-project/vllm/pull/71330) `[CI] Send test_load's DP requests as one burst` | infra | ? | - |
| - | [#71333](https://github.com/vllm-project/vllm/pull/71333) `[Model] Nemotron Shortcut: support batch-sharded sampling` |  | ? | - |
| - | [#71335](https://github.com/vllm-project/vllm/pull/71335) `[MM] Support mm_device_do_normalize for InternVL` |  | ? | - |
| - | [#71337](https://github.com/vllm-project/vllm/pull/71337) `[Bugfix][Rust Frontend] Send a vLLM User-Agent on media URL fetches` | bug | ? | - |
| P0 | [#71343](https://github.com/vllm-project/vllm/pull/71343) `[Bugfix] Fix top_k_per_row_decode row ends for (B, 1) seq_lens under MTP` | bug,infra | main | - |
| P1 | [#71357](https://github.com/vllm-project/vllm/pull/71357) `[ROCm] Fix `hipccl` include path for `ROCm 10.3` ` | bug,infra,rocm | main | - |
| - | [#71358](https://github.com/vllm-project/vllm/pull/71358) `[Bugfix][Transformers backend] Trace through modules outside the traced module` | bug | ? | - |
| P0 | [#71368](https://github.com/vllm-project/vllm/pull/71368) `[KV Connector][NIXL] Make the Mamba checkpoint backoff opt-in` |  | main | - |
| - | [#71384](https://github.com/vllm-project/vllm/pull/71384) `[RL] Use shared load plans for NCCL M2N` | nvidia | ? | - |
| - | [#71389](https://github.com/vllm-project/vllm/pull/71389) `[MM] Support mm_device_do_normalize for EmbeddingGemma2` |  | ? | - |
| - | [#71407](https://github.com/vllm-project/vllm/issues/71407) `[Doc]:` |  | ? | - |
| P1 | [#71423](https://github.com/vllm-project/vllm/pull/71423) `[Elastic EP] Fix CuteDSL accuracy after scaling` | bug,nvidia,risk | main | - |
| - | [#71442](https://github.com/vllm-project/vllm/pull/71442) `[Bugfix] Fix ModernBertDecoder on middle pipeline parallel stages` | bug | ? | - |
| - | [#71451](https://github.com/vllm-project/vllm/pull/71451) `[XPU][CI]Fix (BMG) Qwen3-30B + V1 KV Connector path issue` | bug,infra,nvidia | ? | - |
| - | [#71473](https://github.com/vllm-project/vllm/pull/71473) `[CI/Build] Fix `set_dummy_context` call in `test_gpu_input_batch_v2` after #67084 and #64878` | bug,infra | ? | - |
| - | [#71481](https://github.com/vllm-project/vllm/pull/71481) `[Rust Frontend] Join runtime workers on a reaper thread instead of detaching them` |  | ? | - |
| - | [#71483](https://github.com/vllm-project/vllm/issues/71483) `[Performance]: CPU KV hint release scans unrelated pending retains on the scheduler thread` | infra,perf | ? | - |
| - | [#71491](https://github.com/vllm-project/vllm/pull/71491) `[XPU][UT] Use current_platform.device_type in single_pp_stage_test_worker` | nvidia | ? | - |
| - | [#71496](https://github.com/vllm-project/vllm/pull/71496) `[CI] Enforce banned torch.cuda APIs with Ruff` | infra,nvidia | ? | - |
| - | [#71498](https://github.com/vllm-project/vllm/pull/71498) `[Perf][EC Connector] Build NIXL transfer descriptors as an Nx3 array` | infra,perf | ? | - |
| - | [#71508](https://github.com/vllm-project/vllm/pull/71508) `[CI][XPU] Re-enable test_speculators_correctness.py in Intel CI` | bug,infra,nvidia | ? | - |
| P1 | [#71513](https://github.com/vllm-project/vllm/pull/71513) `[KV Connector][Mooncake] Make the Mamba checkpoint backoff opt-in` |  | main | - |
| P0 | [#71520](https://github.com/vllm-project/vllm/issues/71520) `[Bug]: Qwen3.5/3.6/3.8 tokenized with Qwen2's split rule under transformers 5.16 (NVIDIA 26.09 container) — Th` | nvidia | ? | - |
| P1 | [#71525](https://github.com/vllm-project/vllm/pull/71525) `[ROCm][Perf][DSv4.1] Use MHCPostOp for the DSpark draft's last post-mix` | perf,rocm | main | - |
| - | [#71527](https://github.com/vllm-project/vllm/pull/71527) `[Rust Frontend][gRPC] Report prompt cache counts on the prompt frame` | perf | ? | - |
| - | [#71533](https://github.com/vllm-project/vllm/pull/71533) `[Rust Frontend] Rename parser `SpecialToken` to `MarkerToken`` |  | ? | - |
| - | [#71535](https://github.com/vllm-project/vllm/pull/71535) `[MM] Support mm_device_do_normalize for DiffusionGemma` | perf | ? | - |
| - | [#71538](https://github.com/vllm-project/vllm/pull/71538) `[CI][ROCm] Keep vLLM out of the spawned HIP memory probe in tests` | infra,rocm | ? | - |
| P1 | [#71560](https://github.com/vllm-project/vllm/pull/71560) `[ROCm][Perf][DSv4.1] Build the SWA decode metadata in one or two launches at any batch size on gfx950` | infra,perf,rocm | main | - |
| - | [#71566](https://github.com/vllm-project/vllm/pull/71566) `[Misc][AuxOutput] Warn when missing routed experts refuse KV connector hits` | perf | ? | - |
| P1 | [#71570](https://github.com/vllm-project/vllm/pull/71570) `[MoE] Route compressed-tensors MXFP4 W4A16 MoE through the MXFP4 oracle` | quant | main | - |
| - | [#71578](https://github.com/vllm-project/vllm/pull/71578) `[Rust Frontend] Match Qwen3 Coder tool-call wrappers by token identity` |  | ? | - |
| - | [#71579](https://github.com/vllm-project/vllm/pull/71579) `[CI] Fix check-dead-code failures on main` | bug,infra | ? | - |
| - | [#71595](https://github.com/vllm-project/vllm/pull/71595) `[Rust Frontend] Accept top_k -1 on /v1/messages` |  | ? | - |
| - | [#71596](https://github.com/vllm-project/vllm/pull/71596) `[Rust Frontend] Export KVCR secondary-tier metrics` |  | ? | - |
| - | [#71597](https://github.com/vllm-project/vllm/pull/71597) `[Bugfix][Rust Frontend] Keep the continued DeepSeek V3.2 assistant turn's reasoning` | bug | ? | - |
| - | [#71601](https://github.com/vllm-project/vllm/pull/71601) `[CI] Allow time for cold MoE kernel compilation` | infra,perf | ? | - |
| - | [#71608](https://github.com/vllm-project/vllm/pull/71608) `[Bugfix][Multimodal] Charge the stacked output of video/jpeg frame sequences` | bug | ? | - |
| - | [#71613](https://github.com/vllm-project/vllm/pull/71613) `[CI][ROCm] Fill the model info cache in the background at AMD job start` | infra,perf,rocm | ? | - |
| - | [#71625](https://github.com/vllm-project/vllm/pull/71625) `[Build] Declare CUDA kernel sources with per-compiler arch lists` | infra,nvidia,perf | ? | - |
| - | [#71628](https://github.com/vllm-project/vllm/pull/71628) `[CI] Fix a cross-stream race in the SimpleCPUOffload round-trip test` | bug,infra,risk | ? | - |
| - | [#71640](https://github.com/vllm-project/vllm/pull/71640) `[CI] Skip failing inkling2 test on ROCm requiring humming until #67685 lands` | infra,rocm | ? | - |
| - | [#71653](https://github.com/vllm-project/vllm/pull/71653) `[Bugfix][Rust Frontend] Keep explicit zero penalties over gRPC` | bug | ? | - |
| - | [#71658](https://github.com/vllm-project/vllm/issues/71658) `[Feature]: Support language-backbone LoRA for LFM3-VL` |  | ? | - |
| - | [#71664](https://github.com/vllm-project/vllm/pull/71664) `[ROCm][CI] Build ci-selector's ROCm kernel recorder in the AMD Docker Build Metadata step` | infra,perf,rocm | ? | - |
| P1 | [#71677](https://github.com/vllm-project/vllm/pull/71677) `[ROCm] DSv4.1 mono: merge K2(l) + K1(l+1) at TP4` | rocm | main | - |
| - | [#71683](https://github.com/vllm-project/vllm/pull/71683) `[Governance] Add Fangzhou-Ai as committer for AMD GPU / ROCm` | infra,rocm | ? | - |
| - | [#71736](https://github.com/vllm-project/vllm/pull/71736) `[LoRA] Support language-backbone LoRA for LFM3-VL` |  | ? | - |
| - | [#71737](https://github.com/vllm-project/vllm/pull/71737) `[Recipe] Add Qwen4-35B-A3B` | infra | ? | - |
| - | [#71741](https://github.com/vllm-project/vllm/pull/71741) `[Recipe] Enable Qwen4-35B-A3B FP8 on M890` | infra,quant | ? | - |
| - | [#71792](https://github.com/vllm-project/vllm/pull/71792) `[CI][ROCm] Run Inkling 2 tests from the repository root` | infra,rocm | ? | - |
| - | [#71796](https://github.com/vllm-project/vllm/pull/71796) `[Recipe] Kimi-K3.1-Pro: B200 AgentX preset, align with InferenceX#5279` | infra,nvidia | ? | - |

### vLLM — Open / submitted (1250 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| P1 | [#70238](https://github.com/vllm-project/vllm/pull/70238) `[ROCm][KV Offload] SimpleCPUOffload: keep the CPU KV cache unregistered, copy through a staging buffer` | perf,rocm | main | - |
| - | [#70239](https://github.com/vllm-project/vllm/pull/70239) `[Recipe] MiniMax-M3.1-Flash: sync the GB200 Dynamo AgentX presets to the cu135 frontier points (InferenceX #52` | infra,nvidia | ? | - |
| - | [#70240](https://github.com/vllm-project/vllm/issues/70240) `[Bug]: `--kv-cache-dtype` is ignored for Falcon models with rotary or ALiBi attention` | perf | ? | - |
| - | [#70241](https://github.com/vllm-project/vllm/pull/70241) `[Bugfix][Model] Pass cache_config to Falcon rotary and ALiBi attention` | bug | ? | - |
| - | [#70242](https://github.com/vllm-project/vllm/pull/70242) `[Bugfix][Scheduler] Free encoder cache hits on zero-token waiting skip` | bug,perf | ? | - |
| - | [#70243](https://github.com/vllm-project/vllm/pull/70243) `[Perf][Parser] Parse closed MiniMax M2 parameters once while streaming` | perf | ? | - |
| - | [#70247](https://github.com/vllm-project/vllm/pull/70247) `[Bugfix][Attention] Keep model-dtype query on SM100 without TRTLLM-GEN` | bug,nvidia | ? | - |
| - | [#70250](https://github.com/vllm-project/vllm/pull/70250) `[Perf][HY4] SM90 split-K sparse MLA decode for 8/16-head layers` | infra,nvidia,perf | ? | - |
| - | [#70251](https://github.com/vllm-project/vllm/pull/70251) `[KV Offload] Carry Request.session_id into ReqContext` |  | ? | - |
| - | [#70252](https://github.com/vllm-project/vllm/pull/70252) `[Perf][Frontend] Whisper: encode audio once for beam search and language auto-detection` | perf | ? | - |
| - | [#70254](https://github.com/vllm-project/vllm/pull/70254) `[Core] Reject prefix match units off the Mamba checkpoint alignment` | perf | ? | - |
| - | [#70255](https://github.com/vllm-project/vllm/pull/70255) `[Spec Decode] Tensor parallelism for the context-aware sparse draft head` | infra,nvidia,quant | ? | - |
| - | [#70256](https://github.com/vllm-project/vllm/pull/70256) `[Bugfix][Core] Count only recyclable held blocks against the SWA admission cap` | bug,perf | ? | - |
| - | [#70257](https://github.com/vllm-project/vllm/issues/70257) `[Bug]: KV event publisher binds or connects depending on how the same IPv6 address is spelled` |  | ? | - |
| - | [#70259](https://github.com/vllm-project/vllm/pull/70259) `[Perf][HiSparse] Batch Host row DMA descriptor preparation` | perf | ? | - |
| - | [#70260](https://github.com/vllm-project/vllm/pull/70260) `[Bugfix] Fix Responses API tool-call streaming when delta omits function.name` | bug | ? | - |
| - | [#70261](https://github.com/vllm-project/vllm/pull/70261) `[Bugfix][Model] Laguna: load the MoE router's e_score_correction_bias` | bug | ? | - |
| - | [#70262](https://github.com/vllm-project/vllm/pull/70262) `[Bugfix][Model Loader] Layerwise reload: accept weight loaders without __name__` | bug | ? | - |
| - | [#70263](https://github.com/vllm-project/vllm/pull/70263) `[Bugfix][Model Loader] Layerwise reload: start over after a reload that raised` | bug | ? | - |
| - | [#70264](https://github.com/vllm-project/vllm/issues/70264) `[Feature]: Support adaptive verification together with LoRA` |  | ? | - |
| - | [#70265](https://github.com/vllm-project/vllm/issues/70265) `[Feature]: Write the resolved vllm serve settings to a YAML file that --config can load` |  | ? | - |
| - | [#70266](https://github.com/vllm-project/vllm/issues/70266) `[Bug]: Inkling 2 Mini: prefix caching changes greedy output of image requests sent one at a time` | bug,perf | ? | - |
| - | [#70267](https://github.com/vllm-project/vllm/issues/70267) `[Bug]: Inkling 2 Mini: DSpark greedy output differs from no speculation on plain-text prompts, deterministical` |  | ? | - |
| - | [#70269](https://github.com/vllm-project/vllm/pull/70269) `[Perf][Model] Inkling 2: low-M projections on SM80 and SM86` | infra,perf | ? | - |
| - | [#70270](https://github.com/vllm-project/vllm/pull/70270) `[Bugfix][Multimodal] Reject text fallback matches that change special tokens` | bug | ? | - |
| P0 | [#70272](https://github.com/vllm-project/vllm/issues/70272) `[Bug][ROCm]: AITER kernels return different bits for identical calls on MI355X (gfx950)` | perf,rocm | ? | - |
| - | [#70273](https://github.com/vllm-project/vllm/issues/70273) `[Bug]: Muse-Glimmer-30B-NVFP4 hangs or crashes with "illegal memory access" on RTX PRO 5000 Blackwell when ano` | bug,nvidia,quant,risk | ? | - |
| - | [#70274](https://github.com/vllm-project/vllm/pull/70274) `[Test] Cache-path canary: a cached KV read must keep its answer next to a longer fresh prompt` | perf | ? | - |
| - | [#70275](https://github.com/vllm-project/vllm/issues/70275) `[Bug]: Custom JSONL object prompts are sent as strings by the pooling benchmark` | perf | ? | - |
| - | [#70276](https://github.com/vllm-project/vllm/pull/70276) `[Bugfix][Benchmark] Preserve structured prompts in custom JSONL datasets` | bug,perf | ? | - |
| - | [#70278](https://github.com/vllm-project/vllm/pull/70278) `[Frontend] Enable cache reset without developer mode` | infra,perf | ? | - |
| - | [#70282](https://github.com/vllm-project/vllm/pull/70282) `[Bugfix][KV Offload] Report failed filesystem stores after a flush` | bug | ? | - |
| - | [#70283](https://github.com/vllm-project/vllm/issues/70283) `[Performance][Multimodal] Encoder DP: single-image batches still pay shard + padded all-gather while other ran` | perf | ? | - |
| - | [#70284](https://github.com/vllm-project/vllm/pull/70284) `[Performance] Run single-item encoder DP batches locally on every rank` | nvidia,perf | ? | - |
| - | [#70287](https://github.com/vllm-project/vllm/issues/70287) `[Bug]: With VLLM_USE_NCCL_SYMM_MEM=1, all-reduces over non-TP groups (e.g. DCP) silently return the TP group's` | bug,risk | ? | - |
| - | [#70290](https://github.com/vllm-project/vllm/pull/70290) `[Bugfix][Rust Frontend] Prevent explicit Abort from overtaking Add` | bug | ? | - |
| - | [#70291](https://github.com/vllm-project/vllm/issues/70291) `[Bug]: Per-request speculative decoding metrics disappear when a custom stop string ends generation` | bug | ? | - |
| - | [#70292](https://github.com/vllm-project/vllm/pull/70292) `[Bugfix][Spec Decode] Preserve per-request metrics for frontend stop strings` | bug | ? | - |
| P0 | [#70294](https://github.com/vllm-project/vllm/pull/70294) `[Bugfix][ROCm][DSv4.1] Keep the FNUZ NaN byte out of the indexer K cache on gfx942` | bug,perf,risk,rocm | main | - |
| - | [#70296](https://github.com/vllm-project/vllm/issues/70296) `[Bug]: Skipping prompt logprob rows can erase the decoded text of a scored Unicode token` | bug | ? | - |
| - | [#70297](https://github.com/vllm-project/vllm/pull/70297) `[Bugfix][Frontend] Preserve unscored prompt context for byte-fallback logprobs` | bug | ? | - |
| - | [#70298](https://github.com/vllm-project/vllm/issues/70298) `[Bug]: Inkling 2 Mini: tool call written as XML text or never emitted, even with the official parsers (RTX 509` |  | ? | - |
| - | [#70299](https://github.com/vllm-project/vllm/pull/70299) `[Perf][Sampler] Use the sort path for single-row top-p before SM80` | perf | ? | - |
| - | [#70301](https://github.com/vllm-project/vllm/pull/70301) `[Refactor][Fast Start] Reorganize preload daemon implementation layout` | infra,nvidia | ? | - |
| - | [#70302](https://github.com/vllm-project/vllm/pull/70302) `[Bugfix][KV Offload] Store producer partial tails on request finish` | bug | ? | - |
| - | [#70303](https://github.com/vllm-project/vllm/pull/70303) `[Spec Decode] Add D-Cut predecessor surprise to the online acceptance estimator` |  | ? | - |
| - | [#70304](https://github.com/vllm-project/vllm/pull/70304) `[Bugfix][Parser] Return 400 for malformed Cohere tool schemas` | bug | ? | - |
| - | [#70306](https://github.com/vllm-project/vllm/issues/70306) `[Feature]: Disk-backed Engram tables for HY4 Flash` |  | ? | - |
| P1 | [#70308](https://github.com/vllm-project/vllm/pull/70308) `[ROCm][Perf][Sampler] Add bounded top-k sampling with AITER` | perf,rocm | main | - |
| - | [#70309](https://github.com/vllm-project/vllm/pull/70309) `[ROCm][Perf] ROCM_AITER_UNIFIED_ATTN: separate decode and prefill launches, Triton 2D hd256 prefill on gfx950` | perf,rocm | ? | - |
| - | [#70310](https://github.com/vllm-project/vllm/pull/70310) `[ROCm][Perf][Gemma4] Opt-in FP8 lm_head (VLLM_ROCM_FP8_LM_HEAD)` | perf,quant,rocm | ? | - |
| - | [#70311](https://github.com/vllm-project/vllm/pull/70311) `[ROCm][Perf] Fuse GeluAndMul(tanh) with per-token FP8 quantization of the down_proj input` | perf,quant,rocm | ? | - |
| - | [#70312](https://github.com/vllm-project/vllm/pull/70312) `[ROCm][Perf][Gemma4] One Triton kernel for q/k/v RMSNorm + RoPE + FP8 quant + KV cache write` | perf,quant,rocm | ? | - |
| - | [#70313](https://github.com/vllm-project/vllm/pull/70313) `[Perf][Gemma4] Per-layer inputs for the self-decoder layers only under --kv-sharing-fast-prefill` | perf | ? | - |
| P1 | [#70314](https://github.com/vllm-project/vllm/pull/70314) `[ROCm][Perf] FlyDSL FP8 GEMM and fused gated-MLP kernels for per-token FP8 linears on gfx950` | perf,quant,rocm | main | - |
| - | [#70315](https://github.com/vllm-project/vllm/pull/70315) `[ROCm][Perf][Gemma4] Fuse the per-layer residual / RMSNorm chain into three row-wise Triton kernels` | perf,rocm | ? | - |
| - | [#70316](https://github.com/vllm-project/vllm/pull/70316) `[ROCm][Perf][Gemma4] Fuse the per-layer-input (PLE) branch` | perf,rocm | ? | - |
| - | [#70317](https://github.com/vllm-project/vllm/pull/70317) `[ROCm][Perf][Gemma4] Opt-in FlyDSL FP8 gate_up with bf16 down_proj (VLLM_ROCM_FLYDSL_GATEUP_BF16)` | perf,quant,rocm | ? | - |
| - | [#70318](https://github.com/vllm-project/vllm/pull/70318) `[ROCm][Perf][Gemma4] Opt-in 4-bit (e2m1) KV cache for the global hd512 layers` | perf,rocm | ? | - |
| - | [#70324](https://github.com/vllm-project/vllm/pull/70324) `[Model][HY4 Flash] Support disk-backed Engram tables` |  | ? | - |
| - | [#70326](https://github.com/vllm-project/vllm/pull/70326) `[Model] Enable experimental Qwen4Exp prefill context parallelism on NVIDIA` | infra,nvidia | ? | - |
| - | [#70328](https://github.com/vllm-project/vllm/issues/70328) `[Bug]: Intermittent IMA in MLA on SM120 with cuBLAS 13.5.x / 13.6.0: nvjet GEMM over-reads the interleaved W_U` | nvidia | ? | - |
| - | [#70330](https://github.com/vllm-project/vllm/issues/70330) `[Bug]: Untyped tool parameters return null as the string "null" (Python parsers; Rust frontend returns null)` |  | ? | - |
| P0 | [#70331](https://github.com/vllm-project/vllm/pull/70331) `[ROCm][MoE] Overlap large eager routed MoE dispatch and combine on gfx950` | perf,rocm | main | - |
| P0 | [#70335](https://github.com/vllm-project/vllm/pull/70335) `[Bugfix][MoE] Use the real first local expert when EP does not divide num_experts` | bug,nvidia,quant | main | - |
| - | [#70336](https://github.com/vllm-project/vllm/issues/70336) `[Bug]: Inkling 2 renderer closes text-array assistant continuations and mishandles assistant refusal history` |  | ? | - |
| - | [#70337](https://github.com/vllm-project/vllm/pull/70337) `[Security][Transformers backend] Reject images and videos over max_model_len before preprocessing` |  | ? | - |
| - | [#70338](https://github.com/vllm-project/vllm/pull/70338) `[Bugfix][Frontend] Fix Inkling 2 assistant content part rendering` | bug | ? | - |
| - | [#70339](https://github.com/vllm-project/vllm/pull/70339) `[Bugfix] Use a 64-bit output offset in the Qwen3-VL pos-embed Triton kernel` | bug,perf,rocm | ? | - |
| - | [#70346](https://github.com/vllm-project/vllm/pull/70346) `[Transformers backend][LoRA] Load adapters of modules the checkpoint converters split` |  | ? | - |
| - | [#70350](https://github.com/vllm-project/vllm/issues/70350) `[Bug]: ECMooncakeConnector producer never releases per-consumer-address ZMQ sockets/topology cache; fd exhaust` | bug,infra,perf | ? | - |
| - | [#70351](https://github.com/vllm-project/vllm/pull/70351) `Fix/gemma4 constrained tool branch` | bug | ? | - |
| - | [#70352](https://github.com/vllm-project/vllm/pull/70352) `[KV Connector][NIXL] Expose unmatched push registrations and finished requests` |  | ? | - |
| P1 | [#70353](https://github.com/vllm-project/vllm/pull/70353) `[Bugfix][GPT-OSS] Match <\|end\|> by token ID after constrained JSON in Harmony` | bug | main | - |
| - | [#70354](https://github.com/vllm-project/vllm/pull/70354) `[Bugfix][Tool Parser] Skip an unpaired closing <\|"\|> in Gemma 4 tool arguments` | bug | ? | - |
| - | [#70358](https://github.com/vllm-project/vllm/pull/70358) `[Feature][KV Connector][Mooncake] Support producer PP for HiSparse host-pool imports` |  | ? | - |
| - | [#70360](https://github.com/vllm-project/vllm/pull/70360) `[Bugfix][UMBP] Touch what a hit loads, and shorten the hit past objects lost since the lookup` | bug | ? | - |
| - | [#70364](https://github.com/vllm-project/vllm/pull/70364) `[Bugfix][RL] Block resume_scheduler when weight update is incomplete` | bug | ? | - |
| - | [#70366](https://github.com/vllm-project/vllm/pull/70366) `[Bugfix][Structured Output] Reject grammars that match no output with 400 instead of failing mid-generation` | bug | ? | - |
| - | [#70367](https://github.com/vllm-project/vllm/issues/70367) `[Bug]: Engine core accepts a malformed multimodal PlaceholderRange from an engine client and fails in the sche` |  | ? | - |
| - | [#70368](https://github.com/vllm-project/vllm/pull/70368) `[Bugfix][Core] Validate multimodal placeholder ranges from engine clients` | bug,infra | ? | - |
| - | [#70369](https://github.com/vllm-project/vllm/pull/70369) `[Spec Decode][MRV2] Profile adaptive verification on verify-shaped batches` | infra | ? | - |
| - | [#70370](https://github.com/vllm-project/vllm/issues/70370) `[Bug]: Rust frontend audio processor pads every clip to the longest in a batch, costing item count × longest c` |  | ? | - |
| - | [#70371](https://github.com/vllm-project/vllm/pull/70371) `[Bugfix][Batch Invariance] Make CUDA reduce-scatter independent of destination rank` | bug,infra,nvidia | ? | - |
| P1 | [#70372](https://github.com/vllm-project/vllm/pull/70372) `[Perf] DCP sparse MLA: convert the top-k once per index group` | perf | main | - |
| - | [#70373](https://github.com/vllm-project/vllm/issues/70373) `[Bug]: With `--reasoning-parser qwen3`, `enable_thinking: false` requests get special tokens (`<\|im_end\|>`, `<` | bug | ? | - |
| - | [#70375](https://github.com/vllm-project/vllm/issues/70375) `[Bug]: [vllm._custom_ops] reshape_and_cache(_flash): ignores head stride on strided K/V and corrupts KV cache` | perf,risk | ? | - |
| - | [#70376](https://github.com/vllm-project/vllm/issues/70376) `[Bug]: [vllm._custom_ops] topk_softmax / topk_sigmoid: overwrites out-of-slice memory and fails on empty batch` |  | ? | - |
| - | [#70377](https://github.com/vllm-project/vllm/issues/70377) `[Bug]: [vllm._custom_ops] top_k_per_row_prefill: overwrites out-of-slice memory and returns wrong indices` |  | ? | - |
| - | [#70378](https://github.com/vllm-project/vllm/issues/70378) `[Bug]: [vllm._custom_ops] rms_norm: cudaErrorMisalignedAddress on non-16B-aligned strided FP16/BF16 input` |  | ? | - |
| - | [#70379](https://github.com/vllm-project/vllm/issues/70379) `[Bug]: [vllm._custom_ops] grouped_topk: silently returns wrong routing weights on non-contiguous scores tensor` | risk | ? | - |
| - | [#70380](https://github.com/vllm-project/vllm/issues/70380) `[Bug]: [vllm._custom_ops] shuffle_rows: ignores row stride on non-contiguous input and reads out-of-slice memo` |  | ? | - |
| - | [#70381](https://github.com/vllm-project/vllm/issues/70381) `[Bug]: [vllm._custom_ops] awq_dequantize: ignores row stride on non-contiguous qweight tensor` | quant | ? | - |
| - | [#70382](https://github.com/vllm-project/vllm/issues/70382) `[Bug]: [vllm._custom_ops] convert_fp8: overwrites memory outside strided output slice and returns wrong values` |  | ? | - |
| - | [#70383](https://github.com/vllm-project/vllm/issues/70383) `[Bug]: [vllm._custom_ops] hadacore_transform: overwrites out-of-slice memory and fails on empty batch` | quant | ? | - |
| - | [#70384](https://github.com/vllm-project/vllm/pull/70384) `[Bugfix][KV Offload] Hold chunks of requests waiting on a promotion` | bug | ? | - |
| - | [#70385](https://github.com/vllm-project/vllm/issues/70385) `[Bug][Frontend]: chat_template_kwargs["tools"] overrides server-built tools and triggers HTTP 500 KeyError on ` |  | ? | - |
| - | [#70386](https://github.com/vllm-project/vllm/pull/70386) `[Bugfix][Benchmark] Require a full match for regex benchmark correctness` | bug,perf | ? | - |
| - | [#70387](https://github.com/vllm-project/vllm/pull/70387) `[Bugfix][Multimodal] Truncate Gemma 4 audio at the feature extractor limit` | bug,risk | ? | - |
| - | [#70388](https://github.com/vllm-project/vllm/pull/70388) `[Feat] Unified test and benchmark suite for the DSA indexer` | infra,perf | ? | - |
| - | [#70389](https://github.com/vllm-project/vllm/pull/70389) `[Bugfix][Kernel] Guard hadacore_transform on strided inputs and empty batches` | bug,nvidia,perf | ? | - |
| - | [#70390](https://github.com/vllm-project/vllm/pull/70390) `[Bugfix][Frontend] Reserve tools, conversation, messages, and image_order in chat_template_kwargs` | bug | ? | - |
| - | [#70391](https://github.com/vllm-project/vllm/pull/70391) `[ROCm][Kernel] Migrate rocm paged attention to torch stable abi` | infra,perf,rocm | ? | - |
| - | [#70392](https://github.com/vllm-project/vllm/pull/70392) `[Bugfix] Fix IPv6 endpoints for cache event publishers` | bug,perf | ? | - |
| - | [#70393](https://github.com/vllm-project/vllm/pull/70393) `[Bugfix] Fix DeepEP JIT kernel loading with CUDA 13.5` | bug,nvidia,perf | ? | - |
| - | [#70394](https://github.com/vllm-project/vllm/pull/70394) `[Perf] Tune cooperative TopK SM100/SM90: 8-CTA clusters for 9-15 rows` | nvidia,perf | ? | - |
| - | [#70395](https://github.com/vllm-project/vllm/pull/70395) `[Bugfix] FP8: keep layers inside modules_to_not_convert modules unquantized` | bug,quant | ? | - |
| P0 | [#70396](https://github.com/vllm-project/vllm/pull/70396) `[ROCm] PCP with FULL cudagraphs during decode` | nvidia,rocm | main | - |
| - | [#70398](https://github.com/vllm-project/vllm/issues/70398) `[Bug]: nemotron_v3 / granite_thinking_parser ignore force_nonempty_content set via --default-chat-template-kwa` |  | ? | - |
| - | [#70399](https://github.com/vllm-project/vllm/pull/70399) `[Bugfix][Parser] Honor server-default force_nonempty_content in Nemotron V3 and Granite 4.2 parsers` | bug | ? | - |
| P1 | [#70400](https://github.com/vllm-project/vllm/pull/70400) `[Bugfix][Quantization] Keep per-shard FP8 weight scales on CUTLASS` | bug,nvidia,quant | main | - |
| - | [#70401](https://github.com/vllm-project/vllm/issues/70401) `[Feature][ROCm]: ShardQ for DeepSeek V4.1` | rocm | ? | - |
| - | [#70402](https://github.com/vllm-project/vllm/issues/70402) `[Feature][ROCm]: ShardQ for DeepSeek V4` | rocm | ? | - |
| - | [#70403](https://github.com/vllm-project/vllm/issues/70403) `[Feature][ROCm]: ShardQ for GLM-5.3-Flash` | rocm | ? | - |
| - | [#70404](https://github.com/vllm-project/vllm/pull/70404) `[Fix] cache: Respect row strides in convert_fp8` | bug,perf | ? | - |
| - | [#70405](https://github.com/vllm-project/vllm/pull/70405) `Fix: preserve skip_special_tokens in Qwen3Parser when thinking and tools are disabled` | bug | ? | - |
| - | [#70407](https://github.com/vllm-project/vllm/pull/70407) `[1/N][Kernel] TopK-v3: dynamic cluster-cooperative TopK` | perf | ? | - |
| - | [#70408](https://github.com/vllm-project/vllm/issues/70408) `[Bug]: KV a connector loads is prefix-cached as if vLLM computed it, so requests with the same tokens reuse it` |  | ? | - |
| - | [#70410](https://github.com/vllm-project/vllm/issues/70410) `[RFC]: cross-model KV translation (speculative encoding)` | quant | ? | - |
| - | [#70411](https://github.com/vllm-project/vllm/pull/70411) `[2/N][Kernel] TopK-v3: multi-launch cluster-cooperative TopK` | perf | ? | - |
| - | [#70414](https://github.com/vllm-project/vllm/pull/70414) `[Bugfix][Spec Decode] Validate Eagle3/DFlash auxiliary hidden-state layer bounds` | bug | ? | - |
| - | [#70415](https://github.com/vllm-project/vllm/issues/70415) `[Bug]: Model Runner V2 `_bias_kernel` can set an allowed token to -inf when `allowed_token_ids` and `logit_bia` | perf | ? | - |
| - | [#70416](https://github.com/vllm-project/vllm/issues/70416) `[Tracking Issue] Stabilizing DSA: correctness and scaling to long-context` | bug | ? | - |
| - | [#70417](https://github.com/vllm-project/vllm/issues/70417) `[Bug]: Multi-module MTP draft-input shift kernels race between warps (`_shift_input_embeds_kernel`, `_shift_in` | bug,perf,risk | ? | - |
| - | [#70419](https://github.com/vllm-project/vllm/issues/70419) `[Bug]: INT4 per-token-head KV cache ignores chunked local attention and R-SWA masks in Triton unified attentio` | perf,quant,rocm | ? | - |
| P0 | [#70422](https://github.com/vllm-project/vllm/pull/70422) `[Bugfix][ROCm] Measure CUDA graph capture memory by the exact VRAM count` | bug,nvidia,rocm | main | - |
| - | [#70423](https://github.com/vllm-project/vllm/pull/70423) `[Bugfix][Benchmark] Default --hf-split to train for the conversation HF datasets` | bug,perf | ? | - |
| - | [#70424](https://github.com/vllm-project/vllm/issues/70424) `[RFC]: let the served model write its own KV cache from per-layer inputs` | perf,quant | ? | - |
| - | [#70425](https://github.com/vllm-project/vllm/issues/70425) `[Bug]: Mamba prefill checkpoint is exported into a relocated speculative block at prefix_cache_retention_inter` |  | ? | - |
| - | [#70426](https://github.com/vllm-project/vllm/pull/70426) `[Bugfix][Mamba] Reserve the prefill checkpoint in a speculative block column` | bug,perf | ? | - |
| P1 | [#70427](https://github.com/vllm-project/vllm/pull/70427) `[Bugfix][Quantization] Keep zero inside the INT4 per-token-head KV cache quantization range` | bug,infra,perf,quant,rocm | main | - |
| - | [#70428](https://github.com/vllm-project/vllm/issues/70428) `[Bug]: GLM-4.7 structural tag builder returns HTTP 500 for a non-dict tool property schema` | rocm | ? | - |
| - | [#70429](https://github.com/vllm-project/vllm/pull/70429) `[Frontend] Replace `VLLM_DEBUG_LOG_API_SERVER_RESPONSE` with `--debug-log-api-server-response`` |  | ? | - |
| - | [#70430](https://github.com/vllm-project/vllm/pull/70430) `[Bugfix][Frontend] Convert untyped tool parameter null literals to JSON null` | bug | ? | - |
| - | [#70431](https://github.com/vllm-project/vllm/pull/70431) `[Bugfix][Kernel] Handle non-contiguous and empty inputs in hadacore_transform` | bug,nvidia,perf | ? | - |
| - | [#70432](https://github.com/vllm-project/vllm/pull/70432) `[Bugfix][Kernel] Honor row strides in convert_fp8` | bug,perf | ? | - |
| - | [#70433](https://github.com/vllm-project/vllm/pull/70433) `[Bugfix][Kernel] Honor output row stride in top_k_per_row_prefill` | bug,perf | ? | - |
| - | [#70434](https://github.com/vllm-project/vllm/pull/70434) `[Benchmark] Send per-entry extra_body from custom JSONL datasets` | perf | ? | - |
| - | [#70436](https://github.com/vllm-project/vllm/pull/70436) `[ROCm][Kernel] Migrate Octave KV cache to libtorch stable` | infra,perf,rocm | ? | - |
| - | [#70437](https://github.com/vllm-project/vllm/pull/70437) `[Bugfix][Tool Parser] Handle non-dict tool property schemas in GLM-4.7 structural tag builder` | bug | ? | - |
| - | [#70438](https://github.com/vllm-project/vllm/pull/70438) `[Frontend] Replace VLLM_LOG_STATS_INTERVAL with --log-stats-interval` |  | ? | - |
| - | [#70439](https://github.com/vllm-project/vllm/pull/70439) `[Bugfix][Spec Decode] Add barrier to in-place MTP draft-input shift kernels` | bug,perf | ? | - |
| - | [#70441](https://github.com/vllm-project/vllm/pull/70441) `[Bugfix][RL] Allocate the packed IPC weight buffer outside expandable segments` | bug | ? | - |
| - | [#70442](https://github.com/vllm-project/vllm/pull/70442) `[Spec Decode] Share and apply target embed_norm in DFlash/DFlash2 drafters` |  | ? | - |
| P1 | [#70443](https://github.com/vllm-project/vllm/pull/70443) `[ROCm][Perf] Add fused Triton BF16-WMMA fallback for rocm_fp8_mqa_logits` | perf,rocm | main | - |
| - | [#70444](https://github.com/vllm-project/vllm/pull/70444) `[Bugfix][Ray] Spawn the engine core when Ray is initialized in the caller` | bug | ? | - |
| - | [#70446](https://github.com/vllm-project/vllm/pull/70446) `[XPU][Bugfix] Repack ARK int4 weights into presized qweight storage` | bug,nvidia,quant | ? | - |
| - | [#70447](https://github.com/vllm-project/vllm/pull/70447) `[Bugfix][ROCm][DSv4.1] Guard AMD decoder replay on swa_cache_layer.bounded_replay` | bug,rocm | ? | - |
| - | [#70448](https://github.com/vllm-project/vllm/pull/70448) `[Bugfix][ROCm] Allow native fallback in SparseAttnIndexer.forward_hip on non-AITER ROCm` | bug,rocm | ? | - |
| - | [#70450](https://github.com/vllm-project/vllm/issues/70450) `[Bug]: Rust vllm-bench --num-runs summary shows 0 for metrics that weren't measured` | perf | ? | - |
| - | [#70451](https://github.com/vllm-project/vllm/pull/70451) `[Rust][Benchmark] Skip unmeasured metrics in the multi-run summary` | perf | ? | - |
| - | [#70453](https://github.com/vllm-project/vllm/pull/70453) `[SP] Use module hooks and pluggable fused boundaries` | infra,perf | ? | - |
| - | [#70454](https://github.com/vllm-project/vllm/pull/70454) `[Bugfix][Core] Tag MultiprocExecutor RPCs with call_id to discard stale worker replies` | bug | ? | - |
| - | [#70455](https://github.com/vllm-project/vllm/pull/70455) `[Perf][GLM-5.3] Add FlashInfer warp split-K GEMMs to the SM100 low-latency table` | nvidia,perf | ? | - |
| P0 | [#70460](https://github.com/vllm-project/vllm/pull/70460) `[Bugfix] Honor local attention masks in packed INT4 Triton attention` | bug,quant,rocm | main | - |
| - | [#70461](https://github.com/vllm-project/vllm/pull/70461) `[Bugfix][Perf][KV Connector][Mooncake] Unblock ready KV sends from sender worker HoL` | bug,perf | ? | - |
| - | [#70462](https://github.com/vllm-project/vllm/pull/70462) `[Bugfix] Synchronize allowed-token restore before applying logit bias` | bug | ? | - |
| - | [#70463](https://github.com/vllm-project/vllm/pull/70463) `[Bugfix][Benchmark] Use a monotonic clock for request pacing` | bug,perf | ? | - |
| - | [#70464](https://github.com/vllm-project/vllm/pull/70464) `[Bugfix][Kernel] NVFP4 emulation: compile on pre-SM89 CUDA GPUs without float8e4nv` | bug,infra,nvidia,perf,quant | ? | - |
| - | [#70465](https://github.com/vllm-project/vllm/pull/70465) `[Perf][Inkling2] Use native MXFP8 for SM120 prefill experts` | infra,nvidia,perf,quant | ? | - |
| - | [#70466](https://github.com/vllm-project/vllm/pull/70466) `[Perf][Inkling2] Fuse the SM120 prefill controller up projection and blend` | nvidia,perf | ? | - |
| - | [#70467](https://github.com/vllm-project/vllm/pull/70467) `[Perf] Pull Run:ai model files once when the tokenizer shares the model URI` | perf | ? | - |
| - | [#70469](https://github.com/vllm-project/vllm/pull/70469) `[Core][Mamba] Support internal checkpoints in all prefill chunks ` | perf | ? | - |
| - | [#70470](https://github.com/vllm-project/vllm/issues/70470) `[Bug]: Ripple parser executes fenced code-block tool-call examples as real tool calls` |  | ? | - |
| - | [#70471](https://github.com/vllm-project/vllm/pull/70471) `[Bugfix][Model] Fix batch invariance for Inkling2 and DSpark under VLLM_BATCH_INVARIANT=1` | bug | ? | - |
| - | [#70472](https://github.com/vllm-project/vllm/pull/70472) `[Bugfix][Parser] Keep fenced Ripple tool-call examples as content` | bug | ? | - |
| - | [#70473](https://github.com/vllm-project/vllm/pull/70473) `[Bugfix][Inkling2] Defer same-step prefix hits on short-conv state` | bug,perf | ? | - |
| - | [#70476](https://github.com/vllm-project/vllm/pull/70476) `[KV Connector] Keep non-native connector KV out of native prefix-cache hits` | perf | ? | - |
| - | [#70477](https://github.com/vllm-project/vllm/pull/70477) `Remove dead VLLM_CPU_MOE_PREPACK from s390x build commands` | infra | ? | - |
| - | [#70478](https://github.com/vllm-project/vllm/pull/70478) `[Muse Spark] Specialized decode: decode-shape autotune, TP4/QKV fixes, and the DFlash2 drafter (stacked on #68` | nvidia,perf | ? | - |
| - | [#70479](https://github.com/vllm-project/vllm/pull/70479) `[Bugfix][Spec Decode] Restore the stale-drafts check for batch-sharded draft logits` | bug | ? | - |
| - | [#70481](https://github.com/vllm-project/vllm/pull/70481) `[Multimodal] Enable batch-invariant FA4 for Qwen3-VL vision on SM100` | nvidia | ? | - |
| - | [#70482](https://github.com/vllm-project/vllm/pull/70482) `[Test] Cover forward progress after multi-group KV loads` |  | ? | - |
| - | [#70483](https://github.com/vllm-project/vllm/pull/70483) `[Attention] Add MXFP8_PREFILL: causal MXFP8 prefill on Blackwell` | infra,nvidia,quant | ? | - |
| - | [#70484](https://github.com/vllm-project/vllm/pull/70484) `[Bugfix][Core] Fix BlockPool benchmark hash block size` | bug,perf | ? | - |
| P1 | [#70485](https://github.com/vllm-project/vllm/pull/70485) `[ROCm][Perf] Skip empty query tiles in the prefix_prefill kernels` | perf,rocm | main | - |
| - | [#70486](https://github.com/vllm-project/vllm/pull/70486) `[Test] Cover Triton split-K attention at 64 segments with long contexts` | rocm | ? | - |
| - | [#70490](https://github.com/vllm-project/vllm/issues/70490) `[Bugfix][Anthropic] /v1/messages drops the system prompt when the billing header shares its text block` |  | ? | - |
| - | [#70491](https://github.com/vllm-project/vllm/pull/70491) `[KV Offload] Reserve pool blocks for KV that arrives ahead of its request` | perf | ? | - |
| - | [#70492](https://github.com/vllm-project/vllm/issues/70492) `[Feature]: Intel XPU batch invariant` | nvidia,quant | ? | - |
| - | [#70494](https://github.com/vllm-project/vllm/issues/70494) `[Feature]: Topology-aware MoE data-parallel mode to avoid silent cross-DP MoE-TP degradation on non-NVLink GPU` | quant,risk | ? | - |
| - | [#70495](https://github.com/vllm-project/vllm/pull/70495) `[Perf][HY4-Flash] Fuse QKV-A and indexer input projections into a single GEMM` | perf | ? | - |
| - | [#70496](https://github.com/vllm-project/vllm/pull/70496) `[Feature] Schedule KV hole repair and private hybrid replay` | infra,perf | ? | - |
| - | [#70497](https://github.com/vllm-project/vllm/pull/70497) `[Core] Add topology-aware --moe-dp-mode to avoid cross-DP MoE-TP on non-NVLink GPUs` |  | ? | - |
| - | [#70498](https://github.com/vllm-project/vllm/pull/70498) `[Bugfix][Anthropic] Keep system prompt remainder when stripping billing header line` | bug | ? | - |
| - | [#70499](https://github.com/vllm-project/vllm/pull/70499) `[KV Offload] Act on prefetch hints instead of waiting for the request` | perf | ? | - |
| - | [#70500](https://github.com/vllm-project/vllm/pull/70500) `[Bugfix][Multimodal] Keep mm_device_do_normalize consistent with processor kwargs` | bug | ? | - |
| - | [#70501](https://github.com/vllm-project/vllm/pull/70501) `[Bugfix][Quantization] Fix Ada NVFP4 emulation scale rounding` | bug,infra,quant | ? | - |
| P1 | [#70502](https://github.com/vllm-project/vllm/pull/70502) `[Perf] Dtype-aware prefill logits budget for the sparse indexer` | infra,perf | main | - |
| - | [#70503](https://github.com/vllm-project/vllm/pull/70503) `[Security] Validate Rust structured-output schema types` |  | ? | - |
| - | [#70504](https://github.com/vllm-project/vllm/pull/70504) `[Bugfix][Distributed] Support generic PyTorch streams in PyNccl` | bug | ? | - |
| - | [#70505](https://github.com/vllm-project/vllm/issues/70505) `[RFC][hisparse]: Asymmetric residency priority for index-sharing sparse-MLA models: keep the owner layer's pag` |  | ? | - |
| P1 | [#70506](https://github.com/vllm-project/vllm/pull/70506) `[Feature][Attention] k8v4_per_token_head: int8 keys + int4 values KV cache` | perf,quant | main | - |
| - | [#70507](https://github.com/vllm-project/vllm/pull/70507) `[Security] Guard FULL CUDA graphs for Bailing speculative decoding` | nvidia | ? | - |
| - | [#70508](https://github.com/vllm-project/vllm/issues/70508) `[Bug]: Missing multimodal encoder payload kills EngineCore instead of failing the request` |  | ? | - |
| - | [#70509](https://github.com/vllm-project/vllm/pull/70509) `[Bugfix][Frontend] Return text/plain for audio response_format=text` | bug | ? | - |
| - | [#70510](https://github.com/vllm-project/vllm/pull/70510) `[Bugfix] Bound prompt embeds decode budget per request` | bug | ? | - |
| - | [#70515](https://github.com/vllm-project/vllm/pull/70515) `[Bugfix][MoE] Handle strided grouped topk scores` | bug | ? | - |
| P1 | [#70516](https://github.com/vllm-project/vllm/pull/70516) `[Bugfix][MoE] Keep the Triton MXFP4 kernel tensors on the original storage across reload` | bug,perf,quant,rocm | main | - |
| - | [#70517](https://github.com/vllm-project/vllm/pull/70517) `[Bugfix][Scheduler] Fail only offending request when worker-stripped MM payload is uncached` | bug | ? | - |
| - | [#70518](https://github.com/vllm-project/vllm/pull/70518) `[Perf][Attention] Two-pass head_dim-512 PrefixLM prefill on SM80 in the Triton backend` | infra,nvidia,perf,rocm | ? | - |
| - | [#70519](https://github.com/vllm-project/vllm/pull/70519) `[Perf][Attention] Read strided K/V directly in the TurboQuant store` | infra,perf,quant | ? | - |
| - | [#70520](https://github.com/vllm-project/vllm/pull/70520) `[Feature][KV Connector] Support multiple HF3FS KV cache layouts` | perf | ? | - |
| - | [#70523](https://github.com/vllm-project/vllm/pull/70523) `[Benchmark] Support benchmark daemon warm start performance through `vllm bench` cli` | perf | ? | - |
| - | [#70524](https://github.com/vllm-project/vllm/pull/70524) `[Bugfix][CPU] Handle 3D query/key in the CPU rotary embedding kernel` | bug,infra,perf | ? | - |
| - | [#70525](https://github.com/vllm-project/vllm/issues/70525) `[RFC][Tracking]: LoRA for RL post-training` |  | ? | - |
| - | [#70526](https://github.com/vllm-project/vllm/pull/70526) `[XPU][CI][KV Offload] Enable KV offload GSM8K e2e and offloading connector tests on Intel XPU` | infra,nvidia | ? | - |
| - | [#70527](https://github.com/vllm-project/vllm/issues/70527) `[Bug]: [Kernel] silu_and_mul / activation kernels: out-of-slice read/write on strided views and SIGFPE on size` | perf | ? | - |
| - | [#70528](https://github.com/vllm-project/vllm/issues/70528) `[Bug]: TP=2 + DFlash2: per-rank Inductor RMSNorm reduction blocks (#61053) make the ranks verify different dra` | risk | ? | - |
| - | [#70529](https://github.com/vllm-project/vllm/pull/70529) `[Model][Determinism] Inkling 2: batch invariance on A100, H100 and B200` | nvidia | ? | - |
| - | [#70530](https://github.com/vllm-project/vllm/pull/70530) `[Perf][Inkling2] Fuse the loop message controllers for small batches on SM8x and SM90` | nvidia,perf | ? | - |
| - | [#70531](https://github.com/vllm-project/vllm/pull/70531) `[Rust Frontend] Return the GenerateRequest from the raw-JSON Render RPC` |  | ? | - |
| - | [#70535](https://github.com/vllm-project/vllm/pull/70535) `[Bugfix] Include speculative lookahead in local KV cache bounds` | bug,infra,perf | ? | - |
| - | [#70536](https://github.com/vllm-project/vllm/pull/70536) `[Perf] b12x MXFP8 linears: quantized activations for every call` | perf,quant | ? | - |
| - | [#70538](https://github.com/vllm-project/vllm/issues/70538) `[Bug]: DFlash2 probabilistic drafting emits runs of token 0 ("!!!!") on Qwen3.8-27B; 31840cf safety guards nev` |  | ? | - |
| - | [#70539](https://github.com/vllm-project/vllm/issues/70539) `[RFC]: Landing QuACK kernels in vLLM` | perf,quant | ? | - |
| - | [#70541](https://github.com/vllm-project/vllm/pull/70541) `[Bugfix][Kernel] Validate activation layouts before CUDA launch` | bug,nvidia,perf | ? | - |
| - | [#70542](https://github.com/vllm-project/vllm/issues/70542) `[Bug]: step3 tool parser returns HTTP 500 when tool properties is not a dict` | rocm | ? | - |
| - | [#70543](https://github.com/vllm-project/vllm/pull/70543) `[Core] Report a busy EngineCore that stops making progress in `/health_generate`` |  | ? | - |
| - | [#70544](https://github.com/vllm-project/vllm/pull/70544) `[Bugfix][Kernel] Check topk_softmax/topk_sigmoid outputs and skip empty batches` | bug,perf | ? | - |
| - | [#70545](https://github.com/vllm-project/vllm/pull/70545) `[Bugfix][Kernel] Fall back to narrower loads in rms_norm for unaligned rows` | bug,perf | ? | - |
| - | [#70546](https://github.com/vllm-project/vllm/pull/70546) `[Bugfix][Kernel] Reject unpacked K/V heads in reshape_and_cache(_flash)` | bug,perf | ? | - |
| - | [#70547](https://github.com/vllm-project/vllm/pull/70547) `[Bugfix][Kernel] Reject non-contiguous inputs in awq_dequantize` | bug,perf,quant | ? | - |
| - | [#70550](https://github.com/vllm-project/vllm/pull/70550) `[Bugfix] Clear the pending CUDA/HIP error after a failed host (un)registration` | bug,nvidia,rocm | ? | - |
| - | [#70552](https://github.com/vllm-project/vllm/pull/70552) `[CI][ROCm] Add reduced-model GLM-5.3 and GLM-5.3-Flash coverage on MI300 and MI355` | infra,rocm | ? | - |
| P1 | [#70554](https://github.com/vllm-project/vllm/pull/70554) `[Quant][EPLB] Enable EPLB for int4 GPTQ/AutoRound MoE on the Triton backend` | infra,quant,rocm | main | - |
| - | [#70555](https://github.com/vllm-project/vllm/pull/70555) `[EPLB] Add an incremental policy that moves a bounded number of experts` | infra,quant | ? | - |
| - | [#70556](https://github.com/vllm-project/vllm/pull/70556) `[Kernel] Skip padded rows in SM120 DeepGEMM FP4 MoE activation and requantization` | nvidia,perf,quant | ? | - |
| - | [#70557](https://github.com/vllm-project/vllm/pull/70557) `[Qwen3.5][XPU] Support block-FP8 sequence parallelism with fused all-gather/reduce-scatter GEMMs` | infra,nvidia,perf,quant | ? | - |
| - | [#70559](https://github.com/vllm-project/vllm/issues/70559) `[Bug]: ExampleConnector: a prompt one token longer than a stored block-aligned prompt takes the server down (n` | bug | ? | - |
| - | [#70560](https://github.com/vllm-project/vllm/pull/70560) `[Bugfix][Tool Parser] Preserve Step3 argument text when tool properties are malformed` | bug | ? | - |
| P1 | [#70561](https://github.com/vllm-project/vllm/pull/70561) `[Bugfix][Spec Decode] DFlash2: keep NaN out of the probabilistic draft distribution` | bug,risk | main | - |
| - | [#70562](https://github.com/vllm-project/vllm/pull/70562) `[KV Connector][Mooncake] Make Store configuration and initialization extensible` |  | ? | - |
| P1 | [#70565](https://github.com/vllm-project/vllm/pull/70565) `[Perf][ROCm][HY4 Flash] Reuse LatentUpProjection in amd/moe.py to skip redundant TP all-reduce` | perf,rocm | main | - |
| - | [#70566](https://github.com/vllm-project/vllm/pull/70566) `[Bugfix][Kernel] Fix online-softmax running-max corruption in UltraQuant unified attention` | bug,perf,quant,risk | ? | - |
| - | [#70567](https://github.com/vllm-project/vllm/pull/70567) `[Perf][Kernel] Fuse input quantization and expert scatter for small-batch SM120 MXFP4 MoE decode` | nvidia,perf,quant | ? | - |
| - | [#70568](https://github.com/vllm-project/vllm/issues/70568) `[Bug]: fused_a_gemm_kernel (dsv3_fused_a_gemm.cu): all 32 lanes of warp 4 run mbarrier.init on the same barrie` | bug,perf | ? | - |
| - | [#70569](https://github.com/vllm-project/vllm/pull/70569) `[Bugfix][Model] Preserve RADIO LayerScale defaults during dummy loading` | bug | ? | - |
| - | [#70570](https://github.com/vllm-project/vllm/issues/70570) `[Bug]: hadacore `hadamard_transform_kernel`: lanes read other lanes' `cp.async` data with no `__syncwarp()` af` | bug,quant | ? | - |
| P1 | [#70571](https://github.com/vllm-project/vllm/pull/70571) `[Bugfix][DCP] Support non-power-of-two head_dim and world_size in DCP Triton kernels` | bug,perf,rocm | main | - |
| - | [#70572](https://github.com/vllm-project/vllm/pull/70572) `[Bugfix] Add missing __syncwarp() in hadacore hadamard_transform_kernel` | bug,nvidia | ? | - |
| - | [#70573](https://github.com/vllm-project/vllm/issues/70573) `[Bug]:` | bug,quant | ? | - |
| - | [#70574](https://github.com/vllm-project/vllm/issues/70574) `[Bug]: vllm bench serve accepts --goodput e2el for pooling but omits request goodput` | bug,perf | ? | - |
| - | [#70575](https://github.com/vllm-project/vllm/pull/70575) `[Rust Frontend] Support output_mode='derender' on POST /inference/v1/generate` |  | ? | - |
| - | [#70576](https://github.com/vllm-project/vllm/pull/70576) `[Perf][CPU] Add fast path for frequency/presence-only penalties in CPUPenalties` | perf | ? | - |
| - | [#70577](https://github.com/vllm-project/vllm/pull/70577) `[Bugfix][Transformers backend] Offset positions of RoBERTa-style encoders by their padding_idx` | bug | ? | - |
| - | [#70579](https://github.com/vllm-project/vllm/pull/70579) `[Bugfix][Tool Parser] Fix InternLM2 streaming single-delta tool call losing arguments (#48347)` | bug | ? | - |
| P0 | [#70580](https://github.com/vllm-project/vllm/pull/70580) `[Bugfix][Kernel] Fix sliding-window V-masking in Triton unified attention for bidirectional SWA, mm_prefix, an` | bug,perf,rocm | main | - |
| - | [#70582](https://github.com/vllm-project/vllm/pull/70582) `[Model][Hardware] Inkling 2: optimize Triton relative attention and split-KV prefill on Ampere and Ada (SM80/S` | perf,rocm | ? | - |
| - | [#70584](https://github.com/vllm-project/vllm/pull/70584) `[Spec Decode] Add DFlash2 best-first tree builder` |  | ? | - |
| - | [#70585](https://github.com/vllm-project/vllm/pull/70585) `[Core][KV Events] Add BlockReused for adopted prefix cache hits` | perf | ? | - |
| - | [#70586](https://github.com/vllm-project/vllm/pull/70586) `[Bugfix] Guard empty segments and graph-capture padding in DiffKV Triton attention` | bug,rocm | ? | - |
| - | [#70587](https://github.com/vllm-project/vllm/pull/70587) `[Perf][Core] Memoize waiting-request prefix-cache hits with O(1) epoch validation` | perf | ? | - |
| - | [#70588](https://github.com/vllm-project/vllm/pull/70588) `[Bugfix][Hy4Flash] Keep chunked IndexPool MQA logits inputs 8-byte aligned` | bug | ? | - |
| - | [#70589](https://github.com/vllm-project/vllm/pull/70589) `[Bugfix][Mamba][KDA] Ensure 16-byte aligned contiguous state_indices for FlashInfer KDA decode` | bug,nvidia | ? | - |
| - | [#70590](https://github.com/vllm-project/vllm/pull/70590) `[Doc][Spec Decode] Document stateful custom logits processors under speculative decoding` | infra | ? | - |
| - | [#70591](https://github.com/vllm-project/vllm/issues/70591) `[Bug] DeepSeek-V4-Flash-Vision-Exp hangs at vision encoder cache profiling on 2x GB10 (sm_121) TP=2` | bug,perf,quant | ? | - |
| - | [#70592](https://github.com/vllm-project/vllm/pull/70592) `[Refactor][KV Connector] Share Mooncake Store KV buffer registration` |  | ? | - |
| P1 | [#70594](https://github.com/vllm-project/vllm/pull/70594) `[Bugfix] Fix E8M0 scale exponent overflow/underflow in mxfp4_mla reader` | bug,quant,risk | main | - |
| - | [#70595](https://github.com/vllm-project/vllm/pull/70595) `[Perf][DeepSeek-V4.1] Shard large prefill mHC boundaries on Hopper TP8 with EP` | nvidia,perf | ? | - |
| - | [#70596](https://github.com/vllm-project/vllm/pull/70596) `[Bugfix][Model] Keep Gemma 4 KV sharing on one pipeline stage` | bug | ? | - |
| - | [#70597](https://github.com/vllm-project/vllm/pull/70597) `[Bugfix][CUDAGraph] Stage dummy R-SWA prefix lengths during full graph capture` | bug,infra,nvidia | ? | - |
| - | [#70599](https://github.com/vllm-project/vllm/pull/70599) `[Bugfix][MoE] Respect output row stride and bound expert_map loads in moe_fused_mul_sum` | bug,perf | ? | - |
| - | [#70601](https://github.com/vllm-project/vllm/pull/70601) `Fix article grammar in code comments` | bug | ? | - |
| - | [#70602](https://github.com/vllm-project/vllm/pull/70602) `[KV Connector][Perf] Reuse cached Draft window pages in Mooncake P/D` | perf | ? | - |
| - | [#70603](https://github.com/vllm-project/vllm/pull/70603) `[Bugfix] Fix strided/non-contiguous input handling and guards in fused_embed_norm kernels` | bug,perf | ? | - |
| - | [#70605](https://github.com/vllm-project/vllm/pull/70605) `[Bugfix] Redact structured output constraints in crash input dumps` | bug | ? | - |
| - | [#70607](https://github.com/vllm-project/vllm/issues/70607) `[Bug]: NVFP4 vision encoder can't be sharded with TP>1 ("in features size is not multiple of 16") for Qwen3.8-` | bug,quant | ? | - |
| - | [#70608](https://github.com/vllm-project/vllm/pull/70608) `[Bugfix][Benchmark] Fix decimal bin boundaries in sweep plots` | bug,perf | ? | - |
| - | [#70609](https://github.com/vllm-project/vllm/pull/70609) `[Bugfix][Core] Clean up /health_generate probe tasks on shutdown and validate timeout_s` | bug | ? | - |
| - | [#70611](https://github.com/vllm-project/vllm/pull/70611) `[Transformers backend] Migrate GLM-4.1V and GLM-OCR` |  | ? | - |
| - | [#70612](https://github.com/vllm-project/vllm/pull/70612) `[CPU] Support custom logits processors in the non-Triton CPU model runner` | infra,rocm | ? | - |
| - | [#70613](https://github.com/vllm-project/vllm/pull/70613) `[Quantization] Name the layer in the NVFP4 in-features alignment error` | quant | ? | - |
| - | [#70614](https://github.com/vllm-project/vllm/issues/70614) `[Bug]: DeepSeek V4/V4.1 streaming holds nullable-string and undeclared-key tool arguments until </｜DSML｜parame` |  | ? | - |
| - | [#70616](https://github.com/vllm-project/vllm/pull/70616) `[Bugfix][Kernel] Fall back per layer when a forced --linear-backend cannot run an NVFP4 shape` | bug,perf,quant | ? | - |
| - | [#70617](https://github.com/vllm-project/vllm/pull/70617) `[Config] Warn when a top-level hf_overrides key only exists in text_config` |  | ? | - |
| - | [#70618](https://github.com/vllm-project/vllm/pull/70618) `[Bugfix][KV Offload][P2P] Report actual transferred bytes in producer write metrics` | bug | ? | - |
| - | [#70619](https://github.com/vllm-project/vllm/pull/70619) `[Bugfix][Parser] Stream nullable and undeclared string tool arguments before the value closes` | bug | ? | - |
| - | [#70620](https://github.com/vllm-project/vllm/pull/70620) `[Core][Spec Decode] Preserve cached target KV during local Draft replay` | perf | ? | - |
| - | [#70621](https://github.com/vllm-project/vllm/pull/70621) `[Perf][Spec Decode] Reuse cached Draft KV during local replay` | perf | ? | - |
| - | [#70622](https://github.com/vllm-project/vllm/pull/70622) `[Bugfix][Kernel] Honor VLLM_DISABLED_KERNELS for the NVFP4 W4A16 default` | bug,perf,quant | ? | - |
| - | [#70623](https://github.com/vllm-project/vllm/issues/70623) `[Bug]: Streaming /cohere/v2/chat computes logprobs when requested but drops them from content-delta SSE events` |  | ? | - |
| - | [#70624](https://github.com/vllm-project/vllm/pull/70624) `[Bugfix][Frontend] Return logprobs in Cohere v2 streaming content-delta events` | bug | ? | - |
| - | [#70625](https://github.com/vllm-project/vllm/issues/70625) `[Bug] StatelessProcessGroup.all_reduce silently ignores unsupported ReduceOp (e.g., ReduceOp.AVG), returning u` | risk | ? | - |
| P0 | [#70626](https://github.com/vllm-project/vllm/pull/70626) `[ROCm][Bugfix] Keep clamped FP8 MoE off AITER builds that drop swiglu_limit` | bug,quant,rocm | main | - |
| - | [#70627](https://github.com/vllm-project/vllm/pull/70627) `[Feature] Batch scheduler-based attention-hole repairs` | infra,perf | ? | - |
| - | [#70629](https://github.com/vllm-project/vllm/pull/70629) `[Perf][MoE] SM90 FlashInfer MegaMoE: host path (workspaces, shared experts, eager forward) and NVFP4 experts` | nvidia,perf,quant | ? | - |
| - | [#70630](https://github.com/vllm-project/vllm/pull/70630) `[Rust][Benchmark] Compare custom latency percentiles` | perf | ? | - |
| - | [#70632](https://github.com/vllm-project/vllm/issues/70632) `[Bug]: OffloadingConnector sync loads (`sync_load_budget_bytes > 0`) corrupt outputs of hybrid Mamba/GDN model` | perf,risk | ? | - |
| P1 | [#70633](https://github.com/vllm-project/vllm/pull/70633) `[Bugfix][KV Connector] Start sync KV loads before Mamba state pre-copy` | bug | main | - |
| - | [#70635](https://github.com/vllm-project/vllm/pull/70635) `[Bugfix][Core] Keep multimodal processor cache across sleep(mode="keep")` | bug,perf | ? | - |
| - | [#70638](https://github.com/vllm-project/vllm/pull/70638) `[Bugfix][Frontend] Copy tool_calls dicts in parse_chat_message_content to avoid mutating caller messages` | bug | ? | - |
| - | [#70640](https://github.com/vllm-project/vllm/pull/70640) `[Bugfix][Benchmark] Validate metric percentiles before sending requests` | bug,perf | ? | - |
| - | [#70641](https://github.com/vllm-project/vllm/pull/70641) `[Bugfix][Core] Fail pending MPClient utility futures when output loop exits` | bug | ? | - |
| - | [#70642](https://github.com/vllm-project/vllm/issues/70642) `[Bug]: A MultiConnector that can receive KV but is classified as nonreceiving` | bug | ? | - |
| - | [#70643](https://github.com/vllm-project/vllm/pull/70643) `[Bugfix][Rust Frontend] Handle overlong local IPC socket paths` | bug | ? | - |
| - | [#70644](https://github.com/vllm-project/vllm/pull/70644) `[Perf][Inkling2-mini] Fuse the DSpark greedy Markov head on SM12x` | perf | ? | - |
| P1 | [#70648](https://github.com/vllm-project/vllm/issues/70648) `[Bug]: Compressed-tensors NVFP4 MoE: experts with `input_global_scale` 0 make every token NaN on FLASHINFER_CU` | bug,nvidia,quant,risk | ? | - |
| - | [#70650](https://github.com/vllm-project/vllm/pull/70650) `[KV Connector][Mooncake] Generalize rank-local payload layouts` |  | ? | - |
| - | [#70651](https://github.com/vllm-project/vllm/pull/70651) `[Bugfix][Kernel] Guard mbarrier.init to lane 0 in dsv3_fused_a_gemm` | bug,perf | ? | - |
| - | [#70652](https://github.com/vllm-project/vllm/pull/70652) `[KV Transfer] Derive MultiConnector receive capability from its children` |  | ? | - |
| - | [#70653](https://github.com/vllm-project/vllm/pull/70653) `[Bugfix][Spec Decode] All-reduce DFlash2 candidate scores before draft selection` | bug,infra | ? | - |
| - | [#70655](https://github.com/vllm-project/vllm/pull/70655) `[Bugfix] Honor classifier_activation in the ModernBERT sequence classification head` | bug | ? | - |
| - | [#70656](https://github.com/vllm-project/vllm/pull/70656) `HiSparse DCP supports sm120` | nvidia | ? | - |
| - | [#70657](https://github.com/vllm-project/vllm/pull/70657) `[Perf][Multimodal] Pin only the used prefix of ShmTensorArena slots` | infra,perf | ? | - |
| - | [#70658](https://github.com/vllm-project/vllm/issues/70658) `[Bug]: Late streaming-input EOF drops the terminal RequestOutput` |  | ? | - |
| - | [#70660](https://github.com/vllm-project/vllm/pull/70660) `[Bugfix][Frontend] Emit final output after late streaming EOF` | bug | ? | - |
| - | [#70661](https://github.com/vllm-project/vllm/pull/70661) `[Perf][TurboQuant] Avoid temporary BF16 copies in continuation prefill` | infra,perf,quant | ? | - |
| - | [#70663](https://github.com/vllm-project/vllm/pull/70663) `[Bugfix] Report e2el goodput for pooling benchmarks` | bug,perf | ? | - |
| - | [#70665](https://github.com/vllm-project/vllm/issues/70665) `[Bug]: With data parallelism, the Rust frontend reports a different num_gpu_blocks in vllm:cache_config_info t` |  | ? | - |
| - | [#70666](https://github.com/vllm-project/vllm/pull/70666) `[Rust Frontend] Report num_gpu_blocks summed over engines in vllm:cache_config_info` |  | ? | - |
| - | [#70667](https://github.com/vllm-project/vllm/pull/70667) `[torch.compile] Trace repeated decoder layers once` |  | ? | - |
| - | [#70668](https://github.com/vllm-project/vllm/pull/70668) `[Perf] Fuse gate_up GEMM + SiLU-and-mul with QuACK's gated GEMM (SM100/SM103)` | infra,nvidia,perf | ? | - |
| - | [#70669](https://github.com/vllm-project/vllm/pull/70669) `[Frontend] Replace VLLM_KEEP_ALIVE_ON_ENGINE_DEATH with --keep-alive-on-engine-death` |  | ? | - |
| - | [#70670](https://github.com/vllm-project/vllm/pull/70670) `[Bugfix][Frontend] Offload non-streaming chat parsing with cancellation-safe admission` | bug | ? | - |
| - | [#70671](https://github.com/vllm-project/vllm/issues/70671) `[Bug]: draft_lm_head_quantization="fp8" fails at startup with --linear-backend b12x: "requires static per-tens` | bug,quant | ? | - |
| - | [#70672](https://github.com/vllm-project/vllm/pull/70672) `[KV Connector][NIXL] Opt-in pinned host buffer with stream-ordered block copies` | infra | ? | - |
| - | [#70673](https://github.com/vllm-project/vllm/pull/70673) `[Bugfix][Kernel] shuffle_rows: honour the input row stride and alignment` | bug,infra,perf | ? | - |
| - | [#70675](https://github.com/vllm-project/vllm/issues/70675) `[Bug]: NIXL compatibility hash omits the model revision, so P/D silently transfers KV between different checkp` | bug,risk | ? | - |
| - | [#70676](https://github.com/vllm-project/vllm/pull/70676) `[Bugfix][KV Connector] Include model revision in NIXL compatibility hash` | bug | ? | - |
| - | [#70677](https://github.com/vllm-project/vllm/pull/70677) `[Feat] [AMD] dflash2: UltraQuant DFlash2 draft backends and verify decode` | perf,quant,rocm | ? | - |
| - | [#70678](https://github.com/vllm-project/vllm/pull/70678) `[Perf][Inkling2] Fuse greedy DSpark Markov argmax and avoid full-vocab TP all-gather` | perf | ? | - |
| - | [#70679](https://github.com/vllm-project/vllm/pull/70679) `[Bugfix][Frontend] Honor tool_choice and parallel_tool_calls in /tokenize` | bug | ? | - |
| - | [#70680](https://github.com/vllm-project/vllm/pull/70680) `[Bugfix][Benchmark] Use the fastest measured baseline for fused collective speedups` | bug,perf | ? | - |
| P1 | [#70681](https://github.com/vllm-project/vllm/pull/70681) `[Perf][MLA] Zero-copy 128x128 FP8 W_UK/W_UV BMM with 64-row half-block support & fused o_proj UE8M0 epilogue` | perf,quant | main | - |
| - | [#70682](https://github.com/vllm-project/vllm/pull/70682) `[Bugfix][Spec Decode] Propagate resolved KV cache layout to detached draft CacheConfigs and default SM100 DFla` | bug,nvidia,perf | ? | - |
| - | [#70683](https://github.com/vllm-project/vllm/pull/70683) `[Perf][SM100/SM103] CuTeDSL + PDL fused Add+RMSNorm+NVFP4 quant` | nvidia,perf,quant | ? | - |
| - | [#70684](https://github.com/vllm-project/vllm/pull/70684) `[Perf][SM100/SM103] Horizontal [q_b; wq_b] DeepGEMM merge and CuteSkinnyFp8 UE8M0 for DeepSeek-V3.2 / GLM-5` | nvidia,perf,quant | ? | - |
| - | [#70685](https://github.com/vllm-project/vllm/pull/70685) `[Bugfix][MoE] Auto-select unquantized/FP8 MoE backend when global --moe-backend is flashinfer_cutedsl` | bug,nvidia,quant | ? | - |
| - | [#70686](https://github.com/vllm-project/vllm/pull/70686) `[Perf][Core] Pre-initialize explicitly configured XGrammar backends` | perf | ? | - |
| - | [#70687](https://github.com/vllm-project/vllm/pull/70687) `[Plugins][V1] Add VLLM_ENABLE_LIVE_RUNTIME opt-in worker RPC registry` | infra | ? | - |
| - | [#70688](https://github.com/vllm-project/vllm/pull/70688) `[Compilation][V1] Add selective CUDA graph recapture` | infra,nvidia | ? | - |
| - | [#70689](https://github.com/vllm-project/vllm/pull/70689) `[Plugins][V1] Add built-in live reload worker plugin` | infra | ? | - |
| - | [#70690](https://github.com/vllm-project/vllm/issues/70690) `[Feature][RL] Verify rollout weight checksums when Ray weight sync finishes` |  | ? | - |
| - | [#70691](https://github.com/vllm-project/vllm/pull/70691) `[Perf][DP] Deadlock-free DP-sharded target & DFlash/DFlash2 lm_head with AllToAll and packed-int64 Top-K` | perf,risk | ? | - |
| P1 | [#70692](https://github.com/vllm-project/vllm/pull/70692) `[Bugfix][Kernel] Support strided views in reshape_and_cache(_flash) and convert_fp8` | bug,perf | main | - |
| - | [#70694](https://github.com/vllm-project/vllm/pull/70694) `[Perf][MoE][SM100] Upcast narrow topk_weights to float32 for FlashInfer NVLink one-sided Lamport/sentinel tran` | nvidia,perf | ? | - |
| - | [#70697](https://github.com/vllm-project/vllm/pull/70697) `[Perf][Spec Decode] Fused Triton ops for DFlash/DFlash2 Qwen3 drafters` | perf,rocm | ? | - |
| - | [#70698](https://github.com/vllm-project/vllm/pull/70698) `[KVConnector] Allow expandable_segments with SimpleCPUOffloadConnector` |  | ? | - |
| - | [#70700](https://github.com/vllm-project/vllm/issues/70700) `[Feature]: Opt-in cumulative thinking budget across reasoning blocks` |  | ? | - |
| - | [#70701](https://github.com/vllm-project/vllm/issues/70701) `[Bug]: [Kernel] ExllamaLinearKernel / gptq_gemm: uninitialized shared memory and OOB access on in_features % 3` | perf,quant | ? | - |
| - | [#70702](https://github.com/vllm-project/vllm/pull/70702) `[RL] Verify Ray weight sync against a checksum baseline` |  | ? | - |
| - | [#70703](https://github.com/vllm-project/vllm/pull/70703) `[Perf][GDN] Keep FlashInfer's CP prefill route when it would be picked` | nvidia,perf | ? | - |
| - | [#70704](https://github.com/vllm-project/vllm/pull/70704) `[Bugfix][Core] Fail stop on incomplete sleep lifecycle operations` | bug,infra,nvidia | ? | - |
| - | [#70705](https://github.com/vllm-project/vllm/pull/70705) `[Perf][Kernel] Vectorize 16-bit rotary_embedding and rotary_embedding_out with 2D head tiling` | infra,perf | ? | - |
| P1 | [#70706](https://github.com/vllm-project/vllm/pull/70706) `[Perf][Kernel] Single-pass register-resident fast path for fused RMSNorm + FP8/INT8 quant` | infra,perf,quant | main | - |
| P1 | [#70707](https://github.com/vllm-project/vllm/pull/70707) `[Perf][Kernel] Multi-row sub-warp fast path for small-hidden RMSNorm (QK-Norm)` | perf | main | - |
| - | [#70708](https://github.com/vllm-project/vllm/pull/70708) `[Perf] Fuse NVFP4 gate_up GEMM + SwiGLU + NVFP4 quant with QuACK (SM100/SM103)` | infra,nvidia,perf,quant | ? | - |
| - | [#70709](https://github.com/vllm-project/vllm/pull/70709) `[Spec Decode] Add speculative_config.linear_backend for the drafter` | quant | ? | - |
| - | [#70711](https://github.com/vllm-project/vllm/pull/70711) `[Perf] Run block-FP8 MLPs on QuACK's MXFP8 kernels (SM100/SM103)` | infra,nvidia,perf,quant | ? | - |
| - | [#70712](https://github.com/vllm-project/vllm/pull/70712) `[Kernel] QuACK W4A16 linear kernel for AWQ on Hopper (SM90)` | infra,nvidia,perf,quant | ? | - |
| - | [#70713](https://github.com/vllm-project/vllm/pull/70713) `[Perf] QuACK gate_up GEMM + SiLU-and-mul fusion on SM90 (H100)` | infra,nvidia,perf | ? | - |
| - | [#70714](https://github.com/vllm-project/vllm/pull/70714) `[Perf][CPU] Save Gated DeltaNet checkpoints during BF16 prefill` | perf | ? | - |
| - | [#70715](https://github.com/vllm-project/vllm/pull/70715) `[Bugfix][KV Connector] ExampleConnector: never report a negative matched-token count` | bug | ? | - |
| - | [#70716](https://github.com/vllm-project/vllm/pull/70716) `[Perf][Qwen3.5][CUDA] Add eager sequence parallelism for dense BF16` | infra,nvidia,perf | ? | - |
| P1 | [#70717](https://github.com/vllm-project/vllm/issues/70717) `[Bug]: VLLM_BATCH_INVARIANT=1 is not batch invariant for gpt-oss-120b on H100 with FLASH_ATTN (FA3); TRITON_AT` | nvidia | ? | - |
| - | [#70718](https://github.com/vllm-project/vllm/issues/70718) `[Bug][SM120] Xid 31 (FAULT_PDE ACCESS_TYPE_VIRT_READ) during long prefill on DeepSeek-V4.1-Flash sparse MLA — ` | nvidia,risk | ? | - |
| - | [#70719](https://github.com/vllm-project/vllm/pull/70719) `[RL][Perf] Speed up compute_tensor_digests with threaded pinned chunked copies` | infra,perf | ? | - |
| - | [#70720](https://github.com/vllm-project/vllm/pull/70720) `[XPU][Bugfix] Honor VLLM_TARGET_DEVICE=xpu and select Intel Triton driver on dual-GPU hosts` | bug,nvidia,rocm | ? | - |
| - | [#70721](https://github.com/vllm-project/vllm/pull/70721) `[XPU][Model] Add Inkling 2 XPU support (NVFP4/MXFP8 MoE, DSpark, Vision, Xe2 attention)` | nvidia,quant | ? | - |
| - | [#70723](https://github.com/vllm-project/vllm/pull/70723) `[Kimi K3][Bugfix] Register the MegaMoE layers with EPLB` | bug | ? | - |
| - | [#70725](https://github.com/vllm-project/vllm/pull/70725) `[Core] Add LLM.reload_weights that resets caches of the old weights` |  | ? | - |
| P1 | [#70726](https://github.com/vllm-project/vllm/issues/70726) `[Bug]: Kimi Linear APC on/off produced different greedy tokens with zero cache hits on v0.32.0 — scheduler spl` | perf | ? | - |
| - | [#70727](https://github.com/vllm-project/vllm/pull/70727) `[Test][Draft] Candidate consistency test: KDA align-vs-none numerics (Kimi Linear)` | infra | ? | - |
| - | [#70728](https://github.com/vllm-project/vllm/pull/70728) `[Bugfix][EPLB] Stabilize Humming expert scale layouts across ranks` | bug,infra,quant | ? | - |
| - | [#70729](https://github.com/vllm-project/vllm/pull/70729) `[Bugfix][CPU] Fix weight reload for unquantized MoE and AMX MLA` | bug,infra,quant | ? | - |
| - | [#70730](https://github.com/vllm-project/vllm/issues/70730) `[Bug]: Qwen3.8-Flash-Next-FP4-Local: EngineCore segfaults in cudaGraphLaunch with MTP and 2 requests in flight` | bug,nvidia,quant,risk | ? | - |
| - | [#70732](https://github.com/vllm-project/vllm/pull/70732) `[Bugfix][Parser] Keep the newline between consecutive Harmony messages when streaming` | bug | ? | - |
| - | [#70739](https://github.com/vllm-project/vllm/pull/70739) `[Bugfix][Benchmark] Count generated tokens in Hugging Face throughput runs` | bug,perf | ? | - |
| - | [#70740](https://github.com/vllm-project/vllm/issues/70740) `[Bug]: Pipeline parallelism changes greedy tokens under torch.compile (gpt-oss-20b, Qwen3-30B-A3B); bitwise eq` | bug | ? | - |
| - | [#70741](https://github.com/vllm-project/vllm/pull/70741) `[Perf][KV Offload] Cap CPU->GPU load copies submitted but not finished yet` | perf | ? | - |
| - | [#70742](https://github.com/vllm-project/vllm/issues/70742) `[Bug]: Hybrid Mamba/GDN models crash EngineCore with "Cannot get N free blocks from the pool" when a KV connec` | bug | ? | - |
| - | [#70743](https://github.com/vllm-project/vllm/pull/70743) `[Bugfix][Core] Count the external-hit state block in Mamba's allocation predictor` | bug,perf | ? | - |
| - | [#70745](https://github.com/vllm-project/vllm/pull/70745) `[Frontend][KV Transfer] Add POST /v1/kv_transfer/reject endpoint` |  | ? | - |
| - | [#70746](https://github.com/vllm-project/vllm/pull/70746) `[Feature][Rust Frontend] Support string Completions rendering over gRPC` |  | ? | - |
| - | [#70747](https://github.com/vllm-project/vllm/pull/70747) `[Feature][Distributed] Add DP-subgroup vocabulary sharding` | infra | ? | - |
| - | [#70749](https://github.com/vllm-project/vllm/pull/70749) `[Core] Add --engine-core-cpus to give the EngineCore busy loop its own CPU core` |  | ? | - |
| - | [#70751](https://github.com/vllm-project/vllm/pull/70751) `[Perf][MRV2] Reduce CPU overhead of sparse sampling mask decoding` | perf | ? | - |
| - | [#70753](https://github.com/vllm-project/vllm/pull/70753) `[Perf][CPU] Only extract required history suffix in CPUBadWords` | perf | ? | - |
| P0 | [#70754](https://github.com/vllm-project/vllm/pull/70754) `[ROCm][Perf] Use 64 split-KV segments for small decode batches on gfx950 (CDNA4)` | perf,rocm | main | - |
| - | [#70755](https://github.com/vllm-project/vllm/issues/70755) `[Bug]: EngineCore dies with RuntimeError("unexpected error") in step_with_batch_queue under PP=4 + DP=2 (DeepS` |  | ? | - |
| - | [#70757](https://github.com/vllm-project/vllm/issues/70757) `[Bug]: ~24 CUDA ops crash the process with SIGFPE on zero-size last dim (numel()/size(-1) division before any ` | bug,nvidia,quant | ? | - |
| - | [#70758](https://github.com/vllm-project/vllm/issues/70758) `[Bug]: vllm.kernels.triton.fused_pre_fc_norms silently computes wrong results on non-contiguous inputs` | bug,perf,risk,rocm | ? | - |
| - | [#70760](https://github.com/vllm-project/vllm/pull/70760) `[KV Offload] Replace create_store_job with claim_hits for serving tiers` |  | ? | - |
| - | [#70761](https://github.com/vllm-project/vllm/issues/70761) `[Bug]: KV-cache write ops perform no upper-bound check on slot_mapping / block_table / block_mapping — silent ` | bug,perf,risk | ? | - |
| - | [#70762](https://github.com/vllm-project/vllm/issues/70762) `[Bug]: flash_attn_varlen_func does not check block_table width against seqused_k — kernel reads past the metad` | bug,nvidia,perf,risk | ? | - |
| - | [#70763](https://github.com/vllm-project/vllm/pull/70763) `[Bugfix][Core] Drain the in-process engine before any cache-clearing pause` | bug,perf | ? | - |
| - | [#70766](https://github.com/vllm-project/vllm/issues/70766) `[RFC]: A fast Hopper path for 4-bit KV caches (UltraQuant falls back to Triton on NVIDIA): NVFP4 decode kernel` | nvidia,perf,quant,rocm | ? | - |
| P1 | [#70767](https://github.com/vllm-project/vllm/issues/70767) `[Bug]: Deepseek-v4.1-flash model experiences single-step distribution collapse under specific request conditio` | bug | ? | - |
| - | [#70768](https://github.com/vllm-project/vllm/pull/70768) `[Performance][Multimodal] Fuse Triton kernel for `InterpolatedPosEmbedCache` and cleanup ` | perf,rocm | ? | - |
| - | [#70769](https://github.com/vllm-project/vllm/pull/70769) `[XPU] Add Mooncake EP V1 support with elastic scaling` | nvidia | ? | - |
| - | [#70770](https://github.com/vllm-project/vllm/pull/70770) `[Bugfix][Scheduler] Keep async KV load claims until the transport writer is terminal` | bug,infra | ? | - |
| - | [#70771](https://github.com/vllm-project/vllm/pull/70771) `[Spec Decode] Support mapped draft-vocabulary sampling for DSpark` |  | ? | - |
| - | [#70772](https://github.com/vllm-project/vllm/pull/70772) `[Bugfix][MoE] Skip BF16 TRT-LLM MoE when hidden_dim is not 64-aligned` | bug,nvidia | ? | - |
| - | [#70773](https://github.com/vllm-project/vllm/pull/70773) `[Refactor][Weight Transfer] Support native dependencies in shared packed IPC` |  | ? | - |
| - | [#70774](https://github.com/vllm-project/vllm/issues/70774) `[Bug]: Inkling 2 rejects PEFT LoRA adapters trained with Transformers (renamed attention modules)` | bug | ? | - |
| P0 | [#70777](https://github.com/vllm-project/vllm/pull/70777) `[Bugfix][Quantization] Fix Exllama/GPTQ tail-K bounds, barrier order, and edge cases` | bug,quant | main | - |
| - | [#70778](https://github.com/vllm-project/vllm/pull/70778) `[Bugfix][LoRA] Inkling 2: load PEFT adapters trained on Transformers' model` | bug | ? | - |
| - | [#70779](https://github.com/vllm-project/vllm/pull/70779) `[Rust Frontend] Add metadata-only multimodal render payload` |  | ? | - |
| - | [#70780](https://github.com/vllm-project/vllm/issues/70780) `[RFC] [SpecDecode]: Support Draft Temperature Calibration for Lossless Speculative Sampling` |  | ? | - |
| - | [#70781](https://github.com/vllm-project/vllm/pull/70781) `[Core] Keep the SWA decode-resume tail under sparse prefix-cache retention` | perf | ? | - |
| - | [#70782](https://github.com/vllm-project/vllm/pull/70782) `[Bugfix][Pooling] Fix scoring token limits with slow tokenizers` | bug | ? | - |
| - | [#70783](https://github.com/vllm-project/vllm/pull/70783) `[Bugfix][KV Connector][NIXL] Never cut a P/D prompt inside a multimodal item` | bug | ? | - |
| - | [#70785](https://github.com/vllm-project/vllm/pull/70785) `[Bugfix][Core] Refresh PP prefill estimates after prefix-cache invalidation` | bug,perf | ? | - |
| - | [#70787](https://github.com/vllm-project/vllm/pull/70787) `[Bugfix][Gemma4] Fix EngineCore crash from oversized max_soft_tokens with tower/connector LoRA` | bug | ? | - |
| - | [#70789](https://github.com/vllm-project/vllm/pull/70789) `[Bugfix][KV Cache] Keep torch's allocator within gpu_memory_utilization` | bug,perf | ? | - |
| - | [#70790](https://github.com/vllm-project/vllm/pull/70790) `[Frontend] Refactor CrossEncoderIOProcessor.` |  | ? | - |
| - | [#70793](https://github.com/vllm-project/vllm/issues/70793) `[RFC]: Complete out-of-tree MoE backend and CustomOp/PluggableLayer registration (follow-up to #68968)` | quant | ? | - |
| - | [#70794](https://github.com/vllm-project/vllm/pull/70794) `[ROCm][Recipe] GLM-5.2: MI355X SGLang-parity defaults and AgentX preset` | infra,rocm | ? | - |
| - | [#70795](https://github.com/vllm-project/vllm/pull/70795) `[MoE][OOT] Extend Platform.get_moe_backends() to unquantized and int8 oracles` | quant | ? | - |
| - | [#70799](https://github.com/vllm-project/vllm/pull/70799) `[Bugfix][Quantization] Respect explicit quantization methods on Inkling2 checkpoints` | bug,quant | ? | - |
| - | [#70802](https://github.com/vllm-project/vllm/issues/70802) `[Feature]: Let Platform plugins declare non-gated MoE support (is_act_and_mul=False)` | quant | ? | - |
| - | [#70803](https://github.com/vllm-project/vllm/issues/70803) `[Bug]: v0.34.0 regression: Qwen3.5 + `--kv-cache-dtype fp8` hangs at startup in breakable CUDA graph capture (` | bug,nvidia,perf,quant | ? | - |
| - | [#70804](https://github.com/vllm-project/vllm/pull/70804) `[Feature] Activation monitors (1/5): probe format and loader` |  | ? | - |
| - | [#70805](https://github.com/vllm-project/vllm/pull/70805) `[Feature] Activation monitors (2/5): engine wiring, offline API and docs` | infra | ? | - |
| - | [#70806](https://github.com/vllm-project/vllm/pull/70806) `[Feature][Frontend] Activation monitors (3/5): OpenAI serving (Python frontend)` | infra | ? | - |
| - | [#70807](https://github.com/vllm-project/vllm/pull/70807) `[Feature][Rust Frontend] Activation monitors (4/5): Rust frontend` | infra | ? | - |
| - | [#70808](https://github.com/vllm-project/vllm/pull/70808) `[Feature] Activation monitors (5/5): fixed-width DFlash` | infra,perf | ? | - |
| - | [#70809](https://github.com/vllm-project/vllm/pull/70809) `[Feature] Iris sidecar (1/4): minGRU feature probes and shared recurrence` | infra,perf | ? | - |
| - | [#70810](https://github.com/vllm-project/vllm/pull/70810) `[Feature] Iris sidecar (2/4): export minGRU features to a sidecar scorer` | infra,perf | ? | - |
| - | [#70811](https://github.com/vllm-project/vllm/pull/70811) `[Feature] Iris sidecar (3/4): sidecar scorer with score delivery API` | infra,perf | ? | - |
| - | [#70812](https://github.com/vllm-project/vllm/pull/70812) `[Feature] Iris sidecar (4/4): reference gate, docs and GPU validation` | infra,perf | ? | - |
| - | [#70813](https://github.com/vllm-project/vllm/pull/70813) `[Feature][RL][LoRA] Transactional LoRA-only weight updates over IPC` | infra | ? | - |
| - | [#70815](https://github.com/vllm-project/vllm/pull/70815) `[TPU] Add TPU runtime and device information to environment collection` |  | ? | - |
| - | [#70817](https://github.com/vllm-project/vllm/issues/70817) `[Bug]: Kimi-K3 Python renderer binds tool-result images to the wrong tool call when results arrive out of orde` |  | ? | - |
| - | [#70818](https://github.com/vllm-project/vllm/pull/70818) `[Bugfix][Kernel] Handle empty CUDA inputs in RMSNorm and quantization` | bug,nvidia,perf,quant | ? | - |
| P1 | [#70819](https://github.com/vllm-project/vllm/pull/70819) `[Bugfix] Guard KV cache slot, page and block indices against out-of-bounds access` | bug,perf | main | - |
| - | [#70821](https://github.com/vllm-project/vllm/pull/70821) `[Feature][FT] Add concise fault_info message and optional traceback to /v1/fault_tolerance/status` |  | ? | - |
| - | [#70823](https://github.com/vllm-project/vllm/pull/70823) `[Perf][Quantization] Prefer Humming over Marlin for NVFP4 W4A16 on SM121` | nvidia,perf,quant | ? | - |
| - | [#70824](https://github.com/vllm-project/vllm/pull/70824) `[Rust Frontend] Forward selected request headers to remote generation` |  | ? | - |
| - | [#70826](https://github.com/vllm-project/vllm/pull/70826) `[XPU][Model] dots3 NOTE: add xpu/ package; route flash-attn through fa_utils on XPU` | infra,nvidia | ? | - |
| - | [#70827](https://github.com/vllm-project/vllm/pull/70827) `[Misc] Add @Ronald1995 and @hao-aaron to RL CODEOWNERS and Active Reviewers` | infra | ? | - |
| - | [#70829](https://github.com/vllm-project/vllm/pull/70829) `[Core][Spec Decode] Allow prefill nodes to skip Mamba speculative blocks` | nvidia | ? | - |
| - | [#70830](https://github.com/vllm-project/vllm/pull/70830) `[Feat][LoRA] Version adapter weights in prefix-cache keys with lora_cache_key` | infra,perf | ? | - |
| - | [#70831](https://github.com/vllm-project/vllm/pull/70831) `[Bugfix][Spec Decode] Fix Inkling 2 DSpark all-reduce on TP groups without multicast` | bug | ? | - |
| - | [#70832](https://github.com/vllm-project/vllm/pull/70832) `[Core] Cut sample logprobs rows to each request's width in EngineCore` |  | ? | - |
| - | [#70833](https://github.com/vllm-project/vllm/pull/70833) `[Bugfix][Scheduler] Drain preempted requests in pause(mode="wait")` | bug | ? | - |
| - | [#70834](https://github.com/vllm-project/vllm/pull/70834) `[Bugfix][KV Cache] Keep kernel warmup's requests in the null block` | bug,perf | ? | - |
| - | [#70835](https://github.com/vllm-project/vllm/pull/70835) `[KV Offload] Store finish-time checkpoints with eager SimpleCPUOffload` | perf | ? | - |
| - | [#70840](https://github.com/vllm-project/vllm/issues/70840) `[Feature]: Per-request image limits to match hosted APIs (decode budget vs --limit-mm-per-prompt, many-image d` |  | ? | - |
| P1 | [#70841](https://github.com/vllm-project/vllm/issues/70841) `[Bug]: `--enable-ep-weight-filter` skips DSpark draft experts on EP ranks > 0 (filter sized from the target's ` |  | ? | - |
| - | [#70842](https://github.com/vllm-project/vllm/pull/70842) `[Spec Decode] Add coupled Gumbel-max verification (rejection_sample_method='gumbel')` |  | ? | - |
| - | [#70843](https://github.com/vllm-project/vllm/pull/70843) `[Model][SpecDecode] Support GLM-5.3-Flash DFly2 drafter (DFlyGlm53DraftModel)` | rocm | ? | - |
| - | [#70844](https://github.com/vllm-project/vllm/issues/70844) `[Bug]: API server keeps accepting requests after SIGTERM and answers them with 500 until engine teardown compl` | bug | ? | - |
| - | [#70845](https://github.com/vllm-project/vllm/pull/70845) `[CI] Read the Run:ai streamer test checkpoints from the HF cache` | infra,perf | ? | - |
| - | [#70846](https://github.com/vllm-project/vllm/issues/70846) `[Doc]: wrong pre-built wheel link for ARM-based platform for v0.30.0 and later` |  | ? | - |
| - | [#70847](https://github.com/vllm-project/vllm/pull/70847) `[Bugfix][Frontend] Preserve DP rank in generative scoring and decisions` | bug | ? | - |
| - | [#70848](https://github.com/vllm-project/vllm/pull/70848) `[ROCm][Model] Inkling 2 mini on RDNA` | infra,perf,rocm | ? | - |
| - | [#70849](https://github.com/vllm-project/vllm/pull/70849) `[Recipe] GLM-5.3-Flash: add 4x RTX PRO 6000 (SM120) NVFP4 preset` | infra,nvidia,quant | ? | - |
| - | [#70850](https://github.com/vllm-project/vllm/pull/70850) `[Multimodal] Scope multimodal cache keys to cache_salt` | perf | ? | - |
| - | [#70851](https://github.com/vllm-project/vllm/pull/70851) `[Frontend][Multimodal] Add per-image side limits to --limit-mm-per-prompt` |  | ? | - |
| - | [#70852](https://github.com/vllm-project/vllm/pull/70852) `[KV Offload] Budget unmatched finish-time CPU cache copies` | perf | ? | - |
| - | [#70853](https://github.com/vllm-project/vllm/pull/70853) `[gRPC] Add explicit text/tokens output modes to Inference` |  | ? | - |
| - | [#70854](https://github.com/vllm-project/vllm/pull/70854) `[Bugfix] Guard nvfp4 and fused MLA KV-cache kernels against out-of-bounds slots` | bug,perf,quant | ? | - |
| - | [#70855](https://github.com/vllm-project/vllm/pull/70855) `[Frontend] Replace VLLM_DISABLE_LOG_LOGO with --disable-log-logo` |  | ? | - |
| - | [#70856](https://github.com/vllm-project/vllm/pull/70856) `[RL][Weight Transfer] Encode CUDA IPC handles as typed metadata (ORLHF-2)` | nvidia | ? | - |
| - | [#70857](https://github.com/vllm-project/vllm/pull/70857) `[Bugfix][KV Offload] Fall back to HBM after settled transfer failures` | bug | ? | - |
| - | [#70860](https://github.com/vllm-project/vllm/pull/70860) `[Bugfix][Attention] Validate paged KV block_table width against max_seqlen_k` | bug | ? | - |
| - | [#70861](https://github.com/vllm-project/vllm/issues/70861) `[Performance]: TP decode all-reduce on PCIe GPUs without peer access: NCCL picks Tree/Simple (108 us per 8 KB)` | nvidia,perf | ? | - |
| - | [#70862](https://github.com/vllm-project/vllm/issues/70862) `[Bug]: Whisper returns English with HTTP 200 when a German translation is requested` |  | ? | - |
| - | [#70863](https://github.com/vllm-project/vllm/pull/70863) `[Bugfix][Frontend] Reject unsupported Whisper translation targets` | bug | ? | - |
| - | [#70864](https://github.com/vllm-project/vllm/pull/70864) `[Bugfix][Frontend] Preserve the Responses status on engine abort` | bug | ? | - |
| - | [#70865](https://github.com/vllm-project/vllm/issues/70865) `[Bug]: MLA prefill OOM kills the engine on 100k prompts with TP < 8 (Mistral Small 4, 16 x L4)` |  | ? | - |
| - | [#70870](https://github.com/vllm-project/vllm/issues/70870) `[Bug][torch.compile] Freshly AOT-compiled function keeps the per-call guard check when evaluate_guards is off` |  | ? | - |
| - | [#70871](https://github.com/vllm-project/vllm/pull/70871) `[Docs][Distributed] Document NCCL all-reduce tuning on PCIe GPUs` | nvidia,perf | ? | - |
| - | [#70872](https://github.com/vllm-project/vllm/pull/70872) `[Feature][Distributed] Opt-in host-staged all-reduce for TP groups without GPU peer access` | infra,nvidia | ? | - |
| - | [#70873](https://github.com/vllm-project/vllm/pull/70873) `[Bugfix][Kernel] Honor the inner stride in fused_pre_fc_norms` | bug,perf | ? | - |
| - | [#70874](https://github.com/vllm-project/vllm/pull/70874) `[Bugfix][Kernel] Ensure contiguous inputs in fused_pre_fc_norms` | bug,perf | ? | - |
| - | [#70875](https://github.com/vllm-project/vllm/pull/70875) `[Bug] Disable guard check on freshly AOT-compiled function when evaluate_guards is off` | bug,infra,nvidia,perf,quant,rocm | ? | - |
| - | [#70876](https://github.com/vllm-project/vllm/pull/70876) `[Bugfix][Structured Output] Route non-pointer $ref schemas away from xgrammar` | bug | ? | - |
| - | [#70877](https://github.com/vllm-project/vllm/issues/70877) `[Bug]: Compact separators from `disable_any_whitespace` (since #58067) cause degenerate structured output / em` |  | ? | - |
| - | [#70878](https://github.com/vllm-project/vllm/pull/70878) `[Bugfix][Multimodal] MiniCPM-V 4.6: honor slice_mode, scale_resolution and use_image_id` | bug | ? | - |
| - | [#70879](https://github.com/vllm-project/vllm/pull/70879) `[Recipe] Add RTX PRO 6000 to Gemma 4 31B` | infra | ? | - |
| - | [#70880](https://github.com/vllm-project/vllm/pull/70880) `[Structured Output] Fix empty-array regression from #58067: make disable_any_whitespace separators configurabl` | bug | ? | - |
| - | [#70881](https://github.com/vllm-project/vllm/issues/70881) `[Bug]: DeepSeek-V4.1-Flash + DSpark adaptive verification: CUDA illegal memory access in `profile_adaptive_ver` | bug,nvidia,risk | ? | - |
| P0 | [#70882](https://github.com/vllm-project/vllm/pull/70882) `[ROCm] Support `nvfp4_per_token` quantization on MI350, used by default for `MiniMaxAI/MiniMaxM3.1-Flash`` | infra,perf,quant,rocm | main | - |
| - | [#70883](https://github.com/vllm-project/vllm/pull/70883) `[Perf] QuACK SwiGLU fusion: also fuse on the Transformers modeling backend (Llama, Qwen2, ...)` | infra,perf | ? | - |
| - | [#70886](https://github.com/vllm-project/vllm/pull/70886) `[Perf][V2] Poll AsyncOutput's copy event on Jetson Thor` | perf | ? | - |
| - | [#70887](https://github.com/vllm-project/vllm/pull/70887) `[RL][Model Loader] Load plan: fall back when a loader re-views its destination dtype` |  | ? | - |
| - | [#70890](https://github.com/vllm-project/vllm/pull/70890) `[Core] Reuse MRV2 CUDA graph memory estimates on fixed-KV starts` | nvidia | ? | - |
| - | [#70891](https://github.com/vllm-project/vllm/pull/70891) `[XPU][Model][Quantization][Spec Decode] Run Mistral Large 4 on Intel XPU` | infra,nvidia,quant | ? | - |
| - | [#70892](https://github.com/vllm-project/vllm/issues/70892) `[RFC]: Decouple expert-load visibility from EPLB` |  | ? | - |
| - | [#70893](https://github.com/vllm-project/vllm/pull/70893) `[XPU][Model][Quantization][Spec Decode] Run Reflection Beam 1.0 on Intel XPU` | infra,nvidia,quant | ? | - |
| - | [#70894](https://github.com/vllm-project/vllm/pull/70894) `[Compile] Fix compile warning `csrc/hy_v4_ihc_kernels.cu`` | bug | ? | - |
| - | [#70895](https://github.com/vllm-project/vllm/pull/70895) `[Feature][KVConnector] Support rank-local tensor-parallel attention-hole repair` | infra,perf | ? | - |
| P0 | [#70896](https://github.com/vllm-project/vllm/pull/70896) `[Perf][ROCm][Step5] Use the AITER unified backend for sliding-window layers` | perf,rocm | main | - |
| - | [#70897](https://github.com/vllm-project/vllm/pull/70897) `[Frontend] Serve /v1/decisions on classify read strategies (D3)` |  | ? | - |
| - | [#70898](https://github.com/vllm-project/vllm/pull/70898) `[Perf][LoRA] Specialize aligned A loads in fused MoE LoRA` | perf | ? | - |
| - | [#70899](https://github.com/vllm-project/vllm/pull/70899) `[Model][Frontend] Support LFM d1-2B model` | infra | ? | - |
| - | [#70900](https://github.com/vllm-project/vllm/pull/70900) `[ROCm][Perf] Attention backend matrix for Gemma 4 (hd256 sliding + hd512 global) on gfx942: backends.md` | perf,rocm | ? | - |
| - | [#70901](https://github.com/vllm-project/vllm/pull/70901) `[Bugfix][gpt-oss] Online quantization with direct weight reload` | bug,quant | ? | - |
| - | [#70902](https://github.com/vllm-project/vllm/pull/70902) `[KV Offload] Add max_inflight_loads to serve filesystem-tier loads in order` |  | ? | - |
| - | [#70903](https://github.com/vllm-project/vllm/issues/70903) `[Bug]: [Kernel] reshape_and_cache / reshape_and_cache_flash: leaves sticky cudaErrorInvalidValue on empty slot` | perf | ? | - |
| - | [#70904](https://github.com/vllm-project/vllm/issues/70904) `[Bug]: [Kernel] fused_qk_norm_rope: sticky cudaErrorInvalidValue on empty batch and misaligned address on offs` | perf | ? | - |
| - | [#70905](https://github.com/vllm-project/vllm/issues/70905) `[Feature]: Azure Blob Storage and Azure Container Registry parity with AWS and GCP` |  | ? | - |
| - | [#70908](https://github.com/vllm-project/vllm/pull/70908) `[Perf][Mooncake] Deduplicate replicated KV layers in mixed and DCP>1 KVCacheGroups` | nvidia,perf | ? | - |
| - | [#70909](https://github.com/vllm-project/vllm/pull/70909) `[Bugfix][Model Loader] Support Azure Blob Storage and GCS in runai_streamer_sharded` | bug | ? | - |
| - | [#70910](https://github.com/vllm-project/vllm/pull/70910) `[Bugfix][Frontend] Send x-ms-blob-type header for Azure Blob Storage PUT uploads in run-batch` | bug | ? | - |
| - | [#70911](https://github.com/vllm-project/vllm/pull/70911) `[Helm] Support imagePullSecrets, serviceAccountName, and Azure Kubernetes Service / Azure Blob Storage deploym` |  | ? | - |
| - | [#70916](https://github.com/vllm-project/vllm/pull/70916) `[Perf][Mooncake] Stripe replicated KV loads across TP peers with CUDA-IPC NVLink broadcast` | nvidia,perf | ? | - |
| - | [#70917](https://github.com/vllm-project/vllm/issues/70917) `[RFC]: Per-request reproducible inference (`SamplingParams(reproducible=True)`)` | quant,rocm | ? | - |
| - | [#70918](https://github.com/vllm-project/vllm/issues/70918) `[Bug]:  Document VLLM_V1_OUTPUT_PROC_CHUNK_SIZE=1 for the async GRPO vLLM server` | bug | ? | - |
| P1 | [#70920](https://github.com/vllm-project/vllm/pull/70920) `[Bugfix][Batch Invariance] Sum logprobs over FP32 logits on every path` | bug | main | - |
| - | [#70921](https://github.com/vllm-project/vllm/pull/70921) `[Bench] vllm bench forward: write --output-json after every case` | perf | ? | - |
| - | [#70923](https://github.com/vllm-project/vllm/pull/70923) `[Model][Kernel] LiquidAI d1-2B: read questions in packs with the set attention mask` | infra,perf | ? | - |
| - | [#70926](https://github.com/vllm-project/vllm/pull/70926) `[Bugfix][Hy4] Fix out-of-bounds M-RoPE read while capturing breakable CUDA graphs` | bug,nvidia | ? | - |
| - | [#70927](https://github.com/vllm-project/vllm/issues/70927) `[Bug]: Ripple parser: marker mentions still misparsed after #69265 + #69268 (closer or opener quoted in reason` |  | ? | - |
| - | [#70928](https://github.com/vllm-project/vllm/pull/70928) `[Bugfix][Parser] Ripple: keep marker mentions literal when no call or reasoning end follows` | bug,infra | ? | - |
| P1 | [#70929](https://github.com/vllm-project/vllm/pull/70929) `[Kernel][Batch Invariance] Opt-in FlashInfer batch-invariant kernels for sampler log-probs, log-softmax and so` | infra,nvidia,perf | main | - |
| - | [#70933](https://github.com/vllm-project/vllm/pull/70933) `[Bugfix][MLA] Fix chunked-context prefill OOM under extensible KV cache` | bug,perf | ? | - |
| P0 | [#70935](https://github.com/vllm-project/vllm/pull/70935) `[ROCm] ShardQ on GLM-5.3-Flash` | infra,rocm | main | - |
| - | [#70937](https://github.com/vllm-project/vllm/pull/70937) `[Feature][KV Offload] Support partial prefix hits with lazy SimpleCPUOffload` | perf | ? | - |
| - | [#70938](https://github.com/vllm-project/vllm/pull/70938) `[Bugfix] Drain accept queue per wake-up in NoSignalServer._accept` | bug | ? | - |
| - | [#70939](https://github.com/vllm-project/vllm/pull/70939) `[Core][Mamba] Track all per-request checkpoints in tip deprioritization` | perf | ? | - |
| - | [#70940](https://github.com/vllm-project/vllm/pull/70940) `[Model] Inkling 2: opt-in FP8 KV cache for the DSpark draft on Hopper` | infra,nvidia,perf,quant | ? | - |
| - | [#70942](https://github.com/vllm-project/vllm/pull/70942) `[3/4][Rust Frontend] Skip media fetch and decode on shm mm cache hits` | perf | ? | - |
| - | [#70943](https://github.com/vllm-project/vllm/issues/70943) `[Bug]: deepseek-v4-w8a8,vllm,0.23.0,1P1D，服务接收多模态请求导致服务卡死` | bug,quant | ? | - |
| - | [#70944](https://github.com/vllm-project/vllm/pull/70944) `[Bugfix][Spec Decode] Warn when draft_tensor_parallel_size is ignored in V2` | bug,infra | ? | - |
| - | [#70945](https://github.com/vllm-project/vllm/issues/70945) `[Feature]: Let callers stop and join the background checkpoint prefetch (`_prefetch_all_checkpoints`)` |  | ? | - |
| - | [#70946](https://github.com/vllm-project/vllm/pull/70946) `[Misc] Fail early with a clear message when spawn cannot re-import __main__` |  | ? | - |
| - | [#70947](https://github.com/vllm-project/vllm/pull/70947) `[Bugfix][EC] Release idle ECMooncake ControlClient sockets` | bug,infra | ? | - |
| - | [#70948](https://github.com/vllm-project/vllm/issues/70948) `[Tracking] FlashInfer batch-invariant kernels in vLLM, with Kimi-K3.1 as the first end-to-end example` | nvidia,perf | ? | - |
| - | [#70950](https://github.com/vllm-project/vllm/issues/70950) `[Bug]: [CPU] CVT_FP8_TO_BF16_EXT decodes FP8 E4M3 ±0 as ±2^-7 × scale` | quant | ? | - |
| - | [#70951](https://github.com/vllm-project/vllm/pull/70951) `[Bugfix][STT] Feed previous chunk transcript into Whisper decoder context` | bug | ? | - |
| - | [#70952](https://github.com/vllm-project/vllm/issues/70952) `[Bug]: TurboQuant KV cache silently drops ALiBi on BLOOM (and lacks __init__ guards for alibi_slopes / logits_` | perf,quant,risk | ? | - |
| - | [#70953](https://github.com/vllm-project/vllm/issues/70953) `[Bug]: TRITON_ATTN has no opt-out for uncalibrated E4M3 query quantization on SM89 (and fp8_e5m2 still fails a` | quant | ? | - |
| - | [#70954](https://github.com/vllm-project/vllm/pull/70954) `[Feature][AuxOutput] Allow routed experts with decode context parallelism` | infra | ? | - |
| - | [#70956](https://github.com/vllm-project/vllm/pull/70956) `[Bugfix][Spec Decode] Fix Bailing linear-attention speculative decoding on Model Runner V2` | bug,infra | ? | - |
| - | [#70958](https://github.com/vllm-project/vllm/pull/70958) `[Bugfix][Core] Fix Mamba prefix-caching prefill stall with a draft model` | bug | ? | - |
| - | [#70960](https://github.com/vllm-project/vllm/pull/70960) `[Bugfix][Core] Apply backend customize_spec to hybrid MLA page sizing` | bug | ? | - |
| P0 | [#70964](https://github.com/vllm-project/vllm/pull/70964) `[Bug] Fail fast when TurboQuant/UltraQuant get ALiBi slopes or a logits soft cap` | bug,quant | main | - |
| - | [#70965](https://github.com/vllm-project/vllm/pull/70965) `[Bug] Add opt-out for FP8 query quantization in TRITON_ATTN` | bug,quant | ? | - |
| - | [#70966](https://github.com/vllm-project/vllm/pull/70966) `[Bug][CPU] Decode FP8 E4M3 zero and subnormals exactly in CVT_FP8_TO_BF16_EXT` | bug,quant | ? | - |
| - | [#70967](https://github.com/vllm-project/vllm/pull/70967) `[Bugfix][Engine] Preserve refined cache stats in merged outputs` | bug,perf | ? | - |
| - | [#70969](https://github.com/vllm-project/vllm/issues/70969) `[Bug]: Python chat derender drops requested weight_versions` |  | ? | - |
| - | [#70970](https://github.com/vllm-project/vllm/pull/70970) `[Bugfix][Frontend] Preserve weight_versions in chat derender responses` | bug | ? | - |
| - | [#70971](https://github.com/vllm-project/vllm/pull/70971) `[MoE] Let platform plugins opt in to non-gated MoE` | infra | ? | - |
| - | [#70975](https://github.com/vllm-project/vllm/pull/70975) `[Perf][ROCm] fused_moe: add tuned BF16 config for Radeon 8060S (Strix Halo)` | perf,rocm | ? | - |
| - | [#70977](https://github.com/vllm-project/vllm/pull/70977) `[Recipe] Verify gpt-oss-20b, Qwen3.6-27B and Gemma 4 31B on L40S` | infra | ? | - |
| - | [#70979](https://github.com/vllm-project/vllm/pull/70979) `[Renderer][Entrypoint] Move merging chat_params defaults into renderer.` |  | ? | - |
| - | [#70980](https://github.com/vllm-project/vllm/issues/70980) `[CI Failure]: (BMG) V1 e2e (2 GPUs) test_sharded_sampling.py / oneDNN BF16 FC nondeterminism` | infra | ? | - |
| - | [#70983](https://github.com/vllm-project/vllm/pull/70983) `[XPU][Model] Add Flint on Intel XPU` | infra,nvidia | ? | - |
| - | [#70984](https://github.com/vllm-project/vllm/pull/70984) `[Perf] Keep full cudagraphs for Gemma 4 multimodal attention with MTP` | nvidia,perf | ? | - |
| - | [#70986](https://github.com/vllm-project/vllm/pull/70986) `[MM] Support mm_device_do_normalize for PaliGemma` |  | ? | - |
| - | [#70988](https://github.com/vllm-project/vllm/pull/70988) `[Perf][Model] Inkling 2: detach ShortConv state into dedicated BF16 ring pool` | perf | ? | - |
| - | [#70989](https://github.com/vllm-project/vllm/pull/70989) `[Bugfix][MLA] Resolve FlashMLA decode metadata KV cache dtype from group spec` | bug,nvidia,perf | ? | - |
| P1 | [#70992](https://github.com/vllm-project/vllm/pull/70992) `[ROCm][Perf][DeepSeek-V4] Sequence-parallel prefill: mHC seams, row-local attention and MoE on SP steps` | infra,perf,rocm | main | - |
| - | [#70993](https://github.com/vllm-project/vllm/pull/70993) `[Perf][Attention] Prioritize FlashInfer over FA2 for SM80 causal speculative decoding` | nvidia,perf,rocm | ? | - |
| P1 | [#70994](https://github.com/vllm-project/vllm/pull/70994) `[Core][Mamba] Normalize Mamba block-slot semantics with detached prefill checkpoints` | perf | main | - |
| - | [#70995](https://github.com/vllm-project/vllm/pull/70995) `[Kernel] Enable FlashInfer GDN prefill on SM110` | nvidia,perf | ? | - |
| - | [#70997](https://github.com/vllm-project/vllm/pull/70997) `[Bugfix][Benchmark] Preserve single quotes in generated recipe sweep paths` | bug,perf | ? | - |
| P1 | [#70999](https://github.com/vllm-project/vllm/pull/70999) `[ROCm][Perf][Kimi-K3] Tune the AttnRes Triton kernel on gfx950` | perf,rocm | main | - |
| - | [#71000](https://github.com/vllm-project/vllm/issues/71000) `[Bug]: torch.ops._moe_C MoE ops crash with SIGFPE on empty inputs (hidden_size==0 / num_experts==0) — 4 ops, 3` | bug | ? | - |
| - | [#71001](https://github.com/vllm-project/vllm/issues/71001) `[Bug]: torch.ops._C.selective_scan_fwd crashes with SIGFPE when n_groups == 0` | bug | ? | - |
| P0 | [#71002](https://github.com/vllm-project/vllm/pull/71002) `[ROCm][Perf] gfx942 sparse MLA decode: BLOCK_K 16 on non-gfx950` | perf,rocm | main | - |
| - | [#71003](https://github.com/vllm-project/vllm/pull/71003) `[Feature][LoRA][MoE] Expert LoRA for Humming MoE experts` |  | ? | - |
| P1 | [#71004](https://github.com/vllm-project/vllm/pull/71004) `[ROCm][Perf][Kimi-K3] Gluon decode kernels for AttnRes on gfx950` | perf,rocm | main | - |
| - | [#71006](https://github.com/vllm-project/vllm/pull/71006) `[ROCm][Perf][DeepSeek-V4] Compressor window shard and row-local layer input on SP steps` | infra,perf,rocm | ? | - |
| - | [#71007](https://github.com/vllm-project/vllm/pull/71007) `[Rust Frontend] Add Nemotron Shortcut image and video support` |  | ? | - |
| - | [#71010](https://github.com/vllm-project/vllm/pull/71010) `[Core] Add abort_on_timeout option to WatchdogConfig` |  | ? | - |
| - | [#71012](https://github.com/vllm-project/vllm/pull/71012) `[Rust Frontend] Support beam search` | infra | ? | - |
| - | [#71013](https://github.com/vllm-project/vllm/pull/71013) `[Bugfix][Attention] Fall back to native FlashInfer decode for an fp8_e5m2 KV cache` | bug,nvidia,perf,quant | ? | - |
| - | [#71014](https://github.com/vllm-project/vllm/pull/71014) `[Security] Enforce allowed origins for WebSocket handshakes` |  | ? | - |
| - | [#71015](https://github.com/vllm-project/vllm/issues/71015) `[Bug]: HYV3 tool parser crashes when tool properties are not a dict` | bug | ? | - |
| - | [#71016](https://github.com/vllm-project/vllm/pull/71016) `[ROCm][Perf] Fuse MiMo-V2 partial RoPE, value scale and fp8 KV-cache update` | infra,perf,quant,rocm | ? | - |
| - | [#71017](https://github.com/vllm-project/vllm/pull/71017) `[Bugfix][Pooling] Truncate only text in multimodal cross-encoder scoring` | bug,risk | ? | - |
| - | [#71020](https://github.com/vllm-project/vllm/pull/71020) `[Bugfix][Tool Parser] Keep HYV3 parser alive on non-dict tool properties` | bug | ? | - |
| - | [#71021](https://github.com/vllm-project/vllm/issues/71021) `[Bug]: moe_align_block_size with block_size == 0 hangs the GPU indefinitely (device-side division by zero)` | bug | ? | - |
| - | [#71024](https://github.com/vllm-project/vllm/pull/71024) `[Spec Decode][PP] Let models declare the dtype of their aux hidden states` |  | ? | - |
| - | [#71025](https://github.com/vllm-project/vllm/pull/71025) `[Perf][Model] FireRedASR2: encoder CUDA graphs` | nvidia,perf | ? | - |
| - | [#71027](https://github.com/vllm-project/vllm/pull/71027) `[Bugfix][Kernel] Guard _moe_C ops against zero dims and shape mismatches` | bug,perf | ? | - |
| - | [#71028](https://github.com/vllm-project/vllm/pull/71028) `[Rust Frontend] Optimize Shortcut native video decoding and exact resizing` | infra,perf | ? | - |
| - | [#71030](https://github.com/vllm-project/vllm/issues/71030) `[Bug]: FP16 Qwen3.5 / Qwen3.6 (GDN) models fail on CPU with `AssertionError` in `gather_initial_states` since ` | bug | ? | - |
| - | [#71031](https://github.com/vllm-project/vllm/issues/71031) `[Bug]: Hermes streaming tool parser fails to decode JSON-escaped function names` |  | ? | - |
| - | [#71033](https://github.com/vllm-project/vllm/pull/71033) `[Core] Add an optional deadline for requests waiting to be scheduled` |  | ? | - |
| - | [#71034](https://github.com/vllm-project/vllm/issues/71034) `[Doc]: clarify security assumptions for client-provided sampling seeds` |  | ? | - |
| - | [#71035](https://github.com/vllm-project/vllm/pull/71035) `[Model] Run Jina Embeddings v3, GTE and NomicBERT on the Transformers modeling backend` |  | ? | - |
| - | [#71036](https://github.com/vllm-project/vllm/pull/71036) `[Model] Encoder CUDA graphs for tiled image models in the Transformers backend` | nvidia | ? | - |
| - | [#71037](https://github.com/vllm-project/vllm/pull/71037) `[Perf][Kernel] Reduce block barriers in the SiLU block quant fallback` | perf,quant | ? | - |
| - | [#71038](https://github.com/vllm-project/vllm/pull/71038) `[Kimi K3][Bugfix] Register the MTP drafter with EPLB` | bug | ? | - |
| - | [#71040](https://github.com/vllm-project/vllm/pull/71040) `[Perf] Enable Prefill Context Parallelism (PCP) for HY4 Flash` | infra,nvidia,perf | ? | - |
| - | [#71041](https://github.com/vllm-project/vllm/pull/71041) `[Bugfix] Preserve Decode KV compute metrics in P/D serving` | bug,infra | ? | - |
| - | [#71042](https://github.com/vllm-project/vllm/pull/71042) `[Bugfix][Benchmark] Use serve YAML addresses for sweep probes` | bug,perf | ? | - |
| P1 | [#71043](https://github.com/vllm-project/vllm/pull/71043) `[Stacked on #69097][ROCm][EPLB][DSv4.1] Online EPLB on the amd_kernels fused EP8 route, with chunked migration` | infra,perf,rocm | main | - |
| - | [#71044](https://github.com/vllm-project/vllm/issues/71044) `[Performance][ROCm] No tuned fused_moe Triton config for E=512,N=2688 on AMD_Instinct_MI350_OAM (NemotronH-3-S` | perf,rocm | ? | - |
| - | [#71045](https://github.com/vllm-project/vllm/pull/71045) `[Bugfix][Rust Frontend] Match the Python frontend's tokens for Llama-2-style tokenizers` | bug | ? | - |
| - | [#71046](https://github.com/vllm-project/vllm/pull/71046) `[XPU] bump up auto-round-lib to 0.17.0` | infra,nvidia | ? | - |
| - | [#71047](https://github.com/vllm-project/vllm/issues/71047) `[Bug]: FlexAttention direct block mask omits KV blocks needed for mm_prefix_range bidirectional attention` |  | ? | - |
| - | [#71048](https://github.com/vllm-project/vllm/pull/71048) `[Bugfix][UMBP] Store lazy-offload blocks before allocation evicts them` | bug | ? | - |
| - | [#71049](https://github.com/vllm-project/vllm/pull/71049) `[Bugfix][Core] Skip blocked grammars in PP prefill estimates` | bug | ? | - |
| - | [#71050](https://github.com/vllm-project/vllm/pull/71050) `[Bugfix][Tool Parser] Decode JSON-escaped function names in Hermes streaming parser` | bug | ? | - |
| - | [#71051](https://github.com/vllm-project/vllm/pull/71051) `[Perf][GDN] Export prefill checkpoints for the CuteDSL backend` | perf | ? | - |
| - | [#71052](https://github.com/vllm-project/vllm/pull/71052) `[Attention][FlexAttention] Fix pruned KV blocks for mm_prefix spans` | bug | ? | - |
| - | [#71053](https://github.com/vllm-project/vllm/pull/71053) `[Bugfix][Spec Decode] Scope the suffix decoding corpus by cache_salt and LoRA adapter` | bug | ? | - |
| - | [#71054](https://github.com/vllm-project/vllm/pull/71054) `[Feature][Frontend] Add exception-message log redaction` |  | ? | - |
| P1 | [#71055](https://github.com/vllm-project/vllm/pull/71055) `[ROCm][Kimi-K3.1] Integrate the MI355X disaggregated inference stack` | infra,nvidia,perf,rocm | k31-amd-tracking | - |
| - | [#71057](https://github.com/vllm-project/vllm/pull/71057) `[Bugfix][Kernel] Reject non-positive MoE align block_size` | bug,perf | ? | - |
| - | [#71058](https://github.com/vllm-project/vllm/issues/71058) `[Bug] `--api-server-count > 1` shares a single listening socket, so SO_REUSEPORT does no load balancing and ac` | bug | ? | - |
| - | [#71059](https://github.com/vllm-project/vllm/pull/71059) `[Perf][Spec Decode] Run DSpark drafts at the scheduled width` | nvidia,perf | ? | - |
| - | [#71060](https://github.com/vllm-project/vllm/issues/71060) `[Bug]: Mistral and PLaMo3 streaming tool-call arguments skip schema type coercion` |  | ? | - |
| - | [#71062](https://github.com/vllm-project/vllm/pull/71062) `[Perf][Model] Nemotron Shortcut SDSA: block-outer KV cache by default` | perf | ? | - |
| - | [#71063](https://github.com/vllm-project/vllm/pull/71063) `[Bugfix] Give each API server worker its own SO_REUSEPORT socket` | bug | ? | - |
| - | [#71064](https://github.com/vllm-project/vllm/pull/71064) `[Bugfix][CPU] Fix FP16 GDN prefill crash from CUDA-only state gather/scatter` | bug,nvidia | ? | - |
| - | [#71065](https://github.com/vllm-project/vllm/pull/71065) `[Model] Support FP8 indexer in Nemotron Shortcut` | nvidia,quant | ? | - |
| - | [#71066](https://github.com/vllm-project/vllm/issues/71066) `[Bug]: Packed KV cache planning drops sliding-window layers with uneven page-size counts` | bug,perf | ? | - |
| - | [#71067](https://github.com/vllm-project/vllm/pull/71067) `[Spec Decode][Model] Inkling 2: DFlash2 drafts read the reference's layers and soft cap` |  | ? | - |
| - | [#71068](https://github.com/vllm-project/vllm/issues/71068) `[Bug][Scheduler]: Sessions waiting for client input count toward the long-prefill threshold` | bug | ? | - |
| - | [#71069](https://github.com/vllm-project/vllm/pull/71069) `[Bugfix] Exclude parked sessions from prefill threshold` | bug | ? | - |
| - | [#71070](https://github.com/vllm-project/vllm/pull/71070) `[KV Offload][Perf] Deprioritize superseded Mamba states in SimpleCPUOffload` | perf | ? | - |
| - | [#71071](https://github.com/vllm-project/vllm/pull/71071) `[Bugfix][Model] Run Nemotron VL vision_final_layernorm in FP32 and gate on loaded weights` | bug | ? | - |
| - | [#71073](https://github.com/vllm-project/vllm/pull/71073) `[Bugfix][Core] Preserve deferred sampling before DP dummy forwards` | bug,infra | ? | - |
| P1 | [#71075](https://github.com/vllm-project/vllm/pull/71075) `[Perf][GDN] Slice spec-prefix mixed batches to enable fused MTP decode` | perf | main | - |
| - | [#71077](https://github.com/vllm-project/vllm/pull/71077) `[Bugfix][Core]Preserve mixed-page sliding-window layers in packed KV cache planning` | bug,perf | ? | - |
| - | [#71078](https://github.com/vllm-project/vllm/pull/71078) `[Bugfix][Parser] GLM-4.7: literal tool markers in code, envelope-only think delimiters, gate consistency` | bug,infra,nvidia,perf,quant | ? | - |
| - | [#71079](https://github.com/vllm-project/vllm/pull/71079) `[Model] Serve ColQwen2 on the Transformers modeling backend` |  | ? | - |
| - | [#71080](https://github.com/vllm-project/vllm/issues/71080) `[Feature]: 27 tests under tests/models/multimodal/ run in no CI job, and the tethering check cannot see it` | infra | ? | - |
| - | [#71081](https://github.com/vllm-project/vllm/pull/71081) `[CI][Test] Run the multimodal root tests that no job selects` | infra | ? | - |
| - | [#71082](https://github.com/vllm-project/vllm/pull/71082) `[CI] Report tests that every job's marker filter deselects in the tethering check` | infra | ? | - |
| - | [#71083](https://github.com/vllm-project/vllm/pull/71083) `[Bugfix][CPU] Use 64-bit cache row offsets in AMX MLA decode` | bug,perf | ? | - |
| - | [#71084](https://github.com/vllm-project/vllm/pull/71084) `[Bugfix][CPU] Keep oneDNN int8 weight scales alive with their handler` | bug,quant | ? | - |
| - | [#71085](https://github.com/vllm-project/vllm/pull/71085) `[ROCm][CI] Run seven MI355 2-GPU steps only on the csrc files they use` | infra,rocm | ? | - |
| - | [#71086](https://github.com/vllm-project/vllm/issues/71086) `[Bug][Inkling2]: Fixed-prefix chunk-size log-probability divergence under loop_share_cache=True` |  | ? | - |
| - | [#71087](https://github.com/vllm-project/vllm/pull/71087) `[Core] Log the resolved config as one JSON line after model load` |  | ? | - |
| - | [#71089](https://github.com/vllm-project/vllm/pull/71089) `[Bugfix][Spec Decode][Mistral] Build quantized Mistral Large 4 DSpark drafts from compressed-tensors` | bug,infra,quant | ? | - |
| P1 | [#71090](https://github.com/vllm-project/vllm/pull/71090) `[ROCm][RDNA][Perf] gfx1100 serving fixes: weight-pad skip, TRITON_ATTN mixed batches, QuickReduce on gfx11, pr` | nvidia,perf,rocm | main | - |
| - | [#71091](https://github.com/vllm-project/vllm/pull/71091) `[Perf][DCP] Support ShardQ on Mistral Large 4(FlashMLA sparse) and DCP ShardQ on FlashMLA sparse` | nvidia,perf | ? | - |
| - | [#71092](https://github.com/vllm-project/vllm/pull/71092) `[Multimodal] Add opt-in image downscaling by long edge` |  | ? | - |
| - | [#71093](https://github.com/vllm-project/vllm/pull/71093) `[Perf][MoE] Prefer Humming over Marlin for gpt-oss MXFP4 MoE on SM12x` | perf,quant | ? | - |
| P1 | [#71096](https://github.com/vllm-project/vllm/pull/71096) `[ROCm][GLM-5.3-Flash] Triton KDA ReplaySSM verify and prefix materializer` | rocm | main | - |
| - | [#71097](https://github.com/vllm-project/vllm/pull/71097) `[Bugfix][Frontend] Exit API server with non-zero code when engine dies` | bug | ? | - |
| - | [#71099](https://github.com/vllm-project/vllm/pull/71099) `[Feature][KV Offload] Keep a sliding-window drafter's KV in a window pool in SimpleCPUOffloadConnector` |  | ? | - |
| - | [#71100](https://github.com/vllm-project/vllm/pull/71100) `[Bugfix][Frontend] Render refusals in the DeepSeek V4.1 renderer` | bug | ? | - |
| - | [#71101](https://github.com/vllm-project/vllm/pull/71101) `[ROCm][RDNA4] Guard AITER RMSNorm priority with on_cdna() and honor VLLM_ROCM_USE_AITER_UNIFIED_ATTENTION on g` | rocm | ? | - |
| - | [#71102](https://github.com/vllm-project/vllm/pull/71102) `[ROCm][RDNA4] Decouple RDNA4 GDN decode from CDNA fused_reshape_causal_conv1d` | perf,rocm | ? | - |
| - | [#71103](https://github.com/vllm-project/vllm/pull/71103) `[ROCm][RDNA4] Enable RDNA4 per-tensor FP8 AITER Triton kernel and shape/M-aware hybrid dispatch` | perf,quant,rocm | ? | - |
| - | [#71104](https://github.com/vllm-project/vllm/pull/71104) `[ROCm][RDNA4] Skip wvSplitK on small Infinity-Cache-resident matrices (m*k <= 4096*4096) on gfx1201` | perf,rocm | ? | - |
| - | [#71105](https://github.com/vllm-project/vllm/pull/71105) `[Bugfix][Parser] Coerce Mistral v11+ and PLaMo3 streaming tool-call arguments` | bug | ? | - |
| - | [#71107](https://github.com/vllm-project/vllm/pull/71107) `[Bugfix][Multimodal] Keep Kimi tool images in rendered call order` | bug | ? | - |
| - | [#71108](https://github.com/vllm-project/vllm/pull/71108) `[CPU][MoE] Apply top-k weights in float32 in the FP8 W8A16 / MXFP4 fused MoE` | perf,quant | ? | - |
| - | [#71109](https://github.com/vllm-project/vllm/pull/71109) `fix(rocm): gate libtorch_cpu RTLD_GLOBAL preload behind env var` | bug,rocm | ? | - |
| - | [#71110](https://github.com/vllm-project/vllm/pull/71110) `fix: make pydantic FailFast hashable for typing.Union dedupe` | bug | ? | - |
| - | [#71111](https://github.com/vllm-project/vllm/pull/71111) `[DRAFT][KV Offload] SimpleCPU: joint GPU+CPU prefix cache lookup` | perf | ? | - |
| - | [#71112](https://github.com/vllm-project/vllm/pull/71112) `[Bugfix][Model] MiMo-V2: keep the padded fused-QKV K/V gather out of Inductor` | bug,perf | ? | - |
| - | [#71114](https://github.com/vllm-project/vllm/pull/71114) `[HiSparse] Support the Nemotron Shortcut model, with a TP-shared host pool` | infra,nvidia,perf | ? | - |
| - | [#71115](https://github.com/vllm-project/vllm/pull/71115) `[Rust][CLI] Raise default --engine-ready-timeout-secs to 1800 and support VLLM_ENGINE_READY_TIMEOUT_SECS` |  | ? | - |
| - | [#71116](https://github.com/vllm-project/vllm/pull/71116) `[Perf] QuACK SwiGLU fusion: per-shape SM100 config tables` | infra,nvidia,perf | ? | - |
| - | [#71119](https://github.com/vllm-project/vllm/issues/71119) `[Bug]: Startup hangs with --enable-eplb + MTP speculative decoding + pipeline parallelism (Qwen3-Next-80B-A3B-` | bug,quant | ? | - |
| - | [#71121](https://github.com/vllm-project/vllm/pull/71121) `[Bugfix][KV Connector] MoRIIO: support --data-parallel-multi-port-external-lb` | bug,rocm | ? | - |
| - | [#71122](https://github.com/vllm-project/vllm/issues/71122) `[Performance] Reuse MRV2 logprob normalization scans for sampled-token ranks` | perf | ? | - |
| - | [#71123](https://github.com/vllm-project/vllm/pull/71123) `[KV Connector][NIXL] Pull from a non-DCP prefill into a token-interleaved DCP decode` |  | ? | - |
| - | [#71124](https://github.com/vllm-project/vllm/pull/71124) `[Perf][MRV2] Fuse sampled-token ranks into logprob normalization` | perf | ? | - |
| P0 | [#71125](https://github.com/vllm-project/vllm/pull/71125) `[ROCm][Perf] Restore the uniform-batch gate of the AITER DP AG/RS under Model Runner V2` | infra,nvidia,perf,rocm | main | - |
| - | [#71126](https://github.com/vllm-project/vllm/issues/71126) `[Performance] Reuse pinned MRV2 sampling output buffers` | infra,perf | ? | - |
| - | [#71127](https://github.com/vllm-project/vllm/issues/71127) `[Bug]: hy_v3 tool parser returns `$ref` and `allOf` arguments as strings` |  | ? | - |
| - | [#71128](https://github.com/vllm-project/vllm/pull/71128) `[Bugfix][Tool Parser] Resolve `$ref` and `allOf` argument schemas in HYV3` | bug | ? | - |
| - | [#71129](https://github.com/vllm-project/vllm/pull/71129) `[Perf] Add SM121 (GB10) skinny GEMM plans for Qwen3 dense shapes` | nvidia,perf | ? | - |
| P1 | [#71131](https://github.com/vllm-project/vllm/pull/71131) `[ROCm][RDNA][Perf] Skip MXFP4 MoE weight padding for the Triton backends on RDNA` | perf,quant,rocm | main | - |
| - | [#71132](https://github.com/vllm-project/vllm/pull/71132) `[−1.2 min][CI] Build the arm64 CUDA image with a registry layer cache` | infra,nvidia,perf | ? | - |
| - | [#71133](https://github.com/vllm-project/vllm/pull/71133) `[Bugfix][EPLB] Scope the profile-pass barrier to the EP group` | bug | ? | - |
| - | [#71134](https://github.com/vllm-project/vllm/issues/71134) `[Performance]: MiniMax M3.1 VR & GB perf PR tracker` | perf,quant | ? | - |
| - | [#71135](https://github.com/vllm-project/vllm/issues/71135) `[Bug]: DeepSeek DSML streaming sends invalid JSON when arguments are wrapped in a string="true" "arguments" pa` |  | ? | - |
| - | [#71136](https://github.com/vllm-project/vllm/pull/71136) `[Bugfix][Parser] Hold DeepSeek wrapper arguments until they unwrap` | bug | ? | - |
| - | [#71139](https://github.com/vllm-project/vllm/issues/71139) `[RFC]: [KV Offload] DmaBufOffloadingSpec: direct device <-> NVMe offloading through dma-buf` |  | ? | - |
| - | [#71140](https://github.com/vllm-project/vllm/pull/71140) `[Doc] Fix CPU pre-built wheel filenames for v0.30.0+` | bug | ? | - |
| - | [#71141](https://github.com/vllm-project/vllm/pull/71141) `[Feature][Frontend] Add --http-max-request-body-size limit to Python API server` |  | ? | - |
| - | [#71142](https://github.com/vllm-project/vllm/issues/71142) `[Bug]: Qwen3.8-27B NVFP4 MTP3 final KV admission fails at36k on RTX5090` | quant | ? | - |
| P0 | [#71143](https://github.com/vllm-project/vllm/pull/71143) `[Perf] Add tuned fused_moe Triton config for NemotronH-120B-A12B-FP8 on MI350X` | perf,quant,rocm | main | - |
| - | [#71144](https://github.com/vllm-project/vllm/pull/71144) `[Refactor][PP] Move the NCCL stage hand-off behind PPTransport` | nvidia | ? | - |
| P1 | [#71145](https://github.com/vllm-project/vllm/pull/71145) `[Bugfix][XPU][Quantization] Honour UE8M0 activation scales in XPU block-FP8 linears` | bug,infra,nvidia,quant | main | - |
| P1 | [#71146](https://github.com/vllm-project/vllm/pull/71146) `[Bugfix][Multimodal] Release Qwen3 vision position embeddings after use` | bug,infra | main | - |
| - | [#71147](https://github.com/vllm-project/vllm/pull/71147) `[Bugfix][Fault Tolerance] Avoid dead ep_group all_reduce in amax_for_moe_activation_quant during scale_down re` | bug,infra,quant | ? | - |
| - | [#71148](https://github.com/vllm-project/vllm/pull/71148) `[Fault Tolerance][EPLB] Add pinned host-RAM expert shadow for zero-disk-reload scale_down recovery` | infra | ? | - |
| - | [#71150](https://github.com/vllm-project/vllm/pull/71150) `[Bugfix] Skip cross-layer KV sharing on encoder-only instances` | bug | ? | - |
| P1 | [#71151](https://github.com/vllm-project/vllm/pull/71151) `[Perf][ROCm] Skip KV tiles before the sliding window in paged decode` | perf,rocm | main | - |
| - | [#71152](https://github.com/vllm-project/vllm/pull/71152) `[Perf][Startup] Warm up each MRV2 CUDA graph regime once` | infra,nvidia,perf | ? | - |
| - | [#71153](https://github.com/vllm-project/vllm/issues/71153) `[RFC]: Model-based exploration of asynchronous request lifecycle invariants` |  | ? | - |
| - | [#71154](https://github.com/vllm-project/vllm/pull/71154) `[Bugfix][Parser] llama3_json: stream a bare JSON answer as content` | bug | ? | - |
| - | [#71156](https://github.com/vllm-project/vllm/pull/71156) `[Rust Frontend] Export HiSparseConnector metrics` |  | ? | - |
| - | [#71157](https://github.com/vllm-project/vllm/issues/71157) `[Performance]: Inkling 2 renderer loses long-prefix reuse when tool_choice changes across tool turns` | bug,perf | ? | - |
| - | [#71158](https://github.com/vllm-project/vllm/pull/71158) `[Rust Frontend] Launch EngineCore directly for single-node DP1` | infra | ? | - |
| - | [#71159](https://github.com/vllm-project/vllm/issues/71159) `[RFC]: GPU-side confidence-gated early stopping (DeepConf) in Model Runner V2` |  | ? | - |
| - | [#71160](https://github.com/vllm-project/vllm/issues/71160) `[Bug]: step3 tool parser returns `$ref` arguments as strings` |  | ? | - |
| - | [#71161](https://github.com/vllm-project/vllm/issues/71161) `[Bug]: dots tool parser ignores `$ref` pointers outside `#/$defs/` (pydantic v1 `definitions`)` |  | ? | - |
| - | [#71162](https://github.com/vllm-project/vllm/pull/71162) `[Bugfix][Tool Parser] Resolve `$ref` argument schemas in Step3` | bug | ? | - |
| - | [#71163](https://github.com/vllm-project/vllm/pull/71163) `[Bugfix][Tool Parser] Resolve any local `$ref` pointer in dots argument schemas` | bug | ? | - |
| - | [#71164](https://github.com/vllm-project/vllm/issues/71164) `[Bug]: With AOT compile, a warm start computes a new torch.compile cache dir for the main model: traced_files ` | perf | ? | - |
| - | [#71165](https://github.com/vllm-project/vllm/issues/71165) `[Bug]: Ray DP engine actors don't receive the platform's additional_env_vars (CoreEngineActorManager omits add` |  | ? | - |
| P1 | [#71166](https://github.com/vllm-project/vllm/pull/71166) `[Qwen][GDN] Keep fp32 precision in GDN ReplaySSM with an fp32 SSM state` |  | main | - |
| - | [#71167](https://github.com/vllm-project/vllm/pull/71167) `[Test][Multimodal] Cover Triton vision attention batch invariance` | rocm | ? | - |
| - | [#71168](https://github.com/vllm-project/vllm/pull/71168) `[Bugfix][Parser] Drop truncated Kimi K2 tool headers at EOF` | bug,risk | ? | - |
| - | [#71169](https://github.com/vllm-project/vllm/pull/71169) `[Bugfix][Model] Inkling 2: profile the image size --limit-mm-per-prompt asks for` | bug | ? | - |
| - | [#71170](https://github.com/vllm-project/vllm/pull/71170) `[Bugfix][Multimodal] Gemma 4: accept torch.Tensor videos` | bug | ? | - |
| P0 | [#71171](https://github.com/vllm-project/vllm/pull/71171) `[Bugfix][ROCm] Keep MoE weight padding across a direct weight reload` | bug,rocm | main | - |
| P1 | [#71172](https://github.com/vllm-project/vllm/pull/71172) `[ROCm][Perf] Keep gate_up and the LM head on wvSplitK at decode batch 2-5: raise `VLLM_SKINNY_GEMM_MAX_WEIGHT_` | perf,rocm | main | - |
| - | [#71173](https://github.com/vllm-project/vllm/pull/71173) `[Frontend] Send SSE keep-alive comments on /v1/messages streams` |  | ? | - |
| - | [#71174](https://github.com/vllm-project/vllm/pull/71174) `[Bugfix][Transformers backend] Load GPTQ and CSF NVFP4 checkpoints of modules the converters split` | bug,quant | ? | - |
| - | [#71175](https://github.com/vllm-project/vllm/pull/71175) `Open.md` | infra | ? | - |
| - | [#71176](https://github.com/vllm-project/vllm/pull/71176) `[Core][PP] Plan the KV cache config across all pipeline stages` | perf | ? | - |
| - | [#71177](https://github.com/vllm-project/vllm/pull/71177) `[Bugfix][LoRA] Fix adapter initialization for packed embeddings` | bug | ? | - |
| - | [#71180](https://github.com/vllm-project/vllm/pull/71180) `[Bugfix][Frontend] Don't start structured outputs at the first token when include_reasoning=false` | bug | ? | - |
| - | [#71182](https://github.com/vllm-project/vllm/pull/71182) `[Bugfix][Frontend][Responses] Allow tool_choice to select client-executed tool_search` | bug | ? | - |
| P0 | [#71183](https://github.com/vllm-project/vllm/pull/71183) `[ROCm][Perf][DSv4.1] Mono: tuned K1 and FFN seam on gfx942 TP4 decode steps up to 12 rows` | perf,rocm | main | - |
| - | [#71184](https://github.com/vllm-project/vllm/pull/71184) `[Feature][Frontend][Responses] Tool search: keep loaded tools across `previous_response_id`` |  | ? | - |
| - | [#71185](https://github.com/vllm-project/vllm/pull/71185) `[Spec Decode] Add DMTP: native MTP first token + DFlash2 block drafting` |  | ? | - |
| - | [#71186](https://github.com/vllm-project/vllm/issues/71186) `[Bug] Pooling model hangs forever at startup on GB10 (sm_121): engine core blocked in futex_do_wait, GPU utili` | bug | ? | - |
| - | [#71187](https://github.com/vllm-project/vllm/pull/71187) `[Perf][UMBP] Recheck confirmed lazy keys on a background thread` | perf | ? | - |
| - | [#71188](https://github.com/vllm-project/vllm/pull/71188) `[Refactor][Bugfix][Model Loader] Store model_loader explicitly on ModelRunner instead of global WeakKeyDiction` | bug | ? | - |
| - | [#71189](https://github.com/vllm-project/vllm/pull/71189) `[KV Offload] Honor cpu.invalidate hints in the CPU offloading tier` |  | ? | - |
| - | [#71192](https://github.com/vllm-project/vllm/pull/71192) `[Bugfix][torch.compile] Keep generated code out of the compile cache key` | bug,perf | ? | - |
| - | [#71193](https://github.com/vllm-project/vllm/pull/71193) `[Attention] Native per-group attention backend instances for every backend (RFC #42449 part 1)` | nvidia,perf,rocm | ? | - |
| - | [#71195](https://github.com/vllm-project/vllm/pull/71195) `[Bugfix][KV Connector][ROCm] Mooncake: tolerate padded KV storage when picking packed rows` | bug,rocm | ? | - |
| P0 | [#71196](https://github.com/vllm-project/vllm/pull/71196) `[KV Connector][Mooncake] Add opt-in canonical_kv for only_restores_canonical_kv` |  | main | - |
| - | [#71197](https://github.com/vllm-project/vllm/pull/71197) `[Bugfix][NIXL] Snapshot heartbeat_by_engine in NixlBaseConnectorScheduler.build_connector_meta` | bug | ? | - |
| - | [#71199](https://github.com/vllm-project/vllm/issues/71199) `[Bug]: Device-side multimodal normalization can round differently from the Hugging Face processor` |  | ? | - |
| - | [#71200](https://github.com/vllm-project/vllm/pull/71200) `[EPD] Add opt-in Generate forwarding for Chat requests` |  | ? | - |
| - | [#71202](https://github.com/vllm-project/vllm/pull/71202) `[Bugfix][Multimodal] Match Qwen processor normalization order on device` | bug | ? | - |
| - | [#71203](https://github.com/vllm-project/vllm/pull/71203) `[Bugfix][Structured Output] Honour `structured_outputs.whitespace_pattern`` | bug | ? | - |
| - | [#71204](https://github.com/vllm-project/vllm/pull/71204) `[Docs] Verify the final GitHub Release tag after publication` | infra | ? | - |
| - | [#71205](https://github.com/vllm-project/vllm/pull/71205) `[Spec Decode] Pick Gemma4 MTP KV-sharing targets at model construction` |  | ? | - |
| - | [#71206](https://github.com/vllm-project/vllm/pull/71206) `[Perf][Engine][Frontend] Make large prompt_logprobs non-blocking and faster` | perf | ? | - |
| - | [#71208](https://github.com/vllm-project/vllm/pull/71208) `[CI][XPU][kv offload] Add Intel jobs for Extract Hidden States and EC Filesystem Tiering` | infra,nvidia | ? | - |
| - | [#71209](https://github.com/vllm-project/vllm/pull/71209) `[Perf][Frontend][Rust Frontend] Emit Inkling 2 tool_choice directive after history to preserve prefix caching` | perf | ? | - |
| P1 | [#71210](https://github.com/vllm-project/vllm/pull/71210) `[Stacked on #69097][ROCm][Bugfix][DSv4.1] amd_kernels prefill warm-up: walk the GEMM sizes largest first` | bug,infra,rocm | main | - |
| - | [#71211](https://github.com/vllm-project/vllm/pull/71211) `[XPU][CI/Release] Publish vllm-xpu-kernels wheel and unify xpu index` | infra,nvidia,perf | ? | - |
| - | [#71213](https://github.com/vllm-project/vllm/issues/71213) `[XPU] Track Ray release containing ray-project/ray#67732 (Level Zero GPU detection instead of dpctl)` | infra,nvidia | ? | - |
| - | [#71215](https://github.com/vllm-project/vllm/pull/71215) `[ROCm][Qwen4Exp] Allow GDN RecoverSSM on the AMD Qwen4Exp model` | nvidia,rocm | ? | - |
| - | [#71216](https://github.com/vllm-project/vllm/issues/71216) `[Bug]: Anthropic /v1/messages/count_tokens uses the generation cache for images` | perf | ? | - |
| - | [#71217](https://github.com/vllm-project/vllm/pull/71217) `[XPU] Add XPU auto NUMA binding tests (on top of #69845)` | infra,nvidia | ? | - |
| - | [#71218](https://github.com/vllm-project/vllm/pull/71218) `[Perf][Inkling2] Fuse separate-input QKV projection on Blackwell (M <= 128)` | nvidia,perf | ? | - |
| - | [#71220](https://github.com/vllm-project/vllm/issues/71220) `[Bug]: MiniMax-M3.1-Flash default image resize diverges from the checkpoint after #64111, affecting RL rollout` |  | ? | - |
| - | [#71222](https://github.com/vllm-project/vllm/issues/71222) `[Feature]: Step5 (stepfun-ai/Step-5-Preview) DSA attention backend rejects SM120 — three gates, one of them in` | nvidia | ? | - |
| - | [#71223](https://github.com/vllm-project/vllm/pull/71223) `[Perf][Model] Ergo: DeepGEMM MegaMoE, sequence-parallel residual and fused prefill collectives` | infra,perf,quant | ? | - |
| - | [#71224](https://github.com/vllm-project/vllm/pull/71224) `[Core] Allocate the KV cache in slabs so groups can have differently sized blocks` | nvidia,perf,rocm | ? | - |
| - | [#71225](https://github.com/vllm-project/vllm/pull/71225) `[Core] Add SLO scheduler driven by TPOT and TTFT percentile targets` | nvidia,perf | ? | - |
| - | [#71228](https://github.com/vllm-project/vllm/pull/71228) `[EC] Reuse ready producer CPU encodings after GPU cache misses` | perf | ? | - |
| - | [#71229](https://github.com/vllm-project/vllm/pull/71229) `[XPU][CI] Enable more misc jobs on Intel CI (tracing, lm_eval, determinism, examples)` | infra,nvidia | ? | - |
| - | [#71230](https://github.com/vllm-project/vllm/issues/71230) `[CI Failure]: (L4) and (H100) steps that download gated models fail with HF 401 since 2026-12-01` | infra,nvidia | ? | - |
| - | [#71232](https://github.com/vllm-project/vllm/pull/71232) `[Recipe][ROCm] Add Amazon-FMR/Ergo on AMD Instinct MI350X and MI355X` | infra,rocm | ? | - |
| - | [#71233](https://github.com/vllm-project/vllm/pull/71233) `[Frontend][XPU] Avoid creating a device context in API server child processes` | nvidia | ? | - |
| - | [#71234](https://github.com/vllm-project/vllm/pull/71234) `[Bugfix][Anthropic] Isolate multimodal cache for token counting` | bug,perf | ? | - |
| - | [#71235](https://github.com/vllm-project/vllm/issues/71235) `[Bug]: Repeated Ctrl+C interrupts process cleanup and leaves EngineCore holding model-download locks` |  | ? | - |
| - | [#71236](https://github.com/vllm-project/vllm/pull/71236) `[Bugfix] Clean up child processes when shutdown is interrupted` | bug,infra | ? | - |
| - | [#71238](https://github.com/vllm-project/vllm/pull/71238) `[Refactor][MoE] Move INT8 backend selection into the shared oracle` | quant | ? | - |
| - | [#71239](https://github.com/vllm-project/vllm/pull/71239) `[Perf][DSv4.1] Overlap attention output reduction with mHC on SM120 PCIe` | nvidia,perf | ? | - |
| P1 | [#71240](https://github.com/vllm-project/vllm/pull/71240) `[Bugfix][MoE] Filter WNA16 .qweight expert tensors during EP loading` | bug | main | - |
| - | [#71241](https://github.com/vllm-project/vllm/pull/71241) `[Bugfix][Parser] Apply schema type coercion to Kimi K2 streamed tool-call arguments` | bug | ? | - |
| - | [#71244](https://github.com/vllm-project/vllm/pull/71244) `[KV Offload] [OBJ] Add Infinia obj-store secondary tier` |  | ? | - |
| - | [#71245](https://github.com/vllm-project/vllm/pull/71245) `[ROCm] Enable Amazon-FMR Ergo MXFP4 on AMD Instinct` | quant,rocm | ? | - |
| - | [#71246](https://github.com/vllm-project/vllm/pull/71246) `[ROCm][Disagg][CI] Add DeepSeek-V4.1-Flash to MoRIIO model catalog` | infra,rocm | ? | - |
| - | [#71247](https://github.com/vllm-project/vllm/issues/71247) `[Feature]: Multi-turn conversation benchmarking in vllm bench serve` | perf | ? | - |
| - | [#71248](https://github.com/vllm-project/vllm/pull/71248) `[Bugfix][Transformers backend] Attend bidirectionally over PrefixLM image blocks` | bug | ? | - |
| P1 | [#71249](https://github.com/vllm-project/vllm/pull/71249) `[Stacked on #69415][ROCm][Core] Keep the amd_kernels serving transient free without the extensible KV cache` | perf,rocm | main | - |
| - | [#71251](https://github.com/vllm-project/vllm/pull/71251) `[CI/Build] Mirror nightly images to the Hugging Face container registry` | infra | ? | - |
| - | [#71253](https://github.com/vllm-project/vllm/pull/71253) `[CI/Build] Mirror release images to the Hugging Face container registry` | infra | ? | - |
| - | [#71254](https://github.com/vllm-project/vllm/pull/71254) `[Doc] Distinguish KV-cache capacity from SLA limits in benchmark guidance` | perf | ? | - |
| - | [#71255](https://github.com/vllm-project/vllm/pull/71255) `[Bugfix][Build] Fail fast for discontinued precompiled wheel variants` | bug,infra,nvidia | ? | - |
| - | [#71258](https://github.com/vllm-project/vllm/pull/71258) `[CI][XPU] Enable compile cache in test_aot_compile` | infra,nvidia,perf | ? | - |
| - | [#71259](https://github.com/vllm-project/vllm/pull/71259) `[Rust Frontend][gRPC] Add prefix cache reset and profiling Control RPCs` | perf | ? | - |
| - | [#71260](https://github.com/vllm-project/vllm/pull/71260) `[Bugfix][NIXL] Clean up remote prefill state on zero external tokens in NixlPushConnectorScheduler` | bug | ? | - |
| - | [#71261](https://github.com/vllm-project/vllm/pull/71261) `[Kernel][Bugfix] Require contiguous tensors in CUDA activation kernels` | bug,nvidia,perf | ? | - |
| - | [#71262](https://github.com/vllm-project/vllm/issues/71262) `[Bug]: bench sweep can benchmark an existing server after the launched process fails to bind` | perf | ? | - |
| - | [#71263](https://github.com/vllm-project/vllm/pull/71263) `[XPU][Model] Triton-only Inkling 2 on Intel XPU: text models, DSpark and vision` | nvidia,rocm | ? | - |
| - | [#71264](https://github.com/vllm-project/vllm/pull/71264) `[ROCm][gfx1201] Enable AiterPreshuffledPerTokenFp8ScaledMMLinearKernel on gfx1201` | quant,rocm | ? | - |
| - | [#71265](https://github.com/vllm-project/vllm/pull/71265) `[Rust Frontend] Add the gRPC Embed RPC (stacked on #54648)` |  | ? | - |
| - | [#71268](https://github.com/vllm-project/vllm/issues/71268) `[Bug]: Abrupt throughput drop and TTFT spike for Kimi-K3.1-Pro with MooncakeStore as concurrency increases` | bug,perf | ? | - |
| - | [#71269](https://github.com/vllm-project/vllm/issues/71269) `[Feature]: Silent HTTP 404 on POST /reset_prefix_cache Without VLLM_SERVER_DEV_MODE=1 Contaminates Multi-Concu` | risk | ? | - |
| - | [#71271](https://github.com/vllm-project/vllm/pull/71271) `[Bugfix][CUDA] Clamp out-of-range positions in rotary embedding kernels` | bug,nvidia,perf | ? | - |
| - | [#71272](https://github.com/vllm-project/vllm/pull/71272) `[KV Connector][UMBP] Add mesh restores for TP-replicated KV cache` | infra,perf | ? | - |
| - | [#71273](https://github.com/vllm-project/vllm/issues/71273) `[Tracking] Context Parallelism (PCP / DCP) Feature Parity & Performance Roadmap` | perf | ? | - |
| - | [#71274](https://github.com/vllm-project/vllm/pull/71274) `[Bugfix][Model] Add opt-in smart resize mode for MiniMax-M3 VL` | bug | ? | - |
| - | [#71275](https://github.com/vllm-project/vllm/issues/71275) `[Performance]: Closed-Loop Realized-τ Circuit Breaker for V1 EAGLE-3 Speculative Decoding under Non-English / ` | perf,quant | ? | - |
| P1 | [#71277](https://github.com/vllm-project/vllm/pull/71277) `[ROCm][Perf][MoE] Quantize to MXFP4 before the naive DP all-gather for AITER MoE` | perf,quant,rocm | main | - |
| - | [#71278](https://github.com/vllm-project/vllm/pull/71278) `[ROCm][Perf][MoE] Pack the MXFP4 naive DP dispatch into one all-gather` | perf,quant,rocm | ? | - |
| - | [#71280](https://github.com/vllm-project/vllm/issues/71280) `[Bug]: bench serve omits queue-inclusive E2E latency for ramp-up and timed trace replay` | perf | ? | - |
| - | [#71281](https://github.com/vllm-project/vllm/issues/71281) `[Bug][KV Connector] Mooncake PD with one-sided MTP derives incompatible hybrid KV layouts` |  | ? | - |
| - | [#71282](https://github.com/vllm-project/vllm/pull/71282) `[Perf] Packed varlen audio encoder for relative-attention Conformer (FireRedASR2)` | perf | ? | - |
| - | [#71283](https://github.com/vllm-project/vllm/pull/71283) `[Bugfix][Core] Handle stale KV transfer completion after reschedule` | bug | ? | - |
| - | [#71284](https://github.com/vllm-project/vllm/pull/71284) `[BugFix] Report queue-inclusive E2E latency for ramp-up and self-timed bench serve runs` | bug,perf | ? | - |
| - | [#71286](https://github.com/vllm-project/vllm/pull/71286) `[Rust Frontend] Add /v1/messages/render` |  | ? | - |
| - | [#71287](https://github.com/vllm-project/vllm/pull/71287) `[Spec Decode] Enable adaptive verification for HY4 Flash DFly` | infra | ? | - |
| - | [#71288](https://github.com/vllm-project/vllm/pull/71288) `[Bugfix][KV Connector] Fix Kimi KDA prefix-cache reuse with MooncakeStore` | bug,perf | ? | - |
| - | [#71289](https://github.com/vllm-project/vllm/pull/71289) `[Model][Nemotron Shortcut] Bound SDSA decode and skip padded MoE routes` |  | ? | - |
| - | [#71290](https://github.com/vllm-project/vllm/pull/71290) `[Bugfix][Rust][Benchmark] Report queue-inclusive latency for ramp-up and trace replay` | bug,perf | ? | - |
| - | [#71291](https://github.com/vllm-project/vllm/issues/71291) `[Bug]: gfx1250 image build skips TLS certificate verification for two bundled scripts` | infra,rocm | ? | - |
| - | [#71292](https://github.com/vllm-project/vllm/issues/71292) `[Bug]: gRPC trace exporter sets insecure=True when an OTLP endpoint is configured` |  | ? | - |
| - | [#71293](https://github.com/vllm-project/vllm/pull/71293) `[Bugfix][ROCm] Verify TLS certificates when downloading gfx1250 bench scripts` | bug,infra,perf,rocm | ? | - |
| - | [#71294](https://github.com/vllm-project/vllm/pull/71294) `[Bugfix][Tracing] Delegate OTLP gRPC TLS/insecure selection to OpenTelemetry SDK` | bug | ? | - |
| - | [#71295](https://github.com/vllm-project/vllm/pull/71295) `[Perf][PP] Post the sampled-token receive when it is consumed` | perf,rocm | ? | - |
| - | [#71296](https://github.com/vllm-project/vllm/pull/71296) `[Bugfix][AuxOutput][RL][R3] Keep routed experts while native CPU offload holds their KV` | bug,perf | ? | - |
| - | [#71297](https://github.com/vllm-project/vllm/issues/71297) `[Feature]: serve a LoRA adapter under several names, like the base model` |  | ? | - |
| - | [#71298](https://github.com/vllm-project/vllm/pull/71298) `[Perf] Packed varlen audio encoder for fixed-window transformer encoder (GLM-ASR)` | perf | ? | - |
| - | [#71299](https://github.com/vllm-project/vllm/pull/71299) `[Perf] Packed varlen audio encoder for fixed-window SANM encoder (Fun-ASR-Nano)` | perf | ? | - |
| - | [#71300](https://github.com/vllm-project/vllm/pull/71300) `[Model] Add --gdp-prefill-backend for Nemotron Shortcut GDP prefill` |  | ? | - |
| - | [#71301](https://github.com/vllm-project/vllm/pull/71301) `[Perf][KV Offload] Take store copies off the host critical path` | perf | ? | - |
| - | [#71303](https://github.com/vllm-project/vllm/pull/71303) `[Frontend][LoRA] Serve the adapters of the model repo and fit the max LoRA rank to them by default` | infra | ? | - |
| - | [#71305](https://github.com/vllm-project/vllm/pull/71305) `[Quantization] Support online per-channel FP8 for tied LM heads` | quant | ? | - |
| - | [#71306](https://github.com/vllm-project/vllm/pull/71306) `[DRAFT][KV Offload] SimpleCPU lazy offload: preserve eviction order of request blocks` | perf | ? | - |
| - | [#71307](https://github.com/vllm-project/vllm/issues/71307) `[Bug]: Inkling streaming tool parser drops the last argument value when an earlier top-level argument is a num` |  | ? | - |
| - | [#71308](https://github.com/vllm-project/vllm/pull/71308) `[KV offload] Time CPU offload transfers with %globaltimer under Confidential Computing` |  | ? | - |
| - | [#71309](https://github.com/vllm-project/vllm/pull/71309) `[Bugfix][Benchmark] Detect refused prefix-cache resets in serving sweeps` | bug,perf | ? | - |
| - | [#71310](https://github.com/vllm-project/vllm/issues/71310) `[Feature]: Fused kernel for `Mixer2RMSNormGated` with `n_groups > 1` (currently always `forward_native`; 14.6%` | perf,rocm | ? | - |
| - | [#71311](https://github.com/vllm-project/vllm/issues/71311) `[Bug]: Multiproc executor hangs forever at start-up when one TP worker raises during a collective RPC` | bug | ? | - |
| - | [#71312](https://github.com/vllm-project/vllm/pull/71312) `[Bugfix][Rust][Benchmark] Fix prefix cache reset URLs for versioned API bases` | bug,perf | ? | - |
| - | [#71313](https://github.com/vllm-project/vllm/pull/71313) `[Security] Isolate KV for transferred M-RoPE positions` | perf | ? | - |
| - | [#71314](https://github.com/vllm-project/vllm/pull/71314) `[Bugfix][Core] Preserve DFlash draft KV for sparse prefix-cache resume` | bug,perf | ? | - |
| - | [#71315](https://github.com/vllm-project/vllm/pull/71315) `[ROCm][Model] Ergo on MI300X: Model enablement and Recipe` | infra,quant,rocm | ? | - |
| - | [#71318](https://github.com/vllm-project/vllm/pull/71318) `[Bugfix] Surface worker failures during multiprocess model warmup` | bug | ? | - |
| - | [#71320](https://github.com/vllm-project/vllm/issues/71320) `[RFC]: Bind backend-owned KV cache views when a layer receives its cache` | perf,quant | ? | - |
| - | [#71322](https://github.com/vllm-project/vllm/pull/71322) `[EPD] Support Llama 4 image metadata-only inputs` |  | ? | - |
| - | [#71325](https://github.com/vllm-project/vllm/pull/71325) `[V1] Delegate layer KV cache binding views to the attention backend` | perf | ? | - |
| - | [#71326](https://github.com/vllm-project/vllm/pull/71326) `[Qwen4Exp][Spec Decode] Support adaptive verification for Qwen3.8-Flash-Next` |  | ? | - |
| - | [#71327](https://github.com/vllm-project/vllm/issues/71327) `[Bug]: CPU split-KV changes greedy output on a prefix-cache hit` | bug,perf | ? | - |
| - | [#71328](https://github.com/vllm-project/vllm/pull/71328) `[Test][Multimodal] Cover FA2 vision attention batch invariance` |  | ? | - |
| - | [#71329](https://github.com/vllm-project/vllm/pull/71329) `[Bugfix][Kernel] Autotune FlashInfer MoE at DP-gathered token counts` | bug,nvidia,perf | ? | - |
| - | [#71331](https://github.com/vllm-project/vllm/pull/71331) `[Bugfix][Core] Preserve all layers when splitting packed KV cache groups` | bug,perf | ? | - |
| - | [#71332](https://github.com/vllm-project/vllm/issues/71332) `[Bug]: /v1/systemone ignores the configured video decoder` | bug | ? | - |
| - | [#71334](https://github.com/vllm-project/vllm/pull/71334) `[BugFix][KV Offload] Allow model-specific CPU page geometry` | bug | ? | - |
| - | [#71336](https://github.com/vllm-project/vllm/pull/71336) `fix(mooncake): reject mismatched hybrid speculative layouts` | bug | ? | - |
| - | [#71338](https://github.com/vllm-project/vllm/issues/71338) `[Bug]: mimo tool parser silently drops arguments written as a JSON object inside <function=…>, returning "argu` | bug,risk | ? | - |
| - | [#71339](https://github.com/vllm-project/vllm/pull/71339) `[Feature][KV Offload] Share Falcon-H1 Mamba2 checkpoints between TP1 and TP2` | infra | ? | - |
| - | [#71340](https://github.com/vllm-project/vllm/pull/71340) `[CPU] Stabilize split-KV partitions across prefix-cache hits` | perf | ? | - |
| - | [#71341](https://github.com/vllm-project/vllm/pull/71341) `[Perf][DP] Skip the DP coordinator address wait for IPC sockets` | perf | ? | - |
| - | [#71342](https://github.com/vllm-project/vllm/issues/71342) `[Bug]: Pixtral load_weights silently skips the projector and leaves vision q/k RoPE-permuted when reading HF-f` | risk | ? | - |
| P0 | [#71344](https://github.com/vllm-project/vllm/pull/71344) `[ROCm][Attention] Run DCP sparse MLA prefill on FlyDSL: compact rows, split gathered heads` | rocm | main | - |
| - | [#71345](https://github.com/vllm-project/vllm/pull/71345) `Update SECURITY.md with additional contact information` |  | ? | - |
| P0 | [#71346](https://github.com/vllm-project/vllm/issues/71346) `[Bug] minimax_reduce_rms_kernel_lamport: OOB workspace clear via comm.update(size_q * NRanks), broken TP=16 QK` | bug,risk | ? | - |
| - | [#71347](https://github.com/vllm-project/vllm/issues/71347) `[Bug] Marlin Split-K (use_atomic_add=true): CTA 0 unlocks locks[locks_off] via relaxed store without GPU-scope` | infra,quant | ? | - |
| - | [#71348](https://github.com/vllm-project/vllm/pull/71348) `[Spec Decode][Nemotron Shortcut] Add MTP index sharing and draft token inclusion` |  | ? | - |
| - | [#71349](https://github.com/vllm-project/vllm/pull/71349) `[Rust Frontend][Test] Fix intermittent handshake-timeout and pause-wait test failures, speed up grammar replay` | bug,infra,perf | ? | - |
| - | [#71350](https://github.com/vllm-project/vllm/pull/71350) `[Frontend] Route structured-decisions (systemone) API through SageMaker /invocations` |  | ? | - |
| - | [#71351](https://github.com/vllm-project/vllm/pull/71351) `[Model] Gemma4: choose per-layer multimodal-prefix attention at construction` | nvidia,rocm | ? | - |
| - | [#71352](https://github.com/vllm-project/vllm/pull/71352) `[Bugfix][Multimodal] Honor the configured video decoder in System One` | bug | ? | - |
| - | [#71353](https://github.com/vllm-project/vllm/pull/71353) `[Bugfix][Model][Inkling2] Guard SM120 KV-cache exception with is_cuda() and profile vision up to 4096px` | bug,nvidia,perf | ? | - |
| - | [#71354](https://github.com/vllm-project/vllm/issues/71354) `[RFC]: Bounded quarantine and safe reclamation for unresolved KV stores` |  | ? | - |
| - | [#71355](https://github.com/vllm-project/vllm/pull/71355) `[BugFix][SpecDecode] Use MRoPE positions for the draft model in TargetDependentARSpeculator` | bug | ? | - |
| - | [#71356](https://github.com/vllm-project/vllm/issues/71356) `[Feature]: Complete GrpcLlm (--remote-generation-url) for gateway loopback serving` |  | ? | - |
| - | [#71359](https://github.com/vllm-project/vllm/pull/71359) `[Bugfix][MoE] Preserve Mooncake EP sentinel IDs` | bug,infra | ? | - |
| - | [#71360](https://github.com/vllm-project/vllm/pull/71360) `[Frontend] Honor startup and gRPC video sampling settings` |  | ? | - |
| - | [#71362](https://github.com/vllm-project/vllm/pull/71362) `[KV Offload] Commit hits with pending chunks instead of deferring the lookup` |  | ? | - |
| - | [#71363](https://github.com/vllm-project/vllm/pull/71363) `[KV Offload] Reserve a committed load with pins until it is read` | infra | ? | - |
| P1 | [#71364](https://github.com/vllm-project/vllm/pull/71364) `[AMD][DSV4.1Flash] Compute the shared expert inside the AITER MegaMoE call` | rocm | main | - |
| - | [#71365](https://github.com/vllm-project/vllm/pull/71365) `[Bugfix][Parser] Leak unclosed tool-region text to content instead of swallowing the turn` | bug | ? | - |
| - | [#71366](https://github.com/vllm-project/vllm/pull/71366) `fix(parser): support JSON object arguments in mimo tool parser` | bug | ? | - |
| P1 | [#71367](https://github.com/vllm-project/vllm/pull/71367) `[Perf][MoE] Prefer Triton for block-FP8 experts on SM120 family` | nvidia,perf,quant,rocm | main | - |
| - | [#71369](https://github.com/vllm-project/vllm/pull/71369) `[Scheduler] Add --pure-prefill-steps (prefill-only and decode-only steps)` |  | ? | - |
| P0 | [#71370](https://github.com/vllm-project/vllm/issues/71370) `[Bug]: `moeTopK` in `topk_softmax_kernels.cu` silently routes to expert 0 when `prob + bias <= -1.0f`` | bug,risk | ? | - |
| - | [#71371](https://github.com/vllm-project/vllm/pull/71371) `[Bugfix][Frontend] Preserve explicit system input items across previous_response_id` | bug | ? | - |
| - | [#71372](https://github.com/vllm-project/vllm/pull/71372) `[Bugfix][Recipes] Preserve long dotted list-append flags in config converter` | bug,infra | ? | - |
| - | [#71373](https://github.com/vllm-project/vllm/issues/71373) `[Performance]: Optimise Inkling 2 local decode attention on Jetson AGX Orin (SM87)` | perf | ? | - |
| - | [#71374](https://github.com/vllm-project/vllm/pull/71374) `[ROCm] Add gfx90a Triton paged MQA-logits for the sparse indexer` | rocm | ? | - |
| - | [#71375](https://github.com/vllm-project/vllm/pull/71375) `[Test] Restore torch default dtype/device after each kernels/attention test` | perf | ? | - |
| - | [#71376](https://github.com/vllm-project/vllm/pull/71376) `[Test] Give the DSv4 FlashInfer sparse test's wo_a stub grouped_forward` | nvidia | ? | - |
| - | [#71377](https://github.com/vllm-project/vllm/pull/71377) `[Perf][Kernel] Fuse Mixer2RMSNormGated with Triton kernel for n_groups > 1` | perf,rocm | ? | - |
| - | [#71378](https://github.com/vllm-project/vllm/issues/71378) `[Bug]: Default VLLM_MAX_STOP_STRINGS=4 rejects standard lm-evaluation-harness tasks on the offline path` |  | ? | - |
| - | [#71379](https://github.com/vllm-project/vllm/pull/71379) `[Spec Decode] SoloSpec: self-speculative decoding with a trained draft adapter (Model Runner V2)` | infra,nvidia | ? | - |
| - | [#71380](https://github.com/vllm-project/vllm/pull/71380) `[Bugfix] Raise the default VLLM_MAX_STOP_STRINGS to 8` | bug | ? | - |
| - | [#71381](https://github.com/vllm-project/vllm/pull/71381) `[Bugfix][Responses] Accept MCP tools without a description` | bug | ? | - |
| - | [#71382](https://github.com/vllm-project/vllm/pull/71382) `[Spec Decode] SoloSpec: LiLiCorr correlator as a draft head` | infra,nvidia | ? | - |
| - | [#71383](https://github.com/vllm-project/vllm/issues/71383) `[Bug]: Parser-engine and k2_horizon tool parsers type `$ref` argument schemas as strings, serializing typed JS` |  | ? | - |
| - | [#71385](https://github.com/vllm-project/vllm/pull/71385) `[Bugfix][Tool Parser] Resolve local `$ref` in tool schemas for argument typing` | bug | ? | - |
| P0 | [#71386](https://github.com/vllm-project/vllm/pull/71386) `[Bugfix][Kernel] Start moeTopK's arg-max below any biased score` | bug,perf | main | - |
| - | [#71387](https://github.com/vllm-project/vllm/pull/71387) `[Bugfix][Frontend] Example tool templates: handle tools without a description` | bug | ? | - |
| - | [#71388](https://github.com/vllm-project/vllm/pull/71388) `[Attention][Batch Invariance] Serve the mode with FlashInfer's batch-invariant attention on Blackwell` | infra,nvidia | ? | - |
| - | [#71390](https://github.com/vllm-project/vllm/pull/71390) `[MM] Support mm_device_do_normalize for ColQwen3` |  | ? | - |
| - | [#71391](https://github.com/vllm-project/vllm/pull/71391) `[Spec Decode] SoloSpec: tree drafting with the TreeFlash tree head` | infra,nvidia | ? | - |
| - | [#71392](https://github.com/vllm-project/vllm/issues/71392) `[Bug]: Gemma 4 tool parser silently drops or corrupts arguments on malformed key syntax` | bug,risk | ? | - |
| - | [#71393](https://github.com/vllm-project/vllm/issues/71393) `[Bug]: /v1/completions with echo=true returns HTTP 500 on encoder-decoder models` | bug | ? | - |
| - | [#71394](https://github.com/vllm-project/vllm/issues/71394) `gemma4_unified w4a16 checkpoint fails to load: Expected hidden_size to be 3840, but found: 256` | bug,quant | ? | - |
| - | [#71395](https://github.com/vllm-project/vllm/pull/71395) `[KV Connector][Mooncake] Support multi-producer PiecePut to consolidate TP-sharded Store keys` |  | ? | - |
| P0 | [#71396](https://github.com/vllm-project/vllm/pull/71396) `[ROCm][Inkling] Faster rel-attention for MTP verify, long prefill and mixed steps` | perf,rocm | main | - |
| - | [#71397](https://github.com/vllm-project/vllm/pull/71397) `[Bugfix][Parser] Gemma4: strip ASCII quotes from tool argument keys` | bug | ? | - |
| - | [#71398](https://github.com/vllm-project/vllm/pull/71398) `[ROCm][Bugfix] Stop probing Mooncake EP on ROCm and shorten optional-import warnings` | bug,rocm | ? | - |
| - | [#71399](https://github.com/vllm-project/vllm/pull/71399) `[Performance][DP] FULL-graph mixed bubble-prefill with auto DP-bubble scheduler and MTP parity` | nvidia,perf | ? | - |
| - | [#71400](https://github.com/vllm-project/vllm/pull/71400) `[CI/Build] Keep torch nightly's NCCL in PYTORCH_NIGHTLY=1 images` | infra,nvidia | ? | - |
| P0 | [#71401](https://github.com/vllm-project/vllm/pull/71401) `[Bugfix][Kernel] Order NaN logits in the per-row top-k insertion sort` | bug,perf,risk | main | - |
| P1 | [#71402](https://github.com/vllm-project/vllm/pull/71402) `[ROCm][Perf] Add quantized FlyDSL all-reduce for large eager TP collectives` | perf,quant,rocm | main | - |
| - | [#71403](https://github.com/vllm-project/vllm/issues/71403) `[Feature][Rust Frontend]: Extract shared frontend CLI args into a reusable library crate (e.g. vllm-frontend-a` |  | ? | - |
| - | [#71404](https://github.com/vllm-project/vllm/pull/71404) `[Bugfix][Benchmark] Read indented JSON in Rust benchmark comparisons` | bug,perf | ? | - |
| - | [#71405](https://github.com/vllm-project/vllm/pull/71405) `[Bugfix] Reject unsupported reduce ops in StatelessProcessGroup.all_reduce` | bug | ? | - |
| - | [#71406](https://github.com/vllm-project/vllm/pull/71406) `[Bugfix][Parser] Accept JSON object arguments in the MiMo tool parser` | bug | ? | - |
| - | [#71408](https://github.com/vllm-project/vllm/pull/71408) `[Bugfix][Frontend] Fix echo for text-only prompts on encoder-decoder …` | bug | ? | - |
| - | [#71409](https://github.com/vllm-project/vllm/pull/71409) `[Feature][KV Offload][ROCm] Add hipFile backend to FSOffloadingSpec` | rocm | ? | - |
| - | [#71410](https://github.com/vllm-project/vllm/pull/71410) `[Bugfix][MoE] Do not select BF16-only MoE kernels for float16 models` | bug,nvidia,perf | ? | - |
| - | [#71411](https://github.com/vllm-project/vllm/pull/71411) `[Bugfix] Match the logprob string of the token that starts the output text` | bug | ? | - |
| - | [#71412](https://github.com/vllm-project/vllm/pull/71412) `[Distributed] Bounded communicator abort for weight-transfer re-init and failed updates` |  | ? | - |
| - | [#71413](https://github.com/vllm-project/vllm/issues/71413) `[Bug]: CPU EC connector with NIXL: late completion notifications or ACKs can promote another image's embedding` |  | ? | - |
| P1 | [#71414](https://github.com/vllm-project/vllm/pull/71414) `[ROCm][Perf][DSv4] Shard the decode indexer rows across TP ranks` | infra,perf,rocm | main | - |
| - | [#71415](https://github.com/vllm-project/vllm/pull/71415) `[Bugfix][Attention] MLA on SM100: do not select trtllm-gen backends for float16` | bug,nvidia | ? | - |
| - | [#71416](https://github.com/vllm-project/vllm/pull/71416) `[Bugfix][Spec Decode] Build FULL-replay draft metadata for the captured max_seq_len` | bug,infra | ? | - |
| - | [#71422](https://github.com/vllm-project/vllm/pull/71422) `[Bugfix][Metrics] Skip external cache stats for skipped lookups` | bug,perf | ? | - |
| P1 | [#71424](https://github.com/vllm-project/vllm/pull/71424) `[Bugfix][RL] Fix direct reload for compressed-tensors FP8 MoE with static input scales` | bug,quant | main | - |
| - | [#71425](https://github.com/vllm-project/vllm/pull/71425) `[Spec Decode] Build LiLiCorr inference buffers in the post-load hook` | infra | ? | - |
| - | [#71426](https://github.com/vllm-project/vllm/pull/71426) `[Bugfix][P/D] NIXL: read the remote prefill once for n > 1 requests` | bug | ? | - |
| - | [#71427](https://github.com/vllm-project/vllm/issues/71427) `[RFC]: Allocate per-loop KV cache by each request's loop count` | perf,quant | ? | - |
| P0 | [#71428](https://github.com/vllm-project/vllm/pull/71428) `[ROCm][Perf] RoPE + KV-cache fusion: match the AITER per-tensor Q quant` | perf,quant,rocm | main | - |
| - | [#71429](https://github.com/vllm-project/vllm/issues/71429) `[Bug]: PyNccl grouped send/recv (all_to_all_single, batch-sharded sampling) raises "NCCL operation in progress` | nvidia,rocm | ? | - |
| - | [#71430](https://github.com/vllm-project/vllm/issues/71430) `[RFC]: [CPU] Inkling 2 Mini on Xeon (AMX): is an inkling2/cpu/ backend wanted, and what first?` | quant | ? | - |
| - | [#71431](https://github.com/vllm-project/vllm/pull/71431) `[Refactor][MoE] Use FlashInfer's public expert-weight accessor` | nvidia | ? | - |
| - | [#71432](https://github.com/vllm-project/vllm/pull/71432) `[Core][KV Connector] Support KV connectors with external_launcher data parallelism` |  | ? | - |
| - | [#71433](https://github.com/vllm-project/vllm/pull/71433) `[Bugfix][Rust Frontend] Match Nemotron video pruning reservations` | bug | ? | - |
| P1 | [#71434](https://github.com/vllm-project/vllm/pull/71434) `[Recipe][ROCm] Add Llama-3.1-405B-Instruct MXFP4 on MI355X with INT4 QuickReduce` | infra,quant,rocm | main | - |
| - | [#71435](https://github.com/vllm-project/vllm/pull/71435) `[Perf][Model] Inkling 2: one-launch MoE routing on SM86` | perf | ? | - |
| - | [#71436](https://github.com/vllm-project/vllm/pull/71436) `Add modular variant of AITER triton moe a4w4 backend` | quant,rocm | ? | - |
| - | [#71437](https://github.com/vllm-project/vllm/pull/71437) `[Bugfix][Tool Parser][Rust Frontend] Gemma4: fix quoted tool argument keys and string values` | bug | ? | - |
| - | [#71438](https://github.com/vllm-project/vllm/pull/71438) `[RL][Weight Transfer] Release a finished split tensor before allocating the next` | infra | ? | - |
| - | [#71439](https://github.com/vllm-project/vllm/pull/71439) `[LoRA][MoE] Drop the unused lora_base_layer_prefix from RoutedExperts` |  | ? | - |
| - | [#71440](https://github.com/vllm-project/vllm/issues/71440) `[Bug]: Garbage output after the GPU sits idle on RTX PRO 4500 Blackwell (sm_120), with enforce_eager; only a p` | nvidia,risk | ? | - |
| - | [#71441](https://github.com/vllm-project/vllm/pull/71441) `[Bugfix] Fix mimo parser dropping JSON-object tool arguments` | bug | ? | - |
| - | [#71443](https://github.com/vllm-project/vllm/issues/71443) `Weight-checker verdict lacks candidate/update identity; stale verdict can be reused` |  | ? | - |
| - | [#71444](https://github.com/vllm-project/vllm/pull/71444) `[Build] Make SM107-only builds work on Rubin` | infra,nvidia | ? | - |
| P1 | [#71445](https://github.com/vllm-project/vllm/pull/71445) `[BugFix][Model] Honor the quantization config for the Qwen3Next shared_expert_gate` | bug,quant | main | - |
| - | [#71446](https://github.com/vllm-project/vllm/pull/71446) `[Frontend] Restore initialized snapshots onto another GPU` |  | ? | - |
| - | [#71447](https://github.com/vllm-project/vllm/pull/71447) `[LoRA] Look up hand-rolled loader params by checkpoint name` |  | ? | - |
| - | [#71448](https://github.com/vllm-project/vllm/pull/71448) `[CI] Add daily Trivy container CVE scanning workflow (SARIF)` | infra | ? | - |
| - | [#71449](https://github.com/vllm-project/vllm/pull/71449) `[CI] Bake hash-locked cmake into CPU test image and re-enable cpu-params-env-tokenizers-parser` | infra | ? | - |
| - | [#71450](https://github.com/vllm-project/vllm/pull/71450) `[CI] Add initial optional nightly B300 FP4 + attention smoke step` | infra,quant | ? | - |
| - | [#71452](https://github.com/vllm-project/vllm/pull/71452) `[CI] Fix top Buildkite shard stragglers (E2E Scheduling, DFlash, Mamba, MTP)` | bug,infra | ? | - |
| - | [#71453](https://github.com/vllm-project/vllm/pull/71453) `[Build] Pin CUTLASS 4.8.1 and enable native SM107 kernels` | infra,nvidia,perf | ? | - |
| - | [#71454](https://github.com/vllm-project/vllm/pull/71454) `[Bugfix][Ray] Forward platform additional_env_vars to engine actors` | bug | ? | - |
| - | [#71455](https://github.com/vllm-project/vllm/pull/71455) `[Kernel][MoE] Batch every per-expert MoE weight prep loop (TRT-LLM FP4/MXINT4/FP8/BF16, CUTLASS MXFP4)` | nvidia,perf,quant | ? | - |
| P1 | [#71456](https://github.com/vllm-project/vllm/pull/71456) `[ROCm][Perf][Transformers backend] Enable the RoPE + KV-cache fusion for models with standard RoPE` | perf,rocm | main | - |
| - | [#71457](https://github.com/vllm-project/vllm/pull/71457) `[XPU][CI] Add retry for flaky jobs and remove VLLM_DISABLE_COMPILE_CACHE=1` | infra,nvidia | ? | - |
| P1 | [#71458](https://github.com/vllm-project/vllm/pull/71458) `[ROCm] Fit the Muse Spark router's 257-1024 token tile in LDS on Triton 3.9 for ROCm 10.2` | rocm | main | - |
| - | [#71460](https://github.com/vllm-project/vllm/pull/71460) `[FT][ROCm] Classify GPU faults and report unrecoverable ones as dead (CUDA and ROCm)` | nvidia,rocm | ? | - |
| - | [#71461](https://github.com/vllm-project/vllm/pull/71461) `[Bugfix] Make MLA absorbed-BMM operands contiguous on SM12x` | bug | ? | - |
| - | [#71462](https://github.com/vllm-project/vllm/issues/71462) `[RFC]: Shared `mm_device_do_resize`: image resize + patchify on GPU` |  | ? | - |
| P1 | [#71463](https://github.com/vllm-project/vllm/pull/71463) `[Bugfix][Kernel] Prevent int32 overflow in per_token_group_quant_8bit_kernel` | bug,perf,quant,risk | main | - |
| - | [#71464](https://github.com/vllm-project/vllm/pull/71464) `[Bugfix][Tokenizers] Raise ValueError on malformed message-level tools and content in DeepSeek encoders` | bug | ? | - |
| - | [#71465](https://github.com/vllm-project/vllm/issues/71465) `Ripple-65B-Preview [Docs] Feedback for `/en/latest/design/plugin_system/`` |  | ? | - |
| - | [#71466](https://github.com/vllm-project/vllm/pull/71466) `[Core] Add parallelism groups for per-layer TP, PCP and DCP sizes` | nvidia,perf,rocm | ? | - |
| - | [#71467](https://github.com/vllm-project/vllm/pull/71467) `[KV Transfer] Validate Mamba state layouts in Mooncake handshakes` |  | ? | - |
| - | [#71468](https://github.com/vllm-project/vllm/pull/71468) `[Bugfix][Model] GLM-5-Next: implement compute_logits_local for batch-sharded sampling` | bug | ? | - |
| - | [#71469](https://github.com/vllm-project/vllm/pull/71469) `[Kimi-Linear/K3][XPU] Isolate Kimi implementations from ROCm` | infra,nvidia,rocm | ? | - |
| - | [#71470](https://github.com/vllm-project/vllm/pull/71470) `[CI][ROCm] Use amd-smi instead of rocm-smi in CI scripts and collect_env` | infra,rocm | ? | - |
| - | [#71471](https://github.com/vllm-project/vllm/pull/71471) `[RL][Model Loader] Direct reload of online quantization by default` | quant | ? | - |
| - | [#71472](https://github.com/vllm-project/vllm/pull/71472) `[MoE] Fuse tanh-GELU/SiLU activation with per-token FP8 quantize in the FP8 experts (1.03x)` | nvidia,perf,quant | ? | - |
| - | [#71474](https://github.com/vllm-project/vllm/pull/71474) `[Bugfix][EPLB] Load weight updates into the experts' current EPLB slots` | bug,infra | ? | - |
| - | [#71475](https://github.com/vllm-project/vllm/pull/71475) `[XPU][UT] Tolerate top-k near-ties in test_fp32_cache_state` | nvidia | ? | - |
| P1 | [#71476](https://github.com/vllm-project/vllm/pull/71476) `[Bugfix][OOT] Route FusedRMSNormGated to its Triton kernel on out-of-tree platforms` | bug,perf,rocm | main | - |
| - | [#71477](https://github.com/vllm-project/vllm/pull/71477) `[Rust Frontend] Align HTTP startup with Python` |  | ? | - |
| - | [#71478](https://github.com/vllm-project/vllm/pull/71478) `[Perf][Spec Decode] Inkling 2: batch-sharded DSpark draft loop for probabilistic drafting` | perf | ? | - |
| - | [#71479](https://github.com/vllm-project/vllm/pull/71479) `[Model] Add native StartLux decisions with images, video, and wide choices` |  | ? | - |
| - | [#71480](https://github.com/vllm-project/vllm/issues/71480) `[RFC]: Consolidate SM120 Fused-MoE Backend Defaults (RTX 5090 & RTX PRO 6000 Benchmark Matrix)` | nvidia,perf,quant | ? | - |
| - | [#71482](https://github.com/vllm-project/vllm/pull/71482) `[Bugfix][Parser] Preserve streamed prefix during schema arg coercion` | bug | ? | - |
| - | [#71484](https://github.com/vllm-project/vllm/pull/71484) `[MM] Support encoder CUDA graph for DiffusionGemma` | nvidia,perf | ? | - |
| - | [#71485](https://github.com/vllm-project/vllm/pull/71485) `[Perf][ROCm][Attention] Cap wide-head decode tiles on gfx1101` | perf,rocm | ? | - |
| - | [#71486](https://github.com/vllm-project/vllm/issues/71486) `[Performance]: Breakable CUDA graphs cost Gemma-2-9B ~18% prefill / ~15% decode under VLLM_BATCH_INVARIANT=1 (` | nvidia,perf | ? | - |
| - | [#71487](https://github.com/vllm-project/vllm/issues/71487) `[Performance]: Batch-invariant matmul on A100 (SM 8.0) has no tuned or generic config; decode 2-3x slower than` | perf | ? | - |
| - | [#71488](https://github.com/vllm-project/vllm/pull/71488) `[Bugfix] Load Pixtral HF projector weights and undo vision Q/K RoPE permutation` | bug | ? | - |
| - | [#71489](https://github.com/vllm-project/vllm/pull/71489) `[Bugfix][Kernel] Use GPU-scope release store to unlock Marlin Split-K atomic-add slices` | bug,infra,perf,quant | ? | - |
| - | [#71490](https://github.com/vllm-project/vllm/pull/71490) `[Perf][V1] Avoid filling ones tensor in single-token sampler count kernel` | perf | ? | - |
| - | [#71493](https://github.com/vllm-project/vllm/pull/71493) `[Perf][KV Offload] Build offload keys on demand` | infra,perf | ? | - |
| - | [#71494](https://github.com/vllm-project/vllm/issues/71494) `[Bug]: FlashInfer metadata builder: paged_kv_indptr staging buffer can be overwritten by the next step while i` | bug,nvidia | ? | - |
| - | [#71495](https://github.com/vllm-project/vllm/pull/71495) `[Perf][SpecDecode][Mamba] Avoid CPU-GPU syncs in the mixed spec-decode branch of GDNAttentionMetadataBuilder.b` | infra,perf | ? | - |
| - | [#71497](https://github.com/vllm-project/vllm/pull/71497) `[Bugfix][EC] Stop the idle ECMooncake control client from busy-polling` | bug | ? | - |
| - | [#71499](https://github.com/vllm-project/vllm/issues/71499) `[Bug]:  Greedy output diverges when a batch mixes `repetition_penalty` and `n>1` and a later request joins` | bug | ? | - |
| - | [#71500](https://github.com/vllm-project/vllm/issues/71500) `[Feature]: Add support for Tencent OmniEVIE-4B multimodal multi-vector embedding model` |  | ? | - |
| - | [#71501](https://github.com/vllm-project/vllm/pull/71501) `[Frontend] Replace `VLLM_SKIP_MODEL_NAME_VALIDATION` with `--skip-model-name-validation`` |  | ? | - |
| - | [#71502](https://github.com/vllm-project/vllm/pull/71502) `[Stacked on #69097][Frontend][DeepSeek-V4.1] Use the prefix token cache in the DeepSeek-V4.1 renderer` | infra,perf,rocm | ? | - |
| P0 | [#71503](https://github.com/vllm-project/vllm/issues/71503) `[Performance][ROCm] CDNA ranks ROCM_ATTN first for models with sliding-window layers, where it runs the Triton` | perf,quant,rocm | ? | - |
| - | [#71504](https://github.com/vllm-project/vllm/pull/71504) `[CI] Fix B200 nightly MoE evals: NVSHMEM env for DeepEP-LL and DeepSeek-V4-Flash startup wait` | bug,infra,nvidia | ? | - |
| P1 | [#71505](https://github.com/vllm-project/vllm/pull/71505) `[ROCm][Perf][DSv4.1] Mono: tuned TP4 decode layer with tag-free peer exchange and a shorter pre-MoE chain` | bug,perf,rocm | main | - |
| - | [#71506](https://github.com/vllm-project/vllm/issues/71506) `[Bug]: RayExecutorV2 leaks workers on init failure and triggers Ray auto-init / ActorHandleNotFoundError on di` |  | ? | - |
| - | [#71507](https://github.com/vllm-project/vllm/pull/71507) `[Bugfix][Ray] Clean up RayExecutorV2 on init failure and guard disconnected shutdown` | bug | ? | - |
| - | [#71509](https://github.com/vllm-project/vllm/issues/71509) `[Feature]: [RFC]: UMBP framework observability roadmap` |  | ? | - |
| - | [#71510](https://github.com/vllm-project/vllm/pull/71510) `[Core][Bugfix] Throttle prefills only for decodes that still need a step` | bug | ? | - |
| - | [#71511](https://github.com/vllm-project/vllm/pull/71511) `[Bugfix][Parser] Honor tool_choice="none" when the stream ends inside a tool call` | bug | ? | - |
| - | [#71512](https://github.com/vllm-project/vllm/pull/71512) `[P/D] Reference proxies: reuse P's prompt token ids on D` | infra | ? | - |
| - | [#71514](https://github.com/vllm-project/vllm/issues/71514) `[Doc]: Suffix decoding guidance for high-fertility scripts (e.g. Indian languages)` |  | ? | - |
| - | [#71515](https://github.com/vllm-project/vllm/issues/71515) `[Feature]: Warn when an EAGLE-3 draft vocabulary cannot draft the served language` |  | ? | - |
| - | [#71516](https://github.com/vllm-project/vllm/issues/71516) `[RFC]: Should hybrid KV cache groups share capacity at different physical page sizes?` | perf | ? | - |
| - | [#71517](https://github.com/vllm-project/vllm/pull/71517) `[UT][XPU] Make oneDNN deterministic in test_pp_equivalence` | nvidia | ? | - |
| - | [#71518](https://github.com/vllm-project/vllm/pull/71518) `[Bugfix][PCP][Spec Decode] Enable draft prefill CUDA graphs under PCP` | bug,nvidia | ? | - |
| - | [#71519](https://github.com/vllm-project/vllm/pull/71519) `[Rust Frontend] Resolve Hub model files per file over partial HF caches` |  | ? | - |
| - | [#71521](https://github.com/vllm-project/vllm/issues/71521) `[Bug]: `get_device_attribute` in `csrc/cuda_utils_kernels.cu` caches only the first call in a single `static i` | bug,rocm | ? | - |
| - | [#71522](https://github.com/vllm-project/vllm/pull/71522) `[Bugfix][Frontend] Report usage in verbose transcription responses` | bug | ? | - |
| - | [#71523](https://github.com/vllm-project/vllm/pull/71523) `[Bugfix] Fix get_device_attribute returning stale cached values` | bug,nvidia | ? | - |
| - | [#71526](https://github.com/vllm-project/vllm/pull/71526) `[Bugfix] Respect reasoning effort when enable_thinking is null or "auto"` | bug | ? | - |
| - | [#71528](https://github.com/vllm-project/vllm/pull/71528) `[Perf][Sampler] Keep seeded batches on FlashInfer with per-row seed/offset` | nvidia,perf | ? | - |
| - | [#71529](https://github.com/vllm-project/vllm/pull/71529) `[Bugfix][Benchmark] Skip SSE ping comments in the audio request paths` | bug,perf | ? | - |
| - | [#71530](https://github.com/vllm-project/vllm/pull/71530) `[HiSparse][HY4 Flash] Fix fp8_ds_mla KV cache with HiSparse` | bug,infra,perf | ? | - |
| P1 | [#71531](https://github.com/vllm-project/vllm/issues/71531) `[RFC]: GQA-aware per-channel int4 KV-cache decode kernel to close the int4-vs-bf16 decode gap (measured 3.3-3.` | perf,quant,rocm | ? | - |
| - | [#71532](https://github.com/vllm-project/vllm/pull/71532) `[Doc] Suffix decoding: guidance for high-fertility scripts` |  | ? | - |
| - | [#71534](https://github.com/vllm-project/vllm/pull/71534) `[CI][Rust Frontend] Run more Python server tests against the Rust frontend` | infra | ? | - |
| - | [#71536](https://github.com/vllm-project/vllm/pull/71536) `[Bugfix][Benchmark] Honor --logprobs in the Python chat benchmark` | bug,perf | ? | - |
| - | [#71537](https://github.com/vllm-project/vllm/issues/71537) `[RFC]: Pad unaligned vision MLP intermediate sizes for faster BF16 inference` | perf,quant | ? | - |
| - | [#71539](https://github.com/vllm-project/vllm/issues/71539) `[Bug]: Mooncake connector applies one kernel-block split ratio to every KV cache group` | perf | ? | - |
| - | [#71540](https://github.com/vllm-project/vllm/pull/71540) `[Bugfix][Model] Track Nemotron Shortcut expert refits` | bug | ? | - |
| - | [#71541](https://github.com/vllm-project/vllm/pull/71541) `[Bugfix][Model] Preserve Nemotron Shortcut MXFP8 scale addresses` | bug,nvidia,quant | ? | - |
| - | [#71542](https://github.com/vllm-project/vllm/pull/71542) `[Bugfix][Model Loader] Allow draft-only reloads with shared weights` | bug | ? | - |
| - | [#71543](https://github.com/vllm-project/vllm/pull/71543) `[Perf] Fold RMSNorm scale into dynamic per-token FP8 quant` | perf,quant | ? | - |
| - | [#71544](https://github.com/vllm-project/vllm/pull/71544) `[Core][V2] Prefill lane: prefill long prompts concurrently with decode` | perf | ? | - |
| - | [#71545](https://github.com/vllm-project/vllm/issues/71545) `[RFC]: [NIXL Push] Let the producer cover a slow or failed decode-side Store read` |  | ? | - |
| - | [#71546](https://github.com/vllm-project/vllm/pull/71546) `[Bugfix][Model] Allow bucketed Nemotron Shortcut sparse refits` | bug | ? | - |
| - | [#71547](https://github.com/vllm-project/vllm/pull/71547) `[Bugfix][EC] Count load completion reports from every Ray rank` | bug | ? | - |
| - | [#71548](https://github.com/vllm-project/vllm/pull/71548) `[Bugfix][EC] Skip or fall back when one encoding exceeds the CPU region` | bug | ? | - |
| - | [#71549](https://github.com/vllm-project/vllm/pull/71549) `[Bugfix][EC] Validate ec_cpu_bytes before creating the EC region` | bug | ? | - |
| - | [#71550](https://github.com/vllm-project/vllm/pull/71550) `[Misc][EC] Log the cudaHostUnregister error code` | nvidia | ? | - |
| - | [#71551](https://github.com/vllm-project/vllm/pull/71551) `[Docs][EC] Fix stale protocol version, ack timeout, and block sizing` | bug | ? | - |
| - | [#71552](https://github.com/vllm-project/vllm/pull/71552) `[Feature][PCP] Enable multimodal PCP for Kimi-VL and Kimi-K2.5/K2.6` |  | ? | - |
| - | [#71553](https://github.com/vllm-project/vllm/issues/71553) `[RFC]: Prefill lane: prefill long prompts concurrently with decode` |  | ? | - |
| - | [#71554](https://github.com/vllm-project/vllm/pull/71554) `[ROCm][Perf] Quantized TP all-reduce over RCCL for multi-root-complex PCIe boxes` | infra,nvidia,perf,quant,rocm | ? | - |
| - | [#71555](https://github.com/vllm-project/vllm/pull/71555) `[Feature][Model] Add ordered Nemotron Shortcut expert sums` | nvidia | ? | - |
| - | [#71556](https://github.com/vllm-project/vllm/pull/71556) `[KV Offload] Support divergent local hybrid hits in the offloading connector` |  | ? | - |
| - | [#71557](https://github.com/vllm-project/vllm/pull/71557) `[BugFix][ROCm] Rename gfx1151 int4 MoE config to match its device name` | bug,quant,rocm | ? | - |
| - | [#71558](https://github.com/vllm-project/vllm/pull/71558) `[Spec Decode][DSv4.1] Run DeepSeek-V4.1 DFly2 on SM100` | infra,nvidia | ? | - |
| - | [#71559](https://github.com/vllm-project/vllm/pull/71559) `[XPU] Enable oneCCL SYCL tmp buffer by default` | nvidia | ? | - |
| - | [#71561](https://github.com/vllm-project/vllm/pull/71561) `[Bugfix][Multimodal] Qwen3-VL dummy video and GLM4.1V test: count padded frames in the transformers video budg` | bug | ? | - |
| - | [#71562](https://github.com/vllm-project/vllm/pull/71562) `[Security] Bound Python HTTP method labels in Prometheus metrics` |  | ? | - |
| - | [#71563](https://github.com/vllm-project/vllm/pull/71563) `[Security] Bound synchronous media redirect reads` |  | ? | - |
| - | [#71564](https://github.com/vllm-project/vllm/pull/71564) `[Perf][MoE] Stage host expert shards through one device buffer in DeepGemmMegaMoEExperts` | perf | ? | - |
| - | [#71565](https://github.com/vllm-project/vllm/pull/71565) `[Perf][Model Loader] Enable direct weight reload by default in VLLM_RELOAD_MODE=auto` | perf | ? | - |
| - | [#71567](https://github.com/vllm-project/vllm/pull/71567) `[Feature][RL][SpecDecode] Add reload_draft_weights worker RPC for independent draft model reload` |  | ? | - |
| - | [#71569](https://github.com/vllm-project/vllm/pull/71569) `[Bugfix][MoE] Retire CuMem pools during localized NVFP4 loading` | bug,quant | ? | - |
| - | [#71571](https://github.com/vllm-project/vllm/pull/71571) `[Spec Decode][PCP] Support DFlash and DFlash2 with PCP` |  | ? | - |
| P1 | [#71572](https://github.com/vllm-project/vllm/pull/71572) `[ROCm][DSv4.1] Warm up the MXFP4 indexer's MQA-logits launches at startup` | quant,rocm | main | - |
| - | [#71573](https://github.com/vllm-project/vllm/pull/71573) `[KV Connector] Reuse decoder-prefetched KV blocks in NIXL Push` |  | ? | - |
| - | [#71574](https://github.com/vllm-project/vllm/pull/71574) `[Doc] Add openSUSE instructions for CPU builds` | nvidia | ? | - |
| - | [#71575](https://github.com/vllm-project/vllm/pull/71575) `[Perf][MRV2] Fuse sampling and speculative output writeback via UVA` | perf | ? | - |
| - | [#71576](https://github.com/vllm-project/vllm/pull/71576) `[Perf][MRV2] Use UVA writeback for speculative draft tokens in DraftTokensHandler` | perf | ? | - |
| - | [#71580](https://github.com/vllm-project/vllm/pull/71580) `[Perf] One-pass Triton kernel for final-logit softcapping` | infra,perf,rocm | ? | - |
| - | [#71581](https://github.com/vllm-project/vllm/pull/71581) `[ROCm][Perf][DSv4.1] DSpark context KV: one stacked WKV GEMM and a KV-only insert` | infra,perf,rocm | ? | - |
| - | [#71582](https://github.com/vllm-project/vllm/pull/71582) `[Security] Validate DeepSeek V4 hash expert IDs on NVIDIA` | nvidia | ? | - |
| - | [#71583](https://github.com/vllm-project/vllm/pull/71583) `[Core] Send step outputs before deferred structured-output sampling` |  | ? | - |
| - | [#71584](https://github.com/vllm-project/vllm/pull/71584) `[Docs] Fix ExampleConnector link in disaggregated prefill guide` | bug | ? | - |
| - | [#71585](https://github.com/vllm-project/vllm/pull/71585) `[Doc] Fix KernelConfig link in llm-compressor FP8 docs` | bug,perf,quant | ? | - |
| - | [#71586](https://github.com/vllm-project/vllm/pull/71586) `[ROCm][Perf] Muse Spark: AITER MegaMoE for token-sharded prefill` | perf,rocm | ? | - |
| - | [#71587](https://github.com/vllm-project/vllm/pull/71587) `[Bugfix][Benchmark] Wake idle probe when the serving benchmark finishes` | bug,perf | ? | - |
| - | [#71588](https://github.com/vllm-project/vllm/issues/71588) `[Bug]: Inkling 2 HummingNVFP4Experts.bmm passes tile-padded plan.rows as valid_shape_m instead of routed rows` | bug,quant | ? | - |
| - | [#71589](https://github.com/vllm-project/vllm/pull/71589) `[Bugfix][Model] Pass routed rows as valid_shape_m in Humming NVFP4 experts` | bug,quant | ? | - |
| - | [#71590](https://github.com/vllm-project/vllm/issues/71590) `[Feature]: Option to release the model weights in checkpoint prepare` | infra | ? | - |
| P1 | [#71591](https://github.com/vllm-project/vllm/pull/71591) `[Bugfix] Cap torch's caching allocator beside a non-extensible KV cache` | bug,perf | main | - |
| - | [#71592](https://github.com/vllm-project/vllm/pull/71592) `[Model] Remove Kolibri 1 in favor of an out-of-tree plugin` |  | ? | - |
| - | [#71593](https://github.com/vllm-project/vllm/pull/71593) `[CI] Require schemathesis 4.27.5 so the schema test keeps streamed line separators in one SSE event` | infra | ? | - |
| - | [#71594](https://github.com/vllm-project/vllm/pull/71594) `[ROCm][DSv4.1] Warm up the MXFP4 indexer's aiter top-k at startup` | quant,rocm | ? | - |
| - | [#71598](https://github.com/vllm-project/vllm/pull/71598) `[Bugfix][Responses] Validate the code interpreter tool arguments` | bug | ? | - |
| - | [#71599](https://github.com/vllm-project/vllm/pull/71599) `[Rust Frontend][gRPC] Let the worker match stop strings for GrpcLlm` |  | ? | - |
| - | [#71600](https://github.com/vllm-project/vllm/issues/71600) `[Security] Request remediation and release timeline for 26 Snyk findings in vLLM 0.34.0` | bug,infra | ? | - |
| - | [#71602](https://github.com/vllm-project/vllm/pull/71602) `[Benchmark] Save per-request speculative decoding counts in bench serve` | perf | ? | - |
| - | [#71603](https://github.com/vllm-project/vllm/pull/71603) `[Bugfix][Hy4] Fix PP buffer slicing for M-RoPE positions` | bug | ? | - |
| - | [#71604](https://github.com/vllm-project/vllm/pull/71604) `[Bugfix][KV Transfer] Fix external-LB NUMA placement and push registration hold` | bug | ? | - |
| - | [#71605](https://github.com/vllm-project/vllm/pull/71605) `[Core][Mamba] Protect a running request's resume state from LRU eviction` | perf | ? | - |
| - | [#71606](https://github.com/vllm-project/vllm/pull/71606) `[Rust Frontend] Prefix-affinity policy for the DP load balancer` |  | ? | - |
| - | [#71607](https://github.com/vllm-project/vllm/pull/71607) `[CI][XPU] Make DSpark native ops deterministic` | infra,nvidia | ? | - |
| - | [#71609](https://github.com/vllm-project/vllm/pull/71609) `[Bugfix] Fix get_device_attribute returning stale cached values` | bug,nvidia | ? | - |
| - | [#71610](https://github.com/vllm-project/vllm/issues/71610) `[Bug]: Qwen3.5 next-token logprobs vary with prefill chunking when FlashInfer GDN CP is enabled` | bug,nvidia | ? | - |
| - | [#71611](https://github.com/vllm-project/vllm/pull/71611) `[Observability] Capture async worker stalls in the watchdog` | nvidia | ? | - |
| - | [#71612](https://github.com/vllm-project/vllm/pull/71612) `[MM] Support mm_device_do_normalize for DeepSeek-OCR` |  | ? | - |
| - | [#71614](https://github.com/vllm-project/vllm/pull/71614) `[P/D] NIXL: n > 1 follow-ups (DP routing, heartbeats, async loads)` |  | ? | - |
| - | [#71616](https://github.com/vllm-project/vllm/pull/71616) `[Model] Add OmniEVIE-4B support` |  | ? | - |
| - | [#71617](https://github.com/vllm-project/vllm/pull/71617) `[Core][Mamba] Two-slot speculative state for layers with a replay verify` | perf | ? | - |
| - | [#71618](https://github.com/vllm-project/vllm/pull/71618) `[Perf][Nemotron Shortcut] SDSA: decode straight from the NVFP4 K/V cache` | perf,quant | ? | - |
| - | [#71619](https://github.com/vllm-project/vllm/pull/71619) `[MoE oracle][2/N] Move generic MXFP4 weight conversion onto the experts classes` | nvidia,quant,rocm | ? | - |
| - | [#71620](https://github.com/vllm-project/vllm/pull/71620) `[XPU] Support batched MoE` | infra,nvidia | ? | - |
| - | [#71621](https://github.com/vllm-project/vllm/pull/71621) `[Bugfix][KV Connector] Reset connector-held KV caches on prefix cache reset` | bug,perf | ? | - |
| - | [#71622](https://github.com/vllm-project/vllm/pull/71622) `[Distributed] One-shot NVLink all-gather / reduce-scatter for the MoE all2all` | infra,nvidia | ? | - |
| - | [#71623](https://github.com/vllm-project/vllm/issues/71623) `[Bug]: --cpu-offload-gb no longer reduces GPU memory for an AWQ (Marlin) model (0.33.0 and 0.34.0; worked in 0` | quant | ? | - |
| - | [#71624](https://github.com/vllm-project/vllm/pull/71624) `[Rust Frontend] Forward structured outputs and stream_interval in GrpcLlm` |  | ? | - |
| - | [#71626](https://github.com/vllm-project/vllm/pull/71626) `[Perf][Kernel][Attention] Tune CUDA and Triton merge_attn_states` | nvidia,perf,rocm | ? | - |
| - | [#71627](https://github.com/vllm-project/vllm/pull/71627) `[RL][Weight Transfer] Support per-GPU CUDA IPC receive with static metadata caching` | nvidia | ? | - |
| P1 | [#71629](https://github.com/vllm-project/vllm/pull/71629) `[HiSparse][DBO] Support HiSparse with dual batch overlap` | perf | main | - |
| - | [#71630](https://github.com/vllm-project/vllm/issues/71630) `[RFC] Carry prompt block hashes in `GenerateRequest`` |  | ? | - |
| - | [#71631](https://github.com/vllm-project/vllm/pull/71631) `[Rust Frontend] Support logprobs and prompt logprobs in GrpcLlm` |  | ? | - |
| - | [#71632](https://github.com/vllm-project/vllm/issues/71632) `[RFC]: Network-cost-aware EPLB: the rearrangement gate on every platform, topology-aware migration and localit` |  | ? | - |
| - | [#71633](https://github.com/vllm-project/vllm/pull/71633) `[Scheduler] Async repair-verdict groundwork (config not enabled)` | infra | ? | - |
| - | [#71634](https://github.com/vllm-project/vllm/pull/71634) `[ROCm] Bump FA Commit for `Dockerfile.rocm_base` and `Dockerfile.rocm_base_gfx1250`` | infra,rocm | ? | - |
| - | [#71635](https://github.com/vllm-project/vllm/pull/71635) `[EPLB] Add opt-in locality-aware replica selection` |  | ? | - |
| - | [#71636](https://github.com/vllm-project/vllm/pull/71636) `[Kimi K3][Specialized decode] Faster MoE experts and tail on TP8 verify steps (opt-in)` | perf | ? | - |
| - | [#71637](https://github.com/vllm-project/vllm/pull/71637) `[MM] Support mm_device_do_normalize for dots.ocr` |  | ? | - |
| - | [#71638](https://github.com/vllm-project/vllm/issues/71638) `[RFC]: Auto-enable FlashInfer PCIe IPC all-reduce for small messages on single-node PCIe hosts with full peer ` | nvidia | ? | - |
| - | [#71639](https://github.com/vllm-project/vllm/pull/71639) `[CI/Build] Drop nixl-cu12 from CUDA 13 release images; verify KV connectors on aarch64/nightly images` | infra,nvidia | ? | - |
| - | [#71641](https://github.com/vllm-project/vllm/pull/71641) `[KV Offload] Defer native tiers until checkpoint restore` | infra | ? | - |
| P0 | [#71642](https://github.com/vllm-project/vllm/issues/71642) `[Bug]: _copy_runs_kernel takes ~42 ms per copy-on-write on hybrid models with LBNHC: _block_copy_runs splits c` |  | ? | - |
| - | [#71643](https://github.com/vllm-project/vllm/issues/71643) `[Bug]: _has_module logs a false "was found but failed to import" traceback when a parent package is not instal` |  | ? | - |
| - | [#71644](https://github.com/vllm-project/vllm/pull/71644) `[Perf] Inkling 2: warm up SM12x vision linear kernels to avoid first-image latency spikes` | perf | ? | - |
| - | [#71645](https://github.com/vllm-project/vllm/pull/71645) `[Bugfix] Do not warn in `_has_module` when a parent package is not installed` | bug | ? | - |
| - | [#71646](https://github.com/vllm-project/vllm/pull/71646) `[KV Offload][Tiering] Add Azure Blob backend to object storage tier` |  | ? | - |
| - | [#71647](https://github.com/vllm-project/vllm/issues/71647) `[RFC]: Fused gated-MLP GEMM epilogue` | perf | ? | - |
| - | [#71648](https://github.com/vllm-project/vllm/pull/71648) `[Security] Replace eval() with safe arithmetic evaluator in xLAM examples` |  | ? | - |
| - | [#71649](https://github.com/vllm-project/vllm/pull/71649) `[Security] Bound total sequences for multi-prompt completion requests` |  | ? | - |
| - | [#71650](https://github.com/vllm-project/vllm/pull/71650) `[Security] Enforce call and timeout budgets for Responses tool continuations` |  | ? | - |
| - | [#71651](https://github.com/vllm-project/vllm/issues/71651) `[Bug]: verbose_json transcriptions omit duration-based usage` |  | ? | - |
| - | [#71652](https://github.com/vllm-project/vllm/pull/71652) `[Frontend] Support bad_words, allowed_token_ids and repetition_detection in Responses API` |  | ? | - |
| - | [#71654](https://github.com/vllm-project/vllm/pull/71654) `[Rust Frontend] Support dynamic LoRA adapters in GrpcLlm` |  | ? | - |
| - | [#71655](https://github.com/vllm-project/vllm/pull/71655) `[Spec Decode][PCP] Support Eagle and Eagle3 with PCP` |  | ? | - |
| - | [#71656](https://github.com/vllm-project/vllm/pull/71656) `[Bugfix] Restore UVA CPU offloading after weight repacking` | bug | ? | - |
| - | [#71657](https://github.com/vllm-project/vllm/pull/71657) `[Bugfix][ToolParser] Deduplicate Kimi K3 tool arguments` | bug | ? | - |
| - | [#71659](https://github.com/vllm-project/vllm/pull/71659) `[Model] Add Qwen4 MoE` | infra,nvidia | ? | - |
| - | [#71660](https://github.com/vllm-project/vllm/pull/71660) `[KV Offload] Drain a finished request's unstored tail` |  | ? | - |
| - | [#71661](https://github.com/vllm-project/vllm/pull/71661) `[Bugfix][Core] Preempt loaded waiting requests when nothing is running` | bug | ? | - |
| - | [#71662](https://github.com/vllm-project/vllm/pull/71662) `[Perf] Add experimental fused Gemma4 gate/up epilogue` | perf | ? | - |
| - | [#71663](https://github.com/vllm-project/vllm/pull/71663) `[Rust Frontend] Support repetition detection over gRPC` |  | ? | - |
| - | [#71665](https://github.com/vllm-project/vllm/pull/71665) `[Bugfix][Multimodal] Cache EVS-pruned M-RoPE positions as a KV cache layer` | bug,perf | ? | - |
| - | [#71666](https://github.com/vllm-project/vllm/issues/71666) `[RFC]: Fine-grained parallelism` |  | ? | - |
| - | [#71667](https://github.com/vllm-project/vllm/pull/71667) `[Perf] DeepGEMM experts: use producer expert ends for grouped input` | perf,quant | ? | - |
| - | [#71668](https://github.com/vllm-project/vllm/pull/71668) `[RL][LoRA] Support unified HTTP LoRA weight updates via WeightTransferEngine` |  | ? | - |
| - | [#71669](https://github.com/vllm-project/vllm/pull/71669) `[RL][LoRA] Support pure-HTTP in-memory safetensors LoRA weight updates` |  | ? | - |
| - | [#71670](https://github.com/vllm-project/vllm/pull/71670) `[Model Loader] Direct reload: undo parameter renames before rerunning post-load processing` |  | ? | - |
| - | [#71671](https://github.com/vllm-project/vllm/pull/71671) `[Core][Executor] Drain all worker replies before raising in collective_rpc` |  | ? | - |
| - | [#71672](https://github.com/vllm-project/vllm/issues/71672) `[Bug]: Audio transcriptions silently ignore top-level no_repeat_ngram_size` | risk | ? | - |
| - | [#71673](https://github.com/vllm-project/vllm/pull/71673) `[Bugfix][Frontend] Honor no_repeat_ngram_size in audio transcription` | bug | ? | - |
| - | [#71674](https://github.com/vllm-project/vllm/pull/71674) `[Bugfix] Parse FlashInfer pre-release versions in the FLASHINFER_TS version gate` | bug,infra,nvidia | ? | - |
| - | [#71675](https://github.com/vllm-project/vllm/pull/71675) `[Bugfix][EC Connector] Prevent late notifs/ACKs and NIXL releases from corrupting embeddings` | bug,infra,risk | ? | - |
| - | [#71676](https://github.com/vllm-project/vllm/pull/71676) `[Frontend] Support NVDEC video decoding with bounded GPU memory` | infra | ? | - |
| - | [#71678](https://github.com/vllm-project/vllm/pull/71678) `[LoRA] Allow post-GEMM2 normalization with MoE adapters` | infra | ? | - |
| - | [#71679](https://github.com/vllm-project/vllm/pull/71679) `[Model] Experimental Ergo per-expert LoRA adapter contract` | infra,nvidia,quant | ? | - |
| - | [#71680](https://github.com/vllm-project/vllm/pull/71680) `[Spec Decode][Bugfix] Adaptive verification: admit exactly the draft budget for any confidences` | bug | ? | - |
| P1 | [#71681](https://github.com/vllm-project/vllm/pull/71681) `[ROCm][Perf][Kimi-K3.1] Per-tensor fp8 KV record (576 B) for the FlyDSL sparse MLA, and split-Q prefill` | perf,quant,rocm | k31-amd-tracking | - |
| P0 | [#71682](https://github.com/vllm-project/vllm/pull/71682) `[ROCm][Kimi-K3.1] Speed up the gfx950 FlyDSL fp8_ds sparse MLA kernels` | perf,rocm | k31-amd-tracking | - |
| - | [#71685](https://github.com/vllm-project/vllm/pull/71685) `[NIXL][PP] Allow Mamba/SSM hybrids under PP in pull mode` |  | ? | - |
| - | [#71686](https://github.com/vllm-project/vllm/pull/71686) `[Bugfix][Rust Frontend] Reject structured_outputs with a named tool_choice, like Python` | bug | ? | - |
| - | [#71687](https://github.com/vllm-project/vllm/pull/71687) `[Bugfix][Rust Frontend] Return empty chat content as "" instead of null, like Python` | bug | ? | - |
| - | [#71688](https://github.com/vllm-project/vllm/issues/71688) `[Doc]: Contributing guide test steps fail on CPU with missing tblib` |  | ? | - |
| - | [#71689](https://github.com/vllm-project/vllm/pull/71689) `[ROCm][CI] Add GPQA eval entries for gfx1151 (Strix Halo) and gfx1201 (R9700/Navi48)` | infra,rocm | ? | - |
| - | [#71690](https://github.com/vllm-project/vllm/issues/71690) `[Bug]: FlashInfer all-reduce fallback to backend=trtllm produces NaN / corrupted generations at TP=8 on B200 (` | bug,nvidia,risk | ? | - |
| - | [#71691](https://github.com/vllm-project/vllm/pull/71691) `[Determinism] Support batch-invariant Kimi-K3 / Kimi-K3.1 KDA via FlashInfer` | infra,nvidia | ? | - |
| P1 | [#71694](https://github.com/vllm-project/vllm/pull/71694) `[ROCm] Bump torch to 2.15.0+rocm10.1.0` | infra,rocm | main | - |
| - | [#71695](https://github.com/vllm-project/vllm/pull/71695) `[Model][DSv4.1] Make the SM80 and SM90 kernels opt-in and gate them` | infra,nvidia,perf | ? | - |
| - | [#71696](https://github.com/vllm-project/vllm/pull/71696) `[Perf][MoE] Bypass torch.compile for fused CUDA grouped top-k` | nvidia,perf | ? | - |
| - | [#71697](https://github.com/vllm-project/vllm/pull/71697) `[Perf][Parser] Skip Gemma4 conversions while a list or object is open` | perf | ? | - |
| - | [#71698](https://github.com/vllm-project/vllm/pull/71698) `[Bugfix][Rust Frontend] Close a DSML invoke at the block end, accept V4.1 tool_calls` | bug | ? | - |
| - | [#71699](https://github.com/vllm-project/vllm/pull/71699) `[CPU][SpecDecode] Fix triton-cpu scalar load OOB and enable Triton greedy_argmax on CPU` | bug,infra,rocm | ? | - |
| - | [#71700](https://github.com/vllm-project/vllm/pull/71700) `Pd tests` |  | ? | - |
| - | [#71701](https://github.com/vllm-project/vllm/issues/71701) `[Bug]: top-p sampling is still batch-dependent under VLLM_BATCH_INVARIANT=1 after #66792` |  | ? | - |
| - | [#71702](https://github.com/vllm-project/vllm/pull/71702) `[Docs] Include tblib in hardware-agnostic test dependencies` |  | ? | - |
| P0 | [#71703](https://github.com/vllm-project/vllm/pull/71703) `[ROCm][DSv4.1] gfx942 large-step MoE: parallel pick sort, decode steps up to 384 rows` | rocm | main | - |
| P1 | [#71704](https://github.com/vllm-project/vllm/pull/71704) `[ROCm][DSv4.1] gfx942: wide-tile routed MoE for large prefill steps (opt-in, on top of the pick-sort PR)` | infra,rocm | main | - |
| - | [#71705](https://github.com/vllm-project/vllm/pull/71705) `[ROCm][DSv4.1] tests: move the gfx942 mono and large-step tests under tests/models` | infra,rocm | ? | - |
| - | [#71706](https://github.com/vllm-project/vllm/issues/71706) `[Feature]: Support Sirocco-ASR-v1 main checkpoint (HybridAsrForConditionalGeneration)` |  | ? | - |
| - | [#71707](https://github.com/vllm-project/vllm/pull/71707) `[Model] Support Sirocco-ASR-v1 checkpoints in Cohere ASR` |  | ? | - |
| - | [#71708](https://github.com/vllm-project/vllm/pull/71708) `[Docs] Add tblib to hardware-agnostic test setup in contributing guide` |  | ? | - |
| - | [#71709](https://github.com/vllm-project/vllm/pull/71709) `[Bugfix][CPU] Fix tensorizer loading when no accelerator is present` | bug | ? | - |
| - | [#71710](https://github.com/vllm-project/vllm/pull/71710) `[ROCm][Kimi-K3.1] Hide rs_chunk's slot sums behind its pushes` | rocm | ? | - |
| - | [#71711](https://github.com/vllm-project/vllm/pull/71711) `[Debug] Add sampled KV cache integrity check to Model Runner V2` | perf | ? | - |
| - | [#71712](https://github.com/vllm-project/vllm/pull/71712) `[Bugfix][Model Loader] Don't write CPU loaded Engram/PLE shards to GPU in fastsafetensors` | bug | ? | - |
| - | [#71713](https://github.com/vllm-project/vllm/pull/71713) `[Rust Frontend] Accept null disable_parallel_tool_use on /v1/messages` |  | ? | - |
| - | [#71714](https://github.com/vllm-project/vllm/pull/71714) `[Bugfix][Rust Frontend] Default omitted repetition_detection fields` | bug | ? | - |
| - | [#71715](https://github.com/vllm-project/vllm/pull/71715) `[Bugfix][Spec Decode] Propagate enable_cumem_allocator to the draft ModelConfig` | bug | ? | - |
| - | [#71716](https://github.com/vllm-project/vllm/pull/71716) `[Attention][DCP] Stream the a2a LSE combine through fixed-size buffers` |  | ? | - |
| - | [#71717](https://github.com/vllm-project/vllm/pull/71717) `[Perf][MRV2] Read grammar bitmasks over UVA` | perf | ? | - |
| - | [#71718](https://github.com/vllm-project/vllm/pull/71718) `[Perf][MoE] Route 256-expert top-8 biased sigmoid with muse_spark_routing` | perf | ? | - |
| - | [#71719](https://github.com/vllm-project/vllm/pull/71719) `[Bugfix][Spec Decode][PP] Share the target input embedding with drafters without per-model opt-in` | bug,infra | ? | - |
| - | [#71720](https://github.com/vllm-project/vllm/pull/71720) `[WIP][XPU][CI/Release] Remove find-links for vllm-xpu-kernels` | infra,nvidia,perf | ? | - |
| - | [#71721](https://github.com/vllm-project/vllm/pull/71721) `[HiSparse] Support pipeline parallelism: size the host pool from all stages` | perf | ? | - |
| - | [#71722](https://github.com/vllm-project/vllm/pull/71722) `[Refactor][KV Connector][Mooncake] Unify RankLocalStoreLayout and LayerRangeStoreLayout` |  | ? | - |
| - | [#71723](https://github.com/vllm-project/vllm/issues/71723) `[Performance]: count_reasoning_tokens re-parses tool calls, quadratic in the tool argument length` | perf | ? | - |
| - | [#71724](https://github.com/vllm-project/vllm/issues/71724) `[Feature]: Exact segment-cached tokenization for long multi-turn chat prompts` |  | ? | - |
| - | [#71725](https://github.com/vllm-project/vllm/issues/71725) `[Feature]: Partial hash hits when the DCP split lives inside the KV cache spec` | perf | ? | - |
| - | [#71726](https://github.com/vllm-project/vllm/issues/71726) `[Performance]: HybridKVCacheCoordinator calls every group's manager per request per step (many Mamba align gro` | perf | ? | - |
| - | [#71727](https://github.com/vllm-project/vllm/issues/71727) `[Performance]: Send new requests' prompt token ids to workers as an int32 array` | perf | ? | - |
| P1 | [#71728](https://github.com/vllm-project/vllm/issues/71728) `[Performance]: FastIncrementalDetokenizer primes the decode stream with the whole prompt` | perf | ? | - |
| - | [#71729](https://github.com/vllm-project/vllm/issues/71729) `[Feature]: BlockPool hooks for KV connectors: watch reuse of free blocks, prefer consecutive block ids` |  | ? | - |
| P1 | [#71730](https://github.com/vllm-project/vllm/issues/71730) `[Feature]: Let the platform or model allow GQA DCP above tp_size // num_kv_heads` |  | ? | - |
| - | [#71731](https://github.com/vllm-project/vllm/issues/71731) `[Feature]: Opt-in decode priority for K steps after a large prefill step` |  | ? | - |
| - | [#71732](https://github.com/vllm-project/vllm/pull/71732) `[Perf][Model] Inkling 2: SM86 Humming expert tiles at few rows` | perf | ? | - |
| - | [#71733](https://github.com/vllm-project/vllm/pull/71733) `[Perf][Spec Decode] Batch-sharded sampling: verify greedy batches from the target argmax` | perf | ? | - |
| - | [#71734](https://github.com/vllm-project/vllm/pull/71734) `[Perf][Frontend] Encode Cohere base64 embeddings directly from tensors` | perf | ? | - |
| P1 | [#71735](https://github.com/vllm-project/vllm/pull/71735) `[Bugfix][Compile] Patch backend empty_cache in CUDAGraphWrapper when gc_disable=True` | bug,nvidia | main | - |
| - | [#71738](https://github.com/vllm-project/vllm/pull/71738) `[Perf][Model] Nemotron Shortcut: build image prompt token IDs from the patch grid` | infra,perf | ? | - |
| - | [#71739](https://github.com/vllm-project/vllm/pull/71739) `[Perf][Model] Nemotron Shortcut: fast image transform for images and video frames` | perf | ? | - |
| - | [#71740](https://github.com/vllm-project/vllm/pull/71740) `[Bugfix][KVPool] Recover synchronous hybrid KV load failures` | bug,perf | ? | - |
| - | [#71742](https://github.com/vllm-project/vllm/pull/71742) `[Perf][Startup] Load cv2 lazily in vllm.multimodal.video` | perf | ? | - |
| P1 | [#71743](https://github.com/vllm-project/vllm/pull/71743) `[Spec Decode] Quantized draft lm_head for DFlash2` | quant | main | - |
| - | [#71744](https://github.com/vllm-project/vllm/pull/71744) `[Core][Scheduler] Add optional priority aging to V1 scheduling` |  | ? | - |
| - | [#71745](https://github.com/vllm-project/vllm/pull/71745) `[Bugfix][Rust Frontend] Preserve Kimi K3 history encoding` | bug | ? | - |
| - | [#71746](https://github.com/vllm-project/vllm/pull/71746) `[MM] Support mm_device_do_normalize for Idefics3` |  | ? | - |
| - | [#71747](https://github.com/vllm-project/vllm/issues/71747) `[RFC]: Enable deferred GDN state stores with prefix caching` | perf | ? | - |
| P1 | [#71748](https://github.com/vllm-project/vllm/pull/71748) `[Bugfix][Qwen4Exp] Reject the FP8 QSA indexer cache below SM89` | bug,perf,quant | main | - |
| - | [#71749](https://github.com/vllm-project/vllm/issues/71749) `[Bug]: Rust vllm-bench silently ignores --num-runs and sweep flags for modes it doesn't run` | perf,risk | ? | - |
| - | [#71750](https://github.com/vllm-project/vllm/pull/71750) `[Rust][Benchmark] Reject flags for run modes that never run` | perf | ? | - |
| - | [#71751](https://github.com/vllm-project/vllm/pull/71751) `[Perf][MRV2] Use UVA writeback in AdaptiveVerificationManager` | perf | ? | - |
| P1 | [#71752](https://github.com/vllm-project/vllm/pull/71752) `[Perf][DSpark] Fuse DSparkConfidenceHead projection and sigmoid` | perf | main | - |
| - | [#71753](https://github.com/vllm-project/vllm/pull/71753) `[Perf][DSpark] Generalize fused probabilistic Markov sampling to DSparkSpeculator` | perf | ? | - |
| - | [#71754](https://github.com/vllm-project/vllm/pull/71754) `[Perf][EPLB] Fuse per-step EPLB load window update into single-CTA kernel` | perf | ? | - |
| P1 | [#71755](https://github.com/vllm-project/vllm/pull/71755) `[Observability][MRV2] Zero-D2H UVA NaN/Inf/Outlier detection` | bug,risk | main | - |
| - | [#71756](https://github.com/vllm-project/vllm/pull/71756) `[Rust Frontend] Reuse prompt block hashes at submission` |  | ? | - |
| - | [#71757](https://github.com/vllm-project/vllm/issues/71757) `[Bug]:  Tensorizer export looks up the served model alias on Hugging Face for a local model` | bug | ? | - |
| - | [#71758](https://github.com/vllm-project/vllm/pull/71758) `[Bugfix] Fix Tensorizer export for local models with a served model alias` | bug | ? | - |
| - | [#71759](https://github.com/vllm-project/vllm/pull/71759) `[Bugfix][LoRA] Handle empty loras in _create_merged_loras_inplace` | bug | ? | - |
| - | [#71760](https://github.com/vllm-project/vllm/pull/71760) `[Recipe] Qwen4-35B-A3B: add DGX Spark (GB10)` | infra | ? | - |
| - | [#71761](https://github.com/vllm-project/vllm/pull/71761) `[Bugfix] Copy CUDA_DISABLE_PERF_BOOST to Ray engine actors` | bug,nvidia | ? | - |
| - | [#71762](https://github.com/vllm-project/vllm/pull/71762) `[Perf][Startup] Import the OTLP span exporters only when tracing is set up` | perf | ? | - |
| P0 | [#71763](https://github.com/vllm-project/vllm/issues/71763) `[Bug]: scheduler_reserve_full_isl admits long prompts past the KV cache and preempts them, with chunked prefil` | perf | ? | - |
| - | [#71764](https://github.com/vllm-project/vllm/pull/71764) `[XPU][CI] Only import ROCm platform on ROCm in DSpark SWA metadata test` | infra,nvidia,rocm | ? | - |
| - | [#71765](https://github.com/vllm-project/vllm/pull/71765) `[Doc] Record MiniCPM5-2B batch invariance validation on RTX 5090` |  | ? | - |
| - | [#71766](https://github.com/vllm-project/vllm/pull/71766) `[Rust Frontend] Speed up streaming detokenization and single-choice streams` | perf | ? | - |
| - | [#71767](https://github.com/vllm-project/vllm/issues/71767) `[Performance]: EPLB profile reservation reserves a full MoE layer that the real P2P transfer path never alloca` | perf | ? | - |
| - | [#71768](https://github.com/vllm-project/vllm/pull/71768) `[Recipe] Qwen4-35B-A3B: document 24 GB SM86 limitation` | infra | ? | - |
| - | [#71769](https://github.com/vllm-project/vllm/pull/71769) `[ARM CPU] Optimize MoE combine and update compilation config` | perf | ? | - |
| P0 | [#71770](https://github.com/vllm-project/vllm/pull/71770) `[Bugfix][Perf] Merge block copy runs in memory order` | bug,perf | main | - |
| - | [#71771](https://github.com/vllm-project/vllm/pull/71771) `[Perf][Pooling] Batch cosine scoring for one-to-many bi-encoder requests` | perf | ? | - |
| - | [#71772](https://github.com/vllm-project/vllm/pull/71772) `[Recipes] Hide incompatible Rust frontend selections` | infra | ? | - |
| - | [#71773](https://github.com/vllm-project/vllm/pull/71773) `[Recipes] Remove obsolete NVFP4 and ROCm DCP env settings` | infra,quant,rocm | ? | - |
| - | [#71774](https://github.com/vllm-project/vllm/pull/71774) `[Feature][Kernel][Determinism] Add opt-in tensor-parallel invariant BF16 RowParallelLinear` | perf | ? | - |
| - | [#71775](https://github.com/vllm-project/vllm/pull/71775) `[Doc] Clarify interface selection for multi-node multiprocessing` |  | ? | - |
| - | [#71776](https://github.com/vllm-project/vllm/pull/71776) `[Bugfix][Multimodal][Determinism] Make vision Conv3d patch projection batch invariant` | bug | ? | - |
| - | [#71777](https://github.com/vllm-project/vllm/pull/71777) `[Rust Frontend] Refresh `rust/AGENTS.md` with renderer, parser, and model-support conventions` |  | ? | - |
| P0 | [#71778](https://github.com/vllm-project/vllm/pull/71778) `[ROCm][Muse Spark] Monokernel: compile launchers once, stop serving on a peer timeout` | rocm | main | - |
| - | [#71779](https://github.com/vllm-project/vllm/pull/71779) `[ROCm][Muse Spark] Monokernel: shorter HM, HA and K3 fixed costs at 3-16 requests` | rocm | ? | - |
| - | [#71780](https://github.com/vllm-project/vllm/pull/71780) `[Bugfix][Model] Muse Spark: cache processor_config.json read` | bug,perf | ? | - |
| P0 | [#71781](https://github.com/vllm-project/vllm/issues/71781) `[Bug]: TRITON_ATTN with per-token-head KV quant and a sliding window multiplies the null block's V scale into ` | quant | ? | - |
| - | [#71782](https://github.com/vllm-project/vllm/issues/71782) `[Bug]: FLEX_ATTENTION multiplies the unwritten tail of each request's last KV block by 0, so NaN there reaches` | bug,risk | ? | - |
| - | [#71783](https://github.com/vllm-project/vllm/pull/71783) `[Perf][Qwen4Exp] Use the small-M HC up/gate/mix kernel on SM120` | nvidia,perf | ? | - |
| P1 | [#71784](https://github.com/vllm-project/vllm/pull/71784) `[ROCm][Attention] GQA verify: output gate in the merge kernels, FP16 partials` | perf,rocm | main | - |
| P1 | [#71785](https://github.com/vllm-project/vllm/pull/71785) `[ROCm][Muse Spark] Prefill glue: one-launch EP finalize, fused Ulysses O-gate and FP8 quant` | perf,quant,rocm | main | - |
| P1 | [#71786](https://github.com/vllm-project/vllm/pull/71786) `[ROCm][Muse Spark] MoE hot-expert replicas: per-step decode assignment, prefill route split` | rocm | main | - |
| P1 | [#71787](https://github.com/vllm-project/vllm/pull/71787) `[Spec Decode] Vocab-sharded verification for greedy and top-k batches` |  | main | - |
| P0 | [#71788](https://github.com/vllm-project/vllm/pull/71788) `[ROCm][Muse Spark] Monokernel reads FP8 per-channel dense weights` | infra,quant,rocm | main | - |
| P1 | [#71789](https://github.com/vllm-project/vllm/pull/71789) `[ROCm][Muse Spark] Fused all-reduces and a fused qkv GEMM epilogue for TEP decode` | infra,perf,rocm | main | - |
| - | [#71790](https://github.com/vllm-project/vllm/issues/71790) `[Bug]: NaN logits make structured-output requests fail as "grammar rejected tokens [0]" (HTTP 500), hiding the` | bug,risk | ? | - |
| - | [#71791](https://github.com/vllm-project/vllm/pull/71791) `[DSA][Experimental] Project ShardQ values before the output exchange` | bug | ? | - |
| - | [#71793](https://github.com/vllm-project/vllm/pull/71793) `[Rust Frontend] Create KV connector and `vllm:kv_block_*` series at startup like Python` |  | ? | - |
| - | [#71794](https://github.com/vllm-project/vllm/pull/71794) `[Bugfix] Size FlashInfer fallback workspaces for the selected backend` | bug,nvidia | ? | - |
| - | [#71795](https://github.com/vllm-project/vllm/pull/71795) `[Perf][Core] Decode tensors directly with target dtype` | perf | ? | - |
| - | [#71797](https://github.com/vllm-project/vllm/pull/71797) `[EPLB] PCLB: Predict-and-Correct Expert Load Balancing over NVLink Symmetric Memory for MoE LLM` | infra,nvidia | ? | - |
| - | [#71798](https://github.com/vllm-project/vllm/pull/71798) `[Rust Frontend] Force Qwen Coder family tool-call markers as tokens in the output grammar` |  | ? | - |
| - | [#71799](https://github.com/vllm-project/vllm/pull/71799) `[Rust Frontend] Match delimited reasoning delimiters as tokens in the output grammar` |  | ? | - |
| P1 | [#71800](https://github.com/vllm-project/vllm/pull/71800) `[Bugfix][KV Offload] Preserve mixed-width transfer regions in direct filesystem caches` | bug | main | - |
| - | [#71801](https://github.com/vllm-project/vllm/pull/71801) `[Rust Frontend][gRPC] Remove the Render service` |  | ? | - |
| - | [#71802](https://github.com/vllm-project/vllm/pull/71802) `[Bugfix] Mention NaN logits in scheduler grammar rejection logs` | bug,risk | ? | - |
| - | [#71803](https://github.com/vllm-project/vllm/pull/71803) `[Perf][Model] Inkling 2: add the vision linear bias in the SM12x K-group kernels` | perf | ? | - |
| - | [#71804](https://github.com/vllm-project/vllm/pull/71804) `[Bugfix] Honor VLLM_USE_FLASHINFER_SAMPLER=0 in the vocab top-k` | bug,nvidia | ? | - |
| - | [#71805](https://github.com/vllm-project/vllm/pull/71805) `[Model] Refactoring EXAONE package` | infra | ? | - |
| - | [#71806](https://github.com/vllm-project/vllm/issues/71806) `[Bug]: Weight checker can miss an omitted all-zero parameter after reset` | bug | ? | - |
| - | [#71807](https://github.com/vllm-project/vllm/pull/71807) `[Bugfix][Metrics] Fix shared-expert read scaling and debug zero-delta guard in perf metrics` | bug,perf | ? | - |
| P1 | [#71808](https://github.com/vllm-project/vllm/pull/71808) `[Recipe][ROCm] MiniMax-M3.1-Flash: MI355X PD with native NVFP4 MoE decode` | infra,quant,rocm | main | - |
| - | [#71809](https://github.com/vllm-project/vllm/pull/71809) `[RL] Add a local weight transfer backend for in-process trainers` | infra | ? | - |
| - | [#71810](https://github.com/vllm-project/vllm/pull/71810) `[Kernel] Update DeepGEMM commit` | infra,perf | ? | - |
| P1 | [#71811](https://github.com/vllm-project/vllm/pull/71811) `[Perf] Add native sparse decode for 8, 16, and 32 query heads on SM90` | infra,nvidia,perf | main | - |
| - | [#71812](https://github.com/vllm-project/vllm/pull/71812) `[Perf][Pooling] Skip unused prompt decoding for cross-encoder scoring` | perf | ? | - |
| - | [#71813](https://github.com/vllm-project/vllm/pull/71813) `[Kernel][MoE] Add HPC-Ops MXFP4 W4A8 MoE for Hopper` | nvidia,perf,quant | ? | - |
| - | [#71814](https://github.com/vllm-project/vllm/pull/71814) `[Bugfix] Load local image processor config in ModelScope mode` | bug | ? | - |
| - | [#71815](https://github.com/vllm-project/vllm/pull/71815) `[Bugfix][RL] Add opt-in randomized reset to the weight checker` | bug | ? | - |
| P0 | [#71816](https://github.com/vllm-project/vllm/pull/71816) `[Perf][EPLB] Warm up per-peer P2P buffers instead of dummy all_gather during profile` | perf | main | - |
| P1 | [#71817](https://github.com/vllm-project/vllm/pull/71817) `[Bugfix][Kernel] Add missing memory clobbers to inline PTX mbarrier wrappers` | bug,perf | main | - |
| P1 | [#71818](https://github.com/vllm-project/vllm/pull/71818) `[Bugfix][Distributed] Handle nonblocking NCCL completion` | bug,nvidia | main | - |
| - | [#71819](https://github.com/vllm-project/vllm/pull/71819) `[LoRA][Perf] Use grouped LoRA for DeepSeek-V4 wo_a` | perf | ? | - |
| - | [#71820](https://github.com/vllm-project/vllm/pull/71820) `[Feature][AuxOutput] Return routed experts as Elias-Fano records` | infra | ? | - |
| - | [#71821](https://github.com/vllm-project/vllm/pull/71821) `[Perf][Core] Preserve prefill cadence at the active-request limit` | perf | ? | - |
| - | [#71822](https://github.com/vllm-project/vllm/pull/71822) `[Recipe] Add HY4 MXFP4 deployment recipe` | infra,quant | ? | - |
| P0 | [#71823](https://github.com/vllm-project/vllm/pull/71823) `[Bugfix][Sampler] Make Triton top-k/top-p splits batch invariant` | bug,rocm | main | - |
| - | [#71824](https://github.com/vllm-project/vllm/pull/71824) `[CI] Bump Transformers version to 5.26.0` | infra | ? | - |
| P0 | [#71825](https://github.com/vllm-project/vllm/pull/71825) `[ROCm][Perf] AITER FA: run FP8-query prefill attention through AITER's unified-attention router` | perf,quant,rocm | main | - |
| - | [#71826](https://github.com/vllm-project/vllm/pull/71826) `[Core] Implement async repair execution behind the startup guard` | infra | ? | - |
| - | [#71827](https://github.com/vllm-project/vllm/pull/71827) `[Scheduler] Support disjoint regions in selective KV repair` | infra | ? | - |
| - | [#71828](https://github.com/vllm-project/vllm/pull/71828) `[Rust Frontend] Strip Claude Code billing header from system messages` |  | ? | - |
| - | [#71829](https://github.com/vllm-project/vllm/issues/71829) `[RFC]: Miss-only KV refill and two-layer prefetch for dense decode` |  | ? | - |
| - | [#71830](https://github.com/vllm-project/vllm/pull/71830) `[Bugfix][MoE] Don't apply router weights twice in CutlassExpertsFp8` | bug,nvidia | ? | - |
| - | [#71831](https://github.com/vllm-project/vllm/pull/71831) `[Core][KV Cache] Restore the pre-EAGLE-drop Mamba prefill checkpoint helper` | perf | ? | - |
| - | [#71832](https://github.com/vllm-project/vllm/pull/71832) `[Doc][AMD] Add Kimi-K3.1-Pro MoRI P/D recipe` | infra,rocm | ? | - |

### sglang — Merged / closed (911 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| - | [#11256](https://github.com/sgl-project/sglang/pull/11256) `[Feat] model: Support ModernBERT embeddings` | infra | ? | - |
| - | [#21846](https://github.com/sgl-project/sglang/issues/21846) `[Roadmap]: SGLang Distributed KVCache System For Agentic Workload` |  | ? | - |
| - | [#21891](https://github.com/sgl-project/sglang/issues/21891) `[Roadmap]  — SGLang Simulator` |  | ? | - |
| - | [#22731](https://github.com/sgl-project/sglang/pull/22731) `[Test] asr: Add registered streaming transcription tests and share ASR test helpers` | infra | ? | - |
| - | [#25746](https://github.com/sgl-project/sglang/issues/25746) `[Feature]  SM90 Q8KV8 FP8 Sparse MLA Prefill Kernel and SGLang NSA Runtime Integration` | nvidia,perf,quant | ? | - |
| - | [#26751](https://github.com/sgl-project/sglang/issues/26751) `[Bug] Gemma-4 mm: single non-RGB image crashes vision tower and kills scheduler (mat1 256 vs 768)` | bug | ? | - |
| - | [#27693](https://github.com/sgl-project/sglang/pull/27693) `[Fix] datasets: Keep dataset-specific benchmark result args accurate` | bug,infra,perf | ? | - |
| - | [#28874](https://github.com/sgl-project/sglang/issues/28874) `HiSparse Roadmap for Long-Context Sparse Serving` |  | ? | - |
| - | [#29949](https://github.com/sgl-project/sglang/pull/29949) `[Fix] Diffusion: cap Apple Silicon memory reporting at the Metal working set` | bug,infra,perf | ? | - |
| - | [#31118](https://github.com/sgl-project/sglang/issues/31118) `Fix infinite thinking loop caused by cross-chunk tag truncation in Qwen3 streaming` | bug,risk | ? | - |
| - | [#32602](https://github.com/sgl-project/sglang/pull/32602) `[Feat] [NPU] quantization: :sparkles: Support online W4A4 MoE` | infra,perf,quant | ? | - |
| - | [#32848](https://github.com/sgl-project/sglang/pull/32848) `[Feat] diffusion/lingbot: Support image conditioning, T2I and refinement` | infra,perf | ? | - |
| - | [#33111](https://github.com/sgl-project/sglang/pull/33111) `[Feat] elastic-ep: Runtime scale-down that retires EP ranks via Mooncake deactivate_ranks` | infra,quant | ? | - |
| - | [#33636](https://github.com/sgl-project/sglang/issues/33636) `[NVIDIA] DeepSeek V4 Perf Tracking` | nvidia,perf | ? | - |
| - | [#33726](https://github.com/sgl-project/sglang/pull/33726) `[Fix] bcg: preserve Qwen3-VL DeepStack inputs during replay` | bug,infra | ? | - |
| - | [#33852](https://github.com/sgl-project/sglang/issues/33852) `[RFC] Allow prefill CUDA graph bs below chunked_prefill_size under post-capture KV sizing` | nvidia | ? | - |
| - | [#33891](https://github.com/sgl-project/sglang/pull/33891) `[Perf] hicache: Use the JIT kernel for the DSA indexer layer_first load` | infra,perf | ? | - |
| - | [#34302](https://github.com/sgl-project/sglang/pull/34302) `[Feat] nvfp4_online: Support online NVFP4 for dense linear layers` | infra,nvidia,quant | ? | - |
| - | [#34394](https://github.com/sgl-project/sglang/pull/34394) `[Perf] [AMD] dsa: Merge indexer wk and weights_proj` | infra,perf,rocm | ? | - |
| - | [#34974](https://github.com/sgl-project/sglang/issues/34974) `[Bug] --enable-eplb + --speculative-algorithm DSPARK crashes during draft CUDA graph capture: on_select_expert` | bug,nvidia | ? | - |
| - | [#35003](https://github.com/sgl-project/sglang/issues/35003) `AMD Development Roadmap (2026 Q3)` | rocm | ? | - |
| - | [#35582](https://github.com/sgl-project/sglang/issues/35582) `Qwen-VL: literal vision marker in text is parsed as extra image when request contains an image` |  | ? | - |
| - | [#36153](https://github.com/sgl-project/sglang/pull/36153) `[Feat] [Intel] diffusion: Add packed QKV kernel and enable Ulysses SP on CPU` | infra,perf | ? | - |
| - | [#36429](https://github.com/sgl-project/sglang/issues/36429) `[Bug] #35061 rejects multi-node custom all-reduce v2 without expandable segments, causing ~19% Llama-4 TP8 reg` | bug,nvidia | ? | - |
| - | [#37333](https://github.com/sgl-project/sglang/pull/37333) `[CI] [CPU] xeon: Add Nightly Test (Xeon) for large-model accuracy + performance` | infra,perf,risk | ? | - |
| - | [#37449](https://github.com/sgl-project/sglang/pull/37449) `[Fix] multimodal: Redact media from loader errors` | bug,infra | ? | - |
| - | [#37633](https://github.com/sgl-project/sglang/issues/37633) `[Bug] CUDA illegal memory access in QSA extend forward at 8 concurrent requests; suppressed by CUDA_LAUNCH_BLO` | bug,nvidia,perf,quant,risk | ? | - |
| - | [#37834](https://github.com/sgl-project/sglang/issues/37834) `[Bug] --enable-linear-replayssm forces no_buffer, which degrades mamba prefix caching and inflates TTFT up to ` |  | ? | - |
| - | [#37952](https://github.com/sgl-project/sglang/pull/37952) `[Fix] [NVIDIA] attention: Auto-split SM120 FA4 target verification` | bug,nvidia | ? | - |
| - | [#38334](https://github.com/sgl-project/sglang/issues/38334) `[RFC] Gluon MegaMoE: SGLang Integration and Multi-Node Support` | rocm | ? | - |
| - | [#38695](https://github.com/sgl-project/sglang/issues/38695) `[Feature] Unify the MoE router GEMM behind one gate layer` | perf | ? | - |
| - | [#38731](https://github.com/sgl-project/sglang/issues/38731) `Qwen3.8-Flash-Next Roadmap` |  | ? | - |
| - | [#38975](https://github.com/sgl-project/sglang/issues/38975) `[Bug] GDN packed decode and KDA replay decode round sigmoid(beta) through bf16; recurrent-state drift accumula` |  | ? | - |
| - | [#39236](https://github.com/sgl-project/sglang/pull/39236) `[Perf] disaggregation: Vectorize staging gather/scatter for aligned KV buffers` | infra,perf | ? | - |
| - | [#39351](https://github.com/sgl-project/sglang/issues/39351) `[Bug] [NPU][MoE] AscendTPDispatcher downcasts FP32 routing weights to the hidden-state dtype` |  | ? | - |
| - | [#39467](https://github.com/sgl-project/sglang/issues/39467) `[Tracking] Upstream remaining sglang-miles changes to main` | bug | ? | - |
| - | [#39532](https://github.com/sgl-project/sglang/issues/39532) `[Tracking] Reduce multimodal frontend overhead` |  | ? | - |
| - | [#39550](https://github.com/sgl-project/sglang/pull/39550) `[Fix] HiCache: NIXL Tier-3 Bug Fixes` | bug,infra,nvidia | ? | - |
| P1 | [#39595](https://github.com/sgl-project/sglang/pull/39595) `[Feat] [AMD] linear-attn: Add FlyDSL GDN prefill backend` | infra,rocm | main | - |
| - | [#39886](https://github.com/sgl-project/sglang/issues/39886) `[Bug] Potential DSpark startup hang from an unsynchronized CUDA graph memory check` | bug,nvidia | ? | - |
| - | [#40320](https://github.com/sgl-project/sglang/issues/40320) `[Bug] FlashInfer autotune cache is discarded every boot under MoE expert parallelism (EP>1): per-rank shapes n` | nvidia,perf | ? | - |
| - | [#40441](https://github.com/sgl-project/sglang/issues/40441) `[Feature][DeepSeek-V4.1] Decode graph width is pinned to --context-length; add a decode-phase max_seq_len` | infra | ? | - |
| - | [#40480](https://github.com/sgl-project/sglang/pull/40480) `[Fix] mem_cache: Make PLE logical clearing safe while KV memory is offloaded` | bug,infra | ? | - |
| - | [#40555](https://github.com/sgl-project/sglang/pull/40555) `[Fix] bench_warm_cache: Count streamed output tokens from meta_info.completion_tokens` | bug,perf | ? | - |
| - | [#40558](https://github.com/sgl-project/sglang/issues/40558) `[Bug] sm_120 - tvm.error.InternalError: Error in function 'TllmGenFmhaRunner' at sglang/lib/python3.12/site-pa` | nvidia | ? | - |
| - | [#40583](https://github.com/sgl-project/sglang/pull/40583) `[Perf] [AMD] norm: Pick the wave count per hidden size in diffusion FlyDSL norm` | infra,perf,rocm | ? | - |
| - | [#40822](https://github.com/sgl-project/sglang/pull/40822) `[Feat] [Intel] Mistral: Enable Mistral series models on CPU` | infra,perf,quant | ? | - |
| - | [#40920](https://github.com/sgl-project/sglang/issues/40920) `[RFC] SGLang renderer` |  | ? | - |
| - | [#40921](https://github.com/sgl-project/sglang/issues/40921) `[Bug] trtllm_mha for both prefill and decode on H200 (SM90) is accepted in v0.5.20 and returns wrong completio` | nvidia,perf | ? | - |
| - | [#40948](https://github.com/sgl-project/sglang/issues/40948) `[Bug] Triton kernel load_binary fails with "operation not permitted" during decode CUDA graph replay (QSA grap` | nvidia,perf,rocm | ? | - |
| - | [#41236](https://github.com/sgl-project/sglang/issues/41236) `[Bug] streaming silently loses up to 5 tokens of text when detokenizer state is evicted mid-request` | risk | ? | - |
| - | [#41385](https://github.com/sgl-project/sglang/issues/41385) `EvalPort: portable interchange for BenchmarkResult` | bug,perf | ? | - |
| - | [#41463](https://github.com/sgl-project/sglang/issues/41463) `[Bug] Falcon-H1 with tied word embeddings cannot serve a single request, tied LM head's `.float()` upcasts the` |  | ? | - |
| - | [#41465](https://github.com/sgl-project/sglang/issues/41465) `[Bug] Aborting a constrained request while its grammar compiles returns HTTP 400 `BadRequestError`` |  | ? | - |
| - | [#41466](https://github.com/sgl-project/sglang/issues/41466) `[Bug] `/generate` does not type-check its fields: one wrong-typed field takes the server down` |  | ? | - |
| - | [#41467](https://github.com/sgl-project/sglang/issues/41467) `[Bug] wrong typed `session_params` field in one /generate request can crash server` | bug | ? | - |
| - | [#41470](https://github.com/sgl-project/sglang/issues/41470) `[Bug] A session turn with replace: true and no rid crashes the server ("dictionary changed size during iterati` | bug | ? | - |
| - | [#41471](https://github.com/sgl-project/sglang/issues/41471) `[Bug] Two concurrent requests using DisallowedTokensLogitsProcessor with different token_ids crash the server` | bug | ? | - |
| - | [#41474](https://github.com/sgl-project/sglang/issues/41474) `[Bug] `/abort_request` with a rid also aborts every request whose rid starts with it` |  | ? | - |
| - | [#41482](https://github.com/sgl-project/sglang/issues/41482) `[Bug] `top_k`, `logprobs` and `n` have no upper bound, one request can DoS the server` |  | ? | - |
| - | [#41510](https://github.com/sgl-project/sglang/issues/41510) `AttributeError: 'ComponentData' object has no attribute 'parent'` |  | ? | - |
| - | [#41514](https://github.com/sgl-project/sglang/issues/41514) `[RFC / HiCache] Same-node peer L2 sharing across DP ranks via /dev/shm` |  | ? | - |
| - | [#41530](https://github.com/sgl-project/sglang/pull/41530) `[Feat] [NPU] ple: Support embedding offload with UVA` | infra | ? | - |
| - | [#41539](https://github.com/sgl-project/sglang/issues/41539) `[Bug] A worker whose launcher died during startup sends SIGQUIT to PID 1` |  | ? | - |
| - | [#41567](https://github.com/sgl-project/sglang/pull/41567) `[Feat] [NPU] mm-global-cache: Enable multimodal embedding global cache on Ascend NPU` | infra,perf | ? | - |
| - | [#41576](https://github.com/sgl-project/sglang/issues/41576) `[RFC] Dynamic Latent Consensus Governor for DeepSeek-R1 to Reduce KV-Cache Holding Time by 4.5x.` | perf | ? | - |
| - | [#41606](https://github.com/sgl-project/sglang/issues/41606) `[Bug] SM120: block-FP8 linears ignore scale_fmt "ue8m0" for activations (cutlass path uses FP32 amax/448 scale` | nvidia,quant | ? | - |
| - | [#41617](https://github.com/sgl-project/sglang/issues/41617) `[Bug] --strip-thinking-cache + retraction: release_kv_cache frees KV slots the radix tree still owns (double f` | infra,perf | ? | - |
| - | [#41653](https://github.com/sgl-project/sglang/issues/41653) `[Bug][Simulator] SGLang Simulator cannot load hybrid GDN (qwen3_5) models: the CPU engine requires sgl_kernel ` | nvidia | ? | - |
| - | [#41654](https://github.com/sgl-project/sglang/issues/41654) `[Bug][Simulator] --max-total-tokens on a hybrid mamba/GDN model crashes with TypeError: NoneType // int — the ` | bug | ? | - |
| - | [#41743](https://github.com/sgl-project/sglang/issues/41743) `[Bug] `--enable-return-routed-experts` returns all-zero routings on the triton-kernels / flashinfer top-k path` | nvidia,perf,rocm | ? | - |
| - | [#41747](https://github.com/sgl-project/sglang/issues/41747) `[Bug] gpt-oss: `tool_choice: "required"` returns raw harmony control tokens as assistant content` |  | ? | - |
| - | [#41748](https://github.com/sgl-project/sglang/issues/41748) `[Bug] `/tokenize` reports `max_model_len` from the tokenizer config instead of the server's context length` |  | ? | - |
| - | [#41755](https://github.com/sgl-project/sglang/issues/41755) `[Bug] `/abort_request`, requests with `n > 1` cannot be aborted and `abort_all` misses them while queued` |  | ? | - |
| - | [#41821](https://github.com/sgl-project/sglang/issues/41821) `Apertus2509Detector (streaming) drops the second tool block and trailing text when they arrive in the same chu` |  | ? | - |
| - | [#41828](https://github.com/sgl-project/sglang/issues/41828) `[Bug] PEFT adapters with bias="lora_only" or "all" crash or silently corrupt weights during normalize_qkv_proj` | bug,risk | ? | - |
| - | [#41835](https://github.com/sgl-project/sglang/issues/41835) `[Bug] AutoRoundConfig ignores packed_modules_mapping and hf_to_sglang_mapper, breaking two AutoRound checkpoin` |  | ? | - |
| P1 | [#41836](https://github.com/sgl-project/sglang/issues/41836) `[Bug] GLM-5.3-Flash: compressed-tensors ignore list names the forget gate self_attn.forget_gate.f_{a,b}_proj, ` | quant | ? | - |
| - | [#41852](https://github.com/sgl-project/sglang/issues/41852) `[AMD][Diffusion] Add a FlyDSL attention path for gfx1151` | perf,rocm | ? | - |
| - | [#41853](https://github.com/sgl-project/sglang/issues/41853) `[RFC] Gluon MegaMoE: EP8 MXFP4 and EP16 FP8 Support` | quant,rocm | ? | - |
| P0 | [#41871](https://github.com/sgl-project/sglang/pull/41871) `[Perf] [AMD] GLM-5.3-Flash: Small-M MoE kernel and sort-fused MXFP4 quant for decode` | infra,perf,quant,rocm | main | - |
| P1 | [#41879](https://github.com/sgl-project/sglang/pull/41879) `[Perf] [AMD] Qwen3.5/Qwen3.8: Opt-in AITER FlyDSL causal conv1d prefill` | infra,perf,rocm | main | - |
| - | [#41882](https://github.com/sgl-project/sglang/issues/41882) `[Bug] MultimemAllGatherer in LogitsProcessor crashes with SIGFPE on platforms without CUDA multicast (WSL2), e` | bug,nvidia | ? | - |
| - | [#41919](https://github.com/sgl-project/sglang/issues/41919) `[Cookbook Benchmark] Qwen3.8-Flash-Next NVFP4 on B200 (TP1)` | nvidia,perf,quant | ? | - |
| - | [#41923](https://github.com/sgl-project/sglang/issues/41923) `[Bug] --cuda-graph-max-bs-prefill silently rounds down to the nearest capture bucket (decode does not), which ` | nvidia,risk | ? | - |
| - | [#41937](https://github.com/sgl-project/sglang/issues/41937) `[Cookbook Benchmark] Qwen3.8-Flash-Next NVFP4 on B300 (TP1)` | perf,quant | ? | - |
| - | [#41938](https://github.com/sgl-project/sglang/issues/41938) `Benchmark: Qwen3.8-27B FP8/BF16 on H200 with float32 SSM state (46 speed rows, 6 full GSM8K scores)` | nvidia,perf,quant | ? | - |
| - | [#41946](https://github.com/sgl-project/sglang/issues/41946) `Benchmark: DeepSeek-V4.1-Flash B200/B300 TP4/EP4 (28 speed rows, 4 full GSM8K scores)` | nvidia,perf | ? | - |
| - | [#41995](https://github.com/sgl-project/sglang/issues/41995) `[Bug] Security Report` |  | ? | - |
| - | [#42000](https://github.com/sgl-project/sglang/issues/42000) `[Bug] Serving benchmark includes unmeasured zero TTFTs in latency statistics` | perf | ? | - |
| - | [#42024](https://github.com/sgl-project/sglang/issues/42024) `Benchmark: Qwen3.8-27B FP8 on H200 with bfloat16 SSM state (24 speed rows, 4 full GSM8K scores)` | nvidia,perf,quant | ? | - |
| - | [#42052](https://github.com/sgl-project/sglang/issues/42052) `[Feature] Native GPT-Neo support` |  | ? | - |
| - | [#42063](https://github.com/sgl-project/sglang/issues/42063) `[Feature] Share Ruff lint configuration with editors` |  | ? | - |
| - | [#42068](https://github.com/sgl-project/sglang/issues/42068) `[Bug] `/hicache/storage-backend/clear` returns "Hierarchical cache storage backend cleared." with a 400 when i` | perf | ? | - |
| - | [#42073](https://github.com/sgl-project/sglang/issues/42073) `[Bug] `/send_weights_to_remote_instance` for a group that was never created kills the server (should return 40` |  | ? | - |
| - | [#42131](https://github.com/sgl-project/sglang/issues/42131) `[Bug] DeepSeekV31Detector.structure_info() omits `<｜tool▁calls▁begin｜>`, so its own detect_and_parse returns n` |  | ? | - |
| - | [#42132](https://github.com/sgl-project/sglang/issues/42132) `[Bug] Glm4MoeDetector streaming emits invalid JSON when a non-string parameter's value is not valid JSON` |  | ? | - |
| - | [#42133](https://github.com/sgl-project/sglang/issues/42133) `[Bug]  Glm4MoeDetector changes string-typed argument values that look like JSON ("true" → "True", "1.50" → "1.` | bug | ? | - |
| - | [#42134](https://github.com/sgl-project/sglang/issues/42134) `[Bug] ChatCompletionRequest.set_json_schema mutates the caller's response_format schema (reused schemas change` | bug | ? | - |
| - | [#42135](https://github.com/sgl-project/sglang/issues/42135) `[Bug] cohere_command4 detector (streaming) drops the tool call when text and the whole action block arrive in ` |  | ? | - |
| - | [#42136](https://github.com/sgl-project/sglang/issues/42136) `[Bug] deepseekv31 detector (streaming) drops the text that shares a delta with the start of a tool call` |  | ? | - |
| - | [#42138](https://github.com/sgl-project/sglang/issues/42138) `[Bug] deepseekv31 detector (streaming): greedy name regex drops a call and attaches the next call's arguments ` |  | ? | - |
| - | [#42139](https://github.com/sgl-project/sglang/issues/42139) `[Bug] hunyuan detector (streaming): control characters in string arguments produce invalid, corrupted JSON` | risk | ? | - |
| - | [#42140](https://github.com/sgl-project/sglang/issues/42140) `[Bug] trinity detector removes `<think>` / `</think>` from inside tool-call arguments` |  | ? | - |
| - | [#42141](https://github.com/sgl-project/sglang/issues/42141) `[Bug] Ollama streaming endpoints mangle the output when `--incremental-streaming-output` is on` |  | ? | - |
| - | [#42142](https://github.com/sgl-project/sglang/issues/42142) `[Bug] `get_hf_text_config` raises AttributeError when `thinker_config` holds a dict `text_config`` |  | ? | - |
| - | [#42143](https://github.com/sgl-project/sglang/issues/42143) `[Bug] HarmonyParser streaming: arguments of a tool call on the analysis channel are emitted as reasoning` |  | ? | - |
| - | [#42144](https://github.com/sgl-project/sglang/issues/42144) `[Bug] XGrammarGrammarBackend._sanitize_structural_format` skips `optional`, `star`, `plus`, `repeat`, `dispatc` |  | ? | - |
| - | [#42153](https://github.com/sgl-project/sglang/issues/42153) `[Bug][MLX] min_new_tokens allows early EOS and stop-token termination` |  | ? | - |
| - | [#42188](https://github.com/sgl-project/sglang/issues/42188) `[Bug] DSv4.1: text-only batches take `vision_topk()` on CUDA, skipping recorder and EPLB remap` | nvidia | ? | - |
| - | [#42222](https://github.com/sgl-project/sglang/issues/42222) `[Bug] expert-distribution endpoints terminate the scheduler when expert_distribution_recorder_mode is unset` |  | ? | - |
| - | [#42237](https://github.com/sgl-project/sglang/issues/42237) `[Feature] Rust mm datapath: InternVL server-pipeline processor` |  | ? | - |
| - | [#42327](https://github.com/sgl-project/sglang/issues/42327) `[Bug] DeepSeek V3 tool-call parser streams arguments "{}" when the closing fence and end tokens arrive in one ` |  | ? | - |
| - | [#42361](https://github.com/sgl-project/sglang/issues/42361) `[Bug] DeepSeek V4 Pro loading on Lustre takes 95 minutes despite prefetch; limiting tensor-copy workers reduce` |  | ? | - |
| - | [#42367](https://github.com/sgl-project/sglang/issues/42367) `[Bug] SM120: DeepSeek-V4.1-Flash decode CUDA graph capture fails with FlashInfer 0.7.0 because `_DECODE_DSV4_D` | nvidia | ? | - |
| - | [#42369](https://github.com/sgl-project/sglang/issues/42369) `[Bug][KV Cache] nvfp4 KV silently reuses the checkpoint's fp8-calibrated k/v_scale as NVFP4 global scale → det` | perf,quant,risk | ? | - |
| - | [#42373](https://github.com/sgl-project/sglang/issues/42373) `[Bug] DeepSeekV31Detector streaming drops the arguments when a complete tool call arrives in one delta` |  | ? | - |
| - | [#42388](https://github.com/sgl-project/sglang/pull/42388) `[Feat] gdn: Bit-exact tuple replay for linear-chain spec verify` | infra,perf | ? | - |
| - | [#42397](https://github.com/sgl-project/sglang/issues/42397) `[Bug] --speculative-token-map crashes at TP>1 (device-side assert in init_lm_head): global hot-token ids index` | bug | ? | - |
| - | [#42459](https://github.com/sgl-project/sglang/issues/42459) `[Feature] Upgrade Nsight Compute bundled by the CUDA devel base image` | nvidia | ? | - |
| - | [#42795](https://github.com/sgl-project/sglang/pull/42795) `[Fix] lora: Correct GLM-5.3 Flash projection dimensions` | bug,infra | ? | - |
| P1 | [#43480](https://github.com/sgl-project/sglang/pull/43480) `[Perf] [AMD] DSV4.1: Fuse wo_b's GEMM with its all-reduce via mori cco on gfx950` | infra,perf,rocm | main | - |
| - | [#43540](https://github.com/sgl-project/sglang/issues/43540) `[Bug] OTEL to Perfetto converter rejects whitespace-prefixed arrays and SMG spans` |  | ? | - |
| - | [#43652](https://github.com/sgl-project/sglang/pull/43652) `[Fix] diffusion: Reject unservable LLaDA-Image edits at request validation` | bug,infra,perf | ? | - |
| - | [#43654](https://github.com/sgl-project/sglang/pull/43654) `[Feat] diffusion: Serve the LLaDA-Image Turbo FP8 checkpoint on one GPU` | infra,perf,quant | ? | - |
| - | [#43917](https://github.com/sgl-project/sglang/pull/43917) `[Perf] dsa: Split topk across CTAs for small CUDA BF16 TileLang sparse decode` | infra,nvidia,perf | ? | - |
| - | [#43947](https://github.com/sgl-project/sglang/pull/43947) `[Perf] routed-experts: [sglang-miles] Add an opt-in zstd payload for returned routed experts` | perf | ? | - |
| - | [#43994](https://github.com/sgl-project/sglang/pull/43994) `[Feat] [XPU] moe: Add FP8 MoE support` | infra,nvidia,perf,quant | ? | - |
| - | [#44025](https://github.com/sgl-project/sglang/issues/44025) `[Bug][NPU] GPT-OSS FIA sink attention uses incompatible prefill and eager decode paths` |  | ? | - |
| P0 | [#44195](https://github.com/sgl-project/sglang/pull/44195) `[Fix] GDN: Take prefix-cache checkpoints from the fp32 state in the Triton kernel` | bug,infra,perf,rocm | main | - |
| P0 | [#44416](https://github.com/sgl-project/sglang/pull/44416) `[Perf] [AMD] GLM-5.3-Flash: One-launch MoE router and narrower KDA V tile for MTP verify` | infra,perf,rocm | main | - |
| - | [#44466](https://github.com/sgl-project/sglang/pull/44466) `[Fix] attention: Keep shared-KV verify split partials in FP32` | bug,infra,perf | ? | - |
| - | [#44526](https://github.com/sgl-project/sglang/pull/44526) `[Feat] linker: Support runtime attach and detach of the unified cache external linker` | infra,perf | ? | - |
| - | [#44701](https://github.com/sgl-project/sglang/pull/44701) `[Fix] deterministic: Disable mixed chunked prefill` | bug,infra | ? | - |
| - | [#44806](https://github.com/sgl-project/sglang/pull/44806) `[Fix] minimax-h3: fix AdaLN cache slot leak on preparation failure` | bug,infra,perf | ? | - |
| - | [#44851](https://github.com/sgl-project/sglang/pull/44851) `[Feat] gemma4: Support encoder-free text serving` | infra,nvidia | ? | - |
| - | [#44859](https://github.com/sgl-project/sglang/pull/44859) `[Fix] multimodal: Clear the embedding cache in Scheduler.flush_cache` | bug,infra,perf | ? | - |
| - | [#45206](https://github.com/sgl-project/sglang/issues/45206) `Arbitrary local file read via image_url/video_url/audio_url bypasses the media SSRF allowlist` |  | ? | - |
| - | [#45237](https://github.com/sgl-project/sglang/pull/45237) `[Perf] diffusion: Fold the Cosmos3 audio tokenizer weight norm at load` | infra,perf | ? | - |
| - | [#45337](https://github.com/sgl-project/sglang/pull/45337) `[Feat] disaggregation: Support prefill_complete with a pipeline-parallel prefill and send its Success from the` | infra | ? | - |
| - | [#45394](https://github.com/sgl-project/sglang/pull/45394) `[Feat] diffusion/disaggregation: Add declarative stage deployments` | infra,perf | ? | - |
| P1 | [#45465](https://github.com/sgl-project/sglang/pull/45465) `[Perf] [AMD] deepseek-v4.1: speed up encoder SWA replay on HIP (draft SWA ring, folded replay, in-place decode` | infra,perf,rocm | main | - |
| - | [#45520](https://github.com/sgl-project/sglang/pull/45520) `[Fix] [NVIDIA] modelopt-nvfp4: Resolve the MoE runner once per layer, on the worker's GPU` | bug,infra,nvidia,quant | ? | - |
| - | [#45558](https://github.com/sgl-project/sglang/pull/45558) `[Fix] multimodal: Restrict local media reads with a path allowlist` | bug,infra | ? | - |
| - | [#45569](https://github.com/sgl-project/sglang/issues/45569) `[Feature] Support symmetric static compressed-tensors W8A8 on Ascend` | quant | ? | - |
| - | [#45816](https://github.com/sgl-project/sglang/issues/45816) `[RFC] Complete migration to the shared api.v1 backend API` |  | ? | - |
| - | [#46268](https://github.com/sgl-project/sglang/pull/46268) `[Fix] deterministic: Run the MoE routing functions eagerly in batch-invariant mode` | bug,infra | ? | - |
| - | [#46293](https://github.com/sgl-project/sglang/issues/46293) `[Bug] minimax-m2 streaming: next invoke's parameters overwrite the current call's arguments when one delta spa` |  | ? | - |
| - | [#46397](https://github.com/sgl-project/sglang/pull/46397) `[Fix] [AMD] deterministic: Batch-invariant MiniMax sparse-attention decode` | bug,infra,perf,rocm | ? | - |
| - | [#46418](https://github.com/sgl-project/sglang/issues/46418) `[Bug] JIT link fails with the pip CUDA toolkit: -L$CUDA_HOME/lib64 -lcudart doesn't match its lib/libcudart.so` | nvidia | ? | - |
| - | [#46470](https://github.com/sgl-project/sglang/pull/46470) `[Feat] weight_cache: Add protocol version checks` | infra | ? | - |
| - | [#46614](https://github.com/sgl-project/sglang/pull/46614) `[Refactor] pd: Extract NixlTransport behind the common Transport interface` | infra | ? | - |
| - | [#46631](https://github.com/sgl-project/sglang/pull/46631) `[Perf] [NVIDIA] qsa: Share compressed-key reads across the four verify rows of a request` | nvidia,perf | ? | - |
| - | [#46683](https://github.com/sgl-project/sglang/pull/46683) `[Feat] mem_cache: Support prompt-only hybrid cache tracking` | infra,perf | ? | - |
| - | [#46783](https://github.com/sgl-project/sglang/pull/46783) `[Test] tests: Fix tests broken by recent refactors and pytest helper collection` | bug,infra,nvidia,quant | ? | - |
| P0 | [#46808](https://github.com/sgl-project/sglang/pull/46808) `[Perf] [AMD] spec: Sort-free top-p and many-row softmax for HIP verify` | infra,perf,rocm | main | - |
| - | [#46810](https://github.com/sgl-project/sglang/pull/46810) `[Fix] tool_call: Resolve dangling $defs refs in tool-call grammar schemas` | bug,infra | ? | - |
| - | [#46822](https://github.com/sgl-project/sglang/pull/46822) `[Fix] [AMD] dsa: Skip the indexer on eager idle ranks` | bug,infra,rocm | ? | - |
| - | [#46834](https://github.com/sgl-project/sglang/pull/46834) `[Feat] [MUSA] fa3: Add the full backend implementation` | nvidia,perf | ? | - |
| - | [#47017](https://github.com/sgl-project/sglang/pull/47017) `[Feat] [Intel] kernel: Add Conv1D kernel for CPU` | infra,perf | ? | - |
| - | [#47189](https://github.com/sgl-project/sglang/pull/47189) `[Fix] [CPU] auto_round: Read packed_modules_mapping in AutoRoundConfig.from_config so fused layers follow chec` | bug,infra,nvidia,perf | ? | - |
| - | [#47243](https://github.com/sgl-project/sglang/pull/47243) `[Fix] encoder: Prevent scheduler crash on Encoder failure` | bug,infra | ? | - |
| - | [#47279](https://github.com/sgl-project/sglang/pull/47279) `[Feat] dflash: Support Nemotron Bolt E4B BF16 GGUF drafters` | infra,quant | ? | - |
| P1 | [#47309](https://github.com/sgl-project/sglang/pull/47309) `[Perf] [AMD] dsa: Row-split the DCP indexer and run owned sparse MLA on the aiter asm kernel` | infra,perf,rocm | main | - |
| - | [#47370](https://github.com/sgl-project/sglang/pull/47370) `[Doc] [XPU] Cookbook: Update to the cookbook for models supported by Intel Arc Pro B-Series GPUs` | infra,nvidia,perf | ? | - |
| - | [#47402](https://github.com/sgl-project/sglang/pull/47402) `[Fix] openai: Keep a pre-tokenized chat request's images at expansion start 0` | bug | ? | - |
| P1 | [#47412](https://github.com/sgl-project/sglang/pull/47412) `[Fix] [AMD] deterministic: Run block-FP8 linears through Triton on ROCm` | bug,infra,quant,rocm | main | - |
| P1 | [#47414](https://github.com/sgl-project/sglang/pull/47414) `[Fix] [AMD] deterministic: Run block-FP8 MoE experts through the Triton runner on gfx950` | bug,infra,quant,rocm | main | - |
| - | [#47455](https://github.com/sgl-project/sglang/pull/47455) `[Perf] HiSparse: Reduce redundant DSA index-K memory to increase decode capacity` | infra,perf | ? | - |
| - | [#47588](https://github.com/sgl-project/sglang/pull/47588) `[Feat] sail: support DeepGEMM GEMM/MoE backends [4/N]` | infra,perf,quant,rocm | ? | - |
| - | [#47674](https://github.com/sgl-project/sglang/pull/47674) `[Feat] multimodal: GLM-5.3 token-space strategy for images (sglang-miles)` |  | ? | - |
| - | [#47891](https://github.com/sgl-project/sglang/pull/47891) `[Feat] [XPU] graph: add context-aware support for XPU graph` | infra,nvidia | ? | - |
| - | [#47920](https://github.com/sgl-project/sglang/pull/47920) `[Fix] qwen: Support prefill CP with whole-expert EP and optimize NIXL KV transfers` | bug,infra,perf | ? | - |
| - | [#48033](https://github.com/sgl-project/sglang/pull/48033) `[Feat] embedding: Add Cohere-compatible /v2/embed API` | infra | ? | - |
| - | [#48034](https://github.com/sgl-project/sglang/pull/48034) `[Fix] function_call: Parse null and exponent numbers in Gemma4 tool calls` | bug,infra | ? | - |
| P1 | [#48042](https://github.com/sgl-project/sglang/pull/48042) `[Perf] [AMD] hicache: Default the all-layer MLA transfer ops to the MLA block quota` | infra,perf,rocm | main | - |
| - | [#48072](https://github.com/sgl-project/sglang/pull/48072) `[Perf] [NVIDIA] dp-attention: Route the padding rows of the TP-MoE gather to no expert` | infra,nvidia,perf,quant | ? | - |
| P1 | [#48083](https://github.com/sgl-project/sglang/pull/48083) `[Fix] [AMD] attention: Default deterministic inference to Triton on HIP` | bug,infra,rocm | main | - |
| - | [#48232](https://github.com/sgl-project/sglang/issues/48232) `[RFC] Engine-free render service for sglang-processor over gRPC (Lower/Respond), including Messages and Respon` |  | ? | - |
| - | [#48255](https://github.com/sgl-project/sglang/pull/48255) `[Feat] routed-experts: routed_experts_start_len=-1 returns one row per generated token` | infra | ? | - |
| - | [#48390](https://github.com/sgl-project/sglang/pull/48390) `[Feat] bailing: add TP-only FP8 and native Ling3 serving support` | infra,quant | ? | - |
| - | [#48400](https://github.com/sgl-project/sglang/pull/48400) `[Chore] [AMD] Triton3.9: triton3.9 for rocm10 gfx950` | nvidia,perf,quant,rocm | ? | - |
| P0 | [#48428](https://github.com/sgl-project/sglang/pull/48428) `[Fix] batch_invariant_ops: Cap the mean kernel's grid so large outputs launch on ROCm` | bug,infra,perf,rocm | main | - |
| - | [#48505](https://github.com/sgl-project/sglang/pull/48505) `[Perf] [AMD] dsa: Route the DCP prefill by its wire bytes` | infra,perf,rocm | ? | - |
| - | [#48579](https://github.com/sgl-project/sglang/pull/48579) `[Perf] io_struct: Validate an input_embeds body against one union member` | infra,perf | ? | - |
| P0 | [#48620](https://github.com/sgl-project/sglang/pull/48620) `[Fix] [AMD] JIT: Port per-token group FP8 quantization v2 to ROCm` | bug,infra,perf,quant,rocm | main | - |
| - | [#48648](https://github.com/sgl-project/sglang/pull/48648) `[Perf] [AMD] Qwen4-Exp/HC: Fuse decode-sized hyper-connection norm and inject into FlyDSL mix` | infra,perf,rocm | ? | - |
| - | [#48653](https://github.com/sgl-project/sglang/pull/48653) `[Feat] [MLU] platforms: Add tensor IPC support for weight updates` | infra | ? | - |
| - | [#48657](https://github.com/sgl-project/sglang/pull/48657) `[Fix] rl: One tensor weight payload per engine rank under pipeline parallelism` | bug,infra | ? | - |
| - | [#48842](https://github.com/sgl-project/sglang/pull/48842) `[Feat] dflash: Enable FA3 draft KV rings and NIXL PD transfer` | infra,nvidia | ? | - |
| - | [#48850](https://github.com/sgl-project/sglang/pull/48850) `[Fix] deepseek_v4: Capture decoder-tail graphs at startup, never on a step a DP rank skips` | bug,infra | ? | - |
| - | [#48874](https://github.com/sgl-project/sglang/pull/48874) `[Fix] [NPU] mooncake: Pair DSV4 and MLA KV buffers by global layer ID` | bug,infra,nvidia,perf,quant,rocm | ? | - |
| P0 | [#48875](https://github.com/sgl-project/sglang/pull/48875) `[Fix] [AMD] GLM-5.3-Flash: Let breakable prefill graphs replay cached-prefix extends` | bug,infra,perf,rocm | main | - |
| - | [#48890](https://github.com/sgl-project/sglang/pull/48890) `[Perf] diffusion/lora: Keep base weights only while merged` | infra,perf | ? | - |
| - | [#48932](https://github.com/sgl-project/sglang/pull/48932) `[Feat] [Apple] mps: Size the Unlimited-OCR v2 KV pool in document windows and add an opt-in warmup` | infra,perf | ? | - |
| - | [#48943](https://github.com/sgl-project/sglang/pull/48943) `[Feat] nemotron_labs_diffusion: Add AR and block-diffusion support` | infra,perf | ? | - |
| - | [#48967](https://github.com/sgl-project/sglang/issues/48967) `[Bug] [AMD] decode attention: MLA-shaped Triton decode returns NaN / wrong rows on ragged batches (gfx1151)` | bug,risk,rocm | ? | - |
| - | [#49080](https://github.com/sgl-project/sglang/pull/49080) `[Perf] diffusion: Extend NVENC video encoding to Wan2.1, LTX-2, SANA-WM, and MiniMax-H3` | infra,perf | ? | - |
| - | [#49114](https://github.com/sgl-project/sglang/pull/49114) `[Fix] model_runner: Cast input_embeds to the model dtype` | bug,infra | ? | - |
| - | [#49228](https://github.com/sgl-project/sglang/pull/49228) `[Feat] [MLU] ops: Add fused operator support` | infra,perf | ? | - |
| P1 | [#49339](https://github.com/sgl-project/sglang/pull/49339) `[Fix] [AMD] custom-all-reduce: Support expandable segments` | bug,infra,rocm | main | - |
| - | [#49341](https://github.com/sgl-project/sglang/pull/49341) `[Feat] NPU: support shared-expert fusion across MoE A2A backends` | infra,perf | ? | - |
| - | [#49403](https://github.com/sgl-project/sglang/issues/49403) `[Bug] EAGLE/EAGLE3 verify applies repetition_penalty to only one token per step, so speculative output differs` |  | ? | - |
| - | [#49571](https://github.com/sgl-project/sglang/pull/49571) `[Feat] flashinfer-autotune: Capture decode graphs from stored tactics only` | infra,nvidia,perf | ? | - |
| - | [#49625](https://github.com/sgl-project/sglang/pull/49625) `[Feat] openai: Support DSV4.1 dynamic tools in Responses and Messages` | infra | ? | - |
| - | [#49680](https://github.com/sgl-project/sglang/pull/49680) `[Fix] mistral_eagle: Use mm_input_embeds in the draft's prefill for multimodal requests` | bug,infra | ? | - |
| - | [#49683](https://github.com/sgl-project/sglang/pull/49683) `[Fix] tokenizer_manager: Reject input_embeds requests when speculative decoding is enabled` | bug,infra | ? | - |
| - | [#49708](https://github.com/sgl-project/sglang/pull/49708) `[Perf] diffusion: Encode large compressed PNG outputs in parallel strips` | infra,perf | ? | - |
| - | [#49773](https://github.com/sgl-project/sglang/pull/49773) `[Doc] hicache: Document buffer_only anchor-lock cap and DP-attention scaling of schedule conservativeness` |  | ? | - |
| - | [#49777](https://github.com/sgl-project/sglang/pull/49777) `[Refactor] scheduler: Add the guards for aborting a request on receipt` | infra | ? | - |
| - | [#49782](https://github.com/sgl-project/sglang/pull/49782) `[Fix] [Intel] gemma4-diffusion: Serve DiffusionGemma on Intel XPU` | bug,infra,nvidia,perf,quant | ? | - |
| - | [#49812](https://github.com/sgl-project/sglang/pull/49812) `[Fix] [AMD] deterministic: Batch-invariant mHC pre for GLM-5.3 on ROCm` | bug,infra,perf,rocm | ? | - |
| - | [#49827](https://github.com/sgl-project/sglang/pull/49827) `[Perf] [NVIDIA] minimax-h3: add prepared QKV exchange for dense and SubBlock Sage` | bug,infra,nvidia,perf,quant | ? | - |
| - | [#49854](https://github.com/sgl-project/sglang/pull/49854) `[Refactor] scheduler: Run the scheduler on the forward stream when it does not run ahead of forwards` | infra | ? | - |
| - | [#49856](https://github.com/sgl-project/sglang/pull/49856) `[Chore] http_server: Dead code clean up` | infra | ? | - |
| - | [#49863](https://github.com/sgl-project/sglang/pull/49863) `[Refactor] scheduler: Give the PD queues and preemption the retirer explicitly, and read the PD role from conf` | infra | ? | - |
| - | [#49879](https://github.com/sgl-project/sglang/pull/49879) `[Fix] Z-Image: Correct and optimize Ulysses sequence layout` | bug,infra,perf | ? | - |
| - | [#49963](https://github.com/sgl-project/sglang/pull/49963) `[Fix] [AMD] compat: Repair fixture and Torch fallback compatibility` | bug,infra,perf,rocm | ? | - |
| - | [#50021](https://github.com/sgl-project/sglang/pull/50021) `[Fix] nemotron: Apply the NemotronH defaults to Nemotron 3 Nano Omni` | bug,infra | ? | - |
| P1 | [#50024](https://github.com/sgl-project/sglang/pull/50024) `[Perf] [AMD] Qwen3.8-Flash-Next: Pack the FP8 GDN input projections on ROCm` | infra,perf,quant,rocm | main | - |
| - | [#50032](https://github.com/sgl-project/sglang/pull/50032) `[Perf] scheduler: Cut per-step host work in the batch-1 speculative decode loop` | infra,perf | ? | - |
| - | [#50051](https://github.com/sgl-project/sglang/pull/50051) `[Perf] scheduler: Send the last decode output before the prefix-cache insert` | infra,perf | ? | - |
| - | [#50187](https://github.com/sgl-project/sglang/pull/50187) `[Feat] [AMD] model: Add Inkling-2-Small MI35x support` | infra,nvidia,perf,rocm | ? | - |
| - | [#50194](https://github.com/sgl-project/sglang/pull/50194) `[Fix] [NVIDIA] gemm: order the split-K epilogue kernel's cluster hand-offs as FlashInfer #7443 does, and let c` | bug,infra,nvidia,perf | ? | - |
| - | [#50244](https://github.com/sgl-project/sglang/pull/50244) `[Perf] DFLASH: Verify top-k sampled batches on the all-gathered top-k support (opt-in)` | infra,perf | ? | - |
| - | [#50250](https://github.com/sgl-project/sglang/pull/50250) `[Feat] distributed: add torch fallback for variable-size collectives` | infra | ? | - |
| - | [#50275](https://github.com/sgl-project/sglang/pull/50275) `[Feat] [MUSA] docker: Upgrade to Python 3.12 and torch 2.13` | infra,perf | ? | - |
| - | [#50277](https://github.com/sgl-project/sglang/pull/50277) `[Fix] minicpmv: Set loader attributes such as shared_experts_config on the inner model` | bug,infra | ? | - |
| - | [#50319](https://github.com/sgl-project/sglang/pull/50319) `[Fix] modelopt: reject incompatible mixed-precision shared-expert fusion` | bug,infra,nvidia,perf,quant | ? | - |
| - | [#50338](https://github.com/sgl-project/sglang/pull/50338) `[Perf] minimax_m3: Default MXFP8 dense GEMMs to prebuilt CUTLASS outside decode servers` | infra,nvidia,perf,quant | ? | - |
| - | [#50352](https://github.com/sgl-project/sglang/pull/50352) `[Perf] [NVIDIA] fp8: Add Triton block-fp8 GEMM configs for RTX PRO 6000 Server Edition` | nvidia,perf,quant,rocm | ? | - |
| - | [#50380](https://github.com/sgl-project/sglang/pull/50380) `[CI] sglang-kernel: Build and publish only cu134 wheels against torch 2.15.0` | infra,perf | ? | - |
| - | [#50381](https://github.com/sgl-project/sglang/pull/50381) `[CI] sgl-deep-gemm: Build and publish only cu134 wheels against torch 2.15.0` | infra | ? | - |
| - | [#50382](https://github.com/sgl-project/sglang/pull/50382) `[CI] sgl-deep-ep: Build and publish only cu134 wheels against torch 2.15.0` | infra | ? | - |
| - | [#50383](https://github.com/sgl-project/sglang/pull/50383) `[CI] whl-release: Build sgl-flash-mla only as cu134 wheels against torch 2.15.0` | infra | ? | - |
| - | [#50452](https://github.com/sgl-project/sglang/pull/50452) `[Fix] observability: Report a converted decode batch as decode in forward pass metrics` | bug,infra | ? | - |
| - | [#50651](https://github.com/sgl-project/sglang/pull/50651) `[Feat] [NVIDIA] deepseek-v4.1: Honor --dsa-topk-backend flashinfer in the index-layer top-k` | infra,nvidia,perf | ? | - |
| - | [#50697](https://github.com/sgl-project/sglang/pull/50697) `[Fix] [MLU] distributed: Disable custom all-reduce by default` | bug,infra | ? | - |
| - | [#50710](https://github.com/sgl-project/sglang/pull/50710) `[Fix] eplb: Preserve E8M0 scales during expert migration` | bug,infra,quant | ? | - |
| P1 | [#50731](https://github.com/sgl-project/sglang/pull/50731) `[Fix] mem_cache: Restore request padding after KV resume` | bug,infra | main | - |
| - | [#50787](https://github.com/sgl-project/sglang/pull/50787) `[Fix] jit: Correctness and host-check fixes across JIT CUDA kernels` | bug,infra,nvidia,perf,quant | ? | - |
| - | [#50798](https://github.com/sgl-project/sglang/pull/50798) `[Doc] [Intel] cookbook: add validated Xeon recipes for 21 autoregressive models` | infra,nvidia | ? | - |
| - | [#50828](https://github.com/sgl-project/sglang/pull/50828) `[Refactor] jit: Share quant helpers, drop dead code, specialize JIT modules and move host checks to TensorMatc` | infra,perf,quant | ? | - |
| - | [#50889](https://github.com/sgl-project/sglang/pull/50889) `[Feat] [NPU] hicache: Use kv_exchange for MHA KV and Mamba state transfers` | bug,infra | ? | - |
| - | [#50900](https://github.com/sgl-project/sglang/pull/50900) `[Fix] [XPU] graph: make sgl-kernel scratchpads graph-safe with shared workspace and dual compatibility` | bug,infra,nvidia,perf | ? | - |
| - | [#50910](https://github.com/sgl-project/sglang/pull/50910) `[Perf] [AMD] flux2.dev: Exchange K/V over device IPC instead of two NCCL all-gathers in 2-rank K/V-gather SP` | bug,infra,nvidia,perf,rocm | ? | - |
| - | [#50944](https://github.com/sgl-project/sglang/pull/50944) `[Refactor] multimodal_gen: Share request-size alignment across sampling params (1/5: hook + Anima)` | infra,perf | ? | - |
| - | [#50948](https://github.com/sgl-project/sglang/pull/50948) `[Fix] mooncake: Report L3 bandwidth from the bytes each call moved` | bug,infra,perf | ? | - |
| P1 | [#50949](https://github.com/sgl-project/sglang/pull/50949) `[Fix] [AMD] mxfp4_quant_rows: Make the scale column offset rank-1 for Triton 3.9` | bug,infra,perf,quant,rocm | main | - |
| P1 | [#50950](https://github.com/sgl-project/sglang/pull/50950) `[Fix] [AMD] gluon: Use shared_memory_descriptor.reinterpret for Triton 3.9` | bug,infra,nvidia,perf,rocm | main | - |
| - | [#50954](https://github.com/sgl-project/sglang/pull/50954) `[Perf] mem_cache: Let the per-path Mamba state cap count host copies` | infra,perf | ? | - |
| - | [#50961](https://github.com/sgl-project/sglang/pull/50961) `[Perf] diffusion: Cosmos3 simulation model perf optimization` | infra,perf | ? | - |
| - | [#50975](https://github.com/sgl-project/sglang/pull/50975) `[Feat] [NPU] moe: Support lplb on npu` | infra | ? | - |
| - | [#50985](https://github.com/sgl-project/sglang/pull/50985) `[Doc] [Ascend] deepseek-v4_1: Add Ascend NPU deployment instructions` | infra | ? | - |
| - | [#50987](https://github.com/sgl-project/sglang/pull/50987) `[Fix] moe: Make biased top-k symbolic-shape safe` | bug,infra | ? | - |
| P0 | [#51001](https://github.com/sgl-project/sglang/pull/51001) `[Perf] [AMD] deepseek-v4.1: Serve group32 FP8 dense linears from a BF16 weight expansion on gfx942` | infra,perf,quant,rocm | main | - |
| P1 | [#51043](https://github.com/sgl-project/sglang/pull/51043) `[Fix] [AMD] dsv4: detect the routed-expert layout from the Hub when the checkpoint is not cached yet` | bug,rocm | amd_march | - |
| P1 | [#51047](https://github.com/sgl-project/sglang/pull/51047) `[Fix] moe: take this rank's experts in the fused weight loader when EP > 1` | bug,perf | amd_march | - |
| - | [#51049](https://github.com/sgl-project/sglang/pull/51049) `[Fix] unified_cache: Broadcast packed draft buffers in linker MLA dedup` | bug,infra,perf | ? | - |
| - | [#51096](https://github.com/sgl-project/sglang/issues/51096) `[Bug] `extend_attention_fwd_unified` reads the wrong tree-mask bits on sliding-window layers` |  | ? | - |
| - | [#51109](https://github.com/sgl-project/sglang/issues/51109) `[Bug] `mamba_chunk_scan_combined`: token offsets wrap in `_chunk_state_varlen_kernel` and `_chunk_scan_fwd_ker` |  | ? | - |
| - | [#51125](https://github.com/sgl-project/sglang/pull/51125) `[Fix] encoder: Close video decoders on every exit of the video loading path` | bug,infra | ? | - |
| - | [#51139](https://github.com/sgl-project/sglang/pull/51139) `[Fix] encoder: Report an unsent embedding and a missing port over gRPC instead of answering success` | bug | ? | - |
| - | [#51143](https://github.com/sgl-project/sglang/pull/51143) `[Fix] compressed-tensors: Run W4A16 MoE experts with a GELU activation (Gemma 4)` | bug,infra,nvidia,quant | ? | - |
| - | [#51146](https://github.com/sgl-project/sglang/pull/51146) `[Perf] [NVIDIA] allreduce: Stop auto-enabling FlashInfer AllReduce Fusion on SM90` | infra,nvidia,perf | ? | - |
| - | [#51155](https://github.com/sgl-project/sglang/pull/51155) `[Feat] [AMD] diffusion: Use aiter's TDM GEMM for BF16/FP16 linears on gfx1250` | infra,perf,rocm | ? | - |
| - | [#51156](https://github.com/sgl-project/sglang/pull/51156) `[Feat] rust-server: Serve Qwen3-VL video on /generate and chat` | infra | ? | - |
| - | [#51185](https://github.com/sgl-project/sglang/pull/51185) `[Feat] [NPU] glm5: Add interleaved prefill CP for GLM-5.3-Flash` | infra | ? | - |
| - | [#51189](https://github.com/sgl-project/sglang/pull/51189) `[Fix] diffusion: Exit the worker after a fatal error in a grouped sequential request` | bug,infra,perf | ? | - |
| - | [#51216](https://github.com/sgl-project/sglang/pull/51216) `[Fix] qwen4: Align fused verify state rows with PP commit` | bug,infra,perf | ? | - |
| - | [#51236](https://github.com/sgl-project/sglang/pull/51236) `[Feat] ernie55: Serve the Python chat template, FP4 MegaMoE and DSpark FP8 draft` | infra,quant | ? | - |
| P1 | [#51250](https://github.com/sgl-project/sglang/pull/51250) `[Perf] [AMD] kimi-k3.1: Drop the FP4 DSA prefill indexer's ks.cpu() readback` | infra,perf,quant,rocm | main | - |
| - | [#51255](https://github.com/sgl-project/sglang/pull/51255) `[Fix] disaggregation: Keep a decode HiCache restore pending when its load-back is deferred` | bug,infra | ? | - |
| P1 | [#51265](https://github.com/sgl-project/sglang/pull/51265) `[Perf] [AMD] scheduler: DP prefill coalescer mode for the prefill delayer (1/5)` | infra,perf,rocm | main | - |
| P1 | [#51269](https://github.com/sgl-project/sglang/pull/51269) `[Perf] [AMD] dsv41: Gather routed MXFP8 rows for the DP MoE (5/5)` | infra,perf,quant,rocm | main | - |
| - | [#51271](https://github.com/sgl-project/sglang/issues/51271) `[Bug] gc: Long-GC warning hook walks the whole heap three times inside the GC callback` |  | ? | - |
| - | [#51272](https://github.com/sgl-project/sglang/pull/51272) `[Fix] gc: Don't walk the heap in the long-GC warning callback` | bug,infra | ? | - |
| - | [#51285](https://github.com/sgl-project/sglang/pull/51285) `[Fix] mamba: Use 64-bit chunk offsets in packed prefill` | bug,infra,perf | ? | - |
| - | [#51369](https://github.com/sgl-project/sglang/pull/51369) `[Refactor] [AMD] kimi-k3: Compose KimiK3MoE's gfx950 paths instead of a mixin` | infra,rocm | ? | - |
| - | [#51381](https://github.com/sgl-project/sglang/pull/51381) `[Feat] hicache: Add KVCR storage backend with peer reuse` | infra,perf | ? | - |
| - | [#51400](https://github.com/sgl-project/sglang/pull/51400) `[Feat] lora: serve DeepSeek-V4/V4.1 routed-expert adapters` |  | ? | - |
| - | [#51402](https://github.com/sgl-project/sglang/pull/51402) `[Refactor] plugins: add flashinfer support as platform capability` | infra,nvidia | ? | - |
| - | [#51428](https://github.com/sgl-project/sglang/pull/51428) `[Fix] deps: Raise fastokens floor to >=0.3.5 to avoid an HTTP-process deadlock` | bug,infra,risk | ? | - |
| - | [#51429](https://github.com/sgl-project/sglang/pull/51429) `[CI] megakernel: Select per-model GB300 and B300 runners` | infra,nvidia | ? | - |
| - | [#51431](https://github.com/sgl-project/sglang/pull/51431) `[Fix] hf3fs: Align _batch_get file_results with batch_indices on partial L3 hits` | bug,infra | ? | - |
| - | [#51435](https://github.com/sgl-project/sglang/pull/51435) `[Fix] diffusion: Load Kohya/musubi Qwen-Image and Z-Image LoRAs` | bug,infra,perf | ? | - |
| P0 | [#51449](https://github.com/sgl-project/sglang/pull/51449) `[Fix] attention: Read the sliding-window tree mask at the window's columns in the unified extend kernel` | bug,infra,perf | main | - |
| - | [#51452](https://github.com/sgl-project/sglang/pull/51452) `[Fix] diffusion: Load ComfyUI FLUX.2 LoRAs saved with a diffusion_model. prefix` | bug,infra,perf | ? | - |
| - | [#51466](https://github.com/sgl-project/sglang/pull/51466) `[Fix] diffusion/flux2: Size multi-reference edits from the first reference image` | bug,infra,perf | ? | - |
| - | [#51469](https://github.com/sgl-project/sglang/pull/51469) `[Perf] [AMD] diffusion: Tune the gfx1250 TDM GEMM tile and write FLUX.2 attention straight into the output pro` | infra,perf,rocm | ? | - |
| - | [#51472](https://github.com/sgl-project/sglang/issues/51472) `[Bug] [NVIDIA] DSA dense-prefill threshold is ignored on SM120 despite native FA4 support` | nvidia | ? | - |
| - | [#51473](https://github.com/sgl-project/sglang/pull/51473) `[Feat] [NVIDIA] attention: Support DSA dense prefill on SM120` | infra,nvidia | ? | - |
| P0 | [#51489](https://github.com/sgl-project/sglang/pull/51489) `[Perf] [AMD] dsa: Run mla_v_absorb on the transposed w_vc that DeepSeek-style loaders keep` | infra,perf,rocm | main | - |
| - | [#51501](https://github.com/sgl-project/sglang/pull/51501) `[Fix] diffusion/loader: Fix direct GPU loading of VAEs with non-persistent buffers` | bug,infra,perf | ? | - |
| P1 | [#51524](https://github.com/sgl-project/sglang/pull/51524) `[CI] [AMD] ci: Run 122 more kernel tests per PR on AMD, as CUDA does` | infra,nvidia,perf,quant,rocm | main | - |
| - | [#51526](https://github.com/sgl-project/sglang/pull/51526) `[Fix] MXFP4: Reduce peak memory during Humming weight preprocessing` | bug,infra,quant | ? | - |
| - | [#51555](https://github.com/sgl-project/sglang/issues/51555) `[Bug] Arbitrary Directory Creation and File Overwrite via `extra_sampling_params` in `POST /rollout/generate`` |  | ? | - |
| - | [#51564](https://github.com/sgl-project/sglang/pull/51564) `[Fix] diffusion: Block arbitrary file writes via extra_sampling_params in /rollout/generate` | bug,infra,perf | ? | - |
| - | [#51573](https://github.com/sgl-project/sglang/pull/51573) `[Feat] classify: Return per-token predictions for token classifiers` | infra,quant | ? | - |
| - | [#51578](https://github.com/sgl-project/sglang/pull/51578) `[Fix] fp8: Accept pre-quantized MXFP8 experts in a weight update` | bug,infra,quant | ? | - |
| - | [#51588](https://github.com/sgl-project/sglang/pull/51588) `[Fix] custom-ar-v2: Build the communicator during CUDA graph capture` | bug,infra,nvidia | ? | - |
| - | [#51596](https://github.com/sgl-project/sglang/pull/51596) `[Perf] [NVIDIA] minimax-m3.1: Overlap the routed-input NVFP4 quant with the router GEMM` | infra,nvidia,perf,quant | ? | - |
| - | [#51599](https://github.com/sgl-project/sglang/pull/51599) `[Fix] spec: Keep the post-verify graphs' outputs out of the shared graph pool` | bug,infra | ? | - |
| - | [#51610](https://github.com/sgl-project/sglang/pull/51610) `[Perf] [NVIDIA] fp8: route small-M SM120 rowwise GEMMs to PyTorch` | infra,nvidia,perf,quant | ? | - |
| - | [#51618](https://github.com/sgl-project/sglang/pull/51618) `[Perf] [NVIDIA] batch-invariant: Run deterministic BF16 GEMMs on FlashInfer's batch-invariant mm_bf16` | infra,nvidia,perf | ? | - |
| - | [#51622](https://github.com/sgl-project/sglang/pull/51622) `[Feat] rust-server: Fall back to the Python MM processor` | infra | ? | - |
| P0 | [#51623](https://github.com/sgl-project/sglang/pull/51623) `[Fix] minimax-m3: Give the vision tower the `device` the DP encoder reads on an empty rank` | bug,infra,rocm | main | - |
| - | [#51651](https://github.com/sgl-project/sglang/issues/51651) `[Bug] Qwen3.5-9B fails to start with --enable-torch-compile: decode CUDA graph capture OOMs at bs=32 on a mult` | nvidia | ? | - |
| - | [#51690](https://github.com/sgl-project/sglang/pull/51690) `[Perf] [NVIDIA] megakernel-binding: Skip the Protocol check in megakernel_can_run_graph without a tensor entry` | infra,nvidia,perf | ? | - |
| - | [#51701](https://github.com/sgl-project/sglang/issues/51701) `[Bug] Unvalidated URLs in multimodal_gen /v1/videos (video_path, input_reference/image_path, control_path) lea` |  | ? | - |
| P1 | [#51709](https://github.com/sgl-project/sglang/pull/51709) `[Fix] gdn: Stop torch.compile from cloning the state and KV pools` | bug,infra,perf | main | - |
| - | [#51710](https://github.com/sgl-project/sglang/pull/51710) `[CI] test-kits: Report their metrics through dump_metric` | infra | ? | - |
| - | [#51717](https://github.com/sgl-project/sglang/pull/51717) `[Fix] gemma4: Keep source timestamps for sampled video frames` | bug,infra | ? | - |
| - | [#51720](https://github.com/sgl-project/sglang/pull/51720) `[Fix] pd: Agree on requested abort vs error across PP and attention CP ranks` | bug,infra | ? | - |
| - | [#51728](https://github.com/sgl-project/sglang/pull/51728) `[Feat] weight_cache: Add the load-diff format: walk, storages, values as data` | infra | ? | - |
| - | [#51738](https://github.com/sgl-project/sglang/pull/51738) `[Fix] media: Block SSRF through client media URLs in the diffusion and LLM servers` | bug,infra,perf | ? | - |
| P0 | [#51746](https://github.com/sgl-project/sglang/pull/51746) `[Perf] [AMD] quantization/fp8: Use the CK bpreshuffle GEMM for dense block-FP8 on gfx942` | infra,perf,quant,rocm | main | - |
| - | [#51754](https://github.com/sgl-project/sglang/pull/51754) `[Feat] rust-server: Accept the encoder an external router selected` | infra | ? | - |
| - | [#51776](https://github.com/sgl-project/sglang/pull/51776) `[Fix] encoder: Drain blocking transfers during event-loop shutdown` | bug,infra | ? | - |
| - | [#51777](https://github.com/sgl-project/sglang/issues/51777) `[Bug] Gemma 4 Triton image masks make full-attention layers bidirectional` | rocm | ? | - |
| P0 | [#51778](https://github.com/sgl-project/sglang/pull/51778) `[Fix] gemma4: Scope Triton image masks to sliding layers` | bug,infra,rocm | main | - |
| - | [#51780](https://github.com/sgl-project/sglang/pull/51780) `[Feat] linker: synchronize cache flushes across pipeline stages` | infra,perf | ? | - |
| - | [#51820](https://github.com/sgl-project/sglang/pull/51820) `[Fix] speculative: Run custom logit processors on each verify row's own history` | bug,infra,perf | ? | - |
| - | [#51821](https://github.com/sgl-project/sglang/pull/51821) `[Fix] multimodal: Match the uncached RGB conversion on artifact cache misses` | bug,infra,perf | ? | - |
| - | [#51822](https://github.com/sgl-project/sglang/pull/51822) `[Fix] multimodal: Decode standard CUDA JPEG inputs as RGB` | bug,infra,nvidia | ? | - |
| - | [#51828](https://github.com/sgl-project/sglang/issues/51828) `[Bug] Gemma 4 malformed vision features reach model forward and terminate the scheduler` |  | ? | - |
| - | [#51829](https://github.com/sgl-project/sglang/pull/51829) `[Fix] gemma4: Reject malformed vision features before scheduling` | bug,infra | ? | - |
| - | [#51843](https://github.com/sgl-project/sglang/pull/51843) `[Fix] attn-tp: Run prefill-graph replays unscattered` | bug,infra | ? | - |
| - | [#51857](https://github.com/sgl-project/sglang/pull/51857) `[Perf] diffusion: Drop FLUX.2 packed QK fusion's static arch and head-count gates` | infra,perf | ? | - |
| - | [#51865](https://github.com/sgl-project/sglang/issues/51865) `[Feature] muse-spark: trtllm_mha is ~12% faster than the default fa3 on H200 (TP8/EP8, FP8 KV, DFLASH)` | nvidia,perf,quant | ? | - |
| - | [#51866](https://github.com/sgl-project/sglang/issues/51866) `[Feature] muse-spark: Cap Marlin M blocks at 16 rows for small batches under EP` | quant | ? | - |
| P1 | [#51894](https://github.com/sgl-project/sglang/pull/51894) `[Fix] [AMD] distributed: Reuse TP communicators for full-width DCP` | bug,infra,rocm | main | - |
| - | [#51917](https://github.com/sgl-project/sglang/pull/51917) `[Feat] lora: Add row-scaled FP8 CuTeDSL GEMMs for LoRA MoE (1/9)` | perf,quant | ? | - |
| - | [#51918](https://github.com/sgl-project/sglang/pull/51918) `[Feat] lora: Add routed quantizers and fused activation for LoRA MoE (2/9)` | perf,quant | ? | - |
| - | [#51919](https://github.com/sgl-project/sglang/pull/51919) `[Feat] lora: Add the SM100 block-scaled CuTeDSL GEMM for LoRA MoE (3/9)` | nvidia,perf,quant | ? | - |
| - | [#51920](https://github.com/sgl-project/sglang/pull/51920) `[Refactor] lora: Share LoRA MoE row-domain providers (4/9)` | nvidia,quant | ? | - |
| - | [#51921](https://github.com/sgl-project/sglang/pull/51921) `[Feat] lora: Add FP8 scale variants and block-scaled LoRA MoE providers (5/9)` | quant | ? | - |
| - | [#51922](https://github.com/sgl-project/sglang/pull/51922) `[Feat] lora: Wire quantized experts to explicit LoRA MoE runners (6/9)` | nvidia,perf,quant | ? | - |
| - | [#51923](https://github.com/sgl-project/sglang/pull/51923) `[Feat] lora: Resolve the default MoE runner for expert LoRA adapters (7/9)` |  | ? | - |
| - | [#51924](https://github.com/sgl-project/sglang/pull/51924) `[Perf] lora: Tune LoRA MoE plans and Marlin execution (8/9)` | perf,quant | ? | - |
| - | [#51938](https://github.com/sgl-project/sglang/pull/51938) `[Feat] spec: DFly speculative decoding for Hunyuan-4-Flash` | infra | ? | - |
| - | [#51940](https://github.com/sgl-project/sglang/pull/51940) `[Fix] diffusion: Keep MiniMax-H3's Qwen3-VL vision tower independent of the encoder TP width` | bug,infra,perf | ? | - |
| - | [#51948](https://github.com/sgl-project/sglang/pull/51948) `[Test] diffusion: Check that popular Hub LoRAs reach the layers they train` | infra,perf | ? | - |
| - | [#51949](https://github.com/sgl-project/sglang/pull/51949) `[Fix] diffusion/media: Scope temporary inputs to the request lifetime` | bug,infra,perf | ? | - |
| - | [#51958](https://github.com/sgl-project/sglang/pull/51958) `[Feat] [NVIDIA] hicache: Default to buffer_only staging on GPUs that share host memory` | infra,nvidia,perf | ? | - |
| - | [#51964](https://github.com/sgl-project/sglang/pull/51964) `[Chore] deps: Bump FlashInfer to 0.7.5.post1` | infra,nvidia | ? | - |
| - | [#51966](https://github.com/sgl-project/sglang/pull/51966) `[Perf] diffusion: Shorten a multi-GPU server's startup (lazy PyNccl, shared DiT copy, early peer access, held ` | infra,perf | ? | - |
| - | [#51967](https://github.com/sgl-project/sglang/pull/51967) `[Fix] attention: Default to triton when FlashInfer FA2 can't serve the head dims` | bug,infra,nvidia,rocm | ? | - |
| - | [#51977](https://github.com/sgl-project/sglang/pull/51977) `[Fix] megakernel: Restore Kimi K3 DSpark verification views` | bug,infra | ? | - |
| - | [#51994](https://github.com/sgl-project/sglang/pull/51994) `[Perf] lora: Enqueue the Marlin down GEMM before overlapped LoRA work (9/9)` | infra,perf,quant | ? | - |
| P1 | [#52024](https://github.com/sgl-project/sglang/pull/52024) `[Fix] weight_cache: Route ModelOpt checkpoints to the cache loader and resolve daemon args` | bug,infra,perf,quant | main | - |
| - | [#52059](https://github.com/sgl-project/sglang/issues/52059) `[Bug] [XPU] Startup crash on WSL2 iGPU: torch.xpu.mem_get_info() requires Level Zero Sysman, unavailable under` | bug,nvidia | ? | - |
| - | [#52060](https://github.com/sgl-project/sglang/pull/52060) `[Fix] xpu: fall back to core API when Sysman memory query is unavailable` | bug,infra,nvidia | ? | - |
| - | [#52066](https://github.com/sgl-project/sglang/pull/52066) `[Feat] [NPU] kimi-k3.1: Enable prefill context parallelism` | infra | ? | - |
| - | [#52068](https://github.com/sgl-project/sglang/pull/52068) `[Feat] [NPU] dsa: Shard indexer requests in Decode and Verify` | infra | ? | - |
| - | [#52071](https://github.com/sgl-project/sglang/pull/52071) `[Feat] minicpm5: Add MiniCPM5-15B-A2.5B support` | infra | ? | - |
| - | [#52072](https://github.com/sgl-project/sglang/pull/52072) `[Fix] minicpm5: Recover XML calls and preserve Responses tools` | bug,infra | ? | - |
| - | [#52076](https://github.com/sgl-project/sglang/pull/52076) `[Fix] weight_cache: Destroy the daemon's NCCL communicators before serving` | bug,infra,nvidia,quant | ? | - |
| - | [#52079](https://github.com/sgl-project/sglang/issues/52079) `[Bug] FA4 hd256 on SM90 copies the whole paged KV cache on every call when the cache is a strided view (unifie` | nvidia,perf | ? | - |
| - | [#52080](https://github.com/sgl-project/sglang/pull/52080) `[Perf] [NVIDIA] attention/fa4: Skip the hd256 KV copy on SM90 for strided paged caches` | infra,nvidia,perf | ? | - |
| - | [#52081](https://github.com/sgl-project/sglang/pull/52081) `[Fix] gemma4: Make DFlash drafts work on a Gemma-4 target` | bug,infra | ? | - |
| - | [#52087](https://github.com/sgl-project/sglang/pull/52087) `[Refactor] comm: Unify the fused all-reduce kernels into push / pull templates` | infra,perf | ? | - |
| - | [#52105](https://github.com/sgl-project/sglang/pull/52105) `[Fix] spec: Keep an explicit draft revision for a bundled draft` | bug,infra | ? | - |
| - | [#52115](https://github.com/sgl-project/sglang/pull/52115) `[Fix] kimi-k3: Prepare the fused KDA decode kernel only on CUDA` | bug,infra,nvidia,perf | ? | - |
| - | [#52116](https://github.com/sgl-project/sglang/pull/52116) `[Fix] kimi-k3: Register CuTe DSL TGV tactics only on CUDA` | bug,infra,nvidia | ? | - |
| - | [#52121](https://github.com/sgl-project/sglang/pull/52121) `[Perf] diffusion/qwen-image: Batch the two CFG branches into one forward when the DiT streams` | infra,perf | ? | - |
| - | [#52122](https://github.com/sgl-project/sglang/pull/52122) `[Fix] diffusion/cosmos3: Stream the Nano DiT in auto mode when it does not fit the GPU` | bug,infra,perf | ? | - |
| - | [#52124](https://github.com/sgl-project/sglang/pull/52124) `[Fix] rust-server: Keep Gemma 4 special tokens in chat responses` | bug,infra | ? | - |
| - | [#52125](https://github.com/sgl-project/sglang/pull/52125) `[Fix] rust-server: Resume streamed Gemma 4 reasoning after a tool response` | bug,infra | ? | - |
| - | [#52162](https://github.com/sgl-project/sglang/pull/52162) `[Fix] diffusion/flux3: Load diffusers-format FLUX.3 LoRAs` | bug,infra,perf | ? | - |
| - | [#52165](https://github.com/sgl-project/sglang/pull/52165) `[Feat] dflash: Support Domino transformer corrector heads` | infra,perf | ? | - |
| - | [#52177](https://github.com/sgl-project/sglang/pull/52177) `[Perf] [AMD] diffusion: Assemble a MiniMax-H3 VAE window's tiles in one kernel` | infra,perf,rocm | ? | - |
| - | [#52182](https://github.com/sgl-project/sglang/pull/52182) `[Perf] [NVIDIA] muse-spark: Add a Hopper (H200) serving path with W4A16 MoE, fused attention and prefill SP` | infra,nvidia,perf,quant | ? | - |
| - | [#52208](https://github.com/sgl-project/sglang/issues/52208) `[Bug] AWQ: `modules_to_not_convert` never matches a fused layer, so Qwen3.5/3.6 AWQ attention is built quantiz` | perf,quant,risk | ? | - |
| - | [#52209](https://github.com/sgl-project/sglang/issues/52209) `[Bug] compressed-tensors: models without `packed_modules_mapping` build ignored q/k/v and gate/up layers quant` | infra,quant,risk | ? | - |
| - | [#52223](https://github.com/sgl-project/sglang/pull/52223) `[Feat] diffusion/minimax_h3: Serve pi-H3 2/4-step adapters with decoder-free video` | infra,perf | ? | - |
| P0 | [#52304](https://github.com/sgl-project/sglang/pull/52304) `[Fix] awq: Match modules_to_not_convert against a fused layer's shards` | bug,infra,perf,quant | main | - |
| P0 | [#52305](https://github.com/sgl-project/sglang/pull/52305) `[Fix] compressed-tensors: Expand fused layers in the ignore list without a packed_modules_mapping` | bug,infra,perf,quant | main | - |
| - | [#52346](https://github.com/sgl-project/sglang/pull/52346) `[Fix] diffusion: Gate TP peer partials on a delivered peer write, not the peer-access bit` | bug,infra,perf | ? | - |
| - | [#52347](https://github.com/sgl-project/sglang/pull/52347) `[Perf] diffusion: Default SM12.x attention to cuDNN SDPA with a Torch SDPA fallback` | infra,perf | ? | - |
| - | [#52400](https://github.com/sgl-project/sglang/pull/52400) `[Perf] hunyuan_v4_flash: Length-aware decode top-k for the IndexPool` | infra,perf | ? | - |
| - | [#52402](https://github.com/sgl-project/sglang/pull/52402) `[Feat] hicache: Publish KVCR DRAM residency for Dynamo` | infra,perf | ? | - |
| - | [#52404](https://github.com/sgl-project/sglang/pull/52404) `[Perf] gemma4: Enable the breakable prefill CUDA graph for multimodal Gemma 4` | infra,nvidia,perf | ? | - |
| - | [#52406](https://github.com/sgl-project/sglang/pull/52406) `[Refactor] sampling: Run decode and every speculative verify through one stage order` | infra,perf | ? | - |
| - | [#52410](https://github.com/sgl-project/sglang/pull/52410) `[Fix] sampling: Keep the custom logit processor when SynthID fuses the decode sample` | bug,infra,perf | ? | - |
| - | [#52416](https://github.com/sgl-project/sglang/pull/52416) `[Test] [AMD] diffusion: Skip the CUDA-only mapped-weight snapshot residency tests on ROCm` | infra,nvidia,perf,rocm | ? | - |
| P1 | [#52428](https://github.com/sgl-project/sglang/pull/52428) `[Fix] sampling: Probe and sanitize NaN logits at the same stages on decode and every speculative verify` | bug,infra,risk | main | - |
| - | [#52437](https://github.com/sgl-project/sglang/pull/52437) `[Fix] hicache: Wait for stream-fenced write-back copies before reporting idle` | bug,infra,perf | ? | - |
| - | [#52462](https://github.com/sgl-project/sglang/pull/52462) `[Feat] KVShard: Support HiCache File storage backend` | infra,perf | ? | - |
| - | [#52465](https://github.com/sgl-project/sglang/pull/52465) `[Perf] hicache: Coalesce contiguous pages in the staged write-back` | infra,perf | ? | - |
| - | [#52482](https://github.com/sgl-project/sglang/issues/52482) `[Bug] --radix-eviction-policy priority silently degrades to LRU without --enable-priority-scheduling` | risk | ? | - |
| - | [#52497](https://github.com/sgl-project/sglang/pull/52497) `[Perf] speculative: Keep overlap scheduling for custom logit processors at verify` | infra,perf | ? | - |
| - | [#52502](https://github.com/sgl-project/sglang/pull/52502) `[Feat] kimi_k3: Support --language-model-only for Kimi-K3 and Kimi-K3.1` | infra | ? | - |
| - | [#52514](https://github.com/sgl-project/sglang/issues/52514) `[Bug] NGRAM speculative decoding on a PD decode worker crashes at startup since v0.5.14: `build_disagg_draft_i` | bug | ? | - |
| - | [#52518](https://github.com/sgl-project/sglang/pull/52518) `[Feat] [NPU] kimi-k3.1: Enable DFLASH speculative decoding on Ascend` | infra | ? | - |
| - | [#52522](https://github.com/sgl-project/sglang/pull/52522) `[Perf] diffusion/minimax_h3: Preserve live packed bounds and capture single-GPU varlen attention in BCG` | infra,perf | ? | - |
| - | [#52551](https://github.com/sgl-project/sglang/pull/52551) `[Fix] speculative: Add an NGRAM draft-input builder for PD decode` | bug,infra | ? | - |
| - | [#52565](https://github.com/sgl-project/sglang/pull/52565) `[Refactor] sampling: Keep each request's sampling state in one table written at admission` | infra | ? | - |
| - | [#52588](https://github.com/sgl-project/sglang/pull/52588) `[Perf] diffusion: Leave components LTX-2.5 does not load out of the all-resident auto tier` | infra,perf | ? | - |
| - | [#52600](https://github.com/sgl-project/sglang/pull/52600) `[Perf] diffusion: Size Qwen-Image-2.1-Turbo for the all-resident auto tier` | infra,perf | ? | - |
| - | [#52622](https://github.com/sgl-project/sglang/pull/52622) `[Feat] xpu: Consolidate simple XPU enablements` | infra,nvidia,perf,quant | ? | - |
| - | [#52632](https://github.com/sgl-project/sglang/pull/52632) `[Perf] [NVIDIA] kimi-k3: Push the fused all-reduce up to 2 MB on SM107` | nvidia,perf | ? | - |
| - | [#52633](https://github.com/sgl-project/sglang/pull/52633) `[Fix] benchmark/prefill_only: Fix rerank tokenizer import` | bug,infra,perf | ? | - |
| - | [#52649](https://github.com/sgl-project/sglang/issues/52649) `[Bug] Responses API drops images from function_call_output` |  | ? | - |
| - | [#52650](https://github.com/sgl-project/sglang/pull/52650) `[Fix] responses: Keep images in function_call_output` | bug,infra | ? | - |
| - | [#52653](https://github.com/sgl-project/sglang/pull/52653) `[Fix] attention: Default SM100 MHA to fa4 when trtllm-gen has no kernels for the head dims` | bug,infra,nvidia,perf | ? | - |
| - | [#52661](https://github.com/sgl-project/sglang/pull/52661) `[Refactor] diffusion: [sglang-miles] Record the rollout denoising env from the pos and neg forward kwargs each` | perf | ? | - |
| - | [#52689](https://github.com/sgl-project/sglang/pull/52689) `[Feat] speculative: Support SGLANG_SIMULATE_ACC_LEN in DFly` |  | ? | - |
| - | [#52692](https://github.com/sgl-project/sglang/pull/52692) `[Perf] hunyuan_v4_flash: Fuse the IndexPool target-verify cache update into one kernel` | perf | ? | - |
| - | [#52699](https://github.com/sgl-project/sglang/pull/52699) `[Refactor] pd: Change PP staging counts only through KV manager methods, and add a PP prefill release E2E` | bug,infra | ? | - |
| - | [#52703](https://github.com/sgl-project/sglang/pull/52703) `[Perf] multimodal: Keep text-prefix cache sharing when media spans carry identity` | infra,perf | ? | - |
| - | [#52707](https://github.com/sgl-project/sglang/pull/52707) `[Fix] test: Pin Python mode in the native gRPC multi-tokenizer rejection test` | bug,infra | ? | - |
| - | [#52712](https://github.com/sgl-project/sglang/pull/52712) `[Fix] cache: Preserve caller namespaces in Dynamo KV events` | bug,infra,perf | ? | - |
| - | [#52713](https://github.com/sgl-project/sglang/pull/52713) `[Perf] diffusion/nomas: Keep components resident on large GPUs and make the DiT input contiguous` | infra,perf | ? | - |
| - | [#52743](https://github.com/sgl-project/sglang/pull/52743) `[Feat] [AMD] kernels: Add a TLX kernel backend and move the TLX kernels into their operator groups` | infra,perf,rocm | ? | - |
| P1 | [#52749](https://github.com/sgl-project/sglang/pull/52749) `[Fix] [AMD] kda: Use a plain step loop in the fused verify kernel on ROCm` | bug,infra,perf,rocm | main | - |
| - | [#52751](https://github.com/sgl-project/sglang/pull/52751) `[Feat] [AMD] inkling2: Support Inkling-2-Mini on MI35x` | infra,nvidia,perf,quant,rocm | main | - |
| - | [#52756](https://github.com/sgl-project/sglang/pull/52756) `[Fix] gguf: Shard the GGUF MoE down projection on its input axis` | bug,infra,nvidia,quant | ? | - |
| - | [#52758](https://github.com/sgl-project/sglang/pull/52758) `[Fix] hf_transformers: Atomically publish cached dynamic module files` | bug,infra | ? | - |
| P0 | [#52769](https://github.com/sgl-project/sglang/pull/52769) `[Perf] [AMD] dsv41: OPUS MXFP4 MQA logits for the low-ratio prefill indexer` | infra,perf,quant,rocm | main | - |
| - | [#52774](https://github.com/sgl-project/sglang/pull/52774) `[Feat] [NPU] dsa: Support RoPE0 C8 KV cache for GLM-5.3 Flash` | infra,perf | ? | - |
| - | [#52779](https://github.com/sgl-project/sglang/pull/52779) `[Perf] multimodal: Reduce peak GPU memory for large Kimi image downsampling` | infra,perf | ? | - |
| - | [#52799](https://github.com/sgl-project/sglang/pull/52799) `[Fix] marlin: Apply the router weight on the input in GEMM1 and pass float32 top-k weights` | bug,infra,nvidia,perf,quant | ? | - |
| - | [#52834](https://github.com/sgl-project/sglang/pull/52834) `[Perf] [NPU] qsa: Shard prefill Indexer and Sparse Attention across TP` | infra,perf | ? | - |
| - | [#52839](https://github.com/sgl-project/sglang/pull/52839) `[Fix] Hy4-Flash: Disable reasoning when enable_thinking=false and no effort is specified` | bug,infra | ? | - |
| - | [#52840](https://github.com/sgl-project/sglang/pull/52840) `[Refactor] speculative: one ChainAccept type for the DFlash and DSpark chain accepts` | infra,perf | ? | - |
| - | [#52853](https://github.com/sgl-project/sglang/pull/52853) `[Refactor] speculative: providers supply only local_keys; delete the post-verify runner round trip` | infra,perf | ? | - |
| - | [#52855](https://github.com/sgl-project/sglang/pull/52855) `[Perf] Diffusion: Reuse fixed Anima text K/V within eager denoising` | infra,perf | ? | - |
| - | [#52858](https://github.com/sgl-project/sglang/pull/52858) `[Feat] disaggregation: Support page-sharded DSA KV transfers with NIXL` | infra | ? | - |
| - | [#52863](https://github.com/sgl-project/sglang/pull/52863) `[Feat] disaggregation: Support DSA cache layer splitting with NIXL` | infra,perf | ? | - |
| P1 | [#52870](https://github.com/sgl-project/sglang/pull/52870) `[Refactor] minimax_sparse: Split MiniMax sparse attention into platform/quantization subpackage` | infra,nvidia,quant,rocm | main | - |
| P1 | [#52877](https://github.com/sgl-project/sglang/pull/52877) `[Fix] mxfp4: Pad the CUTLASS MoE weight buffers to whole mxfp4 blocks` | bug,infra,nvidia,quant | main | - |
| - | [#52899](https://github.com/sgl-project/sglang/pull/52899) `[Perf] diffusion: Build every head-group copy width when the Ulysses pipeline first plans` | infra,perf | ? | - |
| P1 | [#52916](https://github.com/sgl-project/sglang/pull/52916) `[Fix] lora: [sglang-miles] Give routed experts their own target modules` | bug | sglang-miles | - |
| - | [#52920](https://github.com/sgl-project/sglang/pull/52920) `[Refactor] megakernel-binding: Offer the SWA key layout through KvPoolView` | infra | ? | - |
| P1 | [#52927](https://github.com/sgl-project/sglang/pull/52927) `[Fix] speculative: Keep superseded chain verify buffers alive for captured graphs` | bug,infra | main | - |
| - | [#52933](https://github.com/sgl-project/sglang/pull/52933) `[Refactor] speculative: one VerifyStep.run call for the tree verifies (EAGLE, NGRAM)` | infra | ? | - |
| - | [#52935](https://github.com/sgl-project/sglang/pull/52935) `[Feat] cookbook: Add per-recipe ratings to the deployment configurator` |  | ? | - |
| - | [#52936](https://github.com/sgl-project/sglang/pull/52936) `[Perf] [NVIDIA] diffusion/pixelumm: Fuse block-FP8 activation quantization on SM103` | infra,nvidia,perf,quant | ? | - |
| - | [#52937](https://github.com/sgl-project/sglang/pull/52937) `[Refactor] speculative: one VerifyStep.run call for the DFlash verify` | infra | ? | - |
| - | [#52938](https://github.com/sgl-project/sglang/pull/52938) `[Refactor] speculative: VerifyStep.adjust and commit for every verify worker, with tree and chain accepts` | infra | ? | - |
| - | [#52942](https://github.com/sgl-project/sglang/pull/52942) `[Fix] diffusion/pi05: Validate dtype early and align core precision` | bug,infra,perf | ? | - |
| - | [#52943](https://github.com/sgl-project/sglang/pull/52943) `[Fix] diffusion/pi05: Skip LeRobot processor state in weight discovery` | bug,infra,perf | ? | - |
| - | [#52946](https://github.com/sgl-project/sglang/pull/52946) `[Perf] disaggregation: Enable TENT RDMA closest_tier_only by default` | infra,perf | ? | - |
| - | [#52954](https://github.com/sgl-project/sglang/pull/52954) `[Fix] hicache: Admit a buffer-mode child whose parent was split while the parent's storage write is in flight` | bug,infra | ? | - |
| - | [#52955](https://github.com/sgl-project/sglang/pull/52955) `[Fix] rust-server: Always send output_ids on /generate frames, empty without tokens` | bug,infra | ? | - |
| - | [#52957](https://github.com/sgl-project/sglang/pull/52957) `[Feat] metrics: Export total_kv_bytes_usage, the used-page share of a unified KV pool's bytes` | infra | ? | - |
| - | [#52960](https://github.com/sgl-project/sglang/pull/52960) `[Feat] [XPU] fp8: Quantize online FP8 MoE experts while loading` | infra,nvidia,quant | ? | - |
| - | [#52961](https://github.com/sgl-project/sglang/pull/52961) `[Feat] observability: Report cumulative storage-prefetch token counters in the load snapshot` | infra,perf | ? | - |
| - | [#52962](https://github.com/sgl-project/sglang/pull/52962) `[Feat] metrics: Export load-scaled shortest-prefill-first backlog, boundary and budget gauges` | infra | ? | - |
| - | [#52964](https://github.com/sgl-project/sglang/pull/52964) `[Fix] server-args: Raise the prefill token budget to the chunked prefill size` | bug,infra | ? | - |
| - | [#52965](https://github.com/sgl-project/sglang/pull/52965) `[Feat] load-report: Carry the storage backup token counters in /v1/loads` | infra | ? | - |
| - | [#52971](https://github.com/sgl-project/sglang/pull/52971) `[CI] [AMD] diffusion: Scope H100 diffusion tests` | infra,nvidia,perf,rocm | ? | - |
| - | [#52974](https://github.com/sgl-project/sglang/pull/52974) `[Fix] gdn/mamba: Cast tracked activations to the conv-state dtype` | bug,infra,nvidia | ? | - |
| - | [#52980](https://github.com/sgl-project/sglang/pull/52980) `[Test] [NPU] deepseek_v4_pro: fix prefill OOM and L2 host hit-rate bench in W4A8 1P1D GPQA` | bug,perf | ? | - |
| - | [#52984](https://github.com/sgl-project/sglang/pull/52984) `[Fix] multimodal: Account for encoded media across request inputs` | bug,infra,perf | ? | - |
| - | [#52986](https://github.com/sgl-project/sglang/pull/52986) `[Perf] observability: Reuse the per-stage request latency histogram child per stage` | infra,perf | ? | - |
| - | [#52987](https://github.com/sgl-project/sglang/pull/52987) `[Fix] multimodal: Apply the configured media source policy in Rust` | bug,infra | ? | - |
| - | [#52996](https://github.com/sgl-project/sglang/pull/52996) `[Refactor] grpc: Remove the deprecated sglang.runtime.v1 bridge` | infra | ? | - |
| - | [#53007](https://github.com/sgl-project/sglang/pull/53007) `[CI] [Intel] ci/xpu: Run PR Test (XPU) on pull_request_target with the commit-bound run-ci gate` | infra,nvidia | ? | - |
| - | [#53008](https://github.com/sgl-project/sglang/pull/53008) `[CI] [Intel] ci/xpu: Keep PR-controlled code and images out of the XPU release jobs` | infra,nvidia | ? | - |
| - | [#53009](https://github.com/sgl-project/sglang/pull/53009) `[CI] [Intel] ci/xpu: Add a job-started guard that refuses PR-authored workflows on XPU runners` | infra,nvidia,perf | ? | - |
| - | [#53022](https://github.com/sgl-project/sglang/pull/53022) `[Perf] [CPU] gemma4: Fuse attention, FFN, and MoE routing operators` | infra,perf | ? | - |
| - | [#53026](https://github.com/sgl-project/sglang/pull/53026) `[CI] docker: Bump nltk and keep the Cargo cache out of the image` | infra,perf | ? | - |
| - | [#53029](https://github.com/sgl-project/sglang/pull/53029) `[Fix] cpu: Auto-detect the CPU platform for sglang-cpu installations` | bug,infra,quant | ? | - |
| - | [#53035](https://github.com/sgl-project/sglang/pull/53035) `[Fix] connector: Handle paginated S3 object listings` | bug,infra | ? | - |
| - | [#53056](https://github.com/sgl-project/sglang/pull/53056) `[Fix] diffusion: Keep VDN-H3 hybrid attention on host BCG bounds` | bug,infra,perf | ? | - |
| - | [#53057](https://github.com/sgl-project/sglang/pull/53057) `[Perf] [NPU] deepseek-v4.1: Fuse A3 and A5 mHC pre-mix with CANN V2` | infra,perf | ? | - |
| - | [#53060](https://github.com/sgl-project/sglang/pull/53060) `[Feat] hicache: Add --model, --chat-template-kwargs, and --extra-request-body to bench_multiturn` | infra,perf | ? | - |
| - | [#53096](https://github.com/sgl-project/sglang/pull/53096) `[Perf] [NVIDIA] inkling2: Run far keys unmasked and prefetch the bias in Hopper DSpark verify attention` | infra,nvidia,perf | ? | - |
| - | [#53115](https://github.com/sgl-project/sglang/pull/53115) `[Feat] xing4_0: Forward unknown tool calls and number calls by response order` | infra | ? | - |
| - | [#53116](https://github.com/sgl-project/sglang/pull/53116) `[Feat] flashinfer-autotune: Persist multi-rank tactics in per-rank managed v2 stores` | infra,nvidia,perf | ? | - |
| - | [#53117](https://github.com/sgl-project/sglang/pull/53117) `[Perf] [AMD] diffusion: Overlap the Ulysses all-to-all with attention over head groups on ROCm` | infra,perf,rocm | ? | - |
| - | [#53127](https://github.com/sgl-project/sglang/pull/53127) `[Fix] pixtral: Keep images in one vision batch from attending to each other` | bug,infra | ? | - |
| P1 | [#53137](https://github.com/sgl-project/sglang/pull/53137) `[Fix] [AMD] monokernels: Skip the target's capture check on a draft model's graph captures` | bug,infra,rocm | main | - |
| - | [#53145](https://github.com/sgl-project/sglang/pull/53145) `[CI] [Intel] ci/xpu: Keep the HF token and shared caches away from PR jobs` | infra,nvidia | ? | - |
| - | [#53149](https://github.com/sgl-project/sglang/issues/53149) `Hybrid SWA + state radix cache: windows on state-less nodes outlive prompt-end checkpoint windows, causing ful` | perf | ? | - |
| - | [#53156](https://github.com/sgl-project/sglang/pull/53156) `[Perf] hunyuan_v4_flash: Single-pass iHC post + pre + RMSNorm on SM90` | infra,nvidia,perf | ? | - |
| P1 | [#53163](https://github.com/sgl-project/sglang/pull/53163) `[Fix] qsa: Keep the sparse-attention scratch that CUDA graphs were captured with alive after a larger eager ba` | bug,nvidia | main | - |
| - | [#53168](https://github.com/sgl-project/sglang/pull/53168) `[Feat] srt: Run a model's layer stack over one cache-free prefill` | infra,perf | ? | - |
| - | [#53171](https://github.com/sgl-project/sglang/pull/53171) `[Doc] cookbook: Rename the VLA section to Action Models and add a Robotics & Physical AI index` | perf | ? | - |
| - | [#53175](https://github.com/sgl-project/sglang/pull/53175) `[Doc] skills: Point the diffusion performance skill at the cookbook and keep the FlashInfer version check on` | infra,nvidia,perf | ? | - |
| - | [#53177](https://github.com/sgl-project/sglang/issues/53177) `[Bug] Nemotron VL: every video request returns HTTP 500 on the default GPU video decode` |  | ? | - |
| - | [#53178](https://github.com/sgl-project/sglang/issues/53178) `[Bug] Nemotron 3.5 Super VL: video frames are resized to a 224 px square instead of the checkpoint's aspect-pr` |  | ? | - |
| - | [#53179](https://github.com/sgl-project/sglang/issues/53179) `[Bug] Nemotron VL: a text prompt with several images puts every image at the first placeholder` |  | ? | - |
| - | [#53181](https://github.com/sgl-project/sglang/pull/53181) `[Fix] nano_nemotron_vl: Decode video on the CPU so frames reach PIL` | bug,infra | ? | - |
| - | [#53182](https://github.com/sgl-project/sglang/pull/53182) `[Fix] nano_nemotron_vl: Size video frames like the checkpoint processor` | bug,infra | ? | - |
| - | [#53183](https://github.com/sgl-project/sglang/pull/53183) `[Fix] nano_nemotron_vl: Expand each image at its own text placeholder` | bug,infra | ? | - |
| P1 | [#53186](https://github.com/sgl-project/sglang/pull/53186) `[Perf] [NVIDIA] mem_cache: Support the HND KV layout in the MHA KV writers and HiCache` | infra,nvidia,perf | main | - |
| - | [#53192](https://github.com/sgl-project/sglang/pull/53192) `[Fix] scheduler: Share one prefill-load definition between the shortest-prefill-first backlog and /v1/loads` | bug,infra | ? | - |
| - | [#53197](https://github.com/sgl-project/sglang/pull/53197) `[Refactor] sampling: Read the per-slot sampling table by index in the graphs; delete the gather reuse` | infra,perf | ? | - |
| - | [#53198](https://github.com/sgl-project/sglang/pull/53198) `[Feat] mem_cache: Let out-of-tree platforms opt in to --prefill-only-disable-kv-cache` | infra,perf | ? | - |
| - | [#53204](https://github.com/sgl-project/sglang/pull/53204) `[Feat] [NPU] HiCache: support DeepSeek-V4.1 L2 host offload` | infra | ? | - |
| - | [#53212](https://github.com/sgl-project/sglang/pull/53212) `[Fix] kimi_k3: skip SP exit gather when PP>1 last stage has no embeds` | bug,infra | ? | - |
| - | [#53214](https://github.com/sgl-project/sglang/pull/53214) `[Fix] [NPU] kimi-k3: Fix graph capture with shared-expert overlap` | bug,infra,perf | ? | - |
| - | [#53222](https://github.com/sgl-project/sglang/pull/53222) `[Feat] [NPU] deepseek-v4.1: Share index KV across QLI and QSLI for Ascend A5 PD` | infra | ? | - |
| - | [#53241](https://github.com/sgl-project/sglang/pull/53241) `[CI] Diffusion: Guard free GPU memory during Wan request tests` | infra,perf | ? | - |
| - | [#53243](https://github.com/sgl-project/sglang/pull/53243) `[Fix] diffusion/hunyuan: Align HunyuanVideo request sizes to the 16-pixel patch grid` | bug,infra,perf | ? | - |
| - | [#53247](https://github.com/sgl-project/sglang/pull/53247) `[Feat] diffusion/scheduler: Support per-request batching policies` | infra,perf | ? | - |
| - | [#53251](https://github.com/sgl-project/sglang/pull/53251) `[Fix] Diffusion: Honor fully qualified model ID overrides` | bug,infra,perf | ? | - |
| P1 | [#53267](https://github.com/sgl-project/sglang/pull/53267) `[Perf] [AMD] kimi-k3: Walk the attention-residual bank in 2-row tiles on gfx950` | infra,perf,rocm | main | - |
| - | [#53276](https://github.com/sgl-project/sglang/pull/53276) `[Doc] [CPU] Cookbook: Updated the component to include model startup commands for CPU-supported models.` | infra | ? | - |
| - | [#53284](https://github.com/sgl-project/sglang/pull/53284) `[Fix] moe: Restore standard TopK routing for DeepGEMM MegaMoE` | bug,infra | ? | - |
| - | [#53293](https://github.com/sgl-project/sglang/pull/53293) `[Feat] disaggregation: Choose when a PD decode server streams the first token` | infra | ? | - |
| - | [#53294](https://github.com/sgl-project/sglang/pull/53294) `[Feat] rust-server: Warm a VLM up with its image on both frontends, P/D prefill included` | infra | ? | - |
| - | [#53299](https://github.com/sgl-project/sglang/pull/53299) `[Perf] [NVIDIA] inkling2: Fuse SM120 block attn_res, loop controller, and RMSNorm` | infra,nvidia,perf | ? | - |
| - | [#53301](https://github.com/sgl-project/sglang/pull/53301) `[Perf] [NVIDIA] inkling2: SM120 CUDA MXFP8 verify attention` | infra,nvidia,perf,quant | ? | - |
| - | [#53302](https://github.com/sgl-project/sglang/pull/53302) `[Perf] [NVIDIA] inkling2: Size SM12x SWA decode/verify tiles to fit one SM wave` | infra,nvidia,perf | ? | - |
| - | [#53303](https://github.com/sgl-project/sglang/pull/53303) `[Perf] [NVIDIA] inkling2: Fold the MTP Markov bias GEMV into the draft step kernel on SM12x` | infra,nvidia,perf | ? | - |
| - | [#53306](https://github.com/sgl-project/sglang/pull/53306) `[Feat] [NVIDIA] inkling2: Serve the MXFP8 KV cache on Hopper` | infra,nvidia,perf,quant | ? | - |
| - | [#53307](https://github.com/sgl-project/sglang/pull/53307) `[CI] diffusion: Keep the FlashInfer version check on in the BCG Z-Image tests` | infra,nvidia,perf | ? | - |
| - | [#53312](https://github.com/sgl-project/sglang/pull/53312) `[Fix] diffusion: Warm up each BCG benchmark run at its own quality` | bug,infra,perf | ? | - |
| - | [#53315](https://github.com/sgl-project/sglang/pull/53315) `[Fix] mem_cache: Refresh the hybrid prompt checkpoint when a request finishes` | bug,infra,perf | ? | - |
| - | [#53321](https://github.com/sgl-project/sglang/pull/53321) `[Feat] sgl-router: Answer a one-token PD request on prefill alone` | infra | ? | - |
| - | [#53323](https://github.com/sgl-project/sglang/pull/53323) `[Feat] [NPU] kimi-k3.1: Support DSA cache layer splitting and prefetch` | infra,perf | ? | - |
| - | [#53327](https://github.com/sgl-project/sglang/issues/53327) `[Bug] multimodal: grayscale JPEG decoded by nvJPEG keeps 1 channel and crashes the Gemma 4 scheduler (CMYK kee` | bug | ? | - |
| - | [#53341](https://github.com/sgl-project/sglang/issues/53341) `[CI] Nightly Docker images not published since 2026-11-22: build runners moirai-a10-runner-0 and labubu stoppe` | infra | ? | - |
| - | [#53348](https://github.com/sgl-project/sglang/pull/53348) `[Fix] attention: Size the remaining KV row bounds by the req_to_token row width` | bug,nvidia,perf | ? | - |
| - | [#53351](https://github.com/sgl-project/sglang/pull/53351) `[Feat] [Intel] quantization: Support AutoRound W8A16 and mixed W4/W8/W16` | infra,nvidia,quant | ? | - |
| - | [#53355](https://github.com/sgl-project/sglang/pull/53355) `[Fix] sgl-router: Preserve routed experts in non-streaming PD /generate` | bug,infra | ? | - |
| - | [#53365](https://github.com/sgl-project/sglang/pull/53365) `[Fix] [NPU] disaggregation: switch layer split transfer backend to mooncake` | bug,infra | ? | - |
| - | [#53368](https://github.com/sgl-project/sglang/pull/53368) `[Perf] [NVIDIA] inkling2: SM120 low-M MoE routing and metadata` | infra,nvidia,perf | ? | - |
| - | [#53369](https://github.com/sgl-project/sglang/pull/53369) `[Perf] [NVIDIA] inkling2: SM120 low-M MXFP8 MoE grouped GEMM and BF16 combine` | infra,nvidia,perf,quant | ? | - |
| - | [#53370](https://github.com/sgl-project/sglang/pull/53370) `[Perf] [NVIDIA] inkling2: SM120 low-M NVFP4 MoE grouped GEMM and fused quant` | infra,nvidia,perf,quant | ? | - |
| - | [#53371](https://github.com/sgl-project/sglang/pull/53371) `[Perf] [NVIDIA] inkling2: Fuse SM120 3-source qkvr BF16 GEMV with PDL` | infra,nvidia,perf | ? | - |
| - | [#53372](https://github.com/sgl-project/sglang/pull/53372) `[Perf] [NVIDIA] inkling2: Source-group qkvr weights to avoid 3x-FLOP prefill` | infra,nvidia,perf | ? | - |
| - | [#53389](https://github.com/sgl-project/sglang/pull/53389) `[Perf] constrained: Speed up CPU grammar mask construction` | infra,perf | ? | - |
| - | [#53398](https://github.com/sgl-project/sglang/pull/53398) `[Feat] paged-experts: runners that sum the top-k outputs themselves` | infra | ? | - |
| - | [#53408](https://github.com/sgl-project/sglang/pull/53408) `[Fix] unified_cache: Serialize the Rust toolchain query so every rank picks the same TreeCore` | bug,infra,perf | ? | - |
| - | [#53411](https://github.com/sgl-project/sglang/issues/53411) `[CI] test_flashmla_sched_meta.py fails on main: 'DeepseekSparseAttnBackend' object has no attribute 'max_kv_le` | infra,nvidia | ? | - |
| - | [#53412](https://github.com/sgl-project/sglang/pull/53412) `[Fix] dsa: Set max_kv_len in the FlashMLA graph test backend after #53314` | bug,infra,nvidia | ? | - |
| - | [#53413](https://github.com/sgl-project/sglang/issues/53413) `[CI] diffusion: fast_hunyuan_video VAE decode ~1.8 s slower at quality="exact" since #50806 (H100 perf flake)` | infra,nvidia,perf | ? | - |
| - | [#53421](https://github.com/sgl-project/sglang/pull/53421) `[Fix] [NVIDIA] kimi-k3: Replay SGLang's verify graph for batches the K3.1 megakernel does not serve` | bug,nvidia | ? | - |
| - | [#53428](https://github.com/sgl-project/sglang/pull/53428) `[Fix] dsv4: [sglang-miles] Keep the decoder SWA bounded replay off with LoRA` | bug | ? | - |
| - | [#53430](https://github.com/sgl-project/sglang/pull/53430) `[Refactor] diffusion: Keep the MAGI-2 MoE layers with the DiT` | infra,perf | ? | - |
| - | [#53435](https://github.com/sgl-project/sglang/pull/53435) `[Fix] CPU: Unlink shared memory after mapping` | bug,infra,perf | ? | - |
| - | [#53437](https://github.com/sgl-project/sglang/pull/53437) `[Fix] disaggregation: reject n>1 under PD and don't crash the scheduler on an unexpected or missing bootstrap ` | bug,infra | ? | - |
| - | [#53444](https://github.com/sgl-project/sglang/pull/53444) `[Doc] cookbook: Add JoyAI-Image-Edit, FireRed-Image-Edit, and Hunyuan3D-2 pages` |  | ? | - |
| - | [#53447](https://github.com/sgl-project/sglang/issues/53447) `[Bug] openai: a malformed legacy response_format.schema returns HTTP 500 instead of 400` |  | ? | - |
| - | [#53448](https://github.com/sgl-project/sglang/pull/53448) `[Fix] openai: Return 400, not 500, for a malformed legacy response_format.schema` | bug,infra | ? | - |
| - | [#53451](https://github.com/sgl-project/sglang/pull/53451) `[Test] [NPU] deepseek-v4-pro: Reduce the 1P1D 32P W4A8 GPQA prefill memory footprint` | perf | ? | - |
| - | [#53452](https://github.com/sgl-project/sglang/pull/53452) `[Perf] diffusion/magi2: Run the text encoder on the GPU, streamed layer by layer` | infra,perf | ? | - |
| - | [#53453](https://github.com/sgl-project/sglang/pull/53453) `[Refactor] attention: Rename length names that collide with the row-width vocabulary` |  | ? | - |
| P1 | [#53454](https://github.com/sgl-project/sglang/pull/53454) `[Fix] scheduler: Apply one request length policy across the scheduler, the tokenizer manager, and the Rust fro` | bug,infra | main | - |
| - | [#53460](https://github.com/sgl-project/sglang/pull/53460) `[CI] [NPU] docker: Bump sgl-kernel NPU tag to 2026.11.0.post16` | infra,perf | ? | - |
| - | [#53461](https://github.com/sgl-project/sglang/issues/53461) `[CI] test_collectives.py::test_inkling2_fp32_oneshot_matches_multimem fails on main: assert None is not None w` | infra | ? | - |
| - | [#53462](https://github.com/sgl-project/sglang/issues/53462) `[CI] test_inkling2_fp32_oneshot_matches_multimem fails on main: one-shot buffer gets no multicast mapping on 4` | infra,nvidia | ? | - |
| - | [#53464](https://github.com/sgl-project/sglang/pull/53464) `[Refactor] mem_cache: Size every decode's write-ahead with one set of functions` |  | ? | - |
| - | [#53465](https://github.com/sgl-project/sglang/pull/53465) `[Test] inkling2: Skip the FP32 one-shot all-reduce test below 4 ranks` |  | ? | - |
| - | [#53468](https://github.com/sgl-project/sglang/pull/53468) `[Doc] [NPU] docs: update npu supported features` |  | ? | - |
| - | [#53469](https://github.com/sgl-project/sglang/pull/53469) `[Feat] diffusion/qwen-image: Support LightX2V scaled FP8 checkpoints` | infra,perf,quant | ? | - |
| - | [#53471](https://github.com/sgl-project/sglang/issues/53471) `[CI] check-changes fails on main: base-c-test-2-gpu-gb300 needs 2 shards but has only 1 test file` | bug,infra,nvidia | ? | - |
| - | [#53472](https://github.com/sgl-project/sglang/pull/53472) `[Fix] [NPU] Hicache: support layer-first split MLA pages in Mooncake L3` | bug,infra | ? | - |
| - | [#53476](https://github.com/sgl-project/sglang/pull/53476) `[CI] dsv41: Split base accuracy evaluations into separate shards` | infra,risk | ? | - |
| - | [#53477](https://github.com/sgl-project/sglang/pull/53477) `[Fix] diffusion: Keep the linear+GELU fusion mounted on layerwise-offloaded weights` | bug,infra,perf | ? | - |
| - | [#53480](https://github.com/sgl-project/sglang/issues/53480) `Optimization` | perf | ? | - |
| - | [#53481](https://github.com/sgl-project/sglang/pull/53481) `[Perf] [NVIDIA] diffusion/pi05: Add online W8A8 INT8 projections for Ampere (sm80/sm86)` | infra,nvidia,perf,quant | ? | - |
| - | [#53483](https://github.com/sgl-project/sglang/pull/53483) `[CI] diffusion: Re-baseline fast_hunyuan_video for the eager VAE decode at quality=exact` | infra,perf | ? | - |
| - | [#53485](https://github.com/sgl-project/sglang/issues/53485) `[CI] test_scheduler_recv_skipper.py fails on main: 'Scheduler' object has no attribute 'server_args'` | infra | ? | - |
| P1 | [#53486](https://github.com/sgl-project/sglang/pull/53486) `[Doc] [AMD] GLM-5.3: Add the MI355X FP8 DCP4 recipe for concurrency 16-24` | infra,quant,rocm | main | - |
| - | [#53489](https://github.com/sgl-project/sglang/pull/53489) `[Perf] trtllm_mha: Fold ENCODER_ONLY verify window into GQA group` | infra,nvidia,perf | ? | - |
| P1 | [#53491](https://github.com/sgl-project/sglang/pull/53491) `[Fix] minimax: Cap MSA-v1 decode plan pages at the indexer limit` | bug,infra | main | - |
| - | [#53492](https://github.com/sgl-project/sglang/pull/53492) `[Fix] test: Give the bare Scheduler server_args in test_scheduler_recv_skipper after #33111` | bug | ? | - |
| - | [#53495](https://github.com/sgl-project/sglang/pull/53495) `[Refactor] hicache: Drop unreachable Mooncake config fallbacks and repeated UMBP linker checks` | infra | ? | - |
| - | [#53496](https://github.com/sgl-project/sglang/pull/53496) `[Fix] hf_transformers: Restore the tokenizer normalizer a v5 class rebuilds away` | bug,infra | ? | - |
| P0 | [#53500](https://github.com/sgl-project/sglang/pull/53500) `[Fix] [AMD] attention: compile the batched extend-attention variants during server warmup` | bug,perf,rocm | amd_march | - |
| - | [#53501](https://github.com/sgl-project/sglang/pull/53501) `[Perf] diffusion/magi2: Run the adapters on each rank's own rows` | infra,perf | ? | - |
| - | [#53506](https://github.com/sgl-project/sglang/pull/53506) `[Refactor] diffusion: One partial-sum load for every two-rank TP epilogue kernel` | infra,perf | ? | - |
| - | [#53508](https://github.com/sgl-project/sglang/pull/53508) `[Perf] [Intel] cpu-kernels: Add L2 dequant cache for INT4 GEMM/MoE, optimize MoE block align, and split MXFP4 ` | infra,perf,quant | ? | - |
| - | [#53509](https://github.com/sgl-project/sglang/pull/53509) `[Refactor] mem_cache: Split path components through one shared node-split policy` | infra,perf | ? | - |
| - | [#53513](https://github.com/sgl-project/sglang/pull/53513) `[Test] hicache: Retain checkpoints for branching KL tests` | perf | ? | - |
| - | [#53516](https://github.com/sgl-project/sglang/pull/53516) `[Doc] [NPU] cookbook: add Kimi K3.1 Pro A3 Series deployment` |  | ? | - |
| - | [#53517](https://github.com/sgl-project/sglang/pull/53517) `[Test] [NPU] acc: detect the PR pipeline by workflow ref` | infra | ? | - |
| P0 | [#53520](https://github.com/sgl-project/sglang/pull/53520) `[Fix] [AMD] diffusion: Enable MiniMax-H3 on MI355X by skipping the AITER tail-split attention path for non-pow` | bug,infra,perf,rocm | main | - |
| P1 | [#53521](https://github.com/sgl-project/sglang/pull/53521) `[Perf] [NVIDIA] marlin: Compile only the caller's weight type in the Marlin MoE JIT module` | infra,nvidia,perf,quant | main | - |
| - | [#53527](https://github.com/sgl-project/sglang/pull/53527) `[Refactor] [NPU] operators: Route 33 TorchNPU operators through sgl-kernel-npu` | infra,perf,quant | ? | - |
| - | [#53530](https://github.com/sgl-project/sglang/pull/53530) `[Perf] [NPU] mem-cache: Use AscendC scatter for MLA cache writes` | infra,perf | ? | - |
| - | [#53532](https://github.com/sgl-project/sglang/pull/53532) `[Test] inkling2: Add Inkling-2-Mini e2e test` |  | ? | - |
| - | [#53535](https://github.com/sgl-project/sglang/pull/53535) `[Feat] diffusion/model: Support motubrain2 (robotics)` | infra,perf | ? | - |
| - | [#53543](https://github.com/sgl-project/sglang/pull/53543) `[Test] [NPU] qwen3.6-27b: fix the 16k perf OOM and the GPQA W8A8 accuracy drift` | bug,perf,quant,risk | ? | - |
| - | [#53545](https://github.com/sgl-project/sglang/pull/53545) `[Fix] diffusion/qwen-image-2.1: Stream the DiT in auto mode when it does not fit the GPU` | bug,infra,perf | ? | - |
| - | [#53546](https://github.com/sgl-project/sglang/pull/53546) `[Fix] ci: Skip short first-attempt runs of every event in the runner utilization scan` | bug,infra | ? | - |
| - | [#53547](https://github.com/sgl-project/sglang/issues/53547) `[Bug] Qwen3.6-27B response_template loses the reasoning end token for counting and JSON Schema` |  | ? | - |
| - | [#53548](https://github.com/sgl-project/sglang/pull/53548) `[Fix] parser: Honor Qwen3.6-27B response template reasoning boundaries` | bug,infra | ? | - |
| - | [#53553](https://github.com/sgl-project/sglang/pull/53553) `[Feat] mem_cache: Support the Rust tree core for KV cache sharding` | infra,perf | ? | - |
| - | [#53554](https://github.com/sgl-project/sglang/pull/53554) `[Fix] test: Stub flush_wrapper in the PP loop stage-capacity test` | bug | ? | - |
| P1 | [#53555](https://github.com/sgl-project/sglang/pull/53555) `[Fix] quantization: Add native PyTorch defaults for FP8 quantization` | bug,infra,perf,quant | main | - |
| P0 | [#53556](https://github.com/sgl-project/sglang/pull/53556) `[Fix] [AMD] fp8: fill only the first M rows in the HIP native quant fallback and skip padding on RDNA` | bug,perf,quant,rocm | amd_march | - |
| P1 | [#53557](https://github.com/sgl-project/sglang/pull/53557) `[Perf] [NVIDIA] inkling2: Gate low-M MXFP8 MoE grouped GEMM on SM121 to T=1` | nvidia,perf,quant | main | - |
| - | [#53562](https://github.com/sgl-project/sglang/pull/53562) `[Refactor] diffusion: Keep the validated BCG checkpoints in one table` | infra,perf | ? | - |
| - | [#53565](https://github.com/sgl-project/sglang/pull/53565) `[Doc] install: Note the Rust toolchain a source install needs` |  | ? | - |
| - | [#53576](https://github.com/sgl-project/sglang/pull/53576) `[Perf] diffusion: Reuse MiniMax-H3 reference vision features across edit prompts` | infra,perf | ? | - |
| - | [#53586](https://github.com/sgl-project/sglang/pull/53586) `[Perf] mem_cache: Lease only the restore windows on Mooncake lookups` | infra,perf | ? | - |
| - | [#53588](https://github.com/sgl-project/sglang/pull/53588) `[Feat] mem_cache: Support KV cache sharding and prefill CP with the Mooncake external linker` | infra,perf | ? | - |
| - | [#53594](https://github.com/sgl-project/sglang/pull/53594) `[CI] diffusion: Fix Python startup during model prefetch` | bug,infra,perf | ? | - |
| - | [#53597](https://github.com/sgl-project/sglang/issues/53597) `[Bug] sampling: a custom_params that is not an object of scalars crashes the scheduler` | bug | ? | - |
| - | [#53598](https://github.com/sgl-project/sglang/pull/53598) `[Fix] sampling: Reject a custom_params that is not an object of scalars` | bug,infra | ? | - |
| - | [#53599](https://github.com/sgl-project/sglang/pull/53599) `[Fix] jit: Build with the pip CUDA toolkit when there is no system one` | bug,infra,nvidia,perf | ? | - |
| - | [#53602](https://github.com/sgl-project/sglang/pull/53602) `[Doc] cookbook: Refresh NEW tags on diffusion pages` | perf | ? | - |
| - | [#53606](https://github.com/sgl-project/sglang/pull/53606) `[Perf] Diffusion: Reuse decoded PNG references across edit requests` | infra,perf | ? | - |
| - | [#53608](https://github.com/sgl-project/sglang/pull/53608) `[Test] custom-all-reduce: Pass get_all_reduce_config's spx keyword through the hier test stub` | infra | ? | - |
| P0 | [#53617](https://github.com/sgl-project/sglang/issues/53617) `[Bug] round_bf16_to_fp32 turns NaN into 0 (or finite values) in the bit-exact diffusion and page2d RoPE Triton` | bug,perf,risk,rocm | ? | - |
| - | [#53621](https://github.com/sgl-project/sglang/pull/53621) `[Perf] Kernels: Use wider SM120 query tiles for long packed self-attention` | infra,nvidia,perf | ? | - |
| - | [#53622](https://github.com/sgl-project/sglang/pull/53622) `[Perf] sgl-router: encode DeepSeek-V4/V4.1 prompts through the L1 tokenizer cache` | infra,perf | ? | - |
| - | [#53629](https://github.com/sgl-project/sglang/pull/53629) `[Perf] diffusion: Replay camera-conditioned HY-Nomas clips from breakable CUDA graphs` | infra,nvidia,perf | ? | - |
| - | [#53632](https://github.com/sgl-project/sglang/pull/53632) `[Test] ci: Use loopback for single-node Mooncake and torchrun tests` | infra | ? | - |
| - | [#53633](https://github.com/sgl-project/sglang/pull/53633) `[CI] lychee: Exclude x.com and deeplearning.ai from the nightly link check` | infra | ? | - |
| - | [#53634](https://github.com/sgl-project/sglang/pull/53634) `[CI] coverage: Give the editable install time to build the Rust extensions` | infra | ? | - |
| - | [#53636](https://github.com/sgl-project/sglang/pull/53636) `[Perf] diffusion: Fuse GroupNorm and SiLU in the SM120 FLUX.2 reference encoder` | infra,nvidia,perf | ? | - |
| - | [#53642](https://github.com/sgl-project/sglang/pull/53642) `[CI] sgl-router: Ignore RUSTSEC-2026-0600 in cargo deny` | infra | ? | - |
| - | [#53645](https://github.com/sgl-project/sglang/pull/53645) `[Perf] Diffusion: Reuse tiled VAE posterior moments for repeated MiniMax-H3 image edits` | infra,perf | ? | - |
| - | [#53646](https://github.com/sgl-project/sglang/pull/53646) `[Refactor] speculative: Pass the EAGLE draft graph's greedy variant explicitly` |  | ? | - |
| - | [#53647](https://github.com/sgl-project/sglang/pull/53647) `[Perf] xing4_0: Cache tool indices across streaming tool blocks` | perf | ? | - |
| - | [#53648](https://github.com/sgl-project/sglang/pull/53648) `[Test] attention: Set norm_type in the projection parallel-groups test config` |  | ? | - |
| - | [#53649](https://github.com/sgl-project/sglang/pull/53649) `[Refactor] sampling: Store the sampler param facts once in `SamplingFacts`` | infra,perf,rocm | ? | - |
| - | [#53651](https://github.com/sgl-project/sglang/pull/53651) `[Doc] blogs: Sync LMSYS SGLang blog cards` |  | ? | - |
| - | [#53653](https://github.com/sgl-project/sglang/pull/53653) `[Test] function_call: Drop the inkling2 sample from the chunk-boundary test on release/v1.0.0` | infra | ? | - |
| - | [#53654](https://github.com/sgl-project/sglang/pull/53654) `[Chore] release: Cherry-pick [CI] mem_cache: Count the multicast gather copies as enqueued instead of profiled` | infra | ? | - |
| - | [#53655](https://github.com/sgl-project/sglang/pull/53655) `[Refactor] sampling: Store the stage facts in `SamplingFacts` and delete `VerifyRoute`` | infra,perf | ? | - |
| - | [#53656](https://github.com/sgl-project/sglang/pull/53656) `[CI] permissions: Narrow delegated access to shared runners` | infra | ? | - |
| - | [#53657](https://github.com/sgl-project/sglang/pull/53657) `[Refactor] sampling: Group `SamplingBatchInfo` by writer and make `set_step_state` the one launch writer` | infra | ? | - |
| P1 | [#53658](https://github.com/sgl-project/sglang/pull/53658) `[Fix] beam-search: Address K/V past 2^31 elements in the shared-context kernel` | bug,infra,perf | main | - |
| - | [#53659](https://github.com/sgl-project/sglang/pull/53659) `[Perf] beam-search: Replay all-beam decode batches as CUDA graphs` | infra,nvidia,perf | ? | - |
| - | [#53660](https://github.com/sgl-project/sglang/pull/53660) `[Perf] beam-search: Fewer host syncs; opt-in SM120 QuACK GEMM and split-KV` | nvidia,perf | ? | - |
| - | [#53662](https://github.com/sgl-project/sglang/pull/53662) `[Feat] [NPU] C8-quant: Support INT8 and FP8 KPool index cache + hicache` | infra,perf,quant | ? | - |
| - | [#53663](https://github.com/sgl-project/sglang/pull/53663) `[CI] docker: Check deep_ep is installed, not imported, in the CI image build` | infra | ? | - |
| - | [#53664](https://github.com/sgl-project/sglang/pull/53664) `[Refactor] sampling: Make the watermark stage edit logits only and leave the draw to the pipeline` | infra | ? | - |
| - | [#53665](https://github.com/sgl-project/sglang/pull/53665) `[Fix] srt/speculative: Use the allocator’s new-token count to guard DFlash KV length copies` | bug | ? | - |
| - | [#53668](https://github.com/sgl-project/sglang/pull/53668) `[CI] [NPU] docker: Bump sgl-kernel NPU tag to 2026.11.0.post17` | infra,perf | ? | - |
| - | [#53669](https://github.com/sgl-project/sglang/pull/53669) `[CI] Diffusion: Scope kernel GPU tests and preserve failure diagnostics` | infra,perf | ? | - |
| - | [#53671](https://github.com/sgl-project/sglang/pull/53671) `[Fix] sgl-router: Fix Argmax panic when a worker's load changes mid-pick` | bug | ? | - |
| - | [#53680](https://github.com/sgl-project/sglang/pull/53680) `[Refactor] watermark: Seed each request's watermark once and skip the commits of unfinished chunks` | infra | ? | - |
| P1 | [#53681](https://github.com/sgl-project/sglang/pull/53681) `[Fix] dsv4: Activation uses fused operators & adapt pp enable using mooncake` | bug,infra,perf | main | - |
| - | [#53682](https://github.com/sgl-project/sglang/pull/53682) `[Refactor] speculative: Replace DSpark's simulated greedy None with a greedy SamplingBatchInfo and read facts` | infra | ? | - |
| - | [#53688](https://github.com/sgl-project/sglang/issues/53688) `[CI] test_rust_server_startup fails on main: No prompt fits: max_req_input_len=-2 (context_len=4) since #53454` | infra | ? | - |
| - | [#53689](https://github.com/sgl-project/sglang/pull/53689) `[Fix] rust-server: Fix test_rust_server_startup after #53454 by raising its context length to 8` | bug | ? | - |
| - | [#53691](https://github.com/sgl-project/sglang/pull/53691) `[Fix] scheduler: Keep deterministic mamba prefill cuts on the kernel chunk grid` | bug,perf | ? | - |
| - | [#53695](https://github.com/sgl-project/sglang/pull/53695) `[Perf] sampling: Write each request's logit_bias once at admission and apply it by slot` | infra,perf | ? | - |
| - | [#53701](https://github.com/sgl-project/sglang/pull/53701) `[Fix] minimax: Cap MSA-v1 decode plan pages at the indexer limit on release/v1.0.0 (#53491)` | bug,infra,nvidia | ? | - |
| - | [#53704](https://github.com/sgl-project/sglang/pull/53704) `[Feat] diffusion: Split the DiT across pipeline-parallel stages` | infra,perf | ? | - |
| - | [#53713](https://github.com/sgl-project/sglang/pull/53713) `[Perf] Diffusion: Replay prepared MOSS-Image conditioning` | infra,perf | ? | - |
| - | [#53717](https://github.com/sgl-project/sglang/pull/53717) `[Fix] [NPU] ci: Fix Indexer test fixtures and move NPU unit tests to extra-a` | bug,infra | ? | - |
| - | [#53723](https://github.com/sgl-project/sglang/pull/53723) `[Fix] [NPU] diffusion: Refresh Wan GT for BF16 UMT5` | bug,infra,perf | ? | - |
| - | [#53731](https://github.com/sgl-project/sglang/pull/53731) `[Feat] [NPU] affinity: Add planned per-process P-core CPU affinity` |  | ? | - |
| - | [#53736](https://github.com/sgl-project/sglang/pull/53736) `[Perf] moe: Skip unused blockscale swizzle and hoist imports for flashinfer_cutedsl` | infra,nvidia,perf,quant | ? | - |
| - | [#53738](https://github.com/sgl-project/sglang/issues/53738) `[Doc] benchmark_and_profiling.mdx documents --batch for sglang.benchmark.one_batch, but argparse rejects it as` | perf | ? | - |
| - | [#53765](https://github.com/sgl-project/sglang/pull/53765) `[Perf] diffusion: Fuse PixelUMM token RMSNorm on SM120` | infra,nvidia,perf | ? | - |
| - | [#53769](https://github.com/sgl-project/sglang/pull/53769) `[Fix] hicache: Stop storage workers before releasing host buffers` | bug,infra,perf | ? | - |
| - | [#53774](https://github.com/sgl-project/sglang/pull/53774) `[Test] hicache: Migrate Qwen3.5 accuracy evaluation to sgl-eval` | risk | ? | - |
| - | [#53781](https://github.com/sgl-project/sglang/pull/53781) `[CI] hicache: Set Qwen3.5 file-backend page size explicitly` | infra | ? | - |
| - | [#53783](https://github.com/sgl-project/sglang/pull/53783) `[Perf] diffusion: Reuse the gate and up projection input in the PixelUMM FP8 decoder` | infra,perf,quant | ? | - |
| - | [#53789](https://github.com/sgl-project/sglang/pull/53789) `[Fix] mem_cache: Own the Mooncake submit workaround TODO and narrow the toolchain error type` | bug,infra | ? | - |
| - | [#53792](https://github.com/sgl-project/sglang/pull/53792) `[Fix] diffusion/pi05: Apply the checkpoint camera layout in the HTTP server` | bug,infra,perf | ? | - |
| - | [#53794](https://github.com/sgl-project/sglang/pull/53794) `[CI] pr-test-extra: Skip the 8-gpu-h20 job until an H20 runner is back` | infra | ? | - |
| - | [#53795](https://github.com/sgl-project/sglang/pull/53795) `[Perf] diffusion/pi05: Skip the prefix model's unused last-layer output` | infra,perf | ? | - |
| - | [#53800](https://github.com/sgl-project/sglang/pull/53800) `[Fix] [NVIDIA] dsa/dcp: Keep the fused top-k's score loads behind its PDL wait` | bug,nvidia,perf | ? | - |
| - | [#53820](https://github.com/sgl-project/sglang/pull/53820) `[Fix] spec: Pass the verify route in the async host copy post-verify graphs test` | bug,infra | ? | - |
| - | [#53825](https://github.com/sgl-project/sglang/pull/53825) `[Feat] pd: Negotiate the transfer backend and control-plane wire version on /route` | infra | ? | - |
| - | [#53842](https://github.com/sgl-project/sglang/pull/53842) `[Fix] test: Complete the stub model config in the DeepEP v2 deterministic-inference test` | bug,infra,nvidia | ? | - |
| - | [#53854](https://github.com/sgl-project/sglang/pull/53854) `[Perf] diffusion: Reuse Hy-Nomas single-key camera projections across denoising steps` | infra,perf | ? | - |
| - | [#53860](https://github.com/sgl-project/sglang/pull/53860) `[Fix] test: Set up prefill_complete PP stages through the KV manager's staging methods` | bug | ? | - |
| - | [#53861](https://github.com/sgl-project/sglang/pull/53861) `[CI] [Intel] ci/xpu: Run scheduled PR Test (XPU) every 3 hours in a single job` | infra,nvidia | ? | - |
| - | [#53867](https://github.com/sgl-project/sglang/pull/53867) `[Chore] [AMD] monokernels: Pin sgl-amd-mono at 48b650ef` | infra,rocm | ? | - |
| - | [#53880](https://github.com/sgl-project/sglang/pull/53880) `[Feat] disaggregation: Support `prefill_complete` with decode DCP` |  | ? | - |
| - | [#53884](https://github.com/sgl-project/sglang/pull/53884) `[Fix] sessions: Keep abort test requests within server token limits` | bug | ? | - |
| - | [#53885](https://github.com/sgl-project/sglang/pull/53885) `[Fix] hicache: Bound GSM8K output budgets for small KV pools` | bug,perf | ? | - |
| - | [#53886](https://github.com/sgl-project/sglang/pull/53886) `[Fix] cuda-graph: Reuse server tokenization in the EAGLE3 prefill test` | bug,nvidia | ? | - |
| - | [#53890](https://github.com/sgl-project/sglang/pull/53890) `[Fix] muse-spark: Isolate vision encoding from language sequence parallelism` | bug | ? | - |
| - | [#53891](https://github.com/sgl-project/sglang/pull/53891) `[Fix] tests: Pin Inkling HiCache branching coverage to checkpoint level 3` | bug,infra,nvidia | ? | - |
| - | [#53898](https://github.com/sgl-project/sglang/pull/53898) `[Fix] docker/cpu: Scope the PyTorch wheel index to CPU packages` | bug,infra | ? | - |
| - | [#53917](https://github.com/sgl-project/sglang/pull/53917) `[Perf] [NVIDIA] diffusion: Fuse UMT5 relative bias lookup and masking` | infra,nvidia,perf | ? | - |
| - | [#53920](https://github.com/sgl-project/sglang/pull/53920) `[Perf] constrained: Avoid rollback copies and traversal GC cycles` | infra,perf | ? | - |
| - | [#53924](https://github.com/sgl-project/sglang/pull/53924) `[Fix] diffusion/logging: Include opted-in reproduction fields in sampling summaries` | bug,infra,perf | ? | - |
| - | [#53929](https://github.com/sgl-project/sglang/pull/53929) `[Fix] rust-server: Accept configured media policies at startup` | bug,infra | ? | - |
| - | [#53931](https://github.com/sgl-project/sglang/pull/53931) `[Fix] diffusion: Run Z-Image padding tests with the required runtime` | bug,infra,perf | ? | - |
| - | [#53935](https://github.com/sgl-project/sglang/pull/53935) `[Perf] diffusion: Reuse reference VAE modes in Qwen-Image 2.1 edits` | infra,perf | ? | - |
| - | [#53939](https://github.com/sgl-project/sglang/pull/53939) `[Perf] diffusion: Replay multi-event Hy-Nomas video generation with Breakable CUDA Graph` | infra,nvidia,perf | ? | - |
| - | [#53943](https://github.com/sgl-project/sglang/pull/53943) `[Perf] trtllm_mha: Skip the decode seq-len split on sliding-window layers` | infra,nvidia,perf | ? | - |
| - | [#53949](https://github.com/sgl-project/sglang/pull/53949) `[Perf] diffusion/MAGI: Run the MoE on fused routing and grouped expert GEMMs` | infra,perf | ? | - |
| - | [#53951](https://github.com/sgl-project/sglang/pull/53951) `[Perf] diffusion: Decode Qwen-Image 2.1 edit references in parallel` | infra,perf | ? | - |
| - | [#53960](https://github.com/sgl-project/sglang/pull/53960) `[CI] docker: Bump NPU kernel and memfabric versions` | infra,perf | ? | - |
| - | [#53964](https://github.com/sgl-project/sglang/pull/53964) `[Test] unit: Trim the per-commit CPU unit suite to high-signal tests` | infra,nvidia,quant,rocm | ? | - |
| - | [#53969](https://github.com/sgl-project/sglang/pull/53969) `[Perf] logits: Skip the logit scale when it is 1.0` | infra,perf,quant | ? | - |
| P1 | [#53970](https://github.com/sgl-project/sglang/pull/53970) `[Feat] kernel_plugins: K3.1 verify lm_head through the megakernel binding` | infra,perf | main | - |
| - | [#53972](https://github.com/sgl-project/sglang/pull/53972) `[Feat] diffusion: [sglang-miles] Roll out MiniMax H3 video and audio on the shared rollout controller` | perf | ? | - |
| - | [#53976](https://github.com/sgl-project/sglang/pull/53976) `[Perf] diffusion: Pack Hy-Nomas video QKV for two-rank Ulysses inference` | infra,perf | ? | - |
| - | [#53984](https://github.com/sgl-project/sglang/pull/53984) `[Fix] [Apple] diffusion/mps: :bug: Report real MPS current memory usage` | bug,infra,perf | ? | - |
| - | [#53988](https://github.com/sgl-project/sglang/pull/53988) `[Doc] cookbook: Refresh SemiAnalysis AgentX launches to InferenceX main a76d56f2` |  | ? | - |
| - | [#53990](https://github.com/sgl-project/sglang/pull/53990) `[Perf] diffusion: Replay dense SenseNova image predictions with Breakable CUDA Graph` | infra,nvidia,perf | ? | - |
| - | [#53994](https://github.com/sgl-project/sglang/pull/53994) `[Test] diffusion: Check Nomas FP8 transfer synchronization directly` | infra,perf,quant | ? | - |
| - | [#53995](https://github.com/sgl-project/sglang/pull/53995) `[Fix] mem_cache: Lease the trailing windows of the cross-rank agreed restore prefix` | bug,infra,perf | ? | - |
| - | [#53996](https://github.com/sgl-project/sglang/pull/53996) `[Fix] rust_extensions: Bound the Rust toolchain query so a stuck rustup cannot hang startup` | bug,infra,perf | ? | - |
| - | [#53997](https://github.com/sgl-project/sglang/pull/53997) `[Chore] release: Cherry-pick [Feat] rust-server: Serve Qwen3-VL video on /generate and chat to release/v1.0.0 ` | infra | ? | - |
| - | [#53998](https://github.com/sgl-project/sglang/pull/53998) `[Chore] release: Cherry-pick [Feat] rust-server: Fall back to the Python MM processor to release/v1.0.0 (#5162` | infra | ? | - |
| - | [#54001](https://github.com/sgl-project/sglang/pull/54001) `[Doc] docs: Document activation monitors and Iris Content Guard` |  | ? | - |
| - | [#54014](https://github.com/sgl-project/sglang/pull/54014) `[Fix] rerank: Render Qwen3-Reranker checkpoint chat templates with the roles they select` | bug,infra | ? | - |
| - | [#54015](https://github.com/sgl-project/sglang/pull/54015) `[Test] unit: Speed up the slowest CPU unit tests` | infra,perf | ? | - |
| - | [#54018](https://github.com/sgl-project/sglang/pull/54018) `[Fix] mega_moe: Bound ERNIE eager decode by the automatic request cap` | bug | ? | - |
| - | [#54019](https://github.com/sgl-project/sglang/pull/54019) `[Doc] [NPU] docs: update validated image version to b060 on npu` |  | ? | - |
| - | [#54020](https://github.com/sgl-project/sglang/pull/54020) `[Test] [NPU] qwen3.6-27b: restore eval batch 16 and trim decode graph sizes` |  | ? | - |
| - | [#54024](https://github.com/sgl-project/sglang/pull/54024) `[Perf] sampling: Reuse a decode step's sampling rows while its requests and slots are unchanged` | bug,perf | ? | - |
| P1 | [#54025](https://github.com/sgl-project/sglang/pull/54025) `[Perf] sampling: Gather and apply logit_bias in one Triton launch each` | infra,perf,rocm | main | - |
| P0 | [#54027](https://github.com/sgl-project/sglang/pull/54027) `[Fix] [AMD] inkling2: Read the full sliding window in ROCm decode` | bug,infra,rocm | main | - |
| - | [#54028](https://github.com/sgl-project/sglang/pull/54028) `[Perf] diffusion: Overlap FLUX.2 row reductions with independent TP projections` | infra,perf | ? | - |
| - | [#54029](https://github.com/sgl-project/sglang/pull/54029) `[Feat] [MLU] runtime: Add graph execution and profiling` | infra | ? | - |
| - | [#54032](https://github.com/sgl-project/sglang/pull/54032) `[Refactor] runtime: Deduplicate tool schema parsing and diffusion weight replies` | infra,perf | ? | - |
| - | [#54036](https://github.com/sgl-project/sglang/pull/54036) `[Feat] Step5: Add reasoning and tool-call parsers` | infra | ? | - |
| - | [#54038](https://github.com/sgl-project/sglang/pull/54038) `[Feat] Step5: Add DSA indexer and sparse-attention kernels` | infra,perf | ? | - |
| P1 | [#54044](https://github.com/sgl-project/sglang/pull/54044) `[Feat] [AMD] inkling2: Support deterministic inference on MI35x` | infra,perf,rocm | main | - |
| - | [#54045](https://github.com/sgl-project/sglang/pull/54045) `[Test] CI: Move superseded GPU e2e tests to nightly and trim inherited variant suites` | infra,perf | ? | - |
| - | [#54050](https://github.com/sgl-project/sglang/pull/54050) `[Refactor] deepseek: Use native recipe protocol conversion` | infra | ? | - |
| - | [#54054](https://github.com/sgl-project/sglang/pull/54054) `[Doc] cookbook: Render AgentX sidecar-mode launches with their pinned srt-slurm` | infra | ? | - |
| - | [#54056](https://github.com/sgl-project/sglang/issues/54056) `[CI] test_rust_native_mm_e2e.py fails on main: Pinned media connections require a direct route (proxied 5090 r` | infra | ? | - |
| - | [#54059](https://github.com/sgl-project/sglang/pull/54059) `[Perf] multimodal: [sglang-miles] Keep token-space locate_media and layout digests off torch` | perf | ? | - |
| P1 | [#54060](https://github.com/sgl-project/sglang/pull/54060) `[Fix] weight_cache: Include MoE runner in cache compatibility checks` | bug,infra,perf | main | - |
| - | [#54065](https://github.com/sgl-project/sglang/pull/54065) `[Refactor] scheduler: Move Req into managers/req.py` | infra,perf | ? | - |
| - | [#54099](https://github.com/sgl-project/sglang/pull/54099) `[Perf] diffusion: Encode finalized Hy-Nomas frames during offline VAE decoding` | infra,perf | ? | - |
| - | [#54113](https://github.com/sgl-project/sglang/pull/54113) `[Doc] blogs: Sync LMSYS SGLang blog cards` |  | ? | - |
| - | [#54116](https://github.com/sgl-project/sglang/pull/54116) `[Perf] diffusion: Pack Qwen-Image residual norm outputs for SM120 NVFP4` | infra,nvidia,perf,quant | ? | - |
| - | [#54118](https://github.com/sgl-project/sglang/pull/54118) `[CI] test: Skip Rust media URL tests on hosts behind a proxy` | infra | ? | - |
| - | [#54119](https://github.com/sgl-project/sglang/pull/54119) `[CI] [NPU] e2e: case-level topology and L3 HiCache GPQA coverage` | infra | ? | - |
| - | [#54131](https://github.com/sgl-project/sglang/pull/54131) `[Doc] docs: Remove references from the classify page` |  | ? | - |
| P0 | [#54134](https://github.com/sgl-project/sglang/pull/54134) `[Fix] GLM-4.7-Flash: Map fused layers to checkpoint shards for quantization ignore lists (partial cherry-pick ` | bug,perf,quant | amd_march | - |
| - | [#54151](https://github.com/sgl-project/sglang/pull/54151) `[Chore] [AMD] docker: Build Triton 3.9 and uTLX for gfx1250-rocm1010` | infra,rocm | ? | - |
| - | [#54158](https://github.com/sgl-project/sglang/pull/54158) `[Perf] diffusion: Skip encoded image payloads in persisted URL responses` | infra,perf | ? | - |
| - | [#54165](https://github.com/sgl-project/sglang/pull/54165) `[CI] health-check: Skip the fail-fast check when the API quota is exhausted` | infra | ? | - |
| - | [#54167](https://github.com/sgl-project/sglang/pull/54167) `[CI] [AMD] mori: Gate the PR tests on run-ci` | infra,rocm | ? | - |
| - | [#54170](https://github.com/sgl-project/sglang/pull/54170) `[Fix] tests: Probe the kv_events publisher port with a plain socket` | bug,infra | ? | - |
| - | [#54172](https://github.com/sgl-project/sglang/pull/54172) `[Chore] ci: Grant yz-wqf CI permissions` | infra | ? | - |
| - | [#54193](https://github.com/sgl-project/sglang/pull/54193) `[Fix] simulator: Count host time once across offline idle gaps` | bug,infra | ? | - |
| - | [#54224](https://github.com/sgl-project/sglang/pull/54224) `[Fix] multimodal: Preserve token IDs in MiMo-ASR audio prompts` | bug,infra | ? | - |
| - | [#54225](https://github.com/sgl-project/sglang/pull/54225) `[Doc] [AMD] GLM-5.3: Align the MI355X FP8 C1-C10 recipes with InferenceX #5168` | quant,rocm | ? | - |
| - | [#54228](https://github.com/sgl-project/sglang/pull/54228) `[Chore] sampling: Move the MM pad shift check to req_types and fix two stale texts` | bug | ? | - |
| - | [#54233](https://github.com/sgl-project/sglang/pull/54233) `[Test] [MLU] server_args: Isolate platform facts in custom all-reduce default test` |  | ? | - |
| - | [#54235](https://github.com/sgl-project/sglang/pull/54235) `[Feat] v1/loads: Report the engine process start time` | infra | ? | - |
| - | [#54237](https://github.com/sgl-project/sglang/pull/54237) `[Doc] skills: Add CI audit patterns from recent trims and simplify the CI skills` | infra | ? | - |
| P1 | [#54238](https://github.com/sgl-project/sglang/pull/54238) `[Fix] disaggregation: Under PP, wait for the chunk's forward before sending an intermediate prefill chunk` | bug,infra | main | - |
| - | [#54241](https://github.com/sgl-project/sglang/pull/54241) `[Fix] gemma3n: Pad audio embeddings before batching` | bug,infra | ? | - |
| - | [#54242](https://github.com/sgl-project/sglang/pull/54242) `[Fix] [CPU] normalization: Respect residual strides in fused add-norm kernels` | bug,infra,perf | ? | - |
| - | [#54243](https://github.com/sgl-project/sglang/pull/54243) `[CI] diffusion: Use the main HF_TOKEN instead of the diffusion-specific secret` | infra,perf,rocm | ? | - |
| - | [#54264](https://github.com/sgl-project/sglang/pull/54264) `[Fix] disaggregation: Clear the deferred-abort tracker when the prealloc queue drops a failed request` | bug | ? | - |
| - | [#54265](https://github.com/sgl-project/sglang/pull/54265) `[Fix] encoder: Reject mm_items with no leaves before dispatch` | bug | ? | - |
| - | [#54266](https://github.com/sgl-project/sglang/pull/54266) `[Chore] release: Bump docs install version to 1.0.0` | infra,rocm | ? | - |
| - | [#54267](https://github.com/sgl-project/sglang/pull/54267) `[Doc] blogs: Sync LMSYS SGLang blog cards` |  | ? | - |
| P1 | [#54270](https://github.com/sgl-project/sglang/pull/54270) `[Perf] mem_cache: Compile the SWA page-free kernel at allocator init instead of on the first serving-time free` | infra,perf | main | - |
| - | [#54271](https://github.com/sgl-project/sglang/pull/54271) `[Doc] cookbook: Browse models by modality and use case from page tags` | perf | ? | - |
| - | [#54274](https://github.com/sgl-project/sglang/pull/54274) `[Fix] [NPU] test: Pass sampling_info to DSpark _run_forward contract test` | bug,infra | ? | - |
| - | [#54278](https://github.com/sgl-project/sglang/pull/54278) `[Feat] rust-server: Serve flat prompt and output top logprobs, and input candidate weights, on native /generat` | infra | ? | - |
| P1 | [#54285](https://github.com/sgl-project/sglang/pull/54285) `[Perf] [AMD] carv2: Default to carv2 on gfx1250 SPX, with an inbox all-reduce and an all-gather` | infra,perf,rocm | main | - |
| - | [#54286](https://github.com/sgl-project/sglang/pull/54286) `[Fix] [CPU] runtime_context: Make moe_input_attn_tp_sliced graph-visible to avoid per-layer graph breaks under` | bug,infra | ? | - |
| - | [#54294](https://github.com/sgl-project/sglang/pull/54294) `[Perf] pd: Queue a parked request's last KV send when decode's transfer info arrives` | infra,perf | ? | - |
| - | [#54297](https://github.com/sgl-project/sglang/pull/54297) `[Doc] cookbook: Add Motubrain 2.0 command picker and tighten prose` |  | ? | - |
| - | [#54301](https://github.com/sgl-project/sglang/pull/54301) `[Refactor] pd: Rename `send_kv_chunk` to `send_kv` and drop its `last_chunk` flag` | infra | ? | - |
| P1 | [#54302](https://github.com/sgl-project/sglang/pull/54302) `[Fix] EPD: view the RDMA landing buffer with the encoder's dtype` | bug | main | - |
| - | [#54315](https://github.com/sgl-project/sglang/pull/54315) `[Fix] [MUSA] fa3: Match the parent forward signatures and read disable_chunked_prefix_cache via get_schedule` | bug,infra,nvidia | ? | - |
| - | [#54316](https://github.com/sgl-project/sglang/pull/54316) `[Fix] speculative: Read the all-greedy fact from SamplingFacts in the DFly verify` | bug | ? | - |
| - | [#54318](https://github.com/sgl-project/sglang/pull/54318) `[Test] hicache: Bound the two-pass GSM8K output budget for small KV pools` | infra,perf,rocm | ? | - |
| - | [#54331](https://github.com/sgl-project/sglang/pull/54331) `[Refactor] cleanup: Remove dead code left by recent refactors, with no behavior change` | bug,infra,perf,quant | ? | - |
| - | [#54338](https://github.com/sgl-project/sglang/issues/54338) `[Bug] diffusion: MiniMax-H3 with a LoRA fails every request at TP 1 since #52480 ('RowParallelLinearWithLoRA' ` | perf | ? | - |
| - | [#54345](https://github.com/sgl-project/sglang/pull/54345) `[Fix] [AMD] test: Bound the GLM-5.2 DCP4 evicted HiCache GSM8K budget` | bug,rocm | ? | - |
| - | [#54349](https://github.com/sgl-project/sglang/pull/54349) `[Doc] [NPU] docs: update NPU model tutorials` |  | ? | - |
| - | [#54356](https://github.com/sgl-project/sglang/pull/54356) `[Test] [NPU] glm5_3: Fail fast on a stuck PD warmup in the DCP case` |  | ? | - |
| P0 | [#54360](https://github.com/sgl-project/sglang/pull/54360) `[Fix] [AMD] mem_cache: Keep GDN verify snapshots under the AMD monokernel` | bug,infra,rocm | main | - |
| - | [#54365](https://github.com/sgl-project/sglang/pull/54365) `[Test] [Ascend] unit/npu: Align NPU unit tests with test conventions` | infra | ? | - |
| - | [#54386](https://github.com/sgl-project/sglang/pull/54386) `[Fix] hicache: Fall back to host memory when the cgroup is above the namespace root` | bug,infra | ? | - |
| - | [#54388](https://github.com/sgl-project/sglang/issues/54388) `[Bug] telechat model TP2 + CP2 + DSPARK crash` | bug | ? | - |
| - | [#54390](https://github.com/sgl-project/sglang/pull/54390) `[Fix] rust-server: Drop a custom_params the request log emptied` | bug | ? | - |
| - | [#54392](https://github.com/sgl-project/sglang/pull/54392) `[Fix] [AMD] diffusion: Set not default to aiter attention on gfx1151` | bug,infra,perf,rocm | ? | - |
| - | [#54393](https://github.com/sgl-project/sglang/pull/54393) `[CI] [NPU] ascend: Fix multi-node e2e case-name outputs and separate router pods` | bug,infra | ? | - |
| - | [#54396](https://github.com/sgl-project/sglang/pull/54396) `[CI] test: Send the skip-tokenizer-init VLM image inline so proxied runners pass` | infra | ? | - |
| - | [#54401](https://github.com/sgl-project/sglang/pull/54401) `[Fix] diffusion: [sglang-miles] Run the model's pre-queue hook for rollout requests` | bug,perf | ? | - |
| - | [#54404](https://github.com/sgl-project/sglang/pull/54404) `[Refactor] sampling: Name the verify accepts and the sampling launch state consistently` | infra,perf | ? | - |
| - | [#54409](https://github.com/sgl-project/sglang/pull/54409) `[Feat] speculative: DFly verifies grammar and custom logit processors` | infra | ? | - |
| - | [#54415](https://github.com/sgl-project/sglang/pull/54415) `[Perf] [PD] decode: keep tiny per-step H2D copies off the copy engine during host-receive load back` | infra,perf | ? | - |
| - | [#54423](https://github.com/sgl-project/sglang/pull/54423) `[Fix] processor: Regenerate DeepSeek V4 parity fixtures for sgl-deepseek-recipe 0.2.2` | bug,infra | ? | - |
| - | [#54426](https://github.com/sgl-project/sglang/pull/54426) `[Fix] multimodal: Keep KV prefix sharing across requests with different media` | bug,infra | ? | - |
| P1 | [#54439](https://github.com/sgl-project/sglang/pull/54439) `[Fix] flashinfer-autotune: Stop discarding the autotune cache when per-rank caches differ` | bug,infra,nvidia,perf | main | - |
| - | [#54440](https://github.com/sgl-project/sglang/pull/54440) `[Fix] ci: Leave part of the shared API quota to CI in the runner utilization scan` | bug,infra | ? | - |
| - | [#54453](https://github.com/sgl-project/sglang/pull/54453) `[Fix] tests: Read the Qwen parity dataset rows from a downloaded shard` | bug,infra | ? | - |
| - | [#54461](https://github.com/sgl-project/sglang/pull/54461) `[Fix] diffusion/MAGI: Serve requests on a pipeline without guidance` | bug,infra,perf | ? | - |
| - | [#54462](https://github.com/sgl-project/sglang/pull/54462) `[Fix] diffusion/MAGI: Check the arch and stage configs against the checkpoint at startup` | bug,infra,perf | ? | - |
| P1 | [#54463](https://github.com/sgl-project/sglang/pull/54463) `[Perf] causal_conv1d: prefetch prefill input rows 8 tokens ahead` | infra,perf | main | - |
| - | [#54468](https://github.com/sgl-project/sglang/pull/54468) `[Doc] cookbook: Add Amazon Ergo deployment cookbook and CLI recipes` | infra | ? | - |
| - | [#54482](https://github.com/sgl-project/sglang/pull/54482) `[Fix] test: Stop double-freeing the inserted duplicate prefix in PD cache tests and run CPU CI with invariant ` | bug,infra,perf | ? | - |
| P0 | [#54483](https://github.com/sgl-project/sglang/pull/54483) `[Doc] [AMD] GLM-5.2/5.3: Align the MI355X MXFP4 recipes with InferenceX #5306` | quant,rocm | main | - |
| P1 | [#54508](https://github.com/sgl-project/sglang/pull/54508) `[Refactor] scheduler: Replace the enable_overlap switch with the facts its readers need` | infra,perf | main | - |
| - | [#54510](https://github.com/sgl-project/sglang/pull/54510) `[Feat] marlin: Serve block-quantized FP8 MoE experts as W8A16 on Marlin` | infra,quant | ? | - |
| P1 | [#54515](https://github.com/sgl-project/sglang/pull/54515) `[Perf] mem_cache: Skip the prefix rewrite for requests that already hold their req_to_token row` | infra,perf | main | - |
| - | [#54518](https://github.com/sgl-project/sglang/pull/54518) `[Fix] moe: Use Marlin for DeepSeek MXFP4 draft experts on SM90 and SM120` | bug,infra,nvidia,quant | ? | - |
| P1 | [#54521](https://github.com/sgl-project/sglang/pull/54521) `[Fix] kimi-k3: order the AttnRes score-partial reads before the next chunk's writes` | bug,infra,perf | main | - |
| - | [#54522](https://github.com/sgl-project/sglang/pull/54522) `[Feat] diffusion: [sglang-miles] Name shared sampling fields on the rollout request and reject unknown keys` | perf | ? | - |
| - | [#54523](https://github.com/sgl-project/sglang/pull/54523) `[Refactor] pd: Handle decode transfer info in one KV manager hook and split out send helpers` |  | ? | - |
| - | [#54527](https://github.com/sgl-project/sglang/pull/54527) `[Fix] kimi_k3: Default Kimi-K3.1 to flashmla_kv DSA under unified memory` | bug,nvidia | ? | - |
| - | [#54528](https://github.com/sgl-project/sglang/pull/54528) `[Refactor] sampling: Unify verify facts and the after-watermark stages` | infra,perf | ? | - |
| - | [#54529](https://github.com/sgl-project/sglang/pull/54529) `[Refactor] sampling: Bind each verify to its VerifyRows` |  | ? | - |
| - | [#54530](https://github.com/sgl-project/sglang/pull/54530) `[Refactor] layer_boundary: Share DP return selection across model transports` |  | ? | - |
| - | [#54531](https://github.com/sgl-project/sglang/pull/54531) `[Refactor] deepseek-v4: Reuse boundary DP transport and complete MoE sums explicitly` |  | ? | - |
| - | [#54532](https://github.com/sgl-project/sglang/pull/54532) `[Refactor] dp_attention: Share the TBO shard layout and asynchronous gather` |  | ? | - |
| P1 | [#54540](https://github.com/sgl-project/sglang/pull/54540) `[Fix] deepseek-v4: Preserve live prefill rows through TBO metadata` | bug,infra | main | - |
| - | [#54541](https://github.com/sgl-project/sglang/pull/54541) `[Doc] blogs: Sync LMSYS SGLang blog cards` |  | ? | - |
| P1 | [#54554](https://github.com/sgl-project/sglang/pull/54554) `[Fix] disaggregation: Notify decode when prefill aborts a request` | bug,infra | main | - |
| P1 | [#54555](https://github.com/sgl-project/sglang/pull/54555) `[Perf] scheduler: Drop the prompt text of tokenized text-only requests before the rank broadcast` | infra,perf | main | - |
| - | [#54557](https://github.com/sgl-project/sglang/pull/54557) `[CI] pr-test: Run PR Test Base and Extra for stacked PRs again` | infra | ? | - |
| - | [#54558](https://github.com/sgl-project/sglang/pull/54558) `[Chore] ci: :wrench: Grant TallMessiWu CI permissions` | infra | ? | - |
| - | [#54561](https://github.com/sgl-project/sglang/pull/54561) `[Feat] mem_cache: Tell the KV pool which request rows static storage handed out, at the next forward` | infra | ? | - |
| - | [#54564](https://github.com/sgl-project/sglang/pull/54564) `[Fix] simulator: Auto-detect CPU simulation mode for sglang-cpu installations` | bug,infra | ? | - |
| P1 | [#54576](https://github.com/sgl-project/sglang/pull/54576) `[Fix] disaggregation: Agree on prefill_complete room release across attention TP and CP ranks` | bug,infra | main | - |
| - | [#54590](https://github.com/sgl-project/sglang/pull/54590) `[CI] NPU: Drop unused base-a CPU coverage job` | infra | ? | - |
| P0 | [#54592](https://github.com/sgl-project/sglang/issues/54592) `[Bug] multimodal: Per-request media cache_salt (#47120) wipes KV prefix cache on every multi-turn image append` | perf | ? | - |
| - | [#54597](https://github.com/sgl-project/sglang/pull/54597) `[Fix] test: Use the non-speculative algorithm in the multimodal routed-expert test` | bug,infra | ? | - |
| - | [#54598](https://github.com/sgl-project/sglang/pull/54598) `[CI] sgl-fa3: Build and publish cu134 wheels against torch 2.15.0` | infra,nvidia | ? | - |
| - | [#54599](https://github.com/sgl-project/sglang/pull/54599) `[CI] sgl-deep-ep-v25: Build against torch 2.15.0 from the cu134 index` | infra | ? | - |
| - | [#54603](https://github.com/sgl-project/sglang/pull/54603) `[Fix] hicache: Fix Mooncake startup in pipeline parallel test` | bug | ? | - |
| - | [#54611](https://github.com/sgl-project/sglang/pull/54611) `[Chore] release: Bump sgl-kernel version to 0.4.12` | infra,perf,rocm | ? | - |
| P0 | [#54612](https://github.com/sgl-project/sglang/pull/54612) `[Fix] [AMD] hicache: Bound hipHostMalloc host pools by the free GTT` | bug,infra,rocm | main | - |
| - | [#54614](https://github.com/sgl-project/sglang/pull/54614) `[Feat] CI: Add weight cache daemon rerun group` | infra,perf | ? | - |
| - | [#54615](https://github.com/sgl-project/sglang/pull/54615) `[Doc] [NPU] docs: refresh best practices on npu` |  | ? | - |
| - | [#54616](https://github.com/sgl-project/sglang/pull/54616) `[CI] permissions: Remove CI cooldown for zx3xyy` | infra | ? | - |
| P0 | [#54619](https://github.com/sgl-project/sglang/pull/54619) `[Doc] [AMD] GLM-5.2: Restore the MI355X MXFP4 Gluon recipe` | quant,rocm | main | - |
| - | [#54629](https://github.com/sgl-project/sglang/pull/54629) `[Fix] cookbook: Synchronize the generated model index` | bug | ? | - |
| - | [#54636](https://github.com/sgl-project/sglang/pull/54636) `[Fix] cuda-graph: Preserve request IDs in prefill replay` | bug,nvidia | ? | - |
| - | [#54650](https://github.com/sgl-project/sglang/pull/54650) `[Fix] [NPU] moe: Use the loaded batch for prefill CP AllGather` | bug,infra | ? | - |
| - | [#54651](https://github.com/sgl-project/sglang/pull/54651) `[Doc] docs: Fix commands and examples that fail on 1.0` | bug,infra,perf | ? | - |
| - | [#54652](https://github.com/sgl-project/sglang/pull/54652) `[Doc] docs: Fix defaults, choices and descriptions that do not match the code` | bug,infra,quant | ? | - |
| - | [#54667](https://github.com/sgl-project/sglang/pull/54667) `[CI] [NPU] test: Split NPU PR tests into key-path and extra blocks` | infra,quant | ? | - |
| - | [#54711](https://github.com/sgl-project/sglang/issues/54711) `[CI] test_dflash_logits.py fails on main: SamplingPipeline has no attribute plan_verify` | infra | ? | - |
| - | [#54714](https://github.com/sgl-project/sglang/pull/54714) `[Fix] dflash: Fix sparse verify after the SamplingPipeline bind_verify rename` | bug | ? | - |
| P0 | [#54732](https://github.com/sgl-project/sglang/pull/54732) `[Fix] [AMD] diffusion: Reduce TP groups with carv2 on gfx1250, where the legacy custom all-reduce returns wron` | bug,infra,perf,rocm | main | - |
| - | [#54776](https://github.com/sgl-project/sglang/pull/54776) `[Perf] diffusion/flux2: Fuse decoder convolution bias and residual on SM103` | infra,nvidia,perf | ? | - |
| - | [#54786](https://github.com/sgl-project/sglang/pull/54786) `[Fix] lora: [sglang-miles] Keep expert slab names out of streamed LoR…` | bug | ? | - |
| - | [#54800](https://github.com/sgl-project/sglang/pull/54800) `[Refactor] speculative: Bind the sampling barrier on the target worker once` | infra | ? | - |
| - | [#54803](https://github.com/sgl-project/sglang/pull/54803) `[Perf] diffusion: Coordinate Qwen-Image 2.1 reference VAE cache hits across ranks` | infra,perf | ? | - |
| P0 | [#54804](https://github.com/sgl-project/sglang/pull/54804) `[Fix] pd: Require equal aux row sizes except for hidden states` | bug,infra | main | - |
| - | [#54812](https://github.com/sgl-project/sglang/pull/54812) `[Perf] pd: Split DCP relayout sends into pack windows in the transfer workers` | perf | ? | - |
| - | [#54814](https://github.com/sgl-project/sglang/pull/54814) `[Refactor] pd: Hold a parked request's KV send in the common KV manager` |  | ? | - |
| P1 | [#54822](https://github.com/sgl-project/sglang/pull/54822) `[Fix] speculative: Run the sampling barrier before a mixed step samples grammar rows` | bug | main | - |
| - | [#54828](https://github.com/sgl-project/sglang/pull/54828) `[Chore] chore: Add avjves to multimodal_gen CODEOWNERS and CI_PERMISSIONS` |  | ? | - |
| - | [#54834](https://github.com/sgl-project/sglang/pull/54834) `[Refactor] scheduler: Sample non-speculative overlap steps behind the sampling barrier` | perf | ? | - |
| - | [#54835](https://github.com/sgl-project/sglang/pull/54835) `[CI] whl-release: Run the wheel tests in a Python 3.12 venv` | infra | ? | - |
| - | [#54839](https://github.com/sgl-project/sglang/pull/54839) `[CI] sgl-fa3: Build the release wheel with BUILD_JOBS=8` | infra,nvidia | ? | - |
| P1 | [#54845](https://github.com/sgl-project/sglang/pull/54845) `[Feat] pd: Support prefill_complete decode allocation on NIXL` | infra | main | - |
| - | [#54849](https://github.com/sgl-project/sglang/pull/54849) `[Refactor] scheduler: Remove delayed sampling` | infra | ? | - |
| - | [#54868](https://github.com/sgl-project/sglang/pull/54868) `[CI] sgl-kernel: Build the x86 release wheel with BUILD_JOBS=8` | infra,perf | ? | - |
| - | [#54873](https://github.com/sgl-project/sglang/pull/54873) `[CI] sgl-fa3: Build the release wheel with CPython 3.12` | infra,nvidia | ? | - |
| - | [#54876](https://github.com/sgl-project/sglang/pull/54876) `[Perf] Diffusion: Align HiDream-O1 attention mask rows for CUDA SDPA` | infra,nvidia,perf | ? | - |
| - | [#54887](https://github.com/sgl-project/sglang/pull/54887) `[Perf] Diffusion: Use grouped attention on late HiDream-O1 high-quality steps on SM100` | infra,nvidia,perf | ? | - |
| - | [#54892](https://github.com/sgl-project/sglang/pull/54892) `[CI] [NPU] test: Add a nightly fast lane for the full PR suite` | infra | ? | - |
| - | [#54893](https://github.com/sgl-project/sglang/pull/54893) `[Fix] hicache: Isolate Mooncake test service ports` | bug | ? | - |
| - | [#54895](https://github.com/sgl-project/sglang/pull/54895) `[Perf] Diffusion: Keep LongCat text and image tokens joined across single-stream blocks` | infra,perf | ? | - |
| - | [#54903](https://github.com/sgl-project/sglang/pull/54903) `[CI] [NPU] test: Show the suite name in NPU partition job titles` | infra | ? | - |
| - | [#54908](https://github.com/sgl-project/sglang/pull/54908) `[Fix] docker: Cap cryptography below 51 so the azure extras resolve` | bug,infra | ? | - |
| - | [#54909](https://github.com/sgl-project/sglang/pull/54909) `[Perf] Diffusion: Replay HiDream-O1 denoising at warmed text lengths and patch grids` | infra,perf | ? | - |
| - | [#54914](https://github.com/sgl-project/sglang/pull/54914) `[Fix] tests: Accept versioned CUDA runtime link flags` | bug,infra,nvidia | ? | - |
| - | [#54919](https://github.com/sgl-project/sglang/pull/54919) `[Perf] Diffusion: Read packed Q and K heads directly in RMSNorm` | infra,perf | ? | - |
| - | [#54924](https://github.com/sgl-project/sglang/pull/54924) `[Perf] Diffusion: Reuse frame-constant Wan TI2V modulation slices` | infra,perf | ? | - |
| - | [#54925](https://github.com/sgl-project/sglang/pull/54925) `[Doc] install: Add native build prerequisites before first launch` | infra | ? | - |
| - | [#54927](https://github.com/sgl-project/sglang/pull/54927) `[Chore] [XPU] kernel: Bump sglang-kernel-xpu to 0.7.0 and stabilize Mamba radix cache test` | infra,nvidia,perf | ? | - |
| - | [#54940](https://github.com/sgl-project/sglang/pull/54940) `[Fix] [NVIDIA] attention: Stop passing max_seqlen_k to FA3 extend, which crashes non-MLA models on Hopper` | bug,nvidia | ? | - |
| - | [#54942](https://github.com/sgl-project/sglang/pull/54942) `[Fix] [NPU] moe: Enable fused clipped SwiGLU outside DeepSeek V4.1` | bug,infra,perf | ? | - |
| - | [#54945](https://github.com/sgl-project/sglang/pull/54945) `[Perf] Diffusion: Avoid repeated quality-fusion scans on unmarked transformers` | infra,perf | ? | - |
| - | [#54947](https://github.com/sgl-project/sglang/pull/54947) `[Perf] Diffusion: Use native grouped SDPA for masked HiDream attention` | infra,perf | ? | - |
| - | [#54954](https://github.com/sgl-project/sglang/pull/54954) `[Fix] [AMD] platform: Avoid initializing HIP during SAIL detection` | bug,infra,perf,rocm | ? | - |
| P1 | [#54955](https://github.com/sgl-project/sglang/pull/54955) `[Perf] [AMD] model-runner: Skip the default Kimi K3.1 cuBLASLt sweep on ROCm` | infra,perf,rocm | main | - |
| P1 | [#54961](https://github.com/sgl-project/sglang/pull/54961) `[AMD] amd_march: Rebase onto v1.0.0` | perf,rocm | amd_march | - |
| - | [#54967](https://github.com/sgl-project/sglang/pull/54967) `[Test] [NPU] moonlight: lower the GSM8K accuracy baseline to 0.80` | risk | ? | - |
| - | [#54973](https://github.com/sgl-project/sglang/pull/54973) `[Perf] Diffusion: speed up the high-quality Qwen decoder upsample on SM103` | infra,nvidia,perf | ? | - |
| - | [#54987](https://github.com/sgl-project/sglang/pull/54987) `[CI] [NPU] test: Report extra-a recommendations as run in full, not 'not run'` | infra | ? | - |
| - | [#54994](https://github.com/sgl-project/sglang/pull/54994) `[Fix] diffusion/ming: Match the official sampling schedule and HTTP noise` | bug,infra,perf | ? | - |
| - | [#54995](https://github.com/sgl-project/sglang/pull/54995) `[Perf] Diffusion: Replay camera-conditioned SANA-WM Stage 1 denoising with breakable CUDA graphs` | infra,nvidia,perf | ? | - |
| - | [#54998](https://github.com/sgl-project/sglang/pull/54998) `[Feat] diffusion/ming: Support Ming-Image-0.2-Design-Layer` | infra,perf | ? | - |
| - | [#55026](https://github.com/sgl-project/sglang/issues/55026) `[CI] test_tree_attention.py fails on main: FlashAttentionBackend has no attribute device_capability` | infra | ? | - |
| - | [#55040](https://github.com/sgl-project/sglang/pull/55040) `[Fix] moe: Skip swap-AB tactics with a static 2-CTA GEMM1 (SGLANG_DISABLE_CUTEDSL_MOE_SWAPAB_STATIC_2CTA_GEMM1` | bug,nvidia | ? | - |
| - | [#55048](https://github.com/sgl-project/sglang/pull/55048) `[Test] [NPU] kimi-k3: raise the gpqa server warmup timeout to 1200s` |  | ? | - |
| - | [#55050](https://github.com/sgl-project/sglang/pull/55050) `[Refactor] model-runner: Bind a runner's per-model values in one scope` |  | ? | - |
| - | [#55051](https://github.com/sgl-project/sglang/pull/55051) `[Refactor] attention: Resolve linear-attention kernels once per model` | perf | ? | - |
| - | [#55052](https://github.com/sgl-project/sglang/pull/55052) `[Refactor] moe: Resolve MoE backends and the shared-expert layout once per model` |  | ? | - |
| P1 | [#55053](https://github.com/sgl-project/sglang/pull/55053) `[Fix] speculative: Build and run STANDALONE and multi-layer EAGLE drafts with their own MoE runner` | bug,infra | main | - |
| P1 | [#55054](https://github.com/sgl-project/sglang/pull/55054) `[Refactor] moe: Retire the draft MoE swap contexts and read per-model values in a model scope` | infra,perf,quant | main | - |
| - | [#55059](https://github.com/sgl-project/sglang/pull/55059) `[Fix] tests: Initialize device capability in the FA4 tree attention fixture` | bug,nvidia | ? | - |
| - | [#55065](https://github.com/sgl-project/sglang/pull/55065) `[Doc] cookbook: Add GLM-5.3-Flash AgentX launches and refresh SemiAnalysis AgentX lanes` |  | ? | - |
| - | [#55073](https://github.com/sgl-project/sglang/pull/55073) `[Fix] [NPU] test: Align FP8 MLA FIA reference and tolerance in test_npu_mla_fia_low_heads` | bug,infra,quant | ? | - |
| - | [#55075](https://github.com/sgl-project/sglang/pull/55075) `[Fix] tests: Set the Mooncake metrics port in the speculative HiCache storage test` | bug | ? | - |
| - | [#55076](https://github.com/sgl-project/sglang/pull/55076) `[Perf] Diffusion: Fuse SANA-WM bidirectional temporal K filtering` | infra,perf | ? | - |
| P1 | [#55085](https://github.com/sgl-project/sglang/pull/55085) `[Chore] [AMD] aiter: Bump the gfx942/gfx950 pin to 09497204` | infra,rocm | main | - |
| - | [#55092](https://github.com/sgl-project/sglang/pull/55092) `[Perf] diffusion: Optimize Pi0.5 action attention on SM120` | infra,nvidia,perf | ? | - |
| - | [#55093](https://github.com/sgl-project/sglang/pull/55093) `[Doc] speculative: Document per-model MoE and linear-attention choices` |  | ? | - |
| - | [#55096](https://github.com/sgl-project/sglang/pull/55096) `[Perf] Diffusion: Fuse the SANA-WM RMSNorm weight epilogue` | infra,perf | ? | - |
| - | [#55097](https://github.com/sgl-project/sglang/pull/55097) `[Perf] Diffusion: Fuse resident Anima gated residual normalization on SM103` | infra,nvidia,perf | ? | - |
| P0 | [#55100](https://github.com/sgl-project/sglang/pull/55100) `[Fix] VLM: Preserve Qwen and Kimi image geometry across EPD` | bug,infra | main | - |
| - | [#55106](https://github.com/sgl-project/sglang/pull/55106) `[Perf] Diffusion: Tile full-context FLUX.2 VAE attention at 2048px on SM103` | infra,nvidia,perf | ? | - |
| - | [#55109](https://github.com/sgl-project/sglang/pull/55109) `[Fix] tests: Initialize device capability in the inkling2 anchored attention fixture` | bug,infra | ? | - |
| - | [#55112](https://github.com/sgl-project/sglang/pull/55112) `[Perf] Diffusion: Fuse the SANA-WM spatial depthwise convolution and rounded GLU on SM100` | infra,nvidia,perf | ? | - |
| - | [#55117](https://github.com/sgl-project/sglang/pull/55117) `[Fix] tests: Stop patching the removed shard-size check in test_storage_inventory` | bug,infra | ? | - |
| - | [#55119](https://github.com/sgl-project/sglang/pull/55119) `[Fix] tests: Give the DSV4 attention mock runner a model scope` | bug,infra | ? | - |
| - | [#55125](https://github.com/sgl-project/sglang/pull/55125) `[Doc] diffusion: Separate request batching from HunyuanImage edit controls` | infra,perf | ? | - |
| P1 | [#55141](https://github.com/sgl-project/sglang/pull/55141) `[Chore] [AMD] monokernels: Pin sgl-amd-mono at b444319c` | infra,rocm | main | - |
| - | [#55152](https://github.com/sgl-project/sglang/pull/55152) `[Chore] ci: Restore the runtime Docker image release workflow` | infra | ? | - |
| P1 | [#55162](https://github.com/sgl-project/sglang/pull/55162) `[Doc] docs: Fix four more statements that do not match the code` | bug | main | - |
| - | [#55163](https://github.com/sgl-project/sglang/pull/55163) `[Fix] sampling: Let -inf-masked logits pass the async Inf probe` | bug | ? | - |
| - | [#55172](https://github.com/sgl-project/sglang/pull/55172) `[Fix] sgl-router: Merge prefill routed experts into buffered PD OpenAI responses` | bug,infra | ? | - |
| - | [#55185](https://github.com/sgl-project/sglang/pull/55185) `[Doc] cookbook: Add Qwen4-35B-A3B cookbook` |  | ? | - |
| - | [#55188](https://github.com/sgl-project/sglang/pull/55188) `[Doc] cookbook: Verify Qwen4 FP8 on M890 and disable it on 810E` | infra,quant | ? | - |
| - | [#55206](https://github.com/sgl-project/sglang/pull/55206) `[Doc] cookbook: Fix Qwen4 source installation` | bug | ? | - |
| - | [#55207](https://github.com/sgl-project/sglang/issues/55207) `[CI] test_serve_backends.py and Lint docs links fail on main: Qwen4-35B-A3B cookbook commands (after #55185)` | infra | ? | - |
| - | [#55211](https://github.com/sgl-project/sglang/pull/55211) `[Fix] cookbook: Fix the Qwen4-35B-A3B cookbook checks on main after #55185` | bug,infra | ? | - |
| - | [#55216](https://github.com/sgl-project/sglang/pull/55216) `[Fix] mooncake: Fall back to batch_is_exist when the master lacks batch_probe_key` | bug,infra | ? | - |
| P1 | [#55221](https://github.com/sgl-project/sglang/pull/55221) `[Test] [Intel] moe: Build Fp8MoEMethod under the Triton backend patch in test_moe_wna16` | infra,nvidia,rocm | main | - |
| - | [#55245](https://github.com/sgl-project/sglang/pull/55245) `[Fix] sgl-router: Merge prefill routed experts into the chat choice meta_info under PD` | bug,infra | ? | - |
| - | [#55247](https://github.com/sgl-project/sglang/pull/55247) `[CI] permissions: Grant CI access to chunxiaozheng` | infra | ? | - |
| - | [#55283](https://github.com/sgl-project/sglang/pull/55283) `[CI] pr-test: Run only the CPU stage for Cookbook command JSON changes` | bug,infra,rocm | ? | - |
| - | [#55302](https://github.com/sgl-project/sglang/pull/55302) `[Doc] cookbook: Add the day-0 exempt list step to the add-model skill` |  | ? | - |

### sglang — Open / submitted (1155 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| - | [#53510](https://github.com/sgl-project/sglang/issues/53510) `Cache-aware scheduling builds a temporary radix tree for a fixed-length waiting-queue comparison` | perf | ? | - |
| - | [#53552](https://github.com/sgl-project/sglang/issues/53552) `[CI] Shared GITHUB_TOKEN quota (15k/h) runs out daily at ~08:55–09:20 UTC; CI jobs fail with "API rate limit e` | infra | ? | - |
| - | [#53560](https://github.com/sgl-project/sglang/issues/53560) `[RFC] Runtime Scheduling Policy Registration and Hot Switching` |  | ? | - |
| - | [#53563](https://github.com/sgl-project/sglang/issues/53563) `[CI] extra-b-test-8-gpu-h200 fails on main: socket.gaierror resolving the runner hostname in MooncakeTestServi` | infra,nvidia | ? | - |
| - | [#53567](https://github.com/sgl-project/sglang/issues/53567) `[Bug] attention DP + speculative decoding: a DP rank with zero local tokens enters _forward_prefill_batch and ` | bug | ? | - |
| - | [#53568](https://github.com/sgl-project/sglang/issues/53568) `[Bug] two servers on one host with attention DP: derived TCP port blocks overlap, second server dies with ZMQE` | perf | ? | - |
| - | [#53570](https://github.com/sgl-project/sglang/issues/53570) `[Feature] sgl-router should honor the live PD role on EndpointSlice rediscovery` |  | ? | - |
| - | [#53571](https://github.com/sgl-project/sglang/issues/53571) `[Bug] mxfp4: the SM120 CUTLASS preprocessing assumes GPT-OSS pair-wise w13 rows and hardcodes its SwiGLU scala` | nvidia,quant | ? | - |
| - | [#53577](https://github.com/sgl-project/sglang/issues/53577) `[Bug] [sgl_kernel] apply_token_bitmask_inplace_cuda: SIGFPE divide-by-zero when batch or indices is empty` |  | ? | - |
| - | [#53578](https://github.com/sgl-project/sglang/issues/53578) `[Bug] [sgl_kernel] rotary_embedding: SIGFPE divide-by-zero on empty batch (num_tokens=0)` |  | ? | - |
| - | [#53579](https://github.com/sgl-project/sglang/issues/53579) `[Bug] [sgl_kernel] sgl_per_token_quant_fp8: triggers cudaErrorMisalignedAddress on non-16B-aligned offset view` | quant | ? | - |
| - | [#53582](https://github.com/sgl-project/sglang/issues/53582) `[Bug] [sgl_kernel] ggml_mul_mat_a8 / ggml_mul_mat_vec_a8: wrong values on non-contiguous activation input` |  | ? | - |
| - | [#53583](https://github.com/sgl-project/sglang/issues/53583) `[Bug] [sgl_kernel] moe_sum: overwrites memory outside strided output slice and returns wrong values` |  | ? | - |
| - | [#53584](https://github.com/sgl-project/sglang/issues/53584) `[Bug] [sgl_kernel] shuffle_rows / apply_shuffle_mul_sum: ignores stride and overwrites out-of-slice memory` |  | ? | - |
| - | [#53585](https://github.com/sgl-project/sglang/issues/53585) `[CI] diffusion-4-gpu-b200 fails on main: HF 401 on gated FLUX.2-dev and ideogram-4-fp8` | infra,nvidia,perf,quant | ? | - |
| - | [#53615](https://github.com/sgl-project/sglang/issues/53615) `[Bug] Jet-Nemotron/JetVLM with --enable-unified-memory never write back their linear-attention state (plain @i` | perf | ? | - |
| P0 | [#53616](https://github.com/sgl-project/sglang/issues/53616) `[Bug] lightning_attention prefill (linear_backend="minimax") applies one decay step too few to the carried sta` | risk | ? | - |
| - | [#53618](https://github.com/sgl-project/sglang/issues/53618) `[Bug] Experimental TRT-LLM dense LoRA: sgemm_lora_b_fwd contracts over unwritten shrink columns, NaN outputs f` | bug,risk | ? | - |
| P1 | [#53652](https://github.com/sgl-project/sglang/issues/53652) `[Bug] ROCm Qwen3.5 MoE FP8: decode CUDA graph capture fails at batch size > 1` | nvidia,quant,rocm | ? | - |
| - | [#53683](https://github.com/sgl-project/sglang/issues/53683) `[Bug] hy_v4 `_topk` hard-depends on flashinfer JIT (needs nvcc) and blocks decode CUDA-graph capture on non-CU` | nvidia | ? | - |
| - | [#53694](https://github.com/sgl-project/sglang/issues/53694) `[Feature] Evaluate opt-in BF16 GEMV support on L4 for EXAONE batch-1 decode` |  | ? | - |
| - | [#53698](https://github.com/sgl-project/sglang/issues/53698) `[PD][RFC] Versioned wire format for the PD control plane` |  | ? | - |
| - | [#53700](https://github.com/sgl-project/sglang/issues/53700) `[Bug] _create_global_tcp_store can hang in broadcast_object_list when ranks disagree on allow_dynamic_membersh` | bug | ? | - |
| - | [#53712](https://github.com/sgl-project/sglang/issues/53712) `[Roadmap] hicache/linker: load-back and backup performance` | perf | ? | - |
| - | [#53739](https://github.com/sgl-project/sglang/issues/53739) `[Feature] AWQ: Decide fused-layer precision from the checkpoint's tensor manifest instead of `packed_modules_m` | perf,quant | ? | - |
| - | [#53741](https://github.com/sgl-project/sglang/issues/53741) `[Bug] Gemma 4 Unified fails the pipeline-parallel capability check` |  | ? | - |
| - | [#53747](https://github.com/sgl-project/sglang/issues/53747) `[Bug] Benchmark client copies the full token ID list for every prefix-only request` | perf | ? | - |
| - | [#53748](https://github.com/sgl-project/sglang/issues/53748) `[Perf] Benchmark sampler builds and encodes the same text for every prefix-only request` | perf | ? | - |
| - | [#53749](https://github.com/sgl-project/sglang/issues/53749) `[Perf] Decode KV offload copies the full prompt before checking whether a stride is ready` | perf | ? | - |
| - | [#53750](https://github.com/sgl-project/sglang/issues/53750) `[Bug] Gemma 4 Triton prefill treats video frame tokens as causal` | rocm | ? | - |
| - | [#53759](https://github.com/sgl-project/sglang/issues/53759) `[Perf] Python detokenize handler rechecks and copies token IDs before decoding` | perf | ? | - |
| - | [#53766](https://github.com/sgl-project/sglang/issues/53766) `[Bug] With --completion-template, /v1/completions requests without suffix get the literal text "None" inserted` |  | ? | - |
| - | [#53767](https://github.com/sgl-project/sglang/issues/53767) `[Bug] Hopper tiny BF16 GEMV accepts contiguous views with misaligned data pointers` | nvidia | ? | - |
| - | [#53791](https://github.com/sgl-project/sglang/issues/53791) `[Feature][NPU] Support MemFabric-backed Engram host offload on Ascend A3/A5` |  | ? | - |
| - | [#53813](https://github.com/sgl-project/sglang/issues/53813) `[Bug] P2P access check (gpu_p2p_access_check) has no timeout: a hung peer copy leaves the server stuck forever` |  | ? | - |
| - | [#53827](https://github.com/sgl-project/sglang/issues/53827) `[Bug] `--ep-size` accepts zero or values larger than TP, then crashes rank derivation with `ZeroDivisionError`` | bug | ? | - |
| - | [#53828](https://github.com/sgl-project/sglang/issues/53828) `[Bug] Non-positive `--page-size` bypasses validation and crashes startup internally` | bug | ? | - |
| - | [#53849](https://github.com/sgl-project/sglang/issues/53849) `[Bug] Dynamic HiCache storage attach hangs healthy ranks in _create_sync_groups when any rank is locally non-i` | bug | ? | - |
| - | [#53882](https://github.com/sgl-project/sglang/pull/53882) `[Perf] moe: Fuse StandardDispatcher EP local expert remap into softmax Triton router` | perf,rocm | ? | - |
| - | [#53883](https://github.com/sgl-project/sglang/pull/53883) `[Fix] lora: Commit adapter state atomically after loading weights` | bug | ? | - |
| - | [#53887](https://github.com/sgl-project/sglang/issues/53887) `[Bug] GroupCoordinator.send_recv_tensor_dict mixes CPU (cpu_group) and CUDA (device_group) P2POps in a single ` | nvidia | ? | - |
| - | [#53888](https://github.com/sgl-project/sglang/pull/53888) `[Fix] distributed: Batch CPU and device tensors separately in send_recv_tensor_dict` | bug | ? | - |
| - | [#53889](https://github.com/sgl-project/sglang/pull/53889) `[Fix] attention: Guard negative page_rows and strided 1D inputs in append_window_to_topk` | bug,perf | ? | - |
| - | [#53894](https://github.com/sgl-project/sglang/pull/53894) `[Fix] diffusion: Enforce upper bounds on Cosmos3 action sampling parameters` | bug,perf | ? | - |
| - | [#53895](https://github.com/sgl-project/sglang/pull/53895) `[Fix] [CPU] shm: Guard Arm FP16 reductions by hardware support` | bug,perf | ? | - |
| - | [#53899](https://github.com/sgl-project/sglang/pull/53899) `[Feat] rerank: Serve ColBERTv2 late-interaction scores` |  | ? | - |
| - | [#53900](https://github.com/sgl-project/sglang/pull/53900) `[Fix] openai: Preserve developer messages in DeepSeek-V3.2 drop_thinking_messages` | bug | ? | - |
| - | [#53901](https://github.com/sgl-project/sglang/pull/53901) `[Fix] function-call: Use ensure_ascii=False for Anthropic tool_use arguments and streaming tool parameter keys` | bug | ? | - |
| - | [#53902](https://github.com/sgl-project/sglang/pull/53902) `[Fix] cuda-graph: Reject DLLM_EXTEND and DRAFT_EXTEND_V2 in PrefillCudaGraphRunner.can_replay_locally` | bug,nvidia | ? | - |
| - | [#53903](https://github.com/sgl-project/sglang/pull/53903) `[Feat] benchmark: Measure offline throughput for text embeddings` | perf | ? | - |
| - | [#53904](https://github.com/sgl-project/sglang/pull/53904) `[Feat] unified-radix-cache: Prefer unreferenced SWA pages during hybrid cache eviction` | perf | ? | - |
| - | [#53905](https://github.com/sgl-project/sglang/issues/53905) `[RL] --rl-on-policy-target fsdp downgrades logprobs to BF16 and crashes on TPU` | bug | ? | - |
| - | [#53906](https://github.com/sgl-project/sglang/pull/53906) `[Fix] xing4_0: Skip out-of-stage mHC weights during pipeline parallel loading` | bug,infra | ? | - |
| - | [#53907](https://github.com/sgl-project/sglang/pull/53907) `[Fix] scheduler: Remove the load snapshot when its server shuts down` | bug | ? | - |
| - | [#53910](https://github.com/sgl-project/sglang/pull/53910) `[Perf] distributed: Use one ReduceScatter in reduce_scatterv for equal sizes` | perf | ? | - |
| - | [#53911](https://github.com/sgl-project/sglang/pull/53911) `[Feat] asr: Serve word timestamps for Qwen3-ASR` |  | ? | - |
| - | [#53912](https://github.com/sgl-project/sglang/pull/53912) `[Fix] diffusion: Keep automatic encoder parallelism within a node` | bug,perf | ? | - |
| - | [#53913](https://github.com/sgl-project/sglang/pull/53913) `[Fix] unified_cache: Walk top-down in SWAComponent._find_reusable_session_leaf` | bug,perf | ? | - |
| - | [#53914](https://github.com/sgl-project/sglang/pull/53914) `[Feat] models: Serve DeBERTa-v2/v3 rerankers and sequence classifiers` |  | ? | - |
| - | [#53915](https://github.com/sgl-project/sglang/issues/53915) `[Bug] Add a shared lifecycle regression for Mamba/GDN state consistency` | bug | ? | - |
| - | [#53916](https://github.com/sgl-project/sglang/pull/53916) `[Perf] paged-experts: read the input embedding from pinned host memory` | infra,perf | ? | - |
| - | [#53918](https://github.com/sgl-project/sglang/issues/53918) `[Bug] Native multimodal /generate batch occasionally returns another image’s description under the correct req` |  | ? | - |
| - | [#53919](https://github.com/sgl-project/sglang/pull/53919) `[Perf] beam-search: Replay beam decode graphs for any mix of beam widths` | perf | ? | - |
| - | [#53921](https://github.com/sgl-project/sglang/pull/53921) `[Feat] engine: Add chat inputs to offline inference` |  | ? | - |
| P1 | [#53922](https://github.com/sgl-project/sglang/pull/53922) `[Feat] [AMD] speculative: Add plugin hooks and split-KV tree verify for EAGLE-4 on MI35x` | perf,rocm | main | - |
| - | [#53923](https://github.com/sgl-project/sglang/pull/53923) `[Test] [AMD] diffusion-disaggregation: Work around non-bit-exact image latent on ROCm in stage encoder test` | perf,rocm | ? | - |
| - | [#53925](https://github.com/sgl-project/sglang/pull/53925) `[Doc] docs: Correct one-batch batch-size flag` |  | ? | - |
| - | [#53926](https://github.com/sgl-project/sglang/pull/53926) `[Fix] spec: Sync startup memory probes across the override TP group under attn_tp=1` | bug | ? | - |
| - | [#53927](https://github.com/sgl-project/sglang/pull/53927) `[Doc] sampling: Explain the prompt logprob start offset` |  | ? | - |
| - | [#53928](https://github.com/sgl-project/sglang/pull/53928) `[Doc] benchmark: Add a two-turn agentic trace example` | perf | ? | - |
| - | [#53930](https://github.com/sgl-project/sglang/pull/53930) `[Doc] openai: Get logit bias token IDs from SGLang` |  | ? | - |
| - | [#53932](https://github.com/sgl-project/sglang/pull/53932) `[Fix] benchmark: Reject negative agentic trace turn caps` | bug,perf | ? | - |
| - | [#53933](https://github.com/sgl-project/sglang/pull/53933) `[Doc] native-api: Explain streamed text and token ID frames` |  | ? | - |
| - | [#53934](https://github.com/sgl-project/sglang/issues/53934) `[Bug] --enable-return-routed-experts on ERNIE-4.5-VL: startup crash (config has `moe_k`, not `num_experts_per_` | bug | ? | - |
| - | [#53936](https://github.com/sgl-project/sglang/pull/53936) `[Fix] diffusion: Align SANA-Video 2.0 request sizes to the 32-pixel latent grid` | bug,perf | ? | - |
| - | [#53937](https://github.com/sgl-project/sglang/pull/53937) `[Fix] diffusion/lora: Map native Z-Image attention.qkv/attention.out LoRA keys` | bug,perf | ? | - |
| - | [#53938](https://github.com/sgl-project/sglang/pull/53938) `[Fix] diffusion: Use pinned host tensor instead of os.memfd_create in CudaVideoEncoder` | bug,infra,perf | ? | - |
| - | [#53940](https://github.com/sgl-project/sglang/pull/53940) `[CI] ci: Write the result of a re-run opt-in tier into its /run-extra-ci reply` | infra | ? | - |
| P1 | [#53941](https://github.com/sgl-project/sglang/pull/53941) `[Fix] sampling: Compute non-deterministic decode logprobs via F.log_softmax` | bug | main | - |
| P0 | [#53942](https://github.com/sgl-project/sglang/pull/53942) `[Fix] [ROCm] kernels: Fix native FP8 quant fallbacks with token padding (#53652)` | bug,perf,quant,rocm | main | - |
| - | [#53945](https://github.com/sgl-project/sglang/pull/53945) `[Fix] sgl-kernel: Support strided tensor views in MoE sum and shuffle kernels` | bug,perf | ? | - |
| - | [#53948](https://github.com/sgl-project/sglang/pull/53948) `[Fix] ernie-vl: Scatter mixed-modal routed experts before capture` | bug | ? | - |
| - | [#53950](https://github.com/sgl-project/sglang/pull/53950) `[Feat] pd: Speak a versioned control-plane wire format on Mooncake` |  | ? | - |
| - | [#53952](https://github.com/sgl-project/sglang/pull/53952) `[sglang-miles] Keep an admission abort's error when its stub skips the sampler` |  | ? | - |
| - | [#53953](https://github.com/sgl-project/sglang/pull/53953) `[Fix] dllm: Prevent incremental aborts from replaying committed output` | bug | ? | - |
| - | [#53954](https://github.com/sgl-project/sglang/pull/53954) `[Fix] [NVIDIA] moe: Reject the CUTLASS FP8 MoE backend on SM120 at init` | bug,nvidia,quant | ? | - |
| - | [#53957](https://github.com/sgl-project/sglang/pull/53957) `[Chore] ci: Update test est_time values` | infra,nvidia,perf,quant,rocm | ? | - |
| - | [#53958](https://github.com/sgl-project/sglang/issues/53958) `[Bug] Cannot buid sglang-kernel for Metal` | perf | ? | - |
| P1 | [#53959](https://github.com/sgl-project/sglang/pull/53959) `[Perf] [AMD] GLM5.3: Balance MTP-verify indexer logits over real request lengths on gfx950` | perf,rocm | main | - |
| - | [#53961](https://github.com/sgl-project/sglang/pull/53961) `[Doc] [Apple] metal: Run setup_metal.py with python instead of uv run` |  | ? | - |
| - | [#53962](https://github.com/sgl-project/sglang/pull/53962) `[Perf] moe: Tune FP8 W8A8 per-channel MoE configs for E=256/N=512` | perf,quant | ? | - |
| - | [#53963](https://github.com/sgl-project/sglang/pull/53963) `[Perf] [NPU] engram: Limit INT8 verify lookups to owned columns` | perf,quant | ? | - |
| - | [#53965](https://github.com/sgl-project/sglang/pull/53965) `[Perf] [Ascend] dsv41: Rescore verify candidates with LightningIndexer V2` | perf | ? | - |
| - | [#53966](https://github.com/sgl-project/sglang/pull/53966) `[Perf] model_executor: Stage DFlash target-verify metadata and mamba track ids beside the draft` | perf | ? | - |
| - | [#53967](https://github.com/sgl-project/sglang/pull/53967) `[Perf] attention: trtllm MLA draft target-verify metadata inside the draft graph` | nvidia,perf | ? | - |
| - | [#53968](https://github.com/sgl-project/sglang/pull/53968) `[Feat] kernel_plugins: K3.1 sparse-verify binding (MLA + DSA query front, split DCP merge), topk_v2 entry trig` | perf | ? | - |
| - | [#53971](https://github.com/sgl-project/sglang/pull/53971) `[Feat] kernel_plugins: K3.1 DFlash binding entry points for corrector rounds` | perf | ? | - |
| P1 | [#53973](https://github.com/sgl-project/sglang/pull/53973) `[Perf] mooncake: Stage linker loads as whole-object reads plus one scatter kernel` | perf | main | - |
| - | [#53974](https://github.com/sgl-project/sglang/pull/53974) `[Perf] unified_cache: Skip the per-step linker offload all-reduce when nothing is in flight` | infra,perf | ? | - |
| - | [#53975](https://github.com/sgl-project/sglang/pull/53975) `[Feat] mooncake: Lend unused engine HBM to the Mooncake pool` | infra | ? | - |
| - | [#53977](https://github.com/sgl-project/sglang/pull/53977) `[Perf] [NPU] dsv41: Page candidate scoring for short A3 extends` | perf | ? | - |
| - | [#53978](https://github.com/sgl-project/sglang/pull/53978) `[Fix] disaggregation: report Encoder send failure on zmq_to_scheduler fan-out` | bug | ? | - |
| - | [#53979](https://github.com/sgl-project/sglang/pull/53979) `fix mooncake trace relate request trace` | bug | ? | - |
| - | [#53980](https://github.com/sgl-project/sglang/pull/53980) `[Perf] pd: Spill skewed prefill queues with a session reuse cost` | perf | ? | - |
| - | [#53981](https://github.com/sgl-project/sglang/pull/53981) `[Perf] pd: Route unbound decode work to captured batch sizes` | perf | ? | - |
| - | [#53982](https://github.com/sgl-project/sglang/pull/53982) `[Fix] disaggregation: fail encode dispatch when no embedding was staged` | bug | ? | - |
| - | [#53983](https://github.com/sgl-project/sglang/pull/53983) `[Fix] disaggregation: Refresh Mooncake rkeys after decode role switches and guard pending KV releases` | bug,infra | ? | - |
| - | [#53985](https://github.com/sgl-project/sglang/pull/53985) `[Feat] sgl-router: Add tenant-weighted admission queue` | infra | ? | - |
| P1 | [#53986](https://github.com/sgl-project/sglang/pull/53986) `[Perf] qwen4_exp: Fuse HyperConnection combine/norm, 16-aligned down+gate projection, and hc_mix_up_gate` | infra,perf | main | - |
| - | [#53987](https://github.com/sgl-project/sglang/pull/53987) `[Perf] hicache: Fuse Mamba load-back to checkpoint and request slots` | perf | ? | - |
| - | [#53989](https://github.com/sgl-project/sglang/pull/53989) `[Perf] vision: Prefer SDPA over the fused kernel on consumer Blackwell (SM120)` | nvidia,perf | ? | - |
| - | [#53991](https://github.com/sgl-project/sglang/pull/53991) `[Fix] bench: Forward headers to every gRPC request` | bug,perf | ? | - |
| P1 | [#53992](https://github.com/sgl-project/sglang/pull/53992) `[Fix] umbp: Touch and check the objects a load will read instead of relying on the lookup` | bug,perf | main | - |
| - | [#54000](https://github.com/sgl-project/sglang/pull/54000) `[Fix] sgl-router: Prevent stale events from surviving worker removal` | bug | ? | - |
| - | [#54002](https://github.com/sgl-project/sglang/pull/54002) `[Refactor] pd: Move NIXL onto the Transport control plane` |  | ? | - |
| - | [#54003](https://github.com/sgl-project/sglang/pull/54003) `[Fix] mamba: Skip untracked or empty checkpoints when caching a finished request` | bug,perf | ? | - |
| - | [#54005](https://github.com/sgl-project/sglang/pull/54005) `[Perf] [NPU] attention: Avoid redundant synchronization in eager metadata` | perf | ? | - |
| - | [#54006](https://github.com/sgl-project/sglang/pull/54006) `[Perf] [NPU] mem_cache: Avoid allocator synchronization and redundant decode ops` | perf | ? | - |
| - | [#54011](https://github.com/sgl-project/sglang/pull/54011) `[Fix] multimodal: Replace drifted preprocess-cache entries instead of failing the request` | bug,perf | ? | - |
| - | [#54012](https://github.com/sgl-project/sglang/pull/54012) `[Feat] mem_cache: Park idle agent sessions and evict the one due back last first` | perf | ? | - |
| P1 | [#54016](https://github.com/sgl-project/sglang/issues/54016) `[Bug] Triton GQA FP8 KV decode kernel silently casts unscaled Q and softmax weights P to float8_e4m3fn, corrup` | perf,quant,risk,rocm | ? | - |
| - | [#54017](https://github.com/sgl-project/sglang/issues/54017) `[Bug] Gemma-3 multimodal silently breaks bidirectional image attention under Triton chunked prefill (and silen` | risk,rocm | ? | - |
| - | [#54021](https://github.com/sgl-project/sglang/pull/54021) `[Perf] qsa: Allow the grouped verify-row scorer on SM120 and page size 64` | nvidia,perf | ? | - |
| - | [#54022](https://github.com/sgl-project/sglang/pull/54022) `[Fix] scheduler: Match stop strings in the answer, not the reasoning section` | bug | ? | - |
| - | [#54023](https://github.com/sgl-project/sglang/pull/54023) `[Perf] paged-experts: Overlap prefill expert transfers with compute` | perf | ? | - |
| - | [#54026](https://github.com/sgl-project/sglang/pull/54026) `[Fix] tokenizer: Truncate token_type_ids with input_ids on auto-truncation` | bug,risk | ? | - |
| - | [#54031](https://github.com/sgl-project/sglang/pull/54031) `[Feat] [NVIDIA] inkling2: Run Inkling-2-Mini experts through Marlin on A100` | nvidia,perf,quant,rocm | ? | - |
| - | [#54033](https://github.com/sgl-project/sglang/pull/54033) `[Feat] api.v1: Add listener-local request status and terminal replay` | infra | ? | - |
| - | [#54034](https://github.com/sgl-project/sglang/pull/54034) `[Feat] api.v1: Preserve cached image embedding metadata across P/D` | infra | ? | - |
| - | [#54035](https://github.com/sgl-project/sglang/pull/54035) `[Feat] api.v1: Confirm cancellation retirement across Decode ranks` | infra | ? | - |
| - | [#54037](https://github.com/sgl-project/sglang/issues/54037) `[RFC] api.v1: Resume an existing Decode generation after gRPC disconnect` |  | ? | - |
| - | [#54039](https://github.com/sgl-project/sglang/pull/54039) `[Perf] [NVIDIA] fused_moe: Add GB10 Triton 3.8.0 config for E=128,N=768 (Qwen3-30B-A3B bf16)` | nvidia,perf,rocm | ? | - |
| - | [#54040](https://github.com/sgl-project/sglang/pull/54040) `[Feat] [MUSA] qwen4: add portable Triton kernel backends` | perf,rocm | ? | - |
| - | [#54041](https://github.com/sgl-project/sglang/pull/54041) `[Feat] [AMD] inkling2: run Inkling-2-Small on gfx942 (MI300X / MI325X)` | perf,rocm | ? | - |
| - | [#54042](https://github.com/sgl-project/sglang/issues/54042) `[Bug] `Pi05SegmentSchedulerMixin._get_next_pi05_segment_batch` crashes with `TypeError` on DP replicas >= 1 (`` | bug | ? | - |
| - | [#54043](https://github.com/sgl-project/sglang/issues/54043) `[Bug] `CompressedTensorsConfig.get_quant_method` bypasses `self.ignore` for `linear_fp8_config` and MXFP4 MoE ` | quant | ? | - |
| - | [#54046](https://github.com/sgl-project/sglang/pull/54046) `[Feature] [NPU]Enable MXFP8 quantization support on NPU` | quant | ? | - |
| - | [#54047](https://github.com/sgl-project/sglang/issues/54047) `[Bug] gpt-oss fails to start with --pp-size > 1: AttributeError: PPMissingLayer has no attribute mlp (MXFP4 ex` | quant | ? | - |
| - | [#54048](https://github.com/sgl-project/sglang/issues/54048) `[Bug] --enable-torch-compile with DP attention + EP crashes in CUDA graph capture: 'torch.Stream' object has n` | bug,nvidia | ? | - |
| - | [#54049](https://github.com/sgl-project/sglang/pull/54049) `[Doc] [AMD] attention: Document deterministic inference backend defaults` | rocm | ? | - |
| - | [#54051](https://github.com/sgl-project/sglang/pull/54051) `[Feat] sglang-processor: Align shared chat rendering, selection, and reasoning parity with Python` | infra | ? | - |
| - | [#54052](https://github.com/sgl-project/sglang/issues/54052) `[Bug] Vendored flash_attn copies are behind upstream fixes: pre-#3169 32-bit LSE/oaccum offsets (infllm_v2) an` | nvidia | ? | - |
| - | [#54053](https://github.com/sgl-project/sglang/pull/54053) `[Fix] multimodal: Preserve GLM5Next video timestamps across EPD` | bug | ? | - |
| - | [#54055](https://github.com/sgl-project/sglang/pull/54055) `[CI] [NPU] release-model-data: collect the single-machine 4p L2 case` | infra | ? | - |
| - | [#54057](https://github.com/sgl-project/sglang/issues/54057) `[Bug] gelu_and_mul / gelu_tanh_and_mul / silu_and_mul in sgl_kernel crash the process with SIGFPE on zero-size` | bug | ? | - |
| - | [#54058](https://github.com/sgl-project/sglang/issues/54058) `[Bug] sgl_per_token_group_quant_fp8 crashes with SIGFPE when group_size == 0 — division runs before the divisi` | bug,quant | ? | - |
| - | [#54061](https://github.com/sgl-project/sglang/pull/54061) `[Feat] [NPU] gigachat35: Enable the unfused Ascend gated-norm attention path` | perf | ? | - |
| - | [#54062](https://github.com/sgl-project/sglang/pull/54062) `[Fix] diffusion/ltx2: Stream the LTX-2 DiT in auto mode and build the offloaded Gemma3 RoPE tables on the GPU` | bug,infra,perf | ? | - |
| - | [#54063](https://github.com/sgl-project/sglang/pull/54063) `[Feat] [Apple] diffusion/mps: :sparkles: Integrate MPS into unified-memory shared-pool management` | infra,perf | ? | - |
| - | [#54064](https://github.com/sgl-project/sglang/pull/54064) `[Feat] [NVIDIA] weight_cache: Support MiniMax M3.1 with DSpark` | nvidia,quant | ? | - |
| - | [#54066](https://github.com/sgl-project/sglang/pull/54066) `[Fix] multimodal_gen: Use tp_group.ranks[0] as leader rank in Pi05 segment scheduler` | bug,perf | ? | - |
| P0 | [#54067](https://github.com/sgl-project/sglang/pull/54067) `[Fix] quantization: Honor ignore list for linear_fp8_config and MXFP4 MoE in CompressedTensorsConfig` | bug,quant | main | - |
| - | [#54068](https://github.com/sgl-project/sglang/pull/54068) `[Feat] DeepSeek-V4.1: Add opt-in TP4/TP8 alignment for WoB` | perf | ? | - |
| - | [#54069](https://github.com/sgl-project/sglang/pull/54069) `[Perf] [B200] moe: Add Triton 3.8.0 TMA FP8 MoE configs for DeepSeek-V3/R1 & Qwen3-MoE` | nvidia,perf,quant,rocm | ? | - |
| - | [#54070](https://github.com/sgl-project/sglang/pull/54070) `[Fix] kimi-k3: Fix named tool_choice repeat loops, response escapes, and unbounded index regex` | bug,infra | ? | - |
| - | [#54071](https://github.com/sgl-project/sglang/issues/54071) `[Bug] --enable-symm-mem: RowParallelLinear's rank-0-only bias GEMM grows the symmetric pool on rank 0 alone an` | risk | ? | - |
| - | [#54072](https://github.com/sgl-project/sglang/pull/54072) `[Fix] function_call: Localize root $ref in model structural tags for DeepSeek V4.1` | bug,infra | ? | - |
| - | [#54073](https://github.com/sgl-project/sglang/pull/54073) `[Fix] PD: Correct state memory budgeting for state-free decode` | bug,infra | ? | - |
| - | [#54074](https://github.com/sgl-project/sglang/pull/54074) `[Fix] linear: Run the same GEMM on every rank inside symmetric memory` | bug,infra | ? | - |
| - | [#54075](https://github.com/sgl-project/sglang/issues/54075) `[Feature] [RFC] diffusion: IC-LoRA (reference-video conditioning) for LTX-2.x` | perf | ? | - |
| - | [#54076](https://github.com/sgl-project/sglang/pull/54076) `[Fix] multimodal: Reject GLM5.3 images without a prompt placeholder` | bug | ? | - |
| - | [#54077](https://github.com/sgl-project/sglang/pull/54077) `[Feat] paged-experts: Support static CUDA EP2 in eager mode` | nvidia | ? | - |
| - | [#54078](https://github.com/sgl-project/sglang/pull/54078) `[Fix] tool_call: Reject incomplete tool calls on natural stop and forbid Anthropic silent empty-dict fallback` | bug,infra,risk | ? | - |
| P1 | [#54079](https://github.com/sgl-project/sglang/pull/54079) `[Fix] gpt_oss: Skip non-owned PP stage layers in MXFP4 and Quark expert loaders` | bug,quant,rocm | main | - |
| - | [#54080](https://github.com/sgl-project/sglang/pull/54080) `[Feat] diffusion: Support IC-LoRA reference conditioning for LTX-2.x one-stage pipelines` | perf | ? | - |
| P1 | [#54081](https://github.com/sgl-project/sglang/pull/54081) `[Fix] [AMD] qsa: Compile the fused KV-prepare kernel on ROCm images with Triton 3.7` | bug,perf,rocm | main | - |
| - | [#54082](https://github.com/sgl-project/sglang/pull/54082) `[Fix] multimodal: Preserve narrow images in DeepSeek-V4.1 preprocessing` | bug,infra | ? | - |
| - | [#54083](https://github.com/sgl-project/sglang/pull/54083) `[Fix] multimodal: Reject unmatched DeepSeek-V4.1 images before loading` | bug,infra | ? | - |
| - | [#54084](https://github.com/sgl-project/sglang/pull/54084) `[Test] [NPU] tests: Migrate single-node MoE A2A cases to the ascend_ops backend` |  | ? | - |
| P0 | [#54085](https://github.com/sgl-project/sglang/issues/54085) `[Bug] HiSparse + DeepSeek-V4 produces wrong results and illegal memory access in sparse prefill` | bug,risk | ? | - |
| - | [#54086](https://github.com/sgl-project/sglang/pull/54086) `[Perf] scheduler: Yield to pending NGRAM corpus loads while idle` | perf | ? | - |
| - | [#54087](https://github.com/sgl-project/sglang/pull/54087) `[Perf] disaggregation: Batch decode-side KV offloads within each decode step` | perf | ? | - |
| - | [#54088](https://github.com/sgl-project/sglang/pull/54088) `[Fix] hisparse: Translate DeepSeek-V4 C4 sparse-prefill token ids to device slot ids` | bug | ? | - |
| - | [#54089](https://github.com/sgl-project/sglang/pull/54089) `[Perf] tokenizer_manager: Reuse the disconnect timer across streamed outputs` | perf | ? | - |
| - | [#54090](https://github.com/sgl-project/sglang/pull/54090) `[Fix] function_call: keep streamed tool-call parsing invariant to chunk boundaries` | bug | ? | - |
| - | [#54091](https://github.com/sgl-project/sglang/issues/54091) `[Bug] Streaming ASR benchmark counts HTTP errors as empty successful transcriptions` | perf | ? | - |
| - | [#54092](https://github.com/sgl-project/sglang/pull/54092) `[Perf] [NVIDIA] beam_search: Distribute candidate selection across TP ranks` | nvidia,perf | ? | - |
| - | [#54094](https://github.com/sgl-project/sglang/pull/54094) `[Perf] hicache: Share concurrent storage reads for the same cold prefix` | perf | ? | - |
| P0 | [#54095](https://github.com/sgl-project/sglang/pull/54095) `[Fix] dsv4: Bound the torch indexer fallback's cached arange tensors` | bug,infra | main | - |
| - | [#54096](https://github.com/sgl-project/sglang/pull/54096) `[Test] dsv41: Pin a quoted image placeholder rendering as text` | infra | ? | - |
| - | [#54097](https://github.com/sgl-project/sglang/pull/54097) `[Fix] sgl-router: Honor the live PD role from /model_info on rediscovery` | bug | ? | - |
| P0 | [#54100](https://github.com/sgl-project/sglang/pull/54100) `[Fix] attention: Preserve precision in Triton GQA FP8 KV decode` | bug,perf,quant,rocm | main | - |
| - | [#54101](https://github.com/sgl-project/sglang/pull/54101) `[Perf] triton: Size speculative CUDA graph kv_indices by max_bs instead of max_num_tokens` | nvidia,perf,rocm | ? | - |
| - | [#54102](https://github.com/sgl-project/sglang/pull/54102) `[Perf] flashattention: Gate unreachable speculative CUDA graph page tables and shrink topk_normal width` | nvidia,perf | ? | - |
| - | [#54103](https://github.com/sgl-project/sglang/pull/54103) `[Fix] asr-benchmark: Exclude failed streaming transcriptions from scoring` | bug,perf | ? | - |
| - | [#54104](https://github.com/sgl-project/sglang/pull/54104) `[Feat][NPU] dsv4.1: support pp on npu platform` |  | ? | - |
| - | [#54105](https://github.com/sgl-project/sglang/pull/54105) `[Perf] gemma4: Fuse local relative-position audio attention` | perf | ? | - |
| - | [#54106](https://github.com/sgl-project/sglang/pull/54106) `[Fix] kernel: check group_size > 0 before division in per_token_group_quant_8bit` | bug,perf,quant | ? | - |
| - | [#54107](https://github.com/sgl-project/sglang/pull/54107) `[Fix] distributed: Resolve torch.Stream handle in PyNCCL and register variable-sized collective custom ops` | bug | ? | - |
| - | [#54108](https://github.com/sgl-project/sglang/pull/54108) `[Perf] mem_cache: Reduce host page-ID reads during unified-memory recovery` | perf | ? | - |
| - | [#54109](https://github.com/sgl-project/sglang/pull/54109) `[Feat] activation-monitors: Add activation monitors and serve Iris Content Guard` | infra,perf | ? | - |
| - | [#54110](https://github.com/sgl-project/sglang/pull/54110) `[Perf] model-executor: Skip tensor copies when no padding is needed` | perf | ? | - |
| - | [#54111](https://github.com/sgl-project/sglang/pull/54111) `[Perf] scheduler: Skip unused non-speculative sequence-length publication` | perf | ? | - |
| - | [#54112](https://github.com/sgl-project/sglang/pull/54112) `[Perf] Z-Image: Decode the VAE without tiling` | perf | ? | - |
| - | [#54114](https://github.com/sgl-project/sglang/issues/54114) `[Bug] Kimi-K3: images in tool results are bound to the wrong tool call when results arrive out of call order` |  | ? | - |
| - | [#54115](https://github.com/sgl-project/sglang/pull/54115) `[Perf] quantization: Emit TMA-aligned FP32 UE8M0 scales on SM90 DeepGEMM path` | nvidia,perf,quant | ? | - |
| - | [#54117](https://github.com/sgl-project/sglang/issues/54117) `[HiCache] page_first vs page_first_direct, and a kernel backend for page_first_direct` | perf | ? | - |
| - | [#54120](https://github.com/sgl-project/sglang/pull/54120) `[Perf] [SM120] flashinfer: Run FP8 extend attention through cute-dsl-prims (opt-in)` | nvidia,perf,quant | ? | - |
| - | [#54121](https://github.com/sgl-project/sglang/pull/54121) `[Fix] sgl-router: Match a prompt's token ids against orphan KV chains` | bug | ? | - |
| - | [#54122](https://github.com/sgl-project/sglang/pull/54122) `[Perf] [AMD] Z-Image: Apply Q/K RMSNorm, RoPE and head padding inside the Ulysses pack` | infra,perf,rocm | ? | - |
| - | [#54123](https://github.com/sgl-project/sglang/pull/54123) `[Fix] benchmark: Handle ASR datasets with no eligible clips` | bug,perf | ? | - |
| - | [#54124](https://github.com/sgl-project/sglang/pull/54124) `[Perf] [AMD] Wan: Apply Q/K RMSNorm and RoPE inside the Ulysses pack on ROCm` | perf,rocm | ? | - |
| - | [#54125](https://github.com/sgl-project/sglang/pull/54125) `[Fix] benchmark: Keep HellaSwag demonstrations out of scoring` | bug,perf | ? | - |
| P0 | [#54126](https://github.com/sgl-project/sglang/pull/54126) `[Fix] [AMD] minimax: Allow attention TP to be a multiple of the KV-head count for the M3.1 Quark export` | bug,rocm | main | - |
| P1 | [#54128](https://github.com/sgl-project/sglang/pull/54128) `[Perf] [AMD] MiniMax-M3: Run the vision tower's unquantized linear with F.linear` | perf,quant,rocm | main | - |
| - | [#54129](https://github.com/sgl-project/sglang/pull/54129) `[Fix] benchmark: Count actual LoRA completion tokens` | bug,perf | ? | - |
| - | [#54130](https://github.com/sgl-project/sglang/pull/54130) `[Fix] benchmark: Normalize BoolQ boolean labels` | bug,perf | ? | - |
| - | [#54132](https://github.com/sgl-project/sglang/pull/54132) `[Fix] benchmark: Count successful requests in HiCache throughput` | bug,perf | ? | - |
| P1 | [#54133](https://github.com/sgl-project/sglang/pull/54133) `[Fix] siglip: Use the checkpoint's hidden_act instead of QuickGELU (port of #52153)` | bug | amd_march | - |
| - | [#54135](https://github.com/sgl-project/sglang/pull/54135) `[Doc] [Ascend] cookbook: Add Atlas A3 deployment for Qwen3.5` |  | ? | - |
| - | [#54136](https://github.com/sgl-project/sglang/pull/54136) `[Fix] bench: Require measured first-token latency for token SLOs` | bug,perf | ? | - |
| - | [#54137](https://github.com/sgl-project/sglang/pull/54137) `[Fix] bench: Skip the trailing arrival gap in Python serving benchmarks` | bug,perf | ? | - |
| - | [#54138](https://github.com/sgl-project/sglang/pull/54138) `[Fix] bench: Explain empty workloads after dataset filtering` | bug,perf | ? | - |
| - | [#54140](https://github.com/sgl-project/sglang/pull/54140) `[Fix] bench: Report peak concurrency within the steady-state window` | bug,perf | ? | - |
| - | [#54141](https://github.com/sgl-project/sglang/pull/54141) `[NPU] hicache: Support the page_unified layout for unified L3 keys` |  | ? | - |
| - | [#54142](https://github.com/sgl-project/sglang/pull/54142) `[Fix] hicache: Prime GSP prefix cache across all DP ranks during warmup` | bug,perf | ? | - |
| - | [#54143](https://github.com/sgl-project/sglang/pull/54143) `[Perf] bench: Read only the selected Mooncake trace prefix` | perf | ? | - |
| - | [#54144](https://github.com/sgl-project/sglang/pull/54144) `[Fix] bench: Preserve max_completion_tokens in OpenAI JSONL replay` | bug,perf | ? | - |
| - | [#54145](https://github.com/sgl-project/sglang/pull/54145) `[Fix] bench: Count prompt tokens from the generated payload` | bug,perf | ? | - |
| - | [#54148](https://github.com/sgl-project/sglang/pull/54148) `[Feat] DeepSeek-V4.1: Add opt-in TP4/TP8 alignment for MoE` | perf | ? | - |
| - | [#54149](https://github.com/sgl-project/sglang/pull/54149) `[Fix] bench: Account for aborted offline throughput requests` | bug,perf | ? | - |
| - | [#54150](https://github.com/sgl-project/sglang/pull/54150) `[Fix] bench: Use streamed completion usage for vLLM batch throughput` | bug,perf | ? | - |
| P1 | [#54152](https://github.com/sgl-project/sglang/pull/54152) `[Feat] [NVIDIA] dsa: Add Triton FP8-TC Sparse MLA kernel for SM120 (RTX 5090 / RTX PRO 6000)` | infra,nvidia,perf,quant,rocm | main | - |
| P1 | [#54153](https://github.com/sgl-project/sglang/pull/54153) `[Feat] swa: Enable native Hybrid SWA KV pool for MLA / DSA (SWAKVPool)` | infra | main | - |
| - | [#54154](https://github.com/sgl-project/sglang/pull/54154) `[Perf] bench: Sample SPEED-Bench rows before tokenizing` | perf | ? | - |
| - | [#54155](https://github.com/sgl-project/sglang/pull/54155) `[Perf] [Ascend] qwen4_exp: NPU QSA 1D index_select, fused hc_combine_and_normalize, PLE norm, and W4A8/QSA fix` | perf,quant | ? | - |
| - | [#54156](https://github.com/sgl-project/sglang/pull/54156) `[Fix] epd: Propagate encoder decisions to cached batch requests` | bug | ? | - |
| - | [#54157](https://github.com/sgl-project/sglang/pull/54157) `[Fix] bench: Count valid OpenAI JSONL requests toward the limit` | bug,perf | ? | - |
| - | [#54159](https://github.com/sgl-project/sglang/pull/54159) `[Perf] distributed: Pinned-host all-reduce and all-gather for two GPUs without peer access` | infra,perf | ? | - |
| - | [#54160](https://github.com/sgl-project/sglang/pull/54160) `[Fix] bench: Separate shared-prefix caches by tokenizer` | bug,perf | ? | - |
| - | [#54161](https://github.com/sgl-project/sglang/issues/54161) `[Bug] Device memory outside the KV/mamba pool grows monotonically on a hybrid Mamba/GDN embedding server (v0.5` |  | ? | - |
| - | [#54162](https://github.com/sgl-project/sglang/pull/54162) `[Perf] [SM80] deepseek_v4: Run the hyper-connection stats on their side stream on SM80` | perf | ? | - |
| P1 | [#54163](https://github.com/sgl-project/sglang/pull/54163) `[CI] [AMD] minimax-m3.1: Add a MI30x MXFP4 + DSpark nightly accuracy gate` | infra,quant,risk,rocm | main | - |
| - | [#54164](https://github.com/sgl-project/sglang/pull/54164) `[Perf] bench: Reuse encoded fixed blank images` | perf | ? | - |
| - | [#54166](https://github.com/sgl-project/sglang/pull/54166) `[Fix] bench: Publish shared-prefix cache files atomically` | bug,perf | ? | - |
| - | [#54168](https://github.com/sgl-project/sglang/pull/54168) `[Perf] responses: Avoid quadratic string copies when streaming non-Harmony items` | perf | ? | - |
| - | [#54169](https://github.com/sgl-project/sglang/pull/54169) `[Fix] bench: Preserve all images in MMMU benchmark requests` | bug,perf | ? | - |
| - | [#54171](https://github.com/sgl-project/sglang/pull/54171) `[Fix] detokenizer: Do not re-send streamed text after a character split across steps` | bug | ? | - |
| - | [#54173](https://github.com/sgl-project/sglang/pull/54173) `[Fix] bench: Measure OCR latency through receipt of the response body` | bug,perf | ? | - |
| - | [#54174](https://github.com/sgl-project/sglang/pull/54174) `[Fix] bench: Stop offline profiling on generation failures` | bug,perf | ? | - |
| - | [#54175](https://github.com/sgl-project/sglang/pull/54175) `[Fix] function_call: parse Hermes tool calls with a JSON scan` | bug | ? | - |
| - | [#54176](https://github.com/sgl-project/sglang/pull/54176) `[Fix] logging: Keep model tool-call output out of parser logs` | bug | ? | - |
| - | [#54177](https://github.com/sgl-project/sglang/pull/54177) `[Fix] logging: Add --redact-exception-messages to strip logged tracebacks` | bug | ? | - |
| P1 | [#54178](https://github.com/sgl-project/sglang/pull/54178) `[Feat] [AMD] dsa: Add MXFP4 latent KV encoder and Triton sparse MLA readers` | infra,perf,quant,rocm | main | - |
| - | [#54179](https://github.com/sgl-project/sglang/pull/54179) `[Fix] scheduler: Retry prefill admission after HiCache device backups complete` | bug,perf | ? | - |
| - | [#54180](https://github.com/sgl-project/sglang/pull/54180) `[Feat] hicache: Add Engine KV cache control plane with PIN, PREFETCH, and DEMOTE` | infra,perf | ? | - |
| - | [#54181](https://github.com/sgl-project/sglang/pull/54181) `[Feat] router: Add session-aware KV cache orchestrator (sgl-kv-orchestrator) and async dispatch` | infra,perf | ? | - |
| - | [#54182](https://github.com/sgl-project/sglang/pull/54182) `[Fix] bench: Score OCR text that starts with ERROR:` | bug,perf | ? | - |
| - | [#54183](https://github.com/sgl-project/sglang/pull/54183) `[Fix] Collect Kimi-K3 tool-result images in tool_calls order` | bug | ? | - |
| - | [#54184](https://github.com/sgl-project/sglang/pull/54184) `[Fix] bench: Reject incomplete prefill embedding responses` | bug,perf | ? | - |
| - | [#54185](https://github.com/sgl-project/sglang/pull/54185) `[Fix] bench: Reject incomplete pointwise score responses` | bug,perf | ? | - |
| - | [#54187](https://github.com/sgl-project/sglang/pull/54187) `[Fix] bench: Include drain completions in prefill CSV reports` | bug,perf | ? | - |
| - | [#54188](https://github.com/sgl-project/sglang/pull/54188) `[Feat] kimi-k3: vision encoding device and batch bounds` |  | ? | - |
| - | [#54190](https://github.com/sgl-project/sglang/pull/54190) `[Fix] bench: Count only complete setwise score responses in throughput` | bug,perf | ? | - |
| - | [#54191](https://github.com/sgl-project/sglang/pull/54191) `[Fix] bench: Honor the LLaVA benchmark temperature option` | bug,perf | ? | - |
| - | [#54192](https://github.com/sgl-project/sglang/pull/54192) `[Fix] bench: Report warm-cache failures before computing percentiles` | bug,perf | ? | - |
| - | [#54194](https://github.com/sgl-project/sglang/pull/54194) `[Feat] sglang-processor: Render MiniMax-M3 image chats with one placeholder per image` |  | ? | - |
| - | [#54195](https://github.com/sgl-project/sglang/pull/54195) `[Fix] bench: Measure cached-prefix TTFT from the first generated token` | bug,perf | ? | - |
| - | [#54196](https://github.com/sgl-project/sglang/pull/54196) `[Feat] xpu: Consolidate simple XPU enablements` | infra,nvidia,perf | ? | - |
| - | [#54197](https://github.com/sgl-project/sglang/pull/54197) `[Fix] scheduler: Anchor prefill coalescing timeout to queue arrival` | bug | ? | - |
| - | [#54198](https://github.com/sgl-project/sglang/pull/54198) `[Fix] multimodal: Keep CPU video fallback out of CUDA pinned memory` | bug,infra,nvidia | ? | - |
| - | [#54199](https://github.com/sgl-project/sglang/pull/54199) `[Fix] [Apple] mlx: Compute greedy output logprobs without --mlx-enable-sampling` | bug | ? | - |
| P0 | [#54200](https://github.com/sgl-project/sglang/pull/54200) `[Fix] [AMD] minimax: Stop the qk-norm/RoPE cache kernel from compiling per batch shape` | bug,perf,rocm | main | - |
| - | [#54201](https://github.com/sgl-project/sglang/pull/54201) `[Fix] nemotron_h: Replay prefill CUDA graphs only at exact capture sizes` | bug,nvidia | ? | - |
| - | [#54202](https://github.com/sgl-project/sglang/pull/54202) `[Fix] gemma3: Keep image spans atomic in chunked prefill` | bug | ? | - |
| - | [#54203](https://github.com/sgl-project/sglang/pull/54203) `[Perf] gpt-oss: Default to FA4 attention on SM120 for BF16 KV caches` | nvidia,perf | ? | - |
| - | [#54204](https://github.com/sgl-project/sglang/pull/54204) `[Fix] multimodal_gen: Keep deeply nested result frames from stopping the diffusion orchestrator routing loop` | bug,perf | ? | - |
| - | [#54205](https://github.com/sgl-project/sglang/pull/54205) `[Perf] multimodal: report the embedding cache placement and add a host-RAM tier` | perf | ? | - |
| - | [#54207](https://github.com/sgl-project/sglang/pull/54207) `[Feat] dsv41: Support CP page dedup and encoder SWA replay` |  | ? | - |
| - | [#54208](https://github.com/sgl-project/sglang/pull/54208) `[Fix] scheduler: Bound prefill admission by token budgets and allocatable KV capacity` | bug | ? | - |
| - | [#54209](https://github.com/sgl-project/sglang/pull/54209) `[Fix] gemma4: Use tanh GELU for MoE experts to match the HF reference` | bug | ? | - |
| P0 | [#54210](https://github.com/sgl-project/sglang/pull/54210) `[Fix] [AMD] moe: Preserve Triton FP8 weight layout with aiter enabled` | bug,quant,rocm | main | - |
| - | [#54211](https://github.com/sgl-project/sglang/pull/54211) `[Perf] [AMD] moe: Add tuned Triton fused MoE config for gemma-4-26B-A4B on MI300X` | perf,rocm | ? | - |
| P1 | [#54212](https://github.com/sgl-project/sglang/pull/54212) `[Perf] [AMD] attention: gfx942 extend-attention tile for head_dim 512` | perf,rocm | main | - |
| P0 | [#54213](https://github.com/sgl-project/sglang/pull/54213) `[Fix] [AMD] aiter: Attend the full sliding window in unified_attention` | bug,rocm | main | - |
| P0 | [#54214](https://github.com/sgl-project/sglang/pull/54214) `[Fix] [AMD] spec: sample in topk=1 speculative verify on ROCm` | bug,perf,rocm | main | - |
| P1 | [#54215](https://github.com/sgl-project/sglang/pull/54215) `[Perf] [AMD] attention: Opt-in split-KV target verify on gfx942` | perf,rocm | main | - |
| P1 | [#54216](https://github.com/sgl-project/sglang/pull/54216) `[Perf] [AMD] muse-spark: gfx942 MoE tile table and tuning harness for the MXFP4 Triton experts` | perf,quant,rocm | main | - |
| P0 | [#54217](https://github.com/sgl-project/sglang/pull/54217) `[Fix] [AMD] muse-spark: Fix native FP8 and BF16 dense LDS on gfx94` | bug,perf,quant,rocm | main | - |
| - | [#54218](https://github.com/sgl-project/sglang/pull/54218) `[Feat] [AMD] muse-spark: Load the Quark PTPC-FP8 checkpoint on ROCm` | perf,quant,rocm | ? | - |
| - | [#54219](https://github.com/sgl-project/sglang/pull/54219) `[Fix] bench: Reject explicit errors in Rust HTTP response streams` | bug,perf | ? | - |
| P1 | [#54220](https://github.com/sgl-project/sglang/pull/54220) `[Feat] [AMD] moe: Optionally zero-pad unquantized MoE intermediate size for aiter` | quant,rocm | main | - |
| - | [#54221](https://github.com/sgl-project/sglang/pull/54221) `[Feat] [AMD] moe: Enable opt-in native FNUZ joint router/pooler on gfx942` | perf,rocm | ? | - |
| - | [#54222](https://github.com/sgl-project/sglang/pull/54222) `[Feat] layers: training-free looped transformer` |  | ? | - |
| - | [#54226](https://github.com/sgl-project/sglang/pull/54226) `[Fix] server_args: Validate positive --page-size in resolution pipeline` | bug | ? | - |
| - | [#54227](https://github.com/sgl-project/sglang/pull/54227) `[Fix] [NVIDIA] cuda-graph: Restore executable dedup for clustered kernels on Hopper` | bug,nvidia,perf | ? | - |
| - | [#54229](https://github.com/sgl-project/sglang/pull/54229) `[Feat] dflash: Serve drafts narrower than the target` |  | ? | - |
| - | [#54230](https://github.com/sgl-project/sglang/issues/54230) `[Bug] HiCache NIXL L3: pipeline stages write the same storage keys and load each other's KV` |  | ? | - |
| - | [#54231](https://github.com/sgl-project/sglang/pull/54231) `[Fix] hicache/nixl: Key storage pages by pipeline stage` | bug | ? | - |
| - | [#54232](https://github.com/sgl-project/sglang/issues/54232) `[Feature / Regression] sgl-router does not support TLS encrypted communication to sglang AI inference but was ` | bug | ? | - |
| - | [#54236](https://github.com/sgl-project/sglang/pull/54236) `[CI] tokenizer: Send the skip-tokenizer-init VLM test image inline` | infra | ? | - |
| - | [#54239](https://github.com/sgl-project/sglang/pull/54239) `[Fix] vision: Prevent int32 offset overflow in fused complex RoPE` | bug,perf,risk | ? | - |
| - | [#54240](https://github.com/sgl-project/sglang/pull/54240) `[Fix] router: Restore HTTP TLS and mTLS support` | bug,infra | ? | - |
| - | [#54244](https://github.com/sgl-project/sglang/issues/54244) `[Bug] [sgl_kernel] merge_state_v2: overwrites out-of-slice memory on strided output and fails on empty batch` |  | ? | - |
| - | [#54245](https://github.com/sgl-project/sglang/issues/54245) `[Bug] [sgl_kernel] fused_qk_norm_rope: sticky launch error on empty batch and misaligned address on offset vie` | perf | ? | - |
| - | [#54246](https://github.com/sgl-project/sglang/issues/54246) `[Bug] [sgl_kernel] fused_add_rmsnorm / rmsnorm: fails on empty batch and misaligned address on offset view` | perf | ? | - |
| - | [#54251](https://github.com/sgl-project/sglang/pull/54251) `[Perf] speculative: Domino corrector rollout in one launch` | perf | ? | - |
| - | [#54252](https://github.com/sgl-project/sglang/pull/54252) `[Perf] speculative: Domino corrector host work beside the draft graph` | perf | ? | - |
| - | [#54253](https://github.com/sgl-project/sglang/pull/54253) `[Perf] speculative: DFlash draft graph tail hook for the runtime; graph buffer fill skips a same-view source` | perf | ? | - |
| - | [#54254](https://github.com/sgl-project/sglang/pull/54254) `[Refactor] diffusion/postprocess: Keep PNG output encoding in one module` | infra,perf | ? | - |
| - | [#54255](https://github.com/sgl-project/sglang/pull/54255) `[Feat] cuda-graph: Capture with stored FlashInfer tactics under graph persistence` | nvidia | ? | - |
| - | [#54256](https://github.com/sgl-project/sglang/pull/54256) `[Feat] cuda-graph: Persist breakable prefill graphs` | nvidia | ? | - |
| - | [#54257](https://github.com/sgl-project/sglang/pull/54257) `[Feat] cuda-graph: Allow unified memory with graph persistence` | nvidia | ? | - |
| - | [#54258](https://github.com/sgl-project/sglang/pull/54258) `[Perf] cuda-graph: Share the prefill output buffer under graph persistence` | nvidia,perf | ? | - |
| - | [#54259](https://github.com/sgl-project/sglang/issues/54259) `Nvidia Collaboration Roadmap (2026 Q4 / 2027 Q1)` | nvidia | ? | - |
| - | [#54260](https://github.com/sgl-project/sglang/issues/54260) `[Bug] sglang generate --config rejects a model_path supplied only in the config` |  | ? | - |
| - | [#54261](https://github.com/sgl-project/sglang/pull/54261) `[Fix] diffusion/cli: Read model path from generate config` | bug,perf | ? | - |
| - | [#54269](https://github.com/sgl-project/sglang/pull/54269) `[Fix] disaggregation: Drop a room's decode metadata on ABORT and ignore metadata for a Failed room in Mooncake` | bug | ? | - |
| - | [#54272](https://github.com/sgl-project/sglang/issues/54272) `[Feature] Gumbel watermarking stops after 4096 distinct contexts` |  | ? | - |
| - | [#54273](https://github.com/sgl-project/sglang/pull/54273) `[Fix] hf3fs: Fix batch_get->batch_set typo in _batch_set error message` | bug | ? | - |
| - | [#54275](https://github.com/sgl-project/sglang/pull/54275) `[Fix] speculative: Preserve DFLY chain processor state` | bug | ? | - |
| - | [#54276](https://github.com/sgl-project/sglang/pull/54276) `[Fix] gemma4: Avoid counting waveform padding as audio tokens` | bug | ? | - |
| - | [#54277](https://github.com/sgl-project/sglang/pull/54277) `[CI] security: Require code-owner approval for CI file changes from untrusted authors` | bug,infra | ? | - |
| - | [#54279](https://github.com/sgl-project/sglang/pull/54279) `[Perf] [SM80] deepseek_v4: Run the fused decode mHC post + combine + norm on SM80` | perf | ? | - |
| - | [#54283](https://github.com/sgl-project/sglang/pull/54283) `[Perf] [NVIDIA] dsv4: Fuse Hopper paged prefill K and candidate map preparation` | nvidia,perf | ? | - |
| - | [#54284](https://github.com/sgl-project/sglang/pull/54284) `[Perf] [Intel] cpu-kernels: Speed up small-M FP8 GEMM conversion and add small_oc_linear_cpu for decode` | perf,quant | ? | - |
| - | [#54287](https://github.com/sgl-project/sglang/issues/54287) `[Bug] Empty decode CUDA graph batch-size list raises an uninformative max() error during argument resolution` | nvidia | ? | - |
| - | [#54289](https://github.com/sgl-project/sglang/pull/54289) `[Fix] mem_cache: Copy a retraction backup's in-flight page after the forward, without a host wait` | bug,infra,perf | ? | - |
| - | [#54290](https://github.com/sgl-project/sglang/issues/54290) `[Bug] Baichuan2-13B-Base silently drops ALiBi on CUDA under default attention selection` | nvidia,risk | ? | - |
| - | [#54291](https://github.com/sgl-project/sglang/issues/54291) `[Bug] flex_attention backend silently ignores sliding_window_size, collapsing outputs past the window (Gemma-3` | risk | ? | - |
| - | [#54292](https://github.com/sgl-project/sglang/pull/54292) `[Fix] hicache: Order frees that act at once behind write-back copies` | bug,infra,perf | ? | - |
| - | [#54293](https://github.com/sgl-project/sglang/pull/54293) `[Fix] diffusion: Fall back to native norm without CPU sgl-kernel ops` | bug,infra,perf | ? | - |
| - | [#54296](https://github.com/sgl-project/sglang/pull/54296) `[Feat] hf3fs: Support MLA DCP storage` |  | ? | - |
| - | [#54298](https://github.com/sgl-project/sglang/pull/54298) `[Fix] EPD: only pp_rank 0 allocates the Mooncake embedding landing pool` | bug | ? | - |
| - | [#54299](https://github.com/sgl-project/sglang/pull/54299) `[Perf] [NVIDIA] muse-spark: opt-in SM90 kernels and an NVLink-multicast prefill exchange for TP 8 / EP 8, with` | bug,nvidia,perf,quant | ? | - |
| - | [#54300](https://github.com/sgl-project/sglang/pull/54300) `[Perf] [AMD] diffusion: Run MiniMax-H3 qkv_proj and fc1 on the AITER pre-shuffled asm GEMM on gfx950` | infra,perf,rocm | ? | - |
| - | [#54303](https://github.com/sgl-project/sglang/pull/54303) `[Perf] scheduler: Add opt-in idle ingress coalescing for high-cost prefill` | perf | ? | - |
| - | [#54304](https://github.com/sgl-project/sglang/pull/54304) `[Feat] api.v1: Encode images on a caller-selected EPD encoder` |  | ? | - |
| - | [#54305](https://github.com/sgl-project/sglang/pull/54305) `[Test] [Ascend] models: Add Cosmos3-Nano Reasoner NPU test case` |  | ? | - |
| - | [#54306](https://github.com/sgl-project/sglang/pull/54306) `[Fix] attention: Apply sliding_window_size in flex_attention backend` | bug | ? | - |
| - | [#54307](https://github.com/sgl-project/sglang/pull/54307) `[Perf] [NVIDIA] inkling2: Full-K Marlin tile for SM90 speculative-verify expert GEMMs` | nvidia,perf,quant | ? | - |
| - | [#54308](https://github.com/sgl-project/sglang/pull/54308) `[Feat] [Intel] moe: Run KTransformers CPU experts beside XPU GPU experts` | nvidia | ? | - |
| - | [#54309](https://github.com/sgl-project/sglang/pull/54309) `[Fix] moe: Apply routed_scaling_factor once under KT` | bug,nvidia | ? | - |
| - | [#54310](https://github.com/sgl-project/sglang/pull/54310) `[Feat] scheduler: Support priority scheduling with the dfs-weight policy` |  | ? | - |
| - | [#54311](https://github.com/sgl-project/sglang/pull/54311) `[Feat] scheduler: Support priority scheduling with the random policy` |  | ? | - |
| - | [#54312](https://github.com/sgl-project/sglang/pull/54312) `[Feat] scheduler: Support priority scheduling with the routing-key policy` |  | ? | - |
| - | [#54313](https://github.com/sgl-project/sglang/pull/54313) `[Feat] scheduler: Support priority scheduling with the shortest-prefill-first policy` |  | ? | - |
| - | [#54314](https://github.com/sgl-project/sglang/pull/54314) `[Feat] scheduler: Support priority scheduling with the uniboost policy` |  | ? | - |
| - | [#54317](https://github.com/sgl-project/sglang/pull/54317) `[Feat] mem_cache: add boot-prime driver for batched L3-to-L2 KV prime at engine startup` |  | ? | - |
| - | [#54319](https://github.com/sgl-project/sglang/pull/54319) `[Fix] server-args: Reject an empty decode CUDA graph batch-size list` | bug,nvidia | ? | - |
| - | [#54320](https://github.com/sgl-project/sglang/pull/54320) `[Feat] wan2.2-s2v: Load AutoRound MXFP8 checkpoints` | perf,quant | ? | - |
| - | [#54321](https://github.com/sgl-project/sglang/pull/54321) `[Fix] wan2.2-s2v: Name the self-attention layer by its block prefix (stacked on #54320)` | bug,perf | ? | - |
| - | [#54322](https://github.com/sgl-project/sglang/pull/54322) `[Perf] [SM80] deepseek_v4: Fuse the indexer head scores into one kernel on SM80` | perf | ? | - |
| - | [#54323](https://github.com/sgl-project/sglang/pull/54323) `[Fix] kernels/flash_attn: Port 64-bit offsets (infllm_v2) and local window clamping (cute)` | bug,nvidia,perf | ? | - |
| - | [#54325](https://github.com/sgl-project/sglang/pull/54325) `[Feat] hicache: Skip short-prefix L3 writes for hybrid caches` | perf | ? | - |
| - | [#54326](https://github.com/sgl-project/sglang/pull/54326) `[Feat] hicache: Add configurable MTP draft cache placement` | perf | ? | - |
| - | [#54327](https://github.com/sgl-project/sglang/pull/54327) `[Fix] tokenizer_manager: Skip CUDA coredumps on non-CUDA platforms` | bug,infra,nvidia | ? | - |
| - | [#54328](https://github.com/sgl-project/sglang/pull/54328) `[Fix] model_executor: Check pinned-memory support for MLP sync` | bug,infra | ? | - |
| - | [#54329](https://github.com/sgl-project/sglang/pull/54329) `[Fix] http_server: Load plugins in tokenizer workers` | bug,infra | ? | - |
| - | [#54330](https://github.com/sgl-project/sglang/pull/54330) `[Perf] [NVIDIA] flashinfer-comm: Size Blackwell MNNVL AllReduce workspace for prefill and harden AF_UNIX init` | nvidia,perf | ? | - |
| - | [#54332](https://github.com/sgl-project/sglang/pull/54332) `[Fix] comm: Relax numerical tolerance in test_fused_all_reduce_push` | bug,perf | ? | - |
| - | [#54333](https://github.com/sgl-project/sglang/pull/54333) `[Feat] [NPU] nemotron_h: Enable NVIDIA-Nemotron-Nano-9B-v2 Mamba2 backend on Ascend NPU` | nvidia,perf | ? | - |
| - | [#54334](https://github.com/sgl-project/sglang/pull/54334) `[Doc] object_storage: Document S3-compatible storage endpoints` |  | ? | - |
| - | [#54335](https://github.com/sgl-project/sglang/pull/54335) `[Fix] deepseek_v4: Keep the decoder tail eager under deterministic inference` | bug | ? | - |
| - | [#54336](https://github.com/sgl-project/sglang/pull/54336) `[Fix] lfm2_moe: Write back ShortConv state in the first prefill tile` | bug,perf | ? | - |
| - | [#54337](https://github.com/sgl-project/sglang/pull/54337) `[Fix] dllm: Keep denoising forwards out of the prefill CUDA graph` | bug,nvidia | ? | - |
| - | [#54339](https://github.com/sgl-project/sglang/pull/54339) `[Feat] [NVIDIA] dllm: Support FA3 attention with CUDA graphs` | nvidia | ? | - |
| - | [#54340](https://github.com/sgl-project/sglang/pull/54340) `[Feat] [Intel] moe: Support eager Paged Experts for XPU FP8` | infra,nvidia,quant | ? | - |
| - | [#54341](https://github.com/sgl-project/sglang/pull/54341) `[Test] [NPU] granite-4.2: Add Ascend NPU CI test and weight paths` | infra | ? | - |
| - | [#54342](https://github.com/sgl-project/sglang/pull/54342) `[Feat] mem_cache: Place HiCache host pools on the GPU's NUMA node` |  | ? | - |
| P0 | [#54343](https://github.com/sgl-project/sglang/pull/54343) `[Fix] [NVIDIA] quantization: Preserve UE8M0 activation scales in Triton block-FP8 dispatch` | bug,nvidia,quant,rocm | main | - |
| - | [#54344](https://github.com/sgl-project/sglang/pull/54344) `[CI] CI: Add CI permission for SYChen123` | infra | ? | - |
| - | [#54346](https://github.com/sgl-project/sglang/pull/54346) `[Perf] beam-search: Faster beam search without a trie` | perf | ? | - |
| - | [#54347](https://github.com/sgl-project/sglang/issues/54347) `[DSV4] DeepSeekV4TokenToKVPool has no move_kv_cache: generic speculative accept-move (model-free NGRAM) dies a` |  | ? | - |
| - | [#54348](https://github.com/sgl-project/sglang/issues/54348) `deepseek_v4_hook: the two speculative allow-lists disagree (EAGLE vs DSPARK-only) and hide the real blocker` |  | ? | - |
| - | [#54350](https://github.com/sgl-project/sglang/issues/54350) `[Bug] FlashInfer MLA prefill crashes on zero-width q_rope with GLM-5.3-Flash on SM89` | bug,nvidia | ? | - |
| - | [#54351](https://github.com/sgl-project/sglang/pull/54351) `[Fix] HiCache: Add NIXL Infinia object-storage plugin support` | bug | ? | - |
| - | [#54352](https://github.com/sgl-project/sglang/pull/54352) `[Feat] mooncake: Lend HBM from a worker with no store client` |  | ? | - |
| - | [#54353](https://github.com/sgl-project/sglang/pull/54353) `[Fix] custom-all-reduce: support UUIDs in CUDA_VISIBLE_DEVICES` | bug | ? | - |
| - | [#54354](https://github.com/sgl-project/sglang/pull/54354) `[Fix] glm5_next: bound vision activations and cache video embeddings by temporal slice` | bug,perf | ? | - |
| - | [#54355](https://github.com/sgl-project/sglang/pull/54355) `[Fix] dllm: Preserve and trim full_logits in PrefillCudaGraphRunner` | bug | ? | - |
| P0 | [#54357](https://github.com/sgl-project/sglang/pull/54357) `[Perf] MiniMax-M3: Run the vision patch embedding through Conv3dLayer` | perf | main | - |
| - | [#54358](https://github.com/sgl-project/sglang/issues/54358) `[Bug] gemma4 reasoning parser: with `enable_thinking: true`, a reply that never opens `<\|channel>` is returned` |  | ? | - |
| - | [#54359](https://github.com/sgl-project/sglang/pull/54359) `[Test] rust-server: Guard the Python scheduler IPC contract` |  | ? | - |
| - | [#54361](https://github.com/sgl-project/sglang/pull/54361) `[Feat] speculative: Bind the DSpark round to a plugin runtime` | infra,perf | ? | - |
| - | [#54363](https://github.com/sgl-project/sglang/pull/54363) `[Fix] distributed: Migrate remaining SRT reduce-scatter calls` | bug | ? | - |
| - | [#54364](https://github.com/sgl-project/sglang/issues/54364) `[Bug] sgl-router: Decode rejection/failure does not abort detached Prefill, leaving Prefill stuck until bootst` |  | ? | - |
| - | [#54366](https://github.com/sgl-project/sglang/pull/54366) `[Fix] gemma4 reasoning parser: don't start in reasoning from enable_thinking alone` | bug | ? | - |
| - | [#54367](https://github.com/sgl-project/sglang/issues/54367) `[Bug] DeepSeek-V4 CompressorPrefillPlan pinned host buffer use-after-free causes silent plan corruption and CU` | bug,infra,nvidia,risk | ? | - |
| - | [#54368](https://github.com/sgl-project/sglang/pull/54368) `[Draft][RFC] Supernode L1 KV Sharing (SupernodeLinker + Composable L3 Fallback + Supernode-Aware Routing)` | perf | ? | - |
| P1 | [#54369](https://github.com/sgl-project/sglang/pull/54369) `[Perf] [AMD] inkling2: dequantize MXFP8 expert weights with gfx942's FP8 conversion` | perf,quant,rocm | main | - |
| P1 | [#54370](https://github.com/sgl-project/sglang/pull/54370) `[Perf] [AMD] inkling2: opt-in MoE tensor parallelism on ROCm` | perf,rocm | main | - |
| - | [#54371](https://github.com/sgl-project/sglang/pull/54371) `[Feat] [NPU] graph: Allow Inductor for decode graph capture` |  | ? | - |
| - | [#54372](https://github.com/sgl-project/sglang/pull/54372) `[Feat] sampling: Make the Gumbel watermark context budget configurable` |  | ? | - |
| P1 | [#54373](https://github.com/sgl-project/sglang/pull/54373) `[Fix] dsv4: Fence CompressorPrefillPlan pinned host buffer lifetime until H2D copy completes` | bug,infra,perf | main | - |
| - | [#54374](https://github.com/sgl-project/sglang/pull/54374) `[Fix] dsv4: Declare the generic speculative accept-move unimplemented on the V4 KV pool` | bug | ? | - |
| - | [#54375](https://github.com/sgl-project/sglang/pull/54375) `[Test] elastic-ep: Register NIXL-based EP coverage in extra CI` | infra | ? | - |
| - | [#54376](https://github.com/sgl-project/sglang/issues/54376) `[Bug] moe_align_block_size with block_size == 0 hangs the GPU indefinitely (device-side division by zero)` | bug | ? | - |
| - | [#54377](https://github.com/sgl-project/sglang/pull/54377) `[Perf] hunyuan_v4_flash: Overlap the MoE shared expert with the routed experts in decode CUDA graphs` | nvidia,perf | ? | - |
| - | [#54378](https://github.com/sgl-project/sglang/pull/54378) `[Perf] dsv4: Reuse fused head reduction in candidate scoring` | perf | ? | - |
| - | [#54380](https://github.com/sgl-project/sglang/pull/54380) `[CI] [AMD] nightly-benchmark: Add the fixed-length bench for Qwen3.5 on MI35x` | infra,perf,rocm | ? | - |
| - | [#54381](https://github.com/sgl-project/sglang/pull/54381) `[Refactor] dspark: Remove optimizations owned by the NVIDIA megakernel` | infra,nvidia,perf | ? | - |
| - | [#54382](https://github.com/sgl-project/sglang/pull/54382) `[Chore] [Intel] deps/xpu: Upgrade the XPU PyTorch stack to 2.15` | infra,nvidia | ? | - |
| - | [#54383](https://github.com/sgl-project/sglang/pull/54383) `[Perf] gdn: Run steps=0 target verify through the GDN decode kernels` | perf | ? | - |
| - | [#54384](https://github.com/sgl-project/sglang/pull/54384) `[Test] attention: Cover paged KV and mixed split counts in Triton decode attention tests` | rocm | ? | - |
| - | [#54385](https://github.com/sgl-project/sglang/pull/54385) `[Fix] multimodal: Reuse KV prefix when a session appends images` | bug,infra,perf | ? | - |
| - | [#54389](https://github.com/sgl-project/sglang/pull/54389) `[Chore] deps: Bump FlashInfer to 0.7.6.post1` | infra,nvidia | ? | - |
| - | [#54391](https://github.com/sgl-project/sglang/pull/54391) `[Fix] [NPU] moe: Fuse clipped SwiGLU for grouped INT8 experts` | bug,perf,quant | ? | - |
| - | [#54394](https://github.com/sgl-project/sglang/pull/54394) `[Perf] [NVIDIA] inkling2: Full-K Marlin tiles for large SM90 expert batches` | nvidia,perf,quant | ? | - |
| - | [#54395](https://github.com/sgl-project/sglang/pull/54395) `[Fix] attention: Handle zero-width q_rope in FlashInfer MLA backend` | bug,nvidia | ? | - |
| - | [#54397](https://github.com/sgl-project/sglang/pull/54397) `[Test] [AMD] inkling2: Check deterministic inference is batch invariant on MI35x` | infra,rocm | ? | - |
| - | [#54398](https://github.com/sgl-project/sglang/pull/54398) `[Perf] [NVIDIA] kernels: Add SM90 block-32x32 FP8 dense GEMM kernel family` | nvidia,perf,quant | ? | - |
| - | [#54399](https://github.com/sgl-project/sglang/pull/54399) `[Fix] hicache_nixl: skip file write probe when auto selects OBJ backend` | bug | ? | - |
| - | [#54400](https://github.com/sgl-project/sglang/pull/54400) `[Feat] [NPU] deepseek-v4.1: Support interleaved prefill context parallelism` |  | ? | - |
| - | [#54402](https://github.com/sgl-project/sglang/pull/54402) `[Fix] attention: Apply layer logit softcapping in FlexAttention` | bug | ? | - |
| - | [#54403](https://github.com/sgl-project/sglang/pull/54403) `[Fix] srt: Honor FlashInfer availability across backends` | bug,nvidia,perf,quant | ? | - |
| - | [#54405](https://github.com/sgl-project/sglang/pull/54405) `[Fix] diffusion/attention: Allow head dimension 80 in FlashAttention backend` | bug,perf | ? | - |
| - | [#54406](https://github.com/sgl-project/sglang/pull/54406) `[Fix] diffusion/ming-image: Honor the encoder parallel policy` | bug,perf | ? | - |
| - | [#54407](https://github.com/sgl-project/sglang/pull/54407) `[Feat] diffusion/ming-image: Register Ming-Image-0.2-Design` | perf | ? | - |
| - | [#54410](https://github.com/sgl-project/sglang/pull/54410) `Npu/hicache memfabric multi pool direct` |  | ? | - |
| - | [#54411](https://github.com/sgl-project/sglang/pull/54411) `[Perf] FLUX.3: Decode the image VAE in BF16 and shard its GroupNorm and attention` | perf | ? | - |
| - | [#54412](https://github.com/sgl-project/sglang/pull/54412) `[Perf] engram: Read host-table rows from the checkpoint with preadv` | perf | ? | - |
| - | [#54413](https://github.com/sgl-project/sglang/pull/54413) `[Fix] attention: Size the QSA pending ring for speculative verification` | bug | ? | - |
| - | [#54414](https://github.com/sgl-project/sglang/issues/54414) `[Bug] DeepSeek-V4.1-Flash output differences between TP4 and TP8` |  | ? | - |
| - | [#54416](https://github.com/sgl-project/sglang/pull/54416) `[Perf] kv-shard: Replace per-class free lists with direct-mapped slot table` | perf | ? | - |
| - | [#54417](https://github.com/sgl-project/sglang/pull/54417) `[Fix] sgl-router: Abort prefill on decode failure or expiry in PD mode` | bug | ? | - |
| - | [#54418](https://github.com/sgl-project/sglang/issues/54418) `[RFC] DeepSeek-V4.1 on SM80 (A100/A800)` |  | ? | - |
| - | [#54419](https://github.com/sgl-project/sglang/pull/54419) `[Feat] state_capturer: Capture native MTP/NextN hidden states on prefill (--enable-return-mtp-hidden-states)` |  | ? | - |
| - | [#54420](https://github.com/sgl-project/sglang/pull/54420) `[Feat] state_capturer: Backport native MTP/NextN hidden states capture to release/v1.0.0` | infra | ? | - |
| - | [#54421](https://github.com/sgl-project/sglang/pull/54421) `[Fix] moe: Skip KT CPU expert offload for speculative draft models` | bug | ? | - |
| - | [#54422](https://github.com/sgl-project/sglang/pull/54422) `[Feat] DeepSeek-V4.1: Add opt-in TP4/TP8 alignment for prefill WoA` | perf | ? | - |
| - | [#54424](https://github.com/sgl-project/sglang/pull/54424) `[Chore] deepseek: Bump sgl-deepseek-recipe to 0.2.3` | infra | ? | - |
| - | [#54425](https://github.com/sgl-project/sglang/pull/54425) `[Fix] moe: Reject zero block size in align kernel` | bug,perf | ? | - |
| - | [#54427](https://github.com/sgl-project/sglang/pull/54427) `[Perf] flashinfer: Trim unused final draft step from multi-step CSR buffers` | nvidia,perf | ? | - |
| - | [#54428](https://github.com/sgl-project/sglang/pull/54428) `[Fix] sgl-router: Accept Anthropic thinking display updates` | bug | ? | - |
| - | [#54429](https://github.com/sgl-project/sglang/pull/54429) `[Feat] [Intel] xpu_kernel: update sglang-kernel-xpu to 0.7.0` | infra,nvidia,perf | ? | - |
| - | [#54430](https://github.com/sgl-project/sglang/pull/54430) `[Fix] function_call: keep glm-4.5 text that shares a chunk with <tool_call>` | bug | ? | - |
| P1 | [#54431](https://github.com/sgl-project/sglang/pull/54431) `[Perf] hicache: Back up only the early SWA layers of DeepSeek-V4.1 under decoder bounded replay` | perf | main | - |
| - | [#54432](https://github.com/sgl-project/sglang/pull/54432) `[Feat] [CPU] graph: Support CPU graph for diffusion models via torch.compile` | perf | ? | - |
| - | [#54433](https://github.com/sgl-project/sglang/pull/54433) `[Perf] [Intel] z-image: Fuse the AdaLN RMSNorm scale, tanh-gate residual and combined chain on XPU` | nvidia,perf,quant | ? | - |
| - | [#54434](https://github.com/sgl-project/sglang/pull/54434) `[Perf] speculative: Right-size NgramEmbeddingManager token_table as a ring buffer on CUDA` | nvidia,perf | ? | - |
| - | [#54435](https://github.com/sgl-project/sglang/pull/54435) `[Perf] dsa: Skip wide page_table_1 allocation and kernel copy on topk v2 spec decode` | perf | ? | - |
| - | [#54436](https://github.com/sgl-project/sglang/pull/54436) `[Fix] [AMD] diffusion: Keep wrapped GroupNorms when the ROCm VAE path swaps in AITER GroupNorm` | bug,perf,rocm | ? | - |
| - | [#54437](https://github.com/sgl-project/sglang/pull/54437) `[Perf] Z-Image: Move only the boundary rows when building the joint sequence shard` | perf | ? | - |
| - | [#54438](https://github.com/sgl-project/sglang/pull/54438) `[Feat] unified-memory: Add layer-major K/V pages for multi-head attention` | infra,perf | ? | - |
| P0 | [#54441](https://github.com/sgl-project/sglang/pull/54441) `[Fix] attention: Keep query precision in Triton extend FP8 KV prefix` | bug,perf,quant,rocm | main | - |
| - | [#54442](https://github.com/sgl-project/sglang/pull/54442) `[Perf] [AMD] Z-Image: Fold the batch into the heads and overlap the V projection with the Q/K exchange` | bug,perf,rocm | ? | - |
| - | [#54443](https://github.com/sgl-project/sglang/issues/54443) `[Bug] Qwen3.8-27B video preprocessing returns HTTP 500 on CUDA OOM in decode and resize stages (no CPU fallbac` | nvidia | ? | - |
| - | [#54444](https://github.com/sgl-project/sglang/pull/54444) `[Fix] mem_cache: Reject incompatible PP linker pool layouts` | bug,perf | ? | - |
| - | [#54445](https://github.com/sgl-project/sglang/pull/54445) `[Fix] multimodal: Retry Qwen-VL video decode and resize on CPU after GPU OOM` | bug | ? | - |
| - | [#54446](https://github.com/sgl-project/sglang/pull/54446) `[Doc] cookbook: Disable the radix cache in the LFM2.5 B200 trtllm_mha commands` | nvidia,perf | ? | - |
| - | [#54447](https://github.com/sgl-project/sglang/pull/54447) `[Perf] engram: Preserve checkpoint pages during host-table prefault` | perf | ? | - |
| - | [#54448](https://github.com/sgl-project/sglang/pull/54448) `[Feat] watermark: Add DFLASH speculative decoding support` | perf | ? | - |
| - | [#54449](https://github.com/sgl-project/sglang/pull/54449) `[Fix] benchmark: Require streaming for token latency goodput` | bug,perf | ? | - |
| - | [#54450](https://github.com/sgl-project/sglang/pull/54450) `[Fix] moe: Reject block_size < 1 in moe_align_block_size instead of hanging the GPU` | bug,perf | ? | - |
| - | [#54451](https://github.com/sgl-project/sglang/pull/54451) `[Perf] Z-Image: One adaLN modulation GEMM per step and fused norms across blocks` | perf | ? | - |
| - | [#54452](https://github.com/sgl-project/sglang/issues/54452) `[Bug] Block-quantized FP8 MoE fails at startup on Hopper DeepGEMM and gcd < 32 TP shards (Qwen3.8-Flash-Next-F` | nvidia,quant | ? | - |
| - | [#54454](https://github.com/sgl-project/sglang/pull/54454) `[Fix] sampling: Honor temperature for top-k-one output logprobs` | bug | ? | - |
| - | [#54455](https://github.com/sgl-project/sglang/pull/54455) `[Fix] mem_cache: Keep linker offload ACKs in queue order` | bug,infra | ? | - |
| - | [#54456](https://github.com/sgl-project/sglang/pull/54456) `[Perf] dsa/indexer: Enable the prefill row split for any DSA model (Hyperloom)` | infra,perf | ? | - |
| P1 | [#54457](https://github.com/sgl-project/sglang/pull/54457) `[Perf] [AMD] gemm/smallm-fp8: Add split-K for decode-sized attention projections (Hyperloom)` | infra,perf,quant,rocm | main | - |
| - | [#54459](https://github.com/sgl-project/sglang/pull/54459) `[Perf] diffusion: Enable FLUX.2 packed QK RMSNorm+RoPE fusion on SM100` | nvidia,perf | ? | - |
| P1 | [#54460](https://github.com/sgl-project/sglang/pull/54460) `[Perf] [AMD] kimi_k3_amd/moe: run prefill MoE with AITER fmoe_tp_sdma on gfx950` | perf,rocm | main | - |
| - | [#54464](https://github.com/sgl-project/sglang/pull/54464) `[Fix] jit: Qualify tvm::ffi::get in ipc.cuh so nvcc 12.8 builds it` | bug,perf | ? | - |
| P1 | [#54465](https://github.com/sgl-project/sglang/pull/54465) `[Fix] [AMD] dsa: Handle MIXED batches in sharded index_k and chunk ROCm DCP gather` | bug,rocm | main | - |
| - | [#54466](https://github.com/sgl-project/sglang/issues/54466) `[Bug] Hybrid-SWA models: requests fail with HTTP 500 ("retract_decode: aborted ... due to OOM") when `--max-ru` | perf | ? | - |
| - | [#54467](https://github.com/sgl-project/sglang/pull/54467) `[Feat] model: Add Day-0 support for Amazon Ergo` | nvidia,perf,quant | ? | - |
| - | [#54469](https://github.com/sgl-project/sglang/pull/54469) `[Test] [Apple] mlx: Add vocab_size to the fake model configs` |  | ? | - |
| - | [#54470](https://github.com/sgl-project/sglang/pull/54470) `[Perf] communication: Split 2-shot push, multicast push, and McBarrier for CARv2` | perf | ? | - |
| - | [#54471](https://github.com/sgl-project/sglang/pull/54471) `[Test] diffusion/minimax-h3: Guard TP fallback for LoRA projections` | infra,perf | ? | - |
| - | [#54472](https://github.com/sgl-project/sglang/pull/54472) `[Feat] rust-server: Stream KV cache events over gRPC` | infra,perf | ? | - |
| - | [#54473](https://github.com/sgl-project/sglang/pull/54473) `[Feat] spec/dflash: Send the SWA-slot draft KV over PD disaggregation (Mooncake)` |  | ? | - |
| P0 | [#54474](https://github.com/sgl-project/sglang/pull/54474) `[Fix] [AMD] moe: Take the Triton MoE K padding from the expert weights, not SGLANG_MOE_PADDING` | bug,perf,rocm | amd_march | - |
| P1 | [#54475](https://github.com/sgl-project/sglang/pull/54475) `[Perf] [AMD] moe/k3-a8w4: Use AITER FlyDSL stage-1 with shuffled scales for prefill` | infra,perf,quant,rocm | main | - |
| - | [#54476](https://github.com/sgl-project/sglang/pull/54476) `[Fix] [NVIDIA] mhc: Use DeepGEMM bf16x2 radix-4 prenorm GEMM on SM10x` | bug,nvidia,perf | ? | - |
| - | [#54478](https://github.com/sgl-project/sglang/pull/54478) `[Fix] scheduler: reserve running decode SWA tokens and reclaim SWA before retraction` | bug | ? | - |
| - | [#54479](https://github.com/sgl-project/sglang/pull/54479) `[Fix] server-args: Keep an explicit --max-prefill-tokens when raising the prefill budget to the chunk size (Hy` | bug,infra | ? | - |
| - | [#54480](https://github.com/sgl-project/sglang/pull/54480) `[Feat] ouro: Add OuroForCausalLM support` |  | ? | - |
| - | [#54481](https://github.com/sgl-project/sglang/pull/54481) `[Fix] epd: Prepare per-child encoder assignments and dispatch with final RIDs` | bug | ? | - |
| - | [#54484](https://github.com/sgl-project/sglang/pull/54484) `[Perf] Diffusion: Add opt-in chunked FlashInfer PCIe-IPC all-reduce and all-gather` | nvidia,perf | ? | - |
| - | [#54485](https://github.com/sgl-project/sglang/pull/54485) `[Fix] attention: Read only the live FP8 MLA KV pages in FA3 absorbed extend` | bug,nvidia,quant | ? | - |
| - | [#54486](https://github.com/sgl-project/sglang/pull/54486) `[Fix] scheduler: Update weights from distributed on pipeline-parallel…` | bug | ? | - |
| - | [#54487](https://github.com/sgl-project/sglang/pull/54487) `[Fix] cli: Handle equals-form flags in CLI Guide edits` | bug | ? | - |
| - | [#54488](https://github.com/sgl-project/sglang/issues/54488) `[Feature] Consider TileLang as an optional kernel implementation path for Metal` | perf | ? | - |
| - | [#54489](https://github.com/sgl-project/sglang/pull/54489) `[Test] mlx: Restore profiler state after Metal patch tests` |  | ? | - |
| - | [#54490](https://github.com/sgl-project/sglang/pull/54490) `[Perf] [NVIDIA] qwen3: Fuse table norm and RoPE decode with KV cache writes` | nvidia,perf | ? | - |
| P1 | [#54491](https://github.com/sgl-project/sglang/pull/54491) `[Fix] [AMD] jit: Define the launch config shim for ROCm < 7` | bug,perf,rocm | main | - |
| P1 | [#54492](https://github.com/sgl-project/sglang/pull/54492) `[Fix] [AMD] quark: Import AITER MXFP4 kernels on first use` | bug,perf,quant,rocm | main | - |
| - | [#54493](https://github.com/sgl-project/sglang/pull/54493) `[Fix] [AMD] inkling2: Fit the split-K partials' pipeline stages to the device LDS` | bug,perf,rocm | ? | - |
| - | [#54494](https://github.com/sgl-project/sglang/pull/54494) `[Feat] [AMD] inkling2: Admit gfx942 (MI300X / MI325X) in the ROCm arch gate` | rocm | ? | - |
| - | [#54495](https://github.com/sgl-project/sglang/pull/54495) `[Perf] [AMD] inkling2: Opt-in integer decode of the MXFP8 expert e4m3 weights off gfx950` | perf,quant,rocm | ? | - |
| - | [#54496](https://github.com/sgl-project/sglang/pull/54496) `[Perf] [AMD] inkling2: Opt-in integer decode of the NVFP4 expert e4m3 scales off gfx950` | perf,quant,rocm | ? | - |
| - | [#54497](https://github.com/sgl-project/sglang/pull/54497) `[Perf] [AMD] inkling2: Opt-in MI300X tile table for the software expert GEMM` | perf,rocm | ? | - |
| - | [#54498](https://github.com/sgl-project/sglang/pull/54498) `[Feat] disaggregation: Support deferred decode KV allocation for EPD` | infra | ? | - |
| - | [#54499](https://github.com/sgl-project/sglang/pull/54499) `[Perf] [AMD] inkling2: Opt-in load-time re-encoding of the NVFP4 experts off gfx950` | perf,quant,rocm | ? | - |
| - | [#54500](https://github.com/sgl-project/sglang/pull/54500) `[Perf] [AMD] inkling2: Opt-in FP16 MMA for the NVFP4 experts off gfx950` | perf,quant,rocm | ? | - |
| - | [#54501](https://github.com/sgl-project/sglang/pull/54501) `[Perf] [AMD] inkling2: Opt-in MI300X tiles for the relative-bias extend attention` | perf,rocm | ? | - |
| - | [#54502](https://github.com/sgl-project/sglang/pull/54502) `[Perf] [AMD] inkling2: Opt-in batch-sized key splits for window layers in the MTP verify attention` | perf,rocm | ? | - |
| - | [#54503](https://github.com/sgl-project/sglang/pull/54503) `[Fix] [AMD] inkling2: Allow --dp-size replicas and reject attention data parallelism` | bug,rocm | ? | - |
| - | [#54504](https://github.com/sgl-project/sglang/pull/54504) `[Feat] [AMD] inkling2: Static EPLB expert placement on the ROCm expert path` | perf,rocm | ? | - |
| - | [#54505](https://github.com/sgl-project/sglang/pull/54505) `[Fix] gemma3: Make Triton image attention bidirectional in prefill` | bug,rocm | ? | - |
| - | [#54506](https://github.com/sgl-project/sglang/pull/54506) `[Fix] lfm2: Parse formatted JSON tool-call arrays` | bug | ? | - |
| - | [#54507](https://github.com/sgl-project/sglang/pull/54507) `[Perf] [NVIDIA] sampler: Sample directly from logits with FlashInfer` | nvidia,perf | ? | - |
| - | [#54509](https://github.com/sgl-project/sglang/pull/54509) `[Test] router: Cover the static worker lifecycle` |  | ? | - |
| - | [#54511](https://github.com/sgl-project/sglang/pull/54511) `[Fix] xpu: Pad captured ARC all-reduce graphs to avoid stale oneCCL LL256 slots` | bug,nvidia | ? | - |
| - | [#54512](https://github.com/sgl-project/sglang/pull/54512) `[Doc] docs: Redirect legacy Sphinx URLs that still return 404` |  | ? | - |
| - | [#54513](https://github.com/sgl-project/sglang/pull/54513) `[CI] [NVIDIA] runners: Validate the published Blackwell CI image` | infra,nvidia | ? | - |
| - | [#54516](https://github.com/sgl-project/sglang/pull/54516) `[Fix] detokenizer: Compact a long run of empty-text ids so each step stops re-decoding it` | bug | ? | - |
| P1 | [#54517](https://github.com/sgl-project/sglang/pull/54517) `[Perf] [AMD] dspark: Run sliding-window GQA draft attention on a FlyDSL kernel on gfx950 (Hyperloom)` | infra,perf,rocm | main | - |
| - | [#54519](https://github.com/sgl-project/sglang/issues/54519) `[Bug] GDN ReplaySSM can omit accepted recurrent updates when adaptive verify widens` |  | ? | - |
| - | [#54520](https://github.com/sgl-project/sglang/pull/54520) `[Fix] gdn: Reserve the maximum adaptive verify width for immediate ReplaySSM folds` | bug,perf | ? | - |
| - | [#54524](https://github.com/sgl-project/sglang/pull/54524) `[Perf] [AMD] kimi-k3: Fuse the DSA verify front for the monokernel path on gfx950 (Hyperloom)` | infra,perf,rocm | ? | - |
| - | [#54525](https://github.com/sgl-project/sglang/pull/54525) `[Perf] diffusion/loader: Add an opt-in pinned parallel reader for direct-GPU loads` | infra,perf | ? | - |
| P1 | [#54526](https://github.com/sgl-project/sglang/pull/54526) `[Feat] [AMD] gguf: Enable GGUF quantization on ROCm` | infra,perf,quant,rocm | main | - |
| - | [#54533](https://github.com/sgl-project/sglang/pull/54533) `[Perf] dflash: Optimize the DFlash draft step by fusing small kernels` | infra,perf | ? | - |
| - | [#54534](https://github.com/sgl-project/sglang/pull/54534) `[Fix] transformers: Accept GLM gather/split TP styles` | bug | ? | - |
| - | [#54536](https://github.com/sgl-project/sglang/pull/54536) `[Fix] [NVIDIA] deterministic: Make gpt-oss deterministic on the fa3 backend` | bug,nvidia | ? | - |
| - | [#54537](https://github.com/sgl-project/sglang/issues/54537) `[Bug] [Perf] gpt-oss-120b on H100: ~12% decode regression after #49660 switched the SM90 MXFP4 default from tr` | bug,nvidia,perf,quant | ? | - |
| - | [#54538](https://github.com/sgl-project/sglang/pull/54538) `[Perf] sampling: fast unsorted Aaronson-Gumbel watermark selector and speculative drafter coupling` | perf | ? | - |
| - | [#54539](https://github.com/sgl-project/sglang/pull/54539) `[Feat] model_loader: Read host-memory tensors from the mapped checkpoint with InstantTensor` |  | ? | - |
| - | [#54542](https://github.com/sgl-project/sglang/pull/54542) `[Perf] kimi_k3: Fused cluster-per-token Lamport AR + residual + attn_res + RMSNorm` | perf,quant | ? | - |
| - | [#54543](https://github.com/sgl-project/sglang/pull/54543) `[Fix] scheduler: Reclaim unused shortest-prefill chunk budget when waiting requests fail admission` | bug,infra | ? | - |
| - | [#54544](https://github.com/sgl-project/sglang/pull/54544) `[Release] GLM-5.3 release branch: image build only (draft, do not merge)` | infra,nvidia,perf | ? | - |
| - | [#54545](https://github.com/sgl-project/sglang/issues/54545) `[Feature] [MLX] Book KV slots on chained decode steps so answers reach the prefix cache` | perf | ? | - |
| - | [#54546](https://github.com/sgl-project/sglang/pull/54546) `[Fix] rotary, qwen3_vl: Build caches and workspaces on the device the model is built on` | bug,infra | ? | - |
| - | [#54547](https://github.com/sgl-project/sglang/pull/54547) `[Feat] weight_cache: Serve the cache daemon as a snapshot source` | perf,quant | ? | - |
| - | [#54548](https://github.com/sgl-project/sglang/pull/54548) `[Feat] weight_cache: Admit the model classes verified on the snapshot path` | quant | ? | - |
| - | [#54549](https://github.com/sgl-project/sglang/pull/54549) `[Fix] quantization: Restore compressed-tensors linear weights before reload` | bug,quant | ? | - |
| - | [#54550](https://github.com/sgl-project/sglang/pull/54550) `[Fix] dsa: Match head-gate width for small query-head counts` | bug | ? | - |
| - | [#54551](https://github.com/sgl-project/sglang/pull/54551) `[Fix] disaggregation: Allow decode retraction of the last request and abort prefill senders` | bug | ? | - |
| - | [#54552](https://github.com/sgl-project/sglang/pull/54552) `[CI] diffusion: Keep independent suites running after a base-a health-check failure` | infra,perf | ? | - |
| - | [#54553](https://github.com/sgl-project/sglang/issues/54553) `[Feature] RFC: Bind pre-published embedding tables in Unified Engram Storage` |  | ? | - |
| - | [#54556](https://github.com/sgl-project/sglang/pull/54556) `[Perf] score: Avoid quadratic candidate lookup in logprob postprocessing` | perf | ? | - |
| - | [#54559](https://github.com/sgl-project/sglang/pull/54559) `[Fix] [NPU] attention: Copy the packed KDA gate into contiguous memory` | bug,infra | ? | - |
| P1 | [#54560](https://github.com/sgl-project/sglang/pull/54560) `[Perf] tokenizer_manager: Strip unused multimodal pixel tensors on PD decode dispatch` | perf | main | - |
| - | [#54562](https://github.com/sgl-project/sglang/pull/54562) `[Fix] diffusion: Keep the action WebSocket open on invalid output format` | bug,perf | ? | - |
| - | [#54563](https://github.com/sgl-project/sglang/pull/54563) `[Fix] engram: Initialize DeepSeek V4.1 peer shards with dummy weights` | bug | ? | - |
| - | [#54565](https://github.com/sgl-project/sglang/pull/54565) `[CI] [AMD] nightly-benchmark: Add fixed-length serving benchmarks for MiniMax-M3 on MI35x` | infra,perf,rocm | ? | - |
| - | [#54566](https://github.com/sgl-project/sglang/pull/54566) `[CI] [AMD] nightly-benchmark: Add fixed-length serving benchmarks for DeepSeek-V4-Pro on MI35x` | infra,perf,rocm | ? | - |
| - | [#54567](https://github.com/sgl-project/sglang/pull/54567) `[Feat] sgl-router: Reject incompatible PD transfer backends on worker registration` |  | ? | - |
| - | [#54569](https://github.com/sgl-project/sglang/pull/54569) `[Feat] [Ascend] diffusion: :sparkles: Support BreakableNPUGraph on Ascend NPU` | perf | ? | - |
| - | [#54570](https://github.com/sgl-project/sglang/issues/54570) `[Bug] GLM-5.3-Flash-Mix AWQ-Marlin: degenerate output and weight-load failure on main` | quant | ? | - |
| P1 | [#54571](https://github.com/sgl-project/sglang/pull/54571) `[Fix] awq: Normalize model.language_model. prefix in modules_to_not_convert` | bug,quant | main | - |
| P0 | [#54572](https://github.com/sgl-project/sglang/pull/54572) `[Fix] awq: Disable shared-expert fusion when shared experts stay unquantized` | bug,perf,quant | main | - |
| - | [#54573](https://github.com/sgl-project/sglang/pull/54573) `[Fix] glm5_next: Choose fused q_a/kv_a concat dim from target shape` | bug,perf | ? | - |
| - | [#54574](https://github.com/sgl-project/sglang/pull/54574) `[Feature] model: Add native Olmicro serving` | perf | ? | - |
| - | [#54575](https://github.com/sgl-project/sglang/pull/54575) `[Fix] scheduler: Make the paged max_new_tokens clip match prefill admission` | bug | ? | - |
| - | [#54577](https://github.com/sgl-project/sglang/pull/54577) `[Feat] disaggregation: Support prefill_complete with the decode radix cache and Mamba and DFLASH state pools` | perf | ? | - |
| - | [#54578](https://github.com/sgl-project/sglang/pull/54578) `[Feat] diffusion: Serve Motubrain Nano-Base with CUDA encoder offload` | nvidia,perf | ? | - |
| - | [#54579](https://github.com/sgl-project/sglang/pull/54579) `[Fix] scheduler: Refuse duplicate live rid and isolate detokenizer state across tokenizer workers` | bug,perf | ? | - |
| - | [#54580](https://github.com/sgl-project/sglang/pull/54580) `[Feat] rust-server: Make the per-request media byte budget configurable` | infra | ? | - |
| - | [#54581](https://github.com/sgl-project/sglang/pull/54581) `[Feat] [SM80] deepseek_v4: Decode e4m3 bytes in the KV dequant and Engram gather` | perf,quant | ? | - |
| - | [#54582](https://github.com/sgl-project/sglang/pull/54582) `[Feat] [SM80] deepseek_v4: Run DSv4 sparse MLA attention on SM80 with Triton` | perf,quant,rocm | ? | - |
| - | [#54583](https://github.com/sgl-project/sglang/pull/54583) `[Perf] [SM80] quantization: Add the triton_sm80 FP8 GEMM backend for [32, 32] UE8M0 block FP8` | perf,quant | ? | - |
| - | [#54584](https://github.com/sgl-project/sglang/pull/54584) `[Feat] [SM80] moe: Add a batch-invariant MXFP4 Triton MoE runner backend` | perf,quant,rocm | ? | - |
| - | [#54585](https://github.com/sgl-project/sglang/pull/54585) `[Feat] metrics: Model-aware MFU estimate for MoE / MLA models` | perf | ? | - |
| - | [#54587](https://github.com/sgl-project/sglang/pull/54587) `[Fix] gpt-oss: Start constrained output after the harmony final-channel header` | bug | ? | - |
| P1 | [#54588](https://github.com/sgl-project/sglang/pull/54588) `[Fix] [AMD] engram: Allocate rank-local host shards in HIP GTT` | bug,rocm | main | - |
| - | [#54589](https://github.com/sgl-project/sglang/pull/54589) `[Doc] [AMD] cookbook: Add DeepSeek-V4.1 Flash single-node PD on MI355X` | rocm | ? | - |
| - | [#54591](https://github.com/sgl-project/sglang/pull/54591) `[Fix] cpu: Preserve allowed SMT siblings in CPU thread binding` | bug | ? | - |
| - | [#54593](https://github.com/sgl-project/sglang/pull/54593) `[Perf] lang: Defer aiohttp and msgspec imports until runtime use` | perf | ? | - |
| P1 | [#54594](https://github.com/sgl-project/sglang/pull/54594) `[Fix] triton/attention: Opt-in deterministic single-chain GQA verify/decode parity (#52736)` | bug,perf,rocm | main | - |
| - | [#54595](https://github.com/sgl-project/sglang/pull/54595) `[Doc] cpu: Fix PyTorch index setup in source installation` | bug | ? | - |
| - | [#54596](https://github.com/sgl-project/sglang/pull/54596) `[Fix] hicache: Stop sampling when chat filters reject every conversation` | bug | ? | - |
| - | [#54600](https://github.com/sgl-project/sglang/pull/54600) `[Test] unlimited-ocr: verify v2 does not allocate unused v1 language tower` |  | ? | - |
| - | [#54601](https://github.com/sgl-project/sglang/pull/54601) `[Fix] responses: Report reasoning_tokens for harmony models` | bug | ? | - |
| - | [#54602](https://github.com/sgl-project/sglang/pull/54602) `[Chore] release: Bump sgl-kernel version to 0.4.12` | infra,perf,rocm | ? | - |
| - | [#54604](https://github.com/sgl-project/sglang/pull/54604) `[Fix] responses: Parse each builtin-tool turn from a fresh harmony parser when not streaming` | bug | ? | - |
| - | [#54605](https://github.com/sgl-project/sglang/pull/54605) `[Fix] [NPU] ascend_gdn_backend: chunk_state dtype must match initial_state` | bug | ? | - |
| - | [#54606](https://github.com/sgl-project/sglang/pull/54606) `[Fix] responses: Accept function tools without a description on harmony models` | bug | ? | - |
| - | [#54607](https://github.com/sgl-project/sglang/pull/54607) `[Fix] batch-invariant: Support beta, alpha and broadcast bias in addmm` | bug | ? | - |
| - | [#54608](https://github.com/sgl-project/sglang/pull/54608) `[Tests] Remove input_embeds speculative rejection test` |  | ? | - |
| - | [#54609](https://github.com/sgl-project/sglang/pull/54609) `[Fix] chat: Retry the chat template with "" for missing tool descriptions` | bug | ? | - |
| - | [#54610](https://github.com/sgl-project/sglang/pull/54610) `[Test] rust-server: Check that retrying Generate after disconnect admits a new request` |  | ? | - |
| - | [#54613](https://github.com/sgl-project/sglang/pull/54613) `[Fix] anthropic: Continue a final assistant turn as a prefill` | bug | ? | - |
| - | [#54617](https://github.com/sgl-project/sglang/pull/54617) `[Perf] dsa: Tune the SM90 union tile for 16-row (8-head) prefill` | nvidia,perf | ? | - |
| - | [#54618](https://github.com/sgl-project/sglang/pull/54618) `[Fix] cpu: Point dev extra to the CPU test dependencies` | bug,infra | ? | - |
| - | [#54620](https://github.com/sgl-project/sglang/pull/54620) `[Doc] test: Fix broken skill guide links in README` | bug | ? | - |
| - | [#54621](https://github.com/sgl-project/sglang/pull/54621) `[Feat] mem_cache: support MTP draft pools in hybrid linker assembler and state-slot admission budget` | infra,perf | ? | - |
| - | [#54622](https://github.com/sgl-project/sglang/pull/54622) `[Feat] mem_cache: add UnifiedCacheLinker peer-sharing hooks, prefetch dedup fix, and supernode metadata plumbi` | bug,perf | ? | - |
| - | [#54623](https://github.com/sgl-project/sglang/pull/54623) `[Fix] hicache: Decode trailing-page hit bitmap before miss trace finish and subpage return` | bug | ? | - |
| - | [#54624](https://github.com/sgl-project/sglang/pull/54624) `[Perf] scheduler: Bound DSpark admission waits when queued prefills fit` | perf | ? | - |
| - | [#54625](https://github.com/sgl-project/sglang/pull/54625) `[Perf] [AMD] muse-spark: Fold the score scale of the FlyDSL extend kernel into its MFMA` | perf,quant,rocm | ? | - |
| - | [#54626](https://github.com/sgl-project/sglang/issues/54626) `[Bug] With --allow-auto-truncate, an over-long multi-item /v1/score request crashes the server` | bug,risk | ? | - |
| - | [#54627](https://github.com/sgl-project/sglang/pull/54627) `[Fix] scoring: Reject multi-item delimiter positions outside the prompt` | bug | ? | - |
| - | [#54628](https://github.com/sgl-project/sglang/pull/54628) `[Feat] [Intel] GLM-5.3-Flash: [1/N] Support KDA decode and target verify on CPU` | infra,perf | ? | - |
| - | [#54630](https://github.com/sgl-project/sglang/issues/54630) `[Bug] v0.5.23: align TVM-FFI stream during FlashInfer autotuning without upgrading FlashInfer` | nvidia,perf | ? | - |
| - | [#54631](https://github.com/sgl-project/sglang/pull/54631) `[Test] [NPU] kimi_k3: Add Kimi-K3 w4a8 32P mix PP perf tests and nightly workflow PR trigger` | infra,perf | ? | - |
| - | [#54633](https://github.com/sgl-project/sglang/pull/54633) `[Perf] flashinfer-autotune: Keep profile captures off the stream pool and allow decode profile replays` | nvidia,perf | ? | - |
| - | [#54634](https://github.com/sgl-project/sglang/pull/54634) `[Feat] disaggregation: Cap PD decode admission at k running requests with a max-wait guard` |  | ? | - |
| - | [#54635](https://github.com/sgl-project/sglang/pull/54635) `[Fix] flashinfer: Align autotune streams on release/v0.5.23` | bug,infra,nvidia,perf | ? | - |
| - | [#54637](https://github.com/sgl-project/sglang/pull/54637) `[Fix] kimi-k3: Reserve LayerNorm-SP multicast buffers before KV sizing and fall back to NCCL without multicast` | bug,nvidia | ? | - |
| - | [#54638](https://github.com/sgl-project/sglang/pull/54638) `[Perf] rust-server: Use fastokens for DeepSeek recipe prompts` | infra,perf | ? | - |
| - | [#54640](https://github.com/sgl-project/sglang/pull/54640) `[Feat] mem_cache: Prepare registered radix cache backends before worker graphs` | perf | ? | - |
| - | [#54641](https://github.com/sgl-project/sglang/pull/54641) `[Feat] minimax_h3: Allow mid-video keyframes for fl2va and ref2va` | perf | ? | - |
| - | [#54642](https://github.com/sgl-project/sglang/pull/54642) `[Feat] [XPU] graph: support XPU graph for Vision Transformer (ViT)` | nvidia | ? | - |
| - | [#54644](https://github.com/sgl-project/sglang/pull/54644) `[Feat] mem_cache: Tell the KV pool which requests a retraction backup is about to copy` | infra | ? | - |
| - | [#54647](https://github.com/sgl-project/sglang/pull/54647) `[Perf] model_loader: Read only the routed experts a particular rank stores` | infra,perf | ? | - |
| - | [#54648](https://github.com/sgl-project/sglang/pull/54648) `[Fix] kda: Keep ReplaySSM raw k/v records in the SSM state dtype` | bug,perf | ? | - |
| - | [#54649](https://github.com/sgl-project/sglang/pull/54649) `[Fix] hf_transformers_patches: Lock the HF remote-code module copy across processes` | bug | ? | - |
| - | [#54653](https://github.com/sgl-project/sglang/pull/54653) `[Fix] utils: Avoid caching interrupted downloads` | bug | ? | - |
| - | [#54654](https://github.com/sgl-project/sglang/pull/54654) `[Perf] diffusion: MiniMax-H3 visual encoding enters the VAE lazily` | perf | ? | - |
| - | [#54655](https://github.com/sgl-project/sglang/issues/54655) `[Feature] PD disaggregation: allow prefill requests with bootstrap_room and unset bootstrap_host` |  | ? | - |
| - | [#54656](https://github.com/sgl-project/sglang/pull/54656) `[Fix] quantization: Fall back to Triton for FP8 MoE inheriting Marlin` | bug,quant,rocm | ? | - |
| - | [#54657](https://github.com/sgl-project/sglang/pull/54657) `[Feat] [NPU] [WIP] fix breakable prefill graph capture with attn-TP sliced MoE input` | bug | ? | - |
| - | [#54658](https://github.com/sgl-project/sglang/pull/54658) `[Perf] hicache: Batch all-layer JIT H2D restore for MHA host pools` | perf | ? | - |
| - | [#54659](https://github.com/sgl-project/sglang/pull/54659) `[CI] [PPU] workflow: Skip PPU workflow on downstream forks` | infra | ? | - |
| - | [#54660](https://github.com/sgl-project/sglang/pull/54660) `[Perf] [NVIDIA] inkling2: Run far keys unmasked and prefetch the bias in Hopper DSpark verify on an MXFP8 KV c` | nvidia,perf,quant | ? | - |
| - | [#54661](https://github.com/sgl-project/sglang/pull/54661) `[Doc] [Ascend] deepseek-v4.1: Update Mooncake PD tutorial` |  | ? | - |
| - | [#54662](https://github.com/sgl-project/sglang/pull/54662) `[Fix] bench: Handle seconds in Kineto timing results` | bug,perf | ? | - |
| - | [#54663](https://github.com/sgl-project/sglang/pull/54663) `[Perf] kimi-k3: SP-local shared experts on the pure-TP MegaMoE prefill via DWDP` | perf | ? | - |
| - | [#54664](https://github.com/sgl-project/sglang/pull/54664) `[Fix] multimodal: Use value-based pickling for Modality under SafeUnpickler` | bug,infra | ? | - |
| - | [#54665](https://github.com/sgl-project/sglang/pull/54665) `[Perf] tokenizer: Memoize Kimi segment encoding for the frontend chat processor` | perf | ? | - |
| - | [#54666](https://github.com/sgl-project/sglang/pull/54666) `[Perf] dflash: Replay the decode round's accept and KDA commit from CUDA graphs` | nvidia,perf | ? | - |
| - | [#54668](https://github.com/sgl-project/sglang/pull/54668) `[Fix] disaggregation: Retire finished KV transfers while a non-overlap PD prefill forward runs` | bug,perf | ? | - |
| - | [#54669](https://github.com/sgl-project/sglang/pull/54669) `[Feat] disaggregation: Late-bind the decode engine when the PD prefill completes` |  | ? | - |
| - | [#54670](https://github.com/sgl-project/sglang/pull/54670) `[CP][GLM] KCP Plan B: shard SSM state pool heads over the attention-CP group` | infra,perf,quant | ? | - |
| - | [#54671](https://github.com/sgl-project/sglang/pull/54671) `[Feat] disaggregation: Relayout DCP KV and state from a TP8/DCP8 prefill to a TP16/DCP16 decode` |  | ? | - |
| - | [#54672](https://github.com/sgl-project/sglang/pull/54672) `[Perf] attention: Write local KV slots directly from DCP top-k merge` | perf | ? | - |
| - | [#54673](https://github.com/sgl-project/sglang/pull/54673) `[Perf] spec: Remove redundant clones from sampling mask capture` | perf | ? | - |
| - | [#54674](https://github.com/sgl-project/sglang/pull/54674) `[Perf] dflash: Run a sliding-window MLA draft's attention rank-local under DCP over a draft window ring` | nvidia,perf | ? | - |
| - | [#54675](https://github.com/sgl-project/sglang/pull/54675) `[NPU] perf qwen a5` | perf | ? | - |
| - | [#54676](https://github.com/sgl-project/sglang/pull/54676) `[Feat] scheduler: Report PyTorch allocator bytes in server info` |  | ? | - |
| - | [#54677](https://github.com/sgl-project/sglang/pull/54677) `[Test] [Ascend] unit/npu: Add unit tests for piecewise graph, DSV4 allocator and MemCache` | infra | ? | - |
| - | [#54678](https://github.com/sgl-project/sglang/pull/54678) `[Feat] rl: Add SGLang RL weight synchronization and runtime examples` |  | ? | - |
| - | [#54679](https://github.com/sgl-project/sglang/pull/54679) `[Feat] multimodal: Allow CPU image preprocessing to preserve serving GPU memory` |  | ? | - |
| - | [#54680](https://github.com/sgl-project/sglang/pull/54680) `[Feat] kernel_plugins: K3.1 DCP>1 megakernel DFlash runtime bindings and hooks` | nvidia,perf | ? | - |
| - | [#54681](https://github.com/sgl-project/sglang/pull/54681) `[Feat] diffusion: Add native Kandinsky ImageSR 2.0 support` | perf | ? | - |
| - | [#54682](https://github.com/sgl-project/sglang/pull/54682) `[Feat] hicache: Trace L3 token reuse at prefill admission` |  | ? | - |
| - | [#54683](https://github.com/sgl-project/sglang/pull/54683) `[CI] [AMD] nightly: Run the DeepSeek-R1-MXFP4 TP2 test in the MI35x TP4 job` | infra,quant,rocm | ? | - |
| - | [#54684](https://github.com/sgl-project/sglang/pull/54684) `[Perf] linker/umbp: Prefetch a queued request's store hit into store DRAM` | perf | ? | - |
| - | [#54685](https://github.com/sgl-project/sglang/pull/54685) `[Feat] router: Add opt-in marginal retention and predictive JIT prefetch policy for sgl-kv-orchestrator` | infra | ? | - |
| - | [#54686](https://github.com/sgl-project/sglang/pull/54686) `[Fix] QSA: route SM86/SM89 GPUs (<128 KiB SMEM) to Triton packed decode` | bug,rocm | ? | - |
| - | [#54687](https://github.com/sgl-project/sglang/pull/54687) `[Feat] model-loader: Skip externally supplied safetensors weights` |  | ? | - |
| - | [#54689](https://github.com/sgl-project/sglang/pull/54689) `[Fix] [XPU] graph: Complete prefill full/breakable graph and context-aware decode graph support on XPU` | bug,nvidia | ? | - |
| P0 | [#54690](https://github.com/sgl-project/sglang/pull/54690) `[Feat] [AMD] dsa: Wire opt-in mxfp4_ds_mla latent KV cache for Kimi-K3.1` | perf,quant,rocm | main | - |
| - | [#54691](https://github.com/sgl-project/sglang/pull/54691) `[Fix] fa4: Wait for the O TMA store before the bias decode CTA exits` | bug,nvidia,perf | ? | - |
| - | [#54692](https://github.com/sgl-project/sglang/pull/54692) `[Feat] model: Add core Day-0 support for Amazon Ergo` | infra,perf,quant | ? | - |
| - | [#54694](https://github.com/sgl-project/sglang/issues/54694) `[Bug] Kimi-K3 strict tool calls: string arguments with minLength/maxLength can contain <\|close\|>, so the <\|clo` | risk | ? | - |
| - | [#54695](https://github.com/sgl-project/sglang/pull/54695) `[Doc] [AMD] cookbook: Add DeepSeek-V4.1-Flash release PD on MI355X` | infra,rocm | ? | - |
| P1 | [#54696](https://github.com/sgl-project/sglang/pull/54696) `[Perf] attention: Load V in K's orientation for single-request Triton decode` | infra,perf,rocm | main | - |
| - | [#54697](https://github.com/sgl-project/sglang/pull/54697) `[Perf] [NVIDIA] deterministic: Split FA4 attention into fixed 4096-key chunks` | nvidia,perf | ? | - |
| - | [#54698](https://github.com/sgl-project/sglang/pull/54698) `[Perf] disaggregation/nixl: Make staged KV fan-out overlap opt-in` | perf | ? | - |
| - | [#54699](https://github.com/sgl-project/sglang/pull/54699) `[Perf] cp: Pre-allocate KV gather buffers on main stream and avoid ragged gather fallbacks` | perf | ? | - |
| - | [#54700](https://github.com/sgl-project/sglang/pull/54700) `[Refactor] diffusion/minimax-h3: Pad packed sequences through one function` | perf | ? | - |
| - | [#54701](https://github.com/sgl-project/sglang/pull/54701) `[Fix] decisions: Attach custom metric labels to /v1/decisions and /v1/systemone requests` | bug | ? | - |
| - | [#54702](https://github.com/sgl-project/sglang/pull/54702) `[Fix] tokenizer_manager: Report cached_tokens in embedding meta_info` | bug | ? | - |
| P1 | [#54703](https://github.com/sgl-project/sglang/pull/54703) `[Fix] quantization: Skip FP8 requantization for identical scales` | bug,quant | main | - |
| - | [#54704](https://github.com/sgl-project/sglang/pull/54704) `[Feat] diffusion/pi05: Add RTC guidance to action denoising` | perf | ? | - |
| - | [#54705](https://github.com/sgl-project/sglang/issues/54705) `[Feature] KV events: let a subscriber ask the engine for a snapshot of its cache state` | perf | ? | - |
| - | [#54706](https://github.com/sgl-project/sglang/pull/54706) `[Feat] kv-events: Add an optional snapshot endpoint to ZmqEventPublisher` |  | ? | - |
| - | [#54707](https://github.com/sgl-project/sglang/pull/54707) `[Perf] dspark: Enable boundary mHC fusions on DeepSeek-V4 DSpark draft stages` | perf | ? | - |
| - | [#54708](https://github.com/sgl-project/sglang/pull/54708) `[Perf] trtllm_mla: Remove dead parent/extend CG buffers and fix sync-free draft capture` | bug,nvidia,perf | ? | - |
| - | [#54709](https://github.com/sgl-project/sglang/pull/54709) `[Perf] lora: Direct read-modify-write in fused_moe_lora_expand to drop b_intermediate_cache1` | perf | ? | - |
| - | [#54710](https://github.com/sgl-project/sglang/pull/54710) `[Perf] lora: Prune per-expert MoE LoRA buffers on non-MoE layers in hybrid models` | perf | ? | - |
| - | [#54712](https://github.com/sgl-project/sglang/pull/54712) `[Perf] [SM90] gpt_oss: Use Marlin MXFP4 MoE runner and support block-sharded TP` | nvidia,perf,quant | ? | - |
| - | [#54713](https://github.com/sgl-project/sglang/issues/54713) `[Bug] Dense AWQ Marlin GEMM intermittently returns incorrect results on SM86` | quant | ? | - |
| - | [#54716](https://github.com/sgl-project/sglang/pull/54716) `[Fix] kernels/marlin: Reuse AWQ group metadata across K tiles` | bug,perf,quant | ? | - |
| - | [#54717](https://github.com/sgl-project/sglang/issues/54717) `[Feature] Move blocking video preprocessing off the asyncio event loop for Qwen-VL, ERNIE 4.5 VL, and MiMo V2` |  | ? | - |
| - | [#54718](https://github.com/sgl-project/sglang/pull/54718) `[Fix] multimodal: Move blocking video preprocessing off the asyncio event loop` | bug | ? | - |
| P1 | [#54720](https://github.com/sgl-project/sglang/pull/54720) `[Fix] kimi-k3: Keep <\|close\|> out of length-constrained strict tool strings` | bug | main | - |
| - | [#54721](https://github.com/sgl-project/sglang/pull/54721) `[Fix] [NVIDIA] deterministic: Size the FlashInfer workspace for the prefill chunk` | bug,nvidia | ? | - |
| - | [#54722](https://github.com/sgl-project/sglang/issues/54722) `[Bug] `--attention-backend aiter` without aiter installed fails deep in forward with `NameError` instead of a ` | rocm | ? | - |
| - | [#54723](https://github.com/sgl-project/sglang/issues/54723) `[Bug] PyTorch top-p cutoff drops/keeps boundary tokens inconsistently with preceding CDF (sampler.py / uno_uti` |  | ? | - |
| - | [#54724](https://github.com/sgl-project/sglang/issues/54724) `[Bug] DFlashWorkerV2 and DSparkWorkerV2 capture speculative sampling masks from pre-adjust logits/sampling_inf` |  | ? | - |
| - | [#54725](https://github.com/sgl-project/sglang/issues/54725) `[Bug]  Crash when `hicache_storage_backend` is set but the tree cache is a plain `RadixCache`: `'RadixCache' o` | bug,perf | ? | - |
| - | [#54726](https://github.com/sgl-project/sglang/pull/54726) `[CI] [AMD] monitor: Cover miles, sgl-amd-mono and all AMD workflows in the fleet report` | infra,rocm | ? | - |
| - | [#54727](https://github.com/sgl-project/sglang/issues/54727) `[Bug] `speculative_algorithm="NONE"` is treated as enabled and crashes during startup or first output` | bug | ? | - |
| P0 | [#54728](https://github.com/sgl-project/sglang/pull/54728) `[Perf] [AMD] quark: Tune the gfx942 W4A16 MoE GEMM tiles for MiniMax-M3.1-Flash` | perf,quant,rocm | main | - |
| - | [#54729](https://github.com/sgl-project/sglang/pull/54729) `fix: treat explicit --speculative-algorithm NONE as disabled` | bug,infra,nvidia,perf,quant,rocm | ? | - |
| - | [#54731](https://github.com/sgl-project/sglang/pull/54731) `[Feat] qwen3.8-flash-next: Support unified memory for compressed QSA and MTP` |  | ? | - |
| - | [#54733](https://github.com/sgl-project/sglang/pull/54733) `[Perf] [NVIDIA] minimax-m3: Add an early-release instantiation of the decode radix top-k` | infra,nvidia,perf | ? | - |
| - | [#54735](https://github.com/sgl-project/sglang/pull/54735) `[Perf] [NVIDIA] minimax-m3: Add an SM90 grouped DSpark verify for FP8 KV caches` | nvidia,perf,quant | ? | - |
| - | [#54736](https://github.com/sgl-project/sglang/pull/54736) `[Doc] ascend: Add SGLang NPU graph mode guide` |  | ? | - |
| - | [#54737](https://github.com/sgl-project/sglang/issues/54737) `[Bug] NaN poisoning on 0-length / empty-split KV in merge_state_kernel & decode_attention.py + int32 KV-cache ` | bug,perf,risk | ? | - |
| - | [#54738](https://github.com/sgl-project/sglang/pull/54738) `[Fix] sampling: Use the preceding CDF entry for the PyTorch top-p cutoff` | bug | ? | - |
| P1 | [#54739](https://github.com/sgl-project/sglang/pull/54739) `[Fix] dflash: Capture sampling masks from adjusted verify inputs` | bug | main | - |
| P1 | [#54740](https://github.com/sgl-project/sglang/issues/54740) `[Bug] DeepSeek-V4/V4.1: `chat_template_kwargs.enable_thinking` / `thinking_mode` are ignored` |  | ? | - |
| - | [#54741](https://github.com/sgl-project/sglang/pull/54741) `[Fix] deepseek-recipe: Honor the checkpoint template's thinking_mode and enable_thinking aliases` | bug | ? | - |
| - | [#54742](https://github.com/sgl-project/sglang/pull/54742) `[Fix] attention: fail fast when the aiter backend is selected without aiter installed` | bug,rocm | ? | - |
| - | [#54743](https://github.com/sgl-project/sglang/pull/54743) `[Fix] spec: Treat --speculative-algorithm NONE as no speculative decoding` | bug | ? | - |
| - | [#54744](https://github.com/sgl-project/sglang/pull/54744) `[Fix] attention: Fail at startup when the aiter backend is selected without aiter` | bug,rocm | ? | - |
| P0 | [#54745](https://github.com/sgl-project/sglang/pull/54745) `[Fix] attention: return the empty state when merge_state_triton merges two empty states` | bug,perf | main | - |
| - | [#54746](https://github.com/sgl-project/sglang/pull/54746) `[Fix] [AMD] attention: Fail at startup when aiter is not installed` | bug,rocm | ? | - |
| - | [#54747](https://github.com/sgl-project/sglang/pull/54747) `[CI] [AMD] mono-kernel: Run sgl-amd-mono's unit tests on PRs and fail on new failures` | infra,perf,rocm | ? | - |
| - | [#54748](https://github.com/sgl-project/sglang/pull/54748) `[Fix] disaggregation: Accept room-only prefill handoffs` | bug | ? | - |
| P0 | [#54750](https://github.com/sgl-project/sglang/pull/54750) `[Fix] attention: widen kv_loc to int64 in the decode and verify kernels` | bug,perf | main | - |
| P1 | [#54752](https://github.com/sgl-project/sglang/issues/54752) `[Bug] `moeTopK` in `moe_topk_sigmoid_kernels.cu` routes to expert 0 and fabricates >1.0 weights when `sigmoid ` |  | ? | - |
| - | [#54753](https://github.com/sgl-project/sglang/issues/54753) `[Bug] Kimi-K3.1-Pro: `reasoning_effort="medium"` returns HTTP 500 (encoder AssertionError)` |  | ? | - |
| - | [#54754](https://github.com/sgl-project/sglang/pull/54754) `[Fix] kimi_k3: Map reasoning_effort=medium to high for Kimi-K3.1` | bug | ? | - |
| P1 | [#54755](https://github.com/sgl-project/sglang/pull/54755) `[Feat] [AMD] GLM5.3: Support EAGLE draft trees (topk > 1) on gfx950` | perf,rocm | main | - |
| - | [#54756](https://github.com/sgl-project/sglang/pull/54756) `[Fix] kernels: mask partial-rotary interleaved MRoPE loads by half_rd` | bug,perf | ? | - |
| P1 | [#54757](https://github.com/sgl-project/sglang/pull/54757) `[Fix] quantization: use bit8_pack_factor for moe_wna16 w13_qzeros sharding` | bug,quant | main | - |
| - | [#54758](https://github.com/sgl-project/sglang/pull/54758) `[Fix] lora: Protect in-flight overlap batches from LoRA slot eviction` | bug,perf | ? | - |
| P0 | [#54759](https://github.com/sgl-project/sglang/pull/54759) `[Fix] quantization: Fix per-tensor compressed-tensors W8A8 INT8 weight processing` | bug,quant | main | - |
| - | [#54760](https://github.com/sgl-project/sglang/pull/54760) `[Fix] moe: Fix non-CUDA/HIP EPLB remap and padding mask for per-rank fused shared slots` | bug,nvidia,perf,rocm | ? | - |
| P1 | [#54761](https://github.com/sgl-project/sglang/pull/54761) `[Perf] [AMD] qsa: Reuse dynamic FP8 input across attention and indexer projections` | perf,quant,rocm | main | - |
| - | [#54762](https://github.com/sgl-project/sglang/pull/54762) `[Fix] http_server: Answer 400 for an unknown reasoning_parser on /separate_reasoning` | bug | ? | - |
| - | [#54763](https://github.com/sgl-project/sglang/pull/54763) `[Fix] gpt-oss: Honor stream_reasoning=False in the harmony reasoning detector` | bug | ? | - |
| - | [#54764](https://github.com/sgl-project/sglang/pull/54764) `[Fix] responses: Drop the literal "None" from preprocessing error messages` | bug | ? | - |
| - | [#54765](https://github.com/sgl-project/sglang/pull/54765) `[Fix] [NVIDIA] server_args: Skip BF16-only trtllm MoE/MLA defaults for float16 models on SM100` | bug,nvidia | ? | - |
| - | [#54766](https://github.com/sgl-project/sglang/pull/54766) `[Fix] moe: Reject --dtype float16 with DeepEP at startup` | bug,nvidia | ? | - |
| - | [#54767](https://github.com/sgl-project/sglang/pull/54767) `[Fix] [NVIDIA] attention: Keep fp8_e5m2 KV cache off trtllm_mha on SM100` | bug,nvidia,perf,quant | ? | - |
| - | [#54768](https://github.com/sgl-project/sglang/pull/54768) `[Fix] [NVIDIA] attention: Reject FA4 prefill over an FP8 KV cache on SM100` | bug,nvidia,perf,quant | ? | - |
| - | [#54769](https://github.com/sgl-project/sglang/pull/54769) `[Fix] [NVIDIA] quant: Run W8A8 int8 linears on Triton where CUTLASS has no dispatch (SM100/SM120)` | bug,nvidia,perf,quant,rocm | ? | - |
| - | [#54770](https://github.com/sgl-project/sglang/pull/54770) `[Fix] mamba: Default the conv-state dtype to float16 for float16 models` | bug | ? | - |
| - | [#54771](https://github.com/sgl-project/sglang/pull/54771) `[Fix] [NVIDIA] gpt-oss: Default to triton attention for tree speculative drafts on SM100` | bug,nvidia,rocm | ? | - |
| - | [#54772](https://github.com/sgl-project/sglang/issues/54772) `[Bug] NVFP4KVQuantizeUtil SM90 fallback fails in both quantize and dequantize` | nvidia,quant | ? | - |
| - | [#54773](https://github.com/sgl-project/sglang/pull/54773) `[Fix] quantization: Reshape NVFP4 block scales in the SM90 dequantize fallback` | bug,nvidia,quant | ? | - |
| - | [#54774](https://github.com/sgl-project/sglang/pull/54774) `[Feat] multimodal: Limit decoded image pixels` |  | ? | - |
| - | [#54775](https://github.com/sgl-project/sglang/issues/54775) `[Bug] /separate_reasoning returns 500 for an unknown reasoning_parser` |  | ? | - |
| - | [#54777](https://github.com/sgl-project/sglang/pull/54777) `[Feat] attention: FlashInfer batch-invariant attention for deterministic inference` | nvidia | ? | - |
| - | [#54778](https://github.com/sgl-project/sglang/issues/54778) `[Bug] gpt-oss reasoning parser ignores stream_reasoning=False` |  | ? | - |
| - | [#54779](https://github.com/sgl-project/sglang/issues/54779) `[Bug] group_norm_silu_triton returns NaN and large precision error on constant/shifted finite float32 inputs d` | bug,risk | ? | - |
| - | [#54780](https://github.com/sgl-project/sglang/issues/54780) `[Feature] FP8 keys with FP4 values as a KV cache recipe` | perf,quant | ? | - |
| - | [#54781](https://github.com/sgl-project/sglang/issues/54781) `[Bug] /v1/responses preprocessing errors end with a literal "None"` |  | ? | - |
| - | [#54782](https://github.com/sgl-project/sglang/issues/54782) `[Bug] float16 models crash on SM100: model overrides default to BF16-only flashinfer_trtllm MoE / trtllm_mla` | bug,nvidia | ? | - |
| - | [#54783](https://github.com/sgl-project/sglang/issues/54783) `[Bug] --moe-a2a-backend deepep with --dtype float16 crashes after startup (all DeepEP modes)` | bug,nvidia | ? | - |
| - | [#54784](https://github.com/sgl-project/sglang/pull/54784) `[Refactor] mamba: Factor MambaMixer2's convolution and scan out of forward` |  | ? | - |
| - | [#54785](https://github.com/sgl-project/sglang/pull/54785) `[Refactor] attention: Find a KV-sharded pool by the interface the backends use` |  | ? | - |
| - | [#54787](https://github.com/sgl-project/sglang/pull/54787) `[Feat] model/ergo: Add explicit all-reduce EP, BF16 router GEMM, and breakable prefill CUDA graphs` | nvidia,perf | ? | - |
| - | [#54788](https://github.com/sgl-project/sglang/pull/54788) `[Feat] model/ergo: Add host-backed routed experts for single-node serving` | perf | ? | - |
| - | [#54789](https://github.com/sgl-project/sglang/pull/54789) `[Feat] model/ergo: Add FlashInfer MXFP4 non-gated ReLU2 MoE runner and offline quantizer` | nvidia,perf,quant | ? | - |
| - | [#54790](https://github.com/sgl-project/sglang/pull/54790) `[Feat] [AMD] model/ergo: Run MXFP4 ReLU2 experts on AITER` | perf,quant,rocm | ? | - |
| - | [#54791](https://github.com/sgl-project/sglang/pull/54791) `[Fix] [Ascend] nemotron3-embed: support bidirectional encoder prefill on NPU` | bug | ? | - |
| - | [#54792](https://github.com/sgl-project/sglang/pull/54792) `[Feat] rust-server: serve a snapshot of the KV cache over gRPC` | infra,perf | ? | - |
| - | [#54793](https://github.com/sgl-project/sglang/pull/54793) `[Fix] [Intel] quant: Serve GPTQ and AWQ int4 MoE checkpoints on XPU` | bug,nvidia,quant | ? | - |
| - | [#54794](https://github.com/sgl-project/sglang/pull/54794) `[Feat] tracing: Stable span names and full rid` |  | ? | - |
| - | [#54795](https://github.com/sgl-project/sglang/pull/54795) `[Feat] tracing: Don't trace health checks` |  | ? | - |
| - | [#54796](https://github.com/sgl-project/sglang/pull/54796) `[Feat] tracing: Optionally trace only the first rank of each attention TP/CP group` |  | ? | - |
| - | [#54797](https://github.com/sgl-project/sglang/pull/54797) `[Fix] tracing: Generate 128-bit trace IDs from the OS entropy pool` | bug | ? | - |
| - | [#54798](https://github.com/sgl-project/sglang/issues/54798) `[Feat] rust-server: KV cache events, publishing, and snapshots` | perf | ? | - |
| - | [#54799](https://github.com/sgl-project/sglang/pull/54799) `[Perf] [NVIDIA] attention: Three pipeline stages for the grouped Triton decode on SM86` | nvidia,perf,rocm | ? | - |
| - | [#54801](https://github.com/sgl-project/sglang/issues/54801) `[Bug] Pi0.5 LIBERO: server runs chunk_size 50 from lerobot/pi05_libero_base, openpi's pi05_libero uses action_` |  | ? | - |
| - | [#54802](https://github.com/sgl-project/sglang/pull/54802) `[Feat] benchmark: Add a closed-loop LIBERO eval for Pi0.5` | perf | ? | - |
| - | [#54805](https://github.com/sgl-project/sglang/pull/54805) `[Fix] weight_checker: Skip MRotaryEmbedding's axis_map buffer` | bug | ? | - |
| - | [#54806](https://github.com/sgl-project/sglang/pull/54806) `[Feat] Add FlashInfer Prims-TS MoE backend for Amazon Ergo` | nvidia,perf | ? | - |
| - | [#54807](https://github.com/sgl-project/sglang/pull/54807) `[Feat] Enable guarded Prims-TS attention and probability kernels for Ergo` | nvidia,perf | ? | - |
| - | [#54808](https://github.com/sgl-project/sglang/pull/54808) `[Feat] Enable guarded Ergo fused kernels and bounded token caching` | nvidia,perf,quant | ? | - |
| - | [#54809](https://github.com/sgl-project/sglang/issues/54809) `[Bug] --kv-cache-dtype fp8_e5m2 crashes at startup on B200 (default trtllm_mha has no E5M2 kernels)` | bug,nvidia,perf,quant | ? | - |
| - | [#54810](https://github.com/sgl-project/sglang/pull/54810) `[Fix] sampling: Handle all-empty grammar rows` | bug | ? | - |
| - | [#54811](https://github.com/sgl-project/sglang/issues/54811) `[Bug] FA4 prefill with an FP8 KV cache crashes on B200 (BF16 Q vs FP8 K)` | bug,nvidia,perf,quant | ? | - |
| - | [#54813](https://github.com/sgl-project/sglang/issues/54813) `[Bug] W8A8 int8 models fail on B200: no implemented int8_scaled_mm for SM100/SM120` | nvidia,quant | ? | - |
| P1 | [#54815](https://github.com/sgl-project/sglang/pull/54815) `[Fix] disaggregation: Deduplicate replicated DSA and DSA_TAIL mooncake transfers across heterogeneous attn_tp` | bug | main | - |
| - | [#54816](https://github.com/sgl-project/sglang/pull/54816) `[Perf] disaggregation: Add opt-in seedless EAGLE draft CUDA graph and non-blocking PD decode admission` | nvidia,perf | ? | - |
| - | [#54817](https://github.com/sgl-project/sglang/pull/54817) `[Fix] autotune: Enable CUDA-graph timing for FlashInfer SwapAB cold-L2 tuning` | bug,nvidia,perf | ? | - |
| - | [#54818](https://github.com/sgl-project/sglang/issues/54818) `[Bug] float16 hybrid (mamba/GDN) models crash at the first prefill: conv-state pool is always bfloat16` | bug | ? | - |
| - | [#54819](https://github.com/sgl-project/sglang/pull/54819) `[Perf] sm103: Add opt-in KDA ReplaySSM fold, dual-half EH RMSNorm, NextN draft-extend row-select, and H=4096 B` | nvidia,perf | ? | - |
| - | [#54820](https://github.com/sgl-project/sglang/pull/54820) `[Docs] cookbook: Add GB300 NVFP4 Pure-FP8-KV aggregated and disaggregated recipes for GLM-5.3-Flash` | nvidia,quant | ? | - |
| - | [#54821](https://github.com/sgl-project/sglang/pull/54821) `[Fix] qwen3_5: Warn on unknown vision and non-GPTQ bias weights in load_weights` | bug,quant | ? | - |
| - | [#54823](https://github.com/sgl-project/sglang/pull/54823) `[Fix] hicache: Recreate evicted files on backup retry` | bug | ? | - |
| - | [#54824](https://github.com/sgl-project/sglang/issues/54824) `[Bug] gpt-oss with --speculative-algorithm NGRAM is rejected at startup on B200` | nvidia | ? | - |
| - | [#54825](https://github.com/sgl-project/sglang/pull/54825) `[Refactor] schedule_batch: Derive execution device from KV storage` |  | ? | - |
| - | [#54826](https://github.com/sgl-project/sglang/pull/54826) `[Perf] [Intel] quant: Run GPTQ/AWQ int4 MoE experts on sgl-kernel-xpu` | nvidia,perf,quant | ? | - |
| - | [#54827](https://github.com/sgl-project/sglang/pull/54827) `[Perf] kda-dwdp: Shard Kimi-K3 MLA, latent projections, and MoE gate` | infra,perf | ? | - |
| - | [#54829](https://github.com/sgl-project/sglang/pull/54829) `[Perf] routed-experts: Add an opt-in zstd payload for returned routed experts` | perf | ? | - |
| - | [#54830](https://github.com/sgl-project/sglang/pull/54830) `[Fix] scheduler: Keep prefill-only batches out of decode` | bug | ? | - |
| - | [#54831](https://github.com/sgl-project/sglang/pull/54831) `[Doc] cookbook: Reorganize sidebar and add interactive model directory` |  | ? | - |
| - | [#54832](https://github.com/sgl-project/sglang/pull/54832) `[Feat] scheduler: Support copy workers for embedding results` |  | ? | - |
| - | [#54836](https://github.com/sgl-project/sglang/pull/54836) `fix: stabilize group_norm_silu variance on shifted inputs` | bug | ? | - |
| - | [#54838](https://github.com/sgl-project/sglang/pull/54838) `[Fix] diffusion: Track requests pending in ZMQ transport with diffusion_num_transport_reqs` | bug,perf | ? | - |
| - | [#54840](https://github.com/sgl-project/sglang/pull/54840) `[Feat] flashinfer-autotune: Use the per-rank managed v2 stores under DP attention` | infra,nvidia,perf | ? | - |
| - | [#54841](https://github.com/sgl-project/sglang/pull/54841) `[perf] get profiling for npu (not plan to merge)` | perf | ? | - |
| - | [#54842](https://github.com/sgl-project/sglang/pull/54842) `[CI] pr-gate: Check every run in the rate-limit window instead of assuming the sixth passed` | infra | ? | - |
| - | [#54843](https://github.com/sgl-project/sglang/pull/54843) `[Fix] dflash: Add a dflash-draft TP sync site for the drafted block` | bug,infra | ? | - |
| P0 | [#54844](https://github.com/sgl-project/sglang/pull/54844) `[Perf] [AMD] dsv4: aiter MegaMoEv2 fused routes and ROCm router gate for V4.1 DEP on HIP` | infra,perf,rocm | main | - |
| P1 | [#54846](https://github.com/sgl-project/sglang/pull/54846) `[Perf] [AMD] kimi-k3.1: Add gfx950 FlyDSL kernels for the decode router and sparse MLA` | perf,rocm | main | - |
| - | [#54847](https://github.com/sgl-project/sglang/pull/54847) `[Doc] blogs: Sync LMSYS SGLang blog cards` |  | ? | - |
| P0 | [#54848](https://github.com/sgl-project/sglang/pull/54848) `[Perf] [AMD] dsa: Skip redundant dual-graph capture on verify/DCP and remove D2H sync in DsaGraphVariants.sele` | perf,rocm | main | - |
| - | [#54850](https://github.com/sgl-project/sglang/issues/54850) `[Bug] `--encoder-only` on a multimodal model crashes with `IndexError: list index out of range` while initiali` | bug,rocm | ? | - |
| - | [#54851](https://github.com/sgl-project/sglang/issues/54851) `[Bug] `--attention-backend flashmla` on a non-MLA model crashes with `'ModelConfig' object has no attribute 'k` | bug,nvidia | ? | - |
| - | [#54852](https://github.com/sgl-project/sglang/issues/54852) `[Bug] Invalid `--log-level` raises `AttributeError: module 'logging' has no attribute ...` instead of a valida` |  | ? | - |
| - | [#54853](https://github.com/sgl-project/sglang/pull/54853) `[Perf] [NVIDIA] qwen3: Enable fused QK norm and RoPE by default on Hopper` | nvidia,perf | ? | - |
| - | [#54854](https://github.com/sgl-project/sglang/issues/54854) `[Bug] EAGLE/EAGLE3 speculative decoding on OPT crashes: `'OPTModel' object has no attribute 'embed_tokens'`` | bug | ? | - |
| - | [#54855](https://github.com/sgl-project/sglang/issues/54855) `[Bug]  EAGLE/NEXTN with omitted `--speculative-eagle-topk` crashes: `'>' not supported between instances of 'N` | bug | ? | - |
| - | [#54856](https://github.com/sgl-project/sglang/pull/54856) `[Fix] [NVIDIA] attention: Size the eager Triton MLA decode scratch by batch` | bug,nvidia,rocm | ? | - |
| - | [#54857](https://github.com/sgl-project/sglang/issues/54857) `[Bug] Triton attention on MLA models OOMs at startup on B200 (attn_logits sized by 256 KV splits x max_running` | nvidia,rocm | ? | - |
| - | [#54858](https://github.com/sgl-project/sglang/pull/54858) `[Doc] cookbook: Use marlin MoE runner for Qwen3.6-35B-A3B NVFP4 on RTX Spark` | quant | ? | - |
| - | [#54859](https://github.com/sgl-project/sglang/pull/54859) `[Fix] float32: Serve --dtype float32 on CUDA without fp16/bf16-only kernels` | bug,nvidia,perf | ? | - |
| - | [#54860](https://github.com/sgl-project/sglang/issues/54860) `[Bug] --dtype float32 fails at startup on B200: rmsnorm / qknorm kernels have no float32 path` | nvidia,perf | ? | - |
| - | [#54862](https://github.com/sgl-project/sglang/pull/54862) `[Fix] logging: Raise ValueError for an invalid --log-level` | bug | ? | - |
| - | [#54863](https://github.com/sgl-project/sglang/pull/54863) `[Test] [Ascend] unit/npu: Add unit tests for sparsity-driven KV offload` | infra | ? | - |
| - | [#54864](https://github.com/sgl-project/sglang/pull/54864) `[Fix] speculative: Default EAGLE topk to 1 when only the step count is set` | bug | ? | - |
| - | [#54865](https://github.com/sgl-project/sglang/pull/54865) `[CI] diffusion: Restore the SGLANG_DIFFUSION_CI_HF_TOKEN fallback (revert #54243)` | infra,perf,rocm | ? | - |
| - | [#54866](https://github.com/sgl-project/sglang/pull/54866) `[Perf] kda: Optimize SM107 MTP decode verify and ReplaySSM fold` | nvidia,perf | ? | - |
| - | [#54867](https://github.com/sgl-project/sglang/issues/54867) `[Bug]  `--kv-canary` on hybrid linear-attention models crashes: no attacher registered for `HybridLinearKVPool` | bug | ? | - |
| - | [#54869](https://github.com/sgl-project/sglang/pull/54869) `[Fix] openai: Let gpt-oss forced tool calls follow the analysis channel` | bug | ? | - |
| - | [#54870](https://github.com/sgl-project/sglang/pull/54870) `[Fix] comfyui: Respect linked model names during workflow conversion` | bug,infra,perf | ? | - |
| - | [#54871](https://github.com/sgl-project/sglang/pull/54871) `[Fix] attention: Reject flashmla backend for non-MLA models with a clear error` | bug,nvidia | ? | - |
| - | [#54872](https://github.com/sgl-project/sglang/pull/54872) `[Perf] multimodal: [sglang-miles] Let a token-space serving spec declare its processor worker count, 8 for Dee` | perf | ? | - |
| - | [#54874](https://github.com/sgl-project/sglang/pull/54874) `[Doc] tuning: Document prefill delayer flags and shared-prefix benchmarks` | perf | ? | - |
| - | [#54875](https://github.com/sgl-project/sglang/pull/54875) `[Test] [Ascend] unit/npu: Add unit tests for DeepSeek-V2 MLA module` | infra | ? | - |
| P1 | [#54877](https://github.com/sgl-project/sglang/pull/54877) `[Perf] [AMD] minimax-m3/verify-score: Speed up the NVFP4 verify index scorer on gfx950 (Hyperloom)` | infra,nvidia,perf,quant,rocm | main | - |
| - | [#54878](https://github.com/sgl-project/sglang/pull/54878) `[Doc] [AMD] cookbook: Add the GLM-5.3 MI355X MXFP4 AgentX deployment (Hyperloom)` | quant,rocm | ? | - |
| P1 | [#54879](https://github.com/sgl-project/sglang/pull/54879) `[Perf] [AMD] dsa: Kimi-K3.1 c1/c4 DSA decode fusions on gfx950` | perf,quant,rocm | main | - |
| - | [#54880](https://github.com/sgl-project/sglang/pull/54880) `[Doc] [NPU] docs: Add FAQ entries for libhccl import failure and missing python3-dev headers` |  | ? | - |
| - | [#54881](https://github.com/sgl-project/sglang/pull/54881) `[Fix] openai: Accept data_parallel_rank as routed_dp_rank in OpenAI-compatible requests (Hyperloom)` | bug,infra | ? | - |
| - | [#54882](https://github.com/sgl-project/sglang/pull/54882) `[Feat] hicache: Stream oversized buffer_only storage restores in chunks` | perf | ? | - |
| - | [#54883](https://github.com/sgl-project/sglang/pull/54883) `[Fix] scheduler: Preserve HRRN aging under in-batch prefix dedup and align dedup threshold to cache reuse unit` | bug,perf | ? | - |
| - | [#54884](https://github.com/sgl-project/sglang/pull/54884) `[Fix] scheduler: Match prefix cache on waiting-queue enqueue for accurate /v1/loads` | bug,perf | ? | - |
| - | [#54885](https://github.com/sgl-project/sglang/pull/54885) `[Feat] kda: support a bf16 recurrent state in fused decode` | perf | ? | - |
| - | [#54886](https://github.com/sgl-project/sglang/pull/54886) `[Feat] startup: Add a checkpoint stop point before the imports that open the GPU driver` |  | ? | - |
| - | [#54888](https://github.com/sgl-project/sglang/pull/54888) `[Fix] kernel: Use int64 offset arithmetic in fused_qknorm_rope` | bug,perf | ? | - |
| - | [#54889](https://github.com/sgl-project/sglang/pull/54889) `[Test] [Ascend] unit/npu: Add unit tests for DSV4 allocator, hooks and req pool` |  | ? | - |
| - | [#54890](https://github.com/sgl-project/sglang/pull/54890) `[Perf] pd: Non-blocking default prebuilt decode admission and drop dead out_cache_loc` | perf | ? | - |
| - | [#54891](https://github.com/sgl-project/sglang/pull/54891) `[Perf] pd: Async pinned EAGLE/MTP draft D2H and _DeviceRows state handoff in disagg prefill` | infra,perf | ? | - |
| - | [#54894](https://github.com/sgl-project/sglang/pull/54894) `[Feat] attention: Add per-row INT8 recurrent state quantization for GDN` | perf,quant | ? | - |
| - | [#54896](https://github.com/sgl-project/sglang/pull/54896) `[Fix] numa: Preserve CPU capacity during automatic binding` | bug | ? | - |
| - | [#54897](https://github.com/sgl-project/sglang/pull/54897) `[Test] [Ascend] unit/npu: Add unit tests for DSV4 memory pool` | infra | ? | - |
| - | [#54898](https://github.com/sgl-project/sglang/pull/54898) `[Fix] kv-canary: Support HybridLinearKVPool` | bug | ? | - |
| - | [#54899](https://github.com/sgl-project/sglang/pull/54899) `[Perf] [Intel] cpu/decode: Plan MLA decode head blocks and thread ranges` | perf | ? | - |
| - | [#54900](https://github.com/sgl-project/sglang/issues/54900) `[Bug] Xing4_0 drops JSON tool calls when argument text contains <param_key>` |  | ? | - |
| - | [#54901](https://github.com/sgl-project/sglang/pull/54901) `[Test] [Ascend] unit/npu: Add unit tests for C128 sidecar component` | infra | ? | - |
| - | [#54902](https://github.com/sgl-project/sglang/pull/54902) `[Fix] xing4_0: Preserve literal parameter tags in JSON tool arguments` | bug | ? | - |
| P1 | [#54904](https://github.com/sgl-project/sglang/issues/54904) `PyTorch sampler: use the `torch.topk(max_top_k)` shortcut when capturing the sampling mask` |  | ? | - |
| - | [#54905](https://github.com/sgl-project/sglang/pull/54905) `[Perf] [NVIDIA] qwen: Add opt-in Hopper 27B packed prefill` | nvidia,perf | ? | - |
| - | [#54906](https://github.com/sgl-project/sglang/pull/54906) `[Fix] server_args: Preserve explicit schedule_conservativeness under DP attention` | bug | ? | - |
| - | [#54907](https://github.com/sgl-project/sglang/pull/54907) `[Feat] [Ascend] attention: support --prefill-only-disable-kv-cache on NPU` | perf | ? | - |
| - | [#54910](https://github.com/sgl-project/sglang/issues/54910) `[Bug] Inkling2 on GB10 (sm_121): FA4 extend fails with CUDA_LAUNCH_INVALID_CONFIG after a long cached prefix` | nvidia | ? | - |
| - | [#54911](https://github.com/sgl-project/sglang/pull/54911) `[Perf] cutedsl_mla: native-row Rubin MTP kernel for DCP verify on SM107` | nvidia,perf | ? | - |
| - | [#54912](https://github.com/sgl-project/sglang/pull/54912) `[Doc] [AMD] cookbook: Document per-concurrency Muse Spark Open MI355X launches for InferenceX AgentX (Hyperloo` | rocm | ? | - |
| - | [#54913](https://github.com/sgl-project/sglang/pull/54913) `[Perf] [NPU] attention: Capture DeepSeek V4.1 DSpark verify metadata in NPUGraph` | infra,perf | ? | - |
| - | [#54915](https://github.com/sgl-project/sglang/pull/54915) `[Fix] scheduler: Preserve conservative new_token_ratio on retract and cache reset` | bug,perf | ? | - |
| - | [#54916](https://github.com/sgl-project/sglang/pull/54916) `[Feat] mem_cache: KVCR direct linker for the unified cache` | perf | ? | - |
| - | [#54917](https://github.com/sgl-project/sglang/pull/54917) `[Feat] [Intel] GLM-5.3-Flash: [2/N] Support sigmoid activation in fused_rmsnorm_gated_cpu` | infra,perf | ? | - |
| P1 | [#54918](https://github.com/sgl-project/sglang/pull/54918) `[Fix] kernels/marlin: Use GPU-scope release store to unlock Split-K atomic-add slices` | bug,infra,perf,quant | main | - |
| P1 | [#54920](https://github.com/sgl-project/sglang/pull/54920) `[Perf] [AMD] muse-spark/verify-attn: Make the balanced split-KV verify threshold configurable (Hyperloom)` | infra,perf,rocm | main | - |
| P1 | [#54921](https://github.com/sgl-project/sglang/pull/54921) `[Perf] [AMD] muse-spark/moe: Pick faster routed-expert MoE tiles for EP4 verify and BF16 prefill on gfx950 (Hy` | infra,perf,rocm | main | - |
| - | [#54922](https://github.com/sgl-project/sglang/pull/54922) `[Fix] [XPU] vision: Use the encoder's host max_seqlen in Intel XPU attention` | bug,nvidia | ? | - |
| - | [#54923](https://github.com/sgl-project/sglang/pull/54923) `[Perf] scheduler: Skip prompt copies when ranking the waiting queue` | perf | ? | - |
| - | [#54926](https://github.com/sgl-project/sglang/issues/54926) `[Bug] Streaming with stop_regex emits part of the stop sequence before the match completes` |  | ? | - |
| - | [#54928](https://github.com/sgl-project/sglang/issues/54928) `[Bug][NPU] logprob_processor selects CUDA-only paths on Ascend because Tensor.is_cuda is aliased to NPU` | nvidia | ? | - |
| - | [#54929](https://github.com/sgl-project/sglang/pull/54929) `[Fix] scheduler: Hold back partial literal stop regex matches` | bug | ? | - |
| - | [#54930](https://github.com/sgl-project/sglang/pull/54930) `[Feat] [XPU] moe: Add IntelXpuRunnerCore and enable ModelOpt FP8 & CompressedTensors MXFP8 MoE` | nvidia,quant | ? | - |
| - | [#54931](https://github.com/sgl-project/sglang/pull/54931) `[Fix] multimodal: Preserve literal <image> text in tokenized Qwen VL prompts` | bug | ? | - |
| - | [#54932](https://github.com/sgl-project/sglang/pull/54932) `[Feat] [Ascend] attention: Add --prefill-only-disable-kv-cache support` | perf | ? | - |
| - | [#54933](https://github.com/sgl-project/sglang/pull/54933) `[Fix] function_call: Parse multiline JSON strings in object/array tool parameters` | bug | ? | - |
| - | [#54934](https://github.com/sgl-project/sglang/pull/54934) `[Feat] [NVIDIA] megamoe: Support fused FP8 x MXFP4 on Hopper` | nvidia,perf,quant | ? | - |
| - | [#54935](https://github.com/sgl-project/sglang/pull/54935) `[Fix] function_call: Avoid logging raw tool-call payloads at INFO/WARNING level` | bug | ? | - |
| P0 | [#54936](https://github.com/sgl-project/sglang/pull/54936) `[Fix] mem_cache: Prevent float16 scale underflow and overflow in Int8CheckpointStore` | bug,quant,risk | main | - |
| - | [#54937](https://github.com/sgl-project/sglang/pull/54937) `[Fix] model_executor: Preserve zero-row hybrid DP idle batches` | bug | ? | - |
| - | [#54938](https://github.com/sgl-project/sglang/pull/54938) `[Fix] attention: Enable GLM-5.3 Flash sparse MLA on SM120` | bug,nvidia,perf | ? | - |
| - | [#54939](https://github.com/sgl-project/sglang/pull/54939) `[Feat] scheduler: Share prefill passes with a prompt prefilled in chunks under any schedule policy` |  | ? | - |
| - | [#54941](https://github.com/sgl-project/sglang/pull/54941) `[Test] [Ascend] unit/npu: Add unit tests for MemCache store, keys and meta service` | infra | ? | - |
| - | [#54943](https://github.com/sgl-project/sglang/pull/54943) `[Feat] moe: Add FlashInfer RDMA dispatcher for NVFP4` | nvidia,quant | ? | - |
| - | [#54944](https://github.com/sgl-project/sglang/pull/54944) `[Fix] [NPU] logprob: Select CUDA paths by device type instead of is_cuda` | bug,nvidia | ? | - |
| - | [#54946](https://github.com/sgl-project/sglang/pull/54946) `[Test] [Ascend] unit/npu: Add unit tests for MemCache dataplane and host memory` |  | ? | - |
| - | [#54948](https://github.com/sgl-project/sglang/pull/54948) `[Fix] qwen4_exp: Drop pending PLE prefetches when a forward aborts` | bug,infra | ? | - |
| - | [#54949](https://github.com/sgl-project/sglang/pull/54949) `[Feat] scheduler: Small class and age caps for shortest-prefill-first` |  | ? | - |
| - | [#54950](https://github.com/sgl-project/sglang/pull/54950) `[Feat] [Intel] GLM-5.3-Flash: [3/N] Add silu_and_mul_clamp` | infra,perf,quant | ? | - |
| - | [#54951](https://github.com/sgl-project/sglang/pull/54951) `[Perf] [NVIDIA] deepseek_v4: Add mHC/RMSNorm PDL triggers and skip redundant MegaMoE fork` | nvidia,perf | ? | - |
| - | [#54952](https://github.com/sgl-project/sglang/pull/54952) `[Perf] dspark: Remove dead draft_cache_loc strided copy` | infra,perf | ? | - |
| - | [#54953](https://github.com/sgl-project/sglang/pull/54953) `[Refactor] [AMD] kda: Use the native SGLang JIT loader on gfx950` | infra,perf,rocm | ? | - |
| - | [#54956](https://github.com/sgl-project/sglang/pull/54956) `[Feat] [AMD] weight-cache: Add HIP VMM support to vmm_fd` | infra,perf,quant,rocm | ? | - |
| - | [#54957](https://github.com/sgl-project/sglang/pull/54957) `[Test] [Ascend] unit/npu: Add unit tests for MoE activation, quant, matmul and dispatcher helpers` | quant | ? | - |
| - | [#54958](https://github.com/sgl-project/sglang/pull/54958) `[Fix] mooncake: Match PD transfer metrics to the request window` | bug | ? | - |
| - | [#54959](https://github.com/sgl-project/sglang/pull/54959) `[Test] [Ascend] unit/npu: Add unit tests for MoE runner, FuseEP and TopK` | perf | ? | - |
| - | [#54960](https://github.com/sgl-project/sglang/issues/54960) `[Feature] Experimental Ascend 310P backend support` |  | ? | - |
| P0 | [#54962](https://github.com/sgl-project/sglang/pull/54962) `[Perf] [AMD] quantization: Choose per weight shape which MXFP8 dense GEMMs use the preshuffled AITER kernel on` | infra,perf,quant,rocm | main | - |
| - | [#54963](https://github.com/sgl-project/sglang/pull/54963) `[Test] [Ascend] unit/npu: Add unit tests for quantization kernels, utils and MXFP4 configs` | perf,quant | ? | - |
| P1 | [#54964](https://github.com/sgl-project/sglang/pull/54964) `[Perf] [NVIDIA] minimax-m3: Serve attention TP4 with the SM90 FP8-KV sparse kernels` | nvidia,perf,quant | main | - |
| - | [#54965](https://github.com/sgl-project/sglang/pull/54965) `[Feat] [XPU] SD: Rejection sampling support for XPU` | nvidia,perf | ? | - |
| - | [#54966](https://github.com/sgl-project/sglang/pull/54966) `[Feat] [Intel] Weight Cache Daemon support for Intel XPU` | nvidia,perf | ? | - |
| - | [#54968](https://github.com/sgl-project/sglang/pull/54968) `[Fix] scheduler: Stop rejected prefill estimates from latching the DP prefill delayer (Hyperloom)` | bug,infra | ? | - |
| - | [#54969](https://github.com/sgl-project/sglang/pull/54969) `[Test] [Ascend] unit/npu: Add unit tests for NPU linear quantization methods` | quant | ? | - |
| - | [#54970](https://github.com/sgl-project/sglang/pull/54970) `[Feat] [NPU] glm5.3flash: Support PP with PD prefill CP` |  | ? | - |
| - | [#54971](https://github.com/sgl-project/sglang/pull/54971) `[Feat] [Intel] attention: Long-context decode context parallelism for MLA on Intel XPU` | nvidia,perf | ? | - |
| - | [#54972](https://github.com/sgl-project/sglang/issues/54972) `[Bug] DeepSeek-V4 HiSparse rejects valid decode page allocations when C4 is full` |  | ? | - |
| - | [#54974](https://github.com/sgl-project/sglang/pull/54974) `[Fix] hisparse: Check logical and SWA capacity for DeepSeek-V4 decode` | bug | ? | - |
| - | [#54975](https://github.com/sgl-project/sglang/pull/54975) `[Test] [Ascend] unit/npu: Add unit tests for MXFP4 MoE quantization methods` | quant | ? | - |
| P0 | [#54976](https://github.com/sgl-project/sglang/pull/54976) `[Fix] kernels: Use real row strides and int64 indexing in apply_token_bitmask_inplace_triton` | bug,perf | main | - |
| - | [#54978](https://github.com/sgl-project/sglang/pull/54978) `[Test] [Ascend] unit/npu: Add unit tests for int4, int8, unquant and MXFP8 MoE methods` | quant | ? | - |
| - | [#54979](https://github.com/sgl-project/sglang/issues/54979) `[CI] [AMD] Runner maintenance switch for PR Test (AMD)` | infra,rocm | ? | - |
| - | [#54980](https://github.com/sgl-project/sglang/pull/54980) `[Doc] [Intel] cookbook: add validated Xeon recipes for 10 autoregressive and VLA models` | infra,nvidia | ? | - |
| - | [#54981](https://github.com/sgl-project/sglang/pull/54981) `[Fix] parser: Keep DeepSeek output when a length finish splits UTF-8` | bug | ? | - |
| - | [#54982](https://github.com/sgl-project/sglang/pull/54982) `[Test] [Ascend] unit/npu: Add unit tests for NPU VLM processor patches` |  | ? | - |
| - | [#54983](https://github.com/sgl-project/sglang/pull/54983) `[Perf] [AMD] gemm/smallm-fp8: Add MiniMax-M3.1 TP4 shapes to the gfx950 small-M FP8 GEMM (Hyperloom)` | infra,perf,quant,rocm | ? | - |
| P1 | [#54984](https://github.com/sgl-project/sglang/pull/54984) `[Fix] deepseek: residual corruption from MoE output buffer reuse in decoder layers` | bug,risk | main | - |
| - | [#54985](https://github.com/sgl-project/sglang/pull/54985) `[Test] [Ascend] unit/npu: Add unit tests for DSV4 RoPE, batch-invariant ops, LoRA and platform` |  | ? | - |
| - | [#54986](https://github.com/sgl-project/sglang/pull/54986) `[CI] [AMD] pr-test: Fail jobs on runner labels in maintenance instead of queueing` | infra,rocm | ? | - |
| - | [#54988](https://github.com/sgl-project/sglang/pull/54988) `[Feat] scheduler: Add --schedule-policy peek-lpm, lpm's order from a radix tree of the waiting queue` | infra,perf | ? | - |
| - | [#54989](https://github.com/sgl-project/sglang/pull/54989) `[Fix] mamba: Preserve prompt-tail checkpoints after prefix forks` | bug,infra,perf | ? | - |
| - | [#54990](https://github.com/sgl-project/sglang/pull/54990) `[Test] [Ascend] unit/npu: Add unit tests for DCP, CMO, extra ops loader and misc helpers` |  | ? | - |
| - | [#54991](https://github.com/sgl-project/sglang/pull/54991) `[Fix] model-loader: Probe DeepSeek-V4 routed-expert dtype via RunAI remote header` | bug | ? | - |
| - | [#54992](https://github.com/sgl-project/sglang/pull/54992) `[Test] [Ascend] unit/npu: Add unit tests for NPU KV allocator and MLA pool branches/CPU copy` |  | ? | - |
| - | [#54993](https://github.com/sgl-project/sglang/pull/54993) `[Test] [Ascend] unit/npu: Add unit tests for NPU MHA and MLA/DSA memory pools` |  | ? | - |
| - | [#54996](https://github.com/sgl-project/sglang/pull/54996) `[Test] [Ascend] unit/npu: Add unit tests for layer-sharded NPU MLA KV pool` |  | ? | - |
| - | [#54999](https://github.com/sgl-project/sglang/pull/54999) `[Test] [Ascend] unit/npu: Add unit tests for NPU hardware backend utilities` |  | ? | - |
| - | [#55000](https://github.com/sgl-project/sglang/pull/55000) `[Feat] pd: Add a Mooncake worker pair warmup probe` |  | ? | - |
| - | [#55001](https://github.com/sgl-project/sglang/pull/55001) `[Perf] model_loader: Stream CPU-offloaded tensors directly on CPU in RunaiModelStreamerLoader` | perf | ? | - |
| - | [#55002](https://github.com/sgl-project/sglang/pull/55002) `[Feat] mem_cache: Support pure full-attention models in Unified Memory` |  | ? | - |
| - | [#55003](https://github.com/sgl-project/sglang/pull/55003) `[Test] [Ascend] unit/npu: Add unit tests for NPU EPLB expert migration` |  | ? | - |
| - | [#55004](https://github.com/sgl-project/sglang/pull/55004) `[Fix] http_server: Warm DeepSeek-V4.1 images with CUDA encoder replay` | bug,nvidia | ? | - |
| - | [#55005](https://github.com/sgl-project/sglang/pull/55005) `[Perf] nemotron3-embed: Reduce equal-length requests independently in FP32` | perf | ? | - |
| - | [#55006](https://github.com/sgl-project/sglang/pull/55006) `[Fix] processor: Dump Kimi-K3's tool tags as xgrammar 0.2.9 does` | bug,infra | ? | - |
| - | [#55007](https://github.com/sgl-project/sglang/pull/55007) `[Fix] processor: Read parallel_tool_calls as pydantic's lax bool` | bug,infra | ? | - |
| - | [#55008](https://github.com/sgl-project/sglang/pull/55008) `[Test] [Ascend] unit/npu: Add unit tests for Ascend GDN and hybrid linear attention backends` |  | ? | - |
| - | [#55009](https://github.com/sgl-project/sglang/pull/55009) `[Feat] processor: Lower Kimi-K3's forced tool calls beside output constraints` | infra | ? | - |
| - | [#55010](https://github.com/sgl-project/sglang/pull/55010) `[Fix] processor: Leave tool schemas _validate_request rewrites or refuses to the engine` | bug,infra,perf | ? | - |
| - | [#55011](https://github.com/sgl-project/sglang/pull/55011) `[Feat] processor: Lower strict tools under Kimi-K3's tool parser` | infra | ? | - |
| - | [#55012](https://github.com/sgl-project/sglang/pull/55012) `[Feat] processor: Lower Qwen3-Coder's forced tool calls and strict tools` | infra | ? | - |
| P0 | [#55013](https://github.com/sgl-project/sglang/pull/55013) `[Perf] [AMD] inkling2: re-tile the prefill expert GEMM for gfx942` | perf,rocm | main | - |
| - | [#55014](https://github.com/sgl-project/sglang/pull/55014) `[Test] [Ascend] unit/npu: Add unit tests for Ascend KDA linear attention backend and kernels` | perf | ? | - |
| - | [#55015](https://github.com/sgl-project/sglang/pull/55015) `[Fix] triton: Guard zero-layer v_head_dim queries and reject encoder_only in Engine` | bug,rocm | ? | - |
| - | [#55016](https://github.com/sgl-project/sglang/pull/55016) `[Fix] [MUSA] fp8: Cap Triton num_stages to prevent IMA on MUSA` | bug,perf,quant,rocm | ? | - |
| - | [#55017](https://github.com/sgl-project/sglang/pull/55017) `[Fix] [MUSA] scheduler: Enable overlap scheduler WAR barrier on MUSA` | bug,perf | ? | - |
| - | [#55018](https://github.com/sgl-project/sglang/pull/55018) `[Fix] speculative: Prune initial adaptive CUDA graph capture and skip zero-step draft_extend graph` | bug,nvidia | ? | - |
| - | [#55019](https://github.com/sgl-project/sglang/pull/55019) `[Fix] sparse-prefill: Release scratch storage before growth` | bug,infra | ? | - |
| - | [#55020](https://github.com/sgl-project/sglang/pull/55020) `[Fix] kda: Return a tensor from untracked FlashKDA extend` | bug | ? | - |
| - | [#55021](https://github.com/sgl-project/sglang/pull/55021) `[Fix] cuda-vmm: Preserve raw NVML fabric UUIDs` | bug,nvidia | ? | - |
| - | [#55022](https://github.com/sgl-project/sglang/pull/55022) `[Fix] engram: Mark the DP exchange lookup in prefill graphs so a sparse-DP step falls back to eager` | bug | ? | - |
| - | [#55023](https://github.com/sgl-project/sglang/issues/55023) `[Bug] sgl-router rejects thinking.display="updates" from Claude Code with HTTP 400` |  | ? | - |
| - | [#55024](https://github.com/sgl-project/sglang/issues/55024) `[Feature] Complete sgl-router gateway loopback mode over sglang.api.v1` |  | ? | - |
| - | [#55025](https://github.com/sgl-project/sglang/pull/55025) `[Perf] lm_head: Add NVLink subgroup vocab-parallel LM head` | perf | ? | - |
| P1 | [#55028](https://github.com/sgl-project/sglang/pull/55028) `[Perf] [NVIDIA] layernorm: Fuse RMSNorm with dynamic per-token FP8 quant` | nvidia,perf,quant | main | - |
| - | [#55029](https://github.com/sgl-project/sglang/pull/55029) `[Test] [Ascend] unit/npu: Add unit tests for Ascend DSA attention backend` |  | ? | - |
| - | [#55030](https://github.com/sgl-project/sglang/pull/55030) `[Test] [Ascend] unit/npu: Add unit tests for AscendAttnBackend forward paths` |  | ? | - |
| - | [#55031](https://github.com/sgl-project/sglang/pull/55031) `[Feat] DeepSeek-V4.1: Support non-contiguous layer ownership and shared KV budgeting` |  | ? | - |
| - | [#55032](https://github.com/sgl-project/sglang/pull/55032) `[Fix] gguf: List valid TP sizes when a GGUF expert can't split` | bug,quant | ? | - |
| - | [#55033](https://github.com/sgl-project/sglang/pull/55033) `[Test] [Ascend] unit/npu: Add unit tests for AscendAttnBackend methods and metadata` |  | ? | - |
| - | [#55034](https://github.com/sgl-project/sglang/pull/55034) `[Test] [Ascend] unit/npu: Add unit tests for DeepseekV4AscendAttnBackend CP and helpers` |  | ? | - |
| - | [#55035](https://github.com/sgl-project/sglang/pull/55035) `[Fix] dflash: Honor per-request sampling seeds` | bug | ? | - |
| - | [#55036](https://github.com/sgl-project/sglang/pull/55036) `[Test] [Ascend] unit/npu: Add unit tests for Ascend DSv4 C4 indexer mixin` |  | ? | - |
| - | [#55037](https://github.com/sgl-project/sglang/pull/55037) `[Fix] [CPU] kernel: Build and link the Arm CPU wheel with Clang` | bug,infra,perf | ? | - |
| - | [#55038](https://github.com/sgl-project/sglang/pull/55038) `[Fix] paged-experts: lower the prefill chunk at startup when a step would not fit` | bug | ? | - |
| - | [#55039](https://github.com/sgl-project/sglang/pull/55039) `[Fix] kv-events: Scope multimodal routing labels to the native cache salt` | bug,perf | ? | - |
| - | [#55041](https://github.com/sgl-project/sglang/pull/55041) `[Test] [Ascend] unit/npu: Add unit tests for DSv4 Ascend graph capture and replay` |  | ? | - |
| - | [#55042](https://github.com/sgl-project/sglang/pull/55042) `[Test] [Ascend] unit/npu: Add unit tests for Ascend DSv4 compressor helpers` |  | ? | - |
| - | [#55043](https://github.com/sgl-project/sglang/pull/55043) `[Feature] scheduler: Update chunked prefill size and prefill-decode interval through /set_internal_state` |  | ? | - |
| - | [#55044](https://github.com/sgl-project/sglang/pull/55044) `[Test] [Ascend] unit/npu: Add unit tests for Ascend DSv4.1 low-ratio helper` |  | ? | - |
| - | [#55045](https://github.com/sgl-project/sglang/pull/55045) `[Feat] DeepSeek-V4.1: Support interleaved layer layout and model loading` |  | ? | - |
| - | [#55046](https://github.com/sgl-project/sglang/pull/55046) `[Perf] [NVIDIA] gdn: tcgen05 ReplaySSM target verify for the compact bf16 ring` | infra,nvidia,perf | ? | - |
| - | [#55049](https://github.com/sgl-project/sglang/pull/55049) `[Perf] triton: Share decode CUDA graph scratch buffers across multi-step draft backends` | nvidia,perf,rocm | ? | - |
| - | [#55055](https://github.com/sgl-project/sglang/issues/55055) `[RFC] Share the API server and make routing policies optional` |  | ? | - |
| - | [#55056](https://github.com/sgl-project/sglang/issues/55056) `[Bug] Main server process initializes CUDA at import, so idle GPUs stay at boost clocks and CUDA_DISABLE_PERF_` | nvidia | ? | - |
| - | [#55057](https://github.com/sgl-project/sglang/pull/55057) `[Doc] [NVIDIA] docs: Document CUDA_DISABLE_PERF_BOOST for idle GPU power` | nvidia | ? | - |
| - | [#55058](https://github.com/sgl-project/sglang/pull/55058) `[Test] [Ascend] unit/npu: Add unit tests for MLA preprocess and DSA indexer mixins` |  | ? | - |
| - | [#55060](https://github.com/sgl-project/sglang/pull/55060) `[Test] [Ascend] unit/npu: Add unit tests for Ascend PD disaggregation` |  | ? | - |
| - | [#55061](https://github.com/sgl-project/sglang/pull/55061) `[Feat] DeepSeek-V4.1: Execute eager logical stages with mHC and Engram handoff ` |  | ? | - |
| - | [#55062](https://github.com/sgl-project/sglang/pull/55062) `[Test] [Ascend] unit/npu: Add unit tests for sparse KV offload manager paths` |  | ? | - |
| - | [#55063](https://github.com/sgl-project/sglang/pull/55063) `[Feat] router: Add strict local OpenAI lowering for gateway deployments` |  | ? | - |
| - | [#55064](https://github.com/sgl-project/sglang/pull/55064) `[Test] [Ascend] unit/npu: Add NPU graph capture and EPLB storage layout tests` |  | ? | - |
| - | [#55066](https://github.com/sgl-project/sglang/pull/55066) `[Test] [Ascend] unit/npu: Add Ascend MoE dispatcher, routing, and quantization tests` | quant | ? | - |
| - | [#55067](https://github.com/sgl-project/sglang/pull/55067) `[Feat] [Ascend] kimi-k3: support KDA DWDP prefill with CANN VMM` |  | ? | - |
| - | [#55068](https://github.com/sgl-project/sglang/pull/55068) `[Fix] parser: Detect the opt-in enable_thinking toggle of Qwen3.5-0.8B/2B` | bug | ? | - |
| P1 | [#55069](https://github.com/sgl-project/sglang/pull/55069) `[Fix] [NVIDIA] attention: Default MLA with an FP8 KV cache to Triton on Hopper` | bug,nvidia,perf,quant,rocm | main | - |
| - | [#55070](https://github.com/sgl-project/sglang/pull/55070) `[Perf] [NPU] MiniMax-H3: Optimize video VAE normalization and RoPE` | perf | ? | - |
| P0 | [#55071](https://github.com/sgl-project/sglang/pull/55071) `[Fix] attention: use 1D grid (NV * N * H,) in chunk_gated_delta_rule_fwd_h` | bug,perf | main | - |
| - | [#55072](https://github.com/sgl-project/sglang/pull/55072) `[Feat] hicache: Co-locate Mooncake write batches with placement affinity` |  | ? | - |
| - | [#55074](https://github.com/sgl-project/sglang/pull/55074) `[Feat] model: Add DeepGEMM MegaMoE adapter for Amazon Ergo` | perf | ? | - |
| - | [#55077](https://github.com/sgl-project/sglang/pull/55077) `[Test] kernels: Probe the 4-gpu-b200 runner pool` | nvidia,perf | ? | - |
| - | [#55078](https://github.com/sgl-project/sglang/pull/55078) `[Feat] bench_serving: Add --profile-detailed-annotations` | perf | ? | - |
| - | [#55079](https://github.com/sgl-project/sglang/pull/55079) `[Perf] gdn: Split-plane conv and sparse checkpoints around the FlashInfer prefill` | infra,nvidia,perf | ? | - |
| - | [#55080](https://github.com/sgl-project/sglang/pull/55080) `[Doc] [AMD] cookbook: MiniMax-M3.1-Flash MXFP4 on MI300X / MI325X (gfx942)` | quant,rocm | ? | - |
| P1 | [#55081](https://github.com/sgl-project/sglang/pull/55081) `[Perf] speculative: Support FP8 KV cache in fused DSpark norm+RoPE+write kernel` | perf,quant | main | - |
| - | [#55082](https://github.com/sgl-project/sglang/pull/55082) `[Fix] rl: Flush KV cache before pausing KV memory saver and guard flush while released` | bug,infra,perf | ? | - |
| - | [#55083](https://github.com/sgl-project/sglang/pull/55083) `[Fix] hicache: Isolate Mooncake direct linker SSD paths across attention DP ranks` | bug | ? | - |
| - | [#55084](https://github.com/sgl-project/sglang/pull/55084) `[Feature] diffusion: Add MiniMax-H3 LightVAE decoder support` | perf | ? | - |
| - | [#55086](https://github.com/sgl-project/sglang/pull/55086) `[Fix] [CPU] docker: Install HiCache hash build dependencies in the ARM64 image` | bug,infra | ? | - |
| - | [#55087](https://github.com/sgl-project/sglang/pull/55087) `WIP Prototype native MTP path for Qwen3-Next` |  | ? | - |
| P0 | [#55088](https://github.com/sgl-project/sglang/pull/55088) `[Perf] [AMD] deepseek-v4.1: Default decoder SWA bounded replay on for PD prefill on ROCm` | perf,rocm | main | - |
| - | [#55089](https://github.com/sgl-project/sglang/pull/55089) `[Feat] loads: Report num_resident_tokens in LoadSnapshot and /v1/loads` |  | ? | - |
| - | [#55090](https://github.com/sgl-project/sglang/issues/55090) `[Bug] Llama 3.2 tool-call parser drops the first character of trailing text` |  | ? | - |
| - | [#55091](https://github.com/sgl-project/sglang/pull/55091) `[Fix] function_call: Preserve trailing text after Llama 3.2 tool calls` | bug | ? | - |
| - | [#55094](https://github.com/sgl-project/sglang/pull/55094) `[Perf] [AMD] hc_fused_flydsl: Select activation load-ahead for Qwen HC` | perf,rocm | ? | - |
| - | [#55095](https://github.com/sgl-project/sglang/pull/55095) `[Fix] [NVIDIA] minimax_m3: Run MSA-v1 NVFP4 decode on SM107 (Rubin)` | bug,infra,nvidia,perf,quant | ? | - |
| - | [#55098](https://github.com/sgl-project/sglang/pull/55098) `[Perf] [NVIDIA] qsa: tcgen05 decode index scoring for the FP8 indexer cache` | infra,nvidia,perf,quant | ? | - |
| - | [#55099](https://github.com/sgl-project/sglang/pull/55099) `[Perf] [NVIDIA] qsa: Fused tcgen05 scoring and exact top-512 for prefill block selection` | infra,nvidia,perf | ? | - |
| - | [#55101](https://github.com/sgl-project/sglang/pull/55101) `[Fix] disaggregation: Wire write_fence_stream and hybrid/MTP/sidecar host stack in DecodeKVCacheOffloadManager` | bug | ? | - |
| P1 | [#55102](https://github.com/sgl-project/sglang/pull/55102) `[Fix] disaggregation: Fix EAGLE bigram hashing, zero-copy slicing, and batched offload in DecodeKVCacheOffload` | bug | main | - |
| - | [#55103](https://github.com/sgl-project/sglang/pull/55103) `[Fix] hicache: Keep published FastFile pages accounted after a failed write` | bug | ? | - |
| P0 | [#55104](https://github.com/sgl-project/sglang/pull/55104) `[Perf] [AMD] QSA: Run the paged chunk prefill in one pipeline stage for FP8 pools on gfx950 (Hyperloom)` | infra,perf,quant,rocm | main | - |
| - | [#55105](https://github.com/sgl-project/sglang/pull/55105) `[Bugfix] Kimi K2.5: create the vision time_weight buffer on the model device` |  | ? | - |
| - | [#55107](https://github.com/sgl-project/sglang/pull/55107) `[Fix] RL: Release shared CUDA graph output and QSA bridge buffers under memory saver` | bug,infra,nvidia | ? | - |
| - | [#55108](https://github.com/sgl-project/sglang/issues/55108) `[Feature] Serve Amazon Ergo on Hopper (SM90) via W4AFP8 (INT4 experts + FP8 activations)` | nvidia,quant | ? | - |
| - | [#55110](https://github.com/sgl-project/sglang/pull/55110) `[CI] [NVIDIA] runners: Validate native GB300 base-c` | infra,nvidia | ? | - |
| - | [#55111](https://github.com/sgl-project/sglang/pull/55111) `[Feat] deepseek_ocr: Support baidu/Unlimited-SVG` |  | ? | - |
| - | [#55113](https://github.com/sgl-project/sglang/issues/55113) `[Bug] minimax-m3 tool parser: Optional[int] arguments come back as strings, and non-streaming strips trailing ` |  | ? | - |
| - | [#55114](https://github.com/sgl-project/sglang/pull/55114) `[Fix] function_call: Type Optional[X] arguments and keep trailing whitespace in minimax-m3` | bug | ? | - |
| - | [#55115](https://github.com/sgl-project/sglang/pull/55115) `[Perf] [NVIDIA] modelopt: Speed up NVFP4 prefill on Hopper up to 1.45x with Humming W4A16 GEMMs` | nvidia,perf,quant | ? | - |
| - | [#55116](https://github.com/sgl-project/sglang/pull/55116) `[Perf] [NVIDIA] mla: Choose MHA or absorbed prefill by cost on FA3, 1.34x faster 8K TTFT on H100` | nvidia,perf | ? | - |
| - | [#55118](https://github.com/sgl-project/sglang/pull/55118) `[Perf] [NVIDIA] attention: Load the SM120 FA4 relative bias with ldmatrix` | nvidia,perf | ? | - |
| - | [#55120](https://github.com/sgl-project/sglang/pull/55120) `[Refactor] layer-boundary: Resolve linear stack connections before binding` |  | ? | - |
| - | [#55121](https://github.com/sgl-project/sglang/pull/55121) `[Refactor] layer-boundary: Resolve prepared branch connections before binding` |  | ? | - |
| - | [#55122](https://github.com/sgl-project/sglang/pull/55122) `[Fix] layer-boundary: Reject sliced residuals at attention-ended stack exits` | bug | ? | - |
| - | [#55123](https://github.com/sgl-project/sglang/pull/55123) `[Refactor] deepseek-v4: Resolve MoE reduction policy per model` |  | ? | - |
| P1 | [#55124](https://github.com/sgl-project/sglang/pull/55124) `[Fix] diffusion/ci: Repair AutoRound remapping and ROCm diffusion checks` | bug,infra,perf,rocm | main | - |
| - | [#55126](https://github.com/sgl-project/sglang/pull/55126) `[CI] diffusion: Compare nightly latency within the same source ref` | infra,perf | ? | - |
| - | [#55127](https://github.com/sgl-project/sglang/pull/55127) `[Fix] diffusion/loader: Load safetensors onto out-of-tree devices` | bug,perf | ? | - |
| - | [#55129](https://github.com/sgl-project/sglang/pull/55129) `[Test] Diffusion: Guard Z-Image positions on spatial shards` | infra,perf | ? | - |
| P0 | [#55130](https://github.com/sgl-project/sglang/pull/55130) `[Perf] [AMD] attention: Split-KV windowed verify and skip dead proposal KV writes for GQA DSpark drafts` | perf,rocm | main | - |
| P1 | [#55131](https://github.com/sgl-project/sglang/pull/55131) `[Perf] [AMD] dspark: Enable TP-sharded VanillaMarkov W2 and sharded accept for DSparkDraftModel on ROCm` | perf,rocm | main | - |
| P1 | [#55132](https://github.com/sgl-project/sglang/pull/55132) `[Fix] [AMD] muse-spark: Make the DFlash draft QKV GEMM deterministic at 1-16 rows` | bug,perf,rocm | main | - |
| - | [#55133](https://github.com/sgl-project/sglang/pull/55133) `[Perf] [AMD] muse-spark: Keep the verify tile for 129-320-row BF16 MoE steps` | perf,rocm | ? | - |
| - | [#55134](https://github.com/sgl-project/sglang/pull/55134) `[Feat] session: A streaming session can publish its KV on every turn` | perf | ? | - |
| - | [#55135](https://github.com/sgl-project/sglang/pull/55135) `[Feat] session: Fork a streaming session by reference` | perf | ? | - |
| - | [#55136](https://github.com/sgl-project/sglang/pull/55136) `[Perf] [AMD] muse-spark: Use a wider tile in the MXFP4 row quant kernel` | perf,quant,rocm | ? | - |
| - | [#55137](https://github.com/sgl-project/sglang/pull/55137) `[Perf] [AMD] muse-spark: Fold the unpooler split-K sum into the residual boundary` | perf,rocm | ? | - |
| - | [#55138](https://github.com/sgl-project/sglang/pull/55138) `[Perf] [AMD] muse-spark: Fuse the Ulysses norm-gate with its FP8 row quant` | perf,quant,rocm | ? | - |
| - | [#55139](https://github.com/sgl-project/sglang/pull/55139) `[Refactor] scheduler: Hold the overlap loops' launched steps in InflightSteps` | perf | ? | - |
| - | [#55140](https://github.com/sgl-project/sglang/pull/55140) `[Perf] [AMD] muse-spark: Project the DFlash context before the sequence-parallel gather` | perf,rocm | ? | - |
| - | [#55142](https://github.com/sgl-project/sglang/pull/55142) `[Feat] scheduler: Add two-level --prefill-decode-min-interval for chunked prefill` |  | ? | - |
| - | [#55143](https://github.com/sgl-project/sglang/pull/55143) `[Perf] [NVIDIA] diffusion: Exchange Ulysses Q/K/V in the attention backend's own format` | bug,infra,nvidia,perf | ? | - |
| - | [#55144](https://github.com/sgl-project/sglang/pull/55144) `[Fix] quantization: Rebuild AutoRound extra_config lookup when it is reassigned` | bug,infra,quant | ? | - |
| - | [#55145](https://github.com/sgl-project/sglang/pull/55145) `[Fix] Diffusion: Keep auto residency consistent on cold Hub caches` | bug,infra,perf | ? | - |
| - | [#55146](https://github.com/sgl-project/sglang/pull/55146) `[Feat] diffusion/lora: Select LoRA adapters per request` | infra,perf | ? | - |
| - | [#55148](https://github.com/sgl-project/sglang/issues/55148) `[Bug] mamba state cache: extra_buffer_lazy caps by 4 slots/request while admission spends 5, so requests queue` | perf | ? | - |
| - | [#55149](https://github.com/sgl-project/sglang/pull/55149) `[Feat] diffusion: Per-step precision for quality="high" requests` | infra,perf | ? | - |
| - | [#55150](https://github.com/sgl-project/sglang/pull/55150) `[Perf] moe: Add opt-in SM100/SM103 fused NVFP4 A2A dispatch/finalize, NVSwitch multicast DVP collectives, and ` | nvidia,perf,quant | ? | - |
| - | [#55151](https://github.com/sgl-project/sglang/pull/55151) `[Refactor] layer-boundary: Carry CP transport policy in edge contracts` |  | ? | - |
| P1 | [#55153](https://github.com/sgl-project/sglang/pull/55153) `[Perf] [AMD] deepseek_v4/topk_v2: Speed up the DSA indexer top-512 selection on gfx950 (Hyperloom)` | perf,rocm | main | - |
| - | [#55154](https://github.com/sgl-project/sglang/pull/55154) `[Refactor] rust-server: Drop sglang-mm, share the media fetcher` | infra | ? | - |
| - | [#55155](https://github.com/sgl-project/sglang/pull/55155) `[Refactor] sglang-mm: Remove the code only the Rust server used` | infra | ? | - |
| - | [#55156](https://github.com/sgl-project/sglang/pull/55156) `[Feat] rust-server: Serve DeepSeek-V4.1, Inkling and Muse Spark images through dynamo-multimodal` | infra | ? | - |
| - | [#55157](https://github.com/sgl-project/sglang/pull/55157) `[Refactor] multimodal: Remove sglang-mm and its Rust fast paths` | infra,rocm | ? | - |
| - | [#55159](https://github.com/sgl-project/sglang/pull/55159) `[Feat] diffusion: Stream latent previews of video jobs` | infra,perf | ? | - |
| - | [#55160](https://github.com/sgl-project/sglang/pull/55160) `[Perf] embedding: Stack tensor embeddings into one tensor for IPC` | perf | ? | - |
| - | [#55161](https://github.com/sgl-project/sglang/pull/55161) `[Perf] diffusion: Opt-in FP8 Ulysses exchanges for 16-bit attention` | bug,infra,perf,quant | ? | - |
| - | [#55164](https://github.com/sgl-project/sglang/pull/55164) `[Feat] diffusion: Follow free VRAM at runtime with the residency planner (5/5)` | infra,perf | ? | - |
| - | [#55165](https://github.com/sgl-project/sglang/pull/55165) `[Feat] [AMD] GLM5.3: Support simulated acceptance length for EAGLE draft trees (topk > 1) on gfx950` | perf,rocm | ? | - |
| - | [#55166](https://github.com/sgl-project/sglang/pull/55166) `[Fix] docs: Drop the extra trailing newline in classify_models.mdx` | bug,infra | ? | - |
| - | [#55167](https://github.com/sgl-project/sglang/issues/55167) `[Tracking] Upstream sglang-miles v1.0.0 to main` |  | ? | - |
| - | [#55168](https://github.com/sgl-project/sglang/pull/55168) `[Fix] diffusion: Run the diffusers fallback for pipelines with a guider or a second text encoder` | bug,infra,perf | ? | - |
| - | [#55169](https://github.com/sgl-project/sglang/issues/55169) `[Tracking] Remove sglang-mm: one Rust image library, dynamo-multimodal` |  | ? | - |
| - | [#55170](https://github.com/sgl-project/sglang/pull/55170) `[CPU] Add W8A8 FP8 GEMM and linear path` | perf,quant | ? | - |
| - | [#55171](https://github.com/sgl-project/sglang/pull/55171) `[Feat] kimi: Support K3.1 indexer replay and LoRA rollouts` | infra,rocm | ? | - |
| - | [#55173](https://github.com/sgl-project/sglang/pull/55173) `[Fix] rust-server: Pass max_output_tokens through to the chat request on /v1/responses` | bug | ? | - |
| - | [#55174](https://github.com/sgl-project/sglang/pull/55174) `[Feat] [NPU] startup: Make sgl-kernel-npu optional` | perf,quant | ? | - |
| - | [#55175](https://github.com/sgl-project/sglang/pull/55175) `[Perf] [Ascend] attention: Skip unused gated normalization statistics` | perf | ? | - |
| - | [#55176](https://github.com/sgl-project/sglang/pull/55176) `[Feat] inkling: Stream tool-call arguments as they are sampled` |  | ? | - |
| - | [#55177](https://github.com/sgl-project/sglang/pull/55177) `[Feat] diffusion: Add native HunyuanVideo-1.5 text-to-video and image-to-video` | infra,perf | ? | - |
| - | [#55178](https://github.com/sgl-project/sglang/pull/55178) `[Fix] managers: Withhold stop-regex partial matches from streaming output` | bug | ? | - |
| - | [#55179](https://github.com/sgl-project/sglang/pull/55179) `[Fix] reasoning: Do not force reasoning for the Mistral detector` | bug | ? | - |
| - | [#55180](https://github.com/sgl-project/sglang/pull/55180) `[Fix] entrypoints/health: Abort timed-out /health_generate probes scheduler-side` | bug | ? | - |
| - | [#55181](https://github.com/sgl-project/sglang/pull/55181) `[Feat] dllm: Add greedy prefix-budget decoding` |  | ? | - |
| - | [#55182](https://github.com/sgl-project/sglang/pull/55182) `[Feat] model: Qwen4 day-0 support` | nvidia,perf,quant | ? | - |
| - | [#55183](https://github.com/sgl-project/sglang/pull/55183) `[Test] [NPU] dp_attn: lower the Moonlight GSM8K baseline to 0.80` |  | ? | - |
| - | [#55184](https://github.com/sgl-project/sglang/pull/55184) `[Fix] simulator: Size pools for the simulated target topology` | bug,infra | ? | - |
| - | [#55186](https://github.com/sgl-project/sglang/pull/55186) `[Fix] [Intel] Fix Gemma4 router RMSNorm scaling on CPU` | bug | ? | - |
| - | [#55187](https://github.com/sgl-project/sglang/pull/55187) `[Perf] dspark: Run 5-step Markov and verify accept on NVLink vocab shards` | perf | ? | - |
| - | [#55189](https://github.com/sgl-project/sglang/pull/55189) `[Fix] moe: Set use_fused_w4a16 on the Marlin inactive-routes test layer` | bug,perf,quant | ? | - |
| P1 | [#55190](https://github.com/sgl-project/sglang/pull/55190) `[Perf] [AMD] qsa: Qwen4 Day0-1 Split-K sparse decode and verify attention that reads the KV pool in place on H` | infra,perf,rocm | main | - |
| - | [#55191](https://github.com/sgl-project/sglang/pull/55191) `[Perf] [AMD] hyperconnection: Qwen4 Day0-2 Fuse the HC combine with the next per-branch norm, and a BLAS prefi` | infra,perf,rocm | main | - |
| - | [#55192](https://github.com/sgl-project/sglang/pull/55192) `[Perf] [AMD] mrope: Qwen4 Day0-3 Rotate 1-D text positions with the fused M-RoPE kernel on HIP` | infra,perf,rocm | main | - |
| P1 | [#55193](https://github.com/sgl-project/sglang/pull/55193) `[Perf] [AMD] qwen4-exp: Qwen4 Day0-4 Pack the BF16 GDN input projections and take tuned row-major small-M GEMM` | infra,perf,rocm | main | - |
| P1 | [#55194](https://github.com/sgl-project/sglang/pull/55194) `[Fix] qwen3_5_mtp: Resolve the draft layer's quantization from the checkpoint headers (Hyperloom)` | bug,quant | main | - |
| - | [#55195](https://github.com/sgl-project/sglang/pull/55195) `[Doc] [NPU] hicache: Document HiCache and Mooncake configuration` |  | ? | - |
| - | [#55196](https://github.com/sgl-project/sglang/issues/55196) `[Feature][NPU][DSpark] Follow-up for #52849: Eliminate remaining compact-verify D2H syncs and refactor replay ` |  | ? | - |
| - | [#55197](https://github.com/sgl-project/sglang/pull/55197) `[Feat] DeepSeek-V4.1: Preserve shared attention and bounded-tail state across virtual stages` |  | ? | - |
| - | [#55198](https://github.com/sgl-project/sglang/pull/55198) `[Fix] rust-server: Honor return_token_ids, return_prompt_token_ids and return_meta_info on /v1/chat/completion` | bug | ? | - |
| - | [#55199](https://github.com/sgl-project/sglang/pull/55199) `[Feat] DeepSeek-V4.1: Add asynchronous bidirectional activation transport ` |  | ? | - |
| - | [#55200](https://github.com/sgl-project/sglang/pull/55200) `[Fix] sglang-processor: Join text parts with spaces for string-format Jinja templates` | bug | ? | - |
| - | [#55201](https://github.com/sgl-project/sglang/pull/55201) `[Feat] DeepSeek-V4.1: Map interleaved producer layers to PP1 decode` |  | ? | - |
| - | [#55202](https://github.com/sgl-project/sglang/pull/55202) ` [Feat] DeepSeek-V4.1: Schedule bounded two-batch VPP waves ` |  | ? | - |
| - | [#55203](https://github.com/sgl-project/sglang/pull/55203) `[Feat] DeepSeek-V4.1: Wire eager PP2/VPP2 prefill serving` |  | ? | - |
| - | [#55204](https://github.com/sgl-project/sglang/pull/55204) `[Fix] multimodal: Backport Qwen and Kimi EPD image geometry to 1.0.x` | bug | ? | - |
| - | [#55205](https://github.com/sgl-project/sglang/pull/55205) `[Feat] diffusion: Load community GGUF transformers by their checkpoint names` | infra,perf,quant | ? | - |
| - | [#55208](https://github.com/sgl-project/sglang/pull/55208) `[Feat] diffusion: Load ComfyUI fp8_scaled and fp8_e4m3fn transformer files` | infra,perf,quant | ? | - |
| - | [#55209](https://github.com/sgl-project/sglang/pull/55209) `[Fix] multimodal: Restore image prefix cache reuse on the 1.0 release branch` | bug,infra,perf | ? | - |
| - | [#55212](https://github.com/sgl-project/sglang/pull/55212) `[Perf] hicache: Prewarm the HiCache JIT kernel during weight load` | perf | ? | - |
| - | [#55213](https://github.com/sgl-project/sglang/pull/55213) `[Fix] [NPU] hicache: Preserve MLA draft indexes across L2 offload and reload` | bug | ? | - |
| - | [#55214](https://github.com/sgl-project/sglang/pull/55214) `[Perf] hicache: Prewarm the exact JIT kernel each host pool loads` | perf | ? | - |
| - | [#55217](https://github.com/sgl-project/sglang/pull/55217) `[Feat] [NPU] moe: Adapt paged-experts for Ascend NPU backend ` | perf | ? | - |
| - | [#55218](https://github.com/sgl-project/sglang/pull/55218) `[Feat] [NVIDIA] deepseek-v4.1-flash: Enable MegaMHC for CP prefill and decode on SM90` | nvidia,perf | ? | - |
| - | [#55219](https://github.com/sgl-project/sglang/pull/55219) `[Test] [NPU] ling31-flash: Add Ascend NPU GSM8K test` |  | ? | - |
| - | [#55220](https://github.com/sgl-project/sglang/pull/55220) `[Feat] model: [sglang-miles] Serve Qwen4 checkpoints on the Qwen4-Exp model` | perf,quant | ? | - |
| - | [#55222](https://github.com/sgl-project/sglang/pull/55222) `[Doc] cookbook: Use --reasoning-parser auto and --tool-call-parser auto for Qwen4-35B-A3B` | infra | ? | - |
| - | [#55223](https://github.com/sgl-project/sglang/pull/55223) `[Perf] hicache: Skip the JIT kernel probe when the IO backend is direct` | perf | ? | - |
| - | [#55224](https://github.com/sgl-project/sglang/pull/55224) `[Fix] GLM-5.3-Flash: Relay image embeddings across MTP prefill stages` | bug | ? | - |
| - | [#55225](https://github.com/sgl-project/sglang/pull/55225) `[Feat] environ: Define the Qwen3.8-Flash-Next opt-in serving switches in environ (Hyperloom)` |  | ? | - |
| - | [#55226](https://github.com/sgl-project/sglang/pull/55226) `[Feat] sglang-llmd-render: Add pure-Rust llm-d chat render service and --accept-forwarded-prompt-token-ids` | infra | ? | - |
| P1 | [#55227](https://github.com/sgl-project/sglang/pull/55227) `[Perf] hyperconnection: Extend SM100 decode combine/norm fusion and hc_mix_splitk to hidden_size=2048, shared ` | nvidia,perf | main | - |
| - | [#55228](https://github.com/sgl-project/sglang/pull/55228) `[Feat] radix-tree: Bounded peel eviction keeps prefix heads on device` |  | ? | - |
| - | [#55229](https://github.com/sgl-project/sglang/pull/55229) `[Feat] diffusion: Quantize BF16 DiT linears to NVFP4 at load time` | infra,nvidia,perf,quant | ? | - |
| - | [#55230](https://github.com/sgl-project/sglang/pull/55230) `[Fix] mimo-v2: [sglang-miles] Keep attention_value_scale out of o_proj when LoRA is enabled` | bug | ? | - |
| P0 | [#55231](https://github.com/sgl-project/sglang/pull/55231) `[Fix] [AMD] qsa: Read an inert source for padded group writes and fix Qwen3.8 shared-expert loading (Hyperloom` | bug,rocm | main | - |
| - | [#55232](https://github.com/sgl-project/sglang/pull/55232) `[Doc] GLM-5.3: H200 FP8 deployment with HiCache` | nvidia,quant | ? | - |
| - | [#55233](https://github.com/sgl-project/sglang/pull/55233) `[Fix] rust-server: Honor SGLang sampling fields on the typed chat path` | bug | ? | - |
| - | [#55234](https://github.com/sgl-project/sglang/pull/55234) `[Perf] [NVIDIA] minimax-m3: SM90 FP8-KV sparse prefill block selection kernels` | nvidia,perf,quant | ? | - |
| - | [#55235](https://github.com/sgl-project/sglang/pull/55235) `[Fix] rust-server: Keep inline system turns in place for templates that render them` | bug | ? | - |
| - | [#55236](https://github.com/sgl-project/sglang/pull/55236) `[Perf] [NVIDIA] minimax-m3: SM90 FP8-KV sparse prefill attention, dense paths` | nvidia,perf,quant | ? | - |
| - | [#55237](https://github.com/sgl-project/sglang/pull/55237) `[Fix] disaggregation: Use the dispatch DP rank for prefill bootstrap routing` | bug,infra | ? | - |
| - | [#55238](https://github.com/sgl-project/sglang/pull/55238) `[Perf] scheduler: Poll the tokenizer socket while the DP controller is idle` | infra,perf | ? | - |
| - | [#55239](https://github.com/sgl-project/sglang/pull/55239) `[Fix] disaggregation: Raise the Python bootstrap listener backlog` | bug,infra | ? | - |
| P1 | [#55240](https://github.com/sgl-project/sglang/issues/55240) `AMD Qwen4 Day-0` | rocm | ? | - |
| P1 | [#55241](https://github.com/sgl-project/sglang/pull/55241) `[Perf] dsa: Build the triton union rows with a shared-memory hash JIT kernel` | infra,perf,rocm | main | - |
| P1 | [#55242](https://github.com/sgl-project/sglang/pull/55242) `[Perf] [NVIDIA] minimax-m3: Serve the SM90 FP8-KV sparse prefill on its dense paths` | nvidia,perf,quant | main | - |
| - | [#55243](https://github.com/sgl-project/sglang/pull/55243) `[Fix] [AMD] cookbook: Fix the Qwen4-35B-A3B AMD image tag and Docker launch notes` | bug,infra,rocm | ? | - |
| P1 | [#55244](https://github.com/sgl-project/sglang/pull/55244) `[Perf] [NVIDIA] minimax-m3: In-register and split paths of the SM90 FP8-KV sparse prefill` | nvidia,perf,quant | main | - |
| - | [#55246](https://github.com/sgl-project/sglang/pull/55246) `[Perf] [NVIDIA] qwen4: Speed up single-request NVFP4 decode on SM120` | nvidia,perf,quant | ? | - |
| P0 | [#55248](https://github.com/sgl-project/sglang/pull/55248) `[Fix] [AMD] memory: Keep a device-memory reserve outside the torch caching allocator on ROCm (Hyperloom)` | bug,rocm | main | - |
| P1 | [#55249](https://github.com/sgl-project/sglang/pull/55249) `[Perf] kimi_k3: Run the attention-TP shared experts' all-gather and reduce-scatter on a side stream` | perf | main | - |
| - | [#55250](https://github.com/sgl-project/sglang/pull/55250) `[Perf] dflash: Row-shard target-verify sampling across the attention-TP group (opt-in)` | perf | ? | - |
| - | [#55251](https://github.com/sgl-project/sglang/pull/55251) `[Fix] qsa: Run deterministic top-k on GPUs with under 128 KiB of shared memory` | bug | ? | - |
| - | [#55252](https://github.com/sgl-project/sglang/pull/55252) `[Fix] mm: Stop n>1 samples from reading another request's image under CUDA IPC` | bug,nvidia | ? | - |
| - | [#55253](https://github.com/sgl-project/sglang/issues/55253) `[Feature] Add native MLX support for /update_weights_from_disk` |  | ? | - |
| P1 | [#55254](https://github.com/sgl-project/sglang/pull/55254) `[Feat] disaggregation: Support a DCP-N prefill feeding a DCP-kN decode (fan-out) over Mooncake` | perf | main | - |
| - | [#55255](https://github.com/sgl-project/sglang/pull/55255) `[Fix] inkling: Surface a message closed without a content kind as text` | bug | ? | - |
| P1 | [#55256](https://github.com/sgl-project/sglang/pull/55256) `[Feature] [NPU] attention: Add an MXFP4 DSA indexer on Ascend 950` | quant | main | - |
| - | [#55257](https://github.com/sgl-project/sglang/pull/55257) `[Feat] [NPU] engram: Support host offload for DeepSeek-V4.1 INT8 tables` | perf,quant | ? | - |
| P1 | [#55258](https://github.com/sgl-project/sglang/pull/55258) `[Feat] sampling: Add token-parallel decode sampling (--enable-token-parallel-sampling)` |  | main | - |
| P1 | [#55259](https://github.com/sgl-project/sglang/pull/55259) `[Fix] [NVIDIA] moe: Stop unwritten EP rows from setting the per-tensor FP8 down scale` | bug,nvidia,quant | main | - |
| - | [#55260](https://github.com/sgl-project/sglang/pull/55260) `[Perf] dspark: Write draft inputs directly into CUDA graph buffers and skip aliasing fill_from copies` | nvidia,perf | ? | - |
| - | [#55261](https://github.com/sgl-project/sglang/pull/55261) `[Fix] memory: Honor explicit SWA KV cache ratios for hybrid models` | bug,perf | ? | - |
| - | [#55262](https://github.com/sgl-project/sglang/issues/55262) `[Bug] metrics: token_usage on hybrid SSM models tracks the Mamba pool, but its description does not say so` |  | ? | - |
| - | [#55263](https://github.com/sgl-project/sglang/pull/55263) `[Doc] metrics: Describe token_usage as the highest usage across memory pools` |  | ? | - |
| - | [#55264](https://github.com/sgl-project/sglang/pull/55264) `[Fix] [Apple] mlx: Release finished requests after overlap finalization` | bug,infra,perf | ? | - |
| - | [#55265](https://github.com/sgl-project/sglang/pull/55265) `[Feat] diffusion: Support LingBot-VLA-2.0.` | perf | ? | - |
| - | [#55266](https://github.com/sgl-project/sglang/pull/55266) `[Perf] mem_cache: Read lookup keys in place in the Rust tree core` | perf | ? | - |
| - | [#55267](https://github.com/sgl-project/sglang/issues/55267) `[Bug] Multimodal preprocessing blocks TokenizerManager event loop when mm_processor_worker_num=1` |  | ? | - |
| P1 | [#55268](https://github.com/sgl-project/sglang/pull/55268) `[Fix] dsv41: Release paged decode logits between row chunks` | bug,infra | main | - |
| P1 | [#55269](https://github.com/sgl-project/sglang/pull/55269) `[Perf] [NVIDIA] DeepSeek-V4.1: Enable FP8 decode index scoring on SM90` | infra,nvidia,perf,quant | main | - |
| - | [#55270](https://github.com/sgl-project/sglang/pull/55270) `[Fix] [Intel] gemma4: Fix SWA index mapping on CPU` | bug,perf | ? | - |
| P0 | [#55271](https://github.com/sgl-project/sglang/pull/55271) `[Fix] layernorm: Preserve weightless RMSNorm state across release` | bug,infra | main | - |
| - | [#55272](https://github.com/sgl-project/sglang/pull/55272) `[Fix] cookbook: Recognize inherited speculative presets` | bug | ? | - |
| - | [#55273](https://github.com/sgl-project/sglang/pull/55273) `[Feat] speculative: add Speculative Loop for recurrent-depth models` |  | ? | - |
| - | [#55274](https://github.com/sgl-project/sglang/pull/55274) `[Fix] gemma4: Register per-layer input scales as non-persistent buffers` | bug,quant | ? | - |
| - | [#55275](https://github.com/sgl-project/sglang/pull/55275) `[CI validation only] MI35x regression coverage for #51636` | bug,infra | ? | - |
| - | [#55277](https://github.com/sgl-project/sglang/pull/55277) `[Feat] weight_cache: Vote on load outcome after every load (#50943 C1)` | quant | ? | - |
| - | [#55278](https://github.com/sgl-project/sglang/pull/55278) `[Feat] weight_cache: Origin-keyed write guards, owner withdrawal, and engine-owner hooks (#50943 D2/B2)` | quant | ? | - |
| - | [#55279](https://github.com/sgl-project/sglang/pull/55279) `[Feat] weight_cache: Serve vmm_fd by default on CUDA (#50943 A2)` | nvidia,quant | ? | - |
| - | [#55280](https://github.com/sgl-project/sglang/pull/55280) `[Feat] weight_cache: Filesystem snapshot store and StoreSnapshotLoader (#50943 A4/B4)` | quant | ? | - |
| - | [#55281](https://github.com/sgl-project/sglang/pull/55281) `[Feat] weight_cache: Object-store backends for S3, GCS, Azure Blob, and Redis (#50943 A4)` | quant | ? | - |
| - | [#55282](https://github.com/sgl-project/sglang/pull/55282) `[Feat] weight_cache: Peer instance snapshot loader over Mooncake, NCCL, and NIXL (#50943 A3/B5)` | nvidia,quant | ? | - |
| - | [#55284](https://github.com/sgl-project/sglang/pull/55284) `[Fix] function_call: Flush Gemma 4 text held for a partial tool marker` | bug | ? | - |
| - | [#55285](https://github.com/sgl-project/sglang/pull/55285) `[Refactor] hicache: Let a device pool declare its host mirror wrapper` |  | ? | - |
| - | [#55286](https://github.com/sgl-project/sglang/pull/55286) `[Feat] diffusion/lora: Keep each adapter's short safetensors metadata` | perf | ? | - |
| - | [#55287](https://github.com/sgl-project/sglang/pull/55287) `[Feat] diffusion/ltx2: Optional whole-frame VAE encode in LTX2ImageEncodingStage` | perf | ? | - |
| P1 | [#55288](https://github.com/sgl-project/sglang/pull/55288) `[Perf] [NVIDIA] gdn: Run the FlashInfer GDN decode in place on the state pool on SM90` | nvidia,perf | main | - |
| P1 | [#55289](https://github.com/sgl-project/sglang/pull/55289) `[Perf] dsa: Token-sharded prims_ts sparse-MLA prefill under DCP (opt-in)` | perf | main | - |
| - | [#55290](https://github.com/sgl-project/sglang/pull/55290) `fix(xpu): enhance XPU graph support for diffusion and prefill BCG` | bug,nvidia,perf | ? | - |
| - | [#55291](https://github.com/sgl-project/sglang/issues/55291) `[Bug] Anthropic Messages streaming omits `delta.stop_sequence` when generation reaches `max_tokens`` |  | ? | - |
| P1 | [#55292](https://github.com/sgl-project/sglang/pull/55292) `[Chore] [AMD] monokernels: Pin sgl-amd-mono at 4a15040e` | infra,rocm | main | - |
| - | [#55293](https://github.com/sgl-project/sglang/pull/55293) `[Fix] session: Borrow a session's KV record at admission, not at prefix match` | bug | ? | - |
| - | [#55294](https://github.com/sgl-project/sglang/pull/55294) `[Refactor] scheduler: Retract a pause from the request lists, oldest first` |  | ? | - |
| P1 | [#55295](https://github.com/sgl-project/sglang/pull/55295) `[Fix] [AMD] attention: Disable Lean decode kernel on RDNA GPUs to avoid LDS overflow` | bug,perf,risk,rocm | main | - |
| - | [#55296](https://github.com/sgl-project/sglang/pull/55296) `[Fix] hicache: Reject incomplete NIXL cache files` | bug,perf | ? | - |
| - | [#55297](https://github.com/sgl-project/sglang/pull/55297) `[Fix] hicache: Honor the file storage path on every backend attach` | bug,perf | ? | - |
| - | [#55298](https://github.com/sgl-project/sglang/issues/55298) `[NPU] [Roadmap] Qwen4-35B-A3B Day-0 Support & Optimization on Ascend 950 (arch35)` | perf | ? | - |
| - | [#55299](https://github.com/sgl-project/sglang/pull/55299) `[Fix] multimodal: Offload single-worker preprocessing from event loop` | bug | ? | - |
| - | [#55300](https://github.com/sgl-project/sglang/pull/55300) `[Perf] Diffusion: capture dense cuDNN attention in FLUX.2 Klein B200 graphs` | infra,nvidia,perf | ? | - |
| - | [#55301](https://github.com/sgl-project/sglang/pull/55301) `[Feat] Post-capture KV sizing: measured headroom, decode-graph running cap, a single gate decision, hybrid lin` |  | ? | - |
| - | [#55303](https://github.com/sgl-project/sglang/pull/55303) `[Feat] Post-capture KV sizing for MLA and DSA KV pools (2/6)` |  | ? | - |
| - | [#55304](https://github.com/sgl-project/sglang/pull/55304) `[Feat] Capture MLA prefill CUDA graphs up to chunked_prefill_size under post-capture KV sizing (3/6)` | nvidia | ? | - |
| - | [#55305](https://github.com/sgl-project/sglang/pull/55305) `[Feat] Decide automatic KV sizing in one module with a validated allowlist (4/6)` |  | ? | - |
| - | [#55306](https://github.com/sgl-project/sglang/pull/55306) `[Feat] Post-capture KV sizing under decode context parallelism (5/6)` |  | ? | - |
| - | [#55307](https://github.com/sgl-project/sglang/pull/55307) `[Feat] Post-capture KV sizing under DP attention (6/6)` |  | ? | - |
| - | [#55308](https://github.com/sgl-project/sglang/pull/55308) `[Perf] diffusion/MAGI: Overlap the MoE head exchange with local compute under expert parallelism` | bug,perf | ? | - |
| - | [#55309](https://github.com/sgl-project/sglang/pull/55309) `[Fix] jit: Add missing memory clobbers to remaining mbarrier wrappers` | bug,perf | ? | - |
| - | [#55310](https://github.com/sgl-project/sglang/pull/55310) `[Test] [Intel] moe: Stub every runner-backend predicate in test_xpu_fp8_online_moe` | infra,nvidia | ? | - |
| P1 | [#55311](https://github.com/sgl-project/sglang/pull/55311) `[Perf] [AMD] muse-spark/eplb: Place Muse Spark experts statically from a map file, with an EP8 map for TP8 ver` | perf,rocm | main | - |
| - | [#55312](https://github.com/sgl-project/sglang/issues/55312) `[Roadmap] HiCache: Mooncake placement affinity keeps L3 prefixes readable after losing a segment` |  | ? | - |
| - | [#55314](https://github.com/sgl-project/sglang/pull/55314) `[Perf] moe: Defer CUTLASS MoE c2 allocation and release dead intermediates early` | infra,nvidia,perf | ? | - |
| - | [#55315](https://github.com/sgl-project/sglang/pull/55315) `[Feat] [NPU] moe: Configure per-rank MegaMoE capacity for GLM-5.3-Flash PD` |  | ? | - |
| - | [#55316](https://github.com/sgl-project/sglang/pull/55316) `[Perf] [NVIDIA] attention: Launch the head tiles of an MLA decode request adjacently at large batch` | nvidia,perf | ? | - |
| - | [#55317](https://github.com/sgl-project/sglang/pull/55317) `[Perf] startup: Read shards in parallel, persist compile caches and slim the Qwen4 weight load` | perf | ? | - |
| P0 | [#55318](https://github.com/sgl-project/sglang/pull/55318) `[Perf] [AMD] Qwen3.8: Fuse GDN decode projection + conv1d on HIP; opt-in GDN norm-quant, router shared gate, A` | perf,quant,rocm | main | - |
| - | [#55319](https://github.com/sgl-project/sglang/pull/55319) `[Feat] platform/qsa: Support OOT QSA KV pool and platform-registered qsa-indexer-dtype` |  | ? | - |
| - | [#55320](https://github.com/sgl-project/sglang/pull/55320) `[Feat] [MUSA] moe: Add MATE-backed MegaMoE prefill` |  | ? | - |
| - | [#55321](https://github.com/sgl-project/sglang/pull/55321) `[Test] [NPU] glm5.3-flash: add the W8A8 1P1D 16P perf and accuracy cases` | perf,quant,risk | ? | - |
| - | [#55322](https://github.com/sgl-project/sglang/pull/55322) `[Fix] hicache: Continue fast_file eviction after a failed unlink` | bug | ? | - |
| - | [#55323](https://github.com/sgl-project/sglang/pull/55323) `[Feat] [NVIDIA] server_args: Add --disable-cuda-perf-boost` | nvidia,perf | ? | - |
| - | [#55324](https://github.com/sgl-project/sglang/pull/55324) `[Perf] [Intel] cpu/extend: Add a per-head MLA kernel for cached prefixes` | perf | ? | - |
| P1 | [#55325](https://github.com/sgl-project/sglang/pull/55325) `[Perf] [AMD] kernels: Fuse the FP8 activation quant into small-M GEMMs with hidden size 6144 on gfx950` | perf,quant,rocm | main | - |
| - | [#55326](https://github.com/sgl-project/sglang/pull/55326) `[Fix] hicache: Keep newer fast_file accounting after a delayed stat` | bug | ? | - |

### sgl-amd-mono — Merged / closed (27 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| P0 | [#129](https://github.com/sgl-project/sgl-amd-mono/pull/129) `[Feat] [MI355X] glm53: Serve GLM-5.3 at TP2 (32 heads a rank), steps of up to 4 rows` | infra,rocm | main | - |
| P1 | [#132](https://github.com/sgl-project/sgl-amd-mono/pull/132) `[Feat] [MI355X] kimi_k3: Support FP8 attention and bf16 ReplaySSM state safely` | infra,quant,rocm | main | - |
| P0 | [#154](https://github.com/sgl-project/sgl-amd-mono/pull/154) `[Perf] [MI355X] qwen38_a95b_mxfp4: Run the tail of 16-row steps as one layer_block launch` | infra,perf,quant,rocm | main | - |
| - | [#158](https://github.com/sgl-project/sgl-amd-mono/pull/158) `[Fix] docs: Name --enable-amd-monokernel in the READMEs, draft errors and e2e recipe comments` | bug,infra,rocm | ? | - |
| P1 | [#172](https://github.com/sgl-project/sgl-amd-mono/pull/172) `[Feat] [GFX1250] muse_spark: Whole-layer monokernels for plain decode` | infra,rocm | main | - |
| - | [#177](https://github.com/sgl-project/sgl-amd-mono/pull/177) `[Chore] flydsl: Use FlyDSL's stable APIs instead of its internals` | infra,rocm | ? | - |
| P0 | [#188](https://github.com/sgl-project/sgl-amd-mono/pull/188) `[Perf] [MI355X] glm53_flash: Split a row's sparse-attention pool select across CTAs` | infra,perf,rocm | main | - |
| - | [#192](https://github.com/sgl-project/sgl-amd-mono/pull/192) `[CI] ci: Add Qwen3.8-2.4T-A95B MXFP4 to the weekly run` | infra,quant | ? | - |
| - | [#216](https://github.com/sgl-project/sgl-amd-mono/pull/216) `[CI] ci: Run the PR test in stages that stop at the first failure` | infra | ? | - |
| P1 | [#222](https://github.com/sgl-project/sgl-amd-mono/pull/222) `[Fix] [MI355X] deepseek_v41: Bound the fused verify metadata by SGLang's max_kv_len` | bug,infra,perf,rocm | main | - |
| - | [#223](https://github.com/sgl-project/sgl-amd-mono/pull/223) `[Fix] test: Keep MiniMax-M3 and Kimi-K3 working on the 2026-11-28 SGLang image` | bug,infra | ? | - |
| - | [#224](https://github.com/sgl-project/sgl-amd-mono/pull/224) `[Fix] [MI355X] qwen38_flash_next: Make the serving tests pass on SGLang 1.0` | bug,infra,rocm | ? | - |
| P1 | [#228](https://github.com/sgl-project/sgl-amd-mono/pull/228) `[Fix] glm53: Read all_greedy from SGLang's SamplingFacts` | bug,infra | main | - |
| - | [#232](https://github.com/sgl-project/sgl-amd-mono/pull/232) `[CI] ci: Let a dispatched nightly pick its tier and queue without cancelling the nightly` | infra | ? | - |
| P1 | [#234](https://github.com/sgl-project/sgl-amd-mono/pull/234) `[Fix] [MI355X] kimi_k31: Call the A8W4 routed path through KimiK3MoE._hip` | bug,infra,rocm | main | - |
| - | [#235](https://github.com/sgl-project/sgl-amd-mono/pull/235) `[CI] kimi_k31: Serve Kimi-K3.1-Pro with DFLASH in the CI` | infra | ? | - |
| P1 | [#243](https://github.com/sgl-project/sgl-amd-mono/pull/243) `[Perf] [MI355X] muse_spark: Whole-layer mono inprovement` | perf,rocm | main | - |
| - | [#244](https://github.com/sgl-project/sgl-amd-mono/pull/244) `[Fix] [AMD] deepseek_v41: Report the DSpark draft's captured steps` | bug,infra,rocm | ? | - |
| - | [#245](https://github.com/sgl-project/sgl-amd-mono/pull/245) `[Fix] deepseek_v41: Read the simulated num_correct_drafts under its new SGLang name` | bug,infra | ? | - |
| - | [#247](https://github.com/sgl-project/sgl-amd-mono/pull/247) `[Fix] deepseek_v41: Build check_glue's draft pool as current SGLang does on HIP` | bug,infra,rocm | ? | - |
| P0 | [#248](https://github.com/sgl-project/sgl-amd-mono/pull/248) `[Fix] [MI355X] muse_spark: Isolate zero-sentinel attn_zs and unp_zs peer regions` | bug,rocm | main | - |
| - | [#251](https://github.com/sgl-project/sgl-amd-mono/pull/251) `[Test] minimax_m31: Hold the o_proj partial to the exact product within rounding` | infra | ? | - |
| - | [#256](https://github.com/sgl-project/sgl-amd-mono/pull/256) `[Test] test: Remove tests and scripts that guard nothing (batch 1)` | infra | ? | - |
| - | [#257](https://github.com/sgl-project/sgl-amd-mono/pull/257) `[Test] test: Make three checks that could not fail report their result (batch 2)` | infra | ? | - |
| - | [#258](https://github.com/sgl-project/sgl-amd-mono/pull/258) `[Doc] docs: Shorten the README to the sgl-nvidia-mega structure` | nvidia | ? | - |
| P1 | [#260](https://github.com/sgl-project/sgl-amd-mono/pull/260) `[Chore] minimax: Remove MiniMax-M3 and fold the family spec into minimax_m31` |  | main | - |
| - | [#261](https://github.com/sgl-project/sgl-amd-mono/pull/261) `[Doc] docs: Add AGENTS.md and CLAUDE.md, the agent guide` |  | ? | - |

### sgl-amd-mono — Open / submitted (22 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| P0 | [#220](https://github.com/sgl-project/sgl-amd-mono/pull/220) `[Perf] [MI355X] kimi_k3: Enable the wide monokernel for Kimi-K3 with FP8 attention, bf16 SSM state and 60-requ` | infra,perf,quant,rocm | main | - |
| P1 | [#221](https://github.com/sgl-project/sgl-amd-mono/pull/221) `[Perf] [MI355X] deepseek_v41: Verify head in the static graph, verify-indexer row split, compressor in K1, and` | infra,perf,rocm | main | - |
| P0 | [#225](https://github.com/sgl-project/sgl-amd-mono/pull/225) `[Feat] [AMD] minimax_m31: Accept the Quark MXFP4 export` | quant,rocm | main | - |
| P0 | [#226](https://github.com/sgl-project/sgl-amd-mono/pull/226) `[Feat] [AMD] minimax_m31: Serve TP8 on SGLang's padded expert layout` | rocm | main | - |
| - | [#229](https://github.com/sgl-project/sgl-amd-mono/pull/229) `[CI] ci: Let a labelled fork PR's GPU test run when its CPU Tests run is held for approval` | infra | ? | - |
| - | [#233](https://github.com/sgl-project/sgl-amd-mono/pull/233) `[CI] ci: One job per model, seven plainly named checks, one table of what runs when` | infra | ? | - |
| - | [#236](https://github.com/sgl-project/sgl-amd-mono/pull/236) `[Fix] [MI355X] qwen38_flash_next: Turn off crash dumps in the fault test` | bug,rocm | ? | - |
| P1 | [#237](https://github.com/sgl-project/sgl-amd-mono/pull/237) `[Feat] [MI355X] qwen38_flash_next: [1/6] TP foundation (per-rank geometry, peer kernargs, TP plumbing)` | rocm | main | - |
| - | [#238](https://github.com/sgl-project/sgl-amd-mono/pull/238) `[Feat] [MI355X] qwen38_flash_next: [2/6] TP2 verify with in-kernel all-reduces` | perf,rocm | ? | - |
| - | [#239](https://github.com/sgl-project/sgl-amd-mono/pull/239) `[Feat] [MI355X] qwen38_flash_next: [3/6] MTP draft launch at TP2` | rocm | ? | - |
| - | [#240](https://github.com/sgl-project/sgl-amd-mono/pull/240) `[Feat] [MI355X] qwen38_flash_next: [4/6] TP4 verify and draft` | rocm | ? | - |
| - | [#241](https://github.com/sgl-project/sgl-amd-mono/pull/241) `[Perf] [MI355X] qwen38_flash_next: [5/6] MoE gate/up in-CTA K split at TP > 1` | perf,rocm | ? | - |
| - | [#242](https://github.com/sgl-project/sgl-amd-mono/pull/242) `[Perf] [MI355X] qwen38_flash_next: [6/6] Overlap GDN core loads with the in_proj tile at TP > 1` | perf,rocm | ? | - |
| P1 | [#249](https://github.com/sgl-project/sgl-amd-mono/pull/249) `[Perf] [MI355X] kimi_k3: Cut instruction overhead in K2's routed experts and shared down` | infra,perf,rocm | main | - |
| P1 | [#250](https://github.com/sgl-project/sgl-amd-mono/pull/250) `[Feat] [MI355X] kimi_k3: Support Quark FP8 and indexer-free narrow mla_pre` | quant,rocm | main | - |
| - | [#252](https://github.com/sgl-project/sgl-amd-mono/pull/252) `[Fix] [MI355X] qwen35_a17b: Turn the crash dumps off in the fault tests` | bug,infra,rocm | ? | - |
| P0 | [#253](https://github.com/sgl-project/sgl-amd-mono/pull/253) `[Fix] [MI355X] qwen35_a17b: Check the 32-row GEMV tile against torch before using it` | bug,infra,rocm | main | - |
| P1 | [#254](https://github.com/sgl-project/sgl-amd-mono/pull/254) `[Feat] [MI355X] qwen4_35b_a3b: Run Qwen4-35B-A3B's EAGLE verify steps in 11 persistent launches, c1 +42% and c` | infra,rocm | main | - |
| - | [#259](https://github.com/sgl-project/sgl-amd-mono/pull/259) `[CI] ci: Name the GPU jobs that ended before their tests were judged` | infra | ? | - |
| P1 | [#263](https://github.com/sgl-project/sgl-amd-mono/pull/263) `[Fix] [MI355X] kimi_k31: Read next_attn_read through KimiK3MoE._hip, and test the wide launch` | bug,rocm | main | - |
| - | [#264](https://github.com/sgl-project/sgl-amd-mono/pull/264) `[Test] test: Build the Kimi serving tests on one standard suite, with a fault check that reads the launches' s` | infra | ? | - |
| - | [#265](https://github.com/sgl-project/sgl-amd-mono/pull/265) `[Test] unit: Run the GPU-skipped and AITER-shuffle tests on a CPU host` | rocm | ? | - |

### ATOM — Merged / closed (171 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| - | [#238](https://github.com/ROCm/ATOM/issues/238) `[Issue]: ValueError: could not broadcast input array from shape (58713,) into shape (117001,) with prefix cach` | perf | ? | - |
| - | [#2014](https://github.com/ROCm/ATOM/issues/2014) `[Feature]: Multimodal support in ATOM` |  | ? | - |
| - | [#2712](https://github.com/ROCm/ATOM/issues/2712) `Qwen3.8-Flash-Next on MI355X: review / merge order for the open ATOM and aiter PRs` | rocm | ? | - |
| - | [#2903](https://github.com/ROCm/ATOM/pull/2903) `[DSV4.1][Perf] Fuse Q RoPE/quant, sparse attention and output cast through AITER` | infra,perf,quant,rocm | ? | - |
| - | [#2904](https://github.com/ROCm/ATOM/pull/2904) `feat(minimax-m3): record prefill as token graphs` | infra | ? | - |
| - | [#3046](https://github.com/ROCm/ATOM/pull/3046) `[API] Offloaded chat preparation reuses a session's earlier turns (ATOM_API_OFFLOAD_TOKENIZE_CACHE_MB)` |  | ? | - |
| - | [#3086](https://github.com/ROCm/ATOM/pull/3086) `[Engine] ATOM_EARLY_PREFILL_SCHEDULE on independent DP ranks (measured slower on Qwen3.5 DP4; flag stays off)` | perf | ? | - |
| - | [#3325](https://github.com/ROCm/ATOM/pull/3325) `[Qwen3.5 MTP] Speculative rejection sampling for MTP drafts (flag off; stacked on #3093)` |  | ? | - |
| - | [#3326](https://github.com/ROCm/ATOM/pull/3326) `[Qwen3.5 recipe] mkcfg.py: SUBMISSION_RULESET binds the client to a ruleset's published seeds` |  | ? | - |
| - | [#3335](https://github.com/ROCm/ATOM/pull/3335) `[Qwen3.5 MTP] Drafter pass as persistent gfx1250 kernels (ATOM_MTP_MONO, flags off by default)` | perf,rocm | ? | - |
| - | [#3344](https://github.com/ROCm/ATOM/pull/3344) `feat(mesh): KV events 5/5 — tiered scoring: cache_aware weighs Mooncake Store hits` | infra | ? | - |
| - | [#3353](https://github.com/ROCm/ATOM/pull/3353) `[DP] ATOM_DP_LM_HEAD_MODE=argmax: exchange the DP-sharded LM head's greedy ids, not logits` | bug,infra | ? | - |
| - | [#3354](https://github.com/ROCm/ATOM/pull/3354) `[MLA] Prefill K concat as one Triton copy instead of torch.cat` | infra,rocm | ? | - |
| - | [#3403](https://github.com/ROCm/ATOM/pull/3403) `[Scheduler] Prefill initial ramp for a positive decode interval or adaptive (ATOM_PREFILL_INITIAL_RAMP)` | infra | ? | - |
| - | [#3406](https://github.com/ROCm/ATOM/pull/3406) `feat(mesh): agentic routing policy on the KV event index` | infra | ? | - |
| - | [#3408](https://github.com/ROCm/ATOM/pull/3408) `feat(mesh): declare encode workers beside prefill and decode` |  | ? | - |
| - | [#3411](https://github.com/ROCm/ATOM/pull/3411) `feat(engine): image embedding transport over Mooncake` |  | ? | - |
| - | [#3412](https://github.com/ROCm/ATOM/pull/3412) `feat(engine): encoder-only openai_server; prefill reads E's image embeddings` |  | ? | - |
| - | [#3429](https://github.com/ROCm/ATOM/pull/3429) `[Sgl Atom][Native][perf] cut Qwen4Exp prefill host overhead: SP collectives on aiter custom all-gather / reduc` | infra,perf,rocm | ? | - |
| P1 | [#3432](https://github.com/ROCm/ATOM/pull/3432) `[Sgl Atom][perf] read FlyDSL's VK GDN chunk states in place instead of transposing h` | infra,perf,rocm | main | - |
| P1 | [#3492](https://github.com/ROCm/ATOM/pull/3492) `DeepSeek MLA: fuse q_a + kv_a RMSNorm and q_b's MXFP4 quant in the default fused Q/K norm path (gfx1250)` | infra,perf,quant,rocm | main | - |
| - | [#3496](https://github.com/ROCm/ATOM/pull/3496) `MLA decode: let the K-up GEMM write q_nope straight into q_out` | infra | ? | - |
| - | [#3497](https://github.com/ROCm/ATOM/pull/3497) `review-pr: refuse a finding that opens with an internal rule code` | perf | ? | - |
| - | [#3498](https://github.com/ROCm/ATOM/pull/3498) `MLA decode: fuse K-up GEMM + q_pe RoPE + KV-cache write into one kernel` | infra,perf | ? | - |
| - | [#3510](https://github.com/ROCm/ATOM/pull/3510) `[MiniMax-M3.1] Prefill TBO (DBO) under pure TP` | infra | ? | - |
| P1 | [#3511](https://github.com/ROCm/ATOM/pull/3511) `[MiniMax-M3.1] Sequence-parallel prefill under pure TP` | infra | main | - |
| - | [#3518](https://github.com/ROCm/ATOM/pull/3518) `build(docker): cut ~15 GB of dead weight from the release images` | infra | ? | - |
| - | [#3544](https://github.com/ROCm/ATOM/pull/3544) `fix(runner): a V4.1 mono hi server survives a prefill chunk between two device-round verifies` | bug,infra | ? | - |
| - | [#3556](https://github.com/ROCm/ATOM/pull/3556) `review-pr: say which check refused, instead of always saying "prompts drifted"` | perf | ? | - |
| - | [#3564](https://github.com/ROCm/ATOM/pull/3564) `feat(minimax-m3): DSpark block attention with several KV heads per rank (TP1 / TP2, e.g. under DP + EP)` | infra | ? | - |
| - | [#3577](https://github.com/ROCm/ATOM/pull/3577) `Allocate Kimi's block-residual bank once per forward` | infra | ? | - |
| - | [#3578](https://github.com/ROCm/ATOM/pull/3578) `feat(mesh): session affinity 1/4 — dp_sticky releases a session binding when its request fails` | infra | ? | - |
| - | [#3579](https://github.com/ROCm/ATOM/pull/3579) `refactor(mesh): session affinity 2/4 — a session table around an inner policy, dp_sticky on it` | infra | ? | - |
| - | [#3587](https://github.com/ROCm/ATOM/pull/3587) `Row-shard Kimi attention residual and latent MoE tail` | infra | ? | - |
| - | [#3612](https://github.com/ROCm/ATOM/pull/3612) `Gather DCP decode candidates in the merge layout` | infra | ? | - |
| P1 | [#3615](https://github.com/ROCm/ATOM/pull/3615) `Build DCP FP4 staging indices once per forward` | infra,quant | main | - |
| P1 | [#3618](https://github.com/ROCm/ATOM/pull/3618) `Fix ReplaySSM flush record ordering` | bug,infra | main | - |
| P1 | [#3632](https://github.com/ROCm/ATOM/pull/3632) `perf(sglang): Qwen3.8-Flash-Next sequence-parallel reduce-scatter / all-gathers over SDMA (mori)` | perf | main | - |
| - | [#3647](https://github.com/ROCm/ATOM/pull/3647) `fix(scheduler): adaptive prefill admission: measured costs, backlog-aware rule, cycle floor` | bug,infra | ? | - |
| - | [#3672](https://github.com/ROCm/ATOM/pull/3672) `[ATOM gRPC] Engine: token-id prompts reuse block-hash chains; an idle EngineCore waits for input` |  | ? | - |
| - | [#3673](https://github.com/ROCm/ATOM/pull/3673) `[ATOM gRPC] The atom.grpc.v1 service: proto, generated modules, info, Generate, Abort and structured output` |  | ? | - |
| - | [#3674](https://github.com/ROCm/ATOM/pull/3674) `[ATOM gRPC] The Session RPC: many requests on one stream, one message per engine step` | infra | ? | - |
| - | [#3675](https://github.com/ROCm/ATOM/pull/3675) `[ATOM gRPC] atomesh: an ATOM gRPC client, ATOM's protos in every build, the shared P/D rank mapping` | infra | ? | - |
| - | [#3676](https://github.com/ROCm/ATOM/pull/3676) `[ATOM gRPC] atomesh: discover ATOM gRPC workers and run ATOM P/D over gRPC` | infra | ? | - |
| P1 | [#3686](https://github.com/ROCm/ATOM/pull/3686) `embed_head: mask out-of-range ids at TP1 too` |  | main | - |
| P0 | [#3700](https://github.com/ROCm/ATOM/pull/3700) `fix(state): evict PAGE state checkpoints in one LRU with cached prefix blocks` | bug,infra | main | - |
| - | [#3701](https://github.com/ROCm/ATOM/issues/3701) `[Perf Regression] 38 config(s) regressed @ cccc96a0` | bug,perf | ? | - |
| - | [#3715](https://github.com/ROCm/ATOM/pull/3715) `feat(offload): runtime switch for lmcache_mp tier lookups` | infra | ? | - |
| P0 | [#3718](https://github.com/ROCm/ATOM/pull/3718) `[Native][SGLang] Zero padded recurrent attention outputs` |  | main | - |
| - | [#3720](https://github.com/ROCm/ATOM/pull/3720) `docs(sglang): add a complete GPT-OSS serving recipe` |  | ? | - |
| - | [#3721](https://github.com/ROCm/ATOM/pull/3721) `[MiniMax-M3.1] DSpark draft: sharded greedy Markov block, one atomic-max launch per position` | infra | ? | - |
| - | [#3723](https://github.com/ROCm/ATOM/pull/3723) `[MiniMax-M3.1] DSpark: block metadata and embedding in one kernel each; Gemma RMSNorm writes the MXFP8 input; ` | infra,perf,quant | ? | - |
| - | [#3731](https://github.com/ROCm/ATOM/pull/3731) `[Docs] Add Qwen3.8 AgentX c1-c64 performance recipe` | perf | ? | - |
| P0 | [#3748](https://github.com/ROCm/ATOM/pull/3748) `fix(graphs): ATOM_GRAPH_SIDE_STREAMS=0 records every CUDA graph on one stream` | bug,infra,nvidia | main | - |
| - | [#3758](https://github.com/ROCm/ATOM/issues/3758) `[Perf Regression] 10 config(s) regressed @ ecb2d302` | bug,perf | ? | - |
| - | [#3759](https://github.com/ROCm/ATOM/pull/3759) `[recipe] DeepSeek-V4.1-Flash P/D: 4P4D TTFT config + 4P8D AgentX ladder (c1-c768)` |  | ? | - |
| - | [#3772](https://github.com/ROCm/ATOM/pull/3772) `perf(offload): event-driven tier-load wait ahead of schedule() (no fixed timeout, on by default)` | infra,perf | ? | - |
| - | [#3773](https://github.com/ROCm/ATOM/pull/3773) `perf(pd): negotiated P/D early handoff, overlap the P->D KV transfer with prefill` | infra,perf | ? | - |
| - | [#3774](https://github.com/ROCm/ATOM/pull/3774) `[Sgl Atom][test] Check GDN forward-context step ownership` |  | ? | - |
| - | [#3777](https://github.com/ROCm/ATOM/pull/3777) `perf(dp): let DP ranks idle while their only work is blocked (on by default on P/D prefill)` | infra,perf | ? | - |
| P0 | [#3778](https://github.com/ROCm/ATOM/pull/3778) `[MLA] bf16 sparse prefill: run on mla_decode_fwd, drop asm mla_prefill_fwd` | infra | main | - |
| - | [#3781](https://github.com/ROCm/ATOM/pull/3781) `fix(offload): cap failed-save retries so a broken Store client can't pin requests forever` | bug,infra | ? | - |
| P1 | [#3785](https://github.com/ROCm/ATOM/pull/3785) `[MiniMax-M3] NVFP4 decode: fuse the index top-16 select into aiter (default-on)` | infra,perf,quant,rocm | main | - |
| - | [#3788](https://github.com/ROCm/ATOM/pull/3788) `[MiniMax-M3] gfx950 aiter prefill index-top-16 gate: 512 without emission, a rows×width work gate with it` | infra,rocm | ? | - |
| P1 | [#3810](https://github.com/ROCm/ATOM/pull/3810) `[M3] decode: QKV front chain (1-128 rows, eager and CUDA-graph-captured decode, default-on): fused qkv GEMM + ` | infra,nvidia,perf,quant,rocm | main | - |
| - | [#3813](https://github.com/ROCm/ATOM/pull/3813) `perf(v41 mono): TP8 layer kernel - seam x8 handoff, index select, MoE down take, PV merge` | infra,perf | ? | - |
| - | [#3818](https://github.com/ROCm/ATOM/pull/3818) `feat(mesh): render every chat in Rust, DeepSeek V3.2 / V4 / V4.1 and Kimi-K3 as ATOM renders them` |  | ? | - |
| - | [#3829](https://github.com/ROCm/ATOM/issues/3829) `[Perf Regression] 12 config(s) regressed @ 1ec72552` | bug,perf | ? | - |
| - | [#3837](https://github.com/ROCm/ATOM/pull/3837) `perf(dp): share_cache places a request by the lockstep step time it adds` | infra,perf | ? | - |
| - | [#3838](https://github.com/ROCm/ATOM/pull/3838) `perf(dsv41): indexer: wide block-maxima grid on gfx950, and candidate-source layers pick their top-k inside th` | infra,perf,rocm | ? | - |
| - | [#3839](https://github.com/ROCm/ATOM/pull/3839) `perf(sampler): skip the greedy-row argmax when no request in the batch is greedy` | infra,perf | ? | - |
| - | [#3840](https://github.com/ROCm/ATOM/pull/3840) `fix(api_server): run the front-end workers on jemalloc so their memory stops growing` | bug,infra | ? | - |
| - | [#3847](https://github.com/ROCm/ATOM/pull/3847) `[atomrl] Sync framework plugin integrations` |  | ? | - |
| - | [#3849](https://github.com/ROCm/ATOM/pull/3849) `[atomrl] Keep AtomRL and Lumen CI CPU-only` | infra | ? | - |
| - | [#3851](https://github.com/ROCm/ATOM/pull/3851) `perf(engine): cut decode-step host time: one capture check per epoch, Triton fast launch` | perf,rocm | ? | - |
| - | [#3856](https://github.com/ROCm/ATOM/pull/3856) `perf(minimax-m3): DSpark draft PA: window-sized splits, one plan a pass` | infra,perf | ? | - |
| - | [#3862](https://github.com/ROCm/ATOM/pull/3862) `ci: maintainer-only manual runs; heavy-CI evaluator in shadow mode` | infra | ? | - |
| - | [#3863](https://github.com/ROCm/ATOM/pull/3863) `perf(spec): make a sampled verify step's picks in one aiter launch` | infra,perf,rocm | ? | - |
| - | [#3865](https://github.com/ROCm/ATOM/pull/3865) `[P/D] Send process: a Mooncake producer's send path over a stage's pool` |  | ? | - |
| - | [#3866](https://github.com/ROCm/ATOM/pull/3866) `[P/D] ATOM_PD_SEND_PROCESS: send a MiniMax PP stage's KV from its own process` | infra | ? | - |
| - | [#3868](https://github.com/ROCm/ATOM/pull/3868) `[gfx1250][Qwen3.5] Low-concurrency decode: 9 fewer ops per step (all opt-in)` | rocm | ? | - |
| - | [#3869](https://github.com/ROCm/ATOM/pull/3869) `[gfx1250][Qwen3.5] Mixed prefill + decode steps (opt-in ATOM_MIXED_STEP, numerical)` | rocm | ? | - |
| - | [#3870](https://github.com/ROCm/ATOM/pull/3870) `[Qwen3.5/3.6 recipe] 2026-11-25: GDN verify occupancy, MoE expert lookup, wide router/shared scheduling at c25` |  | ? | - |
| - | [#3871](https://github.com/ROCm/ATOM/issues/3871) `[Perf Regression] 17 config(s) regressed @ f3d0b30f` | bug,perf | ? | - |
| - | [#3875](https://github.com/ROCm/ATOM/pull/3875) `[P/D] PP stages push their Mooncake Store load terminals to the head` | infra | ? | - |
| - | [#3878](https://github.com/ROCm/ATOM/pull/3878) `feat(dsv41 mono): serve EPLB without redundant experts` | infra | ? | - |
| - | [#3884](https://github.com/ROCm/ATOM/pull/3884) `[P/D] Mooncake: register on the GPU's PCIe-local NIC, not rdma<HIP index>` | infra,rocm | ? | - |
| - | [#3887](https://github.com/ROCm/ATOM/pull/3887) `[SGLang] Transfer Native Qwen4Exp QSA and PLE state in PD` |  | ? | - |
| - | [#3892](https://github.com/ROCm/ATOM/pull/3892) `feat(dsv41 mono): run mono decode beside --moe-backend mega` | infra | ? | - |
| - | [#3894](https://github.com/ROCm/ATOM/pull/3894) `[DeepSeek-V4.1] MegaMoE: target layers hand their FP8 shared expert to the routed call (aiter shared_in)` | infra,quant,rocm | ? | - |
| - | [#3900](https://github.com/ROCm/ATOM/issues/3900) `[Perf Regression] 2 config(s) regressed @ 9d5273cd` | bug,perf | ? | - |
| - | [#3901](https://github.com/ROCm/ATOM/pull/3901) `[State] Per-request state sent whole on P/D, and PP stages that hold none` |  | ? | - |
| - | [#3902](https://github.com/ROCm/ATOM/pull/3902) `[Mooncake Store] A per-request state tier: checkpoint images beside the KV` |  | ? | - |
| - | [#3906](https://github.com/ROCm/ATOM/pull/3906) `MiniMax-M3.1: refuse indexer CP under DP attention; gather DSpark per-KV-head rows directly` | infra,perf | ? | - |
| - | [#3907](https://github.com/ROCm/ATOM/pull/3907) `P/D: skip the failed-write hold when no prefill stage wrote the receive` | infra | ? | - |
| - | [#3914](https://github.com/ROCm/ATOM/issues/3914) `[Perf Regression] 2 config(s) regressed @ b7bf63dd` | bug,perf | ? | - |
| - | [#3915](https://github.com/ROCm/ATOM/issues/3915) `[Perf Regression] 13 config(s) regressed @ 6180dbcf` | bug,perf | ? | - |
| - | [#3916](https://github.com/ROCm/ATOM/pull/3916) `[recipe] DeepSeek-V4.1-Flash P/D: how to configure the PRs used (#3772/#3773/#3777/#3854/#3873/#3874), high-co` |  | ? | - |
| P1 | [#3920](https://github.com/ROCm/ATOM/pull/3920) `[DeepSeek-V4.1] Mono TP4: run the 12-row width token parallel (2-request steps 7.67 -> 4.29 ms)` | infra | main | - |
| - | [#3921](https://github.com/ROCm/ATOM/pull/3921) `Fix main CI after #3353: read ATOM_DP_LM_HEAD_MODE at admission instead of a processor attribute` | bug,infra | ? | - |
| - | [#3926](https://github.com/ROCm/ATOM/issues/3926) `[Perf Regression] 1 config(s) regressed @ eb8a8ade` | bug,perf | ? | - |
| - | [#3927](https://github.com/ROCm/ATOM/pull/3927) `[recipe] DeepSeek-V4.1-Flash P/D: report y with the SemiAnalysis InferenceX formula` |  | ? | - |
| - | [#3928](https://github.com/ROCm/ATOM/pull/3928) `ci: keep the SGLang accuracy image cached between cases; pause the scheduled LLM-Booster upload` | infra,risk | ? | - |
| - | [#3932](https://github.com/ROCm/ATOM/pull/3932) `fix(dsv41): use fused mHC initialization in compiled prefill` | bug,infra,perf | ? | - |
| - | [#3933](https://github.com/ROCm/ATOM/pull/3933) `MiniMax-M3.1 gfx1250 C4 decode (11-27): AQ, MoE front + tail, DMF, host trims, streamed LM head; kernels in mo` | perf,rocm | ? | - |
| - | [#3938](https://github.com/ROCm/ATOM/pull/3938) `perf(dsv41): route V4.1 decode steps (<=128 rows) in one launch after the gate GEMM, 48-expert layout included` | infra,perf | ? | - |
| - | [#3939](https://github.com/ROCm/ATOM/pull/3939) `[DSV4.1] DSpark: DP-shard the draft head under ATOM_DP_DRAFT_ARGMAX (bit-identical, measured GEMM pad)` | infra | ? | - |
| - | [#3940](https://github.com/ROCm/ATOM/pull/3940) `perf(dsv41): shared expert MXFP8 input from the FFN seam + silu_and_mul_mxfp8 on the dense path (fewer launche` | infra,perf,quant | ? | - |
| - | [#3942](https://github.com/ROCm/ATOM/pull/3942) `Batch SGLang ReplaySSM materialization with layer-major rings` |  | ? | - |
| P1 | [#3943](https://github.com/ROCm/ATOM/pull/3943) `Use BV16 for small gfx942 ReplaySSM verify grids` | rocm | main | - |
| - | [#3945](https://github.com/ROCm/ATOM/issues/3945) `[Perf Regression] 1 config(s) regressed @ 09e813a8` | bug,perf | ? | - |
| - | [#3948](https://github.com/ROCm/ATOM/pull/3948) `[PP][Kimi-K3] PP mailbox: stage handoff without NCCL send/recv, inside a tray (HIP IPC) and across trays (UALi` | nvidia,rocm | ? | - |
| - | [#3951](https://github.com/ROCm/ATOM/issues/3951) `[Perf Regression] 10 config(s) regressed @ 380aeb8a` | bug,perf | ? | - |
| - | [#3952](https://github.com/ROCm/ATOM/pull/3952) `fix(eplb): skip empty-window rebalances so the P instance of a P/D deployment can use EPLB` | bug,infra | ? | - |
| - | [#3956](https://github.com/ROCm/ATOM/pull/3956) `[Qwen3.5/3.6][gfx1250] A8W4 routed experts with the decode folds, and the 2026-11-21 integration work` | rocm | ? | - |
| - | [#3957](https://github.com/ROCm/ATOM/issues/3957) `[Perf Regression] 10 config(s) regressed @ c543d1bd` | bug,perf | ? | - |
| - | [#3959](https://github.com/ROCm/ATOM/pull/3959) `[Qwen 3.8] Midstep checkpoints write the PLE windows; a prefill is no longer cut at every prompt end` | infra | ? | - |
| P0 | [#3967](https://github.com/ROCm/ATOM/issues/3967) `[Bug] Sampler: a batch mixing top_k and no-top_k requests (no top_p) aborts every TP worker (HSA 0x1016)` |  | ? | - |
| - | [#3968](https://github.com/ROCm/ATOM/issues/3968) `[Perf Regression] 18 config(s) regressed @ c543d1bd` | bug,perf | ? | - |
| - | [#3970](https://github.com/ROCm/ATOM/issues/3970) `[Perf Regression] 6 config(s) regressed @ c543d1bd` | bug,perf | ? | - |
| P1 | [#3972](https://github.com/ROCm/ATOM/pull/3972) `[k3-455-dev] MLA gfx1250 chunked prefill: merge context chunks inside the FMHA (carry_state)` | rocm | k3-455-dev | - |
| P1 | [#3973](https://github.com/ROCm/ATOM/pull/3973) `[k3-455-dev] MLA cached-prefix single pass: gather K/V straight to FP8` | quant | k3-455-dev | - |
| - | [#3974](https://github.com/ROCm/ATOM/pull/3974) `[k3-455-dev] Kimi-K3 gfx1250 attn_res Gluon kernel: FMA row math, persistent TDM ring` | perf,rocm | ? | - |
| - | [#3976](https://github.com/ROCm/ATOM/pull/3976) `[P/D] Early handoff: answer when P schedules the prefill; default on (follow-up to #3773)` | infra | ? | - |
| - | [#3981](https://github.com/ROCm/ATOM/pull/3981) `Docker: update Triton pin to 3.9.0 release-1031 build` | infra,rocm | ? | - |
| - | [#3983](https://github.com/ROCm/ATOM/pull/3983) `ci(atomesh): a held-node submit mode for sites whose QOS is used up by hold jobs` | infra | ? | - |
| - | [#3984](https://github.com/ROCm/ATOM/pull/3984) `docs(recipe): DeepSeek-V4.1-Flash P/D — P90 E2E interactivity, c1280 points, early-handoff env (#3773/#3976)` |  | ? | - |
| - | [#3986](https://github.com/ROCm/ATOM/pull/3986) `perf(minimax-m3): no dense decode metadata when every attention layer is sparse` | perf | ? | - |
| - | [#3997](https://github.com/ROCm/ATOM/pull/3997) `fix(moriio): bounded-memory verify digests` | bug,infra,rocm | ? | - |
| - | [#4005](https://github.com/ROCm/ATOM/issues/4005) `[Perf Regression] 15 config(s) regressed @ 27529b88` | bug,perf | ? | - |
| - | [#4006](https://github.com/ROCm/ATOM/issues/4006) `[Perf Regression] 17 config(s) regressed @ 3c03a0be` | bug,perf | ? | - |
| - | [#4008](https://github.com/ROCm/ATOM/pull/4008) `[gfx1250][Qwen3.5] Attention-gate fold hook: pass aiter's output_mx32 through` | rocm | ? | - |
| - | [#4009](https://github.com/ROCm/ATOM/pull/4009) `[Qwen3.5/3.6 recipe] 2026-11-30: 3D attention KV cache hint and token-split programs at c1024 (+2.0%)` | perf | ? | - |
| - | [#4019](https://github.com/ROCm/ATOM/issues/4019) `[Perf Regression] 1 config(s) regressed @ 3c03a0be` | bug,perf | ? | - |
| - | [#4021](https://github.com/ROCm/ATOM/pull/4021) `[Kimi-K3][test] attn_res compat test: stub the keyword form of gluon.jit (2 failures on k3-455-dev)` | rocm | ? | - |
| - | [#4022](https://github.com/ROCm/ATOM/issues/4022) `[Perf Regression] 1 config(s) regressed @ 3c03a0be` | bug,perf | ? | - |
| P0 | [#4023](https://github.com/ROCm/ATOM/pull/4023) `[Kimi-K3][recipe] 455-k3-recipe.md as run on 12-01: 1P1D on e15, c1024 747 tok/s/GPU (ASM prefill until LLM-Bo` |  | k3-455-dev | - |
| - | [#4024](https://github.com/ROCm/ATOM/issues/4024) `[Perf Regression] 3 config(s) regressed @ f3f9a296` | bug,perf | ? | - |
| - | [#4025](https://github.com/ROCm/ATOM/pull/4025) `[DP] No empty batch for an idle rank's LM head and sampler` | infra | ? | - |
| - | [#4026](https://github.com/ROCm/ATOM/pull/4026) `ci: report each unit test's and each test file's duration` | infra | ? | - |
| - | [#4028](https://github.com/ROCm/ATOM/pull/4028) `[Kimi-K3][recipe] 455-k3 benchmark on the MLPerf Endpoints v1.0 method (drop the old debug method)` | perf | ? | - |
| - | [#4029](https://github.com/ROCm/ATOM/issues/4029) `[Perf Regression] 1 config(s) regressed @ 3c03a0be` | bug,perf | ? | - |
| - | [#4030](https://github.com/ROCm/ATOM/pull/4030) `[SGLang] Use AITER for Qwen4Exp greedy target argmax on gfx942` | rocm | ? | - |
| - | [#4032](https://github.com/ROCm/ATOM/pull/4032) `[DeepSeek-V4.1] Mono: one build plan, fail-closed checks, TP8 / DEP8 latency round` | infra,perf | ? | - |
| - | [#4040](https://github.com/ROCm/ATOM/pull/4040) `[vLLM Plugin] Add unified_attention decode fallback for non-Gluon GPUs (RDNA4 / gfx1201)` | infra,rocm | ? | - |
| - | [#4041](https://github.com/ROCm/ATOM/pull/4041) `[atomrl] Add Lumen DeepSpeed support` | perf | ? | - |
| - | [#4044](https://github.com/ROCm/ATOM/pull/4044) `fix(pd): do not block ready Mooncake rails while another rail initializes` | bug,infra | ? | - |
| - | [#4046](https://github.com/ROCm/ATOM/pull/4046) `recipes: 455-k3 1P1D — MLPerf Endpoints v1.0 numbers (E17), P KDA transfer slots, D front ends / KV headroom, ` |  | ? | - |
| - | [#4048](https://github.com/ROCm/ATOM/pull/4048) `recipes: 455-k3 — pin the E17 runs' code to commits on GitHub; the listed PRs have landed` | infra | ? | - |
| - | [#4049](https://github.com/ROCm/ATOM/pull/4049) `ci: run the non-GPU unit tests in 3 xdist shards; no lasting os.environ write in atom/` | infra | ? | - |
| P1 | [#4064](https://github.com/ROCm/ATOM/pull/4064) `perf(pd): fence a Mooncake decode's write requests with a stream event, not a device synchronize` | infra,perf | main | - |
| - | [#4074](https://github.com/ROCm/ATOM/pull/4074) `fix(dp): make the share_cache lockstep rule opt-in (--dp-share-cache-lockstep)` | bug,infra,perf | ? | - |
| - | [#4075](https://github.com/ROCm/ATOM/pull/4075) `Fix required CI gate check names` | bug,infra | ? | - |
| - | [#4084](https://github.com/ROCm/ATOM/pull/4084) `perf(kv_events): a Store load reports its blocks as one event` | infra,perf | ? | - |
| - | [#4087](https://github.com/ROCm/ATOM/pull/4087) `Profile DP-unified decode before sizing KV` | infra | ? | - |
| P0 | [#4100](https://github.com/ROCm/ATOM/pull/4100) `[MiniMax-M3.1] Sparse prefill on the GQA-16 ASM kernel; gfx950 prefill selector from 160 blocks and a post-red` | infra,perf,quant,rocm | main | - |
| - | [#4103](https://github.com/ROCm/ATOM/pull/4103) `fix(qwen38 mono): parse the MFMA neg-modifier attribute in both FlyDSL syntaxes` | bug,rocm | ? | - |
| - | [#4104](https://github.com/ROCm/ATOM/pull/4104) `perf(dsv41): DSpark draft tail: one-launch prologue, in-place window+block attention, lean greedy head` | infra,perf | ? | - |
| - | [#4106](https://github.com/ROCm/ATOM/pull/4106) `[k3-455-dev] Kimi-K3 c192: P/D hand-off fix (P_TRANSFER_SLOTS=0), DSpark draft window, per-request log, MoRIIO` | bug,rocm | ? | - |
| P1 | [#4108](https://github.com/ROCm/ATOM/pull/4108) `[DeepSeek-V4.1] Engram: look a decode step's rows up inline, off the side stream` | infra | main | - |
| - | [#4112](https://github.com/ROCm/ATOM/pull/4112) `[recipe] DeepSeek-V4.1-Flash P/D: best measured config per concurrency up to c2048 (latest stack)` |  | ? | - |
| P0 | [#4114](https://github.com/ROCm/ATOM/pull/4114) `[P/D] A receive writes only pages D owns, and admission charges them` | infra | main | - |
| P1 | [#4119](https://github.com/ROCm/ATOM/pull/4119) `[P/D] Mooncake: write block runs contiguous on both P and D as one RDMA descriptor per region` | infra | main | - |
| - | [#4127](https://github.com/ROCm/ATOM/pull/4127) `[MiniMax-M3.1] P/D prefill PP stage boundary over HIP IPC: SDMA copies into the next stage's ring, 2x in-fligh` | infra,rocm | ? | - |
| - | [#4129](https://github.com/ROCm/ATOM/pull/4129) `[455-CI] Node and tuned-table checks, and a GEMM A/B for regressions` | bug,infra,perf | ? | - |
| - | [#4134](https://github.com/ROCm/ATOM/pull/4134) `test(offload): fix flaky save-abandon test from #3781 (start the fake scheduler clock on a whole second)` | bug | ? | - |
| - | [#4139](https://github.com/ROCm/ATOM/pull/4139) `Fix pre-checkin failure from #3810: init qkv_chain_codes in prefill token-graph test` | bug | ? | - |
| - | [#4141](https://github.com/ROCm/ATOM/pull/4141) `ci: V4-Pro / Kimi-K3 accuracy nightly; unit-suite audit and two RPC/DSpark fixes` | infra,risk | ? | - |
| - | [#4142](https://github.com/ROCm/ATOM/pull/4142) `Check the second gc freeze by membership, not by the frozen count` |  | ? | - |
| P1 | [#4146](https://github.com/ROCm/ATOM/pull/4146) `fix(pd): a chunked source's terminal timeout waits for its claimed readers (gpt-oss 1P1D accuracy since #3976)` | bug,infra,risk | main | - |
| - | [#4160](https://github.com/ROCm/ATOM/pull/4160) `[Qwen4] Support Qwen4-35B-A3B` |  | ? | - |

### ATOM — Open / submitted (161 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| - | [#3918](https://github.com/ROCm/ATOM/issues/3918) `[RFC][Feature]: AtomRL Insight, full-stack RL observability and performance analysis` | perf | ? | - |
| - | [#3919](https://github.com/ROCm/ATOM/pull/3919) `feat(kv): Mooncake P/D over a shared umbp_pool, and scheduling for cross-rank prefix copies` |  | ? | - |
| P1 | [#3922](https://github.com/ROCm/ATOM/pull/3922) `Perf/kda conv1d opt` | perf | main | - |
| - | [#3923](https://github.com/ROCm/ATOM/pull/3923) `[PP] Draft K3 same-host IPC transport with CPU completion messages` |  | ? | - |
| - | [#3925](https://github.com/ROCm/ATOM/pull/3925) `review-pr: add N7 from ATOM#3353 — no mode-specific attributes on common engine objects` | infra | ? | - |
| P1 | [#3929](https://github.com/ROCm/ATOM/pull/3929) ` [rollout] Requantize FP8 experts in an RL weight sync` | quant | main | - |
| P0 | [#3930](https://github.com/ROCm/ATOM/pull/3930) `MiniMax-M3.1: MegaMoE decode with SwiGLU-OAI, per-model BF16 combine wire, MegaMoE on every step; quant from t` | infra,quant | main | - |
| - | [#3931](https://github.com/ROCm/ATOM/pull/3931) `perf(minimax-m3): opt-in FlyDSL decode indexer on the NVFP4 index cache (ATOM_M3_DECODE_INDEX_TOPK_FLYDSL)` | perf,quant,rocm | ? | - |
| - | [#3934](https://github.com/ROCm/ATOM/pull/3934) `perf(lm-head): TDM-streamed LM head for decode rows on gfx1250` | perf,rocm | ? | - |
| - | [#3935](https://github.com/ROCm/ATOM/pull/3935) `[MiniMax-M3.1] gfx1250 C4 decode launches under mono/gfx1250 (tracking draft)` | rocm | ? | - |
| - | [#3937](https://github.com/ROCm/ATOM/pull/3937) `[atomrl] GRPOPerf: NeMo-RL v0.8's GRPO performance cases on MI355X, running NeMo-RL's GRPO` | perf,rocm | ? | - |
| - | [#3944](https://github.com/ROCm/ATOM/pull/3944) `fix(engram): mark the page-locked host shards MADV_NOHUGEPAGE` | bug | ? | - |
| - | [#3946](https://github.com/ROCm/ATOM/pull/3946) `feat(mesh): UMBP share groups 1/2 — ATOM's reports and the router's events, index and monitoring` | infra | ? | - |
| - | [#3949](https://github.com/ROCm/ATOM/pull/3949) `[PP][Kimi-K3] PP mailbox: stage handoff without NCCL send/recv, inside a tray (HIP IPC) and across trays (UALi` | nvidia,rocm | ? | - |
| P1 | [#3950](https://github.com/ROCm/ATOM/pull/3950) `mono(v41, gfx950): follow in-place weight updates on the layer-kernel and hi decode paths` | infra,perf,rocm | main | - |
| - | [#3953](https://github.com/ROCm/ATOM/pull/3953) `test(mesh): decode least_load on vLLM P/D streaming` |  | ? | - |
| - | [#3958](https://github.com/ROCm/ATOM/issues/3958) `[Perf] MiniMax-M3.1 PD: FlyDSL kernels JIT-compile in memory on first use of each config per process, which st` | perf,rocm | ? | - |
| - | [#3960](https://github.com/ROCm/ATOM/pull/3960) `[feat] Extensions: entry-point loader (ATOM_EXTENSIONS), extensions key the compile and weight caches` |  | ? | - |
| - | [#3961](https://github.com/ROCm/ATOM/pull/3961) `[feat] pause_generation(mode="drain") and CoreManager.drained(): running requests finish, new ones are held` |  | ? | - |
| - | [#3971](https://github.com/ROCm/ATOM/pull/3971) ` fix(moe): run 128x128 block-FP8 experts on aiter's Triton MoE GEMM on gfx1250` | bug,quant,rocm | ? | - |
| - | [#3975](https://github.com/ROCm/ATOM/pull/3975) `[Draft][Feat] ATOMesh + vllm moriio WRITE mode` | rocm | ? | - |
| - | [#3977](https://github.com/ROCm/ATOM/pull/3977) `fix(openai): abort a stream whose client leaves while it waits in send` | bug | ? | - |
| - | [#3978](https://github.com/ROCm/ATOM/pull/3978) `recipes: the M3.1 P/D Store recipe runs in an image without iproute2` |  | ? | - |
| - | [#3979](https://github.com/ROCm/ATOM/pull/3979) `fix(mesh): serve a prefill DP rank registered after the ATOM PD router starts` | bug | ? | - |
| - | [#3980](https://github.com/ROCm/ATOM/pull/3980) `[AtomRL] Add score centering for vLLM rollout, plus Megatron trainer memory fixes` |  | ? | - |
| - | [#3982](https://github.com/ROCm/ATOM/pull/3982) `fix(dsv4 mono): read launch params from JitFunction.func, not _original_func` | bug | ? | - |
| - | [#3987](https://github.com/ROCm/ATOM/pull/3987) `feat(sglang): support Qwen4Exp PD prefill prefix caching` |  | ? | - |
| - | [#3988](https://github.com/ROCm/ATOM/pull/3988) `docs(eplb): an EPLB guide: policies, schedule, which policy where, cases` |  | ? | - |
| - | [#3989](https://github.com/ROCm/ATOM/pull/3989) `[AtomRL] Load FSDP2 shards from CPU with parameter offload` |  | ? | - |
| - | [#3990](https://github.com/ROCm/ATOM/pull/3990) `fix(pd): MoRIIO transfers wait for the forwards that write their blocks` | bug,rocm | ? | - |
| - | [#3991](https://github.com/ROCm/ATOM/pull/3991) `feat(mesh): follow native vLLM workers' KV events for cache_aware --kv-events` |  | ? | - |
| - | [#3992](https://github.com/ROCm/ATOM/pull/3992) `feat(kimi-k3.1): land a PP stage's MLA rows and KDA state on a DCP decode` |  | ? | - |
| P1 | [#3993](https://github.com/ROCm/ATOM/pull/3993) `perf(moe): use measured gfx942 TopK cutoff and consistent FTZ` | perf,rocm | main | - |
| P1 | [#3994](https://github.com/ROCm/ATOM/pull/3994) `Use measured row limits for Qwen4Exp hyper-connections on gfx942` | rocm | main | - |
| - | [#3995](https://github.com/ROCm/ATOM/pull/3995) `Fuse SGLang Qwen4Exp QSA page-table metadata fill` | perf | ? | - |
| P0 | [#3996](https://github.com/ROCm/ATOM/pull/3996) `fix(compile): key the torch.compile cache on the traced graph` | bug,perf | main | - |
| - | [#3999](https://github.com/ROCm/ATOM/pull/3999) `test` |  | ? | - |
| - | [#4000](https://github.com/ROCm/ATOM/pull/4000) `[feat] dp_sync: a utility command that runs the model's collectives runs in the same busy-loop round on every ` |  | ? | - |
| - | [#4001](https://github.com/ROCm/ATOM/pull/4001) `[DeepSeek-V4.1] Mono TP8: run kernel, Engram projection in the layer before, plain index lists, L20 compressor` | infra,perf | ? | - |
| - | [#4003](https://github.com/ROCm/ATOM/pull/4003) `feat(kv): integrate UMBP sharing with MORIIO FABRIC P/D` | rocm | ? | - |
| - | [#4004](https://github.com/ROCm/ATOM/pull/4004) `perf(muse-spark): overlap MoE pre-expert preparation with routing on alt stream` | perf | ? | - |
| - | [#4011](https://github.com/ROCm/ATOM/pull/4011) `feat(v41): DeepSeek-V4.1 P/D over MoRI-IO` | rocm | ? | - |
| - | [#4012](https://github.com/ROCm/ATOM/pull/4012) `feat(kv): MoRI-IO P/D over a shared umbp_pool, and scheduling for cross-rank prefix copies` | rocm | ? | - |
| - | [#4013](https://github.com/ROCm/ATOM/pull/4013) `perf(kv): a pass waits for the pool copies it has started and uses them in the same pass` | perf | ? | - |
| - | [#4014](https://github.com/ROCm/ATOM/pull/4014) `feat(pd): DeepSeek-V4.1 over MoRI-IO keeps the prefix the decode holds, and takes it from a shared pool` | rocm | ? | - |
| - | [#4018](https://github.com/ROCm/ATOM/pull/4018) `[atomrl] Lumen example: SimWAM Wan2.2 VAE at NAVSIM GRPO shapes on aiter Triton and FlyDSL convolutions` | rocm | ? | - |
| - | [#4027](https://github.com/ROCm/ATOM/pull/4027) `feat(metrics): report early producer lifecycle through connector statistics` |  | ? | - |
| - | [#4031](https://github.com/ROCm/ATOM/pull/4031) `[atomrl] Qwen3-8B and Qwen3-30B-A3B train-inference logprob consistency` |  | ? | - |
| - | [#4033](https://github.com/ROCm/ATOM/pull/4033) `[atomrl] SimWAM NAVSIM FlowGRPO example, its Lumen SDPA/norm switches, single-rank trainer fixes and navtest e` |  | ? | - |
| - | [#4034](https://github.com/ROCm/ATOM/pull/4034) `[atomrl] SimWAM NAVSIM: exact gate, Triton RoPE, RMSNorm backward and LayerNorm + modulate on AITER ops` | rocm | ? | - |
| - | [#4036](https://github.com/ROCm/ATOM/pull/4036) `feat(kimi-k3): static expert placement from a file (ATOM_EXPERT_PLACEMENT)` |  | ? | - |
| - | [#4038](https://github.com/ROCm/ATOM/pull/4038) `[fix] Sleep / wake on DeepSeek-V4.1: a KV pool the attention builder owns` | bug | ? | - |
| - | [#4039](https://github.com/ROCm/ATOM/pull/4039) `[fix] Releasing only the KV pool holds the engine until it is resumed` | bug | ? | - |
| - | [#4042](https://github.com/ROCm/ATOM/pull/4042) `[MUSE] enable draft model` |  | ? | - |
| - | [#4043](https://github.com/ROCm/ATOM/pull/4043) `perf(qwen38): QSA decode preprocessing and sparse-attention tail as gfx1250 kernels` | perf,rocm | ? | - |
| - | [#4047](https://github.com/ROCm/ATOM/pull/4047) `feat(pd): DeepSeek-V4.1 over MoRIIO fabric: move the STATE slot with the KV` | rocm | ? | - |
| - | [#4050](https://github.com/ROCm/ATOM/pull/4050) `pd_admission: KV-aware admission on a MoRIIO consumer with per-request state` | rocm | ? | - |
| - | [#4051](https://github.com/ROCm/ATOM/pull/4051) `scheduler: re-pull a preempted P/D request from its producer (--preemption-mode repull)` |  | ? | - |
| - | [#4052](https://github.com/ROCm/ATOM/pull/4052) `scheduler: preempt by swap to host memory (--preemption-mode swap)` |  | ? | - |
| - | [#4053](https://github.com/ROCm/ATOM/pull/4053) `feat(models): add GLM-OCR and WeMM-Video (image, audio, video); fix Qwen3.5 ViT scope and tied head` | bug | ? | - |
| - | [#4054](https://github.com/ROCm/ATOM/pull/4054) `fix(layernorm): add Wave32 Triton fallback for GemmaRMSNorm on RDNA (gfx1201)` | bug,rocm | ? | - |
| - | [#4055](https://github.com/ROCm/ATOM/pull/4055) `fix(attention): add Wave32 Triton 5D-SHUFFLE run_pa_decode fallback for RDNA4 (gfx1201)` | bug,rocm | ? | - |
| - | [#4056](https://github.com/ROCm/ATOM/pull/4056) `[atomesh] Rust frontend: /health, /metrics and the engine's routes from the engine, completion timing, Jinja r` |  | ? | - |
| - | [#4057](https://github.com/ROCm/ATOM/pull/4057) `[atomesh] Rust frontend: logprobs, streamed n > 1, grammar-held output, OpenAI error bodies` |  | ? | - |
| - | [#4058](https://github.com/ROCm/ATOM/pull/4058) `[atomesh] Rust frontend: /v1/messages, /v1/responses, /beta prefix completion and FIM` |  | ? | - |
| - | [#4059](https://github.com/ROCm/ATOM/pull/4059) `perf(dsv4): write wo_a's fp8 input from the gfx1250 ASM attention epilogue` | perf,quant,rocm | ? | - |
| - | [#4061](https://github.com/ROCm/ATOM/pull/4061) `[Kimi-K3.1] DSA prefill under DCP: host prep, one-tile filter, cast-only q tail, device work plan, sampled sta` |  | ? | - |
| - | [#4062](https://github.com/ROCm/ATOM/pull/4062) `[AtomRL] Load tied-embedding checkpoints that omit lm_head.weight` |  | ? | - |
| - | [#4063](https://github.com/ROCm/ATOM/pull/4063) `[AtomRL] Insight P1: RL observability core, trainer instrumentation and RTL profiler plugin` |  | ? | - |
| - | [#4065](https://github.com/ROCm/ATOM/issues/4065) `[Perf Regression] 2 config(s) regressed @ 16a45e52` | bug,perf | ? | - |
| - | [#4066](https://github.com/ROCm/ATOM/issues/4066) `[RFC][Feature]: siphon, pull-based weight sync for AtomRL` |  | ? | - |
| P1 | [#4067](https://github.com/ROCm/ATOM/issues/4067) `[Perf Regression] 8 config(s) regressed @ 2b40c34b` | bug,perf | ? | - |
| - | [#4068](https://github.com/ROCm/ATOM/pull/4068) `fix(lmcache): allocate raw KV and state as opaque EC_TD records` | bug,infra | ? | - |
| P1 | [#4069](https://github.com/ROCm/ATOM/pull/4069) `[MiniMax-M3.1] TP1 decoder layer: fused add+RMSNorm with MXFP8 outputs, one-kernel MXFP8 quant, SwiGLU+MXFP8, ` | infra,perf,quant,rocm | main | - |
| - | [#4070](https://github.com/ROCm/ATOM/pull/4070) `[MiniMax-M3.1] TP1 prefill: MXFP8 GEMMs read preshuffled e8m0 activation and weight scales` | infra,quant | ? | - |
| - | [#4073](https://github.com/ROCm/ATOM/pull/4073) `perf(minimax-m3): routed-first also on the gate GEMM path (EP decode)` | perf | ? | - |
| - | [#4077](https://github.com/ROCm/ATOM/issues/4077) `[Feature]: Warm Qwen GDN short-tail specializations with scratch state` |  | ? | - |
| - | [#4078](https://github.com/ROCm/ATOM/pull/4078) `feat(ergo): Amazon Ergo (ErgoForCausalLM), MXFP4 text path` | quant | ? | - |
| - | [#4079](https://github.com/ROCm/ATOM/pull/4079) `[atomrl] doc: refresh AtomRL docs with current examples, features and roadmap` |  | ? | - |
| - | [#4080](https://github.com/ROCm/ATOM/pull/4080) `[feat] recapture: drain, record the CUDA graphs again in place, all-engines vote; a failed capture degrades to` | nvidia | ? | - |
| - | [#4081](https://github.com/ROCm/ATOM/pull/4081) `[KV offload] lmcache_mp: backend protocol (mp/api.py), in-repo LMCache backend, conformance kit` | infra | ? | - |
| - | [#4082](https://github.com/ROCm/ATOM/pull/4082) `feat(mesh): --dp-aware-pools names the pools whose DP ranks the router addresses` | infra | ? | - |
| - | [#4083](https://github.com/ROCm/ATOM/pull/4083) `feat(mesh): --least-load-order requests places decode by in-flight requests first` |  | ? | - |
| - | [#4088](https://github.com/ROCm/ATOM/pull/4088) `feat(mesh): dp_sticky places a new session on its parent session's worker` |  | ? | - |
| - | [#4089](https://github.com/ROCm/ATOM/pull/4089) `feat(mesh): dp_sticky places new prefill sessions by in-flight prefill load` |  | ? | - |
| - | [#4090](https://github.com/ROCm/ATOM/pull/4090) `feat(mesh): vLLM MoRI-IO prefill DP, heterogeneous TP and spanning DP pools` | rocm | ? | - |
| - | [#4091](https://github.com/ROCm/ATOM/pull/4091) `fix(mesh): MoRI-IO READ stops dispatching to an unreadable prefill pool; WRITE keeps serve-config pods for leg` | bug,rocm | ? | - |
| - | [#4094](https://github.com/ROCm/ATOM/pull/4094) `[Kimi-K3.1] recipe: agentic serving configuration (draft)` |  | ? | - |
| - | [#4095](https://github.com/ROCm/ATOM/pull/4095) `[MiniMax-M3.1] TP1 prefill: MoE per-route rows summed in the next layer's norm, MXFP4 MoE input from the post ` | infra,quant | ? | - |
| - | [#4102](https://github.com/ROCm/ATOM/pull/4102) `[Kimi-K3.1] Run the released DSpark drafter: sliding-window GQA with its KV in a window ring` | infra | ? | - |
| - | [#4105](https://github.com/ROCm/ATOM/pull/4105) `feat(pd): DeepSeek-V4.1: admit a MoRIIO fabric producer beside the Mooncake Store` | rocm | ? | - |
| P1 | [#4107](https://github.com/ROCm/ATOM/pull/4107) `perf(engine): P/D decode consumer places and moves sessions by decode load` | perf | main | - |
| - | [#4109](https://github.com/ROCm/ATOM/issues/4109) `[CI] atom-nightly-deadline 空 run 列表导致静默 exit 1：连续 8 轮红，cancel 逻辑不执行` | infra | ? | - |
| - | [#4110](https://github.com/ROCm/ATOM/issues/4110) `[CI] oot_models_accuracy.json: Llama-3.1-405B model_path 非法，周二 nightly 必挂` | infra,risk | ? | - |
| - | [#4111](https://github.com/ROCm/ATOM/issues/4111) `[CI] docker-release: Build Docker image 无 pip 重试，cupy wheel 断连即失败` | infra | ? | - |
| P0 | [#4113](https://github.com/ROCm/ATOM/pull/4113) `fix(triton): keep eps FP32 in the Q/K and weight-free RMSNorm kernels under torch.compile` | bug,perf,rocm | main | - |
| - | [#4115](https://github.com/ROCm/ATOM/pull/4115) `[ATOM gRPC] The server accepts a client's keepalive pings on a quiet connection` |  | ? | - |
| - | [#4116](https://github.com/ROCm/ATOM/pull/4116) `[ATOM gRPC] atomesh: a pair over gRPC charges its prefill the plan's prompt tokens` |  | ? | - |
| - | [#4117](https://github.com/ROCm/ATOM/pull/4117) `[DSV4.1 Mono] standalone paged indexer: multi-CTA long-row selection, wide steps, TP fixes` |  | ? | - |
| - | [#4118](https://github.com/ROCm/ATOM/pull/4118) `[ATOM gRPC] P/D early handoff over atom.grpc.v1 (engine and atomesh)` |  | ? | - |
| - | [#4120](https://github.com/ROCm/ATOM/issues/4120) `[MI455 A0] DeepSeek-V4.1 MonoKernel handoff times out with a 256-CTA grid on 192 CUs` |  | ? | - |
| - | [#4121](https://github.com/ROCm/ATOM/issues/4121) `[MI455 A0] DeepSeek-V4-Pro needs a fallback when sparse prefill ASM is selected for decode` |  | ? | - |
| - | [#4122](https://github.com/ROCm/ATOM/issues/4122) `[MI455 A0] DeepSeek R1 needs an A0 fallback for shuffled FP8 MLA decode` | quant | ? | - |
| - | [#4123](https://github.com/ROCm/ATOM/pull/4123) `feat(encoder-only): /start_profile and /stop_profile trace the encoder` |  | ? | - |
| P0 | [#4124](https://github.com/ROCm/ATOM/issues/4124) `[Perf Regression] 11 config(s) regressed @ 0d1da623` | bug,perf | ? | - |
| - | [#4125](https://github.com/ROCm/ATOM/pull/4125) `[Model] Add multi-family DFlash2 speculative decoding` |  | ? | - |
| P1 | [#4126](https://github.com/ROCm/ATOM/pull/4126) `[gfx1250] DeepSeek-V4.1 mono: ask the runtime whether the step can run (fixes #4120), and never hand out a tim` | infra,rocm | main | - |
| - | [#4128](https://github.com/ROCm/ATOM/pull/4128) `perf(minimax-m3): take the greedy Markov block at TP 1 too` | perf | ? | - |
| - | [#4131](https://github.com/ROCm/ATOM/pull/4131) `[P/D] DeepSeek-V4.1 over MoRIIO fabric read: receive only the KV suffix D lacks (ATOM_PD_DELTA_STATEFUL_RECEIV` | rocm | ? | - |
| - | [#4132](https://github.com/ROCm/ATOM/pull/4132) `perf(minimax-m3): DSpark Markov block on the DP vocab shards under DP attention` | perf | ? | - |
| - | [#4133](https://github.com/ROCm/ATOM/pull/4133) `test(moe): the router-weight routing under DP attention (EP all2all, TP gather)` |  | ? | - |
| - | [#4135](https://github.com/ROCm/ATOM/pull/4135) `[atomrl] Kimi K3 DSpark draft distillation in bf16` |  | ? | - |
| - | [#4136](https://github.com/ROCm/ATOM/pull/4136) `[atomrl] Kimi K3 DSpark draft distillation in MXFP4` | quant | ? | - |
| - | [#4137](https://github.com/ROCm/ATOM/pull/4137) `[atomrl] Kimi K3.1 Pro DSpark draft distillation in bf16` |  | ? | - |
| - | [#4138](https://github.com/ROCm/ATOM/issues/4138) `[Tracking] Kimi-K3 P/D GPU runs for #3901: TP8 to TP8/DCP8 (main vs head) and PP8 x TP1 to TP8/DCP8` |  | ? | - |
| - | [#4140](https://github.com/ROCm/ATOM/pull/4140) `[P/D] PP producer: keep no saved prefill on a stage` |  | ? | - |
| P0 | [#4143](https://github.com/ROCm/ATOM/pull/4143) `[DSV4.1] gfx942: HIP split-KV sparse attention over the FP8 KV cache, from 6 query tokens a call` | perf,quant,rocm | main | - |
| - | [#4144](https://github.com/ROCm/ATOM/pull/4144) `[k3-455-dev] State checkpoint: a turn that files no anchor past its restore keeps that image` |  | ? | - |
| - | [#4145](https://github.com/ROCm/ATOM/pull/4145) `[k3-455-dev] umbp_store on the Kimi-K3 prefill node: UMBP DRAM tier for MLA KV and KDA images, PP8 over two tr` |  | ? | - |
| - | [#4147](https://github.com/ROCm/ATOM/pull/4147) `feat(mesh): KV events follow a hybrid model's full-attention group (DeepSeek-V4.1 on vLLM)` | infra | ? | - |
| P0 | [#4150](https://github.com/ROCm/ATOM/pull/4150) `fix(mla): a captured verify gives each request q keys, not one (TP1 / DP-attention spec decode)` | bug | main | - |
| - | [#4152](https://github.com/ROCm/ATOM/pull/4152) `[P/D] Send process: warmup forwards before the process starts are no-ops` | infra | ? | - |
| P1 | [#4161](https://github.com/ROCm/ATOM/pull/4161) `[k3-455-dev] Kimi-K3: restore the KDA in_proj split and the f_a quant fold in _forward_impl (lost in the 12-03` | quant | k3-455-dev | - |
| P1 | [#4163](https://github.com/ROCm/ATOM/pull/4163) `[MiniMax-M3] #3788 follow-up: one gfx950 prefill selector rule for every head count; docs, nits, M3.1 NVFP4 GS` | infra,quant,rocm | main | - |
| - | [#4164](https://github.com/ROCm/ATOM/pull/4164) `[Muse Spark] gfx1250: run the BF16 expert layers on AITER's grouped a16w16 GEMMs` | rocm | ? | - |
| - | [#4165](https://github.com/ROCm/ATOM/pull/4165) `[Muse Spark] gfx1250: router logits from one BF16 GEMM, top-8 from AITER grouped top-k` | rocm | ? | - |
| - | [#4166](https://github.com/ROCm/ATOM/pull/4166) `[Muse Spark] gfx1250: project QKV and the attention output gate in one BF16 GEMM` | rocm | ? | - |
| - | [#4167](https://github.com/ROCm/ATOM/pull/4167) `[Muse Spark] Log which experts each rank owns under expert parallel` |  | ? | - |
| - | [#4168](https://github.com/ROCm/ATOM/pull/4168) `[Muse Spark] gfx1250: load the prefill kernels on every rank before the first collective` | perf,rocm | ? | - |
| - | [#4169](https://github.com/ROCm/ATOM/pull/4169) `[Muse Spark] DFlash2 block draft for DSpark speculative decoding` |  | ? | - |
| - | [#4170](https://github.com/ROCm/ATOM/pull/4170) `[KV offload] Keep a draft's fixed per-tensor K/V scale out of the offloaded pages` | quant | ? | - |
| - | [#4171](https://github.com/ROCm/ATOM/pull/4171) `[Muse Spark] gfx1250: fused Q/K norm, RoPE and BF16 cache write on the paged-attention path` | perf,rocm | ? | - |
| - | [#4172](https://github.com/ROCm/ATOM/pull/4172) `[Muse Spark] gfx1250 TP4: dispatch the MXFP4 experts once per token and keep the eight slots` | quant,rocm | ? | - |
| - | [#4174](https://github.com/ROCm/ATOM/pull/4174) `[atomesh] share_cache routing for prefill and regular pools; --engine-decode-rank` |  | ? | - |
| - | [#4175](https://github.com/ROCm/ATOM/pull/4175) `[ATOM gRPC] Session: less work per request in the API process (prompt ids, hash chain, KV block ids)` |  | ? | - |
| P0 | [#4177](https://github.com/ROCm/ATOM/pull/4177) `feat(moe): ATOM_MEGA_MOE_QUANT selects MegaMoE a8w4 or a4w4 activations` | quant | main | - |
| P1 | [#4178](https://github.com/ROCm/ATOM/pull/4178) `feat(eplb): learn the placement on decode load for a P/D decode instance` |  | main | - |
| P1 | [#4179](https://github.com/ROCm/ATOM/issues/4179) `[Perf Regression] 11 config(s) regressed @ 47afc135` | bug,perf | ? | - |
| - | [#4180](https://github.com/ROCm/ATOM/pull/4180) `[Kimi-K3.1] Mono DSA indexer: kernel options that keep the selection (split from #3895)` | perf | ? | - |
| - | [#4181](https://github.com/ROCm/ATOM/pull/4181) `[Kimi-K3.1] Mono K1: lean staging for the K4 widths that spill (split from #3895)` |  | ? | - |
| - | [#4182](https://github.com/ROCm/ATOM/pull/4182) `fix(mesh): a vLLM prefill ends length-capped, so its blocks reach decode` | bug,infra | ? | - |
| P1 | [#4183](https://github.com/ROCm/ATOM/pull/4183) `[DeepSeek-V4.1] Share H64 work plans across eligible fused FP8 decode layers` | perf,quant | main | - |
| - | [#4184](https://github.com/ROCm/ATOM/pull/4184) `Add gfx1250 H3 execution options and VideoGenX request compatibility` | rocm | ? | - |
| P1 | [#4185](https://github.com/ROCm/ATOM/pull/4185) `MiniMax-M3: keep 1/TP of the index K cache per rank under ATOM_M3_INDEX_CACHE_SPLIT` | perf | main | - |
| - | [#4186](https://github.com/ROCm/ATOM/pull/4186) `[Muse][Perf] Integrate the gfx1250 AITER and FlyDSL operators` | perf,rocm | ? | - |
| - | [#4187](https://github.com/ROCm/ATOM/pull/4187) `fix: update ROCDL attribute syntax to match FlyDSL main` | bug,rocm | ? | - |
| - | [#4188](https://github.com/ROCm/ATOM/pull/4188) `[Offload] Opt-in pipelined Mooncake Store loads (ATOM_STORE_LOAD_PIPELINE)` |  | ? | - |
| P1 | [#4189](https://github.com/ROCm/ATOM/pull/4189) `[MiniMax-M3] TP4 gfx950: build AITER's pull all-reduce + Gemma RMSNorm by default` | infra,rocm | main | - |
| - | [#4190](https://github.com/ROCm/ATOM/pull/4190) `Fix gfx1250 fused A8W4 attention for DeepSeek-V4.1` | bug,perf,rocm | ? | - |
| - | [#4191](https://github.com/ROCm/ATOM/pull/4191) `Support native eager mixed prefill and decode on DeepSeek V4.1` |  | ? | - |
| - | [#4192](https://github.com/ROCm/ATOM/pull/4192) `Replay DeepSeek V4 mixed prefill and decode with token graphs` |  | ? | - |
| - | [#4193](https://github.com/ROCm/ATOM/pull/4193) `[455-CI] Test Qwen3.6-35B-A3B on 4 GPUs instead of Qwen3.5 on 1` | infra | ? | - |
| - | [#4194](https://github.com/ROCm/ATOM/pull/4194) `[k3-455-dev] Kimi-K3 recipe: per-image checks (pins.sh, D stream-order check)` | infra | ? | - |
| - | [#4195](https://github.com/ROCm/ATOM/pull/4195) `feat(mesh): the keys vLLM's Mooncake Store connector gives a prompt's blocks` |  | ? | - |
| - | [#4196](https://github.com/ROCm/ATOM/pull/4196) `feat(mesh): a store vLLM engines share is declared to the router, asked by their keys and counted by cache_awa` |  | ? | - |
| - | [#4197](https://github.com/ROCm/ATOM/pull/4197) `feat(mesh): a declared store's key rule is held to its readers' own block hashes (rule_check of /kv_storage/so` |  | ? | - |
| - | [#4198](https://github.com/ROCm/ATOM/pull/4198) `feat(mesh): KV events index a worker's host-memory tier, and cache_aware and agentic weigh it (--kv-host-weigh` |  | ? | - |
| - | [#4199](https://github.com/ROCm/ATOM/pull/4199) `perf(dsv4): issue the router GEMM before forking the shared expert` | infra,perf | ? | - |
| P0 | [#4200](https://github.com/ROCm/ATOM/pull/4200) `perf(engram): unmap the checkpoint after filling the DP-shared tables (one copy in host memory, not two)` | infra,perf | main | - |
| P1 | [#4201](https://github.com/ROCm/ATOM/pull/4201) `perf(loader): return the pinned staging cache after the batched MoE load` | infra,perf | main | - |
| - | [#4202](https://github.com/ROCm/ATOM/pull/4202) `perf(spec): shorter lossless-sampling launches for the DSpark draft and ratio verify (bit-exact)` | infra,perf | ? | - |

### rocm-systems — Merged / closed (381 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| - | [#8772](https://github.com/ROCm/rocm-systems/issues/8772) `[Issue] Windows gfx110X-all hip-tests (PAL) shard 1/4: `HRR roundtrip tests and GPU tests hang at 600 s `` | bug,infra,rocm | ? | - |
| - | [#8839](https://github.com/ROCm/rocm-systems/issues/8839) `[RDC] DME metric sync gap detected` |  | ? | - |
| - | [#9290](https://github.com/ROCm/rocm-systems/issues/9290) `[RDC] DME metric sync gap detected` |  | ? | - |
| - | [#10239](https://github.com/ROCm/rocm-systems/issues/10239) `[rocjitsu] Reduce the use of exceptions across the codebase` |  | ? | - |
| - | [#11036](https://github.com/ROCm/rocm-systems/pull/11036) `[CLR] Fix low precision headers with C compilers` | bug,rocm | ? | - |
| - | [#11450](https://github.com/ROCm/rocm-systems/pull/11450) `feat(kfdtest): [AILIKFD-876] measure P2P bandwidth over the blit engine` | perf,rocm | ? | - |
| - | [#12189](https://github.com/ROCm/rocm-systems/pull/12189) `[CLR] Implement __byte_perm with __builtin_amdgcn_perm` | rocm | ? | - |
| - | [#12777](https://github.com/ROCm/rocm-systems/issues/12777) `[Issue]: Repeated "Invalid processor info" errors during vLLM container bring-up on Power10 with AMD MI210 GPU` | rocm | ? | - |
| - | [#13008](https://github.com/ROCm/rocm-systems/pull/13008) `fix(rocr): handle relative dynamic string tables` | bug | ? | - |
| - | [#13190](https://github.com/ROCm/rocm-systems/pull/13190) `Use GPU clock timestamps for hipEventElapsedTime on PAL` | rocm | ? | - |
| P1 | [#13239](https://github.com/ROCm/rocm-systems/pull/13239) `fix(rccl): fall back from DDA AllGather when the gathered total exceeds scratch` | bug,rocm | develop | - |
| - | [#13434](https://github.com/ROCm/rocm-systems/pull/13434) `Add rocjitsu CLI core surface` | rocm | ? | - |
| - | [#13435](https://github.com/ROCm/rocm-systems/pull/13435) `Add rocjitsu launch controls` | rocm | ? | - |
| - | [#13436](https://github.com/ROCm/rocm-systems/pull/13436) `Add rocjitsu launch compatibility options` | rocm | ? | - |
| - | [#13437](https://github.com/ROCm/rocm-systems/pull/13437) `Add rocjitsu backend inventory and config guards` | rocm | ? | - |
| - | [#13448](https://github.com/ROCm/rocm-systems/pull/13448) `feat(rocr/libhsakmt/dxg): register runtime debug state on the DXG (WSL) path` | rocm | ? | - |
| - | [#13494](https://github.com/ROCm/rocm-systems/issues/13494) `[rccl] Build failure on POWER` | bug,infra,rocm | ? | - |
| - | [#13670](https://github.com/ROCm/rocm-systems/issues/13670) `[Feature]: lib/arith, a hermetic layer for CPU implementations of GPU arithmetic instructions` |  | ? | - |
| - | [#13721](https://github.com/ROCm/rocm-systems/issues/13721) `[rocjitsu] Daemon mode: hipMemCreate returns hipErrorOutOfMemory, the same call succeeds in local mode` |  | ? | - |
| - | [#13867](https://github.com/ROCm/rocm-systems/pull/13867) `feat(rocprof-trace-decoder): Add SQTT Marker API` | rocm | ? | - |
| - | [#14074](https://github.com/ROCm/rocm-systems/pull/14074) `fix(rdc): keep at most 256 jobs and undo failed job starts` | bug,rocm | ? | - |
| - | [#14075](https://github.com/ROCm/rocm-systems/pull/14075) `fix(rdc): apply a GPU group's config setting to every GPU or none` | bug,rocm | ? | - |
| - | [#14076](https://github.com/ROCm/rocm-systems/pull/14076) `fix(rdc): embedded RDC teardown, library loading and idle wake-ups` | bug,rocm | ? | - |
| - | [#14078](https://github.com/ROCm/rocm-systems/pull/14078) `fix(rdc): keep the GPU events that each watch and job asks for` | bug,rocm | ? | - |
| - | [#14079](https://github.com/ROCm/rocm-systems/pull/14079) `fix(rdc): make the AMD SMI checks of rdci diag check what they report` | bug,rocm | ? | - |
| - | [#14090](https://github.com/ROCm/rocm-systems/pull/14090) `fix(rdc): RDC statuses for field values, bulk fetch and partitions` | bug,rocm | ? | - |
| - | [#14188](https://github.com/ROCm/rocm-systems/pull/14188) `feat(rocr): report and honour an agent's broadcast destination ceiling` | rocm | ? | - |
| - | [#14230](https://github.com/ROCm/rocm-systems/pull/14230) `feat(rccl): GIN Anvil-SDMA fabric memory registration and cross-host fabric pod on MI450 (opt-in)` | rocm | ? | - |
| - | [#14287](https://github.com/ROCm/rocm-systems/pull/14287) `test(rccl): check nvlsHostMode config parsing and split inheritance` | rocm | ? | - |
| - | [#14413](https://github.com/ROCm/rocm-systems/pull/14413) `fix(rccl): guard x86 cpuid and arch assertions in xml-test.cc` | bug,rocm | ? | - |
| - | [#14466](https://github.com/ROCm/rocm-systems/pull/14466) `test(rocrtst): run trap handler tests as their own ctest entry` | rocm | ? | - |
| P1 | [#14570](https://github.com/ROCm/rocm-systems/pull/14570) `feat(rocprofiler-sdk): Introduce ioctl for CU Mask on WGPs with > 4 Shader Engines. Add auto target CU for ATT` | rocm | develop | - |
| - | [#14601](https://github.com/ROCm/rocm-systems/pull/14601) `test(rccl): add a device test for getGinWindow on a non-default backend` | rocm | ? | - |
| - | [#14628](https://github.com/ROCm/rocm-systems/pull/14628) `fix(rdc): build the gfx942 and gfx950 diag kernels as code object v4` | bug,infra,perf,rocm | ? | - |
| - | [#14725](https://github.com/ROCm/rocm-systems/pull/14725) `test(rccl): check GIN AllGather RailRing byte tail with uint8 counts` | rocm | ? | - |
| - | [#14877](https://github.com/ROCm/rocm-systems/issues/14877) `[Issue]: 7800 XT showing up as gfx1102 in WSL` | bug,rocm | ? | - |
| - | [#14882](https://github.com/ROCm/rocm-systems/pull/14882) `test(rccl): run the host unit tests through a front door` | rocm | ? | - |
| P1 | [#14987](https://github.com/ROCm/rocm-systems/pull/14987) `feat(rccl): CE Allgather Hier Ring Enablement` | rocm | develop | - |
| - | [#14993](https://github.com/ROCm/rocm-systems/pull/14993) `feat(rccl): keep GIN Anvil-SDMA across hosts inside an MI450 fabric pod (opt-in)` | rocm | ? | - |
| - | [#15006](https://github.com/ROCm/rocm-systems/pull/15006) `feat(rccl) : Enablement for gfx1170, gfx1171` | infra,rocm | ? | - |
| - | [#15012](https://github.com/ROCm/rocm-systems/issues/15012) `[Issue]: Every HIP graph exec costs 2 MiB of VRAM: its executable kernarg pool is a dedicated BO (gfx950, ROCm` | rocm | ? | - |
| P1 | [#15042](https://github.com/ROCm/rocm-systems/pull/15042) `perf(rccl): add finite per-chunk CE ReduceScatter` | perf,rocm | develop | - |
| P1 | [#15117](https://github.com/ROCm/rocm-systems/pull/15117) `perf(rccl): fuse the hierarchical ReduceScatter done event` | perf,rocm | develop | - |
| - | [#15127](https://github.com/ROCm/rocm-systems/pull/15127) `test(rocrtst): add agent ISA strict-target validation test` | rocm | ? | - |
| - | [#15163](https://github.com/ROCm/rocm-systems/issues/15163) `[hip-tests][host-ASan] gfx90a managed-memory tests abort in the device allocator` | rocm | ? | - |
| P1 | [#15172](https://github.com/ROCm/rocm-systems/pull/15172) `fix(clr): use blit kernel for same-device VMM copies with single SDMA engine` | bug,perf,rocm | develop | - |
| P1 | [#15177](https://github.com/ROCm/rocm-systems/pull/15177) `feat(clr): add per-entry waits and signals in hipExtMemcpyBatchAsync` | rocm | develop | - |
| - | [#15182](https://github.com/ROCm/rocm-systems/pull/15182) `test(rccl): check one-RPN PAT channels scale with the default thread budget` | quant,rocm | ? | - |
| - | [#15183](https://github.com/ROCm/rocm-systems/pull/15183) `test(rccl): check OpenSSL 3 handshakes stay on the PSK path` | rocm | ? | - |
| - | [#15185](https://github.com/ROCm/rocm-systems/pull/15185) `test(rccl): cover the GIN Put-fence barrier auto-flush path` | rocm | ? | - |
| - | [#15192](https://github.com/ROCm/rocm-systems/pull/15192) `test(rccl): cover nccl4py per-collective config on every collective` | rocm | ? | - |
| - | [#15193](https://github.com/ROCm/rocm-systems/pull/15193) `test(rccl): cover NCCL_SPLIT_NOCOLOR ranks in a partial communicator split` | rocm | ? | - |
| - | [#15195](https://github.com/ROCm/rocm-systems/pull/15195) `test(rccl): check the per-collective launch completion event` | rocm | ? | - |
| - | [#15196](https://github.com/ROCm/rocm-systems/pull/15196) `test(rccl): check RAS diagnostics report the PCI checks and honor NCCL_RAS_ENABLE` | rocm | ? | - |
| - | [#15198](https://github.com/ROCm/rocm-systems/pull/15198) `test(rccl): cover RMA IB proxy completion-error logging` | rocm | ? | - |
| - | [#15199](https://github.com/ROCm/rocm-systems/pull/15199) `fix(rccl): correct RAS progress counter P2P and timestamp bugs` | bug,rocm | ? | - |
| - | [#15200](https://github.com/ROCm/rocm-systems/pull/15200) `test(rccl): check NCCL_RUN_DIAGNOSTICS probes ib_write_bw across hosts` | rocm | ? | - |
| - | [#15201](https://github.com/ROCm/rocm-systems/pull/15201) `test(rccl): check nccl4py passes NCCLConfig num_rma_sig to RCCL` | rocm | ? | - |
| - | [#15202](https://github.com/ROCm/rocm-systems/pull/15202) `test(rccl): check RAS diagnostics report communicator path types` | rocm | ? | - |
| - | [#15206](https://github.com/ROCm/rocm-systems/pull/15206) `test(rccl): check the nccl4py version and generated struct links` | rocm | ? | - |
| - | [#15207](https://github.com/ROCm/rocm-systems/pull/15207) `test(rccl): cover ncclSetEncryption PSK gating of bootstrap sockets` | rocm | ? | - |
| - | [#15208](https://github.com/ROCm/rocm-systems/pull/15208) `test(rccl): check nccl4py WindowFlag.GIN_ONLY reaches RCCL` | rocm | ? | - |
| P1 | [#15283](https://github.com/ROCm/rocm-systems/pull/15283) `fix(rccl): correct collective trace rank handling` | bug,rocm | develop | - |
| - | [#15287](https://github.com/ROCm/rocm-systems/pull/15287) `fix(rccl): preserve IB memory-registration cache order` | bug,perf,rocm | ? | - |
| - | [#15360](https://github.com/ROCm/rocm-systems/pull/15360) `feat(clr): add hipArrayGetMemoryRequirements API` | infra,rocm | ? | - |
| P0 | [#15434](https://github.com/ROCm/rocm-systems/pull/15434) `fix(rccl): pass the one-slice Ring/Simple steps from the nccl*Config entry points` | bug,nvidia,rocm | develop | - |
| P1 | [#15445](https://github.com/ROCm/rocm-systems/pull/15445) `fix(rccl): raise the collective API profiler events for DDA collectives` | bug,rocm | develop | - |
| P0 | [#15465](https://github.com/ROCm/rocm-systems/pull/15465) `fix(rocr): never cache a queueless blit from a copy-status query (ROCM-33639)` | bug,perf,rocm | develop | - |
| P1 | [#15555](https://github.com/ROCm/rocm-systems/pull/15555) `fix(rccl): report cost-model time from ncclGroupSimulateEnd` | bug,rocm | develop | - |
| - | [#15602](https://github.com/ROCm/rocm-systems/pull/15602) `fix(clr) Fix hiprtcCompileProgram on an already compiled program` | bug,rocm | ? | - |
| - | [#15604](https://github.com/ROCm/rocm-systems/issues/15604) `hiprtcCompileProgram fails when called again on an already compiled program` |  | ? | - |
| - | [#15674](https://github.com/ROCm/rocm-systems/pull/15674) `fix(rocprof-sys): exit without NULL deref when causal perf backend fails to open` | bug,perf,rocm | ? | - |
| - | [#15694](https://github.com/ROCm/rocm-systems/pull/15694) `fix(clr)(hip-tests): Fix the timeout in Unit_Grid_Group_Sync_Positive…` | bug,rocm | ? | - |
| - | [#15742](https://github.com/ROCm/rocm-systems/pull/15742) `ci(rccl): manual MADEngine RCCL history sweep across releases` | infra,rocm | ? | - |
| - | [#15750](https://github.com/ROCm/rocm-systems/issues/15750) `[Issue] Windows HIP tests: `Unit_hipMemcpyAsync_Regression_PageableStaging_ConsecutiveSmallCopies` hangs on gf` | bug,infra,rocm | ? | - |
| P1 | [#15773](https://github.com/ROCm/rocm-systems/pull/15773) `fix(rccl): return ncclLoadParam's value from RCCL_PARAM macros` | bug,rocm | develop | - |
| - | [#15780](https://github.com/ROCm/rocm-systems/pull/15780) `build(amdsmi): declare the wheel license as an SPDX expression` | infra,rocm | ? | - |
| - | [#15789](https://github.com/ROCm/rocm-systems/pull/15789) `feat(rccl): Add an environment variable for RCCL addon done event ordering` | rocm | ? | - |
| - | [#15797](https://github.com/ROCm/rocm-systems/pull/15797) `fix(rocSHMEM): revert PR#12039, #AIROCSHMEM-512` | bug,rocm | ? | - |
| - | [#15839](https://github.com/ROCm/rocm-systems/pull/15839) `test(rccl/gin): check the launch error in runPutWaitRoundTrip` | rocm | ? | - |
| - | [#15931](https://github.com/ROCm/rocm-systems/pull/15931) `fix(rocr): report the declared size of a sanitizer-padded device global` | bug,rocm | ? | - |
| - | [#15948](https://github.com/ROCm/rocm-systems/pull/15948) `[rocjitsu] Correct batched gfx942/gfx950 MFMA A broadcasting` | rocm | ? | - |
| P0 | [#16009](https://github.com/ROCm/rocm-systems/pull/16009) `feat(rocr): Add a device kernarg memory pool and allocate HIP kernargs from it` | rocm | develop | - |
| - | [#16105](https://github.com/ROCm/rocm-systems/pull/16105) `fix(clr): Fix null mutex crash on RTQueue` | bug,rocm | ? | - |
| - | [#16130](https://github.com/ROCm/rocm-systems/pull/16130) `[rocjitsu] Preserve buffer-load counter slots and qualify EXEC-zero issues` | rocm | ? | - |
| - | [#16131](https://github.com/ROCm/rocm-systems/pull/16131) `[rocjitsu] Release race detectors when the last wave terminates` | bug,infra,risk,rocm | ? | - |
| - | [#16165](https://github.com/ROCm/rocm-systems/pull/16165) `feat(rocjitsu): add reusable statistics accumulators` | rocm | ? | - |
| - | [#16166](https://github.com/ROCm/rocm-systems/pull/16166) `feat(rocjitsu): add statistics sessions and offline export` | rocm | ? | - |
| - | [#16168](https://github.com/ROCm/rocm-systems/pull/16168) `feat(rocjitsu): instrument functional cache reads` | perf,rocm | ? | - |
| - | [#16169](https://github.com/ROCm/rocm-systems/pull/16169) `feat(rocjitsu): record scheduler and memory pipeline statistics` | rocm | ? | - |
| - | [#16170](https://github.com/ROCm/rocm-systems/pull/16170) `feat(rocjitsu): integrate execution statistics across GPUs` | rocm | ? | - |
| - | [#16171](https://github.com/ROCm/rocm-systems/pull/16171) `feat(rocjitsu): preserve statistics across device resets` | perf,rocm | ? | - |
| - | [#16179](https://github.com/ROCm/rocm-systems/pull/16179) `[rocjitsu] Add configurable LDS write-after-write detection` | rocm | ? | - |
| P1 | [#16186](https://github.com/ROCm/rocm-systems/pull/16186) `fix(hsakmt): mmap IPC imports via dma-buf fd` | bug,rocm | develop | - |
| - | [#16198](https://github.com/ROCm/rocm-systems/pull/16198) `build(hipfile): Add bounded-view helpers for unsafe buffer cleanup` | infra,rocm | ? | - |
| - | [#16223](https://github.com/ROCm/rocm-systems/pull/16223) `test(rocdecode): measure perf-check in every output memory type` | perf,rocm | ? | - |
| - | [#16227](https://github.com/ROCm/rocm-systems/pull/16227) `fix(rccl): net-ib-cast - report recv size under adaptive routing and fix inline QP creation` | bug,rocm | ? | - |
| - | [#16235](https://github.com/ROCm/rocm-systems/pull/16235) `[rocjitsu] Fix gfx1250 global_inv load completion ordering` | bug,rocm | ? | - |
| P1 | [#16243](https://github.com/ROCm/rocm-systems/pull/16243) `fix(rocshmem): do not treat gfx950 as an OSS7 SDMA architecture` | bug,rocm | develop | - |
| - | [#16256](https://github.com/ROCm/rocm-systems/pull/16256) `fix(rccl): ignore RCCL_P2P_SHIFT_SIZE when it leaves too few channels per part` | bug,rocm | ? | - |
| P1 | [#16257](https://github.com/ROCm/rocm-systems/pull/16257) `fix(rccl): skip empty kernel config files in the config search` | bug,perf,rocm | develop | - |
| - | [#16259](https://github.com/ROCm/rocm-systems/pull/16259) `fix(rccl): accept tabs as whitespace in topology XML` | bug,rocm | ? | - |
| P1 | [#16260](https://github.com/ROCm/rocm-systems/pull/16260) `fix(rccl): disable Direct ReduceScatter for a negative threshold` | bug,rocm | develop | - |
| - | [#16279](https://github.com/ROCm/rocm-systems/pull/16279) `fix(hip)(clr): Fix errors while building HIP` | bug,rocm | ? | - |
| - | [#16289](https://github.com/ROCm/rocm-systems/pull/16289) `feat(rocdecode): add videoDecodeAsync producer-consumer sample` | rocm | ? | - |
| - | [#16335](https://github.com/ROCm/rocm-systems/pull/16335) `[rocjitsu][vm] Make simulated atomics on host memory atomic against CPU atomics` | rocm | ? | - |
| - | [#16358](https://github.com/ROCm/rocm-systems/pull/16358) `fix(rocSHMEM): reorder test numbers, #AIROCSHMEM-582` | bug,rocm | ? | - |
| - | [#16361](https://github.com/ROCm/rocm-systems/pull/16361) `docs(RDC): Update RDC documentation` | infra,rocm | ? | - |
| - | [#16362](https://github.com/ROCm/rocm-systems/pull/16362) `[rocjitsu][DBIT] Keep the launch prefetch inside the code object when a kernel entry moves` | perf,rocm | ? | - |
| - | [#16365](https://github.com/ROCm/rocm-systems/pull/16365) `ci(rccl): run the madengine A/B on Crusoe (SPUR)` | infra,rocm | ? | - |
| - | [#16374](https://github.com/ROCm/rocm-systems/pull/16374) `[rocjitsu][DBIT] Include gfx1250 in the launch prefetch clamp` | rocm | ? | - |
| - | [#16379](https://github.com/ROCm/rocm-systems/pull/16379) `ci(labeler): label the Fortran bindings with their library's project and fortran` | infra,rocm | ? | - |
| - | [#16382](https://github.com/ROCm/rocm-systems/pull/16382) `fix(rocDecode): stop videoDecodeMem hanging at the end of IVF and MKV input` | bug,rocm | ? | - |
| - | [#16384](https://github.com/ROCm/rocm-systems/pull/16384) `fix(rocDecode): correct sample frame counts and -f limits at a decoder reconfigure` | bug,rocm | ? | - |
| - | [#16389](https://github.com/ROCm/rocm-systems/pull/16389) `feat(rocJPEG): add --num_iterations to rocjpeg_benchmark.py and install it` | perf,rocm | ? | - |
| - | [#16397](https://github.com/ROCm/rocm-systems/pull/16397) `[rocshmem] gda/mlx5: warn user when allocating too many dedicated doorbells` | rocm | ? | - |
| - | [#16415](https://github.com/ROCm/rocm-systems/pull/16415) `test(rccl): cover topology rail/plane injection handling (NCCL v2.32.6-1)` | nvidia,rocm | ? | - |
| - | [#16429](https://github.com/ROCm/rocm-systems/pull/16429) `test(rccl): cover RAS net device consistency check (NCCL v2.32.6-1)` | nvidia,rocm | ? | - |
| - | [#16440](https://github.com/ROCm/rocm-systems/pull/16440) `test(rccl): cover nccl4py GIN custom peer array API (NCCL 2.32.6-1)` | nvidia,rocm | ? | - |
| - | [#16453](https://github.com/ROCm/rocm-systems/pull/16453) `test(rccl): RAS Xid/SXid summary of hosts without kernel-log source (NCCL 2.32.6-1)` | nvidia,perf,rocm | ? | - |
| P1 | [#16483](https://github.com/ROCm/rocm-systems/pull/16483) `fix(rocprof-sys): compute derived GPU perf counters per sample interval` | bug,perf,rocm | develop | - |
| - | [#16488](https://github.com/ROCm/rocm-systems/pull/16488) `fix(rocprofiler-sdk): add gfx1170 and gfx1171 to duplicate_identical ` | bug,rocm | ? | - |
| - | [#16492](https://github.com/ROCm/rocm-systems/pull/16492) `fix(rocprofiler-compute): Handle deeply nested ML operator trees` | bug,infra,rocm | ? | - |
| - | [#16495](https://github.com/ROCm/rocm-systems/pull/16495) `fix(rccl): keep NET/Socket request and handshake state across calls` | bug,rocm | ? | - |
| - | [#16509](https://github.com/ROCm/rocm-systems/pull/16509) `feat(kfdtest): Add KFDUALinkTests` | rocm | ? | - |
| - | [#16511](https://github.com/ROCm/rocm-systems/pull/16511) `test(rocrtst): Add system error handler test with exhausted signal events` | rocm | ? | - |
| - | [#16514](https://github.com/ROCm/rocm-systems/pull/16514) `[rocjitsu][consan] Preserve per-entry ABI in prepared images` | rocm | ? | - |
| - | [#16516](https://github.com/ROCm/rocm-systems/pull/16516) `chore(rocr): Remove gfx6, gfx7, gfx8 support` | rocm | ? | - |
| - | [#16517](https://github.com/ROCm/rocm-systems/pull/16517) `[rocjitsu][consan] Track native application dispatch lifetimes` | rocm | ? | - |
| - | [#16538](https://github.com/ROCm/rocm-systems/pull/16538) `[rocjitsu][consan] Trace selected application dispatches` | rocm | ? | - |
| - | [#16539](https://github.com/ROCm/rocm-systems/pull/16539) `[rocjitsu][consan] Exercise toy Llama prefill and offline replay in CI` | infra,rocm | ? | - |
| - | [#16554](https://github.com/ROCm/rocm-systems/pull/16554) `ci(rocjitsu): Bump `rocjitsu-test-corpus` pin to include gfx1250 `Model lds barrier cells` and `Order split ba` | infra,rocm | ? | - |
| - | [#16562](https://github.com/ROCm/rocm-systems/pull/16562) `fix(libhsa): avoid a gettid wrapper dependency in pipe tests` | bug,rocm | ? | - |
| P1 | [#16564](https://github.com/ROCm/rocm-systems/pull/16564) `perf(rccl): run gfx950 multi-node AllReduce on Tree up to 4 MiB per rank` | perf,rocm | develop | - |
| - | [#16568](https://github.com/ROCm/rocm-systems/pull/16568) `fix(rocr): Return an error from deprecated HSA APIs` | bug,rocm | ? | - |
| - | [#16579](https://github.com/ROCm/rocm-systems/pull/16579) `fix(rocJPEG): reject null stream handles in batched decodes` | bug,rocm | ? | - |
| - | [#16581](https://github.com/ROCm/rocm-systems/pull/16581) `fix(rocJPEG): correct chroma for crops with an odd left or top edge` | bug,rocm | ? | - |
| - | [#16582](https://github.com/ROCm/rocm-systems/pull/16582) `fix(rocJPEG): reject SOS Huffman table selectors 2 and 3` | bug,rocm | ? | - |
| - | [#16583](https://github.com/ROCm/rocm-systems/pull/16583) `fix(rocJPEG): classify Y 2x2/C 2x1 as 4:4:0 and reject decoding it` | bug,rocm | ? | - |
| - | [#16584](https://github.com/ROCm/rocm-systems/pull/16584) `fix(rocJPEG): keep the caller's current HIP device in rocJpegCreate` | bug,rocm | ? | - |
| - | [#16585](https://github.com/ROCm/rocm-systems/pull/16585) `fix(rocJPEG): write the last chroma row and column in YUV planar output` | bug,rocm | ? | - |
| - | [#16586](https://github.com/ROCm/rocm-systems/pull/16586) `fix(rocJPEG): reject out-of-range output formats in the decode APIs` | bug,rocm | ? | - |
| - | [#16587](https://github.com/ROCm/rocm-systems/pull/16587) `fix(rocJPEG): release the surface when a single-image submit fails` | bug,infra,rocm | ? | - |
| - | [#16588](https://github.com/ROCm/rocm-systems/pull/16588) `fix(rocJPEG): release exported fds and HIP memory when interop fails` | bug,infra,rocm | ? | - |
| - | [#16589](https://github.com/ROCm/rocm-systems/pull/16589) `fix(rocJPEG): reject rocJpegStreamParse lengths above UINT32_MAX` | bug,rocm | ? | - |
| P0 | [#16593](https://github.com/ROCm/rocm-systems/pull/16593) `fix(rccl): workaround: prime legacy IPC P2P buffers on the owning GPU before export` | bug,rocm | develop | - |
| - | [#16600](https://github.com/ROCm/rocm-systems/pull/16600) `fix(libhsakmt): cap APU VramTotal to GART-addressable aperture` | bug,infra,rocm | ? | - |
| - | [#16613](https://github.com/ROCm/rocm-systems/pull/16613) `[AICOMRCCL-4001] [ci] Run PyTorch c10d tests on the default (nccl2) backend` | infra,rocm | ? | - |
| - | [#16615](https://github.com/ROCm/rocm-systems/pull/16615) `[rocjitsu] Match gfx11 formatted-store rounding and DST_SEL` | rocm | ? | - |
| - | [#16617](https://github.com/ROCm/rocm-systems/pull/16617) `[rocjitsu] Round RDNA3/4 scalar buffer bounds down to dwords` | rocm | ? | - |
| - | [#16618](https://github.com/ROCm/rocm-systems/pull/16618) `[rocjitsu] Fault, don't hang, on unmapped passthrough addresses` | bug,rocm | ? | - |
| - | [#16634](https://github.com/ROCm/rocm-systems/pull/16634) `[rocjitsu] Handle all 16 SWMMAC metadata selector pairs in x86 SIMD backends` | rocm | ? | - |
| P1 | [#16635](https://github.com/ROCm/rocm-systems/pull/16635) `sync(rccl): Sync with NCCL v2.32.7-1` | nvidia,rocm | develop | - |
| - | [#16639](https://github.com/ROCm/rocm-systems/pull/16639) `ci(rocprofiler-compute): Add JAX to CI and the ML API Docker image` | infra,rocm | ? | - |
| - | [#16647](https://github.com/ROCm/rocm-systems/pull/16647) `[rocjitsu][consan] Classify requested kernels before probe preparation` | perf,rocm | ? | - |
| - | [#16648](https://github.com/ROCm/rocm-systems/pull/16648) `[rocjitsu][consan] Preserve capture conditions and owning coverage evidence` | rocm | ? | - |
| - | [#16649](https://github.com/ROCm/rocm-systems/pull/16649) `[rocjitsu][consan] Capture qualified LDS dispatches in application mode` | rocm | ? | - |
| - | [#16650](https://github.com/ROCm/rocm-systems/pull/16650) `[rocjitsu][consan] Verify dual-address LDS range attribution` | rocm | ? | - |
| - | [#16652](https://github.com/ROCm/rocm-systems/pull/16652) `[rocjitsu][consan] Qualify the prefill LDS matmul with safe callbacks` | rocm | ? | - |
| - | [#16654](https://github.com/ROCm/rocm-systems/pull/16654) `ROCM-34881 - fix overflow when calculating the expected result of Contract_KernelObjectAttributes_HipKernelSet` | bug,risk,rocm | ? | - |
| - | [#16661](https://github.com/ROCm/rocm-systems/pull/16661) `test(hip-tests): add and extend tests for CRUX coverage` | rocm | ? | - |
| - | [#16664](https://github.com/ROCm/rocm-systems/pull/16664) `test(hip-tests): fit the all-device allgather test to 64-partition hosts` | rocm | ? | - |
| - | [#16678](https://github.com/ROCm/rocm-systems/pull/16678) `test(rccl): cover NCCL_WIN_GIN_ONLY window registration` | rocm | ? | - |
| P1 | [#16691](https://github.com/ROCm/rocm-systems/pull/16691) `fix(rocr): allocate device signal batches uncached` | bug,rocm | develop | - |
| P1 | [#16694](https://github.com/ROCm/rocm-systems/pull/16694) `fix(rdc): report the FLOPS percent fields and OCC_ELAPSED on busy GPUs` | bug,rocm | develop | - |
| - | [#16702](https://github.com/ROCm/rocm-systems/pull/16702) `refactor(hsakmt): read the KFD topology through a per-OS backend ` |  | ? | - |
| - | [#16709](https://github.com/ROCm/rocm-systems/pull/16709) `fix(rccl): keep the Rubin LL128 gate off AMD compCaps` | bug,rocm | ? | - |
| - | [#16719](https://github.com/ROCm/rocm-systems/pull/16719) `[rocjitsu] Disable C++ exceptions` | rocm | ? | - |
| - | [#16734](https://github.com/ROCm/rocm-systems/pull/16734) `Test(rocprofiler-sdk): add unit tests for ATT code-object memory validation` | rocm | ? | - |
| - | [#16735](https://github.com/ROCm/rocm-systems/pull/16735) `Profiler-hub follow-up fixes for review of #15687` | rocm | ? | - |
| - | [#16745](https://github.com/ROCm/rocm-systems/pull/16745) `ci(hipfile): Get code coverage working in CI again.` | infra,rocm | ? | - |
| - | [#16749](https://github.com/ROCm/rocm-systems/pull/16749) `refactor(rocjitsu) Retain mapped memory ranges for KFD and VFIO [1/5]` | rocm | ? | - |
| - | [#16750](https://github.com/ROCm/rocm-systems/pull/16750) `refactor(rocjitsu) Track pending peer fills in the requester cache [2/5]` | perf,rocm | ? | - |
| - | [#16752](https://github.com/ROCm/rocm-systems/pull/16752) `refactor(rocjitsu) Route peer memory through typed Simdojo ports [3/5]` | rocm | ? | - |
| - | [#16753](https://github.com/ROCm/rocm-systems/pull/16753) `perf(rocjitsu) Signal peer permit releases only during VFIO quiesce [4/5]` | infra,perf,rocm | ? | - |
| - | [#16755](https://github.com/ROCm/rocm-systems/pull/16755) `test(rocjitsu) Run VFIO and multi-node corpus tests in Release CI [5/5]` | infra,rocm | ? | - |
| - | [#16757](https://github.com/ROCm/rocm-systems/pull/16757) `rocDecode: fix HEVC long-term RPS resolving to empty DPB slots` | bug,rocm | ? | - |
| - | [#16759](https://github.com/ROCm/rocm-systems/pull/16759) `fix(hip-tests): gate the last-error reset without assuming ROCr` | bug,rocm | ? | - |
| - | [#16773](https://github.com/ROCm/rocm-systems/pull/16773) `refactor(rocprofiler-compute): Share marker argument helpers` | infra,rocm | ? | - |
| - | [#16777](https://github.com/ROCm/rocm-systems/pull/16777) `[rocjitsu][fi] Add source-bound atomic address mutation` | rocm | ? | - |
| - | [#16778](https://github.com/ROCm/rocm-systems/pull/16778) `[rocjitsu][fi] Mutate modern Buffer atomic byte offsets` | rocm | ? | - |
| - | [#16779](https://github.com/ROCm/rocm-systems/pull/16779) `[rocjitsu][fi] Extend atomic offset mutation to more GPU target DS forms` | rocm | ? | - |
| - | [#16780](https://github.com/ROCm/rocm-systems/pull/16780) `[rocjitsu][bi] Preserve legacy memory fields when replacing byte offsets` | rocm | ? | - |
| - | [#16781](https://github.com/ROCm/rocm-systems/pull/16781) `[rocjitsu][fi] Support CDNA3 and CDNA4 atomic address mutation` | rocm | ? | - |
| - | [#16782](https://github.com/ROCm/rocm-systems/pull/16782) `[rocjitsu][fi] Enable RDNA3 atomic address recipes for both wave sizes` | rocm | ? | - |
| - | [#16792](https://github.com/ROCm/rocm-systems/pull/16792) `feat(rocprofiler-compute): Record Triton launch arguments on ROCTX markers` | infra,rocm | ? | - |
| - | [#16799](https://github.com/ROCm/rocm-systems/pull/16799) `Remove use of hsa_system_get_info from hip-tests.` | rocm | ? | - |
| P1 | [#16802](https://github.com/ROCm/rocm-systems/pull/16802) `fix(rocprofiler-sdk): read ACCUM_OFFSET as a 6-bit field` | bug,rocm | develop | - |
| - | [#16804](https://github.com/ROCm/rocm-systems/pull/16804) `testintel: fix defect in parse_class (created by gobhardw (@bgopesh))` | bug,rocm | ? | - |
| - | [#16813](https://github.com/ROCm/rocm-systems/pull/16813) `perf(abce): rank engine choices on demand, group ops by frame once` | perf,rocm | ? | - |
| - | [#16818](https://github.com/ROCm/rocm-systems/issues/16818) `[Documentation]: Table for CL_DEVICE_GFXIP_MAJOR_AMD / CL_DEVICE_GFXIP_MINOR_AMD` |  | ? | - |
| - | [#16819](https://github.com/ROCm/rocm-systems/pull/16819) `fix(rocr): Remove duplicate barriers` | bug,rocm | ? | - |
| - | [#16824](https://github.com/ROCm/rocm-systems/pull/16824) `[rocjitsu][consan] Suppress proven uniform LDS store collisions on request` | rocm | ? | - |
| - | [#16825](https://github.com/ROCm/rocm-systems/pull/16825) `[rocjitsu][consan] Prove uniform B32 stores across native LDS targets` | rocm | ? | - |
| - | [#16826](https://github.com/ROCm/rocm-systems/pull/16826) `[rocjitsu][consan] Prove uniform payloads for multiword LDS stores` | rocm | ? | - |
| - | [#16827](https://github.com/ROCm/rocm-systems/pull/16827) `[rocjitsu][consan] Prove the bytes selected by native LDS subword stores` | rocm | ? | - |
| - | [#16840](https://github.com/ROCm/rocm-systems/pull/16840) `rocDecode: range check HEVC inter-predicted short-term RPS counts` | rocm | ? | - |
| - | [#16865](https://github.com/ROCm/rocm-systems/pull/16865) `fix(hip-tests): check g++ for __bf16/_Float16 before building` | bug,rocm | ? | - |
| - | [#16872](https://github.com/ROCm/rocm-systems/pull/16872) `fix(rocshmem): Resolve rpath to relocatable rocm/lib/sysdeps when building therock rocshmem_info` | bug,rocm | ? | - |
| - | [#16878](https://github.com/ROCm/rocm-systems/issues/16878) `[rocprofiler-sdk] Code Coverage flaky kernel_replay_snapshot budget test gets 1 piece, expects 2.` | perf | ? | - |
| - | [#16880](https://github.com/ROCm/rocm-systems/pull/16880) `[rocjitsu] Calibrate gfx950 f8f6f4 and scale_f8f6f4 MFMA exact mode` | rocm | ? | - |
| - | [#16881](https://github.com/ROCm/rocm-systems/pull/16881) `fix(ci): fix flaky test from #10916` | bug,infra,rocm | ? | - |
| - | [#16887](https://github.com/ROCm/rocm-systems/pull/16887) `[rocjitsu] Calibrate gfx950 SFU transcendentals, FP64 rcp/rsq/sqrt, and division helpers` | rocm | ? | - |
| - | [#16889](https://github.com/ROCm/rocm-systems/pull/16889) `[rocjitsu] Calibrate gfx950 FP32/FP64 dense MFMA and mixed DOT2 instructions` | rocm | ? | - |
| - | [#16890](https://github.com/ROCm/rocm-systems/pull/16890) `[rocjitsu] Calibrate gfx950 VALU FP arithmetic, packed FP, and unary math` | rocm | ? | - |
| - | [#16892](https://github.com/ROCm/rocm-systems/issues/16892) `rocprofiler CTF generator fails on HSA enum expressions` |  | ? | - |
| - | [#16896](https://github.com/ROCm/rocm-systems/pull/16896) `fix(rocr): drop userptr mapping reference on sub-range unmap` | bug,rocm | ? | - |
| - | [#16901](https://github.com/ROCm/rocm-systems/pull/16901) `test(rocrtst): Add hsa_amd_memory_async_batch_copy tests` | rocm | ? | - |
| - | [#16902](https://github.com/ROCm/rocm-systems/pull/16902) `feat(rocr): Add support for GFX13` | rocm | ? | - |
| - | [#16903](https://github.com/ROCm/rocm-systems/pull/16903) `test(rocrtst): Add coverage for AQL queue, scratch, copy engine and pointer userdata` | rocm | ? | - |
| - | [#16910](https://github.com/ROCm/rocm-systems/pull/16910) `doc(hip): Update HIP document for events syncronization` | rocm | ? | - |
| - | [#16912](https://github.com/ROCm/rocm-systems/pull/16912) `fix(rocr): Stop SDMA fan-out epilogue polling the shared completion signal` | bug,rocm | ? | - |
| - | [#16914](https://github.com/ROCm/rocm-systems/pull/16914) `fix(kfdtest): Skip VAHighAddr/MapAllHighAddr on GFX13` | bug,rocm | ? | - |
| - | [#16915](https://github.com/ROCm/rocm-systems/pull/16915) `[rocjitsu] Speed up CDNA4 V_PERM_B32` | perf,rocm | ? | - |
| P0 | [#16916](https://github.com/ROCm/rocm-systems/pull/16916) `perf(rccl): copy the DDA IPC AllReduce tree input in the kernel up to 4 MiB` | perf,rocm | develop | - |
| - | [#16917](https://github.com/ROCm/rocm-systems/pull/16917) `[rocjitsu] Copy wide scalar L1 hits in one operation` | rocm | ? | - |
| - | [#16920](https://github.com/ROCm/rocm-systems/pull/16920) `Update TheRock reference to (ca768a2)` |  | ? | - |
| - | [#16921](https://github.com/ROCm/rocm-systems/pull/16921) `[rocjitsu] Speed up wave permutes and DPP routing` | perf,rocm | ? | - |
| - | [#16925](https://github.com/ROCm/rocm-systems/pull/16925) `ci(hipfile): Don't persist checkout credentials` | infra,rocm | ? | - |
| P0 | [#16927](https://github.com/ROCm/rocm-systems/pull/16927) `revert(clr): stop waiting for the stream before staging pageable H2D copies` | rocm | develop | - |
| - | [#16928](https://github.com/ROCm/rocm-systems/pull/16928) `ci(hipfile): Grant packages: write only to the image push jobs` | infra,rocm | ? | - |
| - | [#16929](https://github.com/ROCm/rocm-systems/pull/16929) `ci(hipfile): Suppress zizmor unpinned-images for the CodeQL CI image` | infra,rocm | ? | - |
| - | [#16930](https://github.com/ROCm/rocm-systems/pull/16930) `ci(hipfile): Fix shellcheck findings in in-container scripts` | bug,infra,rocm | ? | - |
| - | [#16939](https://github.com/ROCm/rocm-systems/pull/16939) `[docs/10.1.0] Fix broken links` | bug,rocm | ? | - |
| - | [#16941](https://github.com/ROCm/rocm-systems/pull/16941) `[docs/7.14.2] Fix broken links` | bug,rocm | ? | - |
| - | [#16942](https://github.com/ROCm/rocm-systems/pull/16942) `[docs/7.14.1] Fix broken links` | bug,rocm | ? | - |
| - | [#16944](https://github.com/ROCm/rocm-systems/pull/16944) `[docs/7.14.0] Fix broken links` | bug,rocm | ? | - |
| - | [#16948](https://github.com/ROCm/rocm-systems/pull/16948) `[rocjitsu] Fix gfx1250 FP8 and BF8 Block16 scale lanes` | bug,quant,rocm | ? | - |
| - | [#16949](https://github.com/ROCm/rocm-systems/pull/16949) `[rocjitsu] Replace experimental SIMD operand transport with owned register blocks` | rocm | ? | - |
| P1 | [#16950](https://github.com/ROCm/rocm-systems/pull/16950) `fix(rocprofiler-sdk/aqlprofile): clear gfx12 SQ odd SELECT in PMC start` | bug,rocm | develop | - |
| - | [#16954](https://github.com/ROCm/rocm-systems/pull/16954) `[rocjitsu] Keep retired float-format conversion models in test support` | rocm | ? | - |
| - | [#16955](https://github.com/ROCm/rocm-systems/pull/16955) `[rocjitsu] Preserve guest rounding without changing host FP controls` | bug,rocm | ? | - |
| - | [#16959](https://github.com/ROCm/rocm-systems/pull/16959) `[rocjitsu] Coalesce tensor loads across LDS padding` | perf,rocm | ? | - |
| - | [#16962](https://github.com/ROCm/rocm-systems/pull/16962) `[rocjitsu] Move gfx10 interpolation arithmetic into rj-arith` | rocm | ? | - |
| - | [#16963](https://github.com/ROCm/rocm-systems/pull/16963) `[rocjitsu] Move BVH intersection arithmetic into rj-arith` | rocm | ? | - |
| - | [#16964](https://github.com/ROCm/rocm-systems/pull/16964) `[rocjitsu] Move image LOD query arithmetic into rj-arith` | rocm | ? | - |
| - | [#16965](https://github.com/ROCm/rocm-systems/pull/16965) `rocjitsu: suppress GCC 15 -Werror=array-bounds on ppc64le tests` | rocm | ? | - |
| - | [#16966](https://github.com/ROCm/rocm-systems/pull/16966) `fix(rocprofiler): Evaluate C integer expressions in CTF enum generator` | bug,rocm | ? | - |
| - | [#16967](https://github.com/ROCm/rocm-systems/pull/16967) `perf(rccl): tune DDA LL / LL128 RS for gfx1250 DPX` | perf,rocm | ? | - |
| - | [#16968](https://github.com/ROCm/rocm-systems/pull/16968) `[rocjitsu] Speed up Loose WMMA with simpler SIMD paths` | perf,rocm | ? | - |
| - | [#16972](https://github.com/ROCm/rocm-systems/pull/16972) `[rocjitsu] Widen Loose MFMA SIMD paths` | rocm | ? | - |
| - | [#16974](https://github.com/ROCm/rocm-systems/pull/16974) `fix(hipfile): Use the option length when parsing the ext4 data= mount option` | bug,rocm | ? | - |
| - | [#16975](https://github.com/ROCm/rocm-systems/pull/16975) `[rocjitsu] Speed up Loose dot products with native SIMD` | perf,rocm | ? | - |
| - | [#16978](https://github.com/ROCm/rocm-systems/pull/16978) `[rocjitsu] Use direct VGPR access for packed half moves` | perf,rocm | ? | - |
| - | [#16982](https://github.com/ROCm/rocm-systems/pull/16982) `Revert "[rocjitsu] Calibrate gfx950 FP32/FP64 dense MFMA and mixed DOT2 instructions"` | rocm | ? | - |
| - | [#16983](https://github.com/ROCm/rocm-systems/pull/16983) `fix(hip-tests)(samples): Fix the execution failure in HIP cook book s…` | bug,rocm | ? | - |
| - | [#16984](https://github.com/ROCm/rocm-systems/pull/16984) `ci(hipfile): Filter GoogleTest false positives from CodeQL results` | infra,rocm | ? | - |
| - | [#16985](https://github.com/ROCm/rocm-systems/pull/16985) `[rocjitsu] Use direct VGPR operands for VOP2 logic and shifts` | perf,rocm | ? | - |
| - | [#16988](https://github.com/ROCm/rocm-systems/pull/16988) `[rocjitsu] Speed up Loose FP arithmetic with shared native SIMD` | perf,rocm | ? | - |
| - | [#16989](https://github.com/ROCm/rocm-systems/pull/16989) `[rocjitsu] Speed up VOP3 half moves and paired VOPD zero moves` | perf,rocm | ? | - |
| - | [#16991](https://github.com/ROCm/rocm-systems/pull/16991) `[rocjitsu] Reland "Calibrate gfx950 FP32/FP64 dense MFMA and mixed DOT2 instructions"` | perf,rocm | ? | - |
| - | [#16998](https://github.com/ROCm/rocm-systems/pull/16998) `[rocjitsu] Share native arithmetic in Loose unary math` | rocm | ? | - |
| - | [#16999](https://github.com/ROCm/rocm-systems/pull/16999) `fix(rccl): forward path remaps to the device-link compiles` | bug,rocm | ? | - |
| - | [#17004](https://github.com/ROCm/rocm-systems/pull/17004) `[rocjitsu] Use native x86 floating-point conversions` | rocm | ? | - |
| - | [#17006](https://github.com/ROCm/rocm-systems/pull/17006) `[rocjitsu] Use native x86 floating-point comparison predicates` | rocm | ? | - |
| - | [#17007](https://github.com/ROCm/rocm-systems/pull/17007) `[rocjitsu] Publish wide integer SIMD results by lane group` | rocm | ? | - |
| - | [#17008](https://github.com/ROCm/rocm-systems/pull/17008) `[rocjitsu] Avoid redundant staging in Loose gfx1150 dual MUL` | rocm | ? | - |
| - | [#17010](https://github.com/ROCm/rocm-systems/pull/17010) `[rocjitsu] Use native arithmetic in scalar Loose paths` | rocm | ? | - |
| - | [#17011](https://github.com/ROCm/rocm-systems/pull/17011) `[rocjitsu] Share Wave64 conditional-selection SIMD setup` | rocm | ? | - |
| - | [#17012](https://github.com/ROCm/rocm-systems/pull/17012) `[rocjitsu] Use native Loose interpolation` | rocm | ? | - |
| - | [#17013](https://github.com/ROCm/rocm-systems/pull/17013) `[rocjitsu] Skip empty cache sets and streamline LDS lane address generation` | perf,rocm | ? | - |
| - | [#17014](https://github.com/ROCm/rocm-systems/pull/17014) `kpack: avoid NOBITS PT_LOAD offset collision when mapping .rocm_kpack…` | rocm | ? | - |
| - | [#17015](https://github.com/ROCm/rocm-systems/pull/17015) `[rocjitsu] Reduce tensor DMA, vector memory, and arithmetic overhead` | perf,rocm | ? | - |
| - | [#17016](https://github.com/ROCm/rocm-systems/pull/17016) `fix(hipfile): Reject non-regular, non-block files at registration` | bug,rocm | ? | - |
| - | [#17017](https://github.com/ROCm/rocm-systems/pull/17017) `build(hipfile): Ignore implicit conversions in libstdc++ under UBSan` | infra,rocm | ? | - |
| - | [#17018](https://github.com/ROCm/rocm-systems/pull/17018) `fix(hipfile): Find the ROCm version on the 7.11+ layout` | bug,rocm | ? | - |
| - | [#17019](https://github.com/ROCm/rocm-systems/pull/17019) `refactor(hipfile): Rename __HIPFILE_NODISCARD to HIPFILE_NODISCARD` | rocm | ? | - |
| - | [#17020](https://github.com/ROCm/rocm-systems/pull/17020) `fix(hipfile): Clean up the aiscp example` | bug,rocm | ? | - |
| - | [#17021](https://github.com/ROCm/rocm-systems/pull/17021) `fix(hipfile): Make the stats context handle round trip type-safe` | bug,rocm | ? | - |
| - | [#17023](https://github.com/ROCm/rocm-systems/pull/17023) `docs(hipfile): Fix stale internal comments` | bug,rocm | ? | - |
| - | [#17024](https://github.com/ROCm/rocm-systems/pull/17024) `docs(hipfile): Fix typos in hipfile.h comments` | bug,rocm | ? | - |
| - | [#17026](https://github.com/ROCm/rocm-systems/pull/17026) `test(hipfile): Replace sleep() with std::this_thread::sleep_for()` | rocm | ? | - |
| - | [#17027](https://github.com/ROCm/rocm-systems/pull/17027) `test(hipfile): Abort instead of exiting from state_mt's new stream case` | rocm | ? | - |
| - | [#17034](https://github.com/ROCm/rocm-systems/issues/17034) `[rocjitsu]: Add runtime log levels and category filtering to prevent trace output flooding` |  | ? | - |
| P1 | [#17035](https://github.com/ROCm/rocm-systems/pull/17035) `fix(clr): look up error names internally, not through the dispatch table` | bug,rocm | develop | - |
| - | [#17038](https://github.com/ROCm/rocm-systems/pull/17038) `Revert "test(hip-tests): add and extend tests for CRUX coverage"` | bug,infra,rocm | ? | - |
| - | [#17041](https://github.com/ROCm/rocm-systems/pull/17041) `[rocjitsu][consan] Exercise bounded LDS recording in native dispatches` | rocm | ? | - |
| - | [#17042](https://github.com/ROCm/rocm-systems/pull/17042) `[rocjitsu][consan] Select original access sites during preparation` | rocm | ? | - |
| - | [#17043](https://github.com/ROCm/rocm-systems/pull/17043) `[rocjitsu][consan] Sample whole workgroups across dispatches` | rocm | ? | - |
| - | [#17044](https://github.com/ROCm/rocm-systems/pull/17044) `[rocjitsu][consan] Sample LDS starting cells before reserving records` | rocm | ? | - |
| - | [#17045](https://github.com/ROCm/rocm-systems/pull/17045) `[rocjitsu][consan] Add sampling presets to ahead-of-time preparation` | rocm | ? | - |
| - | [#17048](https://github.com/ROCm/rocm-systems/pull/17048) `PR Bot reusable workflow implementation- #9671` | infra,rocm | ? | - |
| - | [#17049](https://github.com/ROCm/rocm-systems/pull/17049) `test(rccl): fix CE AllReduce eligibility tests for symk init and 2-shot window` | bug,rocm | ? | - |
| P1 | [#17056](https://github.com/ROCm/rocm-systems/pull/17056) `fix(clr): skip completion signal for graph leaves on their join's stream` | bug,rocm | develop | - |
| - | [#17057](https://github.com/ROCm/rocm-systems/pull/17057) `[rocjitsu] Add a simulated Strix Halo target` | rocm | ? | - |
| P1 | [#17061](https://github.com/ROCm/rocm-systems/pull/17061) `feat(rccl): make nccl_m2n staging kernels wave-size agnostic` | perf,rocm | develop | - |
| - | [#17066](https://github.com/ROCm/rocm-systems/issues/17066) `[rocjitsu] Build fails with libc++ in C++20: `shared_ptr::unique()` in indirect_branch_discovery.cpp` | infra | ? | - |
| - | [#17067](https://github.com/ROCm/rocm-systems/pull/17067) `[rocjitsu] Replace shared_ptr::unique() removed in C++20` | rocm | ? | - |
| P1 | [#17074](https://github.com/ROCm/rocm-systems/pull/17074) `fix(amdsmi): skip an io_link neighbor whose gpu_id can't be read cleanly` | bug,infra,rocm | develop | - |
| P1 | [#17076](https://github.com/ROCm/rocm-systems/pull/17076) `fix(rocprofiler-sdk): Report the full compute firmware version` | bug,rocm | develop | - |
| - | [#17077](https://github.com/ROCm/rocm-systems/pull/17077) `[rocjitsu] Track FLAT result waits by memory route` | rocm | ? | - |
| - | [#17081](https://github.com/ROCm/rocm-systems/pull/17081) `fix(rocprofiler-compute): Handle target ID suffixes in GPU detection` | bug,rocm | ? | - |
| - | [#17082](https://github.com/ROCm/rocm-systems/pull/17082) `[rocjitsu] Support use from a parent CMake project` | rocm | ? | - |
| - | [#17083](https://github.com/ROCm/rocm-systems/pull/17083) `[rocjitsu] Add public RV64 bit-manipulation support` | rocm | ? | - |
| - | [#17087](https://github.com/ROCm/rocm-systems/pull/17087) `[rocjitsu] Execute RISC-V AMOs under the sparse-memory page lock` | rocm | ? | - |
| - | [#17090](https://github.com/ROCm/rocm-systems/pull/17090) `doc(hip)(clr):Update changelog in feature entries` | bug,rocm | ? | - |
| - | [#17093](https://github.com/ROCm/rocm-systems/pull/17093) `ci(lstt): add the third MI210 machine to the hardware check` | infra,rocm | ? | - |
| P1 | [#17102](https://github.com/ROCm/rocm-systems/pull/17102) `fix(rccl): promote #16561 (gfx1250 MNNVL tree split) to BKC therock-10.3-20261117` | bug,rocm | release/bkc/therock-10.3-20261117 | - |
| - | [#17106](https://github.com/ROCm/rocm-systems/pull/17106) `rocDecode: derive HEVC CTB geometry from the referenced SPS` | rocm | ? | - |
| - | [#17109](https://github.com/ROCm/rocm-systems/pull/17109) `[rocjitsu] Expose the simulated Strix Halo GPU as a Mirage profile` | rocm | ? | - |
| - | [#17115](https://github.com/ROCm/rocm-systems/pull/17115) `fix(amdsmi): skip ShutdownPreservesDeviceMutex on WSL when driver not…` | bug,rocm | ? | - |
| - | [#17116](https://github.com/ROCm/rocm-systems/pull/17116) `fix(hip-tests): guard fine grained device memory host access on large BAR` | bug,rocm | ? | - |
| - | [#17119](https://github.com/ROCm/rocm-systems/pull/17119) `refactor(hipfile): Fix the bugprone clang-tidy checks with 10 or fewer findings` | bug,rocm | ? | - |
| - | [#17121](https://github.com/ROCm/rocm-systems/pull/17121) `rocDecode: infer cprms_present_flag[0] in the HEVC VPS` | rocm | ? | - |
| - | [#17124](https://github.com/ROCm/rocm-systems/pull/17124) `rocDecode: flush the HEVC DPB at end of stream when a packet has no slice` | rocm | ? | - |
| - | [#17126](https://github.com/ROCm/rocm-systems/pull/17126) `[rccl] unit test: fix enqueue-test.d/launch.inc rcclAddonLaunch` | bug,infra,rocm | ? | - |
| - | [#17132](https://github.com/ROCm/rocm-systems/pull/17132) `[rocjitsu] Declare Mirage agent names in GPU configs` | rocm | ? | - |
| P1 | [#17134](https://github.com/ROCm/rocm-systems/pull/17134) `fix(clr): put null-stream GPU prefetches on the current device's null…` | bug,rocm | release/bkc/therock-10.3-20261117 | - |
| - | [#17135](https://github.com/ROCm/rocm-systems/pull/17135) `test(rccl): cover CFT counted window handling in dev_runtime` | rocm | ? | - |
| - | [#17137](https://github.com/ROCm/rocm-systems/pull/17137) `rocDecode: report HEVC pictures as frames, not fields` | rocm | ? | - |
| - | [#17139](https://github.com/ROCm/rocm-systems/pull/17139) `test(rocprofv3): skip a zero SQ_INSTS_VALU on gfx1250 in kernel-replay validation` | perf,rocm | ? | - |
| - | [#17144](https://github.com/ROCm/rocm-systems/pull/17144) `build(hipfile): Fail configure when code coverage is used without Clang` | infra,rocm | ? | - |
| P1 | [#17148](https://github.com/ROCm/rocm-systems/pull/17148) `perf(rccl): share GIN Anvil remote-peer SDMA queues past the engine count` | perf,rocm | develop | - |
| - | [#17150](https://github.com/ROCm/rocm-systems/pull/17150) `refactor(hipfile): Remove unused Hip wrappers and complete MHip passthrough` | rocm | ? | - |
| - | [#17158](https://github.com/ROCm/rocm-systems/pull/17158) `[rocjitsu] Ignore VOP3P prefix neg/neg_hi bits on cdna4 V_MFMA_SCALE_F32_*_F8F6F4` | rocm | ? | - |
| - | [#17159](https://github.com/ROCm/rocm-systems/pull/17159) `[rocjitsu] Route cdna4 FP8/BF8 narrow output denormals via FP_DENORM_16_64` | quant,rocm | ? | - |
| - | [#17161](https://github.com/ROCm/rocm-systems/pull/17161) `test(rccl): add a kernel ISA counts library with golden checks` | perf,rocm | ? | - |
| - | [#17170](https://github.com/ROCm/rocm-systems/pull/17170) `feat(rocjitsu): add runtime log level and group filtering` |  | ? | - |
| - | [#17171](https://github.com/ROCm/rocm-systems/pull/17171) `fix(hipfile): Reject invalid PIDs in ais-stats and clean up its main()` | bug,rocm | ? | - |
| - | [#17172](https://github.com/ROCm/rocm-systems/pull/17172) `fix(hipfile): Build the installed batch example as C++17` | bug,infra,rocm | ? | - |
| - | [#17175](https://github.com/ROCm/rocm-systems/pull/17175) `build(hipfile): Rename the doc target to hipfile-doc and check it in CI` | infra,rocm | ? | - |
| P1 | [#17178](https://github.com/ROCm/rocm-systems/pull/17178) `fix(rocprofiler-sdk): ATT json parsing of embedded quotes` | bug,rocm | develop | - |
| - | [#17179](https://github.com/ROCm/rocm-systems/issues/17179) `[Issue] Linux gfx1200/gfx1201: rocprofiler-compute profiling samples fail with “device kernel image is invalid` | infra,perf,rocm | ? | - |
| - | [#17183](https://github.com/ROCm/rocm-systems/pull/17183) `[rocjitsu] Fix image addressing and expand Vulkan CTS on RDNA3 and RDNA4` | bug,rocm | ? | - |
| - | [#17187](https://github.com/ROCm/rocm-systems/pull/17187) `[rocjitsu] Calibrate cdna4 literal FMA/MAD ternaries and qualify V_FREXP_EXP_I32_F64` | rocm | ? | - |
| - | [#17188](https://github.com/ROCm/rocm-systems/pull/17188) `[rocjitsu] Fix cdna4 DPP16 inactive bound_ctrl & BF16 SDWA widen and qualify SDWA/DPP16 exact mode` | bug,rocm | ? | - |
| - | [#17189](https://github.com/ROCm/rocm-systems/pull/17189) `[rocjitsu] Calibrate cdna4 V_CMP/V_CMPX TRAPSTS and BitExactEmpirical mode` | rocm | ? | - |
| - | [#17190](https://github.com/ROCm/rocm-systems/issues/17190) `[sandbox users/adam360x/rdc-dme-sync-sandbox-s6] [RDC] DME metric sync: the LLM gateway did not answer` |  | ? | - |
| - | [#17194](https://github.com/ROCm/rocm-systems/issues/17194) `[HIP] hipGetLastError/hipExtGetLastError no longer repeat hipErrorNoDevice on GPU-less hosts (#16799): undocum` | rocm | ? | - |
| - | [#17196](https://github.com/ROCm/rocm-systems/pull/17196) `fix(cuid): remove bug references` | bug,rocm | ? | - |
| - | [#17210](https://github.com/ROCm/rocm-systems/pull/17210) `fix(hipfile): Time out ais-check's external commands` | bug,rocm | ? | - |
| - | [#17217](https://github.com/ROCm/rocm-systems/pull/17217) `docs(hipfile): Add changelog entry for FileDescriptor close failures` | bug,rocm | ? | - |
| - | [#17218](https://github.com/ROCm/rocm-systems/pull/17218) `test(rccl): add host test for dense proxy poll list` | rocm | ? | - |
| - | [#17221](https://github.com/ROCm/rocm-systems/pull/17221) `[ROCM-34676] Refine mixed allocation pressure tests: classify failures, check rollback, bound waits` | rocm | ? | - |
| - | [#17223](https://github.com/ROCm/rocm-systems/pull/17223) `[rocjitsu] Fix GFX10 execution and run the Vulkan CTS on RDNA1 and RDNA2` | bug,rocm | ? | - |
| - | [#17224](https://github.com/ROCm/rocm-systems/pull/17224) `AICOMRCCL-3067 ci(rccl): run coco on fork PRs after a rccl-leads comment, on a permanent coco install` | infra,rocm | ? | - |
| P0 | [#17225](https://github.com/ROCm/rocm-systems/pull/17225) `fix(rocprofiler-sdk): serialize async copy signal completion with des…` | bug,rocm | develop | - |
| - | [#17227](https://github.com/ROCm/rocm-systems/pull/17227) `test(rocshmem): register host putmem_signal tests and document the verbs host layer` | rocm | ? | - |
| P1 | [#17229](https://github.com/ROCm/rocm-systems/pull/17229) `Revert "Remove use of hsa_system_get_info from hip-tests. (#16799)"` | rocm | develop | - |
| - | [#17232](https://github.com/ROCm/rocm-systems/pull/17232) `(bug fix) rocDecode: Keep the stored SPS when an H.264 SPS re-parse fails` | bug,rocm | ? | - |
| - | [#17235](https://github.com/ROCm/rocm-systems/pull/17235) `test(hipfile): Tighten test helpers and mock expectations` | rocm | ? | - |
| - | [#17241](https://github.com/ROCm/rocm-systems/pull/17241) `test(hipfile): Make two async system tests able to fail` | rocm | ? | - |
| - | [#17243](https://github.com/ROCm/rocm-systems/pull/17243) `test(rccl): cover RAS Xid log collection and fallback` | rocm | ? | - |
| - | [#17244](https://github.com/ROCm/rocm-systems/pull/17244) `test(rccl): cover RAS driver query failures across nodes` | rocm | ? | - |
| - | [#17245](https://github.com/ROCm/rocm-systems/pull/17245) `[rocjitsu] Suppress race summaries from rejected plugin groups` | bug,risk,rocm | ? | - |
| - | [#17246](https://github.com/ROCm/rocm-systems/pull/17246) `[rocjitsu] Clip LDS ranges to whole requested elements` | rocm | ? | - |
| - | [#17247](https://github.com/ROCm/rocm-systems/pull/17247) `[rocjitsu] Avoid copying the workgroup wave list twice` | rocm | ? | - |
| - | [#17250](https://github.com/ROCm/rocm-systems/pull/17250) `[rocjitsu] Expose register wait hazards to execution plugins` | rocm | ? | - |
| - | [#17253](https://github.com/ROCm/rocm-systems/pull/17253) `fix(rocdbgapi): kmd_driver_t::init_adapter: use vendor-agnostic interface` | bug,rocm | ? | - |
| - | [#17270](https://github.com/ROCm/rocm-systems/pull/17270) `build(hipfile): Map <hip/driver_types.h> to <hip/hip_runtime_api.h> for IWYU` | infra,rocm | ? | - |
| - | [#17279](https://github.com/ROCm/rocm-systems/pull/17279) `[rocjitsu] Decode gfx12 FP8/BF8 WMMA factors arithmetically on AVX-512` | quant,rocm | ? | - |
| - | [#17283](https://github.com/ROCm/rocm-systems/pull/17283) `fix(hipfile): Remove integer UB from buffer address and status math` | bug,rocm | ? | - |
| P0 | [#17296](https://github.com/ROCm/rocm-systems/pull/17296) `fix(clr): release dropped graph command references in classic launch` | bug,infra,rocm | develop | - |
| - | [#17309](https://github.com/ROCm/rocm-systems/pull/17309) `fix(hipfile): Make hipFileDriverClose() check and decrement atomically` | bug,rocm | ? | - |
| - | [#17315](https://github.com/ROCm/rocm-systems/pull/17315) `fix(hipfile): Check batch capacity before reserving submit space` | bug,rocm | ? | - |
| - | [#17325](https://github.com/ROCm/rocm-systems/pull/17325) `fix(hipfile): Stop exceptions escaping the stats C API` | bug,rocm | ? | - |
| P1 | [#17327](https://github.com/ROCm/rocm-systems/pull/17327) `Revert "fix(rocr): Return an error from deprecated HSA APIs"` | bug,infra,rocm | develop | - |
| - | [#17335](https://github.com/ROCm/rocm-systems/pull/17335) `[rocjitsu][docs] Update RDNA simulation status and AMDGPU ISA families` | rocm | ? | - |
| - | [#17339](https://github.com/ROCm/rocm-systems/pull/17339) `docs(hipfile): Drop the obsolete fio note from README.md` | rocm | ? | - |
| - | [#17350](https://github.com/ROCm/rocm-systems/pull/17350) `ci(rocJPEG): run the media-libs rocjpeg tests in the media image` | infra,rocm | ? | - |
| - | [#17357](https://github.com/ROCm/rocm-systems/pull/17357) `fix(runtimes): synchronize HSA header mirrors` | bug,rocm | ? | - |
| - | [#17362](https://github.com/ROCm/rocm-systems/pull/17362) `ci(rocprofiler-compute): Point skill checks at amd/skillgauge` | infra,rocm | ? | - |
| - | [#17370](https://github.com/ROCm/rocm-systems/pull/17370) `refactor(rocprofiler-compute): Remove unused gfx9 and gfx1250 arch checks` | rocm | ? | - |
| - | [#17381](https://github.com/ROCm/rocm-systems/pull/17381) `(bug fix) rocDecode: Seed the VP9 loop filter level table every frame` | bug,rocm | ? | - |
| - | [#17382](https://github.com/ROCm/rocm-systems/pull/17382) `test(amdsmi): save and restore CPU state around CPU write tests` | rocm | ? | - |
| - | [#17388](https://github.com/ROCm/rocm-systems/pull/17388) `(bug fix) rocDecode: Activate AVC parameter sets only at a picture boundary` | bug,rocm | ? | - |
| - | [#17391](https://github.com/ROCm/rocm-systems/pull/17391) `(bug fix) rocDecode: Reset the AVC decoded picture buffer occupancy count when it is emptied` | bug,rocm | ? | - |
| - | [#17396](https://github.com/ROCm/rocm-systems/pull/17396) `test(net-ib): wait for hipMemset before posting GPU receives` | rocm | ? | - |
| - | [#17399](https://github.com/ROCm/rocm-systems/pull/17399) `[rocjitsu] Decouple CU execution from the command processor` | perf,rocm | ? | - |
| P0 | [#17408](https://github.com/ROCm/rocm-systems/pull/17408) `fix(rocprof-trace-decoder): Wave ID encoding` | bug,rocm | develop | - |
| - | [#17411](https://github.com/ROCm/rocm-systems/pull/17411) `[rocjitsu] Route CDNA1/2 conversions through dedicated gfx9 entry points` | rocm | ? | - |
| - | [#17442](https://github.com/ROCm/rocm-systems/pull/17442) `fix(rocprofiler-compute): Add device memory database field` | bug,rocm | ? | - |
| - | [#17449](https://github.com/ROCm/rocm-systems/pull/17449) `[rocjitsu] Allow concurrent uncached reads on an L2 miss` | perf,rocm | ? | - |
| - | [#17460](https://github.com/ROCm/rocm-systems/pull/17460) `test(rccl): cover nccl4py's per-collective launch completion event` | rocm | ? | - |
| - | [#17463](https://github.com/ROCm/rocm-systems/pull/17463) `fix(rdc): report no OAM_ID for a GPU or partition without one` | bug,rocm | ? | - |
| P1 | [#17464](https://github.com/ROCm/rocm-systems/pull/17464) `fix(rdc): stamp each GPU's profiler values with the time it was sampled` | bug,rocm | develop | - |
| P1 | [#17465](https://github.com/ROCm/rocm-systems/pull/17465) `fix(rdc): use the SIMD_UTILIZATION window only on GPUs that count it` | bug,rocm | develop | - |
| - | [#17470](https://github.com/ROCm/rocm-systems/pull/17470) `[rocjitsu] Reduce register wait-checking overhead` | perf,rocm | ? | - |
| - | [#17471](https://github.com/ROCm/rocm-systems/pull/17471) `Revert AIRDEL-104 changes` | bug,rocm | ? | - |
| - | [#17476](https://github.com/ROCm/rocm-systems/pull/17476) `fix(rocprofiler-sdk): preserve CSP GPU isolation in core CI` | bug,infra,rocm | ? | - |
| - | [#17512](https://github.com/ROCm/rocm-systems/pull/17512) `Pin to use release/therock-10.3 workflows` | infra | ? | - |

### rocm-systems — Open / submitted (403 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| - | [#16918](https://github.com/ROCm/rocm-systems/pull/16918) `[RCCL] Add hierarchical ReduceScatter for gfx1250 partition mode (backport #15647)` | rocm | ? | - |
| - | [#16923](https://github.com/ROCm/rocm-systems/pull/16923) `perf(rccl): address the DDA IPC LL region through the peer table` | perf,rocm | ? | - |
| P1 | [#16924](https://github.com/ROCm/rocm-systems/pull/16924) `perf(rccl): DDA LL one-shot for small AllReduce and ReduceScatter over IPC on gfx950 and gfx942` | perf,rocm | users/pvallem/dda-ipc-ll-region | - |
| - | [#16926](https://github.com/ROCm/rocm-systems/pull/16926) `ci(hipfile): Remove template expansions from workflow run blocks` | infra,rocm | ? | - |
| - | [#16932](https://github.com/ROCm/rocm-systems/pull/16932) `feat(rccl): Add TDM support to hierarchical RS kernel` | perf,rocm | ? | - |
| - | [#16934](https://github.com/ROCm/rocm-systems/pull/16934) `Users/ggottipa amd/fix torch scalar args collection` | bug,rocm | ? | - |
| - | [#16935](https://github.com/ROCm/rocm-systems/pull/16935) `fix(rocdbgapi): Allow 1250-strict code object running on 1250` | bug,rocm | ? | - |
| - | [#16936](https://github.com/ROCm/rocm-systems/pull/16936) `perf(rccl): two-phase DDA Broadcast over IPC on gfx950 and gfx942` | perf,rocm | ? | - |
| - | [#16937](https://github.com/ROCm/rocm-systems/pull/16937) `(doc) Fix broken links` | bug,rocm | ? | - |
| - | [#16938](https://github.com/ROCm/rocm-systems/pull/16938) `[docs/10.2.0] Fix broken links and backport wording changes` | bug,rocm | ? | - |
| - | [#16940](https://github.com/ROCm/rocm-systems/pull/16940) `[docs/10.0.0] Fix broken links` | bug,rocm | ? | - |
| - | [#16943](https://github.com/ROCm/rocm-systems/pull/16943) `fix(rocprof-sys): skip tail-call main exit points when inserting finalize snippet` | bug,infra,rocm | ? | - |
| - | [#16945](https://github.com/ROCm/rocm-systems/pull/16945) `[rocjitsu] Support source-lane controls in exact gfx942 MFMA` | rocm | ? | - |
| - | [#16946](https://github.com/ROCm/rocm-systems/issues/16946) `[Issue] rocprofiler-systems thread-limit-exhausted-binary-rewrite fails on gfx942: expected thread \|2027>>> ro` | rocm | ? | - |
| - | [#16952](https://github.com/ROCm/rocm-systems/pull/16952) `perf(rccl): single-node Broadcast Ring LL128 window on gfx942` | perf,rocm | ? | - |
| - | [#16958](https://github.com/ROCm/rocm-systems/pull/16958) `chore(deps): bump the github-actions group across 1 directory with 32 updates` | infra | ? | - |
| P0 | [#16960](https://github.com/ROCm/rocm-systems/pull/16960) `fix(rccl): share the Copy Engine proxy stream on every architecture` | bug,rocm | develop | - |
| - | [#16961](https://github.com/ROCm/rocm-systems/pull/16961) `perf(rccl): bank the DDA IPC scratch to skip the trailing barrier` | perf,rocm | ? | - |
| - | [#16969](https://github.com/ROCm/rocm-systems/pull/16969) `test(rccl): run the DDA IPC LL one-shot suites in the test_runner configs` | rocm | ? | - |
| - | [#16970](https://github.com/ROCm/rocm-systems/pull/16970) `test(rocprofiler-systems): reduce sampling frequency and raise timeout for tracing test` | rocm | ? | - |
| - | [#16973](https://github.com/ROCm/rocm-systems/pull/16973) `fix(rocr-runtime): link libdrm_amdgpu, which the runtime calls directly` | bug | ? | - |
| - | [#16976](https://github.com/ROCm/rocm-systems/issues/16976) `[rocr-runtime]: libhsa-runtime64 uses libdrm_amdgpu without linking it` |  | ? | - |
| - | [#16979](https://github.com/ROCm/rocm-systems/pull/16979) `fix(rocr): reject a zero-sized batch copy op instead of dropping it` | bug,rocm | ? | - |
| - | [#16981](https://github.com/ROCm/rocm-systems/pull/16981) `DO NOT MERGE - feat(rocr): batch copy shader-blit feature branch (integration, reference only)` | rocm | ? | - |
| - | [#16986](https://github.com/ROCm/rocm-systems/pull/16986) `ci(hipfile): Move Ubuntu CI to 26.04` | infra,rocm | ? | - |
| - | [#16987](https://github.com/ROCm/rocm-systems/pull/16987) `Update TheRock reference to (4311435)` | rocm | ? | - |
| P1 | [#16990](https://github.com/ROCm/rocm-systems/pull/16990) `fix(rocr): keep InterceptQueue draining when the ring reads full and never reuse an unretired slot` | bug,rocm | develop | - |
| - | [#16992](https://github.com/ROCm/rocm-systems/pull/16992) `fix(rocr): give the SDMA fan-out copy an internal rendezvous signal` | bug,rocm | ? | - |
| - | [#16993](https://github.com/ROCm/rocm-systems/pull/16993) `ci(api-headers): run the existing HSA mirror check in CI` | infra,rocm | ? | - |
| - | [#16994](https://github.com/ROCm/rocm-systems/pull/16994) `perf(rccl): run grouped WarpSpeed collectives in one kernel launch` | perf,rocm | ? | - |
| - | [#16995](https://github.com/ROCm/rocm-systems/pull/16995) `fix(rccl): budget non-wave plans on WarpSpeed comms in workgroups` | bug,perf,rocm | ? | - |
| - | [#16996](https://github.com/ROCm/rocm-systems/pull/16996) `fix(rccl): end a WarpSpeed plan where the collective mode changes` | bug,perf,rocm | ? | - |
| P1 | [#16997](https://github.com/ROCm/rocm-systems/pull/16997) `fix(rccl): fail a collective that cannot fit an empty kernel plan` | bug,perf,rocm | develop | - |
| P1 | [#17000](https://github.com/ROCm/rocm-systems/pull/17000) `perf(rccl): raise the gfx950 DDA IPC AlltoAll cap to 64 MiB` | perf,rocm | develop | - |
| - | [#17001](https://github.com/ROCm/rocm-systems/pull/17001) `perf(rccl): DDA LL one-shot for 64-128 KiB AllGather over IPC on gfx950 and gfx942` | perf,rocm | ? | - |
| - | [#17002](https://github.com/ROCm/rocm-systems/pull/17002) `perf(rccl): DDA LL one-shot for 64-512 KiB ReduceScatter over IPC on gfx950 and gfx942` | perf,rocm | ? | - |
| - | [#17003](https://github.com/ROCm/rocm-systems/pull/17003) `perf(rccl): DDA LL one-shot for 4-8 KiB AlltoAll over IPC on gfx942` | perf,rocm | ? | - |
| P1 | [#17005](https://github.com/ROCm/rocm-systems/pull/17005) `perf(rccl): turn on the banked DDA IPC scratch on gfx942` | perf,rocm | users/pvallem/dda-ipc-banked-scratch | - |
| - | [#17009](https://github.com/ROCm/rocm-systems/pull/17009) `perf(rccl): pipelined two-phase DDA IPC Broadcast on gfx950` | perf,rocm | ? | - |
| - | [#17022](https://github.com/ROCm/rocm-systems/pull/17022) `perf(rccl): DenseLL one-shot for 512 KiB-1 MiB AllReduce over IPC on gfx950` | perf,rocm | ? | - |
| - | [#17025](https://github.com/ROCm/rocm-systems/pull/17025) `fix(hipfile): Open file descriptors with close-on-exec` | bug,rocm | ? | - |
| - | [#17028](https://github.com/ROCm/rocm-systems/issues/17028) `Issue on page /understand/performance_optimization.html` | perf | ? | - |
| - | [#17029](https://github.com/ROCm/rocm-systems/pull/17029) `docs(hip): Fix SAXPY and SGEMM arithmetic intensity examples` | bug,rocm | ? | - |
| - | [#17030](https://github.com/ROCm/rocm-systems/pull/17030) `perf(rccl): stage DDA IPC AlltoAll in the kernel up to 4 MiB on gfx950 and gfx942` | perf,rocm | ? | - |
| P0 | [#17031](https://github.com/ROCm/rocm-systems/pull/17031) `fix(rccl): keep ReduceScatter avg off PAT in the rearch tuner` | bug,perf,rocm | develop | - |
| - | [#17032](https://github.com/ROCm/rocm-systems/issues/17032) `[PR bot] The PR bot can't read past the first 100 actions` |  | ? | - |
| - | [#17033](https://github.com/ROCm/rocm-systems/pull/17033) `fix: Make the PR bot read every page of check runs` | bug,rocm | ? | - |
| - | [#17036](https://github.com/ROCm/rocm-systems/pull/17036) `fix(amdsmi): GPU metrics and PCIe information retrieval for odd DPX partitions` | bug,rocm | ? | - |
| - | [#17037](https://github.com/ROCm/rocm-systems/pull/17037) `test(hip-tests): peer access checks for memset, 2D/3D, array and pool paths` | rocm | ? | - |
| - | [#17039](https://github.com/ROCm/rocm-systems/issues/17039) `[Issue] HIP tests: CRUX coverage PR #16661 exposes Linux failures on gfx1151, gfx1101 and gfx90a` | bug,infra,rocm | ? | - |
| - | [#17046](https://github.com/ROCm/rocm-systems/pull/17046) `[rocjitsu][consan] Select the address-group quota at prepare time` | rocm | ? | - |
| - | [#17050](https://github.com/ROCm/rocm-systems/pull/17050) `[rocjitsu][bi] Preserve GFX12 VMEM source words when setting raw scope` | rocm | ? | - |
| - | [#17051](https://github.com/ROCm/rocm-systems/pull/17051) `[rocjitsu][fi] Extract source-bound atomic site selection` | rocm | ? | - |
| - | [#17052](https://github.com/ROCm/rocm-systems/pull/17052) `[rocjitsu] Test returning gfx1201 atomic ADD encodings` | rocm | ? | - |
| - | [#17053](https://github.com/ROCm/rocm-systems/pull/17053) `[rocjitsu][fi] Check ordinary acquire evidence from discovery to address application` | rocm | ? | - |
| - | [#17054](https://github.com/ROCm/rocm-systems/pull/17054) `[DNS] [rocjitsu][fi] Isolate source checks in ordinary address application` | rocm | ? | - |
| - | [#17055](https://github.com/ROCm/rocm-systems/pull/17055) `[DNS] [rocjitsu][fi] Test wait discovery on an acquire polling loop’s exit` | rocm | ? | - |
| - | [#17058](https://github.com/ROCm/rocm-systems/pull/17058) `test(hip-tests): re-land tests for runtime issues found with CRUX` | infra,rocm | ? | - |
| - | [#17059](https://github.com/ROCm/rocm-systems/pull/17059) `fix(clr): report GPUDirect RDMA with VMM only when GPUDirect RDMA is supported` | bug,infra,rocm | ? | - |
| - | [#17060](https://github.com/ROCm/rocm-systems/pull/17060) `fix(rocprofiler-systems): Honor CLI options over --preset and fix config export` | bug,rocm | ? | - |
| - | [#17062](https://github.com/ROCm/rocm-systems/issues/17062) `[rocjitsu] mincore residency is paired with 4 KiB chunks, not host pages: data loss on 16/64 KiB-page hosts` |  | ? | - |
| - | [#17063](https://github.com/ROCm/rocm-systems/pull/17063) `[rocjitsu] Pair mincore() residency with host pages when preserving mappings` | rocm | ? | - |
| - | [#17064](https://github.com/ROCm/rocm-systems/issues/17064) `[rocjitsu] L2 `backing_read_transactions()` mixes line fills, uncached reads and atomics, so it cannot be comp` |  | ? | - |
| - | [#17065](https://github.com/ROCm/rocm-systems/pull/17065) `[rocjitsu] Split L2 backing reads into fills, uncached reads and atomics` | rocm | ? | - |
| - | [#17068](https://github.com/ROCm/rocm-systems/issues/17068) `[rocjitsu] No gfx90a test exercises buffer (V#) scratch with more than one wave` |  | ? | - |
| - | [#17069](https://github.com/ROCm/rocm-systems/pull/17069) `[rocjitsu] Test CDNA2 buffer scratch with several waves through a KFD queue` | rocm | ? | - |
| - | [#17070](https://github.com/ROCm/rocm-systems/issues/17070) `[Issue]: [HIP/CLR][Windows][APU] hipMemGetInfo does not account for cross-process GPU memory usage on gfx1151` | rocm | ? | - |
| - | [#17071](https://github.com/ROCm/rocm-systems/pull/17071) `rocr-debug-agent: Add unit tests for agent option parsing and usage` | bug,rocm | ? | - |
| - | [#17072](https://github.com/ROCm/rocm-systems/pull/17072) `rocr-debug-agent: Add unit tests for logging` | bug,rocm | ? | - |
| P0 | [#17073](https://github.com/ROCm/rocm-systems/issues/17073) `[Issue]: [MI355X] amd-smi list disrupts running work on every busy GPU and clears L2; can we document and avoi` | rocm | ? | - |
| P0 | [#17079](https://github.com/ROCm/rocm-systems/pull/17079) `fix(rccl): run fp8 ReduceScatter sum/avg in float` | bug,quant,rocm | develop | - |
| - | [#17080](https://github.com/ROCm/rocm-systems/pull/17080) `perf(clr): collect module symbol names during the metadata pass` | perf,rocm | ? | - |
| - | [#17084](https://github.com/ROCm/rocm-systems/pull/17084) `perf(rccl): bound per-plan channel work by the channels in use` | perf,rocm | ? | - |
| - | [#17085](https://github.com/ROCm/rocm-systems/pull/17085) `fix(rccl): keep all_gather's isNetOffload out of the Pipeline slot` | bug,rocm | ? | - |
| - | [#17086](https://github.com/ROCm/rocm-systems/pull/17086) `fix(rccl): raise the open-file limit in every process at init` | bug,rocm | ? | - |
| - | [#17089](https://github.com/ROCm/rocm-systems/pull/17089) `fix(rccl): connect PAT on first use in the rearch enqueue path` | bug,rocm | ? | - |
| - | [#17094](https://github.com/ROCm/rocm-systems/pull/17094) `test(hip-tests): add double alloc tests` | rocm | ? | - |
| - | [#17095](https://github.com/ROCm/rocm-systems/pull/17095) `feat(rocSHMEM): replace most asm blocks with atomics and builtins, #AIROCSHMEM-589` | rocm | ? | - |
| - | [#17096](https://github.com/ROCm/rocm-systems/pull/17096) `docs(rocprofiler-compute): compute dev docs move` | rocm | ? | - |
| - | [#17097](https://github.com/ROCm/rocm-systems/pull/17097) `[RCCL] Skip GinThenNonGin test when cuMem is disabled` | rocm | ? | - |
| - | [#17098](https://github.com/ROCm/rocm-systems/pull/17098) `fix(clr): accept hipMemcpyDefault in hipMemcpy{To,From}Symbol[Async]` | bug,rocm | ? | - |
| - | [#17099](https://github.com/ROCm/rocm-systems/pull/17099) `test(rccl): cover NCCL_SYM_GINBUFF_MAX_SIZE GIN staging cap (NCCL 2.32.7-1)` | nvidia,rocm | ? | - |
| - | [#17100](https://github.com/ROCm/rocm-systems/pull/17100) `test(rccl): cover profiler no-plugin early returns (NCCL v2.32.7-1)` | nvidia,rocm | ? | - |
| - | [#17101](https://github.com/ROCm/rocm-systems/pull/17101) `style(rccl): format src/ with the pinned clang-format` | infra,rocm | ? | - |
| P0 | [#17103](https://github.com/ROCm/rocm-systems/pull/17103) `fix(rccl): keep f16/fp8 avg ReduceScatter off the GIN RailA2A kernels` | bug,perf,quant,rocm | develop | - |
| - | [#17104](https://github.com/ROCm/rocm-systems/pull/17104) `docs(rocprofiler-compute): error handling guidelines` | rocm | ? | - |
| - | [#17108](https://github.com/ROCm/rocm-systems/pull/17108) `test(rocdecode): add stream_probe, a parser-only tool that reports how each stream drives the decoder` | rocm | ? | - |
| - | [#17110](https://github.com/ROCm/rocm-systems/issues/17110) `[Issue]: [HIP/CLR] hipGraphLaunch segfaults (memcpy to NULL) for a symbol or hipArray memcpy node with hipMemc` | bug,risk,rocm | ? | - |
| - | [#17111](https://github.com/ROCm/rocm-systems/pull/17111) `fix(clr): don't run symbol and array memcpy nodes as host-to-host copies` | bug,rocm | ? | - |
| - | [#17112](https://github.com/ROCm/rocm-systems/pull/17112) `Users/rmanocha/rocr submit prof` | rocm | ? | - |
| - | [#17113](https://github.com/ROCm/rocm-systems/pull/17113) `fix(rccl): launch a plan with its largest workgroup` | bug,rocm | ? | - |
| - | [#17114](https://github.com/ROCm/rocm-systems/pull/17114) `Test repeated VMM reservation lifecycles (refined from #16321)` | rocm | ? | - |
| P0 | [#17117](https://github.com/ROCm/rocm-systems/pull/17117) `perf(rccl): cheap post-send fence on single-node gfx950 by default` | perf,rocm | develop | - |
| - | [#17118](https://github.com/ROCm/rocm-systems/pull/17118) `[rocjitsu] Default CPU arithmetic to Loose semantics` | rocm | ? | - |
| - | [#17120](https://github.com/ROCm/rocm-systems/pull/17120) `feat(rocr): Add HSA_AMD_AGENT_INFO_MEMORY_COPY_PROPERTIES query` | rocm | ? | - |
| - | [#17122](https://github.com/ROCm/rocm-systems/pull/17122) `test(hip-tests): Build cluster occupancy tests for every AMD target` | infra,rocm | ? | - |
| - | [#17123](https://github.com/ROCm/rocm-systems/pull/17123) `fix(rocprofiler-compute): Scale MI300/MI350 vL1D BW by 64B CU path` | bug,quant,rocm | ? | - |
| - | [#17125](https://github.com/ROCm/rocm-systems/pull/17125) `[rocjitsu] Restore bit-exact gfx11 WMMA across lane groups` | rocm | ? | - |
| - | [#17127](https://github.com/ROCm/rocm-systems/pull/17127) `feat(rocprofiler-compute): Trace ROCTX ranges in the native tool` | rocm | ? | - |
| - | [#17128](https://github.com/ROCm/rocm-systems/issues/17128) `[HIP] hipMemcpyAsync on the null stream accepted during stream capture` | bug,rocm | ? | - |
| - | [#17129](https://github.com/ROCm/rocm-systems/pull/17129) `feat(rocJPEG): add and install sample-vcn-engine-busy.py` | rocm | ? | - |
| - | [#17130](https://github.com/ROCm/rocm-systems/pull/17130) `fix(rccl): gate fused doneEvent stopEvent behind RCCL_FUSED_DONE_EVENT (default off)` | bug,perf,rocm | ? | - |
| - | [#17131](https://github.com/ROCm/rocm-systems/pull/17131) `perf(rccl): unroll the source and destination loops when Unroll is 1` | perf,rocm | ? | - |
| - | [#17133](https://github.com/ROCm/rocm-systems/issues/17133) `[HIP] hipStreamWaitEvent with hipEventWaitExternal fails during stream capture` | bug,rocm | ? | - |
| - | [#17136](https://github.com/ROCm/rocm-systems/pull/17136) `[rocjitsu] Speed up exact DOT2 and DOT4 with the shared SIMD dot models` | perf,rocm | ? | - |
| - | [#17140](https://github.com/ROCm/rocm-systems/pull/17140) `feat(clr): add DEBUG_CLR_SERIALIZE_AQL_PUBLISH to serialize host AQL packet publication` | rocm | ? | - |
| - | [#17142](https://github.com/ROCm/rocm-systems/issues/17142) `[HIP] Null-stream wait on an event recorded in a stream capture accepted` | bug,rocm | ? | - |
| - | [#17143](https://github.com/ROCm/rocm-systems/issues/17143) `[HIP] gfx90a: tex1DLod/tex2DLod compile to an empty kernel` | bug,perf,rocm | ? | - |
| - | [#17145](https://github.com/ROCm/rocm-systems/pull/17145) `feat(rocr): add hsa_amd_memory_async_batch_copy_v2 with size_t entry counts and fail_index` | rocm | ? | - |
| - | [#17146](https://github.com/ROCm/rocm-systems/pull/17146) `feat(amdsmi): Add new baseboard, gpuboard, and VR temperatures` | rocm | ? | - |
| - | [#17147](https://github.com/ROCm/rocm-systems/pull/17147) `fix(amdsmi): report failed RAS block reads in total ECC count` | bug,rocm | ? | - |
| - | [#17149](https://github.com/ROCm/rocm-systems/pull/17149) `feat(rocSHMEM): add Claude agent skills and AGENTS.md, #AIROCSHMEM-591` | rocm | ? | - |
| - | [#17154](https://github.com/ROCm/rocm-systems/pull/17154) `Users/weibchen1111/odinlink tb5 net plugin v2` | rocm | ? | - |
| - | [#17155](https://github.com/ROCm/rocm-systems/pull/17155) `Users/weibchen1111/direct a2a allreduce hipgraph` | rocm | ? | - |
| - | [#17156](https://github.com/ROCm/rocm-systems/pull/17156) `fix(rccl): keep gfx1250 GIN/RMA on the GPU's own PCI-domain NIC` | bug,rocm | ? | - |
| - | [#17157](https://github.com/ROCm/rocm-systems/pull/17157) `feat(rocSHMEM): audit function attributes and specifiers, #AIROCSHMEM-590` | rocm | ? | - |
| P1 | [#17160](https://github.com/ROCm/rocm-systems/pull/17160) `fix(rocr): route H2D through the D2H blit on gfx94x only` | bug,rocm | develop | - |
| - | [#17162](https://github.com/ROCm/rocm-systems/pull/17162) `feat(rocSHMEM): import studied optimizations to accelerate build, #AIROCSHMEM-580` | infra,perf,rocm | ? | - |
| - | [#17163](https://github.com/ROCm/rocm-systems/issues/17163) `Report SDMA and copy-kernel transfer timing over LTTng` | perf | ? | - |
| - | [#17164](https://github.com/ROCm/rocm-systems/pull/17164) `feat(clr): time SDMA and copy-kernel transfers over LTTng` | perf,rocm | ? | - |
| - | [#17166](https://github.com/ROCm/rocm-systems/pull/17166) `test(clr): copy-tool unit tests and external LTTng copy-tracing scenarios` | rocm | ? | - |
| - | [#17167](https://github.com/ROCm/rocm-systems/pull/17167) `style(clr): clang-format the files the copy-tracing change touches` | bug,rocm | ? | - |
| - | [#17169](https://github.com/ROCm/rocm-systems/pull/17169) `Users/mc boomer/fix rocr runtime link drm amdgpu 16976` | bug,rocm | ? | - |
| - | [#17173](https://github.com/ROCm/rocm-systems/issues/17173) `Read ROCr code-object state from outside the process` |  | ? | - |
| - | [#17174](https://github.com/ROCm/rocm-systems/pull/17174) `feat(rocprofiler-sdk): add out-of-process code object reader` | rocm | ? | - |
| - | [#17176](https://github.com/ROCm/rocm-systems/pull/17176) `feat(rocr): publish a code object registry for out-of-process tools` | rocm | ? | - |
| - | [#17177](https://github.com/ROCm/rocm-systems/pull/17177) `feat(rdc): add the DME metric field RDC_FI_PROF_FETCH_SIZE` |  | ? | - |
| - | [#17180](https://github.com/ROCm/rocm-systems/pull/17180) `fix(clr): stage pinned host sources for DuringApiCall batch copies` | bug,infra,rocm | ? | - |
| - | [#17181](https://github.com/ROCm/rocm-systems/pull/17181) `fix(rocprofiler-compute): Rename AI L0 to AI GL0 on gfx120x` | bug,rocm | ? | - |
| - | [#17182](https://github.com/ROCm/rocm-systems/pull/17182) `fix(rocprofiler-systems): Keep GPU counter provider across attaches` | bug,rocm | ? | - |
| - | [#17184](https://github.com/ROCm/rocm-systems/pull/17184) `ci: point the skill checks at amd/skillgauge` | infra,rocm | ? | - |
| - | [#17185](https://github.com/ROCm/rocm-systems/pull/17185) `Update TheRock reference to (414dccb)` |  | ? | - |
| - | [#17186](https://github.com/ROCm/rocm-systems/issues/17186) `Skill checks reference the renamed amd/skillscope repository` | rocm | ? | - |
| - | [#17191](https://github.com/ROCm/rocm-systems/pull/17191) `fix(amdsmi): use driver-provided readable names for AMPP power profiles` | bug,rocm | ? | - |
| P1 | [#17192](https://github.com/ROCm/rocm-systems/pull/17192) `contrib/nccl_m2n: fix PIPE LSA on AMD and size the staging buffer pool` | bug,rocm | develop | - |
| - | [#17193](https://github.com/ROCm/rocm-systems/pull/17193) `build(deps-dev): bump cross-spawn from 7.0.6 to 7.1.2 in /emulation/rocjitsu/website/dashboard` | infra | ? | - |
| - | [#17195](https://github.com/ROCm/rocm-systems/pull/17195) `[rocjitsu] Avoid recompiling unchanged generated inputs` | bug,rocm | ? | - |
| - | [#17197](https://github.com/ROCm/rocm-systems/issues/17197) `[Issue]: RCCL profiler plugin soname changes between versions` | bug,rocm | ? | - |
| - | [#17198](https://github.com/ROCm/rocm-systems/pull/17198) `ci(amdsmi): report compiler warnings from the build in the job summary` | infra,rocm | ? | - |
| - | [#17199](https://github.com/ROCm/rocm-systems/pull/17199) `[rocjitsu] Calibrate cdna4 V_MAD_MIX and V_MFMA_F32 asymmetric FP_DENORM, IEEE=0, and mode 3` | rocm | ? | - |
| - | [#17200](https://github.com/ROCm/rocm-systems/pull/17200) `[rocjitsu] Qualify cdna4 V_DOT2_F32_F16 and V_CVT_PK_RTZ_F16_F32 for BitExactEmpirical mode 3` | rocm | ? | - |
| - | [#17201](https://github.com/ROCm/rocm-systems/pull/17201) `[rocjitsu] Qualify cdna4 half MAD and V_TRIG_PREOP_F64 for BitExactEmpirical mode 3` | rocm | ? | - |
| - | [#17202](https://github.com/ROCm/rocm-systems/issues/17202) `[rocjitsu][gfx942] rocr-debug-agent driver: 18 of 45 cases fail under rocJITsu` | rocm | ? | - |
| - | [#17203](https://github.com/ROCm/rocm-systems/pull/17203) `test(rocrtst): Add Blit variants of the async copy perf tests` | perf,rocm | ? | - |
| - | [#17204](https://github.com/ROCm/rocm-systems/pull/17204) `docs(rocprofiler-compute): Revise JAX HLD ` | rocm | ? | - |
| - | [#17205](https://github.com/ROCm/rocm-systems/pull/17205) `feat(rccl): add a device address sanitizer build option` | infra,rocm | ? | - |
| - | [#17206](https://github.com/ROCm/rocm-systems/pull/17206) `[rocjitsu] Reduce recompilation after ISA regeneration and the cost of compiling AMDGPU decoders and callbacks` | rocm | ? | - |
| - | [#17207](https://github.com/ROCm/rocm-systems/pull/17207) `fix(hipfile): Treat hipStreamLegacy as the default null stream` | bug,rocm | ? | - |
| - | [#17208](https://github.com/ROCm/rocm-systems/pull/17208) `fix(rocr): skip GPU targets the build toolchain cannot assemble` | bug,infra,rocm | ? | - |
| - | [#17209](https://github.com/ROCm/rocm-systems/pull/17209) `docs(hipfile): Fix the Python GPU I/O tutorial's example` | bug,rocm | ? | - |
| P1 | [#17212](https://github.com/ROCm/rocm-systems/pull/17212) `fix(rocr): treat an unregistered DMA peer as non-gang` | bug,rocm | develop | - |
| P1 | [#17213](https://github.com/ROCm/rocm-systems/pull/17213) `perf(rccl): split GIN Anvil SDMA puts across shared queues` | perf,rocm | develop | - |
| - | [#17214](https://github.com/ROCm/rocm-systems/pull/17214) `build(runtimes): install public libraries and headers` | infra,rocm | ? | - |
| - | [#17215](https://github.com/ROCm/rocm-systems/issues/17215) `4× MI350P accelerators in GPU server: PCIe aperture exhaustion collapses usable GPUs from 3 to 1` |  | ? | - |
| - | [#17216](https://github.com/ROCm/rocm-systems/pull/17216) `fix(rocr): swap the PC sampling TMA region instead of overwriting it in place` | bug,rocm | ? | - |
| - | [#17219](https://github.com/ROCm/rocm-systems/pull/17219) `test(rccl): make GIN symmetric collective skip checks collective` | rocm | ? | - |
| - | [#17220](https://github.com/ROCm/rocm-systems/pull/17220) `fix(rocr): Skip GPU kernels the compiler cannot build` | bug,infra,perf,rocm | ? | - |
| - | [#17222](https://github.com/ROCm/rocm-systems/pull/17222) `test(rccl): add host microtests for uncovered tuning models` | perf,rocm | ? | - |
| - | [#17226](https://github.com/ROCm/rocm-systems/pull/17226) `fix(amdsmi): report WSL BDFs from AMDSmiDrm so the BDF-without-libdrm test passes on WSL` | bug,rocm | ? | - |
| - | [#17228](https://github.com/ROCm/rocm-systems/pull/17228) `fix(clr) : Hold the child graph in ChildGraphNode instead of inheriting it` | bug,rocm | ? | - |
| - | [#17230](https://github.com/ROCm/rocm-systems/pull/17230) `fix(rocprofiler-sdk): preserve child traces with literal output prefixes` | bug,rocm | ? | - |
| - | [#17231](https://github.com/ROCm/rocm-systems/pull/17231) `fix(clr): Treat hipStreamLegacy like the null stream in stream query functions` | bug,rocm | ? | - |
| - | [#17234](https://github.com/ROCm/rocm-systems/pull/17234) `Fix certain hang scenarios with hostcall` | bug,rocm | ? | - |
| - | [#17236](https://github.com/ROCm/rocm-systems/pull/17236) `Update amdgpu-windows-interop wkmi: 169a74ed726a81ab3adc6d1a19390e05fe9782e2` | rocm | ? | - |
| - | [#17237](https://github.com/ROCm/rocm-systems/pull/17237) `fix(amdsmi): ignore the index-less current-clock line in pp_dpm_*` | bug,rocm | ? | - |
| - | [#17238](https://github.com/ROCm/rocm-systems/pull/17238) `docs(rocprofiler-compute): Standardize symbols and add trademark rules` | rocm | ? | - |
| - | [#17239](https://github.com/ROCm/rocm-systems/pull/17239) `build(deps): bump minimatch and eslint in /emulation/rocjitsu/website/dashboard` | infra | ? | - |
| - | [#17240](https://github.com/ROCm/rocm-systems/issues/17240) `[rocjitsu] Replace integer, memory, and FPSan CTS coverage` |  | ? | - |
| P1 | [#17242](https://github.com/ROCm/rocm-systems/issues/17242) `[HIP] hipMallocAsync leaks pool memory after out-of-memory` | bug,rocm | ? | - |
| - | [#17248](https://github.com/ROCm/rocm-systems/pull/17248) `[rocjitsu] Retire completed events once peer waves need no LDS evidence` | rocm | ? | - |
| - | [#17251](https://github.com/ROCm/rocm-systems/pull/17251) `perf(rccl): stagger GIN Anvil SDMA segment boundaries per queue` | perf,rocm | ? | - |
| - | [#17252](https://github.com/ROCm/rocm-systems/issues/17252) `Publish code objects with sealed memfds` |  | ? | - |
| - | [#17254](https://github.com/ROCm/rocm-systems/pull/17254) `feat(rccl): gate multi-segment registration on a comm-level plugin flag` | rocm | ? | - |
| - | [#17255](https://github.com/ROCm/rocm-systems/pull/17255) `feat(rccl): add the IB-MSEG copy of net_ib behind NCCL_MULTI_SEGMENT_REGISTER` | rocm | ? | - |
| P1 | [#17256](https://github.com/ROCm/rocm-systems/pull/17256) `feat(rccl): IB-MSEG per-segment registration and multi-segment P2P over GPUDirect RDMA` | rocm | users/atulkulk/netib-mseg/02-net-ib-multiseg-copy | - |
| - | [#17257](https://github.com/ROCm/rocm-systems/pull/17257) `feat(rccl): IB-MSEG per-segment GIN and RMA registration of multi-segment windows` | rocm | ? | - |
| - | [#17258](https://github.com/ROCm/rocm-systems/pull/17258) `test(rccl): multi-segment coverage for elastic, hybrid and CE paths` | rocm | ? | - |
| P1 | [#17259](https://github.com/ROCm/rocm-systems/pull/17259) `[ROCr] Reject zero-size single LINEAR op in async batch copy` | rocm | develop | - |
| - | [#17260](https://github.com/ROCm/rocm-systems/pull/17260) `feat(rocprofiler-sdk): add sealed-memfd code object reader` | rocm | ? | - |
| - | [#17262](https://github.com/ROCm/rocm-systems/pull/17262) `feat(rocr): publish code objects with sealed memfds` | rocm | ? | - |
| P1 | [#17263](https://github.com/ROCm/rocm-systems/issues/17263) `hipFile: async IO on unregistered stream deadlocks since #13367` | bug,risk | ? | - |
| - | [#17266](https://github.com/ROCm/rocm-systems/pull/17266) `test(rocprofv3): add SQ_INSTS_SALU as a gfx1250 common counter in kernel-replay validation` | perf,rocm | ? | - |
| - | [#17268](https://github.com/ROCm/rocm-systems/pull/17268) `docs(rocprofiler-compute): Add analyze unified output HLD and LLD` | rocm | ? | - |
| - | [#17269](https://github.com/ROCm/rocm-systems/issues/17269) `[Documentation]:  Fatal access violation in amdhip64_7.dll on Windows+ROCm at torch.cuda._lazy_init` | nvidia,rocm | ? | - |
| - | [#17271](https://github.com/ROCm/rocm-systems/pull/17271) `[rocprofiler-sdk] Fix HIP graph tracing hangs caused by completion signal reuse` | bug,rocm | ? | - |
| - | [#17272](https://github.com/ROCm/rocm-systems/issues/17272) `[Issue]: Linux gfx1151 rocprofiler-sdk: thread-trace (ATT) tests hit GPU memory access fault at 0x700000000000` | bug,infra,rocm | ? | - |
| - | [#17273](https://github.com/ROCm/rocm-systems/pull/17273) `fix(hip): key GPU detection on the amdgpu-arch exit code` | bug,rocm | ? | - |
| - | [#17274](https://github.com/ROCm/rocm-systems/pull/17274) `[ROCr] Reject asymmetric swap up front in async batch copy` | rocm | ? | - |
| - | [#17275](https://github.com/ROCm/rocm-systems/pull/17275) `test(rocrtst): check the v1 and v2 batch copy entry-count, reserved-field and version bounds from outside` | rocm | ? | - |
| - | [#17276](https://github.com/ROCm/rocm-systems/pull/17276) `[DO NOT MERGE] ci: test TheRock superrepo-scoped test selection` | infra,rocm | ? | - |
| - | [#17277](https://github.com/ROCm/rocm-systems/pull/17277) `ci(rdc): open agent PRs for DME metric drift` | infra,rocm | ? | - |
| P1 | [#17278](https://github.com/ROCm/rocm-systems/pull/17278) `fix(rocr): IPC for unaligned uncached allocations` | bug,rocm | develop | - |
| - | [#17280](https://github.com/ROCm/rocm-systems/pull/17280) `Add unit coverage for the instruction CTS migration` | rocm | ? | - |
| - | [#17281](https://github.com/ROCm/rocm-systems/pull/17281) `feat(rocJPEG): add MD5 checks of decoded images to samples and CTests` | rocm | ? | - |
| P1 | [#17282](https://github.com/ROCm/rocm-systems/pull/17282) `perf(rccl): improve GIN proxy perf on AINIC` | perf,rocm | develop | - |
| - | [#17284](https://github.com/ROCm/rocm-systems/issues/17284) `[rocprofiler-sdk] hsa_queue_destroy wrapper never destroys the queue: every CU-masked HIP stream leaks its har` | rocm | ? | - |
| - | [#17285](https://github.com/ROCm/rocm-systems/issues/17285) `[clr] CU-masked queues released on the async-events thread stay alive until 8 have accumulated; on gfx1201 the` | infra,rocm | ? | - |
| P1 | [#17286](https://github.com/ROCm/rocm-systems/pull/17286) `fix(rocprofiler-sdk): release the queue in the intercepted hsa_queue_destroy` | bug,infra,rocm | develop | - |
| - | [#17287](https://github.com/ROCm/rocm-systems/pull/17287) `fix(clr): destroy deferred CU-masked queues when the next stream is created` | bug,rocm | ? | - |
| - | [#17288](https://github.com/ROCm/rocm-systems/pull/17288) `fix(clr): use the v2 batch copy entry point when the loaded ROCr provides it` | bug,rocm | ? | - |
| - | [#17289](https://github.com/ROCm/rocm-systems/pull/17289) `fix(rocJPEG): don't crash destroying a handle whose create failed` | bug,rocm | ? | - |
| - | [#17290](https://github.com/ROCm/rocm-systems/pull/17290) `fix(rocDecode): don't reuse a VA context whose initialization failed` | bug,rocm | ? | - |
| - | [#17291](https://github.com/ROCm/rocm-systems/pull/17291) `build(hipfile): Reject unsupported HIPFILE_CXX_STANDARD values` | infra,rocm | ? | - |
| - | [#17292](https://github.com/ROCm/rocm-systems/issues/17292) `[clr] hipHostRegister maps the range on every visible GPU, so registration time grows with the GPU count` |  | ? | - |
| - | [#17293](https://github.com/ROCm/rocm-systems/pull/17293) `[clr] Add HIP_HOST_REGISTER_LAZY_MAP: map non-portable hipHostRegister on the current device only` | rocm | ? | - |
| P0 | [#17294](https://github.com/ROCm/rocm-systems/pull/17294) `fix(clr): fail graph packet capture cleanly when kernel argument allocation fails` | bug,perf,rocm | develop | - |
| - | [#17295](https://github.com/ROCm/rocm-systems/issues/17295) `[HIP][Windows][gfx1201] A single `hipModuleLaunchKernel` dispatch stalls at `-O3` and completes at `-O1`` | rocm | ? | - |
| - | [#17297](https://github.com/ROCm/rocm-systems/pull/17297) `refactor(hipfile): Make fallback and host overrides atomic` | rocm | ? | - |
| - | [#17298](https://github.com/ROCm/rocm-systems/pull/17298) `fix(rocprofiler-sdk): correct gfx1100 cycle metrics` | bug,rocm | ? | - |
| - | [#17299](https://github.com/ROCm/rocm-systems/pull/17299) `feat(ci): Add TheRock infrastructure team to CI code owners` | infra,rocm | ? | - |
| - | [#17300](https://github.com/ROCm/rocm-systems/pull/17300) `fix(rocprofiler-sdk): release buffer locks when destroy returns BUSY` | bug,infra,rocm | ? | - |
| - | [#17301](https://github.com/ROCm/rocm-systems/pull/17301) `fix(rocprofiler-compute): correct gfx1100 cycle metrics` | bug,rocm | ? | - |
| - | [#17302](https://github.com/ROCm/rocm-systems/pull/17302) `fix(rocprofiler-sdk): accept long numeric values in boolean env vars` | bug,rocm | ? | - |
| - | [#17303](https://github.com/ROCm/rocm-systems/pull/17303) `fix(rocprofiler-sdk): update the PC sampling correlation cache only after a lookup succeeds` | bug,perf,rocm | ? | - |
| - | [#17304](https://github.com/ROCm/rocm-systems/pull/17304) `fix(rocprofiler-compute): retain gfx1100 capture provenance` | bug,rocm | ? | - |
| - | [#17305](https://github.com/ROCm/rocm-systems/pull/17305) `fix(rocprofiler-sdk): reject invalid SPM parameter types at config creation` | bug,rocm | ? | - |
| - | [#17306](https://github.com/ROCm/rocm-systems/pull/17306) `Update TheRock reference to (096218b)` |  | ? | - |
| - | [#17307](https://github.com/ROCm/rocm-systems/pull/17307) `fix(rocprofiler-sdk): detect derived counters defined in terms of themselves` | bug,rocm | ? | - |
| P0 | [#17308](https://github.com/ROCm/rocm-systems/pull/17308) `fix(rocr): import dmabuf VMM handles into the owning GPU for CPU access` | bug,rocm | develop | - |
| - | [#17310](https://github.com/ROCm/rocm-systems/pull/17310) `fix(rocprofiler-sdk): expand counter aliases with all of the target's state` | bug,rocm | ? | - |
| - | [#17311](https://github.com/ROCm/rocm-systems/pull/17311) `fix(rocprofiler-sdk): refresh every agent's dimension cache after a counter is created` | bug,perf,rocm | ? | - |
| - | [#17312](https://github.com/ROCm/rocm-systems/pull/17312) `[rocjitsu] Add opt-in per-access deduplication to the race plugin` | bug,risk,rocm | ? | - |
| - | [#17313](https://github.com/ROCm/rocm-systems/pull/17313) `fix(rocprofiler-sdk): reject counters with incompatible dimensions in rocprofiler_create_counter` | bug,rocm | ? | - |
| - | [#17314](https://github.com/ROCm/rocm-systems/pull/17314) `fix(rocprofiler-sdk): deliver records stranded by a BUSY flush on the next blocking flush` | bug,rocm | ? | - |
| - | [#17316](https://github.com/ROCm/rocm-systems/pull/17316) `feat(hip): add hipMemcpyBatchAsync graph node and hipGraphNodeGetParams` | rocm | ? | - |
| - | [#17317](https://github.com/ROCm/rocm-systems/issues/17317) `[Issue]: hipIpcGetMemHandle fails for small non-page-multiple uncached allocations on gfx120x` |  | ? | - |
| - | [#17318](https://github.com/ROCm/rocm-systems/issues/17318) `[HIP] Module launch APIs accept grids with more than 65536 workgroups in Y/Z on gfx12; the excess workgroups n` | rocm | ? | - |
| - | [#17319](https://github.com/ROCm/rocm-systems/pull/17319) `fix(clr): reject gfx12 grids with more than 65536 workgroups in Y/Z on every launch path` | bug,rocm | ? | - |
| - | [#17320](https://github.com/ROCm/rocm-systems/pull/17320) `fix(hip-tests): restore unconditional last-error cleanup parity` | bug,rocm | ? | - |
| - | [#17321](https://github.com/ROCm/rocm-systems/pull/17321) `test(rccl): split-share child inherits net plugin version` | rocm | ? | - |
| - | [#17322](https://github.com/ROCm/rocm-systems/pull/17322) `rocr-debug-agent: Keep URI parameters that have no value` | bug,rocm | ? | - |
| P1 | [#17323](https://github.com/ROCm/rocm-systems/issues/17323) `[RCCL] Deadlock when an eager collective is enqueued while a graph with collectives on the same communicator i` | risk,rocm | ? | - |
| P0 | [#17324](https://github.com/ROCm/rocm-systems/issues/17324) `[RCCL] sendProxyProgress asserts `sendSize == size` for graph-registered buffers (NCCL_GRAPH_REGISTER=1); cros` | rocm | ? | - |
| - | [#17326](https://github.com/ROCm/rocm-systems/pull/17326) `fix(rocprofiler-systems): Keep every pause sample during an AMD SMI sweep` | bug,rocm | ? | - |
| - | [#17328](https://github.com/ROCm/rocm-systems/issues/17328) `[Issue][ROCr] AgentPropertiesTests fails after #16568 disables hsa_system_extension_supported` | infra,rocm | ? | - |
| - | [#17329](https://github.com/ROCm/rocm-systems/pull/17329) `fix(hipfile): Correct Python async docs and remove dead error branches` | bug,rocm | ? | - |
| - | [#17330](https://github.com/ROCm/rocm-systems/pull/17330) `fix(rocr): Build gfx13 shaders only when clang supports gfx1310` | bug,infra,rocm | ? | - |
| - | [#17331](https://github.com/ROCm/rocm-systems/pull/17331) `contrib/nccl_m2n: fix PIPE hangs with strided split-comm and misaligned shards` | bug,rocm | ? | - |
| - | [#17332](https://github.com/ROCm/rocm-systems/pull/17332) `contrib/nccl_m2n: raise MAX_SOURCES and make the PIPE control slot count configurable` | rocm | ? | - |
| - | [#17334](https://github.com/ROCm/rocm-systems/pull/17334) `fix(hip-test) P2P bidirectional perf test` | bug,perf,rocm | ? | - |
| - | [#17336](https://github.com/ROCm/rocm-systems/pull/17336) `fix(rocr): authenticate IPC dma-buf socket peers by uid` | bug,rocm | ? | - |
| P1 | [#17337](https://github.com/ROCm/rocm-systems/pull/17337) `fix(rocr): Reland "Return an error from deprecated HSA APIs" with AgentPropertiesTests fix` | bug,rocm | develop | - |
| - | [#17338](https://github.com/ROCm/rocm-systems/pull/17338) `[rocjitsu][consan] Observe gfx950 direct-to-LDS buffer loads` | rocm | ? | - |
| P0 | [#17341](https://github.com/ROCm/rocm-systems/pull/17341) `fix(clr): add system scope to shader copies into host memory` | bug,rocm | develop | - |
| - | [#17342](https://github.com/ROCm/rocm-systems/pull/17342) `[rocjitsu] Name bit-exact semantics by their guarantees` | rocm | ? | - |
| - | [#17343](https://github.com/ROCm/rocm-systems/pull/17343) `[rocjitsu] Add a bit-exact arithmetic launch shorthand` | rocm | ? | - |
| P1 | [#17344](https://github.com/ROCm/rocm-systems/pull/17344) `rocprofiler-sdk: preserve CU mask and priority on replacement queues` | rocm | develop | - |
| - | [#17345](https://github.com/ROCm/rocm-systems/pull/17345) `[rocjitsu][consan] Observe gfx942 direct-to-LDS B32 loads` | rocm | ? | - |
| - | [#17346](https://github.com/ROCm/rocm-systems/pull/17346) `Added reading correlated event groups (Experimental)` | rocm | ? | - |
| - | [#17347](https://github.com/ROCm/rocm-systems/pull/17347) `[rocjitsu][consan] Observe gfx1250 async writes into LDS` | rocm | ? | - |
| - | [#17348](https://github.com/ROCm/rocm-systems/pull/17348) `[rocjitsu][consan] Observe gfx1250 async reads from LDS` | rocm | ? | - |
| - | [#17349](https://github.com/ROCm/rocm-systems/pull/17349) `test(rccl): cover CE reduce Prod and one-block grid` | rocm | ? | - |
| - | [#17351](https://github.com/ROCm/rocm-systems/pull/17351) `feat(ci): bump TheRock to 77ef8c9 and drop configure_external_repo_ci` | infra,rocm | ? | - |
| - | [#17352](https://github.com/ROCm/rocm-systems/pull/17352) `perf(rccl): one TDM wait per tile and no tier rounding for small AllGather shards` | perf,rocm | ? | - |
| - | [#17353](https://github.com/ROCm/rocm-systems/pull/17353) `perf(rccl): cap the gfx1250 DDA AllGather LL tier at 512 KiB` | perf,rocm | ? | - |
| - | [#17354](https://github.com/ROCm/rocm-systems/pull/17354) `perf(rccl): raise the cross-tray symmetric TDM AllGather edge by shard size` | perf,rocm | ? | - |
| - | [#17355](https://github.com/ROCm/rocm-systems/pull/17355) `Test PR Bot reusable workflow` | infra,rocm | ? | - |
| - | [#17356](https://github.com/ROCm/rocm-systems/pull/17356) `ci(amdsmi): add a host GPU lock so runners can share one GPU` | infra,rocm | ? | - |
| P1 | [#17358](https://github.com/ROCm/rocm-systems/pull/17358) `feat(rccl): lift the GIN Anvil fabric-pod rank cap from 16 to 64` | rocm | users/dondai/rocm-31014-anvil-split-put | - |
| - | [#17359](https://github.com/ROCm/rocm-systems/pull/17359) `fix(rocprofiler-systems): fix OMPT crash and missing data for GPU offload binaries` | bug,rocm | ? | - |
| - | [#17360](https://github.com/ROCm/rocm-systems/pull/17360) `feat(rocprofiler-compute): Collect PC samples in the native tool` | rocm | ? | - |
| - | [#17363](https://github.com/ROCm/rocm-systems/pull/17363) `test(rccl): cover Simple AllReduce bias tails on gfx950` | rocm | ? | - |
| - | [#17364](https://github.com/ROCm/rocm-systems/pull/17364) `test(rocr): Cover Host access on peer-GPU imported VMM handles` | rocm | ? | - |
| - | [#17365](https://github.com/ROCm/rocm-systems/pull/17365) `feat(rocr): PC sampling through the DRM profiler ioctl` | rocm | ? | - |
| - | [#17366](https://github.com/ROCm/rocm-systems/pull/17366) `test(rocrtst): Add hsa_amd_memory_async_batch_copy tests` | rocm | ? | - |
| - | [#17367](https://github.com/ROCm/rocm-systems/pull/17367) `perf(rccl): push to half the ranks at a time in the gfx1250 DDA AllToAll TDM push` | perf,rocm | ? | - |
| - | [#17368](https://github.com/ROCm/rocm-systems/pull/17368) `test(rccl): device rows for the peer-phased gfx1250 DDA AllToAll TDM push` | rocm | ? | - |
| - | [#17369](https://github.com/ROCm/rocm-systems/pull/17369) `build(rccl): compile DDA fabric AllReduce kernels for gfx1250 only` | infra,perf,rocm | ? | - |
| - | [#17371](https://github.com/ROCm/rocm-systems/pull/17371) `test(rccl): cover fp8 device scalars and Simple tails` | quant,rocm | ? | - |
| - | [#17372](https://github.com/ROCm/rocm-systems/pull/17372) `test(rccl): update DDA threshold expectations in tests` | rocm | ? | - |
| - | [#17373](https://github.com/ROCm/rocm-systems/pull/17373) `[rocjitsu] Reject BitExactEmpirical mode 3 on status-raising gfx950 V_CVT_SCALEF32_*` | rocm | ? | - |
| - | [#17374](https://github.com/ROCm/rocm-systems/pull/17374) `[rocjitsu] Calibrate gfx950 V_DIV_FMAS and V_DIV_FIXUP TRAPSTS and mode 3` | rocm | ? | - |
| - | [#17375](https://github.com/ROCm/rocm-systems/pull/17375) `[rocjitsu] Qualify gfx950 zero-TRAPSTS packed conversions for BitExactEmpirical mode 3` | rocm | ? | - |
| - | [#17376](https://github.com/ROCm/rocm-systems/pull/17376) `feature(rocshmem): add CMakePresets.json` | rocm | ? | - |
| - | [#17377](https://github.com/ROCm/rocm-systems/pull/17377) `fix(clr): Fix the CTS compiler test errors` | bug,rocm | ? | - |
| P1 | [#17378](https://github.com/ROCm/rocm-systems/pull/17378) `fix(clr): defer final GraphExecBase release off HSA async signal thread` | bug,infra,rocm | develop | - |
| - | [#17379](https://github.com/ROCm/rocm-systems/pull/17379) `fix(rocr): ROCM-33192 Fix IPC imports for cpu agents` | bug,rocm | ? | - |
| - | [#17380](https://github.com/ROCm/rocm-systems/pull/17380) `feat(amdsmi): select NPM and baseboard devices via pm_dev_attr` | rocm | ? | - |
| - | [#17383](https://github.com/ROCm/rocm-systems/issues/17383) `Explore code-object debugger rendezvous descriptors` |  | ? | - |
| - | [#17384](https://github.com/ROCm/rocm-systems/pull/17384) `test(rccl): cover grouped symmetric work boundaries` | rocm | ? | - |
| - | [#17385](https://github.com/ROCm/rocm-systems/pull/17385) `refactor(rccl): pick DDA IPC barrier fences with if constexpr` | rocm | ? | - |
| - | [#17386](https://github.com/ROCm/rocm-systems/pull/17386) `[ROCr] Make the SDMA-disabled batch-copy fallback asynchronous` | rocm | ? | - |
| - | [#17387](https://github.com/ROCm/rocm-systems/pull/17387) `rocprofiler-sdk: keep PC sampling on the inline dispatch path` | rocm | ? | - |
| - | [#17389](https://github.com/ROCm/rocm-systems/pull/17389) `feat(rocr): add code-object debugger rendezvous demo` | rocm | ? | - |
| P1 | [#17392](https://github.com/ROCm/rocm-systems/pull/17392) `fix(rocr): route same-device DmaCopy by agents+size, not direction` | bug,rocm | develop | - |
| - | [#17393](https://github.com/ROCm/rocm-systems/pull/17393) `SWDEV-621861 - Support SRGB for 1 and 2 channnels` | rocm | ? | - |
| - | [#17394](https://github.com/ROCm/rocm-systems/pull/17394) `ci(rccl): build and upload the nccl.m2n and nccl4py wheels` | infra,nvidia,rocm | ? | - |
| P1 | [#17395](https://github.com/ROCm/rocm-systems/pull/17395) `fix(rocr): broadcast/multicast fall back to fan-out on packet rejection` | bug,rocm | develop | - |
| - | [#17397](https://github.com/ROCm/rocm-systems/pull/17397) `fix(clr): fix the scope on copy to host` | bug,rocm | ? | - |
| - | [#17398](https://github.com/ROCm/rocm-systems/pull/17398) `feat(rocprofiler-sdk): end SPM cleanly with timestamp drain` | rocm | ? | - |
| - | [#17400](https://github.com/ROCm/rocm-systems/pull/17400) `[rocjitsu] Extract the AMDGPU CU execution library` | rocm | ? | - |
| - | [#17402](https://github.com/ROCm/rocm-systems/pull/17402) `test(rccl): cover Tree Simple AllReduce bias across nodes` | rocm | ? | - |
| - | [#17403](https://github.com/ROCm/rocm-systems/pull/17403) `test(rccl): cover revoke with an unmatched P2P receive` | rocm | ? | - |
| - | [#17404](https://github.com/ROCm/rocm-systems/pull/17404) `fix(rocshmem): initialize all constmem __constant__ members from rocshmem_hipmodule_init` | bug,rocm | ? | - |
| - | [#17405](https://github.com/ROCm/rocm-systems/pull/17405) `fix(rocprofiler-sdk): wait for live queues during finalization` | bug,rocm | ? | - |
| P0 | [#17406](https://github.com/ROCm/rocm-systems/pull/17406) `fix(rccl): store the Simple FIFO size with system scope` | bug,rocm | develop | - |
| - | [#17407](https://github.com/ROCm/rocm-systems/pull/17407) `[rocprofiler-systems]: Fix AI NIC agent fields, duplicates and PMC binding` | bug,rocm | ? | - |
| - | [#17409](https://github.com/ROCm/rocm-systems/pull/17409) `fix(rocshmem)  hsaco dep tracking` | bug,rocm | ? | - |
| - | [#17410](https://github.com/ROCm/rocm-systems/pull/17410) `perf(rocprofiler-sdk): reduce signal-less multi-GPU contention` | perf,rocm | ? | - |
| - | [#17412](https://github.com/ROCm/rocm-systems/pull/17412) `[rocjitsu] Match complete arithmetic symbols in routing tests` | rocm | ? | - |
| - | [#17413](https://github.com/ROCm/rocm-systems/pull/17413) `[rocjitsu] Reuse RDNA3 arithmetic paths for selected RDNA3.5 instructions` | rocm | ? | - |
| - | [#17414](https://github.com/ROCm/rocm-systems/pull/17414) `[rocjitsu] Route RDNA3.5 arithmetic and VOPD through RDNA3 kernels` | perf,rocm | ? | - |
| P1 | [#17415](https://github.com/ROCm/rocm-systems/pull/17415) `fix(rccl): reject unsupported device unpack plugins on AMD` | bug,rocm | develop | - |
| - | [#17416](https://github.com/ROCm/rocm-systems/pull/17416) `[rocjitsu] Enable bit-exact numeric conversions for RDNA1 and RDNA2` | rocm | ? | - |
| - | [#17417](https://github.com/ROCm/rocm-systems/pull/17417) `[rocjitsu] Enable bit-exact numeric arithmetic for RDNA1 and RDNA2` | rocm | ? | - |
| - | [#17418](https://github.com/ROCm/rocm-systems/pull/17418) `[rocjitsu] Fix RDNA1/2 legacy multiply SDWA output handling` | bug,rocm | ? | - |
| - | [#17419](https://github.com/ROCm/rocm-systems/pull/17419) `[rocjitsu] Match RDNA2 DOT2 rounding to hardware` | rocm | ? | - |
| - | [#17420](https://github.com/ROCm/rocm-systems/pull/17420) `[rocjitsu] Add AVX2 and AVX-512 kernels for RDNA2 DOT2` | perf,rocm | ? | - |
| - | [#17421](https://github.com/ROCm/rocm-systems/pull/17421) `[rocjitsu] Enable bit-exact RDNA1 FP32 MAC/MAD` | rocm | ? | - |
| - | [#17422](https://github.com/ROCm/rocm-systems/pull/17422) `[rocjitsu] Enable bit-exact RDNA2 and shared gfx10 interpolation` | rocm | ? | - |
| - | [#17423](https://github.com/ROCm/rocm-systems/pull/17423) `[rocjitsu] Match RDNA1 FP32 interpolation rounding to hardware` | rocm | ? | - |
| - | [#17424](https://github.com/ROCm/rocm-systems/pull/17424) `[rocjitsu] Add AVX2 and AVX-512 kernels for RDNA1 interpolation` | perf,rocm | ? | - |
| - | [#17425](https://github.com/ROCm/rocm-systems/pull/17425) `[rocjitsu] Enable mode 3 for RDNA1 FP32 interpolation` | rocm | ? | - |
| - | [#17426](https://github.com/ROCm/rocm-systems/pull/17426) `[rocjitsu] Exercise nonuniform arithmetic inputs across lane groups` | rocm | ? | - |
| - | [#17427](https://github.com/ROCm/rocm-systems/pull/17427) `fix(rocrtst): stop asserting the AMD profiler extension publishes a table` | bug,rocm | ? | - |
| - | [#17428](https://github.com/ROCm/rocm-systems/pull/17428) `test(rocrtst): fix the trap handler tests that asserted unreachable behaviour` | bug,rocm | ? | - |
| - | [#17429](https://github.com/ROCm/rocm-systems/pull/17429) `docs(rocprofiler-sdk): range replay user guide, after application replay` | rocm | ? | - |
| - | [#17430](https://github.com/ROCm/rocm-systems/pull/17430) `fix(rocprofv3): skip kernel and range replay while counter collection is paused` | bug,perf,rocm | ? | - |
| - | [#17431](https://github.com/ROCm/rocm-systems/pull/17431) `feat(rocprofiler-sdk): rocprofv3 replay modes for range replay` | rocm | ? | - |
| - | [#17432](https://github.com/ROCm/rocm-systems/pull/17432) `[rocprofiler-sdk] Range replay: replay MPI processes within a range (host replay, lockstep)` | rocm | ? | - |
| - | [#17433](https://github.com/ROCm/rocm-systems/pull/17433) `fix(hipfile): Reject files opened with O_APPEND` | bug,rocm | ? | - |
| P1 | [#17434](https://github.com/ROCm/rocm-systems/pull/17434) `fix(rccl): fail a broadcast batch that cannot fit an empty kernel plan` | bug,perf,rocm | develop | - |
| - | [#17435](https://github.com/ROCm/rocm-systems/pull/17435) `Update TheRock reference to (59faeea)` |  | ? | - |
| P1 | [#17436](https://github.com/ROCm/rocm-systems/pull/17436) `fix(libhsakmt): turn off SVM host unregister by default` | bug,rocm | develop | - |
| - | [#17437](https://github.com/ROCm/rocm-systems/issues/17437) `compatible-accelerators: Strix/Halo row lists only gfx1153, so gfx1151 reads as unsupported` | rocm | ? | - |
| - | [#17438](https://github.com/ROCm/rocm-systems/issues/17438) `instrumenting-binaries eval expects a redundant -ME alongside -MR` |  | ? | - |
| - | [#17439](https://github.com/ROCm/rocm-systems/pull/17439) `test(rccl): size the RAS GPU diagnostics peerInfo fixture to the comm` | rocm | ? | - |
| - | [#17440](https://github.com/ROCm/rocm-systems/pull/17440) `test(rccl): cover RAS peers update from a dead sender and a null collective` | rocm | ? | - |
| - | [#17441](https://github.com/ROCm/rocm-systems/pull/17441) `fix(rocprof-sys): Fail fast when sampling tmp file cannot be created` | bug,rocm | ? | - |
| - | [#17443](https://github.com/ROCm/rocm-systems/pull/17443) `feat(rccl): report amdgpu GPU faults in the RAS Xid/SXid check` | rocm | ? | - |
| - | [#17444](https://github.com/ROCm/rocm-systems/pull/17444) `[RCCL] Use --use_rocm for the ib_write_bw diagnostics GPU memory path` | rocm | ? | - |
| - | [#17445](https://github.com/ROCm/rocm-systems/pull/17445) `[RCCL] Forward RAS diagnostics requests before collecting locally` | rocm | ? | - |
| - | [#17446](https://github.com/ROCm/rocm-systems/pull/17446) `[RCCL] Run the ib_write_bw diagnostics on the IB-CAST transport` | rocm | ? | - |
| - | [#17447](https://github.com/ROCm/rocm-systems/pull/17447) `feat(rocprofiler-compute): Enable initial gfx1100 profiling` | rocm | ? | - |
| - | [#17448](https://github.com/ROCm/rocm-systems/pull/17448) `fix(clr,hip-tests): run batch peer-to-peer copies when peer access is not enabled` | bug,rocm | ? | - |
| - | [#17450](https://github.com/ROCm/rocm-systems/pull/17450) `[rocjitsu][consan] Observe dense gfx1250 tensor loads into LDS` | rocm | ? | - |
| - | [#17451](https://github.com/ROCm/rocm-systems/pull/17451) `fix(rocprofiler-systems): use Dyninst's libdyninstAPI_RT for runtime instrumentation` | bug,infra,rocm | ? | - |
| P1 | [#17452](https://github.com/ROCm/rocm-systems/pull/17452) `[RCCL] Disable cuMem when hipMemImportFromShareableHandle reads the POSIX fd through a pointer` | rocm | develop | - |
| - | [#17453](https://github.com/ROCm/rocm-systems/pull/17453) `[RCCL] Track the RAS Xid/SXid kernel-log scan by kmsg sequence number` | perf,rocm | ? | - |
| - | [#17454](https://github.com/ROCm/rocm-systems/pull/17454) `test(hip-tests): isolate fresh HIP initialization cases with self-exec workers` | rocm | ? | - |
| - | [#17455](https://github.com/ROCm/rocm-systems/issues/17455) `[Documentation]: Redistribution of the HIP runtime (amdhip64_7.dll) on Windows` | rocm | ? | - |
| - | [#17456](https://github.com/ROCm/rocm-systems/pull/17456) `Update amdgpu-windows-interop wkmi: 67c7b3d2ff8093d4cb1c5e58085da145880e4825` | rocm | ? | - |
| P0 | [#17457](https://github.com/ROCm/rocm-systems/pull/17457) `perf(rccl): smaller Broadcast/Reduce chunks on single-node gfx950` | perf,rocm | develop | - |
| - | [#17459](https://github.com/ROCm/rocm-systems/pull/17459) `ci(rccl): run the nccl-m2n-py checks in GHa` | infra,nvidia,rocm | ? | - |
| - | [#17461](https://github.com/ROCm/rocm-systems/pull/17461) `[rocjitsu][Feature] LDS accesses in flight at a barrier for `race_detector`` | rocm | ? | - |
| - | [#17462](https://github.com/ROCm/rocm-systems/pull/17462) `[rocprofiler-sdk] Fix gfx1250 async-copy, thread-trace, and device-counting stalls` | bug,rocm | ? | - |
| - | [#17466](https://github.com/ROCm/rocm-systems/pull/17466) `fix(rccl): detect --use_rocm flags in ib_write_bw diagnostic` | bug,rocm | ? | - |
| - | [#17467](https://github.com/ROCm/rocm-systems/pull/17467) `[rocjitsu][consan] Observe dense gfx1250 tensor stores from LDS` | rocm | ? | - |
| - | [#17468](https://github.com/ROCm/rocm-systems/pull/17468) `fix(rocdecode): run a decoder's HIP calls on its own device` | bug,rocm | ? | - |
| - | [#17469](https://github.com/ROCm/rocm-systems/pull/17469) `[rocjitsu][consan] Sample gfx1250 tensor DMA descriptor layouts` | rocm | ? | - |
| - | [#17472](https://github.com/ROCm/rocm-systems/pull/17472) `fix(clr): add else path for newer builtins` | bug,rocm | ? | - |
| - | [#17473](https://github.com/ROCm/rocm-systems/pull/17473) `[rocjitsu][consan] Qualify cross-wave tensor DMA ordering` | rocm | ? | - |
| - | [#17474](https://github.com/ROCm/rocm-systems/pull/17474) `[rocjitsu] Clear LD_PRELOAD for ps in the debugger launch test` | rocm | ? | - |
| P1 | [#17475](https://github.com/ROCm/rocm-systems/pull/17475) `feat(rccl): hierarchical allgather for DPX mode (no symmetric registration)` | rocm | develop | - |
| - | [#17477](https://github.com/ROCm/rocm-systems/pull/17477) `ci(rccl): enable ccache for host unit tests` | infra,rocm | ? | - |
| - | [#17478](https://github.com/ROCm/rocm-systems/pull/17478) `refactor(rocr): Remove dead functions and unreachable null checks` | rocm | ? | - |
| - | [#17479](https://github.com/ROCm/rocm-systems/issues/17479) `[ci] Add complete-diff scoped formatting checks` | infra | ? | - |
| - | [#17480](https://github.com/ROCm/rocm-systems/issues/17480) `[runtimes] Add standalone host CI and contract test infrastructure` | infra | ? | - |
| - | [#17481](https://github.com/ROCm/rocm-systems/pull/17481) `ci(runtimes): complete host CI dependency and ABI checks` | infra,rocm | ? | - |
| - | [#17482](https://github.com/ROCm/rocm-systems/pull/17482) `ci(formatting): validate scoped formatting on every PR edit` | infra,rocm | ? | - |
| - | [#17483](https://github.com/ROCm/rocm-systems/pull/17483) `feat(amdsmi): expose the GPU energy counter in the Go bindings` | rocm | ? | - |
| P1 | [#17484](https://github.com/ROCm/rocm-systems/issues/17484) `gfx1201: second HIP process starved while another keeps its queues busy` | bug,rocm | ? | - |
| P0 | [#17485](https://github.com/ROCm/rocm-systems/pull/17485) `fix(rccl): export the barrier-session destroy thunks from librccl_device.bc` | bug,rocm | develop | - |
| - | [#17486](https://github.com/ROCm/rocm-systems/pull/17486) `feat(rocprofiler-sdk): host range replay on develop (sigsetjmp/siglongjmp), no packet re-submit` | rocm | ? | - |
| - | [#17487](https://github.com/ROCm/rocm-systems/issues/17487) `[hip-tests][host-ASan] assembly-file check in AtomicAdd / unsafeAtomicAdd tests never finds its file, and the ` | bug,rocm | ? | - |
| - | [#17488](https://github.com/ROCm/rocm-systems/issues/17488) `[hip-tests][host-ASan] Unit_BuiltinAtomicsRTC_* never call hipModuleUnload, so LeakSanitizer fails them under ` | bug,rocm | ? | - |
| - | [#17489](https://github.com/ROCm/rocm-systems/issues/17489) `[hip-tests][host-ASan] Unit_unsafeAtomicAdd_CoherentRTCwithoutflag writes a double into a 4-byte hipHostMalloc` | bug,risk,rocm | ? | - |
| - | [#17490](https://github.com/ROCm/rocm-systems/issues/17490) `[hip-tests][host-ASan] Unit_hipKernelSetCacheConfig_Negative reads a destroyed stack variable in its unique_pt` | bug,rocm | ? | - |
| P0 | [#17491](https://github.com/ROCm/rocm-systems/issues/17491) `[clr][host-ASan] hipMemGetHandleForAddressRange drops the dmabuf export offset, so imported views map the wron` | bug | ? | - |
| - | [#17492](https://github.com/ROCm/rocm-systems/pull/17492) `feat(rocprofiler-sdk): Code object notify` | rocm | ? | - |
| - | [#17493](https://github.com/ROCm/rocm-systems/pull/17493) `(rocr): AILIROCR-572 rocr support for slth` | rocm | ? | - |
| - | [#17494](https://github.com/ROCm/rocm-systems/pull/17494) `fix(rocprofiler-register): Disable force-loading when ROCPROFILER_REGISTER_LIBRARY is set` | bug,rocm | ? | - |
| - | [#17495](https://github.com/ROCm/rocm-systems/pull/17495) `fix(clr): fix GraphWithMoreAllocFreeNodes failures on Windows/PAL from counter race and missing lock` | bug,risk,rocm | ? | - |
| - | [#17496](https://github.com/ROCm/rocm-systems/pull/17496) `test(rccl): cover GIN transfer and barrier boundaries` | rocm | ? | - |
| - | [#17497](https://github.com/ROCm/rocm-systems/pull/17497) `(bug fix) rocDecode: Pair AVC fields from the DPB instead of a count of fields seen` | bug,rocm | ? | - |
| - | [#17498](https://github.com/ROCm/rocm-systems/pull/17498) `[rocprofiler-sdk][tests] Clean up attach-tree targets on failure and handle session-suffixed output` | rocm | ? | - |
| - | [#17499](https://github.com/ROCm/rocm-systems/pull/17499) `[rocprofiler-sdk] Range replay in one PR: host replay and MPI lockstep (against develop)` | rocm | ? | - |
| - | [#17500](https://github.com/ROCm/rocm-systems/pull/17500) `fix(rccl): Navi and Strx halo topo backlog` | bug,rocm | ? | - |
| - | [#17501](https://github.com/ROCm/rocm-systems/pull/17501) `test(rccl): cover GIN AllGather layouts and profiler phases` | rocm | ? | - |
| - | [#17502](https://github.com/ROCm/rocm-systems/pull/17502) `test(rccl): cap standard and comprehensive at 2 GPUs` | rocm | ? | - |
| - | [#17503](https://github.com/ROCm/rocm-systems/pull/17503) `test(rccl): cover Simple NET registration and fence paths` | rocm | ? | - |
| - | [#17504](https://github.com/ROCm/rocm-systems/pull/17504) `fix(rocprofiler-sdk): report real values for agent constant counters` | bug,rocm | ? | - |
| - | [#17505](https://github.com/ROCm/rocm-systems/pull/17505) `rocprofiler-sdk: Add gfx1250 OccupancyPercent, MeanOccupancyPerCU and SIMD_UTILIZATION` | rocm | ? | - |
| - | [#17506](https://github.com/ROCm/rocm-systems/issues/17506) `RDC: the EEPROM health check cannot report a corrupt EEPROM` | risk | ? | - |
| - | [#17507](https://github.com/ROCm/rocm-systems/pull/17507) `ci(rdc): list DME's new GPU_UBB_POWER metric in the mapping` | infra,rocm | ? | - |
| - | [#17508](https://github.com/ROCm/rocm-systems/pull/17508) `fix(rdc): report 1 partition for a GPU index that names a partition` | bug,rocm | ? | - |
| - | [#17509](https://github.com/ROCm/rocm-systems/pull/17509) `test(rccl-tests): multi-segment and elastic buffer layouts` | rocm | ? | - |
| - | [#17510](https://github.com/ROCm/rocm-systems/pull/17510) `(bug fix) rocDecode: Keep the frame level marking of a reference field pair in step with its fields` | bug,rocm | ? | - |
| - | [#17511](https://github.com/ROCm/rocm-systems/pull/17511) `fix(rocr): Fix scratch memory for GFX13` | bug,rocm | ? | - |
| - | [#17513](https://github.com/ROCm/rocm-systems/pull/17513) `build(rccl): list linked GPU objects for coverage export` | infra,rocm | ? | - |
| - | [#17514](https://github.com/ROCm/rocm-systems/pull/17514) `Users/mcao/attach setup` | rocm | ? | - |
| - | [#17515](https://github.com/ROCm/rocm-systems/pull/17515) `refactor(rccl): select bit-operation widths at compile time` | rocm | ? | - |
| - | [#17516](https://github.com/ROCm/rocm-systems/pull/17516) `perf(rocjitsu): hash PCI BAR windows, L2 dirty masks, and CWSR test memory` | perf,rocm | ? | - |
| - | [#17517](https://github.com/ROCm/rocm-systems/pull/17517) `fix(rccl): release the staged NET/Socket comm on connect and accept errors` | bug,infra,rocm | ? | - |
| P1 | [#17518](https://github.com/ROCm/rocm-systems/pull/17518) `feat(rccl): add the nccl.m2n vLLM weight-sync check to the madengine gate` | nvidia,rocm | develop | - |
| P1 | [#17519](https://github.com/ROCm/rocm-systems/pull/17519) `fix(rocr): report insufficient scratch with no scratch-sized packet as a queue error` | bug,rocm | develop | - |
| P0 | [#17520](https://github.com/ROCm/rocm-systems/pull/17520) `fix(rccl): terminate the symmetric fallback remainder list` | bug,rocm | develop | - |
| P1 | [#17521](https://github.com/ROCm/rocm-systems/pull/17521) `contrib/nccl_m2n: fix the DIRECT+GIN threaded deadlock and drain DIRECT put completions` | bug,risk,rocm | develop | - |
| - | [#17522](https://github.com/ROCm/rocm-systems/pull/17522) `rccl: serialize rocSHMEM GDA posts, dup cached cuMem fds, and three m2n common fixes` | rocm | ? | - |
| - | [#17523](https://github.com/ROCm/rocm-systems/pull/17523) `fix(rocjitsu): save the SDMA read pointer on MES queue removal` | bug,rocm | ? | - |
| - | [#17524](https://github.com/ROCm/rocm-systems/pull/17524) `[rocjitsu] Add a 32-thread dispatch granule for gfx1201` | perf,rocm | ? | - |
| - | [#17525](https://github.com/ROCm/rocm-systems/pull/17525) `fix(rocrtst): accept any CPU agent as the batch-discard prefetch location` | bug,rocm | ? | - |
| P0 | [#17526](https://github.com/ROCm/rocm-systems/pull/17526) `perf(rocshmem): hoist the SDMA ring pointer out of placePacket's store loops` | perf,rocm | develop | - |

### tokenspeed — Merged / closed (278 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| - | [#3328](https://github.com/lightseekorg/tokenspeed/issues/3328) `[Feature] Bound fatal rank shutdown when synchronous logging blocks` |  | ? | - |
| - | [#3363](https://github.com/lightseekorg/tokenspeed/pull/3363) `perf(rdna4): faster low-batch Qwen3.8-27B Quark MXFP4 decode` | perf,quant,rocm | ? | - |
| - | [#3441](https://github.com/lightseekorg/tokenspeed/pull/3441) `fix(engine): honor zero generation budgets` | bug | ? | - |
| - | [#3456](https://github.com/lightseekorg/tokenspeed/issues/3456) `Validate supplied checkpoint shapes and TP inventories while preserving partial disk updates` |  | ? | - |
| - | [#3505](https://github.com/lightseekorg/tokenspeed/issues/3505) `Gluon Petit serving fails with the JIT compile monitor enabled (constexpr not JSON serializable)` | rocm | ? | - |
| - | [#3578](https://github.com/lightseekorg/tokenspeed/issues/3578) `P role: a peer landing can deadlock prefill scheduling until the decode side times out` | bug,risk | ? | - |
| - | [#3580](https://github.com/lightseekorg/tokenspeed/pull/3580) `ci(amd): add a Qwen3.8-27B EAGLE-4 server smoke task on MI355` | infra,rocm | ? | - |
| - | [#3591](https://github.com/lightseekorg/tokenspeed/pull/3591) `perf(graph): reduce CUDA graph memory across DeepSeek V4.1 capture buckets` | nvidia,perf | ? | - |
| - | [#3598](https://github.com/lightseekorg/tokenspeed/issues/3598) `[Feature] Support for OpenEngine API` |  | ? | - |
| - | [#3599](https://github.com/lightseekorg/tokenspeed/pull/3599) `perf(graph): enable DeepSeek V4.1 CED prefill graph replay under attention DP` | perf | ? | - |
| - | [#3603](https://github.com/lightseekorg/tokenspeed/pull/3603) `fix(conv1d): don't key causal conv1d binaries on the state pool size` | bug | ? | - |
| P1 | [#3607](https://github.com/lightseekorg/tokenspeed/pull/3607) `perf(conv): run every draft-tree token of a request in one tree conv program` | perf | main | - |
| P1 | [#3610](https://github.com/lightseekorg/tokenspeed/pull/3610) `perf(gemm): gfx950 GEMV buckets for wide Qwen3.8 decode projections, 32-row TunableOp picks` | perf,rocm | main | - |
| - | [#3642](https://github.com/lightseekorg/tokenspeed/pull/3642) `perf(attention): keep DeepSeek V4.1 mixed-batch outputs in FP8` | perf,quant | ? | - |
| - | [#3753](https://github.com/lightseekorg/tokenspeed/pull/3753) `perf(dsa): build the KVP decode index rows in two launches` | infra,perf | ? | - |
| P1 | [#3760](https://github.com/lightseekorg/tokenspeed/pull/3760) `feat(mha): serve head dim 256 through the gfx950 Gluon extend` | rocm | main | - |
| - | [#3768](https://github.com/lightseekorg/tokenspeed/pull/3768) `docs(kernel): remove CCCL compatibility note from overview` | perf | ? | - |
| - | [#3769](https://github.com/lightseekorg/tokenspeed/pull/3769) `feat(cache): add dependency-aware GDS retention across cache tiers` | perf | ? | - |
| - | [#3776](https://github.com/lightseekorg/tokenspeed/pull/3776) `perf(moe): pass router logits to the TRT-LLM FP8 block MoE as given` | perf,quant | ? | - |
| - | [#3780](https://github.com/lightseekorg/tokenspeed/pull/3780) `feat(kda): share the retained-history count across KDA layers` |  | ? | - |
| - | [#3782](https://github.com/lightseekorg/tokenspeed/pull/3782) `perf(kda): plan CuTe prefill once per forward` | perf | ? | - |
| - | [#3790](https://github.com/lightseekorg/tokenspeed/pull/3790) `fix(runtime): clean up ranks when engine startup or launcher fails` | bug | ? | - |
| P1 | [#3795](https://github.com/lightseekorg/tokenspeed/pull/3795) `fix(state): bound source and destination page indices in prefill state kernels` | bug,perf | main | - |
| - | [#3800](https://github.com/lightseekorg/tokenspeed/pull/3800) `perf(muse-spark): the TP4 attention two-shot all-reduce runs the layer boundary in the same launch` | perf | ? | - |
| - | [#3807](https://github.com/lightseekorg/tokenspeed/pull/3807) `fix(comm): recycle Lamport packet epochs at wraparound` | bug | ? | - |
| - | [#3810](https://github.com/lightseekorg/tokenspeed/pull/3810) `feat(model-loader): add Run:ai Model Streamer support for local and object-store safetensors` |  | ? | - |
| - | [#3811](https://github.com/lightseekorg/tokenspeed/pull/3811) `fix(utils): query NVIDIA GPU memory capacity via NVML before nvidia-smi` | bug,nvidia | ? | - |
| - | [#3813](https://github.com/lightseekorg/tokenspeed/pull/3813) `fix(npu): bound the paged KV scatter launch grid` | bug | ? | - |
| - | [#3819](https://github.com/lightseekorg/tokenspeed/pull/3819) `perf(qsa): reuse PrimTS metadata and generalize fused hyperconnections` | perf | ? | - |
| - | [#3821](https://github.com/lightseekorg/tokenspeed/pull/3821) `feat(kda): index retained decode records by execution slot` |  | ? | - |
| - | [#3825](https://github.com/lightseekorg/tokenspeed/pull/3825) `fix(client): close request streams on abort` | bug | ? | - |
| - | [#3828](https://github.com/lightseekorg/tokenspeed/pull/3828) `perf(startup): reduce headless launcher overhead` | perf | ? | - |
| - | [#3831](https://github.com/lightseekorg/tokenspeed/pull/3831) `fix(tuning): stabilize FlashInfer autotune metadata against ephemeral dist-info files` | bug,nvidia,perf | ? | - |
| - | [#3832](https://github.com/lightseekorg/tokenspeed/pull/3832) `feat: support head-sharded sliding-window drafts in peer prefix reads` |  | ? | - |
| - | [#3835](https://github.com/lightseekorg/tokenspeed/pull/3835) `feat(peer): support Disk-tier peer prefix sharing for v1 TP/KVP` |  | ? | - |
| - | [#3843](https://github.com/lightseekorg/tokenspeed/pull/3843) `fix(comm): separate unicast symm_mem_reachable from multicast_reachable` | bug | ? | - |
| - | [#3844](https://github.com/lightseekorg/tokenspeed/pull/3844) `fix(l2): fence pending L2 transfer streams before MegaMoE forwards` | bug | ? | - |
| - | [#3845](https://github.com/lightseekorg/tokenspeed/pull/3845) `perf(kda): skip non-recording CTA stores and redundant 128-row L2 prefetches in CuTe verify kernels` | perf | ? | - |
| - | [#3848](https://github.com/lightseekorg/tokenspeed/pull/3848) `build: upgrade FlashInfer to 0.7.6` | infra,nvidia | ? | - |
| - | [#3850](https://github.com/lightseekorg/tokenspeed/pull/3850) `perf(qsa,gfx950): faster indexer top-k and sparse attention splits` | perf,rocm | ? | - |
| P1 | [#3851](https://github.com/lightseekorg/tokenspeed/pull/3851) `perf(gdn): chunk-form gfx950 verify, fused norm, in-scan checkpoints` | perf,rocm | main | - |
| - | [#3853](https://github.com/lightseekorg/tokenspeed/pull/3853) `test(runtime): fix metrics relay PYTHONPATH and TorchMemorySaverAdapter device arg` | bug | ? | - |
| - | [#3854](https://github.com/lightseekorg/tokenspeed/pull/3854) `fix(shared-l2): serve the owner's request loop inside one block_on` | bug | ? | - |
| - | [#3855](https://github.com/lightseekorg/tokenspeed/pull/3855) `fix(metrics): forward launcher sys.path into isolated MetricsRelay subprocess` | bug | ? | - |
| - | [#3856](https://github.com/lightseekorg/tokenspeed/pull/3856) `feat(plugins): add post-model-init startup hooks` |  | ? | - |
| - | [#3857](https://github.com/lightseekorg/tokenspeed/pull/3857) `fix(dflash2): skip pre-attn all-gather for replicated DEP draft layers` | bug | ? | - |
| - | [#3858](https://github.com/lightseekorg/tokenspeed/pull/3858) `refactor(scheduler): extract prefill scheduling policies` |  | ? | - |
| - | [#3860](https://github.com/lightseekorg/tokenspeed/pull/3860) `test(agentic): add the Kimi K3 AgentX DWDP16 + DEP16 disaggregated recipe` |  | ? | - |
| - | [#3861](https://github.com/lightseekorg/tokenspeed/pull/3861) `perf(gdn): tune CuTe WY state transfers for T8 and T16` | perf | ? | - |
| - | [#3862](https://github.com/lightseekorg/tokenspeed/pull/3862) `feat(numerics): support model-owned policies for the rl-bitwise contract` |  | ? | - |
| - | [#3864](https://github.com/lightseekorg/tokenspeed/pull/3864) `feat(peer): Decouple TP8/KVP8 peer-prefix lookup from scheduler forward execution` |  | ? | - |
| - | [#3865](https://github.com/lightseekorg/tokenspeed/pull/3865) `feat(peer): support device-only Decode prefix sharing without Host L2` |  | ? | - |
| - | [#3867](https://github.com/lightseekorg/tokenspeed/pull/3867) `feat(npu): add HBM-staged batched SDMA Host cache transfer` | perf | ? | - |
| - | [#3869](https://github.com/lightseekorg/tokenspeed/pull/3869) `perf(startup): reduce headless launcher overhead` | perf | ? | - |
| - | [#3870](https://github.com/lightseekorg/tokenspeed/pull/3870) `perf(metadata): gather decode pages by request row` | perf | ? | - |
| - | [#3872](https://github.com/lightseekorg/tokenspeed/pull/3872) `perf(attention): capture DeepSeek V4.1 prefill projections and KV writes` | perf | ? | - |
| - | [#3874](https://github.com/lightseekorg/tokenspeed/pull/3874) `fix(kernel): diagnose plugin ties during actual selection` | bug,perf | ? | - |
| - | [#3876](https://github.com/lightseekorg/tokenspeed/pull/3876) `feat(npu,dwdp): support NPU-only online weight updates and memory saver for peer weights` |  | ? | - |
| - | [#3877](https://github.com/lightseekorg/tokenspeed/pull/3877) `perf(engram): canonicalize host MXFP8 table in place to skip per-step requantization` | perf,quant | ? | - |
| - | [#3878](https://github.com/lightseekorg/tokenspeed/pull/3878) `feat(plugins): add typed extra server arguments and runtime config` |  | ? | - |
| - | [#3881](https://github.com/lightseekorg/tokenspeed/pull/3881) `fix(kernel): precompile all LLBf16SplitK M-threshold variants during warmup` | bug,perf | ? | - |
| - | [#3882](https://github.com/lightseekorg/tokenspeed/pull/3882) `test(cache): stub StagingBuffer and warmup in host executor unit tests` | perf | ? | - |
| - | [#3883](https://github.com/lightseekorg/tokenspeed/pull/3883) `perf(runtime): overlap draft graph tails by default where supported` | perf | ? | - |
| - | [#3885](https://github.com/lightseekorg/tokenspeed/pull/3885) `perf(residual): stream SM107 HC Up per K tile from two token tiles in one round` | nvidia,perf | ? | - |
| - | [#3888](https://github.com/lightseekorg/tokenspeed/pull/3888) `test(cudagraph): give the probe-arena stub view a real cache contract` | perf | ? | - |
| P0 | [#3889](https://github.com/lightseekorg/tokenspeed/pull/3889) `fix(dsa): select tied DCP merge candidates deterministically` | bug | main | - |
| - | [#3891](https://github.com/lightseekorg/tokenspeed/pull/3891) `perf(dsv41): declare layer_accesses_wait_for_load on DeepseekV41CachePool` | perf | ? | - |
| - | [#3892](https://github.com/lightseekorg/tokenspeed/pull/3892) `feat(dsv41): read Engram shards directly over NVLink within and across engines` |  | ? | - |
| - | [#3895](https://github.com/lightseekorg/tokenspeed/pull/3895) `perf(amd): fused prefill hyper-connection mix and combine-norm order` | perf,rocm | ? | - |
| - | [#3901](https://github.com/lightseekorg/tokenspeed/pull/3901) `test(execution): give the weight-update executor double target and draft models` |  | ? | - |
| - | [#3903](https://github.com/lightseekorg/tokenspeed/pull/3903) `perf(gemm,gfx950): decode GEMV tiles and a pipelined GEMM for Qwen3.8` | perf,rocm | ? | - |
| - | [#3904](https://github.com/lightseekorg/tokenspeed/pull/3904) `perf(qwen4_exp): monokernel for 8 rows and an FP8 PLE table` | perf,quant | ? | - |
| - | [#3905](https://github.com/lightseekorg/tokenspeed/pull/3905) `ci(amd-kernel): Retune Kimi K3 gfx950 benchmarks to K3.1 Pro AgentX shapes` | infra,perf,rocm | ? | - |
| - | [#3906](https://github.com/lightseekorg/tokenspeed/pull/3906) `bench(qwen38,gfx950): match the AgentX TP1 serving setup` | perf,rocm | ? | - |
| - | [#3908](https://github.com/lightseekorg/tokenspeed/pull/3908) `test(amd): trim low-value AMD kernel tests` | perf,rocm | ? | - |
| P1 | [#3910](https://github.com/lightseekorg/tokenspeed/pull/3910) `fix(memory): reclaim device memory for the KV cache at TP1` | bug,perf | main | - |
| - | [#3912](https://github.com/lightseekorg/tokenspeed/pull/3912) `feat(moe): support online EPLB for DeepSeek V4.1 and DSpark` |  | ? | - |
| P1 | [#3915](https://github.com/lightseekorg/tokenspeed/pull/3915) `perf(moe,gfx950): faster A4W4 MXFP4 decode and prefill stages` | perf,quant,rocm | main | - |
| - | [#3916](https://github.com/lightseekorg/tokenspeed/pull/3916) `fix(peer): stop new reads while frozen targets await retirement` | bug | ? | - |
| - | [#3917](https://github.com/lightseekorg/tokenspeed/pull/3917) `perf(dsv41,kernel): eliminate serving-time Triton JIT specializations and warmup gaps` | perf,rocm | ? | - |
| - | [#3918](https://github.com/lightseekorg/tokenspeed/pull/3918) `ci: use FlashInfer 0.7.6 Slurm runner images` | infra,nvidia | ? | - |
| - | [#3919](https://github.com/lightseekorg/tokenspeed/pull/3919) `feat(scheduler): optimize caching and batch remote prefill admissions` | perf | ? | - |
| - | [#3921](https://github.com/lightseekorg/tokenspeed/pull/3921) `perf(cache): vectorize Host L2 transfer translation and staging` | perf | ? | - |
| - | [#3922](https://github.com/lightseekorg/tokenspeed/pull/3922) `perf(v41,cache): eliminate layerwise L2 transfer, compressor, and MegaMHC serving JITs` | perf | ? | - |
| P1 | [#3928](https://github.com/lightseekorg/tokenspeed/pull/3928) `feat(spec): opt-in draft-only FP8 LM head and MXFP4 experts for MTP` | quant | main | - |
| - | [#3929](https://github.com/lightseekorg/tokenspeed/pull/3929) `perf(qsa): split the decode compression kernel's query and key work` | perf | ? | - |
| P1 | [#3930](https://github.com/lightseekorg/tokenspeed/pull/3930) `feat(kernel): add packed MXFP8 rows to the MLA prologue` | perf,quant | main | - |
| - | [#3931](https://github.com/lightseekorg/tokenspeed/pull/3931) `test(plugins): patch the renamed deferred plugin state` |  | ? | - |
| - | [#3932](https://github.com/lightseekorg/tokenspeed/pull/3932) `ci: skip runtime suite tasks that would run no test file` | infra | ? | - |
| - | [#3933](https://github.com/lightseekorg/tokenspeed/pull/3933) `ci(amd-kernel): Retune Muse Spark gfx950 benchmarks to AgentX shapes` | infra,perf,rocm | ? | - |
| - | [#3934](https://github.com/lightseekorg/tokenspeed/pull/3934) `perf(qsa): expand each row's selected slots in one program on large grids` | perf | ? | - |
| - | [#3935](https://github.com/lightseekorg/tokenspeed/pull/3935) `docs(recipes): Qwen3.8-Flash-Next TP1 flags per concurrency on gfx950` | rocm | ? | - |
| - | [#3936](https://github.com/lightseekorg/tokenspeed/pull/3936) `chore: add CODEOWNERS entry for tokenspeed-engine` | perf | ? | - |
| - | [#3937](https://github.com/lightseekorg/tokenspeed/pull/3937) `fix(cli): keep every value of nargs engine flags in ts serve` | bug | ? | - |
| - | [#3938](https://github.com/lightseekorg/tokenspeed/pull/3938) `docs: simplify README installation` |  | ? | - |
| - | [#3939](https://github.com/lightseekorg/tokenspeed/pull/3939) `refactor(plugins): unify registration with lazy implementation references` |  | ? | - |
| - | [#3940](https://github.com/lightseekorg/tokenspeed/pull/3940) `ci(amd): tighten the gfx950 monokernel perf gates` | infra,perf,rocm | ? | - |
| - | [#3942](https://github.com/lightseekorg/tokenspeed/pull/3942) `ci: close PRs with Chinese characters in descriptions` | infra | ? | - |
| - | [#3943](https://github.com/lightseekorg/tokenspeed/pull/3943) `docs: collapse additional README news` |  | ? | - |
| - | [#3944](https://github.com/lightseekorg/tokenspeed/pull/3944) `refactor(server-args): remove unused --load-watch-interval and --pdlb-url` |  | ? | - |
| - | [#3946](https://github.com/lightseekorg/tokenspeed/pull/3946) `refactor(loader): remove InstantTensor support` |  | ? | - |
| - | [#3947](https://github.com/lightseekorg/tokenspeed/pull/3947) `refactor(amd): drop dead gfx950 and gfx1250 kernel code` | perf,rocm | ? | - |
| - | [#3948](https://github.com/lightseekorg/tokenspeed/pull/3948) `fix(epd): recycle receive slots per item and gate the encode send ring` | bug | ? | - |
| - | [#3949](https://github.com/lightseekorg/tokenspeed/pull/3949) `test(kernel): unify duplicated torch references under numerics/torch` | perf | ? | - |
| - | [#3950](https://github.com/lightseekorg/tokenspeed/pull/3950) `fix: preserve custom dummy weight initializers` | bug | ? | - |
| - | [#3951](https://github.com/lightseekorg/tokenspeed/pull/3951) `fix(dflash): reserve RoPE headroom for decode overlap` | bug,perf | ? | - |
| - | [#3952](https://github.com/lightseekorg/tokenspeed/pull/3952) `fix(kernel): reset multi-CTA radix top-k state from the last CTA to exit` | bug,perf | ? | - |
| - | [#3954](https://github.com/lightseekorg/tokenspeed/pull/3954) `perf(gdn): L2-normalize q and k in the CuTe prefill convolution` | perf | ? | - |
| - | [#3955](https://github.com/lightseekorg/tokenspeed/pull/3955) `perf(gfx950): add Gluon GDN chunk prefill` | perf,rocm | ? | - |
| P0 | [#3956](https://github.com/lightseekorg/tokenspeed/pull/3956) `perf(gfx950): faster QSA sparse attention gathers and small-batch top-k` | perf,rocm | main | - |
| - | [#3957](https://github.com/lightseekorg/tokenspeed/pull/3957) `monokernel(qwen4_exp): FP8 KV and weights, faster QSA verify stages` | perf,quant | ? | - |
| P1 | [#3958](https://github.com/lightseekorg/tokenspeed/pull/3958) `feat(quant): serve Quark MXFP4 checkpoints with FP8 attention on gfx950` | quant,rocm | main | - |
| - | [#3960](https://github.com/lightseekorg/tokenspeed/pull/3960) `fix(dflash): validate YaRN capacity and size cache for target context` | bug,perf | ? | - |
| - | [#3961](https://github.com/lightseekorg/tokenspeed/pull/3961) `fix(epd): retire encoder writes before reusing receive slots` | bug | ? | - |
| - | [#3963](https://github.com/lightseekorg/tokenspeed/pull/3963) `feat(ts-client): expose why the client closed and which rank went quiet` |  | ? | - |
| - | [#3964](https://github.com/lightseekorg/tokenspeed/pull/3964) `fix(pd): bound ZMTP control frames and keep listeners alive across accept errors` | bug | ? | - |
| - | [#3965](https://github.com/lightseekorg/tokenspeed/pull/3965) `build(deps): bump tokenspeed-deepgemm to 2.9.4` | infra,perf | ? | - |
| - | [#3968](https://github.com/lightseekorg/tokenspeed/pull/3968) `perf(gfx950): faster A4W4 MXFP4 MoE decode and prefill stages` | perf,quant,rocm | ? | - |
| - | [#3969](https://github.com/lightseekorg/tokenspeed/pull/3969) `perf(dsv41): add opt-in BF16 head reduction for the Blackwell MQA indexer` | nvidia,perf | ? | - |
| - | [#3970](https://github.com/lightseekorg/tokenspeed/pull/3970) `perf(rocm): register pinned host buffers in parallel by default` | infra,perf,rocm | ? | - |
| - | [#3971](https://github.com/lightseekorg/tokenspeed/pull/3971) `refactor(models): merge multimodal prefill inputs in prepare_model_kwargs` |  | ? | - |
| - | [#3974](https://github.com/lightseekorg/tokenspeed/pull/3974) `fix(cli): read Inkling 2 replies with smg's inkling2 table` | bug | ? | - |
| - | [#3975](https://github.com/lightseekorg/tokenspeed/pull/3975) `test(runtime): compare cross-launch source lifetime logprobs approximately` |  | ? | - |
| P0 | [#3976](https://github.com/lightseekorg/tokenspeed/pull/3976) `perf(k3.1): merge the KVP decode top-k across ranks and speed up DCP records on gfx950` | perf,rocm | main | - |
| - | [#3977](https://github.com/lightseekorg/tokenspeed/pull/3977) `perf(k3.1): gather the KVP8 decode query and fuse the value tail on gfx950` | perf,rocm | ? | - |
| - | [#3978](https://github.com/lightseekorg/tokenspeed/pull/3978) `perf(k3.1): fuse the KDA prefill conv and speed up the retained verify on gfx950` | perf,rocm | ? | - |
| - | [#3979](https://github.com/lightseekorg/tokenspeed/pull/3979) `perf(k3.1): faster decode MoE, dense GEMMs and AttnRes collectives on gfx950` | perf,rocm | ? | - |
| - | [#3980](https://github.com/lightseekorg/tokenspeed/pull/3980) `perf(k3.1): faster DSA prefill top-k and MXFP4 MoE prefill stage 1 on gfx950` | perf,quant,rocm | ? | - |
| - | [#3982](https://github.com/lightseekorg/tokenspeed/pull/3982) `feat(dsa): support the mxfp4 indexer on NVIDIA` | nvidia,quant | ? | - |
| - | [#3983](https://github.com/lightseekorg/tokenspeed/pull/3983) `perf(amd): keep StreamFork branches on the capturing stream under HIP graph` | perf,rocm | ? | - |
| P1 | [#3986](https://github.com/lightseekorg/tokenspeed/pull/3986) `refactor(cache): use int64 token write slots across backends` | perf | main | - |
| - | [#3987](https://github.com/lightseekorg/tokenspeed/pull/3987) `feat(cli): forward --trust-remote-code to SMG` |  | ? | - |
| P1 | [#3988](https://github.com/lightseekorg/tokenspeed/pull/3988) `perf(gfx950): row-owned iris all-reduce + RMSNorm for every row count` | perf,rocm | main | - |
| - | [#3989](https://github.com/lightseekorg/tokenspeed/pull/3989) `feat: add opt-in full-vocabulary binary output` |  | ? | - |
| - | [#3990](https://github.com/lightseekorg/tokenspeed/pull/3990) `feat: add opt-in full-vocabulary binary output` |  | ? | - |
| - | [#3992](https://github.com/lightseekorg/tokenspeed/pull/3992) `perf(amd): BF16 skinny GEMM past one row tile; Muse TP4 pre-expert to 160 rows on gfx950` | perf,rocm | ? | - |
| - | [#3993](https://github.com/lightseekorg/tokenspeed/pull/3993) `fix: correct chain verification penalties, tail scoring and JIT reuse` | bug | ? | - |
| - | [#3994](https://github.com/lightseekorg/tokenspeed/pull/3994) `fix(autotune): honor the configured token ceiling` | bug,perf | ? | - |
| - | [#3995](https://github.com/lightseekorg/tokenspeed/pull/3995) `perf(kv-events): coalesce per-round ZMQ KV events` | perf | ? | - |
| - | [#3997](https://github.com/lightseekorg/tokenspeed/pull/3997) `perf(kda): drop commit planner and generation stamps, batch retraction fold` | perf | ? | - |
| - | [#3998](https://github.com/lightseekorg/tokenspeed/pull/3998) `feat(moe): add FlashInfer Cake MXFP4 SiTU backend` | nvidia,quant | ? | - |
| - | [#3999](https://github.com/lightseekorg/tokenspeed/pull/3999) `feat(engine): enforce a request's thinking_budget, also with json_schema` |  | ? | - |
| - | [#4000](https://github.com/lightseekorg/tokenspeed/pull/4000) `perf(npu): fuse frontier and block-table updates and skip empty graph updates` | perf | ? | - |
| - | [#4001](https://github.com/lightseekorg/tokenspeed/pull/4001) `fix(runtime): arm trtllm all-reduce workspaces in the same order on every rank` | bug | ? | - |
| - | [#4002](https://github.com/lightseekorg/tokenspeed/pull/4002) `perf(dsa): default FP8 sparse attention to Prims-TS` | perf,quant | ? | - |
| - | [#4003](https://github.com/lightseekorg/tokenspeed/pull/4003) `test(dsa): remove brittle candidate-lens registration assertion` |  | ? | - |
| - | [#4004](https://github.com/lightseekorg/tokenspeed/pull/4004) `feat(kimi-k3): route attention-TP slices under attention DP` |  | ? | - |
| - | [#4006](https://github.com/lightseekorg/tokenspeed/pull/4006) `perf(gdn): index prefill state and reuse inline graphs` | perf | ? | - |
| - | [#4007](https://github.com/lightseekorg/tokenspeed/pull/4007) `ci(qwen): update CI test coverage for Qwen models` | infra | ? | - |
| - | [#4008](https://github.com/lightseekorg/tokenspeed/pull/4008) `fix(runtime): disable remote code by default in ServerArgs` | bug | ? | - |
| - | [#4009](https://github.com/lightseekorg/tokenspeed/pull/4009) `perf(dsa): remove redundant indexer logits cleanup` | perf | ? | - |
| - | [#4010](https://github.com/lightseekorg/tokenspeed/pull/4010) `perf(qsa): read the FP8 cache directly for large prefill calls on SM107` | nvidia,perf,quant | ? | - |
| - | [#4011](https://github.com/lightseekorg/tokenspeed/pull/4011) `fix(scheduler): start a finished request's shared L2 writes at its finish` | bug | ? | - |
| - | [#4012](https://github.com/lightseekorg/tokenspeed/pull/4012) `fix(eagle4): accept draft_moe_quantization in the EAGLE-4 draft config` | bug,quant | ? | - |
| - | [#4013](https://github.com/lightseekorg/tokenspeed/pull/4013) `perf(dsa): fuse FP8 prefill index scoring and top-k` | perf,quant | ? | - |
| - | [#4014](https://github.com/lightseekorg/tokenspeed/pull/4014) `feat(dsa): support BF16 indexer logits` |  | ? | - |
| - | [#4016](https://github.com/lightseekorg/tokenspeed/pull/4016) `feat(cache): support configurable chunked Host L2 registration` | perf | ? | - |
| - | [#4017](https://github.com/lightseekorg/tokenspeed/pull/4017) `feat(cache): support configurable chunked Host L2 registration` | perf | ? | - |
| - | [#4019](https://github.com/lightseekorg/tokenspeed/pull/4019) `fix(test): import the attention registry in the MLA read-range test` | bug | ? | - |
| - | [#4020](https://github.com/lightseekorg/tokenspeed/pull/4020) `fix(moe): select FlashInfer Cake MXFP4 MoE on SM103 only` | bug,nvidia,quant | ? | - |
| - | [#4024](https://github.com/lightseekorg/tokenspeed/pull/4024) `fix(test): validate an attention backend registered on every platform` | bug | ? | - |
| - | [#4025](https://github.com/lightseekorg/tokenspeed/pull/4025) `test(kernel): trim redundant dispatch and override cases` | perf | ? | - |
| - | [#4027](https://github.com/lightseekorg/tokenspeed/pull/4027) `fix(test): honor fused prefill top-k device support` | bug,perf | ? | - |
| - | [#4028](https://github.com/lightseekorg/tokenspeed/pull/4028) `ci: partition long kernel unit-test jobs` | infra,perf | ? | - |
| - | [#4029](https://github.com/lightseekorg/tokenspeed/pull/4029) `ci: split NVIDIA kernel library tests into parallel parts` | infra,nvidia,perf | ? | - |
| - | [#4030](https://github.com/lightseekorg/tokenspeed/pull/4030) `refactor(drafter): prepare the greedy head's distributed argmax at startup` |  | ? | - |
| - | [#4031](https://github.com/lightseekorg/tokenspeed/pull/4031) `fix(workspace): keep zeroed kernel state mapped across a memory release` | bug,infra,perf | ? | - |
| - | [#4032](https://github.com/lightseekorg/tokenspeed/pull/4032) `feat(moe): slot-sum MoE finalize as a registry op with gfx950 Gluon` | rocm | ? | - |
| - | [#4034](https://github.com/lightseekorg/tokenspeed/pull/4034) `ci: run NVIDIA kernel library tests for matching PR titles` | infra,nvidia,perf | ? | - |
| - | [#4035](https://github.com/lightseekorg/tokenspeed/pull/4035) `perf(kernel): run Kimi K3.1's MXFP4 MoE, KDA and all-reduce fusion kernels on SM107` | nvidia,perf,quant | ? | - |
| - | [#4036](https://github.com/lightseekorg/tokenspeed/pull/4036) `feat(moe): add CuTe DSL MXFP4 prefill for Kimi K3` | quant | ? | - |
| - | [#4037](https://github.com/lightseekorg/tokenspeed/pull/4037) `refactor(moe): pass the MoE output destination and top-k slot deferral as arguments` |  | ? | - |
| - | [#4039](https://github.com/lightseekorg/tokenspeed/pull/4039) `perf(k3-decode): size the routed experts' CTA slots and grids from the SM count` | perf | ? | - |
| - | [#4040](https://github.com/lightseekorg/tokenspeed/pull/4040) `fix(kernel): avoid host synchronization in Prims DSA offsets` | bug,perf | ? | - |
| - | [#4041](https://github.com/lightseekorg/tokenspeed/pull/4041) `fix(test): pass the full-vocabulary fields in the draft overlap runner test` | bug,perf | ? | - |
| - | [#4042](https://github.com/lightseekorg/tokenspeed/pull/4042) `feat(ci): switch single-GPU unit tests to packed GB200 jobs` | infra,nvidia | ? | - |
| - | [#4043](https://github.com/lightseekorg/tokenspeed/pull/4043) `perf(kernel): tune the SM107 BT finalize of Kimi K3.1's routed all-reduce` | nvidia,perf | ? | - |
| - | [#4044](https://github.com/lightseekorg/tokenspeed/pull/4044) `fix(ci): clear ARC runner alias for Slurm tasks` | bug,infra | ? | - |
| - | [#4045](https://github.com/lightseekorg/tokenspeed/pull/4045) `fix: preserve custom dummy weight initializers` | bug | ? | - |
| - | [#4046](https://github.com/lightseekorg/tokenspeed/pull/4046) `fix(control): acknowledge metadata demotion before the next forward` | bug | ? | - |
| - | [#4047](https://github.com/lightseekorg/tokenspeed/pull/4047) `feat(dwdp): support RL online weight updates and sleep/wake on CUDA` | nvidia | ? | - |
| - | [#4048](https://github.com/lightseekorg/tokenspeed/pull/4048) `fix(runtime): avoid signal reentrancy deadlocks in headless launcher` | bug,risk | ? | - |
| - | [#4049](https://github.com/lightseekorg/tokenspeed/pull/4049) `feat(ci): independently route two-GPU unit tests to GB200` | infra,nvidia | ? | - |
| - | [#4051](https://github.com/lightseekorg/tokenspeed/pull/4051) `fix(loader): keep tagged buffers on the generic dummy path` | bug | ? | - |
| - | [#4053](https://github.com/lightseekorg/tokenspeed/pull/4053) `fix(ci): persist FlashInfer JIT cache in Slurm containers` | bug,infra,nvidia,perf | ? | - |
| - | [#4055](https://github.com/lightseekorg/tokenspeed/pull/4055) `fix(dsa): preserve Prims plans across memory release` | bug,infra | ? | - |
| - | [#4056](https://github.com/lightseekorg/tokenspeed/pull/4056) `feat(peer): Unify peer prefix sharing and fence late DMA writes after cancellation` |  | ? | - |
| - | [#4057](https://github.com/lightseekorg/tokenspeed/pull/4057) `fix(runtime): interrupt headless startup waits on shutdown` | bug | ? | - |
| P1 | [#4059](https://github.com/lightseekorg/tokenspeed/pull/4059) `fix: support packed MXFP8 DSA rows with query context parallelism` | bug,quant | main | - |
| - | [#4060](https://github.com/lightseekorg/tokenspeed/pull/4060) `feat: plan fused weight-only block FP8 projections` | perf,quant | ? | - |
| - | [#4061](https://github.com/lightseekorg/tokenspeed/pull/4061) `feat(npu): support V4.1 QCP and preserve is_dspark on Ascend` |  | ? | - |
| - | [#4062](https://github.com/lightseekorg/tokenspeed/pull/4062) `ci(k3.1): stabilize agentic perf and trim redundant coverage` | infra,perf | ? | - |
| - | [#4063](https://github.com/lightseekorg/tokenspeed/pull/4063) `perf(k3-decode): release the routed experts at the routing kernel's entry at 16 and 64 rows` | infra,perf | ? | - |
| - | [#4064](https://github.com/lightseekorg/tokenspeed/pull/4064) `docs(k3.1): keep CI details out of serving recipe` | infra | ? | - |
| - | [#4065](https://github.com/lightseekorg/tokenspeed/pull/4065) `fix(k3.1): size the KVP top-k merge without Iris off gfx950` | bug,rocm | ? | - |
| - | [#4066](https://github.com/lightseekorg/tokenspeed/pull/4066) `fix(k3): keep the prepared K3 communication state across a forward reload` | bug | ? | - |
| - | [#4067](https://github.com/lightseekorg/tokenspeed/pull/4067) `perf(gemm): run the K3 latent and shared projections on SM107's cluster split-K at decode widths` | nvidia,perf | ? | - |
| P0 | [#4069](https://github.com/lightseekorg/tokenspeed/pull/4069) `fix(amd): serve Quark MXFP4 GLM-5.3 checkpoints with block-FP8 layers` | bug,quant,rocm | main | - |
| - | [#4072](https://github.com/lightseekorg/tokenspeed/pull/4072) `fix(test): build bootstrap check args before forking` | bug,infra | ? | - |
| - | [#4073](https://github.com/lightseekorg/tokenspeed/pull/4073) `ci: remove the unused server_smoke task type` | infra | ? | - |
| - | [#4074](https://github.com/lightseekorg/tokenspeed/pull/4074) `ci: support ephemeral NPU runners` | infra | ? | - |
| - | [#4076](https://github.com/lightseekorg/tokenspeed/pull/4076) `fix(test): give the K3 tail-tier model stub the KVP and LM-head attributes` | bug | ? | - |
| - | [#4077](https://github.com/lightseekorg/tokenspeed/pull/4077) `perf(k3): skip two Multimem staging copies per K3 prefill layer` | perf | ? | - |
| P0 | [#4078](https://github.com/lightseekorg/tokenspeed/pull/4078) `fix(sampling): preserve request state across intermediate prefill chunks` | bug | main | - |
| - | [#4079](https://github.com/lightseekorg/tokenspeed/pull/4079) `feat(pd): expose remote prefill admission metadata to attention backends` |  | ? | - |
| - | [#4080](https://github.com/lightseekorg/tokenspeed/pull/4080) `feat(epd): gate decode admission on prefill embedding readiness` |  | ? | - |
| - | [#4081](https://github.com/lightseekorg/tokenspeed/pull/4081) `perf(deepseek-v41): fuse decode mHC boundaries with packed CuTe` | perf | ? | - |
| - | [#4084](https://github.com/lightseekorg/tokenspeed/pull/4084) `feat(dflash): add batch-invariant draft forward mode` |  | ? | - |
| - | [#4085](https://github.com/lightseekorg/tokenspeed/pull/4085) `fix(test): use a valid KDA prefill backend in the execution-slot rebind test` | bug | ? | - |
| P1 | [#4086](https://github.com/lightseekorg/tokenspeed/pull/4086) `perf(gfx950): A4W4 MoE schedules for wide experts and a fused shared expert` | perf,quant,rocm | main | - |
| P0 | [#4087](https://github.com/lightseekorg/tokenspeed/pull/4087) `fix(rocm): keep hipHostMalloc on hosts with NUMA balancing enabled` | bug,rocm | main | - |
| - | [#4088](https://github.com/lightseekorg/tokenspeed/pull/4088) `perf: overlap BF16 TP projection communication and GEMM` | perf | ? | - |
| - | [#4089](https://github.com/lightseekorg/tokenspeed/pull/4089) `perf(dsa): select the DSA and KPool top-k with TensorRT-LLM's GVR` | perf | ? | - |
| - | [#4090](https://github.com/lightseekorg/tokenspeed/pull/4090) `feat(metrics): add request metrics classified by media type` |  | ? | - |
| P1 | [#4094](https://github.com/lightseekorg/tokenspeed/pull/4094) `perf(gfx950): faster GLM-5.3 DSA decode attention and MLA prologue` | perf,rocm | main | - |
| - | [#4096](https://github.com/lightseekorg/tokenspeed/pull/4096) `feat(kernel): register Ascend C prepare_decode_tables in tokenspeed-kernel-npu` | perf | ? | - |
| - | [#4097](https://github.com/lightseekorg/tokenspeed/pull/4097) `perf(sampling): accelerate ascend_full score preparation via tokenspeed-kernel-npu` | perf | ? | - |
| - | [#4098](https://github.com/lightseekorg/tokenspeed/pull/4098) `ci: add Qwen3-0.6B GSM8K evaluation on NPU` | infra | ? | - |
| - | [#4099](https://github.com/lightseekorg/tokenspeed/pull/4099) `fix(test): add speculative_algorithm to load_model_config server_args stubs` | bug | ? | - |
| P0 | [#4106](https://github.com/lightseekorg/tokenspeed/pull/4106) `fix(mxfp4): exclude the fused KDA projection for tensor-name excludes` | bug,perf,quant | main | - |
| - | [#4107](https://github.com/lightseekorg/tokenspeed/pull/4107) `docs: align NPU setup with model CI` | infra | ? | - |
| - | [#4113](https://github.com/lightseekorg/tokenspeed/pull/4113) `fix(test): restore EAGLE-4 draft config test collection` | bug | ? | - |
| - | [#4114](https://github.com/lightseekorg/tokenspeed/pull/4114) `ci: persist the Triton cache in Slurm containers and cut fixed test waits` | infra,perf,rocm | ? | - |
| - | [#4116](https://github.com/lightseekorg/tokenspeed/pull/4116) `fix(pd): keep cache transfer addresses at or above 2^63` | bug,perf | ? | - |
| - | [#4117](https://github.com/lightseekorg/tokenspeed/pull/4117) `ci: remove unused Triton Ascend installer` | infra,rocm | ? | - |
| - | [#4118](https://github.com/lightseekorg/tokenspeed/pull/4118) `perf(moe): drop the cluster-persistent TRT-LLM MoE tactic filter` | perf | ? | - |
| - | [#4119](https://github.com/lightseekorg/tokenspeed/pull/4119) `test(moe): keep the MegaMoE shared-scale warmup inside its buffer` | quant | ? | - |
| - | [#4120](https://github.com/lightseekorg/tokenspeed/pull/4120) `ci(amd): change gfx950 test / bench runner labels` | bug,infra,perf,rocm | ? | - |
| - | [#4123](https://github.com/lightseekorg/tokenspeed/pull/4123) `ci(amd-kernel): add GLM-5.3 gfx950 benchmarks` | infra,perf,rocm | ? | - |
| - | [#4125](https://github.com/lightseekorg/tokenspeed/pull/4125) `ci: borrow spare GB300 nodes for packed unit tests` | infra,nvidia | ? | - |
| - | [#4126](https://github.com/lightseekorg/tokenspeed/pull/4126) `feat(moe): opt-in mixed MoE TP x EP without all-to-all` |  | ? | - |
| - | [#4127](https://github.com/lightseekorg/tokenspeed/pull/4127) `revert: keep the shared Triton cache for AMD unit tests` | perf,rocm | ? | - |
| P1 | [#4128](https://github.com/lightseekorg/tokenspeed/pull/4128) `perf(gfx950): fused router GEMM and sigmoid-bias top-k for the A4W4 MoE` | perf,quant,rocm | main | - |
| - | [#4130](https://github.com/lightseekorg/tokenspeed/pull/4130) `perf(npu): adapt prefill metadata and KV cache Triton kernels to Ascend NPU` | perf,rocm | ? | - |
| - | [#4131](https://github.com/lightseekorg/tokenspeed/pull/4131) `fix(npu): enable expandable prefill allocations and handle pinned-memory exhaustion during suspend` | bug,infra | ? | - |
| - | [#4133](https://github.com/lightseekorg/tokenspeed/pull/4133) `perf(communication): enable PDL for TP projections and collectives` | perf | ? | - |
| - | [#4134](https://github.com/lightseekorg/tokenspeed/pull/4134) `build(rocm): install tokenspeed-mooncake from the ROCm nightly index` | infra,perf,rocm | ? | - |
| - | [#4135](https://github.com/lightseekorg/tokenspeed/pull/4135) `perf(moe): plan MXFP8 quantize and TRT-LLM routing in one launch for precomputed routes` | perf,quant | ? | - |
| - | [#4136](https://github.com/lightseekorg/tokenspeed/pull/4136) `ci: reuse B200 runners for packed UT overflow` | infra,nvidia,risk | ? | - |
| - | [#4137](https://github.com/lightseekorg/tokenspeed/pull/4137) `fix(ci): expose individual packed task failures` | bug,infra | ? | - |
| - | [#4138](https://github.com/lightseekorg/tokenspeed/pull/4138) `fix(benchmark): build the DSA decode top-k plan in prepare` | bug,infra,perf | ? | - |
| - | [#4139](https://github.com/lightseekorg/tokenspeed/pull/4139) `perf(npu/dsa): optimize Ascend QCP prefill metadata, history gather, and index scatter` | perf | ? | - |
| - | [#4140](https://github.com/lightseekorg/tokenspeed/pull/4140) `test(k3-decode): collect garbage before capturing the projection graphs` | risk | ? | - |
| - | [#4142](https://github.com/lightseekorg/tokenspeed/pull/4142) `fix(ci): use real admission for idle unit-test packs` | bug,infra | ? | - |
| - | [#4143](https://github.com/lightseekorg/tokenspeed/pull/4143) `fix(npu): bypass Triton block-table row expansion on Ascend NPU` | bug,rocm | ? | - |
| - | [#4144](https://github.com/lightseekorg/tokenspeed/pull/4144) `fix(ci): let runner pools schedule B200 overflow` | bug,infra,nvidia,risk | ? | - |
| - | [#4145](https://github.com/lightseekorg/tokenspeed/pull/4145) `fix(kv-cache): allocate CUDA cache arenas in non-expandable segments` | bug,nvidia,perf | ? | - |
| - | [#4146](https://github.com/lightseekorg/tokenspeed/pull/4146) `fix(kv-cache): allocate CUDA cache arenas in non-expandable segments` | bug,nvidia,perf | ? | - |
| - | [#4147](https://github.com/lightseekorg/tokenspeed/pull/4147) `feat(qwen4): support NVFP4 QSA KV cache and MoE checkpoints` | perf,quant | ? | - |
| - | [#4148](https://github.com/lightseekorg/tokenspeed/pull/4148) `docs: add Qwen4-35B-A3B serving recipe` |  | ? | - |
| - | [#4151](https://github.com/lightseekorg/tokenspeed/pull/4151) `perf(kernel): accelerate fused MLA value projection` | perf | ? | - |
| - | [#4152](https://github.com/lightseekorg/tokenspeed/pull/4152) `perf(moe): keep tile 16 for Kimi-K3 TP8 decode MoE at 65-256 rows on SM107` | nvidia,perf | ? | - |
| - | [#4153](https://github.com/lightseekorg/tokenspeed/pull/4153) `test(runtime): drop the refused exception before destroying the Gloo group` | perf | ? | - |
| - | [#4154](https://github.com/lightseekorg/tokenspeed/pull/4154) `ci: gate the AMD Quark GLM-5.3 checkpoints on gfx950` | infra,rocm | ? | - |
| - | [#4157](https://github.com/lightseekorg/tokenspeed/pull/4157) `fix(pd): add opt-in timeout to force-retire stalled uncertain writes` | bug | ? | - |
| - | [#4158](https://github.com/lightseekorg/tokenspeed/pull/4158) `feat(moe): fuse the router and the shared expert into MoEBlock` | perf | ? | - |
| - | [#4159](https://github.com/lightseekorg/tokenspeed/pull/4159) `test(kernel): reset the selection policy in fresh_registry` | perf | ? | - |
| - | [#4160](https://github.com/lightseekorg/tokenspeed/pull/4160) `perf(kda): use 32-row value tiles for the SM107 verify window up to two CTAs per SM` | nvidia,perf | ? | - |
| - | [#4161](https://github.com/lightseekorg/tokenspeed/pull/4161) `perf(gemm): derive the K3 decode in-proj cluster split-K tactic from the shape and SM count` | perf | ? | - |
| P0 | [#4162](https://github.com/lightseekorg/tokenspeed/pull/4162) `fix(comm): fuse the layer-boundary all-reduce by the producer's layout` | bug,perf | main | - |
| - | [#4163](https://github.com/lightseekorg/tokenspeed/pull/4163) `perf(cache): bind the Host L2 and snapshot pools to the GPU's NUMA node` | perf | ? | - |
| - | [#4165](https://github.com/lightseekorg/tokenspeed/pull/4165) `perf(kernel): token-parallel AttnRes for decode rows, bit-identical to online v2` | perf | ? | - |
| - | [#4168](https://github.com/lightseekorg/tokenspeed/pull/4168) `fix(moe): plan MXFP8 routing for experts that take several routes in a row` | bug,quant | ? | - |
| - | [#4170](https://github.com/lightseekorg/tokenspeed/pull/4170) `feat(peer): coordinate KV remap across online weight updates` |  | ? | - |
| - | [#4171](https://github.com/lightseekorg/tokenspeed/pull/4171) `doc(qwen4): remove unnecessary content from the document.` |  | ? | - |
| - | [#4174](https://github.com/lightseekorg/tokenspeed/pull/4174) `docs: use Qwen model identifiers in serving examples` |  | ? | - |
| - | [#4175](https://github.com/lightseekorg/tokenspeed/pull/4175) `perf(drafter): share target LM-head shards across attention DP` | perf | ? | - |
| - | [#4176](https://github.com/lightseekorg/tokenspeed/pull/4176) `fix(npu): apply packed xgrammar masks on vector cores` | bug | ? | - |
| P1 | [#4177](https://github.com/lightseekorg/tokenspeed/pull/4177) `perf(gfx950): 128-key-tile sparse MLA decode core for MTP verify batches` | perf,rocm | main | - |
| - | [#4179](https://github.com/lightseekorg/tokenspeed/pull/4179) `fix(scheduler): skip covered shared L2 prefix pages on finish` | bug | ? | - |
| - | [#4182](https://github.com/lightseekorg/tokenspeed/pull/4182) `fix(ci/npu): launch the scatter operator test with the persistent kernel's arguments` | bug,infra,perf | ? | - |
| - | [#4184](https://github.com/lightseekorg/tokenspeed/pull/4184) `fix(amd): select tuned GEMM files by gfx architecture only` | bug,perf,rocm | ? | - |
| - | [#4186](https://github.com/lightseekorg/tokenspeed/pull/4186) `test(runtime): isolate the host registration lock directory` |  | ? | - |
| - | [#4188](https://github.com/lightseekorg/tokenspeed/pull/4188) `build(deps): update tokenspeed-smg and gRPC dependency pins` | infra,perf | ? | - |
| - | [#4190](https://github.com/lightseekorg/tokenspeed/pull/4190) `fix(ci): run NPU checks for upstream fork pull requests` | bug,infra | ? | - |
| - | [#4198](https://github.com/lightseekorg/tokenspeed/pull/4198) `fix(kernel): defer loading NVIDIA MXFP8 routing until selection` | bug,nvidia,perf,quant | ? | - |
| - | [#4199](https://github.com/lightseekorg/tokenspeed/pull/4199) `perf(kda): increase retained-prepare head parallelism on NVIDIA` | nvidia,perf | ? | - |
| - | [#4200](https://github.com/lightseekorg/tokenspeed/pull/4200) `fix(ci): surface pipeline errors in Slurm reports` | bug,infra | ? | - |

### tokenspeed — Open / submitted (74 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| P1 | [#3842](https://github.com/lightseekorg/tokenspeed/pull/3842) `fix(dflash2): enable MLA block prefill graphs and chunked fused KV write` | bug,perf | main | - |
| P0 | [#3846](https://github.com/lightseekorg/tokenspeed/pull/3846) `fix(sampling): sample top-p-only rows from their exact nucleus on triton` | bug,rocm | main | - |
| - | [#3847](https://github.com/lightseekorg/tokenspeed/pull/3847) `fix(warmup): warm short MLA prologue extend and prefill-only block draft` | bug | ? | - |
| P1 | [#3863](https://github.com/lightseekorg/tokenspeed/pull/3863) `perf(dsv41): vectorize prefill metadata/workspace dispatch and warm MXFP8 buckets` | perf,quant | main | - |
| - | [#3868](https://github.com/lightseekorg/tokenspeed/pull/3868) `feat: enable narrowing prefill CUDA graphs under attention DP` | nvidia | ? | - |
| - | [#3873](https://github.com/lightseekorg/tokenspeed/pull/3873) `perf(prefill): fuse DFlash2 MLA context KV, skip mid-chunk drafts, pack DCP indexer gather` | perf | ? | - |
| P1 | [#3879](https://github.com/lightseekorg/tokenspeed/pull/3879) `perf(dcp): size KVP decode float exchange dynamically up to 16 MiB` | bug,perf | main | - |
| P0 | [#3886](https://github.com/lightseekorg/tokenspeed/pull/3886) `feat(kv-cache): MXFP4 MLA latent KV cache for Kimi-K3.1 DSA sparse MLA on gfx950` | perf,quant,rocm | main | - |
| - | [#3890](https://github.com/lightseekorg/tokenspeed/pull/3890) `feat(dsv41): GPU-HBM peer-sharded Engram, packed scale gather, and async prefetch` | quant | ? | - |
| - | [#3894](https://github.com/lightseekorg/tokenspeed/pull/3894) `feat(deepseek): add BF16 MegaGate routing and direct MegaMHC staging` |  | ? | - |
| - | [#3897](https://github.com/lightseekorg/tokenspeed/pull/3897) `fix(shared_l2): enable zmq.IPV6 on OwnerConnection REQ sockets` | bug | ? | - |
| - | [#3898](https://github.com/lightseekorg/tokenspeed/pull/3898) `perf(dspark): fuse sampled DSpark Markov softmax, renorm, scatter, and sampling` | perf | ? | - |
| - | [#3900](https://github.com/lightseekorg/tokenspeed/pull/3900) `feat: support Sonic DP-local graphs and device adaptive budget selection` |  | ? | - |
| - | [#3902](https://github.com/lightseekorg/tokenspeed/pull/3902) `perf(v41,kernel): capture attention projections across prefill break, cut dispatch overhead, and expand warmup` | perf | ? | - |
| - | [#3907](https://github.com/lightseekorg/tokenspeed/pull/3907) `perf(kda): read convolution history from a per-slot pre-convolution ring` | perf | ? | - |
| - | [#3909](https://github.com/lightseekorg/tokenspeed/pull/3909) `feat(scheduler): add wait-round aging for short-prefill-first` |  | ? | - |
| P1 | [#3913](https://github.com/lightseekorg/tokenspeed/pull/3913) `perf(dsv41): skip unused normalized Q store, fuse ratio-1 WKV/weights, and gather prefixes directly` | perf | perf/dsv41-prefill-breakpoint-and-warmup | - |
| P1 | [#3914](https://github.com/lightseekorg/tokenspeed/pull/3914) `perf(dsv41): enable PD layerwise KV streaming and cap indexer query chunks at 8192` | perf | perf/dsv41-prefill-hotpath-fusion | - |
| - | [#3920](https://github.com/lightseekorg/tokenspeed/pull/3920) `feat: offload remote_prefill landing fence wait off ts-forward` |  | ? | - |
| P1 | [#3923](https://github.com/lightseekorg/tokenspeed/pull/3923) `perf(dsv41): enable decode PDL, fuse final mHC norm, and scatter blacklist` | perf | main | - |
| - | [#3924](https://github.com/lightseekorg/tokenspeed/pull/3924) `perf(v41,dspark): enable fixed-width sampled Markov drafting on Sonic backend` | perf | ? | - |
| - | [#3926](https://github.com/lightseekorg/tokenspeed/pull/3926) `perf(moe): run unpadded BF16 MegaGate with fused EPLB dispatch and Triton load recording` | perf,rocm | ? | - |
| - | [#3959](https://github.com/lightseekorg/tokenspeed/pull/3959) `fix(pd): detect and report stalled KV writes and unreclaimable decode pages` | bug | ? | - |
| - | [#3962](https://github.com/lightseekorg/tokenspeed/pull/3962) `fix(runtime): wait for headless ranks to exit before restart` | bug | ? | - |
| - | [#3966](https://github.com/lightseekorg/tokenspeed/pull/3966) `fix(sampling): separate top-p retry random streams` | bug | ? | - |
| - | [#3967](https://github.com/lightseekorg/tokenspeed/pull/3967) `feat(scheduler): publish periodic chunk-end State checkpoints` |  | ? | - |
| P0 | [#3985](https://github.com/lightseekorg/tokenspeed/pull/3985) `perf(eagle4): select the gfx950 candidate shard top-k in two launches` | perf,rocm | main | - |
| - | [#3991](https://github.com/lightseekorg/tokenspeed/pull/3991) `fix: publish L3 validation receipts atomically` | bug | ? | - |
| - | [#4015](https://github.com/lightseekorg/tokenspeed/pull/4015) `fix(ts-client): check for a close under the control-waiter lock` | bug,rocm | ? | - |
| - | [#4018](https://github.com/lightseekorg/tokenspeed/pull/4018) `fix(distributed): arm trtllm AR workspaces in a rank-invariant group order` | bug | ? | - |
| - | [#4023](https://github.com/lightseekorg/tokenspeed/pull/4023) `perf(gdn): keep 64-size WY value & key tiles for FP32 recurrent state on Blackwell` | nvidia,perf | ? | - |
| - | [#4038](https://github.com/lightseekorg/tokenspeed/pull/4038) `feat(dflash): add --enable-draft-forward-batch-invariant for a batch-invariant draft` |  | ? | - |
| - | [#4050](https://github.com/lightseekorg/tokenspeed/pull/4050) `feat: decouple KV landing from decode execution with Ready pooling` |  | ? | - |
| P1 | [#4052](https://github.com/lightseekorg/tokenspeed/issues/4052) `[Bug] KV cache budget is sized from free memory at startup instead of total GPU memory` | perf | ? | - |
| P0 | [#4054](https://github.com/lightseekorg/tokenspeed/pull/4054) `perf(gdn): spread the gfx950 verify's T x T algebra over the lanes` | perf,rocm | main | - |
| - | [#4058](https://github.com/lightseekorg/tokenspeed/pull/4058) `perf(comm): reduce payloads past the trtllm workspace with multicast RS/AG` | perf | ? | - |
| P1 | [#4071](https://github.com/lightseekorg/tokenspeed/pull/4071) `perf(amd): size Gluon Petit's per-rank token capacity from the server` | perf,rocm | main | - |
| - | [#4083](https://github.com/lightseekorg/tokenspeed/pull/4083) `refactor(qcp): separate query shard layout from staged forward inputs` |  | ? | - |
| P0 | [#4091](https://github.com/lightseekorg/tokenspeed/pull/4091) `fix(logits): fix token ordering with added tokens and cross-rank gating in vocab-parallel heads` | bug | main | - |
| P1 | [#4092](https://github.com/lightseekorg/tokenspeed/pull/4092) `perf(hopper): reduce small-batch decode overhead in FP8/BF16 GEMMs and DSA attention` | nvidia,perf,quant | main | - |
| - | [#4093](https://github.com/lightseekorg/tokenspeed/pull/4093) `feat(model): add Hy4-flash support with embedded DFly2 speculative decoding` |  | ? | - |
| - | [#4095](https://github.com/lightseekorg/tokenspeed/pull/4095) `feat(cli,grammar): enable default reasoning, tool-call, and JSON-schema support for HY4` |  | ? | - |
| P0 | [#4102](https://github.com/lightseekorg/tokenspeed/pull/4102) `fix(cache): preserve KV write-slot strides and 64-bit offsets` | bug,perf | main | - |
| - | [#4103](https://github.com/lightseekorg/tokenspeed/pull/4103) `perf(npu): enable existing decode metadata paths on Ascend` | perf | ? | - |
| - | [#4105](https://github.com/lightseekorg/tokenspeed/pull/4105) `fix(kernel): wait for the O TMA store before the rmha bias decode CTA exits` | bug,perf | ? | - |
| - | [#4109](https://github.com/lightseekorg/tokenspeed/pull/4109) `perf(peer-disk): coalesce RDMA writes and batch disk reads` | perf | ? | - |
| - | [#4110](https://github.com/lightseekorg/tokenspeed/pull/4110) `perf(disk): route io_uring buffers per piece` | perf | ? | - |
| - | [#4111](https://github.com/lightseekorg/tokenspeed/pull/4111) `fix(disk): isolate row faults and fence storage retirement` | bug | ? | - |
| - | [#4115](https://github.com/lightseekorg/tokenspeed/pull/4115) `feat: support NPU plugins and reduce V4.1 QCP workspace reservation` |  | ? | - |
| P1 | [#4121](https://github.com/lightseekorg/tokenspeed/pull/4121) `feat(muse-spark): FP8 dense prefill projections on gfx950 (--dense-fp8-prefill)` | quant,rocm | main | - |
| P1 | [#4122](https://github.com/lightseekorg/tokenspeed/pull/4122) `perf(muse-spark): owners keep the attention output gate in the QKVG all-to-all` | perf | main | - |
| - | [#4124](https://github.com/lightseekorg/tokenspeed/pull/4124) `perf(dcp): merge KVP decode partials in the value tail's one launch, on SM107 too` | nvidia,perf | ? | - |
| - | [#4129](https://github.com/lightseekorg/tokenspeed/pull/4129) `feat(qsa): support FP8 queries with PrimTS` | quant | ? | - |
| - | [#4141](https://github.com/lightseekorg/tokenspeed/pull/4141) `feat(ascend): partition worker CPUs before native runtime startup` |  | ? | - |
| - | [#4150](https://github.com/lightseekorg/tokenspeed/pull/4150) `fix(pd): count decode extra slots in the window reported to SMG` | bug | ? | - |
| P0 | [#4164](https://github.com/lightseekorg/tokenspeed/pull/4164) `feat(dsv41): gfx950 decode monokernel for DeepSeek V4.1's FFN half` | rocm | main | - |
| P1 | [#4166](https://github.com/lightseekorg/tokenspeed/pull/4166) `fix(models): gather a tied LM head's vocabulary under attention DP` | bug | main | - |
| - | [#4167](https://github.com/lightseekorg/tokenspeed/pull/4167) `perf(qsa): reuse FP8 KV tiles across six prefill queries on SM107` | nvidia,perf,quant | ? | - |
| - | [#4169](https://github.com/lightseekorg/tokenspeed/pull/4169) `feat(scheduler): optionally evict Host tail checkpoints first` |  | ? | - |
| - | [#4172](https://github.com/lightseekorg/tokenspeed/pull/4172) `feat(disk): clean-reserve watermark and LRU eviction-order residency cleaning` |  | ? | - |
| P1 | [#4173](https://github.com/lightseekorg/tokenspeed/pull/4173) `perf(qwen4): serve Qwen4-35B-A3B MXFP4 on gfx950` | perf,quant,rocm | main | - |
| - | [#4178](https://github.com/lightseekorg/tokenspeed/pull/4178) `perf(kimi-k3): run the decode o-projection producer on tcgen05 up to 8 rows` | perf | ? | - |
| P1 | [#4180](https://github.com/lightseekorg/tokenspeed/pull/4180) `feat(moe): fold the MoE combine into the fused all-reduce + RMSNorm` | perf | main | - |
| - | [#4181](https://github.com/lightseekorg/tokenspeed/pull/4181) `perf(scheduler): allocate one live State slot per request in steady state` | perf | ? | - |
| P1 | [#4183](https://github.com/lightseekorg/tokenspeed/pull/4183) `perf(gfx950): pipelined split-K hyper-connection mix-down for decode row counts` | perf,rocm | main | - |
| P1 | [#4187](https://github.com/lightseekorg/tokenspeed/pull/4187) `perf(dsa): improve DeepGEMM prefill tiling and decode KV reuse` | perf | main | - |
| P0 | [#4189](https://github.com/lightseekorg/tokenspeed/pull/4189) `fix(gfx950): keep unselected KV rows out of the 128-key decode core` | bug,rocm | main | - |
| - | [#4191](https://github.com/lightseekorg/tokenspeed/pull/4191) `perf(sampling): reuse Ascend input logits for output logprobs` | perf | ? | - |
| P1 | [#4192](https://github.com/lightseekorg/tokenspeed/pull/4192) `perf(gemm): one packed K3 MLA QKV-a/gate GEMM through the decode-verify rows on every GPU` | perf | main | - |
| - | [#4193](https://github.com/lightseekorg/tokenspeed/pull/4193) `perf(qwen4): serve Qwen4-35B-A3B on gfx950 with existing kernels` | perf,rocm | ? | - |
| - | [#4194](https://github.com/lightseekorg/tokenspeed/pull/4194) `feat(dwdp): add dense-weight sharing and ordered prefetch` |  | ? | - |
| - | [#4195](https://github.com/lightseekorg/tokenspeed/pull/4195) `feat(scheduler): allow short-prefill-first without aging` |  | ? | - |
| - | [#4197](https://github.com/lightseekorg/tokenspeed/pull/4197) `fix(runtime): align idle inference context and reduce memory pressure` | bug | ? | - |
| - | [#4201](https://github.com/lightseekorg/tokenspeed/pull/4201) `perf(qwen4): serve Qwen4-35B-A3B MXFP4 on gfx950 (CI run for #4173)` | infra,perf,quant,rocm | ? | - |
