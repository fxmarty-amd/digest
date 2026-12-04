# Complete index — 2026-11-20 → 2026-11-27

Every cached item, unfiltered and unranked, for completeness. The curated digest is the separate file.

### aiter — Merged / closed (334 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| - | [#454](https://github.com/ROCm/aiter/issues/454) `[Issue]: MoE UT fail to compile: op_tests/test_moe_2stage.py` |  | ? | - |
| - | [#583](https://github.com/ROCm/aiter/issues/583) `[Feature]: Do we support per-tensor GEMM W8A8?` | quant | ? | - |
| - | [#663](https://github.com/ROCm/aiter/issues/663) `[Issue]: The skinny gemm in the tuned_gemm does not adhere to the specified output dtype `otype`.` | perf | ? | - |
| - | [#862](https://github.com/ROCm/aiter/issues/862) `[feat]: fix splitK ASM kernel wrong output when splitK=0` | bug,perf,risk | ? | - |
| - | [#900](https://github.com/ROCm/aiter/issues/900) `[Question] Is GFX1201 support planned?` | rocm | ? | - |
| - | [#922](https://github.com/ROCm/aiter/issues/922) `[Issue]: build: MAX_JOBS not respected` | infra | ? | - |
| - | [#1162](https://github.com/ROCm/aiter/issues/1162) `[Issue]: AITER asm attention kernel JIT compile take very long time for multinode training` | perf,rocm | ? | - |
| - | [#1354](https://github.com/ROCm/aiter/issues/1354) `[Feature]: Need a Gather-GEMM kernel before MHA for DeepSeeek model` | perf | ? | - |
| - | [#1385](https://github.com/ROCm/aiter/issues/1385) `-mllvm -amdgpu-coerce-illegal-types=1 is not supported by hipcc` |  | ? | - |
| - | [#1391](https://github.com/ROCm/aiter/issues/1391) `[Issue]: Dead code in FmoeTuner.get_1stage_fmoe_func: unreachable `elif` branch and incorrect logical operator` | bug,perf | ? | - |
| - | [#1542](https://github.com/ROCm/aiter/issues/1542) `[Issue]: AITER all reduce kernel segmentation fault in MI300x` | perf,rocm | ? | - |
| - | [#1689](https://github.com/ROCm/aiter/issues/1689) `fp4 gemm aiter.gemm_a4w4 API to handle missing heuristics` | quant,rocm | ? | - |
| - | [#1886](https://github.com/ROCm/aiter/issues/1886) `[Issue]: Not support conv3d triton kernel. the APP ComfyUI will call them.` | perf,rocm | ? | - |
| - | [#1901](https://github.com/ROCm/aiter/issues/1901) `[Issue]: ck_tile::type_convert<float> not working for half to float` |  | ? | - |
| - | [#1946](https://github.com/ROCm/aiter/issues/1946) `[Feature]: Add `record_param_comms` instrumentation to communication kernels for profiler metadata` | perf | ? | - |
| - | [#1956](https://github.com/ROCm/aiter/issues/1956) `[Issue]: Build of aiter asm kernels in op_tests/cpp/mha take too much time` | infra,perf,rocm | ? | - |
| - | [#1972](https://github.com/ROCm/aiter/issues/1972) `[Issue]: rmsnorm kernel issue in SGLang with aiter v0.1.10.post1` | perf,rocm | ? | - |
| - | [#2046](https://github.com/ROCm/aiter/issues/2046) `Questions about topk_per_row_kernel in topk_plain_kernels.cu` |  | ? | - |
| - | [#2061](https://github.com/ROCm/aiter/issues/2061) `[Bug] Custom all-reduce IPC buffers use fixed VA, conflict with torch_memory_saver pause/resume → zombie proce` | rocm | ? | - |
| - | [#2072](https://github.com/ROCm/aiter/issues/2072) `[Feature]: Windows support` |  | ? | - |
| - | [#2157](https://github.com/ROCm/aiter/issues/2157) `Support TheRock ROCm “Python-managed” install paths (non-/opt/rocm)` | rocm | ? | - |
| - | [#2236](https://github.com/ROCm/aiter/issues/2236) `[Issue]: add_rmsnorm_quant_kernel precision` | quant | ? | - |
| - | [#2391](https://github.com/ROCm/aiter/issues/2391) `[Issue]: fail to run attenation 2` |  | ? | - |
| - | [#2524](https://github.com/ROCm/aiter/issues/2524) `[Issue]: AITER logs clang error for unsupported `-amdgpu-coerce-illegal-types=1` flag during kernel compilatio` | perf,rocm | ? | - |
| P0 | [#2656](https://github.com/ROCm/aiter/issues/2656) `Accuracy regression in DeepSeek-R1-MXFP4 (KV FP8) on MI35x after commit a56b520 in SGLang` | bug,quant,risk | ? | - |
| - | [#2751](https://github.com/ROCm/aiter/issues/2751) `Increase SGLang downstream test coverage in Aiter CI and make Aiter upgrades smoother in the SGLang repo.` | infra,rocm | ? | - |
| - | [#2768](https://github.com/ROCm/aiter/issues/2768) `[Bug] uint32 offset overflow in MLA decode ASM kernel for seqlen > 8M` | perf,risk | ? | - |
| - | [#2788](https://github.com/ROCm/aiter/issues/2788) `AITER_USE_OPUS_MOE_SORTING=0 fails to build: 'moe_sorting_api.hpp' file not found` | infra,rocm | ? | - |
| - | [#2826](https://github.com/ROCm/aiter/issues/2826) `Increase vLLM downstream test coverage` | infra | ? | - |
| - | [#2837](https://github.com/ROCm/aiter/issues/2837) `Building 0.1.12.post1 with PREBUILD_KERNELS fails` |  | ? | - |
| - | [#2843](https://github.com/ROCm/aiter/issues/2843) `Trial wheel: v0.1.12.post2 candidate (ROCm 7.2.2 + py3.12) available for smoke test` | rocm | ? | - |
| - | [#2857](https://github.com/ROCm/aiter/issues/2857) `mi35x-qwen3-235b-mxfp4 failed since v0.1.12.post1` | quant | ? | - |
| - | [#2864](https://github.com/ROCm/aiter/issues/2864) `0.1.12 fails on DeepSeek R1 on MI300` | rocm | ? | - |
| - | [#3362](https://github.com/ROCm/aiter/issues/3362) `[Issue]: FlyDSL fails when GPU available when prebuilding kernels for arch=gfx950` | perf,rocm | ? | - |
| - | [#3846](https://github.com/ROCm/aiter/issues/3846) `[gfx1201/RDNA4] reshape_and_cache SIGSEGVs: JIT loader imports wrong-arch prebuilt module_cache.so instead of ` | rocm | ? | - |
| - | [#4055](https://github.com/ROCm/aiter/issues/4055) `[Issue]: module_rmsnorm cold JIT compile is extremely slow (~225s) on gfx950 / ROCm 7.2.2` | rocm | ? | - |
| - | [#4077](https://github.com/ROCm/aiter/issues/4077) `[Build] aiter fails to compile on ROCm 7.0/7.1 — opus `__builtin_amdgcn_tensor_load_to_lds` needs ROCm 7.2 cla` | infra,rocm | ? | - |
| - | [#4323](https://github.com/ROCm/aiter/issues/4323) `[gfx950][A8W8 B-preshuffle GEMM] Triton routes introduced by #4202 cause GPU memory faults in SGLang on DeepSe` | quant,risk,rocm | ? | - |
| - | [#4325](https://github.com/ROCm/aiter/issues/4325) `[Issue]: [FlyDSL][MoE][VLLM] moe_gemm_2stage: `fx.ptrtoint` on `!fly.memref` fails to build on gfx9500(MI355)` | infra,rocm | ? | - |
| - | [#4356](https://github.com/ROCm/aiter/issues/4356) `[Feature]:  Make fused_qk_norm_rope_cache_pts_quant_shuffle stride-aware for packed KV cache` | infra,perf,quant | ? | - |
| - | [#4423](https://github.com/ROCm/aiter/issues/4423) `[Documentation]: CONTRIBUTE.md specifies `ruff==0.15.7` but CI uses a newer version that enforces additional r` | infra | ? | - |
| - | [#4437](https://github.com/ROCm/aiter/issues/4437) `[Issue]: no attribute 'MlaVersion'` |  | ? | - |
| P1 | [#4528](https://github.com/ROCm/aiter/issues/4528) `[Issue]: [gfx950][fused MoE] Kimi-K3 A8W4 SiTUv2 token=8192 intermittently returns NaN` | bug,perf,risk,rocm | ? | - |
| - | [#4658](https://github.com/ROCm/aiter/issues/4658) `[Issue]: IPCBufferPool rejects every non-TCP store, so custom all-reduce cannot run under a FileStore rendezvo` |  | ? | - |
| - | [#4665](https://github.com/ROCm/aiter/issues/4665) `[Perf][gfx950] Validate SGLang Kimi-K3 TP8 BF16 GEMM coverage on MI350X; conditionally tune one FlyDSL row` | perf,rocm | ? | - |
| P1 | [#4743](https://github.com/ROCm/aiter/issues/4743) `gemm_a16w16_asm silently returns wrong results past 2**31 elements (32-bit buffer addressing)` | risk | ? | - |
| - | [#4819](https://github.com/ROCm/aiter/issues/4819) `sampling.cuh may be missing hipcub includes — the ROCm 10 gate from #4754 may be unnecessary` | rocm | ? | - |
| - | [#4888](https://github.com/ROCm/aiter/issues/4888) `[Bug][gfx942] 1-stage fused all-reduce + RMSNorm (custom_fused_ar_rms, use_1stage=True) is silently wrong on t` | perf,risk,rocm | ? | - |
| - | [#5044](https://github.com/ROCm/aiter/issues/5044) `[Bug] HIP RMSNorm corrupts row-boundary elements for odd hidden sizes` | risk,rocm | ? | - |
| - | [#5192](https://github.com/ROCm/aiter/issues/5192) `[Bug]: Memory access fault due to top_k_renorm_probs` |  | ? | - |
| - | [#5223](https://github.com/ROCm/aiter/pull/5223) `[HIP] [FlyDSL] [Feature] OPUS bf16 flash-attn: head dim 64 and attention sinks (gfx950)` | nvidia,rocm | main | - |
| P0 | [#5233](https://github.com/ROCm/aiter/issues/5233) `MXFP4 MoE: CK-Tile stage-2 mis-indexes E8M0 scales when inter_dim % 256 != 0, returning silently wrong results` | quant,risk | ? | - |
| - | [#5263](https://github.com/ROCm/aiter/issues/5263) `GEMM tuners: an interrupted run loses everything (results are only written at the end)` | perf | ? | - |
| P1 | [#5409](https://github.com/ROCm/aiter/pull/5409) `[Triton/Gluon] Unified attention: opt-in prefill configs for head sizes 129+` | rocm | main | - |
| P0 | [#5502](https://github.com/ROCm/aiter/issues/5502) `[Bug] gfx942 CK SiLU MoE drops positive swiglu_limit in BF16/block-FP8 paths` | quant,rocm | ? | - |
| - | [#5646](https://github.com/ROCm/aiter/issues/5646) `dsv4_bf16_tuned_gemm.csv contains only DeepSeek-V3 shapes; every DeepSeek-V4.1 dense GEMM lookup misses and fa` | perf | ? | - |
| - | [#5677](https://github.com/ROCm/aiter/pull/5677) `[FlyDSL] [JIT] Adaptive decode Top-K kernel, dispatched by one measured gate` | perf,rocm | main | - |
| - | [#5683](https://github.com/ROCm/aiter/issues/5683) `gemma-4-12B on gfx1201: ROCM_AITER_UNIFIED_ATTN is 4.65x faster at prefill than TRITON_ATTN (A/B on rocm/vllm:` | perf,rocm | ? | - |
| - | [#5777](https://github.com/ROCm/aiter/issues/5777) `[Triton/Gluon] Productize FMHA kernels in GFX950 Gluon Tutorial` | perf,rocm | ? | - |
| - | [#5842](https://github.com/ROCm/aiter/issues/5842) `[HIP][CK] Add Relu2 (Squared ReLU) activation support to CK-Tile fused MoE GEMM` | perf,rocm | ? | - |
| P1 | [#5918](https://github.com/ROCm/aiter/pull/5918) `[HIP] Add fused all_reduce_add; retune gfx950 all-reduce dispatch` | infra,perf,rocm | main | - |
| - | [#5930](https://github.com/ROCm/aiter/issues/5930) `[HIP] Duplicate hip_bfloat16 template specialization in quant_mxfp6_gemm.cu` | quant,rocm | ? | - |
| - | [#6012](https://github.com/ROCm/aiter/issues/6012) `[Kimik3] Accumulate the latent-MoE up-projection in aiter a16w16 atomic` | rocm | ? | - |
| P1 | [#6030](https://github.com/ROCm/aiter/pull/6030) `[Perf] gfx950 mHC: use tile_m=16 for the FP32 fn fused post+pre GEMM` | perf,rocm | main | - |
| P1 | [#6199](https://github.com/ROCm/aiter/pull/6199) `[Triton/Gluon] [gfx942] Support fp8 KV caches and fp8 dots in sparse_mla_fwd on gfx942` | infra,quant,rocm | main | - |
| - | [#6316](https://github.com/ROCm/aiter/issues/6316) `[Issue]: sampling radix_topk_one_block_kernel ignores rowStarts in the radix passes and the renorm sum` |  | ? | - |
| - | [#6322](https://github.com/ROCm/aiter/pull/6322) `[HIP] [Bugfix] sampling radix_topk_one_block_kernel: honor rowStarts in the radix passes and renorm sum` | rocm | main | - |
| - | [#6444](https://github.com/ROCm/aiter/pull/6444) `[HIP] PA decode PS reduce: optional query_start_loc for ragged (varlen) output` | rocm | main | - |
| - | [#6452](https://github.com/ROCm/aiter/issues/6452) ``fused_moe` JIT (`preshuffle_off`) CK GEMM dispatch failure on gfx950 (MI355) for fp8 (non-block) quant at `in` | perf,quant,rocm | ? | - |
| - | [#6474](https://github.com/ROCm/aiter/issues/6474) `[Feature request] fmha v3 asm forward for head_dim 256 on gfx942 (MI300X/MI325X): Qwen3.5/3.6 prefill runs the` | rocm | ? | - |
| - | [#6522](https://github.com/ROCm/aiter/pull/6522) `[FlyDSL] generalize gfx942 FMHA varlen backward to head dims 64..192` | rocm | main | - |
| - | [#6590](https://github.com/ROCm/aiter/issues/6590) `[Feature]:  [Kimik3][vllm] get router gemm fp32 output enabled in VLLM` |  | ? | - |
| - | [#6637](https://github.com/ROCm/aiter/pull/6637) `[Triton/Gluon] : (ATTN) Add RotatingBufferBench support` | perf,rocm | main | - |
| - | [#6721](https://github.com/ROCm/aiter/pull/6721) `[Triton/Gluon] Add group_norm with an optional temb add and activation (UNet / VAE GroupNorm + SiLU)` | rocm | main | - |
| - | [#6730](https://github.com/ROCm/aiter/pull/6730) `[Triton/Gluon] assert num_stages=2 for 3d unified attention on gfx1250` | rocm | main | - |
| - | [#6751](https://github.com/ROCm/aiter/pull/6751) `[Triton/Gluon] Fix fused_qk_norm_rope_group_quant` | bug,perf,quant,rocm | main | - |
| - | [#6875](https://github.com/ROCm/aiter/pull/6875) `[Triton/Gluon] Fix model benchmark scripts` | bug,perf,rocm | main | - |
| - | [#6885](https://github.com/ROCm/aiter/pull/6885) `[Test] Enforce lower-id tie-breaking in test_topk_softmax_shared_gate` |  | main | - |
| - | [#6887](https://github.com/ROCm/aiter/pull/6887) `[Test] Stop the MLA round-robin test from generating kv_len < qlen inputs` |  | main | - |
| - | [#6915](https://github.com/ROCm/aiter/pull/6915) `[Config] Tune gfx1250 grouped MoE for Qwen3.5-35B-A3B TP4 and EP4` | perf,rocm | main | - |
| - | [#6998](https://github.com/ROCm/aiter/pull/6998) `[FlyDSL] [CI] Support wave32 (gfx1250) in the DCP decode top-k merge` | infra,rocm | main | - |
| - | [#7028](https://github.com/ROCm/aiter/pull/7028) `[Triton/Gluon] Updates to causal_conv1d_split_qkv kernel` | perf,rocm | main | - |
| - | [#7030](https://github.com/ROCm/aiter/pull/7030) `[Triton/Gluon] [Config] Tune the gfx1150 gemm_a16w16 DEFAULT.json` | perf,rocm | main | - |
| - | [#7078](https://github.com/ROCm/aiter/pull/7078) `[Triton/Gluon] [Config] Add gfx1150 gemm_a16w16_gated DEFAULT.json` | rocm | main | - |
| - | [#7093](https://github.com/ROCm/aiter/pull/7093) `[FlyDSL] QuickAllReduce INT4: faster poll and codec, kernel-arg peers, gfx950 engine plans` | infra,perf,quant,rocm | main | - |
| - | [#7109](https://github.com/ROCm/aiter/pull/7109) `[Config] Add Muse Spark Open 816B MXFP4 fused-MoE FlyDSL configs for gfx950 (MI350P, 128 CUs)` | perf,quant,rocm | main | - |
| P1 | [#7116](https://github.com/ROCm/aiter/pull/7116) `[Triton/Gluon] act_mul_and_mxfp4_quant: honour scaling_mode, add "roundup" and round_to_input_dtype; round to ` | quant,rocm | main | - |
| P1 | [#7152](https://github.com/ROCm/aiter/pull/7152) `[HIP] [Perf] Several rows per block in dynamic_per_token_scaled_quant for cols <= 2048` | perf,quant,rocm | main | - |
| P0 | [#7158](https://github.com/ROCm/aiter/issues/7158) `FlyDSL a8w4 MoE stage 1 `t32x128x256_w{2,3,4}_gui_fp8` is nondeterministic: rows 16-31 of a 32-row sorted bloc` | perf,risk,rocm | ? | - |
| - | [#7172](https://github.com/ROCm/aiter/pull/7172) `[MoE] Skip unused intermediate allocation for fused stage-1 quantization` | perf,quant | main | - |
| - | [#7181](https://github.com/ROCm/aiter/pull/7181) `[HIP] [JIT] [Perf] Speed up gfx950 mHC decode with Gram statistics` | perf,rocm | main | - |
| - | [#7183](https://github.com/ROCm/aiter/pull/7183) `[HIP] [JIT] Add gfx950 prefill FP8 MQA logits` | quant,rocm | main | - |
| - | [#7230](https://github.com/ROCm/aiter/pull/7230) `[HIP] [Tuning] [gfx950] Add MiniMax-M3 MXFP4 MoE configs for TP8 (E=128, top-4, inter_dim 384)` | perf,quant,rocm | main | - |
| - | [#7231](https://github.com/ROCm/aiter/pull/7231) `[Triton/Gluon] [Perf] Tune the act_mul_and_fp8_group_quant launch on gfx942` | infra,perf,quant,rocm | main | - |
| - | [#7240](https://github.com/ROCm/aiter/issues/7240) `RFC: Versioned Kernel Provider Interface for AITER` | infra,perf,rocm | ? | - |
| - | [#7270](https://github.com/ROCm/aiter/pull/7270) `[Triton/Gluon] [Config] gfx1151: tune gemm_a8w8_preshuffled configs` | perf,quant,rocm | main | - |
| - | [#7282](https://github.com/ROCm/aiter/pull/7282) `[Triton/Gluon] [Config] gfx1150: add gemm_a8w8_preshuffled configs (int8)` | quant,rocm | main | - |
| - | [#7325](https://github.com/ROCm/aiter/pull/7325) `[Config] [gfx950] Gemma 4 26B-A4B BF16 fused-MoE tuned configs for MI350P (128 CUs)` | perf,rocm | main | - |
| - | [#7374](https://github.com/ROCm/aiter/pull/7374) `[HIP] [JIT] Add gfx950 K-pool indexer cache writers` | perf,rocm | main | - |
| - | [#7387](https://github.com/ROCm/aiter/pull/7387) `[HIP] [OPUS] Add OPUS GEMM BlockScale_Mxfp8 GEMM for M <=1024 Shape.` | quant,rocm | main | - |
| P1 | [#7394](https://github.com/ROCm/aiter/pull/7394) `[ASM] MHAv4 gfx942 parity` | infra,rocm | main | - |
| - | [#7399](https://github.com/ROCm/aiter/pull/7399) `[ASM] [HIP] gfx942 mha bwd: hd192 / hd192_128 pssk kernels (fp16 / bf16, batch / varlen), 64-bit odo addressin` | perf,rocm | main | - |
| - | [#7403](https://github.com/ROCm/aiter/pull/7403) `[Triton/Gluon] [gfx1250] Add a16w16 MoE GEMM` | rocm | main | - |
| - | [#7496](https://github.com/ROCm/aiter/pull/7496) `[FlyDSL] EP intranode dispatch: skip negative / out-of-range expert ids` | infra,rocm | main | - |
| P1 | [#7516](https://github.com/ROCm/aiter/pull/7516) `[Triton/Gluon] Add gfx942 FP8 head-dim-256 MHA config` | infra,quant,rocm | main | - |
| - | [#7539](https://github.com/ROCm/aiter/pull/7539) `[Triton/Gluon] Clamp gfx950 unified attention block-table prefetch in all modes` | rocm | main | - |
| - | [#7542](https://github.com/ROCm/aiter/pull/7542) `[CK] [FlyDSL] Dev/ms ep32 support` | rocm | main | - |
| - | [#7544](https://github.com/ROCm/aiter/pull/7544) `[Triton/Gluon] Explicit tl.fma in blockscale GEMM kernels for Triton 3.9` | infra,perf,quant,rocm | main | - |
| - | [#7576](https://github.com/ROCm/aiter/pull/7576) `[HIP] [Bugfix] sample: Map exponential's top uniform bucket to a positive sample` | rocm | main | - |
| - | [#7581](https://github.com/ROCm/aiter/pull/7581) `[Config] [Perf] Retune DeepSeek-V4.1-Flash EP4 MXFP4 (a4w4) fused-MoE rows for gfx950` | infra,perf,quant,rocm | main | - |
| - | [#7592](https://github.com/ROCm/aiter/issues/7592) `NameError: DROPPED_ROUTE_ROW not defined in moe_contiguous_psum.py (TP4 mode crash)` | bug | ? | - |
| P1 | [#7611](https://github.com/ROCm/aiter/pull/7611) `[ASM] [HIP] [MoE] Run the FLAT and EMSORT MXFP4 fmoe tiles on padded intermediate widths` | quant,rocm | main | - |
| - | [#7630](https://github.com/ROCm/aiter/pull/7630) `[Triton/Gluon] Add arch_info.is_cdna3()` | rocm | main | - |
| - | [#7631](https://github.com/ROCm/aiter/issues/7631) `[gfx950] mla_dec_stage1_bf16_a16w16_subQ128_mqa128.co gives nondeterministic, wrong output when a workgroup ha` | risk,rocm | ? | - |
| - | [#7648](https://github.com/ROCm/aiter/pull/7648) `[FlyDSL] [Feature] Add quantized attention-output intranode all-to-all for Ulysses sequence-parallel attention` | infra,quant,rocm | main | - |
| - | [#7650](https://github.com/ROCm/aiter/pull/7650) `[Triton/Gluon] [Config] [Perf] gfx950: tune gemm_a16w16 for Qwen3-Next shapes (N=32, N=512, K=2048)` | perf,rocm | main | - |
| - | [#7663](https://github.com/ROCm/aiter/pull/7663) `[Triton/Gluon] [gfx1250] DSv4.1 router GEMM (N=384, K=5120): Gluon buckets and bf16 rows for M 576/672/768` | infra,rocm | main | - |
| - | [#7688](https://github.com/ROCm/aiter/pull/7688) `[Config] [MoE] [gfx950] BF16 rows with a narrower block_m for Qwen3.6-35B-A3B and Kimi-Linear-48B-A3B` | rocm | main | - |
| - | [#7690](https://github.com/ROCm/aiter/pull/7690) `[Config] [MoE] [gfx950] GLM-5.3-Flash FP8: 32768-tier rows from the tuned 16384 rows` | perf,quant,rocm | main | - |
| - | [#7737](https://github.com/ROCm/aiter/issues/7737) `[Issue]: Triton MHA backward kernels (flash_attn_triton_amd/bwd.py) compute offsets in int32, overflowing for ` | nvidia,perf,risk,rocm | ? | - |
| - | [#7739](https://github.com/ROCm/aiter/pull/7739) `[HIP] fused_qk_rope_concat_and_cache_mla: cut decode latency on gfx1250` | perf,rocm | main | - |
| - | [#7742](https://github.com/ROCm/aiter/pull/7742) `[Triton/Gluon] Cast strides to int64 in MHA backward kernels to prevent overflow` | perf,risk,rocm | main | - |
| - | [#7754](https://github.com/ROCm/aiter/pull/7754) `[HIP] Mha v4: run the K-smoothing gate as one HIP call` | rocm | main | - |
| - | [#7755](https://github.com/ROCm/aiter/pull/7755) `[Triton/Gluon] bench_sage: run mha4_mxfp8 --e2e through mha_v4` | perf,quant,rocm | main | - |
| - | [#7767](https://github.com/ROCm/aiter/pull/7767) `[Triton/Gluon] [JIT] gfx1250-strict enablment fixes` | rocm | main | - |
| - | [#7770](https://github.com/ROCm/aiter/pull/7770) `[Triton/Gluon] Add gemm_a16w32: bf16 x fp32-weight GEMM (fp32 FMA at small M, bf16x3 MFMA above)` | rocm | main | - |
| - | [#7771](https://github.com/ROCm/aiter/pull/7771) `[Triton/Gluon] [Feature] Fused MoE top-k combine + reduce-scatter for gfx950` | infra,perf,rocm | main | - |
| P1 | [#7788](https://github.com/ROCm/aiter/pull/7788) `[FlyDSL] [CI] MegaMoEV2: one route plan for every path, shared arenas, and the DeepSeek-V4.1-Flash EP2 / EP4 /` | infra,perf,rocm | main | - |
| - | [#7792](https://github.com/ROCm/aiter/pull/7792) `[Triton/Gluon] [Feature] Fused all-reduce + RMSNorm + MXFP8 quant for TP decode on gfx950` | infra,perf,quant,rocm | main | - |
| - | [#7800](https://github.com/ROCm/aiter/pull/7800) `[Triton/Gluon] MoE: batch-invariant MXFP4 MoE forward (moe_mxfp4_bi)` | quant,rocm | main | - |
| - | [#7827](https://github.com/ROCm/aiter/pull/7827) `[FlyDSL] [gfx1250] DSv4.1 Flash 32x32 GEMMs: tune C1024 decode, prefetch a8w8/a4w4 compute kernel code` | perf,quant,rocm | main | - |
| - | [#7832](https://github.com/ROCm/aiter/pull/7832) `[Triton/Gluon] [Feature] Fused all-reduce + RMSNorm + MoE router + top-k + moe_sorting for TP decode on gfx950` | infra,perf,rocm | main | - |
| - | [#7841](https://github.com/ROCm/aiter/pull/7841) `[Triton/Gluon] Add gfx1250 RMSNorm forward kernel using TDM + LDS` | perf,rocm | main | - |
| - | [#7868](https://github.com/ROCm/aiter/pull/7868) `[FlyDSL] [gfx1250] Compute GEMMs: cluster_m as a launch argument, DSv4.1 Flash prefill rows` | rocm | main | - |
| - | [#7883](https://github.com/ROCm/aiter/pull/7883) `[ASM] [Bugfix] Make the bf16 and a4w4 ASM GEMMs exact past 4 GiB` | infra,quant,rocm | main | - |
| - | [#7900](https://github.com/ROCm/aiter/pull/7900) `[Triton/Gluon] : [PA_DECODE] Add rot_bufs and do_bench_aiter_triton support` | perf,rocm | main | - |
| - | [#7901](https://github.com/ROCm/aiter/pull/7901) `[ASM] Tune conc 256 and 128 for qwen3.8-flash` | perf | main | - |
| - | [#7921](https://github.com/ROCm/aiter/pull/7921) `[FlyDSL] [gfx1250] grouped MoE GEMM1 opts into mega` | rocm | main | - |
| - | [#7923](https://github.com/ROCm/aiter/pull/7923) `[FlyDSL] pa_decode: MXFP4 K/V on gfx1250 (MTP, sliding window, query splits)` | quant,rocm | main | - |
| - | [#7934](https://github.com/ROCm/aiter/pull/7934) `[ASM] Update gfx1250 MLA V4.1 kernel` | perf,rocm | main | - |
| - | [#7935](https://github.com/ROCm/aiter/pull/7935) `[ASM] [TEST] Cover V4.1 sliding windows and use host-selected benchmark splits` | perf | main | - |
| - | [#7936](https://github.com/ROCm/aiter/pull/7936) `[HIP] [Bugfix] Return per-row quant vectors by value instead of dangling pointers` | quant,rocm | main | - |
| - | [#7937](https://github.com/ROCm/aiter/pull/7937) `[HIP] perf(custom_ar): one gfx1250 Lamport two-shot replaces the LL two-shot, on every transport` | perf,rocm | main | - |
| - | [#7942](https://github.com/ROCm/aiter/pull/7942) `Mha v4: kv_splits="auto" from a wave-rounding cost model` |  | main | - |
| - | [#7952](https://github.com/ROCm/aiter/pull/7952) `[Triton/Gluon] [Bugfix] fused_qk_rope_cat_and_cache_mla: Use 64-bit row and head offsets to avoid int32 overfl` | perf,risk,rocm | main | - |
| - | [#7958](https://github.com/ROCm/aiter/pull/7958) `[Triton/Gluon] unified_attention: public gfx950 Gluon gate predicate` | rocm | main | - |
| - | [#7962](https://github.com/ROCm/aiter/pull/7962) `[Triton/Gluon] [Config] [gfx1250] gemm_a16w16: add N=32768 K=512 config (DeepSeek kv_b_proj)` | rocm | main | - |
| - | [#7990](https://github.com/ROCm/aiter/pull/7990) `[Triton/Gluon] [gfx1250] Add a gfx1250 Gluon KDA gating kernel for ATOM's decode entry.` | perf,rocm | main | - |
| - | [#8016](https://github.com/ROCm/aiter/pull/8016) `[Config] Add Qwen3.8-27B FP8 a8w8 blockscale GEMM tunings for gfx950` | perf,quant,rocm | main | - |
| - | [#8017](https://github.com/ROCm/aiter/pull/8017) `[HIP] fused_qk_rmsnorm: fp8 group quant with E8M0 scales` | infra,perf,quant,rocm | main | - |
| - | [#8031](https://github.com/ROCm/aiter/pull/8031) `[FlyDSL] [gfx1250] TDM HGEMM: FP32 cluster split-K, and DSV4.1 BF16 rows where TDM measures faster` | perf,rocm | main | - |
| P1 | [#8033](https://github.com/ROCm/aiter/issues/8033) `[Issue]:  gfx950 Gluon unified_attention reads KV blocks past seq_len (memory fault or NaN output)` | bug,risk,rocm | ? | - |
| - | [#8036](https://github.com/ROCm/aiter/pull/8036) `[Triton/Gluon] Reduce the number of tests in shard 1 to avoid time out` | rocm | main | - |
| - | [#8046](https://github.com/ROCm/aiter/pull/8046) `[Config] [gfx1250] DSv4.1 draft LM head bf16 rows for M 1120 / 1280` | rocm | main | - |
| - | [#8048](https://github.com/ROCm/aiter/pull/8048) `[Config] [gfx1250] DSv4.1 engram wkv / main_proj MXFP8 compute-kernel rows at decode M 928..1536 (after #7827)` | perf,quant,rocm | main | - |
| - | [#8056](https://github.com/ROCm/aiter/pull/8056) `[HIP] [gfx1250] topk_gating: E=384 single-wave kernel at every token count` | perf,rocm | main | - |
| - | [#8060](https://github.com/ROCm/aiter/pull/8060) `[Config] [MoE] Add gfx942 FMoE rows for Qwen3.8-Flash-Next PTPC FP8 under EP2` | quant,rocm | main | - |
| - | [#8061](https://github.com/ROCm/aiter/pull/8061) `[Triton/Gluon] Move fast_launch to utils and key what Triton specializes on` | rocm | main | - |
| - | [#8066](https://github.com/ROCm/aiter/pull/8066) `[Triton/Gluon] [CI] : [MHA] Add RotatingBufferBench support` | infra,perf,rocm | main | - |
| - | [#8068](https://github.com/ROCm/aiter/issues/8068) `[Triton] fused_mixed_sample: no gfx1250 config, so the op raises FileNotFoundError on gfx1250` | perf,rocm | ? | - |
| - | [#8072](https://github.com/ROCm/aiter/pull/8072) `[Config] perf(gfx1250): joint-tune DSV4-Pro EP4 grouped MoE GEMM1+GEMM2 at token 8192/16384` | perf,rocm | main | - |
| - | [#8082](https://github.com/ROCm/aiter/pull/8082) `[FlyDSL] [Perf] Extend MegaMoE internode to EP32 A8W4 and tune the single-kernel pipeline` | perf,rocm | main | - |
| - | [#8085](https://github.com/ROCm/aiter/pull/8085) `[ASM] [HIP] Enable BF16 split partials and 4-wave reduction in gfx950 paged attention` | rocm | main | - |
| - | [#8087](https://github.com/ROCm/aiter/pull/8087) `[FlyDSL] HC gated residual: support fold_w=False in the skinny decode path` | rocm | main | - |
| - | [#8091](https://github.com/ROCm/aiter/pull/8091) `[FlyDSL] MegaMoE gfx1250: describe mori plans against the runtime arch` | rocm | main | - |
| - | [#8093](https://github.com/ROCm/aiter/pull/8093) `[Triton/Gluon] gfx950: turn off SLP single-use seeding for blockwise and weight fp8 quant` | quant,rocm | main | - |
| - | [#8095](https://github.com/ROCm/aiter/pull/8095) `[Dist] GroupCoordinator: run the NCCL path on PyNccl, fix send/recv` | bug,infra,nvidia | main | - |
| - | [#8098](https://github.com/ROCm/aiter/pull/8098) `[ASM] MLA sparse prefill v4.1: accept the gfx1250 family (gfx1250-strict)` | rocm | main | - |
| - | [#8099](https://github.com/ROCm/aiter/pull/8099) `[GEMM] a16w16 on gfx1250-strict: skip borrowed gfx1250 OPUS rows` | rocm | main | - |
| - | [#8102](https://github.com/ROCm/aiter/pull/8102) `[Triton/Gluon] [gfx950] unified_attention: bound gathered page ids by the sequence` | rocm | main | - |
| - | [#8116](https://github.com/ROCm/aiter/pull/8116) `[Perf] hipb_mm: keep hipBLASLt layouts, descriptor and algorithm per configuration` | perf,rocm | main | - |
| - | [#8119](https://github.com/ROCm/aiter/pull/8119) `[JIT] Add hipBLASLt W4A16 GEMM to gradlib (hipb_w4a16_mm)` | quant,rocm | main | - |
| - | [#8121](https://github.com/ROCm/aiter/pull/8121) `[CK] [Tune][MoE] Clear inherited rocprofiler env before the MXFP4 FlyDSL tuner spawns shape workers` | perf,quant,rocm | main | - |
| - | [#8133](https://github.com/ROCm/aiter/issues/8133) `[Issue]: module_moe_mxfp4_aux fails to build for gfx1250 (row_bcast DPP in moe_sort_quant.cuh)` | infra,quant,rocm | ? | - |
| - | [#8134](https://github.com/ROCm/aiter/issues/8134) `[Issue]: gfx1250 FlyDSL AOT GEMM replay fails bf16 split-K hgemm rows with "out must not overlap the inputs"` | perf,rocm | ? | - |
| - | [#8146](https://github.com/ROCm/aiter/pull/8146) `[HIP] [JIT] [Perf] gfx950 mHC: two-kernel packed prefill route for hidden 7168 (4096 to 16384 rows)` | perf,rocm | main | - |
| - | [#8149](https://github.com/ROCm/aiter/pull/8149) `[FlyDSL] [QSA] Add FP8 K/V to the sparse prefill` | quant,rocm | main | - |
| P0 | [#8150](https://github.com/ROCm/aiter/pull/8150) `[Triton/Gluon] [Config] [Perf] Add gfx942 a8w8 blockscale Triton configs for GLM-5.3-Flash shapes` | infra,perf,quant,rocm | main | - |
| - | [#8151](https://github.com/ROCm/aiter/pull/8151) `[Perf] gfx950 mHC: regular stores in post + pre for FP32 weights at prefill row counts` | perf,rocm | main | - |
| - | [#8154](https://github.com/ROCm/aiter/pull/8154) `[FlyDSL] gemm_a4w4_gfx1250: M-tail tiles use the TDM store, not the guarded one` | quant,rocm | main | - |
| - | [#8155](https://github.com/ROCm/aiter/pull/8155) `[Triton/Gluon] [HIP] mhc_post_reduce: mhc_post with the stream reduction in its epilogue, plus mhc_post suppor` | infra,rocm | main | - |
| - | [#8157](https://github.com/ROCm/aiter/pull/8157) `[FlyDSL] grouped_moe_gfx1250: fold two launches into the MegaMoE A-preshuffle route` | rocm | main | - |
| - | [#8158](https://github.com/ROCm/aiter/pull/8158) `[HIP] rmsnorm: add qkv_a_rmsnorm_fp4 (DeepSeek MLA q_a + kv_a RMSNorm fused with the q_b quant)` | perf,quant,rocm | main | - |
| - | [#8159](https://github.com/ROCm/aiter/pull/8159) `[Config] Add gfx950 DeepSeek-V4.1 MXFP8 GEMM rows for N = 12800, 6400 and 3200 (K = 6144)` | quant,rocm | main | - |
| - | [#8161](https://github.com/ROCm/aiter/pull/8161) `[Config] [gfx1250] Tune MiniMax-M3.1 TP4 DSpark BF16 FC and routed MXFP4 MoE` | perf,quant,rocm | main | - |
| - | [#8164](https://github.com/ROCm/aiter/pull/8164) `[HIP] Fix mxfp4 MoE aux sort build on gfx1250` | bug,infra,quant,rocm | main | - |
| - | [#8165](https://github.com/ROCm/aiter/pull/8165) `[FlyDSL] AOT dry run: give fake storages disjoint address ranges` | rocm | main | - |
| - | [#8170](https://github.com/ROCm/aiter/pull/8170) `perf(flydsl): optimize EP32 native reducers and guard dispatch` | perf,rocm | dev/moonshot_ep32_spec_opt | - |
| - | [#8171](https://github.com/ROCm/aiter/pull/8171) `[Perf] gfx950 mHC: measured fused post+pre GEMM settings for 353 to 1023 rows` | perf,rocm | main | - |
| - | [#8175](https://github.com/ROCm/aiter/pull/8175) `[Triton/Gluon] sparse_mla: Do not recompile per positions offset or cache row on gfx950` | perf,rocm | main | - |
| - | [#8187](https://github.com/ROCm/aiter/pull/8187) `[Triton/Gluon] [Config] gfx950: tune gemm_a8w8_per_token_scale for Muse Spark Open dense shapes` | infra,perf,quant,rocm | main | - |
| - | [#8200](https://github.com/ROCm/aiter/pull/8200) `[ASM] [HIP] [JIT] Update R1 NVFP4 MLA accuracy and decode performance` | perf,quant,risk,rocm | main | - |
| - | [#8203](https://github.com/ROCm/aiter/pull/8203) `[Config] gfx1250: a8w4 grouped-MoE tiles for Kimi-K2 Thinking TP8` | rocm | main | - |
| - | [#8204](https://github.com/ROCm/aiter/pull/8204) `[Triton/Gluon] [Perf] mla_gluon: split rebalance for bh16 decode with mixed KV lengths` | perf,rocm | main | - |
| - | [#8205](https://github.com/ROCm/aiter/pull/8205) `[ASM] [HIP] Add GQA and Causal mask for FMHA BWD BF16 kernel` | perf,rocm | main | - |
| - | [#8211](https://github.com/ROCm/aiter/pull/8211) `[ASM] [HIP] gfx942: 1-stage ASM MXFP4 x MXFP8 SiTUv2 MoE kernel for M ≥ 1024` | infra,perf,quant,rocm | main | - |
| - | [#8214](https://github.com/ROCm/aiter/pull/8214) `[Triton/Gluon] Unify get_shapes for GEMMs` | infra,rocm | main | - |
| - | [#8215](https://github.com/ROCm/aiter/pull/8215) `[Triton/Gluon] Conv3d Padding mode` | rocm | main | - |
| - | [#8244](https://github.com/ROCm/aiter/pull/8244) `[Triton/Gluon] Project DeepSeek-V4.1 indexer head weights inside q_rope_mxfp4_quant` | quant,rocm | main | - |
| - | [#8251](https://github.com/ROCm/aiter/pull/8251) `[BUG] Fix Torch fallback for CPU tensors` | bug | main | - |
| P0 | [#8253](https://github.com/ROCm/aiter/pull/8253) `[ASM] [HIP] fix(mla): add MI350 QH128 MTP dispatch` | bug,rocm | main | - |
| - | [#8254](https://github.com/ROCm/aiter/issues/8254) `[MLA] Add a NoPE-only mode to the BF16 absorb FP8 epilogue on gfx950` | quant,rocm | ? | - |
| - | [#8255](https://github.com/ROCm/aiter/pull/8255) `[CI] [MoE] moev2 phases 0–2: scaffolding, legacy-parity harness, and the per-tensor fp8 path (not graduated)` | infra,quant | main | - |
| - | [#8258](https://github.com/ROCm/aiter/pull/8258) `[HIP] Speed up gfx950 384-expert sqrtsoftplus topk gating` | infra,perf,rocm | main | - |
| - | [#8262](https://github.com/ROCm/aiter/pull/8262) `[FlyDSL] [gfx1250] [MoE] Run same-repository CI for DSR1 EP4 grouped rows (#8002)` | infra,rocm | main | - |
| - | [#8266](https://github.com/ROCm/aiter/pull/8266) `[Triton/Gluon] [CI] [Build] Bump triton 7cb7b059 -> 24d5394c (3.9.0) with gfx950 fixes and config retune` | infra,perf,rocm | main | - |
| - | [#8267](https://github.com/ROCm/aiter/pull/8267) `[Triton/Gluon] Add a tuned gfx1250 fused_mixed_sample config` | infra,perf,rocm | main | - |
| - | [#8270](https://github.com/ROCm/aiter/pull/8270) `[FlyDSL] [JIT] mega_moe_tp optimizations` | perf,rocm | main | - |
| - | [#8279](https://github.com/ROCm/aiter/pull/8279) `[JIT] [Attention] Expose fused MXFP8 attention capability query` | perf,quant | main | - |
| - | [#8291](https://github.com/ROCm/aiter/pull/8291) `[ASM] [RFC #7240] Drop the output buffer from six routed contracts` | infra | main | - |
| - | [#8295](https://github.com/ROCm/aiter/pull/8295) `[Config] Qwen3.8 gfx1250: route the 17 BF16 "torch" GEMM rows to Triton` | rocm | main | - |
| - | [#8296](https://github.com/ROCm/aiter/pull/8296) `[FlyDSL] Gfx950/dsv41 flydsl mxfp8 perf optimization` | perf,quant,rocm | main | - |
| - | [#8302](https://github.com/ROCm/aiter/pull/8302) `[Config] [MoE] [gfx950] Use the emsort kernel for Qwen3.8 MXFP4 at token 16` | perf,quant,rocm | main | - |
| - | [#8305](https://github.com/ROCm/aiter/pull/8305) `[CK] [fix] blockscale moe header: include moe_silu.hpp and <cmath> directly` | bug,quant | main | - |
| - | [#8308](https://github.com/ROCm/aiter/pull/8308) `[Triton/Gluon] [gfx1250] fused_kv_cache: let _store_mla_kv_cache run in multi-warp kernels` | perf,rocm | main | - |
| - | [#8309](https://github.com/ROCm/aiter/pull/8309) `[Triton/Gluon] fused_kv_cache: add q_nope_prestored_supported() query` | perf,rocm | main | - |
| - | [#8311](https://github.com/ROCm/aiter/pull/8311) `[ASM] [HIP] feat(fmha_v3_bwd): gfx1250 hd256 bf16 asm backward, batch and group mode, dQdKdV` | rocm | main | - |
| - | [#8313](https://github.com/ROCm/aiter/pull/8313) `[Test] test_ar_norm_precedence: give the stand-in should_fly_allreduce_rmsnorm` |  | main | - |
| - | [#8314](https://github.com/ROCm/aiter/pull/8314) `[Triton/Gluon] [FlyDSL] [CI] Make the lint versions in CONTRIBUTE.md the same as the CI versions (black==26.10` | infra,rocm | main | - |
| - | [#8317](https://github.com/ROCm/aiter/pull/8317) `[Config] [Perf] Retune 48 large-batch BF16 GEMM rows for gfx950` | perf,rocm | main | - |
| - | [#8330](https://github.com/ROCm/aiter/pull/8330) `Add postnorm fold` |  | alizaidy/gfx1250-qwen-support | - |
| - | [#8331](https://github.com/ROCm/aiter/pull/8331) `[Gluon][gfx1250] unified attention: KV pool page count as a runtime i…` | rocm | alizaidy/gfx1250-qwen-support | - |
| - | [#8333](https://github.com/ROCm/aiter/pull/8333) `[Dist] init_dist_env: device_communicators=False builds the groups only` |  | main | - |
| - | [#8334](https://github.com/ROCm/aiter/issues/8334) `gfx942 clamped SiLU: dispatch crash and a mis-matched test reference (RETRACTED accuracy claim)` | bug,risk,rocm | ? | - |
| - | [#8339](https://github.com/ROCm/aiter/pull/8339) `[CI] check_signal: wait for a located run instead of giving up on it` | infra | main | - |
| - | [#8341](https://github.com/ROCm/aiter/pull/8341) `[CI] sglang: put NumPy back on the ABI the image was built against` | infra | main | - |
| - | [#8344](https://github.com/ROCm/aiter/pull/8344) `[Triton/Gluon] [gfx1250] FlashKDA updates` | rocm | omuhamma/flash-kda-950 | - |
| - | [#8352](https://github.com/ROCm/aiter/pull/8352) `[CI] Remove focused regression tests from aiter-test.yaml` | bug,infra,rocm | main | - |
| - | [#8354](https://github.com/ROCm/aiter/pull/8354) `[CI] Create issues for low-confidence Aiter culprits` | infra,rocm | main | - |
| - | [#8355](https://github.com/ROCm/aiter/pull/8355) `[ASM] [Fix] MHAv4: fix MXFP8 Sol-Attn value tilt at the default 256x128 tile (gfx950)` | bug,quant,rocm | main | - |
| - | [#8356](https://github.com/ROCm/aiter/pull/8356) `[FlyDSL] [CI] [Build] Add an on-disk AOT cache for the FlyDSL GEMM launchers` | infra,perf,rocm | main | - |
| - | [#8357](https://github.com/ROCm/aiter/issues/8357) `[Aiter Test] Low-confidence culprit candidate f858b48e68: [HIP] [OPUS] [JIT] Fix the hardcoded die and CU coun` | bug,perf,rocm | ? | - |
| - | [#8359](https://github.com/ROCm/aiter/pull/8359) `[Triton/Gluon] [Feature] Support NoPE-only MLA absorb output` | rocm | main | - |
| - | [#8361](https://github.com/ROCm/aiter/pull/8361) `Clarify failed shard test scope in Aiter reports` | rocm | main | - |
| - | [#8363](https://github.com/ROCm/aiter/issues/8363) `[Aiter Test] Low-confidence culprit candidate e3931369ce: [CK] [JIT] [aiter] Clamp FP8 per_Token / per_Tensor ` | quant,rocm | ? | - |
| - | [#8370](https://github.com/ROCm/aiter/pull/8370) `[Bugfix] Accept FileStore in the custom all-reduce IPC exchange` | bug,infra | main | - |
| P1 | [#8378](https://github.com/ROCm/aiter/pull/8378) `[HIP] [Bugfix] RMSNorm: keep rows that are not whole 4-byte words off the HIP kernel` | perf,rocm | main | - |
| - | [#8380](https://github.com/ROCm/aiter/pull/8380) `[Triton/Gluon] gfx942 unified_attention: tuned FP8 prefill row for head <= 128` | infra,perf,quant,rocm | main | - |
| - | [#8384](https://github.com/ROCm/aiter/pull/8384) `[Config] [gfx942] Mistral Large 4 FP8 block-scale fused-MoE rows for 304 CUs` | perf,quant,rocm | main | - |
| - | [#8393](https://github.com/ROCm/aiter/pull/8393) `hipb_w4a16_mm: pass the bias to hipBLASLt's epilogue` | quant,rocm | main | - |
| - | [#8394](https://github.com/ROCm/aiter/pull/8394) `[Triton/Gluon] [GFX12] Gluon MOE DSR1 accuracy and perf` | perf,risk,rocm | main | - |
| - | [#8400](https://github.com/ROCm/aiter/pull/8400) `[Triton/Gluon] [ci-fix] gfx942 unified attention: fit the 3D kernel in LDS` | bug,infra,perf,rocm | main | - |
| - | [#8401](https://github.com/ROCm/aiter/issues/8401) `[Issue]: Compile-time fails with upcoming ROCm compiler using _ExtVector-based AMDGPU builtins` | rocm | ? | - |
| - | [#8402](https://github.com/ROCm/aiter/pull/8402) `[HIP] [Bugfix] Pass vectors of the builtins' element types` | rocm | main | - |
| - | [#8403](https://github.com/ROCm/aiter/pull/8403) `[OPUS] [Bugfix] Pass __bf16 pairs to cvt_scalef32_pk_fp8_bf16 in a8w4 decode stage 2` |  | main | - |
| P0 | [#8405](https://github.com/ROCm/aiter/issues/8405) `[OPUS] gfx942 a8w8_blockscale_bpreshuffle kid 0 sometimes returns wrong results` | quant,rocm | ? | - |
| P0 | [#8406](https://github.com/ROCm/aiter/issues/8406) `[Config] Check hipBLASLt solution indexes in tuned BF16 CSVs against the hipBLASLt they are used with` | perf,rocm | ? | - |
| - | [#8418](https://github.com/ROCm/aiter/pull/8418) `[Triton/Gluon] [gfx1250] Unified attention 2D: fixed reference max for A8K4V4PT prefill (opt-in AITER_UA_2D_FI` | rocm | alizaidy/gfx1250-qwen-support | - |
| - | [#8419](https://github.com/ROCm/aiter/pull/8419) `[Config] [gfx1250] Qwen3.6-35B-A3B decode GEMMs at 513-640 rows (c1024)` | rocm | alizaidy/gfx1250-qwen-support | - |
| P1 | [#8423](https://github.com/ROCm/aiter/pull/8423) `[Config] [Perf] Use waves_per_eu=2 a8w8 preshuffle GEMM kernels on ten gfx950 rows` | perf,quant,rocm | main | - |
| - | [#8429](https://github.com/ROCm/aiter/pull/8429) `[FlyDSL] [Perf] gfx1250 MoE gather-reduce: routed scale + shared-expert add epilogue` | perf,quant,rocm | main | - |
| - | [#8433](https://github.com/ROCm/aiter/pull/8433) `[FlyDSL] AOT replay: pass out= so blockscale bpreshuffle jobs reach FlyDSL` | quant,rocm | main | - |
| - | [#8434](https://github.com/ROCm/aiter/pull/8434) `[ASM] mha_v4: hd128 BF16 and BF16-FP8 kernels relabel work-groups per XCD` | perf,quant | main | - |
| - | [#8436](https://github.com/ROCm/aiter/pull/8436) `[Triton/Gluon] [gfx1250] Unified attention 2D: longest-sequence-first program order for multi-sequence prefill` | rocm | alizaidy/gfx1250-qwen-support | - |
| - | [#8437](https://github.com/ROCm/aiter/pull/8437) `[FlyDSL/Gluon] [gfx1250] MTP draft LM head with sampling stats in the GEMM epilogue (for ATOM_MTP_DRAFT_LMHEAD` | rocm | alizaidy/gfx1250-qwen-support | - |
| - | [#8438](https://github.com/ROCm/aiter/pull/8438) `[Config] [gfx1250] Qwen3.6-35B-A3B decode configs at 65-256 rows (c256-c512): qkv MXFP8 GEMM and router+shared` | quant,rocm | alizaidy/gfx1250-qwen-support | - |
| - | [#8445](https://github.com/ROCm/aiter/pull/8445) `[ASM] mha_v4: hd128 FP6-P kernels keep the largest weight of a P block` | perf,quant | main | - |
| - | [#8448](https://github.com/ROCm/aiter/pull/8448) `[FlyDSL] Fix/flydsl 051 gfx942 down scale views` | bug,quant,rocm | main | - |
| - | [#8449](https://github.com/ROCm/aiter/pull/8449) `[Triton/Gluon] [Config] [Perf][Hardware][MI355X] fused_bf16_bmm_cat_quant_pad_mla: tuned configs for qk_nope_h` | perf,quant,rocm | main | - |
| - | [#8450](https://github.com/ROCm/aiter/pull/8450) `[CI] [Build] Bump FlyDSL pin to v0.5.2: hotfix gfx1250 perf regression of 0.5.1` | bug,infra,perf,rocm | main | - |
| - | [#8451](https://github.com/ROCm/aiter/pull/8451) `[FlyDSL] [CI] Launch FlyDSL AOT cache entries through _run_compiled` | infra,perf,rocm | main | - |
| - | [#8467](https://github.com/ROCm/aiter/pull/8467) `[FlyDSL] [CI] [Build] Bump FlyDSL pin to v0.5.3, hotfix atom regression` | bug,infra,rocm | main | - |
| - | [#8470](https://github.com/ROCm/aiter/pull/8470) `[CI] CI: auto-update split test times` | infra | main | - |
| - | [#8472](https://github.com/ROCm/aiter/pull/8472) `[HIP] [Perf] fused_qknorm_idxrqknorm: early loads, hardware converts, DPP exchanges, xor-atomic V nibbles and ` | bug,perf,rocm | main | - |
| - | [#8479](https://github.com/ROCm/aiter/pull/8479) `[HIP] [CI] [JIT] Mla nvfp4 decode prep` | infra,quant,rocm | main | - |
| - | [#8480](https://github.com/ROCm/aiter/pull/8480) `[Triton/Gluon] [gfx1250] Add fused BF16 BMM with NVFP4 MLA query quan…` | perf,quant,rocm | main | - |
| - | [#8482](https://github.com/ROCm/aiter/pull/8482) `[FlyDSL] Drop a rank-agreement fixture flag that #8117 made unneeded` | rocm | main | - |
| - | [#8484](https://github.com/ROCm/aiter/pull/8484) `[HIP] [Perf] first-dim reduce-scatter: one wave per peer, as in the 2-stage all-reduce` | infra,perf,rocm | main | - |
| - | [#8485](https://github.com/ROCm/aiter/pull/8485) `[Test] test_moe_2stage: compile whole-graph impl__ rows on demand` |  | main | - |
| - | [#8487](https://github.com/ROCm/aiter/issues/8487) `[Aiter Test] Low-confidence culprit candidate 79b20e5f51: [FlyDSL] [CI] [gfx950] Megamoe Ep Internode Impl (#7` | infra,rocm | ? | - |
| - | [#8489](https://github.com/ROCm/aiter/pull/8489) `[ASM] Revert " Tune conc 256 and 128 for qwen3.8-flash"` | perf | main | - |
| - | [#8490](https://github.com/ROCm/aiter/pull/8490) `[Config] [Bugfix] Remove all shipped hipBLASLt BF16 tuned rows` | perf,rocm | main | - |
| - | [#8493](https://github.com/ROCm/aiter/pull/8493) `[Test] [Bugfix] Skip the gfx1250 p2p_bw and sync_latency tests off gfx1250, fail them on errors` | perf,rocm | main | - |
| - | [#8494](https://github.com/ROCm/aiter/pull/8494) `rmsnorm: add qkv_a_rmsnorm_fp4_supported() and an op test` |  | main | - |
| - | [#8495](https://github.com/ROCm/aiter/pull/8495) `[FlyDSL] [AOT] Cover the gfx942 whole-graph MoE rows` | rocm | main | - |
| - | [#8504](https://github.com/ROCm/aiter/pull/8504) `[HIP] [JIT] Revert " Add gfx950 prefill FP8 MQA logits"` | quant,rocm | main | - |
| - | [#8507](https://github.com/ROCm/aiter/pull/8507) `[HIP] [JIT] Reland gfx950 prefill FP8 MQA logits with gfx950 arch guard` | infra,quant,rocm | main | - |
| - | [#8508](https://github.com/ROCm/aiter/pull/8508) `[CI] ci: run the AITER DI workflows on fabric-13,14,15,16` | infra,rocm | main | - |
| - | [#8510](https://github.com/ROCm/aiter/pull/8510) `hipb_w4a16_mm: ask hipBLASLt's heuristic at the exact batch` | quant,rocm | main | - |
| - | [#8518](https://github.com/ROCm/aiter/pull/8518) `[Triton/Gluon] Gluon: skip the cdna5 wmma patch when Triton has no cdna5 module` | rocm | main | - |
| - | [#8527](https://github.com/ROCm/aiter/issues/8527) `[FlyDSL] [gfx1250-strict] grouped FP4 MoE (mxfp4_preshuffle_gfx1250_tdm) emits wmma_scale_f32_32x16x128_f4 on ` | quant,rocm | ? | - |
| - | [#8528](https://github.com/ROCm/aiter/pull/8528) `[Triton/Gluon] [gfx1250] Split-KV one-shot reduce: (CHUNK, SPEC, warps) from the launch shape (opt-in AITER_GF` | rocm | alizaidy/gfx1250-qwen-support | - |
| - | [#8529](https://github.com/ROCm/aiter/pull/8529) `[Triton/Gluon] [gfx1250] Unified attention 3D decode: spread a sequence's segments over the XCDs (opt-in AITER` | rocm | alizaidy/gfx1250-qwen-support | - |
| - | [#8531](https://github.com/ROCm/aiter/pull/8531) `[CK] [FlyDSL] [fused_moe] [Test] Keep CK-capable clamped SiLU on CK, ship its gfx942 instances, and de-flake s` | infra,perf,rocm | main | - |
| - | [#8532](https://github.com/ROCm/aiter/pull/8532) `[FlyDSL] [gfx1250] Speed up untuned MXFP8 GEMM fallback: nb4 long-K, …` | perf,quant,rocm | jli/gemm-tune-7868 | - |
| - | [#8534](https://github.com/ROCm/aiter/pull/8534) `[CI] [gfx1250] Update the MI450 P1 GEMM selectors for the shared shape list` | infra,rocm | main | - |
| - | [#8540](https://github.com/ROCm/aiter/pull/8540) `[FlyDSL] [gfx1250] Fall back to compiler allocation when a prefill tile exceeds the VGPR partition` | rocm | main | - |
| - | [#8547](https://github.com/ROCm/aiter/pull/8547) `[FlyDSL] MegaMoE: fix the large-input launch cache on weight rebinding and the MegaMoEV2 op test import` | bug,infra,perf,rocm | main | - |
| - | [#8556](https://github.com/ROCm/aiter/pull/8556) `[FlyDSL] MoE: one-workgroup E128 expert sort and routed-slots + shared-expert reduce` | rocm | main | - |
| - | [#8558](https://github.com/ROCm/aiter/pull/8558) `[CI] CI: stop building Python 3.10 Aiter test wheel` | infra,rocm | main | - |
| - | [#8559](https://github.com/ROCm/aiter/pull/8559) `[HIP] fea: gfx1250 Lamport AR + RMSNorm: split sends, preloaded arguments, faster reductions` | perf,rocm | main | - |
| - | [#8560](https://github.com/ROCm/aiter/pull/8560) `[HIP] [OPUS] [JIT] [Feature] Fused BF16 MQA logits + top-2048 for the DSA indexer on gfx950 (Lumen GLM-5.3 / K` | perf,rocm | main | - |
| - | [#8562](https://github.com/ROCm/aiter/pull/8562) `[Triton/Gluon] Reduce register pressure in causal varlen MHA backward on gfx950` | rocm | main | - |
| - | [#8565](https://github.com/ROCm/aiter/pull/8565) `[FlyDSL] [CI] [AOT_TO_C] Fix/flydsl aot key guards hgemm` | bug,infra,rocm | main | - |
| - | [#8566](https://github.com/ROCm/aiter/pull/8566) `[Fix][Perf] Guard underfilled MXFP8 compute tiles and tune K3 TP1 DSpark` | bug,perf,quant | main | - |
| - | [#8571](https://github.com/ROCm/aiter/issues/8571) `[CI]: C++ interface Test is broken on main ` | infra | ? | - |
| - | [#8574](https://github.com/ROCm/aiter/pull/8574) `[FlyDSL] [CI] fused all-reduce + Gemma RMSNorm: exact bf16 pull schedule (TP4 gfx950, H=6144)` | infra,perf,rocm | main | - |
| - | [#8582](https://github.com/ROCm/aiter/pull/8582) `[FlyDSL] [Perf] gfx950: persistent 4-wave MXFP8 GEMM kernel, tuner backend and MiniMax-M3.1 o_proj_full rows` | perf,quant,rocm | main | - |
| - | [#8587](https://github.com/ROCm/aiter/pull/8587) `[HIP] comms: general all_to_all (MXFP8 codes + e8m0 scales, registered buffers, graph-capturable) in the custo` | infra,quant,rocm | main | - |
| - | [#8598](https://github.com/ROCm/aiter/pull/8598) `[Config] [Perf] MiniMax-M3.1 TP4 lm_head BF16 (N50016 K6144) gfx950: exact-M rows for verify row counts and M ` | perf,rocm | main | - |
| - | [#8599](https://github.com/ROCm/aiter/pull/8599) `[Config] [Perf] MiniMax-M3.1 TP4 MXFP8 small-M rows (gfx950): N2304/N1536 K6144 and N6144 K768` | perf,quant,rocm | main | - |
| - | [#8600](https://github.com/ROCm/aiter/pull/8600) `[FlyDSL] Launch the planner, GDN, conv3d, FP8 attention and MegaMoE launchers through the AOT cache` | infra,perf,quant,rocm | main | - |
| P1 | [#8613](https://github.com/ROCm/aiter/issues/8613) `[HIP] `fused_qk_rmsnorm`: LDS race between rows when m >= 4096 (no barrier between two `block_reduce` calls)` | bug,perf,risk,rocm | ? | - |
| - | [#8620](https://github.com/ROCm/aiter/issues/8620) `[HIP] `rope_2d_fwd` / `rope_2d_bwd` with `reuse_freqs_front_part=True` rotate across the whole head and read/w` | rocm | ? | - |
| - | [#8621](https://github.com/ROCm/aiter/issues/8621) `[HIP] `fused_qk_rope_concat_and_cache_mla` GQA prefill: fp32 inputs leave half of every q_out row and kv cache` | perf,rocm | ? | - |
| - | [#8628](https://github.com/ROCm/aiter/pull/8628) `[Triton/Gluon] [gfx1250] MXFP8 GEMM with folded residual + RMS stats: early residual load, XCD-grouped N tiles` | quant,rocm | alizaidy/gfx1250-qwen-support | - |
| - | [#8629](https://github.com/ROCm/aiter/pull/8629) `[Gluon] [gfx1250] Router + shared-expert decode kernel: late count-out waits, routing chain on the first-start` | perf,rocm | alizaidy/gfx1250-qwen-support | - |
| - | [#8630](https://github.com/ROCm/aiter/pull/8630) `[Config] [gfx1250] Qwen3.6-35B-A3B grouped-MoE tiles for 9-32 and 257-512 rows` | rocm | alizaidy/gfx1250-qwen-support | - |
| - | [#8631](https://github.com/ROCm/aiter/pull/8631) `[FlyDSL] [gfx1250] Grouped MoE: stage 1 and stage 2 in one launch for small decode batches (opt-in AITER_MOE_F` | perf,rocm | alizaidy/gfx1250-qwen-support | - |
| - | [#8632](https://github.com/ROCm/aiter/pull/8632) `[Triton/Gluon] q_rope_mxfp4_quant: optional bf16/f16 weights output (weights_dtype)` | quant,rocm | main | - |
| - | [#8636](https://github.com/ROCm/aiter/pull/8636) `[FlyDSL] Fix issue 7967:mm_a8w8_mxscale_gfx950: support a K of 32 mod 64 (DeepSeek-V4.1 shared-expert down pro` | bug,quant,rocm | main | - |
| - | [#8655](https://github.com/ROCm/aiter/pull/8655) `[HIP] [Bugfix] MLA prefill: derive kv_lora_vec from the vector size` | rocm | main | - |
| - | [#8657](https://github.com/ROCm/aiter/pull/8657) `Dev/ms latent moe sp` |  | feat/ms_ep32_opt | - |
| - | [#8661](https://github.com/ROCm/aiter/pull/8661) `[MLA] mla_decode_fwd: has_partials=False skips the reduce launch for plans with no split rows` |  | main | - |
| - | [#8663](https://github.com/ROCm/aiter/pull/8663) `[HIP] Mega-MHC: mid256 finisher publishes from wave 4 while waves 4-7 normalize (after #8694)` | rocm | main | - |
| - | [#8669](https://github.com/ROCm/aiter/pull/8669) `[CK] [FlyDSL] [JIT] [MoE] Add a stage2 FP8 row table for AITER_FLYDSL_STAGE2_FP8=1` | quant,rocm | main | - |
| - | [#8670](https://github.com/ROCm/aiter/pull/8670) `[FlyDSL] [gfx1250] Run a4w4 grouped MoE as a8w4 on gfx1250-strict (A0 has no wmma-f4-insts)` | quant,rocm | main | - |
| - | [#8694](https://github.com/ROCm/aiter/pull/8694) `[HIP] [gfx950] Mega-MHC: post192/mid768 token ranges, faster split-K finish, fix lanes 48..63 packed-FP32 haza` | bug,perf,rocm | main | - |
| - | [#8699](https://github.com/ROCm/aiter/pull/8699) `[FlyDSL] MiniMax-M3 MXFP4 prefill MoE kernels for SP prefill` | perf,quant,rocm | main | - |
| - | [#8701](https://github.com/ROCm/aiter/pull/8701) `[Triton/Gluon] gemm_a16w32: configs that fit the LDS on Triton 3.9` | rocm | main | - |
| - | [#8702](https://github.com/ROCm/aiter/pull/8702) `[FlyDSL] AOT: prebuild the fused-quant entry of the batched mxscale GEMM` | perf,quant,rocm | main | - |
| - | [#8712](https://github.com/ROCm/aiter/pull/8712) `[Triton/Gluon] [Config] Change BLOCK_SIZE_K from 128 to 256` | bug,rocm | main | - |
| - | [#8713](https://github.com/ROCm/aiter/pull/8713) `[Triton/Gluon] Fix the fast_launch import in kda_gating` | bug,rocm | main | - |
| - | [#8724](https://github.com/ROCm/aiter/pull/8724) `[FlyDSL] [gfx1250] grouped MoE: read the live GPU, not GPU_ARCHS` | rocm | main | - |
| - | [#8733](https://github.com/ROCm/aiter/pull/8733) `[CI] Add XGMI check to 8-GPU visibility probe` | infra | main | - |
| - | [#8743](https://github.com/ROCm/aiter/pull/8743) `[k3-455-dev] MLA gfx1250 PS1: port ROCm/aiter#8736 (QH64 code objects, QH96/q5 row packing, row reducer, VGPR ` | rocm | k3-455-dev | - |
| - | [#8745](https://github.com/ROCm/aiter/pull/8745) `[k3-455-dev] MegaMoE: update ROCm/aiter#8189 to 1e974a93 (S1F tile_m 128 on EP5-8, K3 EP8 3072 split) + ROCm/a` | rocm | k3-455-dev | - |
| - | [#8748](https://github.com/ROCm/aiter/pull/8748) `[ASM] add 64 bit address pointer support for FMHA BWD HD256` |  | main | - |
| - | [#8790](https://github.com/ROCm/aiter/pull/8790) `[MoE] Refresh the legacy dispatch golden for #7611's intermediate_pad` |  | main | - |
| - | [#8795](https://github.com/ROCm/aiter/pull/8795) `bench: improve attn-res metrics and restore millisecond timing flags` | perf | attn_res_gfx1250_gluon_tdm | - |
| - | [#8806](https://github.com/ROCm/aiter/pull/8806) `[FlyDSL] [MoE] MegaMoEV2: fused large-input route at capacity 32768, rank as a kernel argument (stacked on #86` | perf,rocm | ghu/mega_a4w4_20261124 | - |
| - | [#8827](https://github.com/ROCm/aiter/pull/8827) `[dist] deferred MoE tail: a registered tail launch (GEMM2 in the all-reduce) and residual taps` |  | xiaobingsuper/m31-c4-gfx1250-opt | - |
| P1 | [#8832](https://github.com/ROCm/aiter/pull/8832) `[HIP] Fix cross-GPU flag polling in custom all-reduce` | bug,infra,rocm | main | - |
| - | [#8841](https://github.com/ROCm/aiter/pull/8841) `[FlyDSL] AOT build: replay the stages side by side within one worker budget` | infra,rocm | flydsl-aot-fork-pool-memory | - |

### aiter — Open / submitted (282 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| - | [#8329](https://github.com/ROCm/aiter/pull/8329) `[FlyDSL] [Perf] GDN fused prefill: parallel prep + serial state kernels` | perf,rocm | main | - |
| - | [#8335](https://github.com/ROCm/aiter/pull/8335) `[Config] Add tuned gfx950 BF16 GEMM configs for Qwen3-14B decode` | perf,rocm | main | - |
| - | [#8336](https://github.com/ROCm/aiter/pull/8336) `[HIP] Use type aliases for the vector types of mha_v4_quant's fp6 convert (#3)` | quant,rocm | main | - |
| - | [#8338](https://github.com/ROCm/aiter/pull/8338) `[HIP] Let several ctypes modules be linked into one library (#4)` | rocm | main | - |
| - | [#8340](https://github.com/ROCm/aiter/pull/8340) `[Config] [MoE] Retune Beam FP8 fused-MoE decode buckets for EP8 on gfx950` | perf,quant,rocm | main | - |
| - | [#8342](https://github.com/ROCm/aiter/issues/8342) `[CI] vLLM benchmark runner starts with ~114 GiB already allocated on cuda:0` | infra,nvidia,perf | ? | - |
| - | [#8343](https://github.com/ROCm/aiter/issues/8343) `[CI] Windows gfx1201 smoke: the runner's torch has no gfx1201 binary` | infra,rocm | ? | - |
| - | [#8345](https://github.com/ROCm/aiter/pull/8345) `[Misc] tuned_gemm: log an untuned a16w16 shape once, not once per M` | perf | main | - |
| - | [#8346](https://github.com/ROCm/aiter/pull/8346) `[Triton/Gluon] [Perf] Tune fused_silu_mul_fp8_per_tensor_static_quant on gfx950` | perf,quant,rocm | main | - |
| - | [#8347](https://github.com/ROCm/aiter/pull/8347) `[Triton/Gluon] [GFX12] Add a gfx1250 Gluon FP8 PTPC GEMM for gemm_a8w8 (Kimi-K3.1 in_proj)` | quant,rocm | main | - |
| - | [#8348](https://github.com/ROCm/aiter/pull/8348) `[Config] [gfx1250] Kimi-K3 latent-MoE BF16 GEMM rows for 256 CUs` | rocm | main | - |
| - | [#8349](https://github.com/ROCm/aiter/issues/8349) `[FlyDSL][gfx950] Define or make deterministic BF16 atomic split-K graph replay` | bug,rocm | ? | - |
| - | [#8350](https://github.com/ROCm/aiter/pull/8350) `[MoE] [Test] gfx942: clamped FP8 SiLU cases use the running backend's reference` | infra,quant,rocm | main | - |
| - | [#8358](https://github.com/ROCm/aiter/pull/8358) `[FlyDSL] MegaMoE small-M: DeepSeek-V4.1-Flash, any experts per rank / top-k, fused shared-expert slots` | perf,rocm | main | - |
| - | [#8360](https://github.com/ROCm/aiter/pull/8360) `[FlyDSL] [Perf] MegaMoE small-M: pipelined GEMM2, lower per-m-tile overhead, merged FP8 combine (stacked on #8` | perf,quant,rocm | main | - |
| - | [#8362](https://github.com/ROCm/aiter/pull/8362) `Opt gptoss120b long context attention` |  | main | - |
| - | [#8364](https://github.com/ROCm/aiter/pull/8364) `[FlyDSL] gfx1250 MoE A1 quant: emit the shared expert's MXFP8 input in the same pass` | quant,rocm | main | - |
| - | [#8365](https://github.com/ROCm/aiter/pull/8365) `[FlyDSL] gfx1250 PA decode: MXFP8 (E8M0 group-32) output for o_proj` | infra,quant,rocm | main | - |
| - | [#8371](https://github.com/ROCm/aiter/pull/8371) `[FlyDSL] [gfx1151] Add GDN prefill support` | rocm | main | - |
| - | [#8372](https://github.com/ROCm/aiter/pull/8372) `[Triton] [Config] Tune the gfx1151 conv2d configs` | perf,rocm | main | - |
| - | [#8374](https://github.com/ROCm/aiter/issues/8374) `[FlyDSL] test_flydsl_hgemm: bit-exact split-K checks are order-dependent with BF16 output` | rocm | ? | - |
| P1 | [#8379](https://github.com/ROCm/aiter/pull/8379) `[MoE] gfx942: fall back MXFP4 MoE activation to bf16 (no FP4 MFMA)` | quant,rocm | main | - |
| - | [#8382](https://github.com/ROCm/aiter/issues/8382) `[FlyDSL] [MoE] a8w4 stage-1 kernels `*_bnt0_gui_xcd4_fp8` give non-finite fused_moe output at T 8192 / 16384 (` | perf,rocm | ? | - |
| - | [#8383](https://github.com/ROCm/aiter/pull/8383) `[Config] [Perf] gfx942: MiniMax-M3.1-Flash TP2 tuned a8w8 block-scale + bf16 GEMM rows` | perf,quant,rocm | main | - |
| P1 | [#8385](https://github.com/ROCm/aiter/pull/8385) `[HIP] [MoE] topk_gating, topk_softmax: keep ids distinct when a row runs out of valid experts` | rocm | main | - |
| - | [#8386](https://github.com/ROCm/aiter/pull/8386) `[FlyDSL] [Test] pa_decode: cover four bugs the suite let through` | rocm | main | - |
| - | [#8387](https://github.com/ROCm/aiter/pull/8387) `[Docs] [Misc] Prevent hipBLASLt entries in shared tuning files` | perf,rocm | main | - |
| - | [#8389](https://github.com/ROCm/aiter/issues/8389) `[Feature] Support whole-row MLA metadata range replacement` |  | ? | - |
| - | [#8390](https://github.com/ROCm/aiter/pull/8390) `[Feature] Add whole-row MLA metadata range updates` |  | main | - |
| - | [#8392](https://github.com/ROCm/aiter/pull/8392) `[Misc] review-pr: Check new tuned workload input coverage` | perf | main | - |
| - | [#8396](https://github.com/ROCm/aiter/pull/8396) `[FlyDSL] perf(mega_moe): gfx1250 megakernel with s1f` | perf,rocm | main | - |
| - | [#8399](https://github.com/ROCm/aiter/issues/8399) `[Issue]: `_causal_conv1d_fwd_split_qkv_tile_kernel` never completes on gfx1250 A0 (hangs the GPU)` | bug,rocm | ? | - |
| - | [#8407](https://github.com/ROCm/aiter/pull/8407) `[ASM] [HIP] [Kernel] swiglu_limit in gfx950 FP8 asm 1-stage MoE kernels` | perf,quant,rocm | main | - |
| - | [#8408](https://github.com/ROCm/aiter/pull/8408) `[CK] [Bugfix] gemm_moe_tune: give FLAT asm candidates fused_moe's inputs` | perf | main | - |
| - | [#8409](https://github.com/ROCm/aiter/pull/8409) `[ASM] [HIP] [Kernel] swiglu_limit in gfx950 FP8-input ps_64x256 asm MoE` | perf,quant,rocm | main | - |
| - | [#8410](https://github.com/ROCm/aiter/pull/8410) `[CK] [Feature] gemm_moe_tune: tune the swiglu_limit asm 1-stage kernels` | perf | main | - |
| P1 | [#8411](https://github.com/ROCm/aiter/pull/8411) `[FlyDSL] [JIT] [MoE] [Perf] gfx942: skip a padded BF16 intermediate tail in the FlyDSL MoE` | perf,rocm | main | - |
| - | [#8412](https://github.com/ROCm/aiter/pull/8412) `[Triton/Gluon] [Bugfix] [gfx1250] a8w4 MoE: scatter the EP rows from registers` | rocm | main | - |
| - | [#8413](https://github.com/ROCm/aiter/pull/8413) `[Triton] [Config] Add gfx1150 mla_decode launch values (BF16 KV)` | rocm | main | - |
| - | [#8414](https://github.com/ROCm/aiter/pull/8414) `[Triton] [Config] Add a gfx1150 fav3_sage table` | rocm | main | - |
| P1 | [#8415](https://github.com/ROCm/aiter/pull/8415) `[HIP] Fix pa_v1 workspace region offsets for MTP` | bug,rocm | main | - |
| - | [#8416](https://github.com/ROCm/aiter/pull/8416) `[Triton/Gluon] [Perf] Add an optional out argument to the MHA forward` | infra,perf,rocm | main | - |
| - | [#8417](https://github.com/ROCm/aiter/pull/8417) `[Triton] FA dao_ai: fix varlen dropout without attn probs, allocate forward outputs once` | bug,rocm | main | - |
| - | [#8420](https://github.com/ROCm/aiter/issues/8420) `[Issue]: flash_attn_func(deterministic=True) returns a wrong dQ on gfx950 once the fp32 dq_accum buffer passes` | nvidia,rocm | ? | - |
| - | [#8421](https://github.com/ROCm/aiter/pull/8421) `[Triton] [Config] Tune the gfx1151 gemm_a8w8_blockscale configs` | perf,quant,rocm | main | - |
| - | [#8422](https://github.com/ROCm/aiter/pull/8422) `[FlyDSL] fp8_mqa_logits: caller-owned output` | rocm | main | - |
| - | [#8424](https://github.com/ROCm/aiter/pull/8424) `[Triton] [Bugfix] unified_attention: store zero for a kv_len 0 row in the segment reduce` | rocm | main | - |
| - | [#8426](https://github.com/ROCm/aiter/pull/8426) `[Triton] [Config] Tune the gfx1151 gemm_afp4wfp4 DEFAULT.json` | perf,rocm | main | - |
| - | [#8427](https://github.com/ROCm/aiter/pull/8427) `[HIP] [JIT] [Perf] gfx1250 custom AR: pushed two-shot AR + RMSNorm for 32-288 MiB` | perf,rocm | main | - |
| - | [#8428](https://github.com/ROCm/aiter/pull/8428) `[HIP] [Perf] gfx1250 ar2s: MXFP8 output and sequence-parallel residual ops` | perf,quant,rocm | main | - |
| - | [#8431](https://github.com/ROCm/aiter/pull/8431) `[HIP] [FlyDSL] [JIT] [Perf] gfx1250 MoE router GEMM + top-k in one launch: aiter.router_topk_gating` | perf,rocm | main | - |
| - | [#8432](https://github.com/ROCm/aiter/pull/8432) `[FlyDSL] [Perf] gfx1250 fused decode QKV chain: MXFP8 GEMM + q/k norm + RoPE + NVFP4 K/V and index insert` | perf,quant,rocm | main | - |
| - | [#8440](https://github.com/ROCm/aiter/pull/8440) `[Triton] [Config] Add gfx1151 mla_decode launch values (BF16 KV)` | rocm | main | - |
| - | [#8442](https://github.com/ROCm/aiter/pull/8442) `[Triton] [Config] Add a gfx1151 fav3_sage table` | rocm | main | - |
| P1 | [#8444](https://github.com/ROCm/aiter/pull/8444) `[HIP] Add a mesh-lending all-reduce: SDMA transport over the xGMI links of the GPUs outside a TP group` | rocm | main | - |
| - | [#8446](https://github.com/ROCm/aiter/pull/8446) `[Triton] Add fused_indexed_gated_residual_layernorm_adaln for DiT blocks, with a gfx1151 config` | perf,rocm | main | - |
| P1 | [#8447](https://github.com/ROCm/aiter/pull/8447) `[Triton/Gluon] [Perf] Do not specialize the MHA forward on batch size` | infra,perf,rocm | main | - |
| - | [#8453](https://github.com/ROCm/aiter/pull/8453) `[FlyDSL] [MegaMoE] Tune DeepSeek-V4.1-Flash EP8 at 49 experts per rank (EPLB replicas)` | perf,rocm | main | - |
| - | [#8454](https://github.com/ROCm/aiter/pull/8454) `[Triton/Gluon] [Amnaro][AMD][MI300X][DS V4.1 Flash] moe_gemm_a16w4: read the gfx942 mono tile-major expert lay` | infra,quant,rocm | main | - |
| - | [#8455](https://github.com/ROCm/aiter/pull/8455) `[HIP] [Perf] gfx1250 ar2s: MoE-front mode for the sequence-parallel residual (owner-row MXFP8 / MXFP4 MoE inpu` | perf,quant,rocm | main | - |
| - | [#8456](https://github.com/ROCm/aiter/pull/8456) `[HIP] [Perf] gfx1250 TP4 one-shot decode AR + RMSNorm (+ MXFP8) for 1-256 rows` | perf,quant,rocm | main | - |
| - | [#8457](https://github.com/ROCm/aiter/pull/8457) `[FlyDSL] [Perf] gfx1250 MoE: defer the decode gather-reduce into the k5 all-reduce + RMSNorm` | perf,rocm | main | - |
| - | [#8458](https://github.com/ROCm/aiter/pull/8458) `[FlyDSL] [Feature] gfx1250 prefill index block scores over an NVFP4 key cache` | perf,quant,rocm | main | - |
| - | [#8459](https://github.com/ROCm/aiter/pull/8459) `[FlyDSL] [Perf] gfx1250 NVFP4 sparse prefill attention with K/V reuse across query tokens` | perf,quant,rocm | main | - |
| - | [#8461](https://github.com/ROCm/aiter/pull/8461) `[FlyDSL] [Perf] gfx1250 MoE: router writes MXFP4 token rows, GEMM1 gathers them (no decode A1 route/quant laun` | perf,quant,rocm | main | - |
| - | [#8462](https://github.com/ROCm/aiter/pull/8462) `[FlyDSL] [Perf] gfx1250 NVFP4 sparse decode: plan-free launches, wave groups and XCD-local rows for the fused ` | perf,quant,rocm | main | - |
| - | [#8464](https://github.com/ROCm/aiter/pull/8464) `[OPUS] Define Latent MoE grouped-GEMM backward for Kimi-K3/K3.1` |  | main | - |
| - | [#8465](https://github.com/ROCm/aiter/pull/8465) `[FlyDSL] [Perf] MiniMax-M3 prefill scorer and sparse attention: per-forward launch plans` | perf,rocm | main | - |
| - | [#8468](https://github.com/ROCm/aiter/pull/8468) `Feat/ms ep32 opt` |  | main | - |
| - | [#8471](https://github.com/ROCm/aiter/pull/8471) `[Triton/Gluon] [Bugfix] gfx1250 moe_gemm_a8w4: size GFX1250_SCALE weight-scale descriptors to whole stripes an` | quant,rocm | main | - |
| - | [#8474](https://github.com/ROCm/aiter/pull/8474) `[CI] [Bugfix] Fix A4W4 mutation schemas under torch.compile` | bug,infra,quant | main | - |
| P0 | [#8475](https://github.com/ROCm/aiter/pull/8475) `[Fix] skinny_gemm: make strided input contiguous before skinny kernels` | bug,perf | main | - |
| - | [#8477](https://github.com/ROCm/aiter/pull/8477) `[WIP] Add SiTU-and-mul backward for Kimi-K3/K3.1` |  | main | - |
| - | [#8478](https://github.com/ROCm/aiter/pull/8478) `[Triton/Gluon] unified_attention: architecture-neutral Gluon gate pre…` | rocm | main | - |
| - | [#8483](https://github.com/ROCm/aiter/pull/8483) `[FlyDSL] MegaMoE gfx1250 S1F: fix the stage-1 plan's LDS overflow on large arenas (hipErrorInvalidValue) and r` | bug,perf,risk,rocm | main | - |
| - | [#8498](https://github.com/ROCm/aiter/pull/8498) `[CK] [FlyDSL] INT8 4-wave GEMM: fused bias, Q/K prep epilogue, persistent multi-role mode and GemmHooks` | perf,quant,rocm | main | - |
| - | [#8499](https://github.com/ROCm/aiter/pull/8499) `[FlyDSL] gfx950 4-wave MXFP6 (A6W6) GEMM: gemm_a6w6's default and a GemmHooks host` | quant,rocm | ksikiric/int8-4wave-fused-epilogues | - |
| - | [#8500](https://github.com/ROCm/aiter/pull/8500) `[FlyDSL] Pre-attention monokernel: fused Q/K/V projection, Q/K prep, quantization and Ulysses all-to-all in on` | perf,quant,rocm | ksikiric/flydsl-a6w6-gemm | - |
| - | [#8501](https://github.com/ROCm/aiter/pull/8501) `[HIP] [OPUS] [JIT] Add gfx950 bf16 grouped gemm (m_grouped / k_grouped)` | rocm | main | - |
| - | [#8502](https://github.com/ROCm/aiter/pull/8502) `[HIP] [OPUS] Add gfx950 blockscale grouped gemm (m_grouped / k_grouped)` | quant,rocm | main | - |
| P1 | [#8503](https://github.com/ROCm/aiter/pull/8503) `[Triton/Gluon] [Perf] unified_attention: 128-row query blocks for gfx950 head-256 short prefills over long con` | perf,rocm | main | - |
| - | [#8505](https://github.com/ROCm/aiter/pull/8505) `[Triton/Gluon] [gfx1250] Batched mxfp8 GEMM: fused fp8 output for DeepSeek-V4 wo_a` | perf,quant,rocm | eky/gluon-mxfp8-batched-gfx1250 | - |
| - | [#8506](https://github.com/ROCm/aiter/pull/8506) `[FlyDSL] gfx1250: Qwen3.8 decode fusions: route+psum for up to 1024 experts and hyper-connection SiLU + up + g` | perf,rocm | main | - |
| P1 | [#8509](https://github.com/ROCm/aiter/pull/8509) `[FlyDSL] Lamport quick-allreduce` | rocm | main | - |
| - | [#8511](https://github.com/ROCm/aiter/pull/8511) `test(mha): deterministic dQ at long seqlen with batch = nhead = 1 (depends on rocm-libraries#16563)` | rocm | main | - |
| P0 | [#8512](https://github.com/ROCm/aiter/pull/8512) `[FlyDSL] Count tile2_pad in the stage-1 XCD remap grid` | rocm | main | - |
| - | [#8513](https://github.com/ROCm/aiter/pull/8513) `[Triton/Gluon] Optimize GFX1250 MLA Decode` | perf,rocm | main | - |
| - | [#8514](https://github.com/ROCm/aiter/pull/8514) `[HIP] [CI] [IQ2R] IQ2R-v2 for GLM-5.3: 512/1,024-entry codebooks, shared expert fused as MXFP8, LDLQ recipe` | infra,perf,quant,rocm | main | - |
| - | [#8515](https://github.com/ROCm/aiter/pull/8515) `[Triton/Gluon] Add config-driven Triton A16W16 MoE backend and initial gfx1201 large-M configs` | rocm | main | - |
| P1 | [#8520](https://github.com/ROCm/aiter/issues/8520) `[Triton/Gluon] gfx950 fp8_mqa_logits: 16-head calls with a KV split return wrong logits on Triton 3.7.0` | rocm | ? | - |
| - | [#8521](https://github.com/ROCm/aiter/issues/8521) `[Triton/Gluon] gfx950 unified_attention: short bf16 head-256 queries over cached keys abort the process on Tri` | rocm | ? | - |
| - | [#8522](https://github.com/ROCm/aiter/pull/8522) `[Triton/Gluon] [Perf] fp8_mqa_logits: split under-filled gfx950 calls down to 2048 keys` | perf,rocm | main | - |
| - | [#8523](https://github.com/ROCm/aiter/issues/8523) `hipb_mm bpreshuffle FP8 GEMM returns NaN or wrong results at K % 64 == 32 on gfx942` | bug,quant,risk,rocm | ? | - |
| - | [#8530](https://github.com/ROCm/aiter/pull/8530) `[FlyDSL] [MI300X] MegaMoEGfx942: EP8 a8w4 / a8w8 MegaMoE for gfx942` | quant,rocm | main | - |
| - | [#8533](https://github.com/ROCm/aiter/issues/8533) `[Issue]: test_gemm_a16wfp4 (256, 106496, 16384) intermittently never finishes on gfx1250 and holds the GPU` | rocm | ? | - |
| - | [#8535](https://github.com/ROCm/aiter/pull/8535) `[Config] [Perf] Add DeepSeek-V4.1-Flash EP2/EP4 fused-MoE rows for gfx950` | perf,rocm | main | - |
| - | [#8536](https://github.com/ROCm/aiter/pull/8536) `[FlyDSL] [gfx1250-strict] Fix grouped FP4 MoE WMMA on A0` | bug,quant,rocm | main | - |
| - | [#8538](https://github.com/ROCm/aiter/pull/8538) `[Triton/Gluon] [gfx1250] KDA gating: take an FP16 or BF16 state pool` | rocm | main | - |
| - | [#8539](https://github.com/ROCm/aiter/issues/8539) `[Issue]: gfx1250 a8w4 grouped MoE on 256x256x256 TDM tiles: wrong results, out-of-resources, or a hang` | bug,rocm | ? | - |
| - | [#8541](https://github.com/ROCm/aiter/pull/8541) `[CK] [Bugfix] Make a8w8 blockscale split-K deterministic` | quant | main | - |
| - | [#8542](https://github.com/ROCm/aiter/pull/8542) `[FlyDSL] gfx1250 mha bwd: hdim 128 FlyDSL backward (opt-in)` | rocm | main | - |
| - | [#8543](https://github.com/ROCm/aiter/pull/8543) `[Triton/Gluon] [gfx1250] ReplaySSM KDA: take an FP16 or BF16 checkpoint` | rocm | feat/gfx1250-replayssm-kda-verify | - |
| - | [#8544](https://github.com/ROCm/aiter/pull/8544) `mega_moe bench: fix mixed DPX/SPX weights, bf16 ref cache` | bug,perf | main | - |
| - | [#8545](https://github.com/ROCm/aiter/pull/8545) `[Triton/Gluon] [Bugfix] Fix VarCtx paged MQA grid for batches beyond one CU wave` | bug,rocm | main | - |
| - | [#8546](https://github.com/ROCm/aiter/issues/8546) `[Aiter Test] Low-confidence culprit candidate fb0b937e35: [CK] [CI] [JIT] [Tuning] Per-candidate faults, selec` | infra,perf,rocm | ? | - |
| - | [#8549](https://github.com/ROCm/aiter/pull/8549) `[Triton/Gluon] ​ Add gfx1151 GDN decode tuning configs` | perf,rocm | main | - |
| - | [#8557](https://github.com/ROCm/aiter/pull/8557) `[Config] [Perf] Tune eight Kimi K3 TP1 dense E8M0 GEMM rows on gfx1250` | perf,quant,rocm | main | - |
| - | [#8561](https://github.com/ROCm/aiter/pull/8561) `[Config] [Perf] Tune Kimi K3 TP1 f_b E8M0 GEMM on gfx1250` | perf,quant,rocm | main | - |
| - | [#8563](https://github.com/ROCm/aiter/pull/8563) `[HIP] [JIT] hipb_w4a16: tuned kernel table for known W4A16 layers` | perf,quant,rocm | main | - |
| P0 | [#8564](https://github.com/ROCm/aiter/pull/8564) `[ASM] [Bugfix] Scale softmax P before the FP8 cast in gfx942 MLA decode kernels` | infra,perf,quant,rocm | main | - |
| - | [#8568](https://github.com/ROCm/aiter/pull/8568) `[FlyDSL] pa_decode: cascade (shared-prefix) decode attention mode` | rocm | main | - |
| - | [#8569](https://github.com/ROCm/aiter/pull/8569) `[FlyDSL] pa_decode: GPU grouping planner for cascade decode` | rocm | main | - |
| - | [#8570](https://github.com/ROCm/aiter/pull/8570) `[Triton/Gluon] [FlyDSL] Add gfx942 QSA indexer with full and prepared APIs` | infra,rocm | main | - |
| - | [#8572](https://github.com/ROCm/aiter/pull/8572) `[Triton/Gluon] Add gfx1151 3D-tiled wave32 na3d_flash forward kernel and tuning configs` | perf,rocm | main | - |
| - | [#8579](https://github.com/ROCm/aiter/pull/8579) `[Config] [FlyDSL] [gfx1250] Kimi-K3 TP1 decode mx128 rows (on #8246)` | rocm | gfx1250/k3-flydsl-fp8-gemm | - |
| - | [#8585](https://github.com/ROCm/aiter/issues/8585) `[tuner] MXMOE coupled tuner never proposes a GEMM2 whose tile_m differs from the GEMM1 block_m` | perf | ? | - |
| - | [#8586](https://github.com/ROCm/aiter/pull/8586) `[FlyDSL] [gfx1250] Kimi-K3 TP1 decode: mxfp8_128 rows for every M bucket up to 1024, cluster_m 3/5 candidates` | quant,rocm | gfx1250/k3-flydsl-fp8-gemm | - |
| - | [#8589](https://github.com/ROCm/aiter/pull/8589) `[HIP] [FlyDSL] [CI] [MoE] MXMOE GEMM1 _bf16q: round to bf16 before the fused MXFP4 quant, as the two-stage pat` | infra,perf,quant,rocm | main | - |
| - | [#8590](https://github.com/ROCm/aiter/pull/8590) `[Config] MiniMax-M3 / M3.1 TP1: MXFP4 MoE prefill rows (128 experts, top-4, inter 3072)` | quant | Jasen/m31-pp-mxmoe-bf16q | - |
| - | [#8591](https://github.com/ROCm/aiter/pull/8591) `[HIP] [JIT] MiniMax-M3.1 TP1: qknorm_v3, the q/k/index norm, RoPE and FP8 KV / index-cache write in one kernel` | perf,quant,rocm | main | - |
| - | [#8592](https://github.com/ROCm/aiter/pull/8592) `[HIP] [JIT] [Perf] MiniMax-M3.1 TP1: add+RMSNorm with MXFP8/MXFP4 epilogues and an MXFP8 activation quant` | perf,quant,rocm | Jasen/m31-pp-mxfp8-8wave-psc-rows | - |
| - | [#8593](https://github.com/ROCm/aiter/pull/8593) `[HIP] [JIT] [Perf] [MoE] MiniMax-M3.1 TP1: ragged-tile MXFP4 GEMM2 writing per-route bf16 rows` | perf,quant,rocm | Jasen/m31-pp-tp1-norm-mx | - |
| - | [#8594](https://github.com/ROCm/aiter/pull/8594) `[HIP] [JIT] MiniMax-M3 TP1: token-tiled FP8 sparse prefill attention` | quant,rocm | main | - |
| - | [#8595](https://github.com/ROCm/aiter/pull/8595) `[HIP] [JIT] MiniMax-M3 TP1: fused FP8 index block scorer with a per-chunk top-16` | perf,quant,rocm | main | - |
| - | [#8601](https://github.com/ROCm/aiter/pull/8601) `[Config] [gfx1250] Kimi-K3 TP1 prefill: mxfp8_128 rows at M 2048-16384 (stacked on #8586)` | quant,rocm | zejun/k3-tp1-decode-gemm-rows | - |
| - | [#8602](https://github.com/ROCm/aiter/pull/8602) `[Config] MiniMax-M3.1 TP1: MXFP8 linear rows (8-wave, mxpsh and bmm) in the MiniMax-M3 table` | quant | main | - |
| - | [#8603](https://github.com/ROCm/aiter/issues/8603) `Multi-arch AITER build (gfx942;gfx950;gfx1250) fails to compile with CK enabled` | infra,rocm | ? | - |
| - | [#8605](https://github.com/ROCm/aiter/pull/8605) `[RDNA] Port vLLM's ROCM_RDNA_ATTN attention kernels to aiter` | perf,rocm | main | - |
| - | [#8608](https://github.com/ROCm/aiter/pull/8608) `[FlyDSL] Add a W4A16 MoE for gfx115x (RDNA3.5)` | quant,rocm | main | - |
| P1 | [#8609](https://github.com/ROCm/aiter/pull/8609) `[CK] [Perf] Deterministic slice-K a8w8 blockscale kernels for small-M gfx950 rows` | perf,quant,rocm | main | - |
| - | [#8614](https://github.com/ROCm/aiter/issues/8614) `[HIP] `fused_qk_norm_rope_cache_quant_shuffle` / `minimax_qk_norm_rope`: NeoX partial RoPE rotates the wrong p` | perf,quant,rocm | ? | - |
| - | [#8616](https://github.com/ROCm/aiter/issues/8616) `[Triton/Gluon] MHA (default implementation) runs window_size=(0, -1) as full attention` | rocm | ? | - |
| - | [#8617](https://github.com/ROCm/aiter/issues/8617) `[Triton/Gluon] fused add + rmsnorm / layernorm read and write the residual with the row stride of x` | perf,rocm | ? | - |
| - | [#8618](https://github.com/ROCm/aiter/issues/8618) `[Triton/Gluon] softmax, rms_norm and layer_norm give wrong results for inputs with a column stride other than ` | rocm | ? | - |
| - | [#8619](https://github.com/ROCm/aiter/pull/8619) `[Triton/Gluon] Implementing depthwise conv on Triton conv2d` | rocm | main | - |
| P0 | [#8622](https://github.com/ROCm/aiter/pull/8622) `[Config] [Perf] Add gfx942 a8w8_bpreshuffle CK tunings for Llama-3.1-8B-FP8 (TP=1)` | perf,quant,rocm | main | - |
| P0 | [#8624](https://github.com/ROCm/aiter/pull/8624) `[FlyDSL] [Bugfix] [gfx950] Fix LDS races in the A16W16 GEMM HTI kernel` | bug,perf,rocm | main | - |
| - | [#8626](https://github.com/ROCm/aiter/pull/8626) `[Config] [Perf] Add Kimi K3 PTPC M128 tuning for gfx1250` | perf,rocm | main | - |
| - | [#8627](https://github.com/ROCm/aiter/pull/8627) `[Triton/Gluon] bench_unified_attention: -max_sk for a CUDA-graph max_seqlen_k bound` | nvidia,perf,rocm | main | - |
| - | [#8634](https://github.com/ROCm/aiter/pull/8634) `[Config] [gfx1250] Kimi-K3 TP1 decode: BF16 MoE router and latent GEMM rows for every M bucket up to 1024` | rocm | main | - |
| - | [#8635](https://github.com/ROCm/aiter/pull/8635) `[Perf] Integrate Kimi K3 TP1 GEMM tuning and dependencies on k3-455-dev` | perf | k3-455-dev | - |
| - | [#8639](https://github.com/ROCm/aiter/pull/8639) `[Triton/Gluon] [Attention] Deterministic sink gradient in the onekernel backward` | rocm | main | - |
| - | [#8640](https://github.com/ROCm/aiter/pull/8640) `[HIP] [JIT] [Perf] [MoE] MiniMax-M3.1 TP1: 8-wave ragged-tile GEMM2 (moe_g2_w8)` | perf,rocm | Jasen/m31-pp-moe-g2-ragged | - |
| - | [#8641](https://github.com/ROCm/aiter/pull/8641) `[FlyDSL] [MoE] [Config] MXMOE GEMM1 _ks2_ad1_ps for MiniMax-M3.1 TP1 prefill: deeper K pipeline, padding skipp` | rocm | Jasen/m31-pp-m31-tp1-moe-rows | - |
| - | [#8642](https://github.com/ROCm/aiter/pull/8642) `[FlyDSL] mxfp8 8-wave GEMM: SwiGLU-OAI + MXFP8 (w4) epilogue for gate_up` | quant,rocm | Jasen/m31-pp-mxfp8-8wave-psc-rows | - |
| - | [#8643](https://github.com/ROCm/aiter/pull/8643) `[HIP] [JIT] [Perf] [MoE] MiniMax-M3.1 TP1: one-launch MoE sort with moe_g2_w8's tile list, taken as a presort` | perf,rocm | Jasen/m31-pp2-moe-g2-w8 | - |
| - | [#8644](https://github.com/ROCm/aiter/pull/8644) `[HIP] [JIT] [Perf] MiniMax-M3 TP1 token-tiled sparse prefill: one persistent workgroup a CU` | perf,rocm | Jasen/m31-pp-tt16-op | - |
| - | [#8645](https://github.com/ROCm/aiter/pull/8645) `[Config] MiniMax-M3 router GEMM: fp32-accumulating 4096 and 8192 rows that give the 16384-row logits` |  | main | - |
| - | [#8646](https://github.com/ROCm/aiter/pull/8646) `[HIP] [OPUS] [JIT] [Feature] MoE token permute/unpermute, forward and backward (GLM-5.3)` | rocm | main | - |
| - | [#8649](https://github.com/ROCm/aiter/pull/8649) `[HIP] [Bugfix] qk norm rope: find the NeoX partner lane by offset, not XOR` | rocm | main | - |
| - | [#8650](https://github.com/ROCm/aiter/pull/8650) `[FlyDSL] [Perf] Add DeepSeek-V4.1-Flash TP4 A8W4 MoE rows for 512-8192 tokens with the XCD-remap stage 1 on gf` | perf,rocm | main | - |
| - | [#8654](https://github.com/ROCm/aiter/pull/8654) `[Triton/Gluon] Enable moe_gemm_a16w4 on software-emulated FP4 archs with gfx1151 configs` | quant,rocm | main | - |
| P1 | [#8656](https://github.com/ROCm/aiter/pull/8656) `[HIP] [quant] per_group_quant_hip: allocate the padded MX-shuffled e8m0 scale (fixes out-of-bounds scale write` | quant,rocm | main | - |
| - | [#8658](https://github.com/ROCm/aiter/pull/8658) `[FlyDSL] [MoE] [Perf] DeepSeek-V4.1-Flash TP4 A8W4: stage 1 -> stage 2 in one launch for verify steps up to 51` | perf,quant,rocm | main | - |
| - | [#8659](https://github.com/ROCm/aiter/pull/8659) `[Triton/Gluon] [Bugfix] MHA: treat window_size=(0, -1) as a window of zero` | rocm | main | - |
| - | [#8660](https://github.com/ROCm/aiter/pull/8660) `[Triton/Gluon] [Bugfix] Fused add + rmsnorm/layernorm: pass the residual row strides` | perf,rocm | main | - |
| - | [#8662](https://github.com/ROCm/aiter/pull/8662) `[Triton/Gluon] [Bugfix] softmax, rms_norm, layer_norm: copy inputs whose column stride is not 1` | rocm | main | - |
| - | [#8666](https://github.com/ROCm/aiter/pull/8666) `[HIP] fmha_v3_bwd: accept rng_state=None without dropout` | rocm | main | - |
| - | [#8667](https://github.com/ROCm/aiter/pull/8667) `[FlyDSL] [gfx1250] MegaMoE: split cross-rank sync out of the compact plan kernel` | perf,rocm | main | - |
| - | [#8668](https://github.com/ROCm/aiter/pull/8668) `[FlyDSL] [Perf] Add a small-M FP8 blockscale GEMM decode kernel` | perf,quant,rocm | main | - |
| - | [#8672](https://github.com/ROCm/aiter/pull/8672) `[Config] Tune seven gfx1250 K3 TP1 DSpark rows` | perf,rocm | main | - |
| - | [#8673](https://github.com/ROCm/aiter/pull/8673) `[FlyDSL] [Feature] [Perf] Fused MoE routing (sqrt-softplus top-k + sort + MXFP8 quant) for DeepSeek-V4.1-Flash` | perf,quant,rocm | main | - |
| - | [#8674](https://github.com/ROCm/aiter/pull/8674) `[Fix] Add gfx1250 K3 lm_head M128 tuning with strict TDM fallback` | bug,perf,rocm | main | - |
| - | [#8677](https://github.com/ROCm/aiter/pull/8677) `[Config] Add three gfx1250 K3 DSpark prefill and decode tuning rows` | perf,rocm | main | - |
| - | [#8681](https://github.com/ROCm/aiter/pull/8681) `[Triton/Gluon] fused_indexed_gated_residual: reject overlapping output rows` | perf,rocm | main | - |
| P0 | [#8682](https://github.com/ROCm/aiter/pull/8682) `[ASM] Fix Q/KV LDS race in gfx950 FP8 QH32 qseqlen4 persistent MLA decode` | bug,quant,risk,rocm | main | - |
| - | [#8683](https://github.com/ROCm/aiter/pull/8683) `[Triton/Gluon] Sol-Attn: hd256 pooled K/V packing, value tilt and Jensen cap` | rocm | main | - |
| - | [#8684](https://github.com/ROCm/aiter/pull/8684) `[ASM] [HIP] MHA v4: hd256 block-sparse and Sol-Attn on gfx950` | rocm | nsakkine/sol-attn-triton-hdim_256 | - |
| - | [#8686](https://github.com/ROCm/aiter/issues/8686) `[CI] Triton shards almost never run on main; two MI35X GEMM tests are failing unnoticed` | infra,rocm | ? | - |
| - | [#8687](https://github.com/ROCm/aiter/pull/8687) `[Config] [Tuning] Kimi-K3.1: bf16 GEMM rows for the folded DSA decode…` | perf | main | - |
| - | [#8688](https://github.com/ROCm/aiter/pull/8688) `[JIT] [Bugfix] Exclude native builds from mp_tuner execution timeouts` | perf | main | - |
| - | [#8690](https://github.com/ROCm/aiter/pull/8690) `[FlyDSL] [Perf] gfx1250 TP4 decode: o_proj + all-reduce + residual + RMSNorm in one launch` | perf,rocm | main | - |
| - | [#8695](https://github.com/ROCm/aiter/pull/8695) `[FlyDSL] [Perf] gfx1250 decode MoE GEMM1: wave-level route, split-K and m-major tiles (+ M3.1 token-8 row)` | perf,rocm | main | - |
| - | [#8697](https://github.com/ROCm/aiter/pull/8697) `[Bugfix] Fix fp8 kv_cache comparisons in MLA kernel tests` | bug,perf,quant | main | - |
| - | [#8698](https://github.com/ROCm/aiter/pull/8698) `[Triton/Gluon] Dynamic per-token FP8 outputs for the DiT AdaLN, gated AdaLN and SiLU-and-mul fusions` | perf,quant,rocm | main | - |
| - | [#8700](https://github.com/ROCm/aiter/pull/8700) `[Perf][gfx942] Route MI300X/MI325X decode top-k to the FlyDSL multi-block kernel from 20,001 columns` | perf,rocm | main | - |
| - | [#8703](https://github.com/ROCm/aiter/pull/8703) `[Config] [Perf] Tune gfx1250 Kimi K3 TP1 q_b at M3072` | perf,rocm | main | - |
| - | [#8705](https://github.com/ROCm/aiter/pull/8705) `[Config] [Perf] Tune gfx1250 Kimi K3 TP1 DSpark q_b at M192` | perf,rocm | main | - |
| - | [#8706](https://github.com/ROCm/aiter/pull/8706) `[Config] [Perf] Tune gfx1250 Kimi K3 TP1 DSpark gate_up at M96` | perf,rocm | main | - |
| P1 | [#8707](https://github.com/ROCm/aiter/pull/8707) `[HIP] [JIT] [Perf] Fuse MoE route sort and MXFP8 activation quant into one kernel` | perf,quant,rocm | main | - |
| - | [#8709](https://github.com/ROCm/aiter/pull/8709) `[Config] [Perf] Tune gfx1250 Kimi K3 TP1 DSpark o_proj at M96` | perf,rocm | main | - |
| - | [#8710](https://github.com/ROCm/aiter/pull/8710) `[Config] [Perf] Tune gfx1250 Kimi K3 TP1 DSpark down at M96` | perf,rocm | main | - |
| - | [#8711](https://github.com/ROCm/aiter/pull/8711) `[Config] [Perf] Tune gfx1250 Kimi K3 TP1 DSpark down at M192` | perf,rocm | main | - |
| - | [#8714](https://github.com/ROCm/aiter/pull/8714) `[HIP] [JIT] [Build] [gfx1201] FP8 per-token GEMM with a preshuffled weight` | infra,quant,rocm | main | - |
| - | [#8715](https://github.com/ROCm/aiter/issues/8715) `[gfx950][MLA] Persistent bf16 decode with 128 heads and qlen 2 gives wrong output with the v1_0 planner` | risk,rocm | ? | - |
| - | [#8717](https://github.com/ROCm/aiter/pull/8717) `[Triton/Gluon] bench_fused_indexed_gated_residual: time the eager-rounded path` | perf,rocm | main | - |
| - | [#8723](https://github.com/ROCm/aiter/pull/8723) `[Config] perf(gfx1250): tune DSV4.1-Flash mono-TP4 grouped MoE decode tiles (tokens 1-16, inter_dim 640)` | perf,rocm | main | - |
| - | [#8725](https://github.com/ROCm/aiter/pull/8725) `[Config] Add gfx942 DSV4.1 Flash BF16 and FP8 bpreshuffle tuned GEMM configs` | perf,quant,rocm | main | - |
| - | [#8726](https://github.com/ROCm/aiter/pull/8726) `[FlyDSL] [MI350X] causal conv1d backward support for Kimi-K3` | rocm | main | - |
| - | [#8727](https://github.com/ROCm/aiter/pull/8727) `[Triton/Gluon] [Bugfix] Fix zero outputs of RMSNorm forward on gfx1201 for 16384 < N <= 32768` | bug,rocm | main | - |
| - | [#8728](https://github.com/ROCm/aiter/pull/8728) `[FlyDSL] [GFX1250] [MoE] IOD-local MoE weight placement and DSv4.1 EP4 grouped MoE retune` | infra,perf,rocm | main | - |
| - | [#8729](https://github.com/ROCm/aiter/pull/8729) `[FlyDSL] [Perf] Consolidate Kimi K3 TP1 GEMM tuning on gfx1250` | perf,rocm | main | - |
| - | [#8732](https://github.com/ROCm/aiter/pull/8732) `[FlyDSL] gfx11 flash attention: varlen forward and ViT qkv + RoPE + attention, stacked on #6669` | rocm | amd/dev/klin/flydsl-gfx11-fmha | - |
| - | [#8734](https://github.com/ROCm/aiter/issues/8734) `[MegaMoE gfx1250] MoRI dispatch gives wrong output for LOCAL_REPLICA fused shared experts` | perf,risk,rocm | ? | - |
| - | [#8736](https://github.com/ROCm/aiter/pull/8736) `[ASM] [HIP] [FlyDSL] Optimize gfx1250 PS1 FP8 MLA decode for Kimi-K3 target and draft workloads` | perf,quant,rocm | main | - |
| - | [#8738](https://github.com/ROCm/aiter/issues/8738) `[ASM] [gfx942] Rebuild mhc_seam residual_out with RNE (the ATOM DeepSeek-V4.1 path)` | rocm | ? | - |
| - | [#8739](https://github.com/ROCm/aiter/pull/8739) `[FlyDSL] [gfx950] Kimi-K3 KDA fused layer backward` | perf,rocm | main | - |
| - | [#8740](https://github.com/ROCm/aiter/pull/8740) `[Triton/Gluon] [HIP] [FlyDSL] [gfx950] Kimi-K3 KDA chunk backward (96 heads)` | rocm | main | - |
| - | [#8741](https://github.com/ROCm/aiter/pull/8741) `[FlyDSL] [gfx950] Kimi-K3 KDA gated RMSNorm backward` | rocm | main | - |
| - | [#8742](https://github.com/ROCm/aiter/pull/8742) `[FlyDSL] MoE stage 1: rotate the SwiGLU output before the fused quant` | perf,quant,rocm | main | - |
| - | [#8744](https://github.com/ROCm/aiter/pull/8744) `[Triton/Gluon] [HIP] [FlyDSL] [gfx950] KDA chunk forward for Kimi-K3` | rocm | cursor/kimi-k3-kda-chunk-bwd-7e9c | - |
| - | [#8754](https://github.com/ROCm/aiter/pull/8754) `[WIP] KDA projection GEMM epilogues: split-K/HTI epilogues, K tails, in-kernel gate-bwd sums, Kimi-K3/K3.1 tun` | perf | cursor/kda-fused-layer-bwd-8350 | - |
| - | [#8755](https://github.com/ROCm/aiter/pull/8755) `[KDA] Recurrence-level KDA API with chunkwise CP and a Megatron kda_backend adapter` |  | cursor/kimi-k3-kda-chunk-fwd-flydsl-4a4b | - |
| - | [#8756](https://github.com/ROCm/aiter/pull/8756) `[FlyDSL] Block-FP8 MoE ping-pong kernels as a fused_moe backend: GLM-5.3-Flash prefill on gfx950` | perf,quant,rocm | main | - |
| - | [#8757](https://github.com/ROCm/aiter/pull/8757) `KDA layer: gemm_precision="mxfp8" (Megatron-LM / TE MXFP8 recipe on every projection GEMM) + TE scale mode for` | quant | cursor/kda-fused-layer-bwd-8350 | - |
| - | [#8760](https://github.com/ROCm/aiter/pull/8760) `[HIP] [FlyDSL] Kimi-K3.1: MLA metadata whole-wave cap, dcp_lse_combine output gate` | rocm | main | - |
| - | [#8761](https://github.com/ROCm/aiter/pull/8761) `[FlyDSL] gemm_a16w16 gfx950 HTI: fix the unsplit C-store race between wave rows` | bug,risk,rocm | main | - |
| - | [#8762](https://github.com/ROCm/aiter/pull/8762) `[ASM] [HIP] [OPUS] [Feature] Add the Kimi-K3 gated MLA backward on OPUS kernels` | perf,rocm | main | - |
| - | [#8763](https://github.com/ROCm/aiter/pull/8763) `[Triton/Gluon] [HIP] [FlyDSL] Kimi-K3.1: MoE prefill sort/quant/epilogue improvements and gfx950 tuning rows` | infra,perf,quant,rocm | main | - |
| - | [#8765](https://github.com/ROCm/aiter/pull/8765) `[CK] [FlyDSL] Optimize fp8 legacy blockscale gemm kernel via flydsl on 942` | perf,quant,rocm | main | - |
| - | [#8766](https://github.com/ROCm/aiter/pull/8766) `[Triton/Gluon] [JIT] [Hardware] Add gfx1170 and gfx1171 arch support` | rocm | main | - |
| - | [#8767](https://github.com/ROCm/aiter/pull/8767) `[FlyDSL] [MoE] [Perf] Resolve the interleaved a8w4 stage-1 gate/up tile on 2 * inter_dim` | perf,rocm | main | - |
| P1 | [#8768](https://github.com/ROCm/aiter/pull/8768) `[Triton/Gluon] Fix a16wfp4 GEMM NaN flake: mask the b_scales K-tail` | bug,infra,risk,rocm | main | - |
| - | [#8769](https://github.com/ROCm/aiter/pull/8769) `[WIP][FlyDSL][MLA] Add gfx942 FlyDSL decode kernel for low-head bf16/fp8 support` | perf,quant,rocm | main | - |
| - | [#8770](https://github.com/ROCm/aiter/pull/8770) `[Triton/Gluon] [Feature] [Perf] unified_attention: support speculative tree verify using per-request qq_bias` | perf,rocm | main | - |
| P0 | [#8773](https://github.com/ROCm/aiter/issues/8773) `[Issue]: fused_moe MXFP8 (per_1x32) on gfx950: wrong output for hidden % 256 != 0 and for w2 > 4 GiB; SIGABRT ` | perf,quant,risk,rocm | ? | - |
| - | [#8774](https://github.com/ROCm/aiter/issues/8774) `[Issue]: fused_moe MXFP8 (per_1x32) with the default gate_mode="separated": CK 2-stage module fails to build o` | infra,perf,quant,rocm | ? | - |
| P1 | [#8775](https://github.com/ROCm/aiter/issues/8775) `topk_select k=1 (argmax backend) misreads the last column for bf16/fp16 rows of odd width` |  | ? | - |
| - | [#8776](https://github.com/ROCm/aiter/pull/8776) `[Config] [Tuning] Retune Qwen3.5-397B FP8 block-scale GEMMs on MI308X` | perf,quant,rocm | main | - |
| - | [#8778](https://github.com/ROCm/aiter/pull/8778) `[HIP] [CK] [FlyDSL] [gfx1250] K3 TP1 a8w8 GEMM: compute N tail, underfilled tiles, aligned A-scale loads, retu` | perf,quant,rocm | main | - |
| P0 | [#8779](https://github.com/ROCm/aiter/issues/8779) `[Bug] gfx942 emsort_16x128_pf3 fmoe kernel returns wrong output for GLM-5 FP8 decode at 9-16 tokens` | bug,perf,quant,risk,rocm | ? | - |
| - | [#8780](https://github.com/ROCm/aiter/pull/8780) `[Python] Use get_gfx_runtime() for the fp8_mqa_logits arch gate` |  | main | - |
| - | [#8781](https://github.com/ROCm/aiter/pull/8781) `[Triton/Gluon] [Feature] RMSNorm: optional input bias and activation in rms_norm (Wan VAE RMSNorm + bias + SiL` | rocm | main | - |
| - | [#8784](https://github.com/ROCm/aiter/pull/8784) `[HIP] [Feature] minimax_qk_norm_rope: rows of up to 4096 packs (Wan 2.x qkv), fp32 cos/sin, RuntimeError inste` | rocm | main | - |
| - | [#8785](https://github.com/ROCm/aiter/pull/8785) `[Triton/Gluon] [Feature] ff_a16w16_fused_ungated: optional up/down biases and a single-workgroup config for sm` | infra,perf,rocm | main | - |
| - | [#8786](https://github.com/ROCm/aiter/pull/8786) `[ASM] Qwen38 emsort stk xscale fix` | bug | main | - |
| - | [#8787](https://github.com/ROCm/aiter/pull/8787) `[Triton/Gluon] [Config] Add gfx1100 MHA forward configs` | rocm | main | - |
| - | [#8788](https://github.com/ROCm/aiter/pull/8788) `[Triton/Gluon] [Config] Add gfx1100 gemm_a16w16_gated DEFAULT.json` | rocm | main | - |
| - | [#8789](https://github.com/ROCm/aiter/pull/8789) `[Triton/Gluon] [Config] Add gfx1100 batched_gemm_a16w16 DEFAULT.json` | rocm | main | - |
| - | [#8791](https://github.com/ROCm/aiter/pull/8791) `[Triton/Gluon] [gfx942] GDN chunk_o opt_vk: default tile for 80-CU parts` | infra,rocm | main | - |
| - | [#8792](https://github.com/ROCm/aiter/pull/8792) `[FlyDSL] [gfx942] Fused GDN decode and MTP verify with an fp32 SSM state` | infra,perf,rocm | main | - |
| P1 | [#8797](https://github.com/ROCm/aiter/issues/8797) `[Issue]: fused_moe stage 2 adds the top-k expert outputs with atomics: output is not repeatable for topk >= 3 ` | perf,quant,rocm | ? | - |
| - | [#8798](https://github.com/ROCm/aiter/pull/8798) `[Triton/Gluon] [Config] Add gfx1100 gemm_a8w8 DEFAULT.json` | quant,rocm | main | - |
| - | [#8799](https://github.com/ROCm/aiter/pull/8799) `[Config] [Perf] Qwen3.8-Flash-Next FP8 gfx950: tuned MoE (513 experts, top-11) and BF16 router / in_proj rows` | perf,quant,rocm | main | - |
| - | [#8800](https://github.com/ROCm/aiter/pull/8800) `[Triton/Gluon] [Fix] Sol-Attn: back pooled E8M0 K scales with lookahead rows` | bug,quant,rocm | main | - |
| - | [#8801](https://github.com/ROCm/aiter/pull/8801) `[HIP] [Fix] MHAv4: refuse pooled K scales in 64x64 MXFP8 Sol-Attn` | bug,perf,quant,rocm | nsakkine/fix-sol-attn-pooled-k-scale-backing | - |
| - | [#8803](https://github.com/ROCm/aiter/pull/8803) `[Triton/Gluon] [Config] Add gfx1100 gemm_a8w8_preshuffled DEFAULT.json` | quant,rocm | main | - |
| - | [#8804](https://github.com/ROCm/aiter/pull/8804) `[FlyDSL] [gfx942] GDN prefill front: conv + split + q/k L2 norm in one launch` | infra,rocm | main | - |
| - | [#8808](https://github.com/ROCm/aiter/issues/8808) `[Issue]: mla_prefill_ps_asm_fwd (gfx950, qh192/vh128 causal) writes different partial results for identical in` | rocm | ? | - |
| - | [#8810](https://github.com/ROCm/aiter/pull/8810) `[HIP] [Bugfix] mrope cache-quant: stop GPT-J cos/sin loads reading past positions` | perf,quant,rocm | main | - |
| - | [#8811](https://github.com/ROCm/aiter/pull/8811) `[Triton/Gluon] MHA v4: quantize strided BSHD views in the Triton per-tensor and V quantizers` | quant,rocm | main | - |
| - | [#8815](https://github.com/ROCm/aiter/pull/8815) `[HIP] MHA v4: read strided BSHD rows in the HIP quantizers and accept packed QKV crops` | quant,rocm | nsakkine/mha_v4-strided-inputs-triton | - |
| - | [#8817](https://github.com/ROCm/aiter/pull/8817) `[FlyDSL] gfx1250 MiniMax-M3 decode indexer over the NVFP4 index cache: flat-plan scorer + top-k` | perf,quant,rocm | main | - |
| - | [#8818](https://github.com/ROCm/aiter/pull/8818) `[HIP] [Bugfix] Never launch a split-K bf16 asm GEMM kernel on one K block or without a semaphore (#5781)` | perf,rocm | main | - |
| - | [#8819](https://github.com/ROCm/aiter/pull/8819) `[FlyDSL] [Perf] gfx1250 NVFP4 sparse prefill v3 kernel: tile rows over waves, 1.69x on M3.1 prefill` | perf,quant,rocm | main | - |
| - | [#8822](https://github.com/ROCm/aiter/pull/8822) `[CI] [Misc] Log GEMM tuned-config misses once per N/K unless AITER_LOG_TUNED_CONFIG=1` | infra,perf,rocm | main | - |
| - | [#8823](https://github.com/ROCm/aiter/pull/8823) `[HIP] [CI] [JIT] [Bugfix] gemm_a16w16: select the ASM kernel only on arches that ship bf16gemm kernels` | infra,perf,rocm | main | - |
| - | [#8824](https://github.com/ROCm/aiter/pull/8824) `[Tune][MoE] gfx1250 grouped tuner: search both GEMMs' knobs, time the row it writes` | perf,rocm | main | - |
| - | [#8825](https://github.com/ROCm/aiter/pull/8825) `[CK] [CI] [Feature] a4w4 blockscale tuner: add --libtype backend selection` | infra,perf,quant | main | - |
| - | [#8826](https://github.com/ROCm/aiter/pull/8826) `[OPUS] [Bugfix] Mask the K tail of A and B in gfx950 a16w16 pipelines (partial K, kid 30)` | rocm | main | - |
| - | [#8828](https://github.com/ROCm/aiter/pull/8828) `[Triton/Gluon] [Config] Add gfx1100 fused_sigmoid_mul DEFAULT.json` | perf,rocm | main | - |
| P1 | [#8829](https://github.com/ROCm/aiter/pull/8829) `[FlyDSL] [MoE] Read the stage2 FP8 row table also for AITER_MXFP4_INTERMEDIATE=1` | quant,rocm | main | - |
| - | [#8833](https://github.com/ROCm/aiter/pull/8833) `[HIP] [Bugfix] gated RMSNorm FP8 per-token quant: reduce the token amax over the hardware wave size` | quant,rocm | main | - |
| - | [#8834](https://github.com/ROCm/aiter/pull/8834) `[HIP] [OPUS] [JIT] [Bugfix] Fall back when a tuned row names an OPUS kid the loaded module lacks` | perf,rocm | main | - |
| - | [#8835](https://github.com/ROCm/aiter/pull/8835) `[Kernel] Add gfx1151 FlyDSL dense MXFP4 W4A16 GEMM` | perf,quant,rocm | main | - |
| - | [#8836](https://github.com/ROCm/aiter/pull/8836) `[Triton/Gluon] [Config] Add gfx1100 fused_indexed_gated_residual DEFAULT.json` | perf,rocm | main | - |
| - | [#8837](https://github.com/ROCm/aiter/pull/8837) `[Config] Add gfx942 Qwen3-14B-FP8 a8w8 blockscale bpreshuffle decode rows` | quant,rocm | main | - |
| P1 | [#8842](https://github.com/ROCm/aiter/pull/8842) `[FlyDSL] Fix >2 GiB and >4 GiB KV cache addressing in gfx950 fp8_paged_mqa_logits` | bug,perf,rocm | main | - |
| - | [#8843](https://github.com/ROCm/aiter/pull/8843) `[Triton/Gluon] [Config] Add gfx1100 batched_gemm_a8w8_a_per_token_group_prequant_w_per_batched_tensor_quant DE` | quant,rocm | main | - |
| - | [#8845](https://github.com/ROCm/aiter/pull/8845) `[Triton/Gluon] [Config] Add gfx1100 batched_gemm_a8w8 prequant y_per_token_quant DEFAULT.json` | quant,rocm | main | - |
| - | [#8846](https://github.com/ROCm/aiter/pull/8846) `[Triton/Gluon] [Config] Add gfx1100 sparse_mla_dsv4_train DEFAULT.json` | rocm | main | - |
| - | [#8847](https://github.com/ROCm/aiter/pull/8847) `[ASM] [Bugfix] a4w4: skip f4gemm kernels wrong at a partial N tile (full_n_tile table flag)` | perf,quant | main | - |
| - | [#8848](https://github.com/ROCm/aiter/pull/8848) `[Triton/Gluon] [Config] Add gfx1100 mla_decode launch values (BF16 KV)` | rocm | main | - |
| - | [#8850](https://github.com/ROCm/aiter/pull/8850) `[FlyDSL] gfx942 FP8 MoE: keep the build directory out of the prefill kernel's IR` | infra,perf,quant,rocm | main | - |
| - | [#8851](https://github.com/ROCm/aiter/pull/8851) `[FlyDSL] TP2 multi-relay (K=1..3) and TP4 sender-owned xGMI relay` | rocm | samremes/flydsl-qr-int4-tp2-relay | - |
| - | [#8854](https://github.com/ROCm/aiter/pull/8854) `[Triton] [Config] Add gfx1100 gemm_a16w16_persistent DEFAULT.json` | rocm | main | - |
| - | [#8855](https://github.com/ROCm/aiter/pull/8855) `[HIP] [Bugfix] grouped_topk: score and mask every expert of a group` | rocm | main | - |
| - | [#8856](https://github.com/ROCm/aiter/pull/8856) `[Triton] [Config] Add gfx1100 fused_reduce_add_rmsnorm DEFAULT.json` | perf,rocm | main | - |
| - | [#8857](https://github.com/ROCm/aiter/pull/8857) `[Tune] [Bugfix] --run_config <tuned_csv> runs without the default untuned CSV` | perf | main | - |
| - | [#8858](https://github.com/ROCm/aiter/pull/8858) `[Triton/Gluon] gfx1250 KDA decode updates` | rocm | main | - |
| - | [#8860](https://github.com/ROCm/aiter/pull/8860) `[Triton] [Config] Add gfx1100 grouped GEMM (gmm / ptgmm / nptgmm) DEFAULT.json` | rocm | main | - |
| - | [#8861](https://github.com/ROCm/aiter/pull/8861) `[Triton] [Config] Add gfx1100 SonicMoE (sonicmoe_bf16) DEFAULT.json` | rocm | main | - |
| - | [#8863](https://github.com/ROCm/aiter/pull/8863) `[Triton/Gluon] [GFX12] Add a gfx1250 Gluon AttnRes path` | rocm | main | - |
| - | [#8865](https://github.com/ROCm/aiter/pull/8865) `[Test] Seed test_grouped_topk inputs in test_moeTopkSoftmax` |  | main | - |
| - | [#8866](https://github.com/ROCm/aiter/pull/8866) `[Triton] [Config] Add gfx1100 extend_attention DEFAULT.json` | rocm | main | - |
| - | [#8867](https://github.com/ROCm/aiter/pull/8867) `[Config] [MoE] Qwen3.8-Flash-Next MXFP4: FlyDSL rows at M=32768 for inter_dim 384/256/640` | quant,rocm | main | - |
| - | [#8868](https://github.com/ROCm/aiter/pull/8868) `[FlyDSL] gfx11 paged attention (unified_attention form): prefill and split-KV decode kernels` | perf,rocm | dev/klin/flydsl-gfx11-varlen | - |
| - | [#8869](https://github.com/ROCm/aiter/pull/8869) `[Triton/Gluon] [Bugfix] mla_gluon: write o and lse for an empty sequence with one KV split` | rocm | main | - |
| - | [#8872](https://github.com/ROCm/aiter/pull/8872) `[Triton] [Config] Add gfx1100 mla_decode_rope DEFAULT.json` | rocm | main | - |
| - | [#8873](https://github.com/ROCm/aiter/pull/8873) `[Triton/Gluon] Optimize GFX1250 A4W4 MoE` | perf,quant,rocm | main | - |
| - | [#8874](https://github.com/ROCm/aiter/pull/8874) `[JIT] Specify target arch to CK blob generator` |  | main | - |
| - | [#8876](https://github.com/ROCm/aiter/pull/8876) `[MoE] Use the full-chip tuned rows for MoE v2 on compute partitions` | perf,rocm | main | - |

### vLLM — Merged / closed (711 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| - | [#28509](https://github.com/vllm-project/vllm/issues/28509) `[New Model]: https://github.com/facebookresearch/omnilingual-asr` |  | ? | - |
| - | [#34407](https://github.com/vllm-project/vllm/issues/34407) `[RFC]: Disaggregated Frontend — Separating Online Serving from Engine` |  | ? | - |
| - | [#40444](https://github.com/vllm-project/vllm/issues/40444) `[Bug]: Per-attention-head quantization is currently available only with the Flash Attention backend and requir` | bug,quant | ? | - |
| - | [#42118](https://github.com/vllm-project/vllm/issues/42118) `[Bug]:  FLASHINFER_CUTLASS_MXFP4_MXFP8 produces wrong output under expert parallelism` | bug,nvidia,quant,risk | ? | - |
| - | [#42426](https://github.com/vllm-project/vllm/issues/42426) `[Bug]: Kimi-K2.6 intermittently outputs only "!!!!!!!!!!" in reasoning field with content null` | bug | ? | - |
| - | [#46589](https://github.com/vllm-project/vllm/issues/46589) `[Bug]: Segfault encountered in qwen3.5-27B  long video (>2G)inference` | bug,risk | ? | - |
| - | [#48013](https://github.com/vllm-project/vllm/pull/48013) `[Rust Frontend] Add mistral reasoning parser` |  | main | - |
| - | [#48194](https://github.com/vllm-project/vllm/issues/48194) `[Performance]: Model download at CLI entry: prior art, a first measurement, and a go/no-go protocol` | perf | ? | - |
| - | [#48234](https://github.com/vllm-project/vllm/issues/48234) `SIGSEGV in torch::jit::invokeOperatorFromPython (transpose) with NVFP4 + DFlash + torch.compile on Blackwell S` | nvidia,quant | ? | - |
| - | [#48354](https://github.com/vllm-project/vllm/pull/48354) `[Bugfix] Fix collect_env.py crash on non-Linux platforms` | bug | main | - |
| - | [#48449](https://github.com/vllm-project/vllm/issues/48449) `[Bug]: MiniCPM-V-4.6 fails to load on vLLM 0.25.0 — ValueError: There is no module or parameter named 'qkqkv_p` | bug | ? | - |
| - | [#48466](https://github.com/vllm-project/vllm/issues/48466) `[Bug]: deepseek-v4-pro with --max-num-batched-tokens 16384  custom-all-reduce failed` | bug | ? | - |
| - | [#48480](https://github.com/vllm-project/vllm/issues/48480) `[RFC]: Make Triton kernel unit tests hardware-agnostic and cover untested kernels` | perf,rocm | ? | - |
| - | [#48491](https://github.com/vllm-project/vllm/issues/48491) `[Bug]: cuBLAS NVFP4 GEMM silently rejects M < 128, impacts speech model decode` | bug,quant,risk | ? | - |
| - | [#48504](https://github.com/vllm-project/vllm/issues/48504) `[RFC]: GDS support for filesystem KV-cache offloading` | perf | ? | - |
| - | [#48540](https://github.com/vllm-project/vllm/issues/48540) `[RFC]: manylinux compatibility baseline for aarch64 binary dependencies` |  | ? | - |
| - | [#48541](https://github.com/vllm-project/vllm/issues/48541) `[Bug]: FlashInfer CUTLASS MoE selected on fp4-less builds (CUDA toolkit < 12.8); gpt-oss dies at engine start` | bug,nvidia,quant | ? | - |
| - | [#48570](https://github.com/vllm-project/vllm/issues/48570) `[Usage]:` |  | ? | - |
| P1 | [#48576](https://github.com/vllm-project/vllm/issues/48576) `[Perf][ROCm] Optimize DSA lightning-indexer fp8_mqa_logits scoring kernel on MI300X (gfx942)` | perf,rocm | ? | - |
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
| - | [#48819](https://github.com/vllm-project/vllm/issues/48819) `[Bug] Optional Transformers model submodules can break vLLM model imports` |  | ? | - |
| - | [#48823](https://github.com/vllm-project/vllm/issues/48823) `[Bug]: Failed to initialize FlashInfer All Reduce workspace: CUDA driver error: invalid device ordinal` | bug,nvidia | ? | - |
| - | [#48827](https://github.com/vllm-project/vllm/issues/48827) `[Bug]: enable_multithread_load silently disables EP weight filtering (local_expert_ids never reaches multi_thr` | risk | ? | - |
| - | [#48904](https://github.com/vllm-project/vllm/issues/48904) `[Bug]: VLLM_MARLIN_INPUT_DTYPE=int8 silently ignored for auto-round (INC) checkpoints` | quant,risk | ? | - |
| - | [#48919](https://github.com/vllm-project/vllm/issues/48919) `[Bug]: CPU offloading fails with block_size=256 + speculative decoding due to eagle group block_size mismatch` | bug | ? | - |
| - | [#48921](https://github.com/vllm-project/vllm/issues/48921) `[Feature]: FlashInfer-CUTLASS NVFP4 MoE lacks SWIGLUSTEP activation (blocks Step-3.7-Flash-NVFP4 at TP=8)` | nvidia,quant | ? | - |
| - | [#49004](https://github.com/vllm-project/vllm/issues/49004) `[Bug]: DBRX MoE weight loading crashes with KeyError after FusedMoE/MoERunner inversion refactor (#41184) — db` | bug,perf | ? | - |
| - | [#49005](https://github.com/vllm-project/vllm/issues/49005) `[Bug]: Minimax MSA - AttributeError: module 'cutlass.cute.core' has no attribute 'ThrMma'` | bug,nvidia | ? | - |
| - | [#49041](https://github.com/vllm-project/vllm/issues/49041) `[Bug]: Nemotron model CUDA error: an illegal memory access was encountered` | bug,nvidia,risk | ? | - |
| - | [#49049](https://github.com/vllm-project/vllm/issues/49049) `[Bug] Inkling on sm_121a (GB10): unclamped q-row in rel-bias score-mod gather causes deterministic illegal add` | bug,perf,risk | ? | - |
| - | [#49061](https://github.com/vllm-project/vllm/issues/49061) `[Bug]: `all_gather_interleave()` in PaddleOCR-VL/Ernie4.5-VL/GLM-4.1V bypasses vLLM's collective API and crash` | bug,rocm | ? | - |
| - | [#49063](https://github.com/vllm-project/vllm/issues/49063) `[Bug] enable_lora on hybrid-MoE model perturbs outputs of requests WITHOUT lora_request (greedy repetition loo` | perf | ? | - |
| - | [#49070](https://github.com/vllm-project/vllm/issues/49070) `[Bug]: MiniMax-M3 NVFP4 produces garbage output + CUDA illegal memory access on Hopper (sm90) via Marlin FP4-M` | bug,nvidia,quant,risk | ? | - |
| - | [#49079](https://github.com/vllm-project/vllm/issues/49079) `[Bug]: --moe-backend flashinfer_b12x roughly doubles peak activation memory vs default, cutting available KV c` | bug,nvidia,perf | ? | - |
| - | [#49137](https://github.com/vllm-project/vllm/issues/49137) `[Bug]: auto_round (INC) path hardcodes lm_head_quantized=False, crashing on checkpoints with quantized lm_head` | bug,quant | ? | - |
| - | [#49147](https://github.com/vllm-project/vllm/issues/49147) `[Bug]: Minimax-M3 running crase` | bug | ? | - |
| - | [#49157](https://github.com/vllm-project/vllm/issues/49157) `[Bug]: MiniMax M3 decode index kernel fails when num_idx_heads is not a power of two` | bug,perf | ? | - |
| - | [#49158](https://github.com/vllm-project/vllm/issues/49158) `[Bug]: Regression ; v0.24.0 -> v0.25.1 / v0.26.0 breaks MinimaxM2.7 TP2 on NVIDIA GH200NVL2` | bug,nvidia | ? | - |
| - | [#49182](https://github.com/vllm-project/vllm/issues/49182) `[Bug]: vLLM serving Qwen3.6-27B with multimodal inputs causes InternalServerError due to CUDA OOM despite suff` | bug,nvidia | ? | - |
| - | [#49198](https://github.com/vllm-project/vllm/issues/49198) `[Feature]: Recency-based progressive mixed-precision KV cache` | perf | ? | - |
| - | [#49205](https://github.com/vllm-project/vllm/issues/49205) `[Bug]: StreamingParserEngine leaks a bare tag fragment (e.g. '<tool_') into content when a PreLexedTerminal su` |  | ? | - |
| - | [#49215](https://github.com/vllm-project/vllm/issues/49215) `[Enhancement]: Expose git commit hash in version metadata for reliable fix-containment checks` | bug | ? | - |
| - | [#49271](https://github.com/vllm-project/vllm/issues/49271) `[Feature]: Opt-in DeepGEMM BF16 grouped-GEMM MoE backend (unquantized bf16)` | quant | ? | - |
| - | [#49276](https://github.com/vllm-project/vllm/issues/49276) `[Bug]: cuMemcpyBatchAsync segfaults or hangs on large/repeated compact scatter submissions` | bug,risk | ? | - |
| - | [#49290](https://github.com/vllm-project/vllm/issues/49290) `[Bug]: [kernel] MRotaryEmbedding Triton kernel hardcodes Neox-style rotation, producing wrong results for GPT-` | bug,perf,rocm | ? | - |
| - | [#49310](https://github.com/vllm-project/vllm/issues/49310) `[Bug]: ExampleHiddenStatesConnector full gather causes long-context OOM` | bug | ? | - |
| - | [#49319](https://github.com/vllm-project/vllm/issues/49319) `[Bug]: logprob_token_ids: [] silently bypasses validation and is discarded, on both Chat Completions and Compl` | bug,risk | ? | - |
| - | [#49584](https://github.com/vllm-project/vllm/issues/49584) `[Bug]:  vllm0.25版本支持qwen3-vl fp8算子DeepGemmFp8BlockScaledMMKernel 走原始的deepgemm的后端` | bug,quant | ? | - |
| - | [#50142](https://github.com/vllm-project/vllm/issues/50142) `[Bug]: Qwen3-Omni does not propagate effective sampled FPS to audio/video interleaving` |  | ? | - |
| - | [#50143](https://github.com/vllm-project/vllm/issues/50143) `[Bug/Feature]: w8a8_block_int8_matmul kernel is dormant` | perf,quant | ? | - |
| - | [#50149](https://github.com/vllm-project/vllm/issues/50149) `[Feature]: remove vllm user from docker containers` | infra | ? | - |
| - | [#50154](https://github.com/vllm-project/vllm/issues/50154) `[Bug]: GLM 5.2; Garbled output with sequence-parallel MoE on small decode batches (TP+EP+DP)` |  | ? | - |
| - | [#51347](https://github.com/vllm-project/vllm/issues/51347) `[Bug]: Qwen3OmniMoeThinkerForConditionalGeneration does not support LoRA yet` | bug | ? | - |
| - | [#51621](https://github.com/vllm-project/vllm/pull/51621) `[Misc] Remove stale level reference from CompilationConfig validator` |  | main | - |
| - | [#51752](https://github.com/vllm-project/vllm/issues/51752) `[Bug]: Hybrid block-size alignment is skipped on pipeline-parallel ranks that own no attention layer` |  | ? | - |
| - | [#51986](https://github.com/vllm-project/vllm/issues/51986) `[Bug]: mnnvl allreduce workspace init hangs 30s and leaks GPU memory on IB-only multi-node` | bug | ? | - |
| P0 | [#52150](https://github.com/vllm-project/vllm/issues/52150) `[Bug][ROCm/gfx942]: GLM-5.2-FP8 — first request after GPU idle emits garbage; piecewise CUDA graph cold replay` | nvidia,quant,risk,rocm | ? | - |
| - | [#52504](https://github.com/vllm-project/vllm/issues/52504) `[Bug] Cross-node TP CUDA-graph replay deadlocks with NCCL 2.28.9 (fixed by NCCL 2.30.4) — watchdog "RPC call t` | nvidia,risk | ? | - |
| - | [#52605](https://github.com/vllm-project/vllm/pull/52605) `[Bugfix][Security] Account for peak GPU usage in PyNvVideoCodec pool lease` | bug | main | - |
| P1 | [#52792](https://github.com/vllm-project/vllm/issues/52792) `[Bug][ROCm] Kimi-K3 (KimiLinear/GDN hybrid) + ngram spec-decode: GPU memory access fault on concurrent mixed s` | rocm | ? | - |
| - | [#52794](https://github.com/vllm-project/vllm/pull/52794) `[Bugfix][Security] Fix root path matching in auth middleware` | bug | main | - |
| - | [#52959](https://github.com/vllm-project/vllm/issues/52959) `[RFC]: Internal State Checkpoints for Mamba Align Mode` |  | ? | - |
| P1 | [#53131](https://github.com/vllm-project/vllm/pull/53131) `[Security] Widen int32 pointer arithmetic to int64 in CUDA kernels` | nvidia,perf | main | - |
| - | [#53206](https://github.com/vllm-project/vllm/issues/53206) `[Bug]: Whisper transcription `prompt` corrupts decoding — `<\|prev\|>` is not a Whisper vocab token (should be `` | risk | ? | - |
| - | [#53207](https://github.com/vllm-project/vllm/pull/53207) `[Bugfix] Whisper prompt conditioning: use the real `<\|startofprev\|>` token` | bug | main | - |
| - | [#53239](https://github.com/vllm-project/vllm/issues/53239) `[Bug]: `bfloat16` Mamba cache dtype crashes `selective_scan_fwd` on NVIDIA L40S` | bug,nvidia,perf | ? | - |
| - | [#53377](https://github.com/vllm-project/vllm/pull/53377) `[Bugfix][Distributed]  Gate MNNVL allreduce workspace creation on fabric support` | bug,nvidia | main | - |
| - | [#53473](https://github.com/vllm-project/vllm/pull/53473) `[Bugfix][Security] Enforce prompt-count bound on pooling and scoring routes` | bug | main | - |
| - | [#53658](https://github.com/vllm-project/vllm/issues/53658) `[Bug]: FULL cudagraph dummy runs set seq_lens > max_model_len, overrunning the block table (TRITON_ATTN illega` | bug,risk | ? | - |
| - | [#54721](https://github.com/vllm-project/vllm/pull/54721) `[Bugfix][Security] Complete input-bound hardening left incomplete by PR #51447` | bug | main | - |
| - | [#55182](https://github.com/vllm-project/vllm/pull/55182) `[Security] Validate kv_transfer_params role sub-dicts are dicts` |  | main | - |
| - | [#55399](https://github.com/vllm-project/vllm/pull/55399) `[Rust Frontend] Report engine errors on completion streams that request logprobs` |  | main | - |
| - | [#55520](https://github.com/vllm-project/vllm/pull/55520) `[Bugfix][DeepSeek V4] Keep input IDs on later pipeline stages` | bug | main | - |
| - | [#56239](https://github.com/vllm-project/vllm/pull/56239) `[Bugfix][Core] Avoid initializing CUDA while resolving AllReduce+RMSNorm fusion config` | bug,nvidia,perf | main | - |
| - | [#56842](https://github.com/vllm-project/vllm/pull/56842) `[Security] Bound torchaudio resample kernel size` | perf | main | - |
| - | [#56914](https://github.com/vllm-project/vllm/pull/56914) `[Frontend] Report time to first content token in per-request metrics` |  | main | - |
| - | [#57011](https://github.com/vllm-project/vllm/pull/57011) `[Core][Model Loader] Add sleep/wake/reload lifecycle hooks to model loader` |  | main | - |
| - | [#57069](https://github.com/vllm-project/vllm/issues/57069) `[Feature]: Integrate CFT counted-write MoE all-to-all kernel` | perf | ? | - |
| - | [#57196](https://github.com/vllm-project/vllm/pull/57196) `[XPU] Implement stateless_init_device_torch_dist_pg for XPU` | nvidia | main | - |
| - | [#57311](https://github.com/vllm-project/vllm/pull/57311) `[Perf][Startup] Move atomic_writer out of weight_utils so the model-info cache save stays light` | perf | main | - |
| - | [#58375](https://github.com/vllm-project/vllm/pull/58375) `Add Mooncake EP all-to-all backend` | nvidia | main | - |
| P1 | [#58575](https://github.com/vllm-project/vllm/issues/58575) `[Bug][ROCm]: v0.30.0 release is missing #57252, so GLM-5.3 (GlmMoeDsa) can't start on AMD` | bug,infra,rocm | ? | - |
| - | [#58672](https://github.com/vllm-project/vllm/pull/58672) `[Refactor][MoE] Migrate Quark static INT8 to the MoE oracle` | quant,rocm | main | - |
| - | [#58675](https://github.com/vllm-project/vllm/issues/58675) `[Bug]: `--hf-overrides '{"rope_scaling": ...}'` drops `rope_theta` under Transformers v5; models without a per` | risk | ? | - |
| P1 | [#58688](https://github.com/vllm-project/vllm/issues/58688) `[Bug][ROCm]: Qwen3.8-Flash-Next-FP8 cannot load on ROCm, the AMD Qwen4ExpNGramEmbedding has no FP8 weight_scal` | bug,quant,rocm | ? | - |
| - | [#59058](https://github.com/vllm-project/vllm/pull/59058) `[Bugfix][MoRIIO] Preserve WRITE receive mappings after consumer abort` | bug,rocm | main | - |
| - | [#59248](https://github.com/vllm-project/vllm/issues/59248) `[Bug]: Qwen3-Coder-Next AutoRound routed MoE gate ignores checkpoint quantization` | quant | ? | - |
| - | [#59371](https://github.com/vllm-project/vllm/pull/59371) `[Frontend][RL] Verify weights against a baseline in finish_weight_update` |  | main | - |
| P1 | [#59442](https://github.com/vllm-project/vllm/pull/59442) `[ROCm][Perf][Qwen4Exp] Dispatch HC combine_and_mix to the AITER FlyDSL two-stage kernel on gfx942 and gfx950` | infra,perf,rocm | main | - |
| - | [#59586](https://github.com/vllm-project/vllm/pull/59586) `[Bugfix][KVConnector] Split MLA kernel rows larger than the NIXL block into dense pages` | bug,perf | main | - |
| - | [#60153](https://github.com/vllm-project/vllm/pull/60153) `[ROCm][DSv4.1][Perf] Fuse the gfx942 mHC seam in the V4.1 AMD model` | infra,perf,rocm | main | - |
| - | [#60505](https://github.com/vllm-project/vllm/pull/60505) `[Core] Add a generation readiness check `/health_generate`` | infra | main | - |
| - | [#60648](https://github.com/vllm-project/vllm/pull/60648) `[feat] Add Omni support to the Transformers backend` |  | main | - |
| - | [#60800](https://github.com/vllm-project/vllm/pull/60800) `[Bugfix][Mamba] Warm up the SSD kernels on a prefill-sized sequence` | bug,perf | main | - |
| - | [#60829](https://github.com/vllm-project/vllm/issues/60829) `[Bug]: `top_k_per_row_decode` raises an illegal memory access for runtime topK > 8192 instead of a clean error` | bug,risk,rocm | ? | - |
| P1 | [#60839](https://github.com/vllm-project/vllm/pull/60839) `[ROCm][Bugfix] Keep non-float all-reduces off AITER custom all-reduce` | bug,rocm | main | - |
| - | [#60852](https://github.com/vllm-project/vllm/pull/60852) `[Bugfix][MoRIIO] Handle WRITE cancellation before submission` | bug,rocm | main | - |
| - | [#60961](https://github.com/vllm-project/vllm/pull/60961) `[Bugfix][Kernel] Validate decode top-k runtime width` | bug,perf | main | - |
| - | [#60969](https://github.com/vllm-project/vllm/pull/60969) `[Bugfix][Reasoning] Return unfinished K2 Horizon reasoning as reasoning` | bug | main | - |
| - | [#61030](https://github.com/vllm-project/vllm/issues/61030) `[Performance]: LoRA shrink launches empty split-K programs with the default config (split_k=64 > ceil(K/block_` | perf | ? | - |
| - | [#61087](https://github.com/vllm-project/vllm/pull/61087) `[Perf][LoRA] Avoid empty split-K programs in shrink` | perf | main | - |
| P0 | [#61214](https://github.com/vllm-project/vllm/pull/61214) `[ROCm][MoE] Add AITER Triton MXFP8 MoE backend for gfx942` | infra,quant,rocm | main | - |
| - | [#61277](https://github.com/vllm-project/vllm/pull/61277) `[HiSparse] Support the FlashInfer SM90 sparse MLA backend` | nvidia,rocm | main | - |
| - | [#61428](https://github.com/vllm-project/vllm/pull/61428) `[ROCm][Perf] Fuse GDN decode (conv1d + delta rule + gated norm) into AITER's gluon kernel (Qwen3.8-27B)` | perf,rocm | main | - |
| - | [#61430](https://github.com/vllm-project/vllm/pull/61430) `[Security] Contain Sentence Transformers module files` |  | main | - |
| - | [#61432](https://github.com/vllm-project/vllm/pull/61432) `[Bugfix] Support strided weights in sharded state saving` | bug | main | - |
| - | [#61544](https://github.com/vllm-project/vllm/pull/61544) `[Frontend] Support cross-machine snapshot (step 1: portable attachments)` |  | main | - |
| - | [#61620](https://github.com/vllm-project/vllm/pull/61620) `[Feat][Quantization] Online linear NVFP4 to MXFP4` | quant | main | - |
| - | [#61691](https://github.com/vllm-project/vllm/pull/61691) `[Feature] Add workload snapshots to iteration metrics` |  | main | - |
| - | [#62003](https://github.com/vllm-project/vllm/issues/62003) `[Bug]: mamba_ssm_cache_dtype="float16" crashes mamba-family models at startup — bare kernel assertion with an ` | bug,perf | ? | - |
| - | [#62004](https://github.com/vllm-project/vllm/pull/62004) `[Kernel] ReplaySSM: cache SSM inputs for faster Gated DeltaNet standard decode` | infra,perf,rocm | main | - |
| - | [#62268](https://github.com/vllm-project/vllm/pull/62268) `[Bugfix] Guard Conch W4A16 preconditions and pad non-tile-multiple outputs` | bug,quant | main | - |
| - | [#62480](https://github.com/vllm-project/vllm/pull/62480) `[ROCm][Kernel] Add W4A8 MoE decode kernel for RDNA3/RDNA3.5 (gfx11)` | infra,perf,rocm | main | - |
| - | [#62516](https://github.com/vllm-project/vllm/pull/62516) `[Attention][FlashInfer] DiffusionGemma: mixed causal/bidirectional attention on TRTLLM-Gen, default for text-o` | nvidia,perf | main | - |
| - | [#62524](https://github.com/vllm-project/vllm/pull/62524) `[ROCm][CI] Fix ViT backend and custom all-reduce tests with AITER on` | bug,infra,rocm | main | - |
| - | [#62536](https://github.com/vllm-project/vllm/pull/62536) `[ROCm] Update ROCm to 10.1 and MORI to v1.2.4 and amd-smi fixes` | infra,rocm | main | - |
| P0 | [#62589](https://github.com/vllm-project/vllm/pull/62589) `[ROCm][Perf][Qwen4Exp] Tile QSA indexer scoring and skip invisible columns` | perf,rocm | main | - |
| - | [#62631](https://github.com/vllm-project/vllm/pull/62631) `[XPU][LoRA] Support MXFP4 MoE LoRA via XpuFusedMoe hooks` | infra,nvidia,perf,quant | main | - |
| - | [#62691](https://github.com/vllm-project/vllm/pull/62691) `[Bugfix][Frontend] Refresh echoed text after prompt truncation` | bug,risk | main | - |
| - | [#62815](https://github.com/vllm-project/vllm/issues/62815) `[Feature]: Qwen4Exp PLE cpu_offload without UVA (NVIDIA Confidential Computing)` | nvidia,quant | ? | - |
| - | [#62847](https://github.com/vllm-project/vllm/pull/62847) `[Model] Qwen4Exp: stage CPU-offloaded PLE rows on the host when UVA is unavailable` |  | main | - |
| - | [#63002](https://github.com/vllm-project/vllm/pull/63002) `[ROCm][UMBP] Support UMBP standalone mode for DeepSeek-V4-Pro` | infra,perf,rocm | main | - |
| - | [#63008](https://github.com/vllm-project/vllm/pull/63008) `[MyPy] Complete kv-C and enforce KV connector tests` |  | main | - |
| - | [#63078](https://github.com/vllm-project/vllm/pull/63078) `[Bugfix][Muse Spark] Keep the FP32 RoPE tables in FP32` | bug,infra,rocm | main | - |
| - | [#63590](https://github.com/vllm-project/vllm/pull/63590) `[Perf][Kernel] AWQ: vectorize the output store in dequantize_weights` | perf,quant | main | - |
| - | [#63632](https://github.com/vllm-project/vllm/pull/63632) `[Bugfix][Reasoning] Hunyuan A13B: detect reasoning end from token ids so structured output applies` | bug | main | - |
| - | [#63660](https://github.com/vllm-project/vllm/pull/63660) `[XPU][CI] Add genai_perf to XPU test requirements ` | infra,nvidia,perf | main | - |
| - | [#63725](https://github.com/vllm-project/vllm/pull/63725) `[ROCm][Perf][Muse Spark] Run the pooler and unpooler through the default ROCm GEMM dispatch on gfx942 and gfx9` | infra,perf,rocm | main | - |
| - | [#63741](https://github.com/vllm-project/vllm/issues/63741) `[RFC / Performance] How LLM Agent Context Compaction Collapses Automatic Prefix Caching (APC)` | perf | ? | - |
| - | [#63793](https://github.com/vllm-project/vllm/issues/63793) `[Bug]: DeepSeek-V4.1 with block FP8 MoE activations fails on Hopper at TP=4/8 (Humming partial input-scale gro` | bug,nvidia,quant | ? | - |
| - | [#63805](https://github.com/vllm-project/vllm/pull/63805) `[RL] Add Connex weight transfer backend` |  | main | - |
| - | [#63830](https://github.com/vllm-project/vllm/pull/63830) `[Core][Mamba] Remove mamba_cache_mode` | infra,nvidia,perf | main | - |
| P0 | [#63867](https://github.com/vllm-project/vllm/pull/63867) `[ROCm][Perf] Skip masked-out context tiles for sliding-window models in Triton prefix-prefill` | perf,rocm | main | - |
| - | [#63943](https://github.com/vllm-project/vllm/issues/63943) `[Performance]: Triton MoE naive block assignment re-reads shared experts for device-resident weights (8% to 2x` | perf,rocm | ? | - |
| - | [#63967](https://github.com/vllm-project/vllm/pull/63967) `[Bugfix][Rust Frontend] Check min_tokens against max_completion_tokens when both limits are set` | bug | main | - |
| - | [#64163](https://github.com/vllm-project/vllm/pull/64163) `[MoE] Use sorted fused-MoE path on integrated GPUs for multi-token batches (#63943)` | infra,nvidia,perf | main | - |
| - | [#64289](https://github.com/vllm-project/vllm/pull/64289) `[Perf][MoE] Enable SM90 MXFP4 MegaMoE via FlashInfer MoE-EP` | nvidia,perf,quant | main | - |
| - | [#64311](https://github.com/vllm-project/vllm/pull/64311) `[MM][CG] support ViT encoder cudagraph for DeepSeek-OCR2` | nvidia | main | - |
| - | [#64435](https://github.com/vllm-project/vllm/pull/64435) `[DSv4.1][PCP] Support image input` | infra | main | - |
| - | [#64552](https://github.com/vllm-project/vllm/pull/64552) `[Model] Quantize Muse Spark BF16 routed experts with online nvfp4_per_token` | infra,nvidia,quant | main | - |
| - | [#64704](https://github.com/vllm-project/vllm/issues/64704) `[Bug]: PyTorch `.bin` checkpoints can silently lose a distinct `lm_head` when embeddings are configured as tie` | bug,risk | ? | - |
| - | [#64796](https://github.com/vllm-project/vllm/pull/64796) `[CI] Turn automatic sharding on by default` | infra,nvidia | main | - |
| - | [#64872](https://github.com/vllm-project/vllm/pull/64872) `[Kernel] Let --linear-backend deep_gemm override the DeepGemm model a…` | perf | main | - |
| - | [#64881](https://github.com/vllm-project/vllm/pull/64881) `[Kernel][XPU] Tensor-descriptor Q loads in Triton MLA decode attention` | nvidia,perf,rocm | main | - |
| - | [#65039](https://github.com/vllm-project/vllm/pull/65039) `[Doc] Use the dash-separated CLI flag names in the docs` |  | main | - |
| - | [#65042](https://github.com/vllm-project/vllm/issues/65042) `[Doc]: Docs use CLI flag names that `vllm serve` does not register` |  | ? | - |
| - | [#65079](https://github.com/vllm-project/vllm/pull/65079) `[Bugfix][EC] Reuse runner cache hits before remote admission` | bug,perf | main | - |
| - | [#65123](https://github.com/vllm-project/vllm/pull/65123) `[Bugfix][EC] Republish runner cache hits after CPU-tier eviction` | bug,perf | main | - |
| - | [#65202](https://github.com/vllm-project/vllm/pull/65202) `[ROCm][RDNA] Add gfx1170 and gfx1171 support` | infra,rocm | main | - |
| P0 | [#65256](https://github.com/vllm-project/vllm/pull/65256) `[Quantization] Keep E8M0 scale bytes when loading into uint8 params` | infra,quant | main | - |
| - | [#65364](https://github.com/vllm-project/vllm/issues/65364) `[Bug]: [CPU] DeepSeek-V4 fails at the first decode step with KeyError: 'c1a'` | bug,quant | ? | - |
| - | [#65365](https://github.com/vllm-project/vllm/pull/65365) `[Bugfix][CPU] DeepSeek-V4: return all layer types from the CPU tile scheduler` | bug,infra | main | - |
| - | [#65382](https://github.com/vllm-project/vllm/pull/65382) `[Docs] Update SPEED-Bench preparation script documentation` | perf | main | - |
| P1 | [#65427](https://github.com/vllm-project/vllm/pull/65427) `[Kernel][Perf] Do not split rows no longer than k in `top_k_per_row_decode`` | infra,perf,rocm | main | - |
| P1 | [#65474](https://github.com/vllm-project/vllm/pull/65474) `[ROCm][Perf][Qwen4Exp] Tune QSA sparse GQA and indexer on gfx942 and gfx950` | perf,rocm | main | - |
| P1 | [#65555](https://github.com/vllm-project/vllm/pull/65555) `[ROCm][DSv4.1] Score the sparse-indexer prefill on ShardQ token slices` | rocm | main | - |
| - | [#65726](https://github.com/vllm-project/vllm/issues/65726) `[Bug]: /v1/completions top_logprobs overwrites the sampled token's entry when candidates decode to the same st` |  | ? | - |
| - | [#65740](https://github.com/vllm-project/vllm/pull/65740) `[CI] Enable mypy for tests/v1/core and tests/v1/engine` | infra,perf | main | - |
| - | [#65741](https://github.com/vllm-project/vllm/pull/65741) `[Bugfix][Frontend] Keep the most likely candidate's logprob when /v1/completions top_logprobs keys collide` | bug,infra | main | - |
| - | [#65742](https://github.com/vllm-project/vllm/pull/65742) `[ROCm][Perf][DSv4.1] Use the single-kernel DSv4 top-k on ROCm gfx950` | perf,rocm | main | - |
| - | [#65911](https://github.com/vllm-project/vllm/pull/65911) `[ROCm][Perf] W4A16: serve 6-8 decode rows with the HIP skinny GEMM on gfx1151` | infra,perf,quant,rocm | main | - |
| - | [#65919](https://github.com/vllm-project/vllm/issues/65919) `[Bug]: benchmark_moe.py fails with Ray 2.59 on ROCm: it replaces HIP_VISIBLE_DEVICES with ROCR_VISIBLE_DEVICES` | perf,rocm | ? | - |
| - | [#65935](https://github.com/vllm-project/vllm/pull/65935) `[Bugfix][ROCm] benchmark_moe: keep HIP_VISIBLE_DEVICES for Ray` | bug,perf,rocm | main | - |
| - | [#65959](https://github.com/vllm-project/vllm/issues/65959) `[RFC]: Switch Rust regex engine for response parsing` |  | ? | - |
| - | [#66027](https://github.com/vllm-project/vllm/pull/66027) `[Attention][DCP] Sparse MLA DCP: CuTe DSL A2A reduce and DCP ShardQ (Kimi K3.1 6/6)` | infra,nvidia,perf,rocm | main | - |
| P1 | [#66052](https://github.com/vllm-project/vllm/pull/66052) `[Bugfix][DSA] Stage ShardQ indexer indices in fresh host memory each step` | bug | main | - |
| - | [#66156](https://github.com/vllm-project/vllm/pull/66156) `[Frontend] Accept `reasoning_content` and `join` in response templates` |  | main | - |
| - | [#66159](https://github.com/vllm-project/vllm/pull/66159) `[ROCm] Support DP-attention in AITER Triton W4A16 MoE` | infra,quant,rocm | main | - |
| - | [#66192](https://github.com/vllm-project/vllm/issues/66192) `[Bug]: SM100 default prefill CUDA-graph grid (up to 8192 tokens, #63406) adds ~5 GiB/GPU graph memory and brea` | nvidia,quant | ? | - |
| - | [#66234](https://github.com/vllm-project/vllm/pull/66234) `[Refactor][KV Cache] Remove EAGLE block dropping and default to lookahead hashes` | perf | main | - |
| - | [#66327](https://github.com/vllm-project/vllm/pull/66327) `[Bugfix][Rust Frontend] Bump fastokens to 0.3.6` | bug,infra | main | - |
| - | [#66342](https://github.com/vllm-project/vllm/pull/66342) `[Feature][Quantization] Rewrite compressed-tensors regex targets on load` | quant | main | - |
| - | [#66396](https://github.com/vllm-project/vllm/pull/66396) `[Bugfix] Fingerprint skipped multimodal components in the weight cache key` | bug,perf | main | - |
| - | [#66416](https://github.com/vllm-project/vllm/pull/66416) `[Transformers backend] Migrate InternLM3, IQuestCoder, EXAONE 3 and GPT-J` |  | main | - |
| - | [#66437](https://github.com/vllm-project/vllm/issues/66437) `[Bug]: HummingLinearKernel (W4A16) computes wrong output for group sizes that don't tile its K-blocks; can_imp` | quant,risk | ? | - |
| - | [#66456](https://github.com/vllm-project/vllm/pull/66456) `[MoE][Kernel] Support MXFP8 in FlashInfer CuteDSL batched experts for DeepEP low-latency` | infra,nvidia,perf,quant | main | - |
| - | [#66466](https://github.com/vllm-project/vllm/pull/66466) `[Perf][Multimodal] Reuse OpenCV capture for video metadata` | perf | main | - |
| - | [#66502](https://github.com/vllm-project/vllm/pull/66502) `[Feature][KV Connector][Mooncake] Support HiSparse host-pool imports` |  | main | - |
| - | [#66581](https://github.com/vllm-project/vllm/pull/66581) `[Model] Add Granite Docling` |  | main | - |
| P0 | [#66586](https://github.com/vllm-project/vllm/pull/66586) `[Bugfix][ROCm] Apply the e4m3fnuz KV-scale factor for compressed-tensors` | bug,quant,rocm | main | - |
| - | [#66683](https://github.com/vllm-project/vllm/pull/66683) `[Docs] keep the prompt prefix cacheable in agent workloads` |  | main | - |
| - | [#66696](https://github.com/vllm-project/vllm/issues/66696) `[Bug][KV Offload] A request with more unstored chunks than the CPU tier is never offloaded ("cannot store chun` |  | ? | - |
| - | [#66698](https://github.com/vllm-project/vllm/issues/66698) `[Bug]: `vllm bench serve --num-warmups` primes the prefix cache, so the first measured request is a cache hit` | perf | ? | - |
| - | [#66701](https://github.com/vllm-project/vllm/pull/66701) `[Bugfix][Benchmark] Keep bench serve warmups and ready check out of the prefix cache` | bug,perf | main | - |
| - | [#66719](https://github.com/vllm-project/vllm/pull/66719) `[Bugfix][KV Offload] Store the chunks that fit when a request exceeds the CPU tier` | bug | main | - |
| - | [#66720](https://github.com/vllm-project/vllm/pull/66720) `[Bugfix] Don't report sibling cache hits in n>1 prefill stats` | bug,perf | main | - |
| - | [#66749](https://github.com/vllm-project/vllm/pull/66749) `[Kernel][MoE] Add FlashInfer CuTe-DSL unquantized MoE backend for Hopper (SM90)` | infra,nvidia,perf,quant | main | - |
| - | [#66752](https://github.com/vllm-project/vllm/pull/66752) `[XPU][LoRA] Use dense GEMM for single-adapter prefill batches` | nvidia | main | - |
| - | [#66805](https://github.com/vllm-project/vllm/pull/66805) `[KV Offload] GDS kv offloading support` |  | main | - |
| - | [#66884](https://github.com/vllm-project/vllm/pull/66884) `[Perf][GLM-5.3-Flash] KDA: planar short conv for chunked prefill on SM10x` | infra,perf | main | - |
| - | [#66926](https://github.com/vllm-project/vllm/pull/66926) `[XPU][CI] Enable v1/engine tests on XPU` | infra,nvidia | main | - |
| - | [#66928](https://github.com/vllm-project/vllm/pull/66928) `[Core][EPD] Fail metadata-only items no EC or KV transfer covers` |  | main | - |
| - | [#66930](https://github.com/vllm-project/vllm/pull/66930) `[Core][EPD] Keep metadata-only items out of the receiver cache` | perf | main | - |
| - | [#66969](https://github.com/vllm-project/vllm/pull/66969) `[KVConnector] Enable HF3FS KV connector on non-CUDA devices` | nvidia | main | - |
| - | [#67012](https://github.com/vllm-project/vllm/issues/67012) `Weight loading: warn (optionally fail) when a single-file checkpoint coexists with an index/shard set in a loc` |  | ? | - |
| - | [#67021](https://github.com/vllm-project/vllm/pull/67021) `[Frontend][ToolParser] Stream Kimi K3 tool arguments incrementally` |  | main | - |
| - | [#67030](https://github.com/vllm-project/vllm/pull/67030) `[Feature] Add encoder cache events` | perf | main | - |
| P1 | [#67039](https://github.com/vllm-project/vllm/pull/67039) `[ROCm][MiniMax-M3.1] All gather in FP4 in TP configs` | quant,rocm | main | - |
| - | [#67062](https://github.com/vllm-project/vllm/pull/67062) `[Bugfix][Model Loader] Warn when ignoring an unindexed model.safetensors` | bug | main | - |
| - | [#67064](https://github.com/vllm-project/vllm/pull/67064) `[KV Connector][NIXL] Cut P/D loads at the Mamba prefix-cache checkpoint` | perf | main | - |
| P0 | [#67074](https://github.com/vllm-project/vllm/pull/67074) `[Bugfix][ROCm][MoRIIO] Skip zeroing READ destinations and wait for their pending copies` | bug,rocm | main | - |
| - | [#67162](https://github.com/vllm-project/vllm/issues/67162) `[Bug]: Gemma 4 placeholder count ignores `do_resize=False`` | bug | ? | - |
| - | [#67166](https://github.com/vllm-project/vllm/pull/67166) `[Bugfix] Don't re-append default custom ops on every `replace()`` | bug,quant,rocm | main | - |
| - | [#67168](https://github.com/vllm-project/vllm/pull/67168) `[Bugfix][Multimodal] Honor Gemma 4 image resize settings` | bug | main | - |
| - | [#67185](https://github.com/vllm-project/vllm/pull/67185) `[Bugfix][HiSparse] Reclaim resident pages before allocating the next prefill chunk` | bug,perf | main | - |
| - | [#67216](https://github.com/vllm-project/vllm/pull/67216) `[Bugfix][ROCm][MoRIIO] READ mode restore the cached recurrent state for hybrid prefixes that end on a block` | bug,rocm | main | - |
| - | [#67218](https://github.com/vllm-project/vllm/pull/67218) `[Bugfix][ROCm][MoRIIO] WRITE mode free prefill blocks released during prefill or under reused transfer id` | bug,infra,rocm | main | - |
| - | [#67227](https://github.com/vllm-project/vllm/issues/67227) `[Performance]: Mamba1 packed prefill sizes the selective scan launch from the total packed length, so many sho` | perf | ? | - |
| - | [#67247](https://github.com/vllm-project/vllm/issues/67247) `[Bug]: Streaming `/inference/v1/generate` ignores `--enable-force-include-usage`: no usage without `stream_opt` | bug | ? | - |
| - | [#67249](https://github.com/vllm-project/vllm/pull/67249) `[Bugfix] Apply --enable-force-include-usage to streaming generate` | bug | main | - |
| - | [#67274](https://github.com/vllm-project/vllm/pull/67274) `[Bugfix][Docker] Keep vLLM's OpenTelemetry versions when installing KV connectors` | bug,infra | main | - |
| - | [#67277](https://github.com/vllm-project/vllm/pull/67277) `[Transformers backend] Migrate A.X-K1 to the Transformers modeling backend` |  | main | - |
| - | [#67283](https://github.com/vllm-project/vllm/pull/67283) `[Transformers backend] Support ROCm AITER fused shared experts` | infra,perf,rocm | main | - |
| - | [#67301](https://github.com/vllm-project/vllm/pull/67301) `[Bugfix][KV Connector] Fix HF3FS storage rank derivation with pipeline parallelism` | bug,infra | main | - |
| - | [#67306](https://github.com/vllm-project/vllm/pull/67306) `[ROCm][Muse Spark] Decode MoE on native routes` | infra,rocm | main | - |
| - | [#67340](https://github.com/vllm-project/vllm/pull/67340) `[Spec Decode][ROCm][Muse Spark] FP8 DSpark draft through the speculative config` | infra,quant,rocm | main | - |
| - | [#67349](https://github.com/vllm-project/vllm/pull/67349) `[Model][PP] Build input embeddings, final norms and LM heads only on the pipeline stages that use them` | infra | main | - |
| - | [#67382](https://github.com/vllm-project/vllm/pull/67382) `[ROCm][Spec Decode][Muse Spark] Fuse the DSpark Markov sampling steps` | infra,perf,rocm | main | - |
| - | [#67413](https://github.com/vllm-project/vllm/pull/67413) `[Bugfix][Quantization] Keep checkpoint-excluded routed experts unquantized under moe_wna16` | bug,quant | main | - |
| - | [#67428](https://github.com/vllm-project/vllm/pull/67428) `[XPU][CI] Build and reuse XPU base image across CI runs` | infra,nvidia | main | - |
| - | [#67443](https://github.com/vllm-project/vllm/pull/67443) `[Docs][ROCm] Add Step-5-Preview recipe for MI325X and MI355X` | infra,rocm | main | - |
| - | [#67470](https://github.com/vllm-project/vllm/pull/67470) `[CI] Shard the Arm CPU tests automatically (slowest Arm job 20.5 → ~15.5 min)` | infra | main | - |
| - | [#67539](https://github.com/vllm-project/vllm/pull/67539) `[Feature][DSv4.1] Engram pool: split Engram tables across engines over NVLink or RDMA` | infra | main | - |
| - | [#67550](https://github.com/vllm-project/vllm/pull/67550) `[ROCm][Model][Perf] Fold the k_out dequant and fp8 query quant into the QK-norm+RoPE+KV-cache fusion for ROCM_` | perf,quant,rocm | main | - |
| - | [#67572](https://github.com/vllm-project/vllm/pull/67572) `[Doc] Make CUDA 13 the default in the GPU install guide` | nvidia | main | - |
| - | [#67575](https://github.com/vllm-project/vllm/issues/67575) `[Bug]: flashinfer_cutlass MoE hits cudaErrorIllegalAddress at startup with --data-parallel-size 2 (EP16); fine` | nvidia,quant | ? | - |
| - | [#67589](https://github.com/vllm-project/vllm/pull/67589) `[BUG] Fix async EPLB worker shutdown ordering` | bug,infra | main | - |
| - | [#67648](https://github.com/vllm-project/vllm/pull/67648) `[Bugfix][Transformers] Preserve received hidden states on later pipeline stages` | bug,infra | main | - |
| - | [#67680](https://github.com/vllm-project/vllm/pull/67680) `[KV Connector][NIXL] Exclude indexer backends from the compatibility hash` |  | main | - |
| - | [#67687](https://github.com/vllm-project/vllm/pull/67687) `[Bugfix][Kernel] Fix int8 CUTLASS scaled_mm on SM89 with VLLM_BATCH_INVARIANT=1` | bug,nvidia,perf,quant | main | - |
| - | [#67700](https://github.com/vllm-project/vllm/pull/67700) `[Rust Frontend] Implement engine-free raw-JSON gRPC Render RPC (#65503)` |  | main | - |
| - | [#67755](https://github.com/vllm-project/vllm/issues/67755) `[Bug]: Tekken Mistral tokenizers garble emoji and other multi-byte characters when special tokens are kept` | bug | ? | - |
| - | [#67782](https://github.com/vllm-project/vllm/pull/67782) `[Bugfix][CPU] Skip unused embedding packs and refresh tied LM heads` | bug,infra | main | - |
| - | [#67790](https://github.com/vllm-project/vllm/issues/67790) `[Bug]: /pooling always returns 400 on embedding servers with enable_chunked_processing` |  | ? | - |
| - | [#67791](https://github.com/vllm-project/vllm/pull/67791) `[Bugfix][Pooling] Don't run chunked post-processing for /pooling` | bug | main | - |
| - | [#67798](https://github.com/vllm-project/vllm/pull/67798) `[Feature] Encoder-only attention hooks for model-owned layouts` |  | main | - |
| - | [#67814](https://github.com/vllm-project/vllm/pull/67814) `[Bugfix][Tokenizer] Route skip_special_tokens=False through Tekken byte fallback (#67755)` | bug | main | - |
| - | [#67857](https://github.com/vllm-project/vllm/pull/67857) `[Recipe][ROCm] MiniMax-M3.1-Flash MI355X AgentX PD disaggregation over Mooncake` | infra,rocm | main | - |
| - | [#67942](https://github.com/vllm-project/vllm/pull/67942) `[Bugfix][UMBP] Restore Mamba hybrid prefixes at boundaries inside attention blocks` | bug | main | - |
| - | [#67944](https://github.com/vllm-project/vllm/pull/67944) `[Perf][UMBP] Default the embedded DRAM pool to 0.99/0.97 eviction watermarks` | perf | main | - |
| - | [#67945](https://github.com/vllm-project/vllm/pull/67945) `[Bugfix][Rust Frontend] Recover from per-peer ZMQ errors` | bug | main | - |
| - | [#67952](https://github.com/vllm-project/vllm/pull/67952) `[Bugfix][KV Offload] Requeue CPU prefixes tail first in SimpleCPUOffload` | bug | main | - |
| - | [#67957](https://github.com/vllm-project/vllm/pull/67957) `[Bugfix][Mooncake] Stop reloading from the store after a failed load` | bug | main | - |
| - | [#67961](https://github.com/vllm-project/vllm/pull/67961) `[KV Offload] Add access_mode (read\|write\|readwrite)` |  | main | - |
| - | [#67962](https://github.com/vllm-project/vllm/issues/67962) `[Bug]: Muse-Spark-Open emits tool names like `Bash.command`; the `muse` parser passes them through, so no tool` |  | ? | - |
| - | [#67972](https://github.com/vllm-project/vllm/pull/67972) `[Bugfix][Tool Parser][Rust Frontend] Muse: map `<tool>.<suffix>` back to a registered bare tool` | bug | main | - |
| - | [#67977](https://github.com/vllm-project/vllm/pull/67977) `[CI][ROCm] Transcendental, reduction and MFMA bounds for specialized decode (T1 of #68016)` | infra,rocm | main | - |
| - | [#67994](https://github.com/vllm-project/vllm/pull/67994) `[Core] Resolve the Mamba block size from the KV cache specs of all pipeline stages` | bug,perf | main | - |
| - | [#67998](https://github.com/vllm-project/vllm/pull/67998) `[Core][PP][KV Connector] Expose per-stage KV cache metadata to connectors` | perf | main | - |
| - | [#68004](https://github.com/vllm-project/vllm/issues/68004) `[Bug]: #67743 — LLaVA-OneVision crashes when videos have different frame counts` | bug | ? | - |
| - | [#68006](https://github.com/vllm-project/vllm/pull/68006) `[Refactor] Use `FULL` instead of `NONE` during MR V2 full-graph capture` | nvidia | main | - |
| P1 | [#68012](https://github.com/vllm-project/vllm/pull/68012) `[ROCm] Warm the AITER FA extend kernels from the attention backend` | perf,rocm | main | - |
| - | [#68023](https://github.com/vllm-project/vllm/issues/68023) `[Bug]: Rust frontend (vllm-rs) keeps the default 1024 open-file limit and fails accept under load` |  | ? | - |
| - | [#68036](https://github.com/vllm-project/vllm/pull/68036) `[CI/Build][NVIDIA] Use PyTorch's cu135 nightly for Rubin and document the ptxas 13.5.37 SM107 workaround` | infra,nvidia | main | - |
| - | [#68037](https://github.com/vllm-project/vllm/pull/68037) `[Bugfix] Honor DecisionLimits.labeled in /v1/decisions` | bug | main | - |
| - | [#68041](https://github.com/vllm-project/vllm/pull/68041) `[RL][Model Loader] Reload directly by default with weight updates (VLLM_RELOAD_MODE=auto)` | nvidia,quant,rocm | main | - |
| - | [#68073](https://github.com/vllm-project/vllm/pull/68073) `[Bugfix][Rust Frontend] Accept strict tools without parameters` | bug | main | - |
| - | [#68074](https://github.com/vllm-project/vllm/pull/68074) `[Perf] Decouple DeepSeek V3.2 attention sequence parallelism from ShardQ` | infra,perf | main | - |
| - | [#68103](https://github.com/vllm-project/vllm/pull/68103) `[Bugfix][Model] Port Mistral Large 4 NVIDIA indexer cache to get_kv_cache_config` | bug,nvidia,perf | main | - |
| - | [#68108](https://github.com/vllm-project/vllm/pull/68108) `[Bugfix][XPU] Honor user block size for sliding-window layers on XPU` | bug,nvidia | main | - |
| - | [#68112](https://github.com/vllm-project/vllm/pull/68112) `[Bugfix][Structured Output] Preserve the first reasoning boundary in speculative drafts` | bug | main | - |
| - | [#68120](https://github.com/vllm-project/vllm/pull/68120) `[Bugfix][Quantization] Load quantized Qwen3-Next MoE gate from INC/AutoRound checkpoints` | bug,quant | main | - |
| - | [#68136](https://github.com/vllm-project/vllm/pull/68136) `[ZenCPU][CI] Push the zen CPU image so the zen5 tests can reuse it` | infra | main | - |
| - | [#68143](https://github.com/vllm-project/vllm/pull/68143) `[Bugfix][Rust Frontend] Keep response_format in chat /tokenize` | bug | main | - |
| - | [#68165](https://github.com/vllm-project/vllm/issues/68165) `[Bug]: DeepSeek V4.1 eager image span assembly triggers GPU sync guard on SM80` |  | ? | - |
| - | [#68176](https://github.com/vllm-project/vllm/pull/68176) `[Fast Start] Support ModelOpt INT8 pre-processed weights` | quant | main | - |
| - | [#68177](https://github.com/vllm-project/vllm/pull/68177) `[Model] Remove Mamba1 models and kernels` | infra,perf,quant | main | - |
| - | [#68198](https://github.com/vllm-project/vllm/pull/68198) `[Model] Add Nemotron Shortcut (text, MTP, vision-language)` | infra,nvidia,perf | main | - |
| - | [#68206](https://github.com/vllm-project/vllm/pull/68206) `[Benchmark][Hybrid] Add a microbenchmark for the mamba state-copy kernel` | perf | main | - |
| - | [#68210](https://github.com/vllm-project/vllm/pull/68210) `[Fast Start] Add VMM IPC backend support for preload daemon` | infra,nvidia | main | - |
| - | [#68223](https://github.com/vllm-project/vllm/pull/68223) `[Bugfix][Frontend] Raise the RLIMIT_NOFILE soft limit at vllm-rs startup` | bug | main | - |
| - | [#68227](https://github.com/vllm-project/vllm/pull/68227) `[Bugfix][NIXL] Don't invalidate a disconnected engine whose agents are gone` | bug | main | - |
| - | [#68245](https://github.com/vllm-project/vllm/pull/68245) `[Security] Reject ICNS image inputs before decoding` |  | main | - |
| - | [#68248](https://github.com/vllm-project/vllm/pull/68248) `[Bugfix] Fix AFMoE router precision and output-head loading` | bug,infra | main | - |
| - | [#68249](https://github.com/vllm-project/vllm/pull/68249) `[Security] Share media byte budgets across batched requests` |  | main | - |
| - | [#68269](https://github.com/vllm-project/vllm/issues/68269) `[Bug]: Qwen3-VL video pruning: text and decode positions after a video are wrong when the video is a prefix-ca` | perf | ? | - |
| - | [#68270](https://github.com/vllm-project/vllm/pull/68270) `[Bugfix][Multimodal] Fix Qwen3-VL M-RoPE input positions after a pruned video` | bug | main | - |
| - | [#68277](https://github.com/vllm-project/vllm/issues/68277) `[Bug]: Kimi close-then-reopen speculative drafts can bypass required JSON masks` |  | ? | - |
| - | [#68308](https://github.com/vllm-project/vllm/pull/68308) `[XPU] Flatten N-D input in XPU W8A16 FP8 linear kernel` | nvidia,perf,quant | main | - |
| - | [#68314](https://github.com/vllm-project/vllm/pull/68314) `[Bugfix][EC Connector] Keep marker token embeddings for pruned Qwen3-VL video on encoder-only instances` | bug,infra | main | - |
| - | [#68317](https://github.com/vllm-project/vllm/pull/68317) `[Bugfix][Multimodal] Pass image kwargs through the OpenCUA processor` | bug | main | - |
| - | [#68318](https://github.com/vllm-project/vllm/pull/68318) `[XPU][Tests] Run Triton-only ReplaySSM/SSU tests on XPU` | infra,nvidia,rocm | main | - |
| - | [#68321](https://github.com/vllm-project/vllm/pull/68321) `[Perf] Enable native small-head FlashMLA kernels for HYV4/V4-Flash on SM90` | infra,nvidia,perf | main | - |
| - | [#68351](https://github.com/vllm-project/vllm/pull/68351) `[Bugfix][Model Loader] Prefetch the whole checkpoint into every node's page cache` | bug,perf | main | - |
| - | [#68354](https://github.com/vllm-project/vllm/pull/68354) `[XPU][CI] Expand more entrypoints in Intel GPU CI` | infra,nvidia | main | - |
| - | [#68357](https://github.com/vllm-project/vllm/pull/68357) `[Bugfix][KV Connector][Mooncake] Keep extensible KV with RDMA-capable peermem allocations` | bug,nvidia | main | - |
| - | [#68365](https://github.com/vllm-project/vllm/pull/68365) `[HY4 Flash] Allow fp8_ds_mla KV cache on Flash sliding-window MLA` | infra,nvidia,perf,quant | main | - |
| - | [#68368](https://github.com/vllm-project/vllm/pull/68368) `[Feature][GDN] Reuse Qwen GDN for OLMo Hybrid prefill checkpoints` | infra | main | - |
| - | [#68374](https://github.com/vllm-project/vllm/pull/68374) `[Bugfix][ROCm][MoRIIO] Skip layers sharing another layer's KV cache in WRITE mode` | bug,perf,rocm | main | - |
| - | [#68406](https://github.com/vllm-project/vllm/pull/68406) `[Rust Frontend] Reject a missing completions prompt with Python's message` |  | main | - |
| - | [#68407](https://github.com/vllm-project/vllm/pull/68407) `[Rust Frontend] Treat an undefined value's length as 0 in chat templates` |  | main | - |
| - | [#68408](https://github.com/vllm-project/vllm/pull/68408) `[Rust Frontend] Support allowed_tools tool_choice` |  | main | - |
| - | [#68409](https://github.com/vllm-project/vllm/pull/68409) `[Rust Frontend] Accept --enable-offline-docs, --aggregate-engine-logging and --uvicorn-log-level as no-ops` |  | main | - |
| - | [#68431](https://github.com/vllm-project/vllm/issues/68431) `[Bug]: cudagraph_copy_inputs reuses an incompatible static buffer and crashes phi-2 initialization` | bug | ? | - |
| - | [#68433](https://github.com/vllm-project/vllm/issues/68433) `[Bug]: enabling OTLP tracing with offline LLM default statistics settings crashes request completion` | bug | ? | - |
| - | [#68447](https://github.com/vllm-project/vllm/pull/68447) `[Model] Add native ShieldGemma 2 support for /classify` |  | main | - |
| - | [#68451](https://github.com/vllm-project/vllm/pull/68451) `[Perf][KV Offload] Avoid waking idle FS workers on job completion` | perf | main | - |
| - | [#68460](https://github.com/vllm-project/vllm/pull/68460) `[Bugfix][Fast Start] Keep the source daemon up when the compiled cache cannot be published` | bug,infra,perf | main | - |
| - | [#68477](https://github.com/vllm-project/vllm/pull/68477) `[Frontend][Multimodal] Load processed multimodal tensors from S3 in /inference/v1/generate` |  | main | - |
| - | [#68479](https://github.com/vllm-project/vllm/pull/68479) `[Bugfix][Offload] Offload Transformers backend vision towers with --cpu-offload-gb` | bug | main | - |
| - | [#68488](https://github.com/vllm-project/vllm/pull/68488) `[Bugfix][Rust Frontend] Keep the most likely candidate's logprob when /v1/completions top_logprobs keys collid` | bug | main | - |
| - | [#68521](https://github.com/vllm-project/vllm/pull/68521) `[Bugfix][Kernel] Restrict `TRITON_ATTN` tensor-descriptor path to XPU` | bug,nvidia,perf | main | - |
| - | [#68527](https://github.com/vllm-project/vllm/pull/68527) `[ROCm][CI] Give apt a longer retry window in ROCm image builds` | infra,rocm | main | - |
| - | [#68528](https://github.com/vllm-project/vllm/pull/68528) `[ROCm][CI] Don't run every AMD step on files only the CUDA build reads` | infra,nvidia,rocm | main | - |
| - | [#68554](https://github.com/vllm-project/vllm/pull/68554) `[Bugfix][ROCm] Give EngineCore the cleanup grace window when shutdown has no budget` | bug,rocm | main | - |
| - | [#68571](https://github.com/vllm-project/vllm/pull/68571) `[ROCm][CI] Run test_preprocess_error_handling in its own AMD step` | infra,rocm | main | - |
| - | [#68583](https://github.com/vllm-project/vllm/pull/68583) `[Bugfix][Multimodal] Size video placeholders from the processor's sampled output in LLaVA, Qwen3-VL, Molmo2 an` | bug | main | - |
| - | [#68587](https://github.com/vllm-project/vllm/issues/68587) `[Bug]: Manual FlashInfer all-reduce + RMSNorm bypasses batch-invariant dispatch` | nvidia,quant | ? | - |
| - | [#68600](https://github.com/vllm-project/vllm/pull/68600) `[Bugfix] Honor batch invariance in manual FlashInfer norm fusion` | bug,infra,nvidia,perf | main | - |
| - | [#68601](https://github.com/vllm-project/vllm/issues/68601) `[Bug]:  `/v1/completions` with `echo` + `logprobs` returns HTTP 500 `IndexError: list index out of range` when` | bug | ? | - |
| - | [#68605](https://github.com/vllm-project/vllm/pull/68605) `[Bugfix] Pad prompt logprobs of completions aborted mid-prefill` | bug | main | - |
| - | [#68606](https://github.com/vllm-project/vllm/pull/68606) `[Feature][EPLB] Run async policy computation in a persistent subprocess` | infra,perf | main | - |
| - | [#68614](https://github.com/vllm-project/vllm/pull/68614) `[Core][PP] Admit new requests past idle empty steps, and size prefill microbatches from the backlog` | perf | main | - |
| - | [#68617](https://github.com/vllm-project/vllm/pull/68617) `[CI][XPU] Add Hybrid SSM NixlConnector PD prefix cache test to Intel CI` | infra,nvidia,perf | main | - |
| - | [#68618](https://github.com/vllm-project/vllm/pull/68618) `[XPU][CI] revert skipped cases v1/worker` | infra,nvidia | main | - |
| - | [#68622](https://github.com/vllm-project/vllm/pull/68622) `[Model][LoRA] Serve native Transformers GTE rerankers and their LoRA adapters` |  | main | - |
| - | [#68623](https://github.com/vllm-project/vllm/pull/68623) `[Bugfix][Multimodal] Match multimodal token counts to the processor for Unlimited-OCR, DeepSeek-OCR, MiniCPM-V` | bug | main | - |
| - | [#68624](https://github.com/vllm-project/vllm/pull/68624) `[XPU] quick fix for _compact_sampling_mask_xpu` | bug,nvidia | main | - |
| - | [#68626](https://github.com/vllm-project/vllm/pull/68626) `[XPU][Doc] Add vllm-xpu-kernels find-links to wheel install commands` | nvidia,perf | main | - |
| - | [#68647](https://github.com/vllm-project/vllm/issues/68647) `[Bug]: DSV4.1 Model weight memory increased from ~47 GiB to ~60 GiB per GPU between two nightlies (11.12 night` | bug,nvidia | ? | - |
| - | [#68651](https://github.com/vllm-project/vllm/pull/68651) `[HY4 Flash][Spec Decode] Allow DecodeBenchConnector and synthetic DFly acceptance` | infra,perf | main | - |
| - | [#68653](https://github.com/vllm-project/vllm/pull/68653) `[XPU][CI]Move BMG Engine (1 GPU) on k8s to avoid random hang` | bug,infra,nvidia | main | - |
| - | [#68659](https://github.com/vllm-project/vllm/pull/68659) `[Bugfix] Fix InstantTensor loading for HY4 Flash Engram weights` | bug | main | - |
| - | [#68660](https://github.com/vllm-project/vllm/pull/68660) `[Bugfix][KV Offload][P2P] Keep unconsumed lookup answers across a fetch` | bug | main | - |
| - | [#68661](https://github.com/vllm-project/vllm/pull/68661) `[HY4 Flash][MoE] Allow passthrough all2all backend with DP` | infra | main | - |
| - | [#68664](https://github.com/vllm-project/vllm/pull/68664) `[Bugfix][Pooling] Apply --default-chat-template-kwargs to pooling chat requests` | bug | main | - |
| - | [#68667](https://github.com/vllm-project/vllm/pull/68667) `[Frontend] Classify errors in offline LLM APIs` |  | main | - |
| - | [#68668](https://github.com/vllm-project/vllm/issues/68668) `[Bug]: [HiSparse] GLM-5.3-Flash with fp8_ds_mla KV fails at the first prefill on Hopper (AssertionError in HiS` | bug,nvidia | ? | - |
| - | [#68672](https://github.com/vllm-project/vllm/pull/68672) `[Bugfix][Rust Frontend] Skip the engine's LRU multimodal cache under vllm-rs` | bug,perf | main | - |
| - | [#68673](https://github.com/vllm-project/vllm/pull/68673) `[Perf][Mamba] Export ShortConv (LFM2/LFM3) prefill checkpoints` | perf | main | - |
| - | [#68674](https://github.com/vllm-project/vllm/pull/68674) `[Bugfix][Tracing] Collect request stats when OTLP tracing is enabled` | bug,perf | main | - |
| - | [#68684](https://github.com/vllm-project/vllm/pull/68684) `[Qwen4Exp] Share FP8 PLE tables over NVLink and RDMA` | quant | main | - |
| - | [#68685](https://github.com/vllm-project/vllm/pull/68685) `[Engram] Back NVLink peer shards with Grace EGM` |  | main | - |
| - | [#68689](https://github.com/vllm-project/vllm/pull/68689) `[Bugfix] Fix hy-v4 mxfp4dfly, data-parallel and cudagraph_mm_encoder, reasoning_parser error` | bug,nvidia,quant | main | - |
| - | [#68702](https://github.com/vllm-project/vllm/pull/68702) `[Model] Voxtral: drop the unused model field from TranscriptionRequest` |  | main | - |
| - | [#68724](https://github.com/vllm-project/vllm/pull/68724) `[Transformers backend] Trace decorated forwards and pin `cache` in the fx tracer` | infra,perf | main | - |
| - | [#68725](https://github.com/vllm-project/vllm/issues/68725) `[Bug]: HiSparse loses cached prefixes after long requests, far below host-pool capacity (0% hits on re-sent 60` | bug | ? | - |
| - | [#68728](https://github.com/vllm-project/vllm/pull/68728) `[Transformers backend] Migrate SarvamMLA and SarvamMoE` |  | main | - |
| - | [#68737](https://github.com/vllm-project/vllm/pull/68737) `[Bugfix][Kimi-K2.5] Cast ViT time_weight to the pos-emb dtype for video chunks` | bug | main | - |
| - | [#68738](https://github.com/vllm-project/vllm/pull/68738) `[Bugfix][Kimi-K2.5] Keep one vision_chunk UUID per item when rebuilding` | bug | main | - |
| - | [#68739](https://github.com/vllm-project/vllm/pull/68739) `[Bugfix][Multimodal] Size rope_2d DP vision outputs from the spatial grid` | bug | main | - |
| - | [#68742](https://github.com/vllm-project/vllm/pull/68742) `[Bugfix][NIXL] Tile whole kernel rows of groups to persist logical block for drafter blocks` | bug,perf | main | - |
| - | [#68747](https://github.com/vllm-project/vllm/pull/68747) `[HiSparse] Share the host pool per node under multi-node TP` | perf | main | - |
| P1 | [#68749](https://github.com/vllm-project/vllm/pull/68749) `[Bugfix][ROCm] Fix a cross-wave race in the batched kpool decode update` | bug,risk,rocm | main | - |
| - | [#68754](https://github.com/vllm-project/vllm/pull/68754) `[Bugfix] Map only encoded items in multimodal tower/connector LoRA` | bug | main | - |
| - | [#68755](https://github.com/vllm-project/vllm/pull/68755) `[Kernel] Fix the bad fallback config in the ll_fp32w router GEMM` | bug,perf | main | - |
| - | [#68760](https://github.com/vllm-project/vllm/pull/68760) `[Benchmark] Add decisions backends to vllm bench serve` | perf | main | - |
| - | [#68766](https://github.com/vllm-project/vllm/pull/68766) `[Rust Frontend] Stream Muse tool-call arguments` |  | main | - |
| - | [#68770](https://github.com/vllm-project/vllm/pull/68770) `[Model][PERF] HY4 Flash Improvement` | infra,perf | main | - |
| - | [#68776](https://github.com/vllm-project/vllm/pull/68776) `[Bugfix][Multimodal] Nemotron 3.5 Super VL: size video frames from the image processor config` | bug | main | - |
| - | [#68780](https://github.com/vllm-project/vllm/pull/68780) `[Misc] Trim get_decode_stream_seed docstring` |  | main | - |
| - | [#68781](https://github.com/vllm-project/vllm/pull/68781) `[Bugfix][Frontend] Hoist `additional_tools` input items into Responses tools` | bug | main | - |
| - | [#68782](https://github.com/vllm-project/vllm/pull/68782) `[Bugfix][Attention] Avoid GPU<->CPU sync in FlashInfer XQA ragged draft mask` | bug,nvidia | main | - |
| - | [#68785](https://github.com/vllm-project/vllm/pull/68785) `[HiSparse] Store one copy of the offloaded indexer across TP ranks` |  | main | - |
| - | [#68789](https://github.com/vllm-project/vllm/pull/68789) `[Misc] Remove --disable-cascade-attn past its removal version` |  | main | - |
| - | [#68790](https://github.com/vllm-project/vllm/pull/68790) `[CI] Free torch.compile state between tests in compile pass tests` | infra | main | - |
| - | [#68793](https://github.com/vllm-project/vllm/pull/68793) `[Model] Use upstream Falcon and RADIO configs at the Transformers 5.16 floor` |  | main | - |
| - | [#68798](https://github.com/vllm-project/vllm/pull/68798) `[Spec Decode] Derive speculator behavior from SpeculatorConfig instead of method checks` | perf,rocm | main | - |
| - | [#68799](https://github.com/vllm-project/vllm/pull/68799) `[Bugfix][Scheduler] Free consumed encoder inputs at schedule time (simplifies #67385)` | bug | main | - |
| - | [#68802](https://github.com/vllm-project/vllm/pull/68802) `[Bugfix] Apply the video processor frame caps when loading videos` | bug | main | - |
| - | [#68808](https://github.com/vllm-project/vllm/pull/68808) `[Rust Frontend] Serve Nemotron VL and Omni multimodal inputs` |  | main | - |
| - | [#68814](https://github.com/vllm-project/vllm/pull/68814) `[Bugfix][MoE] Swizzle mxfp8 activation scales after DP/EP dispatch for FlashInfer CUTLASS` | bug,nvidia,quant | main | - |
| - | [#68815](https://github.com/vllm-project/vllm/pull/68815) `[CI] Use real hash initialization in KV handshake tests` | infra | main | - |
| - | [#68817](https://github.com/vllm-project/vllm/issues/68817) `[Bug]: SM120 FlashInfer sparse MLA cannot select dense-MHA prefill` | bug,nvidia | ? | - |
| - | [#68820](https://github.com/vllm-project/vllm/pull/68820) `[HiSparse] Reuse finished requests' GPU copies before cached prefixes` | perf | main | - |
| - | [#68827](https://github.com/vllm-project/vllm/pull/68827) `[Spec Decode] Support anchor-first (sample_from_anchor) DFlash/DFlash2 drafts` | infra | main | - |
| - | [#68829](https://github.com/vllm-project/vllm/pull/68829) `[ROCm][CI] Retry ROCm image builds when a package mirror still fails after apt's retries` | infra,rocm | main | - |
| - | [#68831](https://github.com/vllm-project/vllm/pull/68831) `[Perf][Multimodal] Encoder CUDA graphs for the Qwen3-Omni / Qwen3-ASR audio tower` | nvidia,perf | main | - |
| - | [#68832](https://github.com/vllm-project/vllm/pull/68832) `[Bugfix][Multimodal] Qwen3-VL: accept integer per-video fps lists` | bug | main | - |
| - | [#68833](https://github.com/vllm-project/vllm/issues/68833) `[Bug]: The faulthandler.dump_traceback used in the Watchdog can print stack traces for only 100 threads.` | bug | ? | - |
| - | [#68836](https://github.com/vllm-project/vllm/pull/68836) `[Bugfix][KV Offload] Offload the prompt tail of every attention group` | bug | main | - |
| P1 | [#68839](https://github.com/vllm-project/vllm/pull/68839) `[Model][ROCm] Hy4 and Hy4-Flash enablement and recipe on ROCm` | infra,nvidia,rocm | main | - |
| - | [#68840](https://github.com/vllm-project/vllm/pull/68840) `[CI] Move B200 DeepEP v2 MoE DP integration to nightly` | infra,nvidia | main | - |
| - | [#68841](https://github.com/vllm-project/vllm/pull/68841) `[Rust Frontend] Gate opt-in features at startup through typed flags` | infra | main | - |
| - | [#68842](https://github.com/vllm-project/vllm/pull/68842) `[Perf][Qwen4Exp] QSA: sm_100 split-K launch configs for small batches` | perf | main | - |
| - | [#68844](https://github.com/vllm-project/vllm/pull/68844) `[Recipe] Add HY4` | infra | main | - |
| - | [#68852](https://github.com/vllm-project/vllm/pull/68852) `[Bugfix][Pooling] Let chunked embeddings truncate above max_model_len` | bug,risk | main | - |
| - | [#68857](https://github.com/vllm-project/vllm/pull/68857) `[Bugfix][Multimodal] Normalize negative-stride video inputs` | bug | main | - |
| - | [#68858](https://github.com/vllm-project/vllm/pull/68858) `[XPU] add modelopt_mxfp8 quantization format` | nvidia,quant | main | - |
| - | [#68859](https://github.com/vllm-project/vllm/pull/68859) `[Bugfix][Benchmark] Forward --seed to the spec_bench and speed_bench datasets` | bug,perf | main | - |
| - | [#68864](https://github.com/vllm-project/vllm/pull/68864) `[Recipe] Inkling 2 Small: serve from nightly and add Hopper (H200)` | infra,nvidia | main | - |
| - | [#68867](https://github.com/vllm-project/vllm/pull/68867) `[CI] Decouple LoRA layer tests from GLM model imports` | infra | main | - |
| - | [#68870](https://github.com/vllm-project/vllm/issues/68870) `[Bug]: Qwen3.5 BF16 crashes with DEBUG logging on GB10: CUDA graph capture/replay input mismatch (v0.34.0)` | bug,nvidia,quant | ? | - |
| - | [#68875](https://github.com/vllm-project/vllm/pull/68875) `[Model] Register public HY4 checkpoint and update supported models` |  | main | - |
| - | [#68881](https://github.com/vllm-project/vllm/pull/68881) `[CI][XPU] Fix Engram peer group test capability` | bug,infra,nvidia | main | - |
| - | [#68883](https://github.com/vllm-project/vllm/pull/68883) `[CI] Skip HYV4Flash in PP equivalence below Hopper` | infra,nvidia | main | - |
| - | [#68884](https://github.com/vllm-project/vllm/pull/68884) `[CI] Use test runner for sampling and LoRA tests` | infra | main | - |
| - | [#68887](https://github.com/vllm-project/vllm/pull/68887) `[CI] Use a uv-managed Python in the Python 3.12 smoke test` | infra | main | - |
| - | [#68893](https://github.com/vllm-project/vllm/issues/68893) `[RFC]: Fault-tolerant sharded RDT weight sync: continue on surviving inference engines` |  | ? | - |
| - | [#68900](https://github.com/vllm-project/vllm/pull/68900) `[Multimodal] Deprecate `VLLM_OBJECT_STORAGE_SHM_BUFFER_NAME` env var` |  | main | - |
| - | [#68901](https://github.com/vllm-project/vllm/pull/68901) `[Recipes][XPU] Add validated 8192-token context defaults for some Qwen, Nemotron-3-Nano,  and GPT-OSS models o` | infra,nvidia | main | - |
| - | [#68904](https://github.com/vllm-project/vllm/pull/68904) `[Security] Bound the number of batch chat conversations` |  | main | - |
| - | [#68907](https://github.com/vllm-project/vllm/pull/68907) `[Security] Stop Responses input validation after the first invalid item` |  | main | - |
| - | [#68910](https://github.com/vllm-project/vllm/pull/68910) `[Rust Frontend] Unload a LoRA adapter an engine already evicted` |  | main | - |
| - | [#68911](https://github.com/vllm-project/vllm/pull/68911) `[Rust Frontend] Prefer tokenizer.json over tekken.json` |  | main | - |
| - | [#68912](https://github.com/vllm-project/vllm/pull/68912) `[Rust Frontend] Fail at launch for multimodal models the Rust frontend cannot serve` | infra | main | - |
| - | [#68913](https://github.com/vllm-project/vllm/pull/68913) `[Rust Frontend] List valid model aliases when a model is not found` |  | main | - |
| - | [#68914](https://github.com/vllm-project/vllm/issues/68914) `[Bug]: /v1/decisions reads `predicate` as a lettered choice, unlike /v1/systemone `noul`` |  | ? | - |
| - | [#68917](https://github.com/vllm-project/vllm/pull/68917) `[Bugfix][Frontend] Read /v1/decisions predicates like /v1/systemone noul questions` | bug | main | - |
| - | [#68921](https://github.com/vllm-project/vllm/pull/68921) `[Perf][Model] Export ZAYA1 CCA prefill checkpoints` | perf | main | - |
| - | [#68922](https://github.com/vllm-project/vllm/pull/68922) `[Bugfix][Rust Frontend] glm5_next: render developer messages like the HF renderer` | bug | main | - |
| - | [#68923](https://github.com/vllm-project/vllm/pull/68923) `[Bugfix][Rust Frontend] Apply the configurable request size limit to gRPC messages` | bug | main | - |
| - | [#68924](https://github.com/vllm-project/vllm/pull/68924) `[Bugfix] call sys._current_frames() to dump callstack` | bug | main | - |
| - | [#68933](https://github.com/vllm-project/vllm/pull/68933) `[Rust Frontend] Consolidate request validation, retire `validator`, and complete `Error::param()`` |  | main | - |
| - | [#68934](https://github.com/vllm-project/vllm/pull/68934) `[Core][KV Cache] Fail fast when explicit prefix_match_unit falls back to whole-block hits` | perf | main | - |
| - | [#68944](https://github.com/vllm-project/vllm/pull/68944) `[Bugfix] Fix oversized piecewise CUDA graphs for Gemma3n cross-decoder` | bug,nvidia | main | - |
| - | [#68948](https://github.com/vllm-project/vllm/pull/68948) `[Model] Use upstream DeepseekV32Config and fix DeepSeek-V3.2 NVFP4 loading` | bug,infra,quant | main | - |
| - | [#68962](https://github.com/vllm-project/vllm/pull/68962) `[KV Offload] Return pending work, events and stats from on_schedule_end` |  | main | - |
| - | [#68965](https://github.com/vllm-project/vllm/pull/68965) `[ROCm][CI] Check the MLA W_UV kernel through a Triton launch hook` | infra,perf,rocm | main | - |
| - | [#68967](https://github.com/vllm-project/vllm/pull/68967) `[Bugfix][HiSparse] Emit the prefill staging plan without a dense prefill backend` | bug,rocm | main | - |
| - | [#68968](https://github.com/vllm-project/vllm/pull/68968) `[MoE][FP8] Let out-of-tree platforms register FP8 MoE experts` | quant | main | - |
| - | [#68969](https://github.com/vllm-project/vllm/pull/68969) `[Rust Frontend] Support DeepSeek V4 completion suffixes` |  | main | - |
| - | [#68971](https://github.com/vllm-project/vllm/pull/68971) `[XPU] skip not applied tests in lora/test_layer.py and test_config.py on XPU` | infra,nvidia | main | - |
| - | [#68974](https://github.com/vllm-project/vllm/pull/68974) `[Rust Frontend] Keep each scheduler metric group in one place` |  | main | - |
| - | [#68975](https://github.com/vllm-project/vllm/pull/68975) `[Model] Use upstream Transformers configs for Inkling` |  | main | - |
| - | [#68976](https://github.com/vllm-project/vllm/pull/68976) `[Model] Add masked_token_ids to never sample given tokens` |  | main | - |
| - | [#68981](https://github.com/vllm-project/vllm/pull/68981) `[Docs] Add stecasta to reviewers` |  | main | - |
| - | [#68986](https://github.com/vllm-project/vllm/pull/68986) `[CI] Warm the Triton autotune cache in the MTP sharded-sampling test` | infra,perf,rocm | main | - |
| - | [#68987](https://github.com/vllm-project/vllm/pull/68987) `Revert "[ROCm][CI] Retarget `mi300_dpx` jobs to `mi300_1` queue temporarily"` | infra,rocm | main | - |
| - | [#68989](https://github.com/vllm-project/vllm/pull/68989) `[Bugfix] Reject stop strings when the generate server has no tokenizer` | bug | main | - |
| - | [#68991](https://github.com/vllm-project/vllm/pull/68991) `[Build] Relax PyNvVideoCodec pin to >=2.2.4 to resolve CVEs` | infra | main | - |
| - | [#69001](https://github.com/vllm-project/vllm/pull/69001) `[Perf][GLM-5.3-Flash] Enable fused all-reduce + mHC + RMSNorm on Hopper, 8.7%E2E Throughput Improvement` | infra,nvidia,perf | main | - |
| - | [#69002](https://github.com/vllm-project/vllm/pull/69002) `[Bugfix][Quantization] torchao: apply each fused shard's AWQ act_pre_scale` | bug,perf,quant | main | - |
| - | [#69009](https://github.com/vllm-project/vllm/pull/69009) `[Pre-commit][Bugfix] Move torch.cuda check into check_forbidden_strings` | bug,nvidia | main | - |
| - | [#69010](https://github.com/vllm-project/vllm/issues/69010) `[Feature]: Use Ruff banned-api to block torch.cuda calls` | nvidia | ? | - |
| - | [#69013](https://github.com/vllm-project/vllm/pull/69013) `[Model] Hy4-flash Cleanup` |  | main | - |
| - | [#69019](https://github.com/vllm-project/vllm/pull/69019) `[Rust Frontend] Support `additional_tools` input items in the Responses API` |  | main | - |
| - | [#69021](https://github.com/vllm-project/vllm/pull/69021) `[Perf][Model] Inkling 2: keep the TMA k_group_partials path on SM12x` | bug,perf | main | - |
| - | [#69023](https://github.com/vllm-project/vllm/pull/69023) `[Bugfix][DSv4.1] Read the DSpark draft's native mega MoE flag from its layers` | bug | main | - |
| - | [#69024](https://github.com/vllm-project/vllm/issues/69024) `[Bug]: KV offload, hybrid models: after a request loads a prompt-tail checkpoint from the CPU tier, the rest o` |  | ? | - |
| - | [#69025](https://github.com/vllm-project/vllm/pull/69025) `[ROCm][Bugfix] Avoid MIOpen's split-K conv solver in batch-invariant mode` | bug,rocm | main | - |
| - | [#69026](https://github.com/vllm-project/vllm/pull/69026) `[HiSparse] Support HY4 Flash` |  | main | - |
| - | [#69027](https://github.com/vllm-project/vllm/pull/69027) `[Recipe] Add Inkling 2 Mini` | infra | main | - |
| - | [#69028](https://github.com/vllm-project/vllm/pull/69028) `[Model] Add Inkling 2 Mini` | infra,nvidia | main | - |
| P1 | [#69029](https://github.com/vllm-project/vllm/pull/69029) `[Perf][Kernel] Coalesce K_Buffer loads and co-schedule head blocks TRITON_MLA (upto 1.7x gain at kernel level)` | perf | main | - |
| - | [#69039](https://github.com/vllm-project/vllm/pull/69039) `[Recipe] Inkling 2 Mini: serve the full 1M context on one GPU` | infra | main | - |
| - | [#69041](https://github.com/vllm-project/vllm/pull/69041) `[Frontend][Perf] Default --renderer-num-workers to 4 for the async renderer` | perf | main | - |
| - | [#69048](https://github.com/vllm-project/vllm/pull/69048) `[Bugfix][KV Offload] Store the chunk containing a partial-tail CPU hit` | bug | main | - |
| - | [#69052](https://github.com/vllm-project/vllm/pull/69052) `[Bugfix][Multimodal] Accept torch.Tensor videos in vLLM's own HF processors` | bug | main | - |
| - | [#69056](https://github.com/vllm-project/vllm/pull/69056) `[ROCm][CI] Cache a PR's ROCm base image automatically before merge` | infra,perf,rocm | main | - |
| - | [#69063](https://github.com/vllm-project/vllm/issues/69063) `[Bug]: follow-up to #55451: unreadable image_embeds payloads still return 500 (prompt_embeds returns 400 for t` | rocm | ? | - |
| - | [#69064](https://github.com/vllm-project/vllm/pull/69064) `[Feature][Spec Decode] Enable VLM hidden states extraction` | bug | main | - |
| - | [#69065](https://github.com/vllm-project/vllm/pull/69065) `[Kernel][GDN] Faster fused CUDA MTP decode for 16-bit recurrent state` | infra,nvidia,perf | main | - |
| - | [#69066](https://github.com/vllm-project/vllm/pull/69066) `[Deprecation][Quantization] Deprecate the TorchAO backend` | quant | main | - |
| - | [#69073](https://github.com/vllm-project/vllm/pull/69073) `[Bugfix][Multimodal] Return 400 for unreadable embedding payloads` | bug | main | - |
| - | [#69076](https://github.com/vllm-project/vllm/pull/69076) `[Benchmark] Time real server starts in vllm bench startup (--serve-cmd)` | perf | main | - |
| - | [#69084](https://github.com/vllm-project/vllm/issues/69084) `[Bug]: Mooncake proxy stalls valid requests with min_tokens greater than one` |  | ? | - |
| P1 | [#69085](https://github.com/vllm-project/vllm/pull/69085) `[ROCm][Bugfix] Fix precision loss in asymmetric int8 linear layers on ROCm` | bug,quant,rocm | main | - |
| - | [#69086](https://github.com/vllm-project/vllm/pull/69086) `[Perf][Attention] Enable ShardQ for SM90 FlashInfer NoPE sparse MLA prefill` | nvidia,perf | main | - |
| - | [#69087](https://github.com/vllm-project/vllm/pull/69087) `[Model] Migrate ERNIE 4.5 to Transformers backend` | infra | main | - |
| - | [#69089](https://github.com/vllm-project/vllm/pull/69089) `[Bugfix][Multimodal] Convert PIL video frames to RGB like PIL images` | bug | main | - |
| - | [#69098](https://github.com/vllm-project/vllm/pull/69098) `[Security] Bound media preprocessing per prompt` |  | main | - |
| - | [#69099](https://github.com/vllm-project/vllm/pull/69099) `[Bugfix][Multimodal] Accept NumPy images and PIL frame videos in Muse Spark Open` | bug | main | - |
| - | [#69100](https://github.com/vllm-project/vllm/issues/69100) `[Bug][KV Connector] `kv_load_failure_policy="recompute"` keeps failed-load blocks as prefix-cache hits, so oth` | bug,perf | ? | - |
| - | [#69101](https://github.com/vllm-project/vllm/pull/69101) `[Doc] Add vLLM security review skill` |  | main | - |
| - | [#69108](https://github.com/vllm-project/vllm/pull/69108) `[Bugfix] Fix ROCm OCR preemption logit drift with DeepEncoder GEMM` | bug,rocm | main | - |
| - | [#69110](https://github.com/vllm-project/vllm/pull/69110) `[Bugfix][KV Offload] Preserve reused ARC prefixes during running-request eviction` | bug | main | - |
| - | [#69112](https://github.com/vllm-project/vllm/pull/69112) `[RL][Weight Transfer] Add sparse_disk backend for sparse deltas through storage` |  | main | - |
| - | [#69116](https://github.com/vllm-project/vllm/pull/69116) `[Perf][Multimodal] Reduce Qwen3 audio encoder overhead` | nvidia,perf | main | - |
| - | [#69122](https://github.com/vllm-project/vllm/pull/69122) `[Perf][Qwen4Exp] Small NVIDIA-path wins: HC expand via cat, GDN ba overlap, fused HC mix from M=48` | nvidia,perf | main | - |
| - | [#69129](https://github.com/vllm-project/vllm/pull/69129) `[CI] Bump Transformers version to 5.24.1` | infra | main | - |
| - | [#69132](https://github.com/vllm-project/vllm/pull/69132) `[Bugfix][KV Offload][P2P] Eliminate no-op store jobs and inflated write metrics` | bug | main | - |
| - | [#69134](https://github.com/vllm-project/vllm/pull/69134) `[CI] Use platform device in M-RoPE prompt embeds test` | infra | main | - |
| - | [#69135](https://github.com/vllm-project/vllm/pull/69135) `[Perf][Kernel][GDN] Fuse the prefill causal conv1d + post-conv prep into one CUDA kernel` | infra,nvidia,perf | main | - |
| - | [#69136](https://github.com/vllm-project/vllm/pull/69136) `[Perf][MM] Use varlen attention in MiniCPM-V vision encoder` | perf | main | - |
| - | [#69140](https://github.com/vllm-project/vllm/pull/69140) `[CI] Allow Gemma3n GPU sync on older Transformers` | bug,infra,quant | main | - |
| - | [#69145](https://github.com/vllm-project/vllm/pull/69145) `[Bugfix] Normalize native GTE positional embedding configuration` | bug,infra | main | - |
| - | [#69163](https://github.com/vllm-project/vllm/pull/69163) `[Recipe] Kimi-K3.1-Pro: MI355X kimi-k31-712d9eb image and released DSpark draft, align with InferenceX#5119` | infra,rocm | main | - |
| - | [#69165](https://github.com/vllm-project/vllm/pull/69165) `[Model][Hardware] Inkling 2: run on Ampere and Ada (SM80/SM86/SM89)` | infra | main | - |
| - | [#69168](https://github.com/vllm-project/vllm/pull/69168) `[Perf][Inkling2-Mini] Improve small M GEMM on 5090 (sm120)` | nvidia,perf | main | - |
| - | [#69170](https://github.com/vllm-project/vllm/pull/69170) `[Perf][Attention] Vectorize per-token-head KV tile loads in Triton attention` | perf,quant,rocm | main | - |
| - | [#69182](https://github.com/vllm-project/vllm/pull/69182) `[Recipe] Kimi-K3.1-Pro: move the GB300 AgentX presets to the released DSpark draft, align with InferenceX#5109` | infra,nvidia | main | - |
| - | [#69186](https://github.com/vllm-project/vllm/pull/69186) `[Perf][XPU] Run the fp32 lm_head through torch.mm(out_dtype=float32) on XPU` | nvidia,perf | main | - |
| - | [#69193](https://github.com/vllm-project/vllm/pull/69193) `[Bugfix] Restore HY4 Flash CUDA platform checks` | bug,nvidia | main | - |
| - | [#69196](https://github.com/vllm-project/vllm/pull/69196) `[Bugfix] Fix /classify for per-position seq-cls heads on the Transformers backend` | bug | main | - |
| - | [#69213](https://github.com/vllm-project/vllm/issues/69213) `[Bug]: jamba tool parser, stream=true: text before <tool_calls> is dropped when it arrives in the same delta a` | rocm | ? | - |
| - | [#69217](https://github.com/vllm-project/vllm/issues/69217) `[Bug]: vllm 0.34 fails to load model: Audar ASR Turbo` | bug | ? | - |
| - | [#69226](https://github.com/vllm-project/vllm/pull/69226) `[Bugfix][Model] Normalize the legacy Qwen3-ASR text config alias` | bug | main | - |
| - | [#69229](https://github.com/vllm-project/vllm/pull/69229) `[LoRA] Add private worker-local tensor adapter loading` |  | main | - |
| - | [#69248](https://github.com/vllm-project/vllm/pull/69248) `[Doc] Reorganize docs/training/ into weight_updates and rollout_artifacts` |  | main | - |
| - | [#69264](https://github.com/vllm-project/vllm/pull/69264) `[Recipe] Kimi-K3.1-Pro: B300 PD preset on kimi-k31-mc-f4c9618, align with InferenceX#5175` | infra | main | - |
| - | [#69267](https://github.com/vllm-project/vllm/issues/69267) `[Bug]: Inkling tool parser re-parses the whole argument on every streamed delta; long tool calls stall the API` | bug | ? | - |
| - | [#69274](https://github.com/vllm-project/vllm/pull/69274) `[Spec Decode][HY4] Allow DFly on any compressed-tensors target scheme (NVFP4)` | infra,quant | main | - |
| - | [#69279](https://github.com/vllm-project/vllm/issues/69279) `[Bug]: --hf-overrides '{"rope_theta": N}' is accepted silently but has no effect on Qwen3 (the value lives und` | bug,risk | ? | - |
| - | [#69285](https://github.com/vllm-project/vllm/pull/69285) `[Bugfix] Respect root_path in elastic EP scaling middleware` | bug | main | - |
| - | [#69289](https://github.com/vllm-project/vllm/issues/69289) `[Bug]: Engine fails to start on a multi-GPU node when any GPU, even one it does not use, cannot be queried by ` |  | ? | - |
| - | [#69296](https://github.com/vllm-project/vllm/pull/69296) `[Recipe] Inkling 2 Mini: use the nightly image` | infra | main | - |
| - | [#69297](https://github.com/vllm-project/vllm/pull/69297) `[Bugfix][Parser] Stream long Inkling tool arguments without re-parsing` | bug | main | - |
| - | [#69300](https://github.com/vllm-project/vllm/pull/69300) `[Doc] Fix relative example links in docs/training/weight_updates/engines` | bug | main | - |
| - | [#69314](https://github.com/vllm-project/vllm/pull/69314) `[XPU][Qwen3.5] Support sequence parallelism with pipeline parallelism` | nvidia | main | - |
| - | [#69320](https://github.com/vllm-project/vllm/issues/69320) `[Bug]: Transformers backend: OmniASR fails at startup because `padding_mask` is kept on CPU but forwarded to `` | bug | ? | - |
| - | [#69321](https://github.com/vllm-project/vllm/pull/69321) `[Perf][ROCm][Attention] Use smaller tiles in the prefix_prefill kernel on RDNA (ROCM_ATTN prefill)` | perf,rocm | main | - |
| - | [#69329](https://github.com/vllm-project/vllm/pull/69329) `[Bugfix] Preserve Clef SystemOne probabilities with raw pooling outputs` | bug | main | - |
| - | [#69332](https://github.com/vllm-project/vllm/pull/69332) `[Bugfix][DSA][PCP] Fix indexer prefill logits lifetime and fused chunk planning` | bug,infra,perf | main | - |
| - | [#69333](https://github.com/vllm-project/vllm/pull/69333) `[Doc] Highlight HTTP-only (no vLLM import) weight updates in training docs` |  | main | - |
| - | [#69335](https://github.com/vllm-project/vllm/issues/69335) `[Performance]: DSpark reuses fewer cached prefix tokens on Qwen3.5-35B-A3B during multi-turn SWE replay` | perf | ? | - |
| - | [#69354](https://github.com/vllm-project/vllm/pull/69354) `[LoRA] Make embedding and lm_head LoRA opt-in` |  | main | - |
| - | [#69366](https://github.com/vllm-project/vllm/pull/69366) `[Bugfix][EC] Let Mooncake consumers encode requests without EC params locally` | bug | main | - |
| - | [#69374](https://github.com/vllm-project/vllm/pull/69374) `[CI][ROCm] Spawn the GPU memory wait worker` | infra,rocm | main | - |
| - | [#69376](https://github.com/vllm-project/vllm/pull/69376) `[Governance] Add Tianyu Guo as an EPD code owner` | infra | main | - |
| - | [#69382](https://github.com/vllm-project/vllm/pull/69382) `[Rust Frontend] Warn about a packaged vllm-rs built without the checkout's rust/ changes` | bug,nvidia | main | - |
| - | [#69383](https://github.com/vllm-project/vllm/pull/69383) `[Rust Frontend] Exclude frontend and install-time env vars from compile factors` |  | main | - |
| - | [#69388](https://github.com/vllm-project/vllm/issues/69388) `[Bug]: FBGEMM & ModelOpt per-channel FP8 emit kFp8StaticTokenSym, bypassing ROCm AITER linear kernels` | perf,quant,rocm | ? | - |
| - | [#69391](https://github.com/vllm-project/vllm/issues/69391) `[Feature]: Add native block-diffusion support for Clover-35B-A3B-Preview` | perf | ? | - |
| - | [#69392](https://github.com/vllm-project/vllm/pull/69392) `[Bugfix][MM] Bypass receiver MM cache for pre-rendered features items` | bug,perf | main | - |
| - | [#69397](https://github.com/vllm-project/vllm/pull/69397) `[Governance] Update codeowner for wangxiyuan` | infra | main | - |
| - | [#69401](https://github.com/vllm-project/vllm/pull/69401) `[Perf][GDN] Write only the used FlashInfer prefill checkpoint states` | nvidia,perf | main | - |
| - | [#69403](https://github.com/vllm-project/vllm/issues/69403) `[Bug]: Hy4-flash Engram hashes padded-vocab ids wrongly; microbatching is not rejected` |  | ? | - |
| - | [#69404](https://github.com/vllm-project/vllm/pull/69404) `[Bugfix] Hy4-flash Engram: hash padded-vocab ids as pad, reject microbatching` | bug,infra | main | - |
| - | [#69405](https://github.com/vllm-project/vllm/pull/69405) `[Governance] Add hickeyma as committer for API server` | infra | main | - |
| - | [#69407](https://github.com/vllm-project/vllm/issues/69407) `[Bug][KV Offload][P2P]: access_mode=read on a PD prefiller stalls every decoder fetch for the 30 s load timeou` |  | ? | - |
| - | [#69412](https://github.com/vllm-project/vllm/pull/69412) `[Refactor][SleepMode] Expose CuMemBackend allocator hook` |  | main | - |
| - | [#69416](https://github.com/vllm-project/vllm/pull/69416) `[CI] Retry gcc-15 downloads from the Launchpad PPA in the CPU image` | infra | main | - |
| - | [#69425](https://github.com/vllm-project/vllm/pull/69425) `[Recipe] Update ERNIE recipe Support ERNIE 5.5 Flash Preview` | infra | main | - |
| - | [#69426](https://github.com/vllm-project/vllm/pull/69426) `[EPD] Support metadata-only images and videos for HY4 and HY4 Flash` |  | main | - |
| - | [#69428](https://github.com/vllm-project/vllm/pull/69428) `[Bench][Bugfix] Fix KV cache planning for pipeline forwards` | bug,perf | main | - |
| P0 | [#69433](https://github.com/vllm-project/vllm/pull/69433) `[Bugfix][MLA] Fix race in in-place LSE merge of chunked context` | bug,risk | main | - |
| - | [#69437](https://github.com/vllm-project/vllm/pull/69437) `[Governance] Add Taneem Ibrahim as a pooling committer` | infra | main | - |
| - | [#69446](https://github.com/vllm-project/vllm/pull/69446) `[Bugfix][DSv4.1] Keep MXFP8 linear weights in FP8 on SM90 at TP1` | bug,nvidia,quant | main | - |
| - | [#69451](https://github.com/vllm-project/vllm/issues/69451) `[Bug]: Inkling 2: Triton %16 recompiles of prefill attention and attention prologue stall the engine for secon` | rocm | ? | - |
| - | [#69452](https://github.com/vllm-project/vllm/pull/69452) `[Bugfix][Model] Inkling 2: stop Triton %16 recompiles in prefill attention` | bug,rocm | main | - |
| - | [#69461](https://github.com/vllm-project/vllm/pull/69461) `[Security] Bound synchronous media body fetches` | bug | main | - |
| - | [#69468](https://github.com/vllm-project/vllm/pull/69468) `[Bugfix] Only inject `cohere_format` default chat-template kwarg in Cohere tokenizer mode` | bug | main | - |
| - | [#69472](https://github.com/vllm-project/vllm/pull/69472) `[Docs] Fix HY4 Flash IndexPool API reference warnings` | bug | main | - |
| - | [#69475](https://github.com/vllm-project/vllm/pull/69475) `[Bugfix][Config] Keep host-only renderer, timeout, and recovery fields out of compile cache key` | bug,perf | main | - |
| - | [#69483](https://github.com/vllm-project/vllm/pull/69483) `[Refactor] Remove dead code quantizations` | nvidia,quant | main | - |
| - | [#69490](https://github.com/vllm-project/vllm/issues/69490) `[XPU][INC] Should `VLLM_XPU_INC_WNA16_BACKEND=auto` keep selecting ARK for sym int4 on Arc Pro B70? w4a16 deco` | nvidia,perf,quant | ? | - |
| - | [#69497](https://github.com/vllm-project/vllm/pull/69497) `[CI] Don't treat a finished build left blocked by the test picker as running` | infra | main | - |
| - | [#69500](https://github.com/vllm-project/vllm/pull/69500) `[Perf][Parser] Drain the incremental lexer in linear time` | perf | main | - |
| - | [#69503](https://github.com/vllm-project/vllm/pull/69503) `[CI] Let auto-rebase ignore per-step ci/step statuses` | infra | main | - |
| - | [#69509](https://github.com/vllm-project/vllm/pull/69509) `[CI][XPU] Enable batch invariance for OLMoE LoRA tests` | infra,nvidia | main | - |
| - | [#69510](https://github.com/vllm-project/vllm/pull/69510) `[CI] Add reusable workflows for vllm-runners (step 1/2)` | infra | main | - |
| - | [#69513](https://github.com/vllm-project/vllm/pull/69513) `[CI] Switch vllm-runners callers to @main reusable workflows (step 2/2)` | infra | main | - |
| - | [#69520](https://github.com/vllm-project/vllm/pull/69520) `[Startup] Keep Inductor and Dynamo imports off the non-compiled path` |  | main | - |
| - | [#69524](https://github.com/vllm-project/vllm/pull/69524) `[XPU][CI] Skip cpu_test cases in Intel V1 kv_connector unit tests` | infra,nvidia | main | - |
| - | [#69529](https://github.com/vllm-project/vllm/pull/69529) `[Perf][Qwen4Exp] Add SM100 TP=2 and TP=8 skinny GEMM plans` | nvidia,perf | main | - |
| - | [#69564](https://github.com/vllm-project/vllm/pull/69564) `[Deprecation] Remove LM Format Enforcer structured outputs backend` | infra | main | - |
| - | [#69566](https://github.com/vllm-project/vllm/pull/69566) `[Rust Frontend] Parse every checkpoint JSON file like Python's json` |  | main | - |
| - | [#69572](https://github.com/vllm-project/vllm/pull/69572) `[Cleanup] Bump ROCm gfx1250 to torch 2.12 and remove workarounds for torch <= 2.12` | infra,nvidia,quant,rocm | main | - |
| - | [#69573](https://github.com/vllm-project/vllm/pull/69573) `[Bugfix][Model] Hy4 VL: emit encoder graph axis keys only with video` | bug,infra,nvidia,rocm | main | - |
| - | [#69580](https://github.com/vllm-project/vllm/pull/69580) `[Doc] Fix docs build RecursionError from lazily imported torch._inductor` | bug,infra | main | - |
| - | [#69581](https://github.com/vllm-project/vllm/pull/69581) `[CI][XPU] Re-enable KV and EC connector tests in Intel GPU CI` | infra,nvidia | main | - |
| - | [#69584](https://github.com/vllm-project/vllm/pull/69584) `[Bugfix][Kimi-K3] Render image and text parts in request order` | bug | main | - |
| - | [#69589](https://github.com/vllm-project/vllm/pull/69589) `[Bugfix][Weight Transfer] Avoid ThreadPoolExecutor(wait=True) deadlock on exception in ShardedRDTTrainerWeight` | bug,risk | main | - |
| - | [#69598](https://github.com/vllm-project/vllm/pull/69598) `[Rust Frontend] Remove the phi4_mini_json tool parser` |  | main | - |
| - | [#69600](https://github.com/vllm-project/vllm/pull/69600) `[Rust Frontend] Name the UTF-8 charset in SSE content types` |  | main | - |
| - | [#69601](https://github.com/vllm-project/vllm/pull/69601) `[Rust Frontend] Parse Mistral v11+ tool calls` |  | main | - |
| - | [#69602](https://github.com/vllm-project/vllm/pull/69602) `[Rust Frontend] Bound token-ID prompts by the model vocab unless they carry multimodal inputs` |  | main | - |
| - | [#69603](https://github.com/vllm-project/vllm/pull/69603) `[ROCm][CI] Bound the logprob shift in the per-token-head KV accuracy test; run all prompts for int4` | infra,quant,risk,rocm | main | - |
| - | [#69604](https://github.com/vllm-project/vllm/pull/69604) `[Bugfix][Frontend] Allow only the Omni shared span among overlapping multimodal placeholders` | bug | main | - |
| - | [#69605](https://github.com/vllm-project/vllm/pull/69605) `[XPU] Enable XPU graph mode for 6 recipes` | infra,nvidia | main | - |
| - | [#69613](https://github.com/vllm-project/vllm/pull/69613) `[Bugfix][Multimodal] Include the cause in HF processor error messages` | bug | main | - |
| - | [#69614](https://github.com/vllm-project/vllm/pull/69614) `[Rust Frontend] Resolve parser selections at model load and refuse unusable explicit ones` | perf | main | - |
| - | [#69621](https://github.com/vllm-project/vllm/pull/69621) `[Bugfix][Kimi-K3] Composite transparent images over the checkpoint background` | bug | main | - |
| - | [#69622](https://github.com/vllm-project/vllm/pull/69622) `[Bugfix][Frontend] Kimi K3: accept strict tool schemas with a `$ref` into their own property tree` | bug | main | - |
| - | [#69624](https://github.com/vllm-project/vllm/pull/69624) `[Recipe] Kimi-K3.1-Pro: serve the model card's sampling defaults; Kimi-K3 / K3.1-Pro: opt-in strict tool calls` | infra | main | - |
| - | [#69625](https://github.com/vllm-project/vllm/pull/69625) `[ROCm][Kimi-K3] Log the SiTUv2 MoE activation mode and correct the recipe note` | infra,quant,rocm | main | - |
| - | [#69626](https://github.com/vllm-project/vllm/pull/69626) `[Core][Perf] Deprioritize superseded Mamba prefix-cache states` | perf | main | - |
| - | [#69627](https://github.com/vllm-project/vllm/pull/69627) `[Fast Start] Add engram cpu offloading support for preload daemon` |  | main | - |
| - | [#69636](https://github.com/vllm-project/vllm/pull/69636) `[Perf][Parser] Skip streaming argument deltas in a single-pass parse` | perf | main | - |
| - | [#69637](https://github.com/vllm-project/vllm/pull/69637) `[Perf][Parser] Find GLM-4.7 tool-call arguments in linear time` | perf | main | - |
| - | [#69640](https://github.com/vllm-project/vllm/pull/69640) `[Rust Frontend] Enforce --max-num-queued-reqs and --max-num-queued-tokens` |  | main | - |
| - | [#69642](https://github.com/vllm-project/vllm/pull/69642) `[Bugfix][Nemotron Shortcut] Fix refits and match training video preprocessing` | bug,infra,nvidia | main | - |
| - | [#69653](https://github.com/vllm-project/vllm/pull/69653) `[XPU] add spec decode UT` | nvidia | main | - |
| - | [#69656](https://github.com/vllm-project/vllm/pull/69656) `[Bugfix][UMBP] Keep synchronous load blocks out of block zeroing` | bug,infra | main | - |
| - | [#69660](https://github.com/vllm-project/vllm/issues/69660) `[Bug]: Inkling-2-Mini fails with Triton 3.9 in cu135-nightly: missing _reinterpret` | bug,rocm | ? | - |
| - | [#69664](https://github.com/vllm-project/vllm/pull/69664) `[Bugfix][Frontend] Account for PCP size in DP supervisor device_ids` | bug | main | - |
| - | [#69666](https://github.com/vllm-project/vllm/pull/69666) `[Bugfix] Use the public Gluon reinterpret API for Inkling 2` | bug,rocm | main | - |
| - | [#69669](https://github.com/vllm-project/vllm/pull/69669) `[Perf][Kimi K3] Specialized decode: compile each kernel once, only for captured sizes` | perf | main | - |
| - | [#69673](https://github.com/vllm-project/vllm/pull/69673) `[Transformers backend] Keep MoE gates in the dtype Transformers builds them in` |  | main | - |
| - | [#69674](https://github.com/vllm-project/vllm/pull/69674) `[Bugfix] Apply the logits soft cap in place` | bug | main | - |
| - | [#69675](https://github.com/vllm-project/vllm/pull/69675) `[Deprecation] Deprecate `cudagraph_copy_inputs` and remove the compiler-managed input copy` | nvidia | main | - |
| - | [#69676](https://github.com/vllm-project/vllm/pull/69676) `[Model] Enable data-parallel multimodal encoder for HY4` | infra | main | - |
| - | [#69677](https://github.com/vllm-project/vllm/pull/69677) `[KV Offload] Share replicated MLA KV per host` |  | main | - |
| - | [#69683](https://github.com/vllm-project/vllm/pull/69683) `[Model] Support OmniASR via the Transformers backend` |  | main | - |
| - | [#69689](https://github.com/vllm-project/vllm/pull/69689) `[Transformers backend] Detect MLA from the latent shape and support Youtu-LLM` |  | main | - |
| - | [#69693](https://github.com/vllm-project/vllm/pull/69693) `[CI] Run (H200) EC Filesystem Tiering on a 35GB MIG slice` | infra,nvidia | main | - |
| - | [#69695](https://github.com/vllm-project/vllm/pull/69695) `[Transformers backend] Apply checkpoint conversions that split a tensor` |  | main | - |
| - | [#69697](https://github.com/vllm-project/vllm/pull/69697) `[CI/Build] Remove synthetic LoRA model tests` | infra | main | - |
| - | [#69698](https://github.com/vllm-project/vllm/pull/69698) `[Kernel] Keep L1::no_allocate on CuTeDSL GEMM epilogue stores` | perf | main | - |
| - | [#69703](https://github.com/vllm-project/vllm/pull/69703) `[Model] Decouple Afmoe, Jamba and IQuestLoopCoder from llama.py` |  | main | - |
| - | [#69706](https://github.com/vllm-project/vllm/pull/69706) `[Core] Remove dead pcp_world_size plumbing from KV cache managers` | perf | main | - |
| - | [#69707](https://github.com/vllm-project/vllm/pull/69707) `[CI][ROCm][DSv4.1] Pool 16 decode pairs at TP8 in the mono layers test` | infra,rocm | main | - |
| - | [#69712](https://github.com/vllm-project/vllm/issues/69712) `[RFC][XPU] Inkling 2 on Intel XPU: shared `inkling2/common/` implementation and PR series` | nvidia,quant,rocm | ? | - |
| - | [#69726](https://github.com/vllm-project/vllm/pull/69726) `[Model] Decouple `nemotron_nas` from llama` |  | main | - |
| - | [#69729](https://github.com/vllm-project/vllm/pull/69729) `[Docs] Reduce docs build size below the Read the Docs limit` | infra | main | - |
| - | [#69735](https://github.com/vllm-project/vllm/pull/69735) `[Perf][Qwen4Exp] Run QSA prefill steps with FlashInfer on Blackwell` | infra,nvidia,perf | main | - |
| - | [#69736](https://github.com/vllm-project/vllm/pull/69736) `[Perf] SM100/SM103 skinny GEMM plans for Qwen3, Qwen3.5/3.6 MoE and Qwen3.8 decode projections` | nvidia,perf | main | - |
| - | [#69738](https://github.com/vllm-project/vllm/pull/69738) `[Perf][Model] Nemotron Shortcut SDSA: convert NVFP4 K/V once per request by key position` | nvidia,perf,quant | main | - |
| - | [#69749](https://github.com/vllm-project/vllm/pull/69749) `[Recipe] Kimi-K3.1-Pro: MI355X kimi-k31-020490a image (amd_kernels bridge) and FlyDSL draft attention, align w` | infra,rocm | main | - |
| - | [#69751](https://github.com/vllm-project/vllm/pull/69751) `[CI] Fix mypy errors in tests/v1/core and tests/v1/engine` | bug,infra,perf | main | - |
| - | [#69752](https://github.com/vllm-project/vllm/pull/69752) `[ROCm][Docs] DeepSeek-V4.1-Flash: MI355X AgentX TP and DP presets from InferenceX #5195` | infra,rocm | main | - |
| - | [#69766](https://github.com/vllm-project/vllm/issues/69766) `[CI Failure]: test_per_token_head_kv_cache_accuracy[int4_per_token_head] on MI355 DPX since #66547 (int4 not s` | infra,quant,risk,rocm | ? | - |
| - | [#69774](https://github.com/vllm-project/vllm/pull/69774) `[Bugfix][Multimodal] Make vision FA3 batch invariant` | bug,infra,nvidia | main | - |
| - | [#69780](https://github.com/vllm-project/vllm/pull/69780) `[Model][Perf] HY4: Use the fused iHC boundary op on all paths and fuse HY4 Flash q/kv-a projections` | perf | main | - |
| - | [#69787](https://github.com/vllm-project/vllm/pull/69787) `[Kernel] Bump FlashKDA to a32181e (codegen opts + 132→9 variant pruning)` | infra,perf | main | - |
| - | [#69794](https://github.com/vllm-project/vllm/pull/69794) `[Misc] Remove remaining xformers references` | infra | main | - |
| - | [#69795](https://github.com/vllm-project/vllm/pull/69795) `[Bugfix][MRV2] Align CUDA graph capture input_ids and inputs_embeds with execute_model` | bug,nvidia | main | - |
| - | [#69805](https://github.com/vllm-project/vllm/issues/69805) `[Bug]: kv_connector_no_forward skips wait_for_save, so MooncakeStoreConnector never submits saves scheduled on` |  | ? | - |
| - | [#69814](https://github.com/vllm-project/vllm/pull/69814) `[Core] Simplify KV cache planning` | perf | main | - |
| - | [#69816](https://github.com/vllm-project/vllm/pull/69816) `[Bugfix] Fix duplicate kv quant mode int enum` | bug,quant | main | - |
| - | [#69819](https://github.com/vllm-project/vllm/pull/69819) `[Bugfix][MoRIIO] Support grouped 4D KV cache blocks` | bug,perf,rocm | main | - |
| - | [#69827](https://github.com/vllm-project/vllm/issues/69827) `[RFC]: Extend automatic NUMA binding to additional accelerator platforms` |  | ? | - |
| - | [#69828](https://github.com/vllm-project/vllm/pull/69828) `[Refactor][SleepMode] Make the allocator data copy a subclass hook` |  | main | - |
| - | [#69838](https://github.com/vllm-project/vllm/pull/69838) `[Kimi K3][Bugfix] Honor indexer_logits_dtype in the DSA indexer` | bug | main | - |
| - | [#69842](https://github.com/vllm-project/vllm/pull/69842) `[Renderer] Pass media_io_kwargs to renderer via prompt_extras` |  | main | - |
| - | [#69848](https://github.com/vllm-project/vllm/pull/69848) `[Rust Frontend] Export OffloadingConnector KV offload metrics` |  | main | - |
| - | [#69852](https://github.com/vllm-project/vllm/pull/69852) `[Security] Reserve HF tokenizer options in chat requests` |  | main | - |
| - | [#69856](https://github.com/vllm-project/vllm/pull/69856) `[Rust Frontend] Count vllm:admission_rejections` | infra | main | - |
| - | [#69862](https://github.com/vllm-project/vllm/pull/69862) `[Rust Frontend] Count vllm:num_preemptions from scheduler stats` |  | main | - |
| - | [#69863](https://github.com/vllm-project/vllm/pull/69863) `[Rust Frontend] Export vllm:nixl_num_declined_expired_reads` |  | main | - |
| - | [#69864](https://github.com/vllm-project/vllm/pull/69864) `[Rust Frontend] Cap Qwen3-VL videos at 32 per prompt by default` |  | main | - |
| - | [#69865](https://github.com/vllm-project/vllm/pull/69865) `[Rust Frontend] Echo null logprobs for prompt tokens the engine never scored` |  | main | - |
| - | [#69868](https://github.com/vllm-project/vllm/pull/69868) `[Transformers backend] Splice the fused MoE into the MoE block's traced forward` | perf | main | - |
| - | [#69870](https://github.com/vllm-project/vllm/pull/69870) `[Bugfix][Mooncake] Reject missing draft context KV` | bug | main | - |
| - | [#69882](https://github.com/vllm-project/vllm/pull/69882) `[Qwen4Exp] Keep QSA cache layouts consistent across prefill and decode` | perf | main | - |
| - | [#69890](https://github.com/vllm-project/vllm/issues/69890) `[Bug][SM120] CUDA graph capture hangs at startup on SM120 (shm_broadcast 60s loop), --enforce-eager works` | bug,nvidia | ? | - |
| - | [#69898](https://github.com/vllm-project/vllm/pull/69898) `[Bugfix] Apply soft cap and scale in place in get_top_tokens` | bug,quant | main | - |
| - | [#69900](https://github.com/vllm-project/vllm/issues/69900) `[Bug][HiSparse][NIXL]: Multi-node TP decode imports host KV only on node 0 since #68747; nodes after the first` |  | ? | - |
| - | [#69901](https://github.com/vllm-project/vllm/pull/69901) `[Bugfix][HiSparse][NIXL] Import shared host KV on every node's host leader` | bug | main | - |
| - | [#69911](https://github.com/vllm-project/vllm/pull/69911) `[ROCm][CI] Make the child stack dump work on Python 3.14` | infra,rocm | main | - |
| - | [#69914](https://github.com/vllm-project/vllm/issues/69914) `[CI][ROCm] Cut the ROCm image build from 7 to ~4 min with build-agent changes` | bug,infra,rocm | ? | - |
| - | [#69917](https://github.com/vllm-project/vllm/pull/69917) `[Bugfix][Frontend] Honor reasoning_effort and documents in /tokenize` | bug,infra | main | - |
| - | [#69918](https://github.com/vllm-project/vllm/pull/69918) `[Bugfix][Transformers backend] Match ignored unexpected keys after renaming` | bug | main | - |
| - | [#69926](https://github.com/vllm-project/vllm/pull/69926) `[Refactor][Weight Transfer] Extract shared _LazyEngineFactory base class` |  | main | - |
| - | [#69929](https://github.com/vllm-project/vllm/pull/69929) `[Model] Remove TeleFLM` |  | main | - |
| - | [#69952](https://github.com/vllm-project/vllm/pull/69952) `[ROCm][CI] Move MI300 Quantization, MoE, distributed, and batch invariance jobs to DPX` | infra,quant,rocm | main | - |
| - | [#69955](https://github.com/vllm-project/vllm/pull/69955) `[Transformers backend] Fix `model_impl="transformers"` for architectures Transformers doesn't have` | bug | main | - |
| - | [#69960](https://github.com/vllm-project/vllm/pull/69960) `[Model][Hardware] Inkling: relative attention on SM8x via Inkling 2's Triton kernel` | bug,infra,perf,rocm | main | - |
| - | [#69967](https://github.com/vllm-project/vllm/pull/69967) `[Security] Bound Jina ranking prompt preprocessing` |  | main | - |
| - | [#69969](https://github.com/vllm-project/vllm/pull/69969) `[Security] Restrict inline request templates in Cohere serving` |  | main | - |
| - | [#69975](https://github.com/vllm-project/vllm/pull/69975) `[Refactor] Remove dead code in models` |  | main | - |
| - | [#69996](https://github.com/vllm-project/vllm/pull/69996) `[CI] Leave the shard coverage check out of /ci retry on a new commit` | infra | main | - |
| - | [#70001](https://github.com/vllm-project/vllm/pull/70001) `[Bugfix][Rust Frontend] Accept "original" image detail` | bug | main | - |
| - | [#70004](https://github.com/vllm-project/vllm/pull/70004) `[ROCm][HY4] fp8_ds_mla with sinks, ShardQ and iHC sequence parallelism on ROCm` | infra,rocm | main | - |
| - | [#70005](https://github.com/vllm-project/vllm/pull/70005) `[XPU][CI] Raise API Server Scale Out step timeout to 60 minutes` | infra,nvidia,quant | main | - |
| - | [#70009](https://github.com/vllm-project/vllm/pull/70009) `[Bugfix] Avoid importing ROCm platform in AITER W4A16 support check on non-ROCm` | bug,quant,rocm | main | - |
| - | [#70020](https://github.com/vllm-project/vllm/pull/70020) `[Bugfix] Correct /v1/decisions score probabilities` | bug | main | - |
| - | [#70026](https://github.com/vllm-project/vllm/pull/70026) `[KV Offload] Prefer eviction of non-retained CPU chunks` |  | main | - |
| - | [#70031](https://github.com/vllm-project/vllm/pull/70031) `[Rust Frontend] Serve /v1/decisions with next-token reads` | infra | main | - |
| - | [#70036](https://github.com/vllm-project/vllm/pull/70036) `[MyPy][7/N] Enforce mypy for remaining standalone test directories` |  | main | - |
| - | [#70038](https://github.com/vllm-project/vllm/pull/70038) `[Refactor][Sleep Mode] Remove unused SleepModeState and uncalled capability flags` |  | main | - |
| - | [#70044](https://github.com/vllm-project/vllm/pull/70044) `[Bugfix] Route DeepSeek ViT cu_seqlens through the OOT attention hook` | bug,nvidia | main | - |
| - | [#70046](https://github.com/vllm-project/vllm/issues/70046) `[RFC]: Zero-VRAM progressive bit-sliced (2+2+4) sparse FP8 MoE backend for FusedMoEExpertsModular` | perf,quant,rocm | ? | - |
| - | [#70061](https://github.com/vllm-project/vllm/issues/70061) `[Feature]: Opt-in fixed-order LoRA shrink reduction without global batch-invariant mode` |  | ? | - |
| - | [#70063](https://github.com/vllm-project/vllm/pull/70063) `[Bugfix][KV Offload] Revert "Return pending work, events and stats from on_schedule_end (#68962)"` | bug | main | - |
| - | [#70066](https://github.com/vllm-project/vllm/issues/70066) `[Bug]: Mamba prefix caching can cache a block's state under the wrong position after a preemption` | perf | ? | - |
| - | [#70067](https://github.com/vllm-project/vllm/pull/70067) `[Bugfix][DSv4.1] Avoid GPU<->CPU sync in eager _build_image_span` | bug,nvidia | main | - |
| - | [#70068](https://github.com/vllm-project/vllm/pull/70068) `[Bugfix][KV Cache] Fix Mamba decode resume caching a block that holds a later state` | bug,perf | main | - |
| - | [#70070](https://github.com/vllm-project/vllm/pull/70070) `[Doc][Misc] Make the --monokernel docstring model and hardware agnostic` |  | main | - |
| - | [#70076](https://github.com/vllm-project/vllm/pull/70076) `[Bugfix][Transformers backend] Don't split checkpoint tensors of skipped modules` | bug | main | - |
| - | [#70086](https://github.com/vllm-project/vllm/pull/70086) `[ROCm][CI] Wake the ROCm image cache bot on its two jobs' statuses` | infra,perf,rocm | main | - |
| - | [#70089](https://github.com/vllm-project/vllm/pull/70089) `[Rust Frontend] Reject non-object function tool parameters` |  | main | - |
| - | [#70090](https://github.com/vllm-project/vllm/pull/70090) `[Rust Frontend] Accept only OpenAI's input_audio format names` |  | main | - |
| - | [#70091](https://github.com/vllm-project/vllm/pull/70091) `[Rust Frontend] Type renderer refusals of the request` |  | main | - |
| - | [#70092](https://github.com/vllm-project/vllm/pull/70092) `[Rust Frontend] Classify multimodal preprocessing errors by fault` |  | main | - |
| - | [#70093](https://github.com/vllm-project/vllm/pull/70093) `[Rust Frontend] Bound allowed_token_ids by the model vocabulary` |  | main | - |
| - | [#70095](https://github.com/vllm-project/vllm/pull/70095) `[Rust Frontend] Return empty logprobs for chat and generate requests aborted during prefill` |  | main | - |
| - | [#70096](https://github.com/vllm-project/vllm/pull/70096) `[Rust Frontend] Accept Python's inverse spellings of boolean flags` |  | main | - |
| - | [#70116](https://github.com/vllm-project/vllm/pull/70116) `[Bugfix][Transformers backend] Keep the BOS that the HF processor prepends` | bug | main | - |
| - | [#70119](https://github.com/vllm-project/vllm/issues/70119) `[Bug][Frontend]: /v1/completions echo returns the untruncated text prompt when truncate_prompt_tokens is set w` | risk | ? | - |
| - | [#70121](https://github.com/vllm-project/vllm/pull/70121) `[Bugfix][Frontend] Rebuild echoed text when the tokenizer truncates the prompt` | bug,risk | main | - |
| - | [#70133](https://github.com/vllm-project/vllm/pull/70133) `[Model] Remove DBRX` | infra,perf,quant | main | - |
| - | [#70134](https://github.com/vllm-project/vllm/pull/70134) `[ROCm][CI] Use an fp32 lm_head for granite4_h in test_pp_tied_word_embeddings` | infra,rocm | main | - |
| - | [#70155](https://github.com/vllm-project/vllm/pull/70155) `[CI][ROCm] Speed up the block-quant reference matmul in kernel tests` | infra,perf,quant,rocm | main | - |
| - | [#70159](https://github.com/vllm-project/vllm/pull/70159) `[CI] Skip the global cleanup after kernel tests that skipped themselves` | infra,perf | main | - |
| - | [#70160](https://github.com/vllm-project/vllm/pull/70160) `[Perf][Qwen4Exp] Add SM100 tcgen05 fused HC down+inject+SiLU kernel` | infra,nvidia,perf | main | - |
| - | [#70166](https://github.com/vllm-project/vllm/pull/70166) `[Bugfix][Frontend] Clear AsyncMultiModalItemTracker callbacks in resolve_items to break reference cycle` | bug | main | - |
| - | [#70167](https://github.com/vllm-project/vllm/pull/70167) `[Bugfix][EPD] Preserve per-video processor kwargs during encoder fan-out` | bug | main | - |
| - | [#70169](https://github.com/vllm-project/vllm/pull/70169) `[ROCm][Bugfix] Pass is_ultraquant_run in automatic attention backend selection` | bug,quant,rocm | main | - |
| - | [#70178](https://github.com/vllm-project/vllm/pull/70178) `[Perf][DCP] Size sparse-indexer decode logits by the DCP-local context` | perf,rocm | main | - |
| - | [#70187](https://github.com/vllm-project/vllm/pull/70187) `[Perf][Qwen4Exp] Split-K, fused tiny-M slots, PDL, and cvt.rn.bf16x2.e4m3x2 for Blackwell FP8 QSA` | nvidia,perf,quant | main | - |
| - | [#70188](https://github.com/vllm-project/vllm/pull/70188) `[Recipe] Kimi-K3.1-Pro: B300 PD preset points 64, 264 and 640, align with InferenceX#5175` | infra | main | - |
| - | [#70197](https://github.com/vllm-project/vllm/pull/70197) `[LoRA] Add --lora-split-k-reduction for LoRA BI` | infra | main | - |
| - | [#70214](https://github.com/vllm-project/vllm/pull/70214) `[Model][Qwen4Exp] Apply an online quantization target to the lm_head` | quant | main | - |
| - | [#70216](https://github.com/vllm-project/vllm/pull/70216) `[Frontend] Honor return_documents in rerank responses` |  | main | - |
| - | [#70232](https://github.com/vllm-project/vllm/issues/70232) `[Bug]: Gemma 4 falls back to FA2 and fails warmup with batch invariance on H100` | nvidia | ? | - |
| - | [#70234](https://github.com/vllm-project/vllm/pull/70234) `[Bugfix][Attention] Use Triton for Gemma 4 batch invariance` | bug,infra,rocm | main | - |
| - | [#70246](https://github.com/vllm-project/vllm/pull/70246) `[Bugfix][Inkling2] Read the conv cache in short_conv prefill tiles that end in padding` | bug,perf | main | - |
| - | [#70271](https://github.com/vllm-project/vllm/pull/70271) `[Rust Frontend][DeepSeek V4.1] Encode special-token spellings in client text as plain text` |  | main | - |
| - | [#70277](https://github.com/vllm-project/vllm/pull/70277) `[Bugfix][CuTe DSL] Use inline PTX in cute_utils.mbarrier` | bug | main | - |
| - | [#70285](https://github.com/vllm-project/vllm/pull/70285) `[Recipe] Kimi-K3.1-Pro: GB200 AgentX presets, align with InferenceX#5199` | infra,nvidia | main | - |
| - | [#70289](https://github.com/vllm-project/vllm/pull/70289) `[Refactor][Mamba] Unify MambaBase prefill checkpoint alignment interface` |  | main | - |
| - | [#70293](https://github.com/vllm-project/vllm/pull/70293) `[Bugfix][Frontend] Return 400 for non-iterable message tool_calls` | bug | main | - |
| - | [#70300](https://github.com/vllm-project/vllm/pull/70300) `[Model] HY4 Flash: support pipeline parallelism and DFly with PD disaggregation` |  | main | - |
| - | [#70305](https://github.com/vllm-project/vllm/pull/70305) `[ROCm][CI] Fix HY4 sequence parallel test on the ROCm decoder layer` | bug,infra,rocm | main | - |
| - | [#70307](https://github.com/vllm-project/vllm/pull/70307) `[Renderer] Move merging model-level media I/O defaults into renderer.` |  | main | - |
| - | [#70319](https://github.com/vllm-project/vllm/pull/70319) `[Rust Frontend] Reject media the prompt has no placeholder for as a request error` |  | main | - |
| - | [#70320](https://github.com/vllm-project/vllm/pull/70320) `[Rust Frontend] Report a malformed message content part's own error` |  | main | - |
| - | [#70321](https://github.com/vllm-project/vllm/pull/70321) `[Rust Frontend] Log --enable-logging-iteration-details records like Python` |  | main | - |
| - | [#70322](https://github.com/vllm-project/vllm/pull/70322) `[Rust Frontend] Name the engine's device in the KV cache usage log lines` | perf | main | - |
| - | [#70323](https://github.com/vllm-project/vllm/pull/70323) `[Rust Frontend] Classify output stream errors like submit errors` |  | main | - |
| - | [#70325](https://github.com/vllm-project/vllm/pull/70325) `[Rust Frontend] Prefix /inference/v1/generate request IDs with generate-tokens- like Python` |  | main | - |
| - | [#70327](https://github.com/vllm-project/vllm/pull/70327) `[CI][LoRA] Enable embedding module LoRA in test_mixtral_lora` | infra | main | - |
| - | [#70333](https://github.com/vllm-project/vllm/pull/70333) `[CI][Kimi-K3] Expect prefiller prefix hits one unit lower under P/D` | infra | main | - |
| - | [#70340](https://github.com/vllm-project/vllm/pull/70340) `[Doc] Be less strict with Documenting User-Visible Changes` | bug | main | - |
| - | [#70348](https://github.com/vllm-project/vllm/pull/70348) `[CI] Use SingleRankGroup instead of dist_init in single-GPU kernel tests` | infra,perf | main | - |
| - | [#70374](https://github.com/vllm-project/vllm/pull/70374) `[Misc] Move Hugging Face references from `vllm-project` to `vllm` org` | infra,nvidia | main | - |
| - | [#70406](https://github.com/vllm-project/vllm/issues/70406) `[Bug]: VLLM_BATCH_INVARIANT=1 loads tuned LoRA shrink configs since #70197` | perf | ? | - |
| - | [#70418](https://github.com/vllm-project/vllm/issues/70418) `[Bug]: Mistral Large 4 fused Triton kernels turn NaN/inf into -0.0 (`_round_bf16` carries a NaN into the sign ` | bug,perf,risk,rocm | ? | - |
| - | [#70420](https://github.com/vllm-project/vllm/issues/70420) `[Bug]: TRITON_MLA returns its decode LSE in bf16, so the decode-context-parallel (DCP) combine loses precision` |  | ? | - |

### vLLM — Open / submitted (1050 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| - | [#68809](https://github.com/vllm-project/vllm/pull/68809) `[Bugfix][Quantization] Fold the NVFP4 MoE gate/up global-scale mismatch into w2` | bug,quant | main | - |
| - | [#68810](https://github.com/vllm-project/vllm/pull/68810) `[Bugfix][DeepSeek-V4] Serve weight-only NVFP4 routed experts (W4A16_NVFP4)` | bug,quant | main | - |
| - | [#68811](https://github.com/vllm-project/vllm/pull/68811) `[ROCm] Use the AITER paged-MQA dispatcher for MTP with DCP` | rocm | main | - |
| - | [#68812](https://github.com/vllm-project/vllm/pull/68812) `[Metrics][SpecDecode] Add draft-logits NaN statistics aligned with the verifier's read set` | bug,risk | main | - |
| - | [#68813](https://github.com/vllm-project/vllm/issues/68813) `[Bug]: DeepSeek-V3.2 / GLM-5.x drop the final-layer aux hidden state, so `extract_hidden_states` returns one f` |  | ? | - |
| - | [#68816](https://github.com/vllm-project/vllm/pull/68816) `[Draft onl] run nightly vllm whl` | infra | main | - |
| - | [#68819](https://github.com/vllm-project/vllm/pull/68819) `[Perf][Quantization] Skip GPTQ MoE layout copies before Marlin repack` | perf,quant | main | - |
| - | [#68821](https://github.com/vllm-project/vllm/pull/68821) `[Feature][KV Connector] Add PeerL1Connector to restore prefix KV from peer DP ranks and PD decode instances` | infra,perf | main | - |
| - | [#68822](https://github.com/vllm-project/vllm/pull/68822) `[Bugfix][LoRA] Allow row-padded outputs in Triton LoRA expand` | bug,rocm | main | - |
| - | [#68823](https://github.com/vllm-project/vllm/pull/68823) `[XPU] fix glm5.3 import failure` | bug,nvidia | main | - |
| - | [#68824](https://github.com/vllm-project/vllm/pull/68824) `[Bugfix] Capture final-layer aux hidden state in DeepSeek-V3.2` | bug | main | - |
| - | [#68828](https://github.com/vllm-project/vllm/pull/68828) `[Perf][DSA] Enable token-sharded sparse-MLA prefill under PCP` | perf | main | - |
| - | [#68830](https://github.com/vllm-project/vllm/pull/68830) `[Recipe] Qwen3.8-Flash-Next: add 4x B200 results, mark B200 supported` | infra,nvidia | main | - |
| - | [#68834](https://github.com/vllm-project/vllm/pull/68834) `[Perf][TurboQuant] Grouped MSE-key decode with in-kernel query rotation` | perf,quant | main | - |
| P1 | [#68835](https://github.com/vllm-project/vllm/pull/68835) `[Bugfix][KDA] Fix fused_recurrent_kda output shape and 2D state-index strides in FLA recurrent kernels` | bug,perf | main | - |
| - | [#68837](https://github.com/vllm-project/vllm/pull/68837) `[Bugfix][Mamba] Offer the coarse prompt-end checkpoint to KV connectors` | bug,perf | main | - |
| - | [#68846](https://github.com/vllm-project/vllm/pull/68846) `[KVConnector] Expose passive prefix hints for SimpleCPU and UMBP` | infra | main | - |
| - | [#68847](https://github.com/vllm-project/vllm/pull/68847) `[Bugfix][Build] Handle empty and zero-duration Ninja build logs` | bug,infra | main | - |
| - | [#68848](https://github.com/vllm-project/vllm/issues/68848) `[Bug]: GLM5.2 KV scale loading failure` | bug,quant | ? | - |
| - | [#68849](https://github.com/vllm-project/vllm/issues/68849) `[Feature]: Transformers backend: gpt-oss experts are never fused, and MXFP4 raises NotImplementedError` | perf,quant | ? | - |
| - | [#68850](https://github.com/vllm-project/vllm/pull/68850) `[Transformers backend] Support gpt-oss MXFP4` | quant | main | - |
| - | [#68853](https://github.com/vllm-project/vllm/pull/68853) `[Frontend][EPD] Return prompt features from Python Generate` |  | main | - |
| - | [#68855](https://github.com/vllm-project/vllm/pull/68855) `[fix] fix GLM5Next KV-scale name remapping for checkpoint compatibility` | bug,quant | main | - |
| - | [#68856](https://github.com/vllm-project/vllm/pull/68856) `[Kernel][Perf] Add SM90 ll_bf16 router GEMM tuning for DeepSeek-V4.1-Flash` | infra,nvidia,perf | main | - |
| - | [#68862](https://github.com/vllm-project/vllm/pull/68862) `[ROCm][Perf][Fusion] Fuse SiLU-and-mul with AITER static per-tensor FP8 quant` | perf,quant,rocm | main | - |
| - | [#68863](https://github.com/vllm-project/vllm/pull/68863) `[ROCm] Remove the FP8 MFMA paged attention mode` | quant,rocm | main | - |
| P1 | [#68865](https://github.com/vllm-project/vllm/pull/68865) `[ROCm][Perf][DSpark] Stack the DeepSeek-V4/V4.1 context WKV projections on ROCm` | infra,perf,rocm | main | - |
| - | [#68866](https://github.com/vllm-project/vllm/pull/68866) `[Bugfix][Scheduler] Admit external encoder cache hits after local compute is exhausted` | bug,perf | main | - |
| - | [#68872](https://github.com/vllm-project/vllm/pull/68872) `[Feature][KV Offload] Don't count transient tier I/O errors as back-pressure` |  | main | - |
| - | [#68873](https://github.com/vllm-project/vllm/pull/68873) `[Bugfix][Rust Frontend] Serialize null stream fields like Python` | bug | main | - |
| - | [#68876](https://github.com/vllm-project/vllm/issues/68876) `[RFC]: Embedding-similarity ReadStrategy for /v1/systemone (kakaocorp/kanana-2-v-decide-3b-2611)` |  | ? | - |
| - | [#68877](https://github.com/vllm-project/vllm/issues/68877) `[Benchmark] Qwen3.8-27B-FP8 at 256K on one RTX 4090 48GB: 18-batch code review — vLLM 0.34.0 vs FastLLM 1.9.2 ` | perf,quant | ? | - |
| - | [#68878](https://github.com/vllm-project/vllm/pull/68878) `[Model] Add Kanana-2-v-decide to structured decisions` |  | main | - |
| - | [#68879](https://github.com/vllm-project/vllm/pull/68879) `[Docs] Fix duplicate generation and relative link resolution in generate_examples.py` | bug,infra | main | - |
| - | [#68882](https://github.com/vllm-project/vllm/pull/68882) `[Model] Add GLiDE-27B structured decision support` |  | main | - |
| - | [#68885](https://github.com/vllm-project/vllm/issues/68885) `[Bug][Multimodal] Muse-Spark-Open: encoder profiling uses a 4-frame dummy while the model samples up to 600 — ` |  | ? | - |
| - | [#68886](https://github.com/vllm-project/vllm/pull/68886) `[Bugfix][Multimodal] Profile the Muse-Spark-Open encoder at real frame counts (profiling-data correctness)` | bug | main | - |
| - | [#68889](https://github.com/vllm-project/vllm/pull/68889) `[Perf][DSV4.1] Enable candidate-only scoring for SM90 PCP prefill` | infra,nvidia,perf | main | - |
| - | [#68890](https://github.com/vllm-project/vllm/issues/68890) `[Feature]: Support attention-only LoRA under MRV2 prefill context parallelism (PCP)` |  | ? | - |
| - | [#68891](https://github.com/vllm-project/vllm/issues/68891) `[RFC]: Token-Level Handoff for Encoder Disaggregation` |  | ? | - |
| - | [#68892](https://github.com/vllm-project/vllm/pull/68892) `[ROCm][KV Connector] MoRIIO: custom_mem_pool=AMD_GEM keeps the KV cache in amdgpu GEM BOs` | perf,rocm | main | - |
| - | [#68894](https://github.com/vllm-project/vllm/issues/68894) `[Performance]: Quantize Humming per-token FP8 activations before AgRs dispatch` | perf,quant | ? | - |
| - | [#68896](https://github.com/vllm-project/vllm/pull/68896) `[Perf][MoE] Add opt-in per-token FP8 dispatch for Humming` | infra,perf,quant | main | - |
| - | [#68897](https://github.com/vllm-project/vllm/issues/68897) `[Bug]: DeepSeek-V4-Flash + DSpark TP4 on SM120: intermittent CUDA_ERROR_ILLEGAL_ADDRESS in KV-cache sizing war` | nvidia,perf,quant | ? | - |
| - | [#68899](https://github.com/vllm-project/vllm/pull/68899) `[Core] Prefill hold without data parallelism` | infra | main | - |
| - | [#68902](https://github.com/vllm-project/vllm/pull/68902) `[Bugfix] Avoid calling torch.cuda.is_available() before worker fork` | bug,nvidia | main | - |
| - | [#68903](https://github.com/vllm-project/vllm/pull/68903) `[WIP] Support Mooncake Store SSD offloading` | perf | main | - |
| - | [#68905](https://github.com/vllm-project/vllm/pull/68905) `[Security][Rust Frontend] Validate Qwen2-VL multimodal ranges` |  | main | - |
| - | [#68906](https://github.com/vllm-project/vllm/issues/68906) `[Bug]: DeepSeek-V4.1-Flash PP2 warmup hits the mHC residual assertion on H200 at the 20/20 split` | nvidia | ? | - |
| - | [#68908](https://github.com/vllm-project/vllm/pull/68908) `[Bugfix][KV Offload] Account for full pages in partial-tail sync loads` | bug,infra | main | - |
| - | [#68909](https://github.com/vllm-project/vllm/pull/68909) `[Bugfix][Rust Frontend] Cut echoed prompt top_logprobs to logprobs + 1, like Python` | bug | main | - |
| - | [#68916](https://github.com/vllm-project/vllm/issues/68916) `[Bug]:  SIGSEGV during TP=2 / DP=2 initialization on 4× NVIDIA L20; disabling custom all-reduce avoids the cra` | bug,nvidia | ? | - |
| - | [#68919](https://github.com/vllm-project/vllm/issues/68919) `[Bug][ROCm] GLM-5.3 with `index_topk_freq` > 1 dies at load in the AMD DeepSeek V3.2 loader: `KeyError 'layers` | rocm | ? | - |
| P1 | [#68920](https://github.com/vllm-project/vllm/issues/68920) `[Performance][ROCm] GLM-5.3 runs with no CUDA graphs on mixed steps on gfx942 since the ROCm breakable default` | nvidia,perf,rocm | ? | - |
| - | [#68931](https://github.com/vllm-project/vllm/pull/68931) `[Bugfix][Distributed] Don't switch the caller's CUDA stream in standalone PyNcclCommunicator` | bug,nvidia | main | - |
| - | [#68932](https://github.com/vllm-project/vllm/pull/68932) `[Bugfix][Benchmark] Map --output-len to the speed_bench dataset` | bug,perf | main | - |
| P0 | [#68935](https://github.com/vllm-project/vllm/pull/68935) `[ROCm] Fix GLM-5.x decode context parallel with fp8_ds_mla in the AMD DeepSeek V3.2 attention` | bug,rocm | main | - |
| - | [#68936](https://github.com/vllm-project/vllm/pull/68936) `[Core] Add model-load hooks for worker extensions` |  | main | - |
| - | [#68937](https://github.com/vllm-project/vllm/pull/68937) `[Bugfix][Multimodal] Keep the processed audio feature lengths in Qwen3-Omni` | bug | main | - |
| - | [#68938](https://github.com/vllm-project/vllm/issues/68938) `[RFC]: Rank-local host backing and SM120 DCP for HiSparse` | nvidia | ? | - |
| - | [#68939](https://github.com/vllm-project/vllm/pull/68939) `[CPU][Sampler] Triton top-k/top-p kernel for x86 CPU` | infra,perf,rocm | main | - |
| - | [#68940](https://github.com/vllm-project/vllm/pull/68940) `[Rust Frontend] Add Render configuration fingerprint` |  | main | - |
| - | [#68941](https://github.com/vllm-project/vllm/pull/68941) `[XPU][HiSparse][WIP] Add XPU HiSparse backend and per-backend host pool allocation ` | nvidia | main | - |
| - | [#68942](https://github.com/vllm-project/vllm/pull/68942) `[Bug][NVIDIA][DSv4.1] Sparse indexer asserts at startup with prefill CUDA graphs when a padded decode batch ha` | bug,nvidia | main | - |
| - | [#68945](https://github.com/vllm-project/vllm/pull/68945) `[Feature][Quantization]: Add 2-bit Kitty KV quantization with dynamic precision boosting.` | infra,nvidia,quant | main | - |
| - | [#68946](https://github.com/vllm-project/vllm/pull/68946) `[ROCm][Bugfix] Fix breakable cudagraph defaults for GLM DSA` | bug,nvidia,rocm | main | - |
| - | [#68947](https://github.com/vllm-project/vllm/pull/68947) `[Security] Bound xLAM code-fence matching` |  | main | - |
| - | [#68949](https://github.com/vllm-project/vllm/pull/68949) `[Parser] Migrate HY V4 reasoning and tool parsers to Parser Engine` |  | main | - |
| - | [#68959](https://github.com/vllm-project/vllm/issues/68959) `[RFC][XPU] Enable HiSparse on Intel XPU` | nvidia | ? | - |
| - | [#68960](https://github.com/vllm-project/vllm/pull/68960) `[CI][ROCm] Layer math in the float64 reference (T2 of #68016)` | infra,rocm | main | - |
| - | [#68961](https://github.com/vllm-project/vllm/pull/68961) `[Bugfix][Distributed] Gate MNNVL buffer setup on multicast support` | bug | main | - |
| - | [#68963](https://github.com/vllm-project/vllm/pull/68963) `[CI] Run pre-commit when auto-merge is turned on` | infra | main | - |
| - | [#68964](https://github.com/vllm-project/vllm/issues/68964) `[Bug]: GDN decode hangs — host thread blocked inside CUDA driver call (cuModuleLoadData / cuLaunchKernel) in t` | bug,nvidia,quant,rocm | ? | - |
| - | [#68966](https://github.com/vllm-project/vllm/pull/68966) `[Core] Decode states at prefix-match boundaries for hybrid prefix caching` | perf | main | - |
| - | [#68970](https://github.com/vllm-project/vllm/pull/68970) `[Bugfix][Model] Skip unbuilt indexer weights in DeepseekV32Model loaders` | bug,infra | main | - |
| - | [#68972](https://github.com/vllm-project/vllm/pull/68972) `[ROCm][RDNA][Perf] Fuse Qwen3.5 GDN in_proj_qkvz + in_proj_ba on gfx1100 and gfx1201` | perf,rocm | main | - |
| - | [#68977](https://github.com/vllm-project/vllm/pull/68977) `[Quant] Keep uncalibrated KV scales at 1.0 under dummy loading` | quant | main | - |
| - | [#68980](https://github.com/vllm-project/vllm/pull/68980) `[Bugfix][Spec Decode] Bound the acceptance estimator's refit step on saturated predictions` | bug | main | - |
| P1 | [#68982](https://github.com/vllm-project/vllm/pull/68982) `[ROCm][Perf][Mistral] Mistral Large 4 specialized decode on gfx942 (MI325X) at TP8` | perf,rocm | main | - |
| - | [#68983](https://github.com/vllm-project/vllm/pull/68983) `[Core] Detect MLA from kv_lora_rank instead of a model_type allowlist` |  | main | - |
| - | [#68984](https://github.com/vllm-project/vllm/pull/68984) `[Perf][Multimodal] Skip encoder CUDA graphs whose budget is below the capture-axis row width` | nvidia,perf | main | - |
| - | [#68985](https://github.com/vllm-project/vllm/pull/68985) `[Doc] Add Control Plane deployment guide` |  | main | - |
| - | [#68990](https://github.com/vllm-project/vllm/pull/68990) `Disable any whitespace tool grammars` |  | main | - |
| - | [#68994](https://github.com/vllm-project/vllm/pull/68994) `[Perf][KV Connector] Batch Mooncake transfer descriptors across matching regions` | perf | main | - |
| - | [#68999](https://github.com/vllm-project/vllm/pull/68999) `[Bugfix][Core] Evict idle streaming sessions when KV blocks run out` | bug | main | - |
| - | [#69000](https://github.com/vllm-project/vllm/pull/69000) `[Model][Hardware][AMD] Enable AITER CudaCommunicator` | nvidia,rocm | main | - |
| - | [#69004](https://github.com/vllm-project/vllm/pull/69004) `[ROCm][RDNA][Perf] TRITON_ATTN: gfx1201 and gfx1100 2D launch for sliding-window prefill` | perf,rocm | main | - |
| - | [#69005](https://github.com/vllm-project/vllm/pull/69005) `[Perf] Load saved FlashInfer tactics before DS4.1F TP4 decode warmup` | nvidia,perf | main | - |
| - | [#69006](https://github.com/vllm-project/vllm/pull/69006) `[Attention][DCP] Add opt-in FlashInfer fused DCP A2A + LSE combine for MLA` | infra,nvidia,perf | main | - |
| - | [#69007](https://github.com/vllm-project/vllm/pull/69007) `[Quantization] Derive packed module mappings from the loader and catch stale ones` | quant | main | - |
| - | [#69008](https://github.com/vllm-project/vllm/pull/69008) `[Bugfix][NIXL][HiSparse] Support mixed-device KV registration for hybrid MLA+Mamba models` | bug | main | - |
| - | [#69011](https://github.com/vllm-project/vllm/pull/69011) `[Bugfix][CPU][LoRA] Skip KV-sharing fast prefill for LoRA batches in the CPU runner` | bug | main | - |
| - | [#69012](https://github.com/vllm-project/vllm/issues/69012) `[Bug]: Inkling 2 Small on SM12x (GB10 / DGX Spark): serves at TP8/EP8 over 8 nodes on the Hopper path, but the` | nvidia | ? | - |
| - | [#69014](https://github.com/vllm-project/vllm/pull/69014) `[Perf][Core] Pack the consumed audio of streaming sessions` | perf | main | - |
| - | [#69015](https://github.com/vllm-project/vllm/pull/69015) `[Perf][Frontend] Send mixed prompt-embeds without placeholder rows` | perf | main | - |
| - | [#69016](https://github.com/vllm-project/vllm/pull/69016) `[Bugfix][Multimodal] Align Gemma 4 encoder CUDA graph outputs with the placeholders` | bug,nvidia | main | - |
| - | [#69018](https://github.com/vllm-project/vllm/pull/69018) `[Doc][KV Offload] Document the CPU tier's /dev/shm requirement` | infra | main | - |
| - | [#69030](https://github.com/vllm-project/vllm/issues/69030) `[RFC]: Deprecate and remove the TorchAO quantization backend` | quant | ? | - |
| - | [#69031](https://github.com/vllm-project/vllm/pull/69031) `[Quantization][KV Cache] support NVFP4 KV cache for full attention + FP8 for sliding-window layers` | nvidia,perf,quant | main | - |
| - | [#69034](https://github.com/vllm-project/vllm/pull/69034) `[RL] Add stage_weights and trainer-managed pause APIs` |  | main | - |
| - | [#69035](https://github.com/vllm-project/vllm/pull/69035) `[Bugfix] Pythonic tool parsers: skip string arguments at C speed while streaming` | bug,perf | main | - |
| - | [#69036](https://github.com/vllm-project/vllm/pull/69036) `[RL][Model Loader] Enable LoRA under direct reload` | bug | main | - |
| - | [#69037](https://github.com/vllm-project/vllm/pull/69037) `[Bugfix][Muse] Keep MegaMoE expert storage across direct weight reloads` | bug,nvidia | main | - |
| - | [#69038](https://github.com/vllm-project/vllm/issues/69038) `[Bug]: After a KV connector loads the whole prompt, the recomputed last token is still reported as cached (cac` |  | ? | - |
| - | [#69040](https://github.com/vllm-project/vllm/pull/69040) `[ROCm][Perf][MoE] Keep a 32-column BF16 intermediate pad for AITER on CDNA3` | perf,rocm | main | - |
| - | [#69042](https://github.com/vllm-project/vllm/pull/69042) `[CI][Eval] Add a logprob drift eval: record a reference, compare a candidate` | infra | main | - |
| - | [#69043](https://github.com/vllm-project/vllm/pull/69043) `[Bugfix] Acquire at cluster scope on the Muse Spark dual-norm and draft-boundary cluster row sums` | bug | main | - |
| - | [#69044](https://github.com/vllm-project/vllm/pull/69044) `[XPU] Accept FLEX_ATTENTION as an explicit attention backend` | nvidia | main | - |
| - | [#69045](https://github.com/vllm-project/vllm/pull/69045) `[Rust Frontend] Fix shm-object-storage tests on macOS` | bug | main | - |
| - | [#69046](https://github.com/vllm-project/vllm/issues/69046) `[Bug]: Inkling 2 Mini Docker image missing H100 CUDA kernels` | bug,infra,nvidia,perf | ? | - |
| - | [#69047](https://github.com/vllm-project/vllm/issues/69047) `[Bug]: Illegal memory access with Qwen3.5-family MTP (method=mtp, k=3) when two engines share one H200 under C` | bug,nvidia,risk | ? | - |
| - | [#69049](https://github.com/vllm-project/vllm/pull/69049) `[Bugfix][Attention] TRTLLM prefill with BF16 query and FP8 KV applies k/v scales once` | bug,nvidia,quant | main | - |
| - | [#69050](https://github.com/vllm-project/vllm/pull/69050) `[Bugfix][Attention] MLA decode follows reloaded FP8 KV-cache scales` | bug,infra,nvidia,perf,quant | main | - |
| - | [#69051](https://github.com/vllm-project/vllm/pull/69051) `[Bugfix][Attention] FULL-graph decode follows reloaded KV scales or refuses the update` | bug,infra,nvidia,perf,quant,rocm | main | - |
| - | [#69053](https://github.com/vllm-project/vllm/pull/69053) `[Test][Kernel] Add regression test ensuring Inkling2 kernels build for Hopper (sm_90)` | bug,infra,nvidia,perf | main | - |
| - | [#69054](https://github.com/vllm-project/vllm/pull/69054) `[Frontend] Replace `VLLM_TOOL_JSON_ERROR_AUTOMATIC_RETRY` with `--enable-tool-json-retry`` |  | main | - |
| - | [#69057](https://github.com/vllm-project/vllm/pull/69057) `[HiSparse] Support DFly speculative decoding on HY4` |  | main | - |
| P1 | [#69058](https://github.com/vllm-project/vllm/issues/69058) `[Bug]: HF3FS connector reports a failed load as finished and never returns the failed block IDs` | rocm | ? | - |
| - | [#69059](https://github.com/vllm-project/vllm/pull/69059) `[Feature][HiSparse] Reuse GPU Main KV buffers across prefill layers` | nvidia,perf | main | - |
| - | [#69060](https://github.com/vllm-project/vllm/pull/69060) `[Bugfix][Rust Frontend] Preserve pre-v11 Mistral tool calls` | bug | main | - |
| - | [#69062](https://github.com/vllm-project/vllm/pull/69062) `[Bugfix][EPLB] Load redundant experts from stacked checkpoints` | bug | main | - |
| - | [#69067](https://github.com/vllm-project/vllm/issues/69067) `[RFC]: End-to-end multimodal CI coverage for the Rust frontend` | infra | ? | - |
| - | [#69068](https://github.com/vllm-project/vllm/pull/69068) `[CI][Rust Frontend] Run the multimodal image tests against the Rust frontend` | infra | main | - |
| - | [#69069](https://github.com/vllm-project/vllm/pull/69069) `[CI][Rust Frontend] Add video and transparent-image multimodal tests` | infra | main | - |
| - | [#69070](https://github.com/vllm-project/vllm/pull/69070) `[Bugfix] platforms: turn missing CUDA runtime into an actionable import error` | bug,nvidia | main | - |
| - | [#69071](https://github.com/vllm-project/vllm/pull/69071) `[RL][Model Loader] Load plan: planned refit cases per RL family on checkpoints cut at test time` | infra | main | - |
| - | [#69074](https://github.com/vllm-project/vllm/pull/69074) `[RL][Model Loader] Load plan: label each write by the tensor that contains it` |  | main | - |
| - | [#69075](https://github.com/vllm-project/vllm/pull/69075) `[RL][Model Loader] Load plan: trace detach as a view` |  | main | - |
| - | [#69077](https://github.com/vllm-project/vllm/pull/69077) `[MoE] Shuffle block-FP8 TRT-LLM MoE weights in place with a word gather` | nvidia,quant | main | - |
| - | [#69079](https://github.com/vllm-project/vllm/pull/69079) `[Perf][GLM-5.3] Project only selected MTP draft rows` | perf | main | - |
| - | [#69081](https://github.com/vllm-project/vllm/issues/69081) `[Bug]: Inkling 2 Mini image: DSpark draft fails on SM120 (RTX PRO 6000) - reshape_and_cache_flash has no SM120` | nvidia,perf | ? | - |
| - | [#69082](https://github.com/vllm-project/vllm/issues/69082) `[RFC]: Partial-block prefix caching as the default path for every KV cache group` | perf | ? | - |
| - | [#69083](https://github.com/vllm-project/vllm/pull/69083) `[Recipe] Enable CUDA graphs for Qwen3.8-27B NVFP4 on a single RTX 5090` | infra,nvidia,quant | main | - |
| - | [#69088](https://github.com/vllm-project/vllm/pull/69088) `[Bugfix][Model] Qwen3.5: build embed_tokens only on the pipeline ranks that use it` | bug,infra | main | - |
| - | [#69091](https://github.com/vllm-project/vllm/pull/69091) `[Recipes Tool][XPU] Enable Intel Arc Pro B70 with extensible hardware detection backends and sweep tuning` | nvidia,perf | main | - |
| - | [#69092](https://github.com/vllm-project/vllm/pull/69092) `[Bugfix][KV Connector][Mooncake] Pass trust_env=False to bootstrap httpx.AsyncClient` | bug | main | - |
| - | [#69093](https://github.com/vllm-project/vllm/pull/69093) `[Perf][Multimodal] Transpose EXIF orientation in place for loader-owned images` | perf | main | - |
| - | [#69094](https://github.com/vllm-project/vllm/pull/69094) `feat: alignment on rust frontend with max_tokenize_tokens` |  | main | - |
| - | [#69095](https://github.com/vllm-project/vllm/pull/69095) `[Bugfix][KV Connector] Report HF3FS failed loads and prevent repeated reloads` | bug | main | - |
| - | [#69096](https://github.com/vllm-project/vllm/pull/69096) `[Bugfix][Model] Avoid reshape_and_cache_flash in Inkling2 DSpark KV write` | bug,infra | main | - |
| - | [#69097](https://github.com/vllm-project/vllm/pull/69097) `[Stacked on #67850][ROCm][DeepSeek-V4.1-Flash] amd_kernels routes for DEP8 on MI355X (fused EP8 MoE, static ex` | infra,perf,rocm | main | - |
| - | [#69102](https://github.com/vllm-project/vllm/pull/69102) `[Bugfix][Benchmark] Fix --sort in prefix-caching benchmark` | bug,perf | main | - |
| - | [#69103](https://github.com/vllm-project/vllm/issues/69103) `[Bug]: Inkling 2 Mini image on B200: tile-8 TRT-LLM-gen NVFP4 expert GEMM (t128x8x512_s5_..._c1x1x1) hits an i` | bug,nvidia,quant,risk | ? | - |
| - | [#69104](https://github.com/vllm-project/vllm/pull/69104) `[Bugfix][Model] Inkling 2 Mini: drop the tile-8 TRT-LLM-gen expert GEMM (illegal memory access on B200 driver ` | bug,nvidia,risk | main | - |
| - | [#69105](https://github.com/vllm-project/vllm/pull/69105) `[Perf][PCP] Group prefill rows by context so MLA packs one context chunk` | perf | main | - |
| - | [#69106](https://github.com/vllm-project/vllm/pull/69106) `[Security] Bound the padded torchaudio resampling kernel` | perf | main | - |
| - | [#69107](https://github.com/vllm-project/vllm/pull/69107) `[Amnaro][AMD][MI300X][DS V4.1 Flash] Mono decode on the first N layers (--monokernel-layers) so the gfx942 fus` | perf,rocm | main | - |
| - | [#69109](https://github.com/vllm-project/vllm/pull/69109) `[Bugfix][Pooling] Fix Mistral-format weight loading with pooling runner` | bug | main | - |
| - | [#69111](https://github.com/vllm-project/vllm/pull/69111) `[Spec Decode] Reload in-checkpoint draft weights on reload_weights` |  | main | - |
| - | [#69113](https://github.com/vllm-project/vllm/pull/69113) `[Bugfix][CPU] Guard expert_num > 0 in cpu_fused_moe` | bug,perf | main | - |
| - | [#69114](https://github.com/vllm-project/vllm/issues/69114) `[Doc]: Add an automatic tool-calling smoke check to the DeepSeek V4.1 Flash recipe` |  | ? | - |
| - | [#69115](https://github.com/vllm-project/vllm/issues/69115) `[RFC]: [Rust Frontend] Speech-to-text APIs (`/v1/audio/transcriptions`, `/v1/audio/translations`)` |  | ? | - |
| - | [#69117](https://github.com/vllm-project/vllm/issues/69117) `[Doc]: Distinguish the KV-cache concurrency estimate from SLA capacity` | perf | ? | - |
| - | [#69119](https://github.com/vllm-project/vllm/pull/69119) `[Rust Frontend] Export vllm:admission_rejections` | infra | main | - |
| - | [#69120](https://github.com/vllm-project/vllm/pull/69120) `[Bugfix][CPU] Validate topk_ids values in fused_experts_cpu` | bug,perf | main | - |
| - | [#69121](https://github.com/vllm-project/vllm/pull/69121) `[Bugfix][DP] Fail fast when the data parallel RPC port is already in use` | bug | main | - |
| - | [#69123](https://github.com/vllm-project/vllm/pull/69123) `[Rust Frontend] Register speech-to-text routes for transcription models` |  | main | - |
| - | [#69124](https://github.com/vllm-project/vllm/pull/69124) `[Bugfix][Tool Parser] DeepSeek V3/V3.1: keep content that shares a delta with the tool call start tokens` | bug | main | - |
| - | [#69126](https://github.com/vllm-project/vllm/pull/69126) `[Docs][Spec Decode][LoRA] Mark LoRA x SD as partial; test Qwen3.5 MTP with LoRA` |  | main | - |
| - | [#69130](https://github.com/vllm-project/vllm/issues/69130) `[Bug]: merge_attn_states reads the wrong token from a head-sliced suffix in Triton and native CUDA` | bug,nvidia,rocm | ? | - |
| - | [#69131](https://github.com/vllm-project/vllm/pull/69131) `[Recipe] Add DeepSeek V4.1 tool-calling smoke check` | infra | main | - |
| - | [#69133](https://github.com/vllm-project/vllm/pull/69133) `[Bugfix][Frontend] Count streamed transcription prompt tokens once per audio chunk` | bug | main | - |
| - | [#69137](https://github.com/vllm-project/vllm/issues/69137) `KV transfer scheduler frees blocks unconditionally in `_update_from_kv_xfer_finished` — assert crash reproduce` | bug | ? | - |
| - | [#69138](https://github.com/vllm-project/vllm/pull/69138) `[Bugfix][Attention] Use tensor strides in merge_attn_states` | bug | main | - |
| - | [#69139](https://github.com/vllm-project/vllm/issues/69139) `[Bug]: Scheduler over-admits past max_num_seqs when it skips a resumed streaming-input session, and the GPU wo` | bug | ? | - |
| - | [#69141](https://github.com/vllm-project/vllm/pull/69141) `[Model][Quantization] Inkling 2: compressed-tensors routed experts (W4A16/W4A8/W8A8)` | quant | main | - |
| - | [#69144](https://github.com/vllm-project/vllm/pull/69144) `[Model Loader][Run:ai] Row-ranged object-storage loading for oversized checkpoint tensors` |  | main | - |
| - | [#69146](https://github.com/vllm-project/vllm/pull/69146) `[Perf][MoE] Reduce B12X FP4 weight preparation memory and latency` | perf,quant | main | - |
| - | [#69147](https://github.com/vllm-project/vllm/pull/69147) `[Feature][MoE] Add opt-in FlashInfer nosync for SM120 MXFP4 EP` | nvidia,quant | main | - |
| - | [#69149](https://github.com/vllm-project/vllm/pull/69149) `[Bugfix][Parser] Honor typed additionalProperties in dictionary-valued tool arguments` | bug | main | - |
| - | [#69150](https://github.com/vllm-project/vllm/pull/69150) `[Rust Frontend] Log the X-Forwarded-For client behind a trusted proxy` |  | main | - |
| - | [#69152](https://github.com/vllm-project/vllm/issues/69152) `[Performance]: Fused CUDA GDN MTP decode kernel stores a full recurrent state per draft token` | nvidia,perf | ? | - |
| - | [#69153](https://github.com/vllm-project/vllm/pull/69153) `[Bugfix][Metrics] Fix negative queue time for streaming-input sessions` | bug | main | - |
| - | [#69154](https://github.com/vllm-project/vllm/issues/69154) `[Bug]: GLM-5.3-Flash + MTP + prefix caching on v0.34.0 (B200, TP4): silent constant-token degeneration ("lockl` | bug,nvidia,perf,risk | ? | - |
| - | [#69155](https://github.com/vllm-project/vllm/pull/69155) `[Rust Frontend] Keep the tool-call start marker in text recovered from a malformed call` |  | main | - |
| - | [#69156](https://github.com/vllm-project/vllm/issues/69156) `[Feature]: Inkling 2 Mini on Ampere/Ada (SM80/86/89)` | quant | ? | - |
| - | [#69157](https://github.com/vllm-project/vllm/pull/69157) `[Core] Admit KV-ready requests before token scheduling in arrival order` |  | main | - |
| - | [#69158](https://github.com/vllm-project/vllm/pull/69158) `[Perf][Qwen4Exp] Use paged FA3 for fully visible QSA prefill on Hopper` | nvidia,perf | main | - |
| - | [#69159](https://github.com/vllm-project/vllm/pull/69159) `[Bugfix][Compilation] Warm up compile sizes missing from the CUDA graph plan` | bug,nvidia | main | - |
| - | [#69160](https://github.com/vllm-project/vllm/pull/69160) `[Perf][Kernel] Defer GDN spec decode state stores in the fused CUDA MTP kernel` | nvidia,perf | main | - |
| - | [#69161](https://github.com/vllm-project/vllm/issues/69161) `[Bug]: olmo3 tool parser: text before <function_calls> is dropped (stream=false) or the tool call is lost (str` |  | ? | - |
| - | [#69162](https://github.com/vllm-project/vllm/pull/69162) `[Bugfix][Tool Parser] Olmo3: keep content that comes before <function_calls>` | bug | main | - |
| - | [#69166](https://github.com/vllm-project/vllm/pull/69166) `[Bugfix][Frontend] Yield once per engine step in the AsyncLLM output handler` | bug | main | - |
| - | [#69167](https://github.com/vllm-project/vllm/pull/69167) `[Inkling 2] Build Inkling2 kernels for Jetson Thor (SM110)` | infra,nvidia,perf | main | - |
| - | [#69169](https://github.com/vllm-project/vllm/pull/69169) `[Recipe] Inkling 2 Mini: Jetson AGX Thor` | infra | main | - |
| - | [#69171](https://github.com/vllm-project/vllm/pull/69171) `[Bugfix][RL] Release extensible KV cache allocator cap during sleep` | bug,infra,perf | main | - |
| - | [#69172](https://github.com/vllm-project/vllm/pull/69172) `[ROCm][Kimi-K3.1] amd_kernels routes for Kimi-K3.1-Pro TP8/DCP8 on MI355X` | perf,rocm | k31-amd-tracking | - |
| - | [#69173](https://github.com/vllm-project/vllm/issues/69173) `[Bug]: hy_v4 tool parser returns an argument as a string when its schema uses allOf` |  | ? | - |
| - | [#69174](https://github.com/vllm-project/vllm/pull/69174) `[Bugfix][Tool Parser] Resolve allOf schemas in HYV4 argument types` | bug | main | - |
| - | [#69176](https://github.com/vllm-project/vllm/pull/69176) `[Bugfix][Kernel] Do not split strided logits in `top_k_per_row_decode`` | bug,perf | main | - |
| - | [#69177](https://github.com/vllm-project/vllm/pull/69177) `[Bugfix][Spec Decode] Use W8A16 for the fp8 draft lm_head on CUDA GPUs without FP8 GEMMs` | bug,nvidia,quant | main | - |
| - | [#69178](https://github.com/vllm-project/vllm/pull/69178) `[Bugfix][Model Loader] Bound safetensors header reads before allocation` | bug | main | - |
| - | [#69180](https://github.com/vllm-project/vllm/pull/69180) `[Spec Decode][Mamba] GDN ReplaySSM for Qwen3.5/3.6 speculative decoding` |  | main | - |
| - | [#69181](https://github.com/vllm-project/vllm/pull/69181) `[Perf][Model] Inkling 2: back only readable sconv-state blocks on SM12x` | infra,perf | main | - |
| - | [#69183](https://github.com/vllm-project/vllm/issues/69183) `[Bug]: compressed-tensors W4A8 int (CompressedTensorsWNA8Int) serves W4A16 on SM86: Marlin takes the layer, an` | quant | ? | - |
| - | [#69185](https://github.com/vllm-project/vllm/issues/69185) `[Bug]: Structured outputs with the outlines backend return 500 for models whose tokenizer has no eos_token (e.` | rocm | ? | - |
| - | [#69187](https://github.com/vllm-project/vllm/pull/69187) `[Test] Run the TRTLLM-Gen MoE tests only on SM10x` | nvidia | main | - |
| - | [#69188](https://github.com/vllm-project/vllm/pull/69188) `fix(v1): handle tokenizers without eos_token in outlines backend (#69185)` | bug | main | - |
| - | [#69189](https://github.com/vllm-project/vllm/pull/69189) `[Bugfix] Count the recomputed token on full async KV cache hits` | bug,perf | main | - |
| - | [#69190](https://github.com/vllm-project/vllm/issues/69190) `[Bug]: Qwen3 XML tool parser silently drops tool calls when Qwen3.8 INT4 emits <\|im_start\|> inside <tool_call>` | quant,risk | ? | - |
| - | [#69191](https://github.com/vllm-project/vllm/pull/69191) `[ROCm][Attention] FlyDSL FP8 extend kernel for the FP8-query prefill path` | perf,quant,rocm | main | - |
| - | [#69192](https://github.com/vllm-project/vllm/pull/69192) `[Test] Skip CUTLASS int8 scaled_mm tests on SM100+` | nvidia,quant | main | - |
| - | [#69194](https://github.com/vllm-project/vllm/pull/69194) `[Test][Kernel] Cover the rounding order in weighted RMSNorm` | perf | main | - |
| - | [#69195](https://github.com/vllm-project/vllm/pull/69195) `[Bugfix][Parser] Qwen3: repair stray <\|im_start\|> before function= in tool calls` | bug | main | - |
| P1 | [#69197](https://github.com/vllm-project/vllm/pull/69197) `[Bugfix] Fix GQA head-tile mapping in Triton decode attention` | bug,rocm | main | - |
| - | [#69198](https://github.com/vllm-project/vllm/pull/69198) `[CI] Vary tile sizes only for FlexAttention in batch-invariance tests` | infra | main | - |
| - | [#69199](https://github.com/vllm-project/vllm/issues/69199) `[Bug]: Triton fp32 -> FP8 (e4m3) casts round twice on SM89 (Ada): FP8 KV cache and NVFP4 emulation store value` | perf,quant,rocm | ? | - |
| - | [#69200](https://github.com/vllm-project/vllm/pull/69200) `[Bugfix][Kernel] Round fp32 -> e4m3 once in the Triton FP8 KV cache store on SM89` | bug,infra,perf,quant,rocm | main | - |
| - | [#69201](https://github.com/vllm-project/vllm/pull/69201) `[Bugfix][Parser] Accept `function=` when a Qwen3 tool call loses the `<` of its opener` | bug | main | - |
| - | [#69202](https://github.com/vllm-project/vllm/pull/69202) `[Bugfix][Frontend] Mark background /v1/responses as in_progress while generating` | bug | main | - |
| - | [#69203](https://github.com/vllm-project/vllm/pull/69203) `[Bugfix] Support NamedTuple parameters in direct_register_custom_op` | bug | main | - |
| - | [#69204](https://github.com/vllm-project/vllm/issues/69204) `[Performance]: Mamba2 SSD prefill cost grows with the number of short prompts in a step, not with tokens (abou` | perf | ? | - |
| - | [#69205](https://github.com/vllm-project/vllm/pull/69205) `[Perf][Kernel] Mamba2 SSD prefill: skip dead work for short sequences` | perf | main | - |
| - | [#69206](https://github.com/vllm-project/vllm/issues/69206) `[Performance]: Mamba2 _chunk_scan_fwd_kernel slows down about 2x past 16k-24k tokens per call because its laun` | perf | ? | - |
| - | [#69207](https://github.com/vllm-project/vllm/pull/69207) `[Perf][Kernel] Mamba2 SSD chunk_scan: launch all heads of a chunk together` | perf | main | - |
| - | [#69208](https://github.com/vllm-project/vllm/pull/69208) `[Bugfix][Frontend] Mark background /v1/responses as in_progress while generating` | bug | main | - |
| - | [#69209](https://github.com/vllm-project/vllm/issues/69209) `[Bug]: Elastic EP: a failed scale-up leaves an uncancellable future that kills an EngineCore 30 minutes later` | bug,quant | ? | - |
| - | [#69210](https://github.com/vllm-project/vllm/issues/69210) `[Bug]: Fused collective benchmark omits measured baselines when computing speedups` | bug,perf,quant | ? | - |
| - | [#69212](https://github.com/vllm-project/vllm/pull/69212) `[CI][XPU] Restore fail-fast guard for unsupported GLM-5.3-Flash and Engram validation coverage` | infra,nvidia | main | - |
| - | [#69214](https://github.com/vllm-project/vllm/pull/69214) `[Model] Add Dory2.0 support` | infra,nvidia | main | - |
| - | [#69215](https://github.com/vllm-project/vllm/pull/69215) `[Bugfix][MoRIIO] Give WRITE parallel sampling siblings their own transfer id` | bug,rocm | main | - |
| - | [#69216](https://github.com/vllm-project/vllm/pull/69216) `[Perf][Kernel][DSv4.1] Run the CuTe DSL mHC boundary on SM90 above the SM80 kernels' rows` | infra,nvidia,perf | main | - |
| - | [#69218](https://github.com/vllm-project/vllm/pull/69218) `[Perf][Attention] Use block size 64 for FA4 H512 on Hopper with BF16/FP16 KV` | nvidia,perf | main | - |
| - | [#69221](https://github.com/vllm-project/vllm/pull/69221) `[Feature][PCP] Support attention, lm_head, and routed-expert LoRA with MRV2 PCP` |  | main | - |
| - | [#69222](https://github.com/vllm-project/vllm/pull/69222) `[Bugfix][Executor] Drain worker replies after a failed collective RPC` | bug | main | - |
| - | [#69223](https://github.com/vllm-project/vllm/pull/69223) `[MM][CG] Add encoder CUDA graph support for Phi-4-reasoning-vision` | nvidia | main | - |
| - | [#69224](https://github.com/vllm-project/vllm/pull/69224) `[Bugfix][Elastic EP] Abort prepared Elastic EP scaling on prepare failure` | bug | main | - |
| - | [#69225](https://github.com/vllm-project/vllm/pull/69225) `[Bugfix][Attention] Keep DeepSeek-V4 prefill out of FULL CUDA graphs` | bug,nvidia | main | - |
| - | [#69227](https://github.com/vllm-project/vllm/issues/69227) `[Bug]: lfm2 / olmo3 / pythonic / llama4_pythonic tool parsers, stream=true: a call with an unbalanced quote is` |  | ? | - |
| - | [#69228](https://github.com/vllm-project/vllm/issues/69228) `[Bug]: Intermittent CUDA OOM in DCP a2a combine fallback (`_dcp_a2a_send_recv_buffers`) at high concurrency wi` | nvidia | ? | - |
| - | [#69230](https://github.com/vllm-project/vllm/pull/69230) `[Bugfix][MRV2][Spec Decode] Profile the verify-step logits` | bug | main | - |
| - | [#69231](https://github.com/vllm-project/vllm/pull/69231) `[Kernel][Perf] Marlin: cap the K split for GEMMs with few output tiles` | perf,quant | main | - |
| - | [#69232](https://github.com/vllm-project/vllm/pull/69232) `[ROCm][Perf] FlyDSL INT4 QuickReduce: opt-in TP2 xGMI relay (ROCm/aiter#6236)` | infra,nvidia,perf,quant,rocm | main | - |
| - | [#69233](https://github.com/vllm-project/vllm/pull/69233) `[Bugfix][Tool Parser] Skip completion of closed blocks in streaming pythonic parsers` | bug | main | - |
| - | [#69234](https://github.com/vllm-project/vllm/pull/69234) `[Security] Bound Rust video memory per request` |  | main | - |
| - | [#69235](https://github.com/vllm-project/vllm/pull/69235) `[Docs] Point the Llama Stack integration page at OGX, its new name` |  | main | - |
| - | [#69236](https://github.com/vllm-project/vllm/pull/69236) `[Security] Bound default audio items per prompt` |  | main | - |
| - | [#69237](https://github.com/vllm-project/vllm/issues/69237) `[Feature]: Process checkpoint support for the native CPU KV offload connector (OffloadingConnector)` |  | ? | - |
| - | [#69238](https://github.com/vllm-project/vllm/issues/69238) `[Bug]: prefix_repetition can generate a shorter shared token prefix than requested` |  | ? | - |
| - | [#69239](https://github.com/vllm-project/vllm/pull/69239) `[Bugfix][Benchmark] Preserve shared token prefixes in prefix_repetition` | bug,perf | main | - |
| - | [#69240](https://github.com/vllm-project/vllm/pull/69240) `[Feature][ROCm][Quantization] Requantize DeepSeek-V4.1 MXFP4 experts to block FP8 at load time` | quant,rocm | main | - |
| - | [#69241](https://github.com/vllm-project/vllm/issues/69241) `[Bug]: Parser engine tool parsers (granite, llama3_json, inkling): arguments sent as a JSON-encoded string str` |  | ? | - |
| - | [#69242](https://github.com/vllm-project/vllm/pull/69242) `[Quantization] Online FP8: use the weight-only kernel table on GPUs without FP8 GEMMs` | perf,quant | main | - |
| - | [#69243](https://github.com/vllm-project/vllm/issues/69243) `[Bug]: Ripple parser drops all text after a tool-call/think tag that appears in plain prose` |  | ? | - |
| - | [#69245](https://github.com/vllm-project/vllm/pull/69245) `[ROCm][Perf][Mistral] Sparse MLA: use the fused AITER decode query on the Triton path` | perf,rocm | main | - |
| - | [#69246](https://github.com/vllm-project/vllm/pull/69246) `[Perf][Kernel] Mamba SSU: tuned B300 configs and a faster Blackwell fallback` | nvidia,perf | main | - |
| - | [#69247](https://github.com/vllm-project/vllm/pull/69247) `[Bugfix][HiSparse] Honor platform cache layouts and preserve resident copies` | bug,perf | main | - |
| - | [#69250](https://github.com/vllm-project/vllm/pull/69250) `[XPU] Fix GDN fp16 long-context readout overflow` | bug,nvidia,risk | main | - |
| - | [#69251](https://github.com/vllm-project/vllm/pull/69251) `[Bugfix][Pooling] Preserve BERT segment IDs during breakable CUDA graph replay` | bug,nvidia | main | - |
| - | [#69252](https://github.com/vllm-project/vllm/pull/69252) `[Mamba] Move FlashInfer ReplaySSM decode autotuning into the Mamba SSU kernel` | infra,nvidia,perf | main | - |
| P1 | [#69253](https://github.com/vllm-project/vllm/pull/69253) `[Bugfix][ROCm][MoRIIO] Preserve sliding-window KV blocks for READ P/D handoff` | bug,rocm | main | - |
| - | [#69254](https://github.com/vllm-project/vllm/pull/69254) `[Bugfix][ROCm][KV Offload] Check the CPU offload region against the amdkfd system memory limit` | bug,rocm | main | - |
| - | [#69255](https://github.com/vllm-project/vllm/pull/69255) `[Perf][Attention] Launch only active Triton fused-query head tiles` | perf,rocm | main | - |
| - | [#69256](https://github.com/vllm-project/vllm/pull/69256) `[Model][Multimodal] Kimi-K3/K3.1: Add video input` |  | main | - |
| - | [#69257](https://github.com/vllm-project/vllm/issues/69257) `[Bug]: bench serve omits probe counts when all probes fail` | bug,perf | ? | - |
| - | [#69258](https://github.com/vllm-project/vllm/issues/69258) `[Bug]: Qwen3-Next-80B next-token top-10 set changes between default splitting and splitting_ops=[] under Induc` | bug | ? | - |
| - | [#69259](https://github.com/vllm-project/vllm/pull/69259) `[Perf][DSA][PCP] Async CP: take the per-layer context gathers of PCP + DCP prefill off the main stream` | infra,nvidia,perf | main | - |
| - | [#69260](https://github.com/vllm-project/vllm/pull/69260) `[Bugfix] Fall back from DeepGEMM on SM12x when nvcc is older than 13.0` | bug | main | - |
| - | [#69261](https://github.com/vllm-project/vllm/pull/69261) `[KV Offload] Add opt-in filesystem access-time tracking` | infra | main | - |
| - | [#69262](https://github.com/vllm-project/vllm/pull/69262) `[Bugfix][Benchmark] Report probe counts when all probes fail` | bug,perf | main | - |
| - | [#69263](https://github.com/vllm-project/vllm/issues/69263) `[Feature]: Inkling 2 mini on Intel XPU` | nvidia | ? | - |
| - | [#69265](https://github.com/vllm-project/vllm/pull/69265) `[Bugfix][Parser] Keep Ripple markers mentioned in prose as literal text` | bug | main | - |
| P1 | [#69266](https://github.com/vllm-project/vllm/pull/69266) `[ROCm][Perf] QSA: run FP8 K/V sparse attention as FP8 MFMA on gfx942 and gfx950` | perf,quant,rocm | main | - |
| - | [#69268](https://github.com/vllm-project/vllm/pull/69268) `[Bugfix][Parser] Preserve literal reasoning tags in Ripple answers` | bug,infra | main | - |
| - | [#69269](https://github.com/vllm-project/vllm/issues/69269) `[Bug]: HF3FS connector can store another request's KV under a preempted request's block hashes` |  | ? | - |
| - | [#69270](https://github.com/vllm-project/vllm/pull/69270) `[Security] Handle invalid strftime formats in Rust chat templates` |  | main | - |
| - | [#69271](https://github.com/vllm-project/vllm/pull/69271) `[Bugfix][KV Connector] Finish HF3FS saves of preempted requests before reuse` | bug | main | - |
| - | [#69272](https://github.com/vllm-project/vllm/pull/69272) `[Bugfix][Kernel] Reject int8 azp on SM100+ instead of calling the SM90 kernel` | bug,nvidia,perf,quant | main | - |
| - | [#69273](https://github.com/vllm-project/vllm/pull/69273) `[Perf][TurboQuant] Parallel split reduction and small-batch KV splits for decode` | perf,quant | main | - |
| - | [#69275](https://github.com/vllm-project/vllm/pull/69275) `[Perf][Spec Decode] Run draft step 0 of Q-only drafters on last tokens only` | perf | main | - |
| - | [#69276](https://github.com/vllm-project/vllm/pull/69276) `[Spec Decode] Sparse top-K draft cache for probabilistic drafting (`draft_top_k`)` | perf | main | - |
| - | [#69277](https://github.com/vllm-project/vllm/pull/69277) `[Recipe] Qwen3.8-27B: add single RTX 3090 INT4 validation` | infra,quant | main | - |
| - | [#69278](https://github.com/vllm-project/vllm/pull/69278) `[CI][Eval] Add a logprob drift eval that measures its own rerun noise` | infra | main | - |
| - | [#69280](https://github.com/vllm-project/vllm/issues/69280) `[Inkling 2 Mini] Hybrid KV planner reserves ~1.7-2.7x the theoretical KV cache ("Add 7 padding layers, may was` | perf | ? | - |
| - | [#69281](https://github.com/vllm-project/vllm/issues/69281) `[Feature] Inkling 2 Mini on Ampere (A100 / RTX 3090) using NVFP4 + FP8 Marlin weight-only paths` | quant | ? | - |
| - | [#69282](https://github.com/vllm-project/vllm/pull/69282) `[Bugfix][Benchmarks] Fix mp.Queue drain race and join_thread deadlock in multi-turn serving benchmark` | bug,perf,risk | main | - |
| - | [#69283](https://github.com/vllm-project/vllm/issues/69283) `[RFC]: Fused NVFP4 MoE kernels for Muse Spark on Hopper (SM90)` | nvidia,perf,quant | ? | - |
| - | [#69284](https://github.com/vllm-project/vllm/pull/69284) `[Perf][Kernel] Muse Spark: fused NVFP4 MoE experts on Hopper (SM90)` | infra,nvidia,perf,quant | main | - |
| - | [#69286](https://github.com/vllm-project/vllm/pull/69286) `[Spec Decode][Mamba] Allow adaptive verification with Triton ReplaySSM on Mamba2` | rocm | main | - |
| - | [#69287](https://github.com/vllm-project/vllm/pull/69287) `[Bugfix][Spec Decode] Keep a reduced-vocabulary EAGLE-3 draft head after a dummy start` | bug | main | - |
| - | [#69288](https://github.com/vllm-project/vllm/pull/69288) `[Bugfix][Perf] Inkling 2: bucket max_ctas off the TRT-LLM-gen path` | bug,nvidia,perf | main | - |
| - | [#69290](https://github.com/vllm-project/vllm/pull/69290) `[Amnaro][AMD][MI300X][DS V4.1 Flash] One copy of the routed experts on gfx942 with mono decode (monokernel_sha` | rocm | main | - |
| - | [#69291](https://github.com/vllm-project/vllm/issues/69291) `[Bug][KV Connector] kv_load_failure_policy="recompute": a failed sync-load block stays a prefix-cache hit afte` | perf | ? | - |
| - | [#69292](https://github.com/vllm-project/vllm/issues/69292) `[v1] Lost worker-failure notification: race between register_failure_callback and the multiproc monitor thread` | bug,risk | ? | - |
| - | [#69299](https://github.com/vllm-project/vllm/pull/69299) `[Bugfix][KV Connector] Evict failed sync-load prefix-cache blocks` | bug,perf | main | - |
| - | [#69301](https://github.com/vllm-project/vllm/pull/69301) `[XPU] Enable direct symmetric-memory DCP A2A LSE reduce on XPU` | infra,nvidia | main | - |
| - | [#69302](https://github.com/vllm-project/vllm/pull/69302) `[Bugfix][Kernel] Backport exact cooperative and persistent top-k on candidate overflow to v0.32` | bug,perf,risk | releases/v0.32.0 | - |
| - | [#69303](https://github.com/vllm-project/vllm/issues/69303) ``SharedOffloadRegion` leaks an extra segment's file descriptor when `ftruncate` fails` | risk | ? | - |
| - | [#69304](https://github.com/vllm-project/vllm/issues/69304) ``TieringOffloadingSpec` creates a zero-length shared region and fails in `mmap` when `cpu_bytes_to_use` is sma` |  | ? | - |
| - | [#69305](https://github.com/vllm-project/vllm/pull/69305) `[Test] Check top logprobs in the online batch invariance test` |  | main | - |
| - | [#69306](https://github.com/vllm-project/vllm/issues/69306) `[Performance]: Whisper steps that admit new audio run fully eager (est. +25–30% throughput on H100 at high con` | nvidia,perf | ? | - |
| - | [#69307](https://github.com/vllm-project/vllm/pull/69307) `[Bugfix][Tool Parser] Stream plain replies that start with "[" in xlam and hunyuan_a13b` | bug | main | - |
| - | [#69308](https://github.com/vllm-project/vllm/pull/69308) `[Bugfix][Frontend] Transition background /v1/responses status to in_progress while generating` | bug | main | - |
| - | [#69311](https://github.com/vllm-project/vllm/pull/69311) `[Bugfix][Rust Frontend][Tokenizer] Fix split UTF-8 Tekken decoding` | bug | main | - |
| - | [#69313](https://github.com/vllm-project/vllm/pull/69313) `[Bugfix][Core] Fix lost worker-failure notification race in MultiprocExecutor` | bug,nvidia,risk | main | - |
| - | [#69316](https://github.com/vllm-project/vllm/pull/69316) `[Bugfix][Scheduler] Count resumed streaming sessions against the worker slot limit` | bug | main | - |
| - | [#69318](https://github.com/vllm-project/vllm/pull/69318) `[Quantization] Prefer Humming over Marlin for int4 group-128 linear layers on SM80` | quant | main | - |
| - | [#69319](https://github.com/vllm-project/vllm/pull/69319) `[Perf][MoE] Fold a power-of-two routed scale into the shared-expert add` | perf,quant | main | - |
| - | [#69322](https://github.com/vllm-project/vllm/pull/69322) `[ROCm][Perf][MoE] Fuse the MiniMax-M3 gate GEMM and sigmoid top-k (opt-in)` | perf,rocm | main | - |
| - | [#69324](https://github.com/vllm-project/vllm/pull/69324) `[Bugfix][Frontend] Report prompt_tokens_details in completions derender` | bug | main | - |
| - | [#69325](https://github.com/vllm-project/vllm/pull/69325) `[Bugfix][Tool Parser] Keep number arguments exact and valid JSON in dots, hy_v3 and hy_v4` | bug | main | - |
| - | [#69328](https://github.com/vllm-project/vllm/pull/69328) `[ROCm][Perf] W4A16: split-K and a rotated K loop for the gfx12 small-M Triton GEMM` | perf,quant,rocm | main | - |
| - | [#69330](https://github.com/vllm-project/vllm/pull/69330) `[LoRA][API] Expose LoRA pinning and unpinning via OpenAI HTTP API` |  | main | - |
| - | [#69331](https://github.com/vllm-project/vllm/issues/69331) `[Bug]: pythonic / llama4_pythonic tool parsers, stream=true with several tokens per delta: a valid call follow` | risk,rocm | ? | - |
| - | [#69337](https://github.com/vllm-project/vllm/pull/69337) `[Perf][ROCm][MoE] Alias MoE output buffer on ROCm without AITER` | perf,rocm | main | - |
| - | [#69338](https://github.com/vllm-project/vllm/pull/69338) `[Bugfix][CPU] Guard topk <= num_experts in biased_topk_cpu` | bug | main | - |
| P1 | [#69339](https://github.com/vllm-project/vllm/pull/69339) `[ROCm][Perf][DSv4.1] All-gather wo_b's MXFP8 input instead of all-reducing its output on large steps` | infra,perf,quant,rocm | main | - |
| - | [#69340](https://github.com/vllm-project/vllm/pull/69340) `[CP] Overlap DCP historical MLA KV gather with zero-SM copy-engine prefetch` | infra,nvidia,perf | main | - |
| - | [#69341](https://github.com/vllm-project/vllm/pull/69341) `[Bugfix][CPU] Validate slot_mapping range in concat_and_cache_mla_cpu` | bug | main | - |
| - | [#69342](https://github.com/vllm-project/vllm/pull/69342) `[Bugfix][Tool Parser] Release completed call when a later call never parses in streaming pythonic parsers` | bug,infra | main | - |
| - | [#69343](https://github.com/vllm-project/vllm/pull/69343) `[CP] Fetch only selected-row union in DCP KV prefetch for top-k reusing layers` | infra,nvidia | main | - |
| - | [#69344](https://github.com/vllm-project/vllm/pull/69344) `[CP] Keep resident per-rank indexer K replica across PCP+DCP prefill chunks` | infra,nvidia | main | - |
| - | [#69345](https://github.com/vllm-project/vllm/pull/69345) `[Bugfix][Compile] Keep XLA recompilation diagnostics out of cache keys` | bug,perf | main | - |
| - | [#69346](https://github.com/vllm-project/vllm/pull/69346) `[Bugfix][KV Offload] Fail fast when cpu_bytes_to_use is smaller than one chunk in TieringOffloadingSpec` | bug | main | - |
| - | [#69347](https://github.com/vllm-project/vllm/pull/69347) `[Bugfix][Parser] Fix streaming tool parsers dropping JSON-encoded string arguments` | bug | main | - |
| - | [#69349](https://github.com/vllm-project/vllm/pull/69349) `[Bugfix][Core] Reconcile lagging sliding-window hits before KV connector lookup` | bug,perf | main | - |
| - | [#69350](https://github.com/vllm-project/vllm/issues/69350) `[Bug]: FlashInfer 0.7.6rc1 compatibility blocked by cuDNN Frontend <1.33 cap` | nvidia | ? | - |
| - | [#69351](https://github.com/vllm-project/vllm/pull/69351) `[Bugfix][Structured Output] Detect implicit reasoning end on multi-token tool openers and Inkling` | bug | main | - |
| - | [#69352](https://github.com/vllm-project/vllm/issues/69352) `[Bug]: SHM multimodal cache — cancelled request stops cache reuse` | perf | ? | - |
| - | [#69353](https://github.com/vllm-project/vllm/pull/69353) `[Bugfix][Multimodal] Accept NumPy and tensor images in the remaining vLLM-owned processors` | bug | main | - |
| - | [#69355](https://github.com/vllm-project/vllm/pull/69355) `[Perf][MoE] Prefer Triton for block FP8 MoE on SM12x with TP` | perf,quant,rocm | main | - |
| - | [#69356](https://github.com/vllm-project/vllm/pull/69356) `[LoRA] Support per-request multi-adapter composition with static scales` | perf,quant | main | - |
| - | [#69358](https://github.com/vllm-project/vllm/issues/69358) `[Bug]: Built-in LMCacheConnectorV1 broken with declared dependency range lmcache>=0.5.6 (latest 0.5.8 removed ` |  | ? | - |
| - | [#69359](https://github.com/vllm-project/vllm/pull/69359) `[Perf][KV Offload] Prioritize fenced stores before background stores` | perf | main | - |
| - | [#69361](https://github.com/vllm-project/vllm/issues/69361) `[Perf][Frontend] Use orjson and reduce logging overhead for ORCA JSON headers` | perf | ? | - |
| - | [#69362](https://github.com/vllm-project/vllm/pull/69362) `[Perf][Frontend] Speed up ORCA JSON headers with orjson` | perf | main | - |
| - | [#69363](https://github.com/vllm-project/vllm/pull/69363) `[ROCm][Qwen4Exp] Skip the folded HC weight when AITER takes the unfolded one` | rocm | main | - |
| - | [#69364](https://github.com/vllm-project/vllm/pull/69364) `[ROCm][Perf] W4A16: dequantize-then-GEMM for prefill-sized batches on gfx12` | perf,quant,rocm | main | - |
| - | [#69365](https://github.com/vllm-project/vllm/pull/69365) `[Bugfix] Release SHM cache reader obligation on request abort so FIFO reclaim can advance` | bug,infra,perf | main | - |
| - | [#69367](https://github.com/vllm-project/vllm/pull/69367) `[Bugfix][Bench] Allow uncommitted KV capacity in bench forward` | bug,perf | main | - |
| - | [#69370](https://github.com/vllm-project/vllm/pull/69370) `[Frontend][DP] Opt-in chat session affinity keyed on the first user message` |  | main | - |
| - | [#69371](https://github.com/vllm-project/vllm/pull/69371) `[Perf][Kernel] Add CuTe-DSL redux.sync + PDL kernel for dsv4_topk` | infra,perf | main | - |
| - | [#69372](https://github.com/vllm-project/vllm/pull/69372) `[Misc] Remove --ir-op-priority past its removal version` |  | main | - |
| - | [#69373](https://github.com/vllm-project/vllm/pull/69373) `[Mamba] Select the causal conv1d kernels per layer; stop compiling conv decode during inference` | infra,nvidia,perf | main | - |
| - | [#69375](https://github.com/vllm-project/vllm/issues/69375) `[Perf][Spec Decode] Support draft windows above 8 tokens in GDN/KDA spec-decode kernels (T=9 for DSpark, T=16 ` | perf | ? | - |
| - | [#69377](https://github.com/vllm-project/vllm/issues/69377) `[Bug][XPU][INC] ARK weight post-processing fragments the allocator (~9.5 GiB reserved, unused); Qwen3.6-27B-in` | nvidia,quant | ? | - |
| P1 | [#69379](https://github.com/vllm-project/vllm/pull/69379) `[ROCm][Perf] AITER FA: gather the extend workspace in head blocks` | perf,rocm | main | - |
| - | [#69380](https://github.com/vllm-project/vllm/pull/69380) `[ROCm][Perf] AITER FA: build the chunk token-to-row table with a search` | infra,perf,rocm | main | - |
| - | [#69381](https://github.com/vllm-project/vllm/issues/69381) `[Performance][ROCm] ROCM_AITER_FA: host and copy overhead on prefill and extend steps` | perf,rocm | ? | - |
| - | [#69384](https://github.com/vllm-project/vllm/pull/69384) `[Bugfix] Give LMCacheConnectorV1 an actionable error when the lmcache v1 adapter is missing` | bug | main | - |
| - | [#69385](https://github.com/vllm-project/vllm/pull/69385) `[Perf][PCP] Give short prefills whole to one rank` | perf | main | - |
| - | [#69386](https://github.com/vllm-project/vllm/pull/69386) `[Rust Frontend] Serve speech-to-text for Qwen3-ASR` |  | main | - |
| - | [#69387](https://github.com/vllm-project/vllm/pull/69387) `[Bugfix][Multimodal] Release SHM cache refs of requests aborted before scheduling` | bug,infra,perf | main | - |
| - | [#69389](https://github.com/vllm-project/vllm/pull/69389) `[KV Offload] Preserve logical block IDs in DevicePointers` |  | main | - |
| - | [#69393](https://github.com/vllm-project/vllm/pull/69393) `[Bugfix][Kernel] Report only compiled CUTLASS FP8 scaled_mm archs` | bug,infra,nvidia,perf,quant | main | - |
| - | [#69395](https://github.com/vllm-project/vllm/pull/69395) `[Bugfix] Type-check top_k before range-checking it in SamplingParams` | bug | main | - |
| - | [#69396](https://github.com/vllm-project/vllm/issues/69396) `[Bug]: SHM multimodal processor cache: preempted image request resumes with a stale handle and kills EngineCor` | perf | ? | - |
| - | [#69398](https://github.com/vllm-project/vllm/pull/69398) `[Security] Bound Dots3Note secondary video decoding` |  | main | - |
| - | [#69402](https://github.com/vllm-project/vllm/pull/69402) `[Feature][Frontend] Support /v1/responses in vllm run-batch` |  | main | - |
| - | [#69406](https://github.com/vllm-project/vllm/pull/69406) `[Platform] Make accelerator UVA tensor views platform-extensible` | nvidia,rocm | main | - |
| - | [#69408](https://github.com/vllm-project/vllm/issues/69408) `[Performance]: Parallel sampling (n>1) is 10–14% slower in v0.34.0 than v0.28.0; n=1 unchanged` | bug,perf | ? | - |
| - | [#69410](https://github.com/vllm-project/vllm/pull/69410) `[Bugfix][CPU] Guard block_size > 0 in slot-mapping kernels` | bug,perf | main | - |
| - | [#69411](https://github.com/vllm-project/vllm/pull/69411) `[KV Connector] Fix GDP conv split in hetero-TP transfer; support the SD conv layout in NIXL` | bug,infra | main | - |
| - | [#69413](https://github.com/vllm-project/vllm/pull/69413) `fix(multimodal): convert stale SHM handle ValueError to cache miss (#69396)` | bug,perf | main | - |
| - | [#69414](https://github.com/vllm-project/vllm/pull/69414) `[Bugfix][Multimodal] Preserve SHM cache leases across request preemption` | bug,perf | main | - |
| - | [#69415](https://github.com/vllm-project/vllm/pull/69415) `[ROCm][DeepSeek-V4.1] amd_kernels routes: shared switches, KernelConfig.amd_kernels and the DeepSeek-V4.1-Flas` | infra,perf,rocm | main | - |
| - | [#69417](https://github.com/vllm-project/vllm/issues/69417) `[Feature]: Support RWKV-7 (Goose) as a model plugin via the V1 Mamba state cache` | perf | ? | - |
| - | [#69418](https://github.com/vllm-project/vllm/issues/69418) `[Performance]: Synchronized attention-page growth causes decode preemption on Qwen3.5 without MTP` | perf | ? | - |
| - | [#69419](https://github.com/vllm-project/vllm/pull/69419) `[Mamba] Add FlashInfer HMMA GDN ReplaySSM for BF16 state and Hopper` | infra,nvidia | main | - |
| - | [#69420](https://github.com/vllm-project/vllm/issues/69420) `[Bug]: Lazy SimpleCPUOffloadConnector evicts cached blocks without a CPU copy while stores are in flight` |  | ? | - |
| - | [#69421](https://github.com/vllm-project/vllm/issues/69421) `[Bug]: Hy4 DFly rejects SimpleCPUOffloadConnector as PD disaggregation` |  | ? | - |
| - | [#69423](https://github.com/vllm-project/vllm/pull/69423) `[Bugfix][Spec Decode] Default fill-in DSpark drafts to block_size - 1 tokens` | bug | main | - |
| - | [#69424](https://github.com/vllm-project/vllm/pull/69424) `[KV Connector][Hy4] Let DFly run with local KV offload connectors` |  | main | - |
| - | [#69427](https://github.com/vllm-project/vllm/pull/69427) `[Bugfix][KV Offload] Widen the lazy SimpleCPUOffload walk for slow stores` | bug | main | - |
| - | [#69429](https://github.com/vllm-project/vllm/pull/69429) `[Fast Start] Support compressed-tensors MXFP8 pre-processed weights` | quant | main | - |
| - | [#69430](https://github.com/vllm-project/vllm/pull/69430) `[Bugfix][UMBP] Extend load-failure recovery across HMA and preemption` | bug | main | - |
| - | [#69431](https://github.com/vllm-project/vllm/pull/69431) `[Model] Nemotron Shortcut: GDP replay decode path (FlashInfer gdp_conv_replay)` | nvidia | main | - |
| - | [#69432](https://github.com/vllm-project/vllm/pull/69432) `[KV Offload] Do not pin SimpleCPUOffload buffers under NVIDIA Confidential Computing` | infra,nvidia | main | - |
| - | [#69434](https://github.com/vllm-project/vllm/pull/69434) `[Bugfix][Quantization] Accept torch.nn.Parameter in permute_param_layout_ and MP kernels` | bug,nvidia,perf,quant | main | - |
| - | [#69438](https://github.com/vllm-project/vllm/pull/69438) `[KV Connector] Back off Mooncake store reads and writes after failures` |  | main | - |
| - | [#69439](https://github.com/vllm-project/vllm/issues/69439) `[RFC] A Reusable KV Compression Layer for Transfer and Storage` |  | ? | - |
| - | [#69440](https://github.com/vllm-project/vllm/pull/69440) `[Bugfix][Spec Decode] Preserve adaptive draft budgets with invalid confidences` | bug | main | - |
| - | [#69441](https://github.com/vllm-project/vllm/pull/69441) `[KVConnector][Mooncake] Add opt-in KV cache compression for P/D transfer` | perf | main | - |
| P1 | [#69442](https://github.com/vllm-project/vllm/pull/69442) `[ROCm] Bump AITER to v0.1.30.post2` | infra,rocm | main | - |
| - | [#69443](https://github.com/vllm-project/vllm/pull/69443) `[GLM 5.3 Flash Perf] TP 8 support for specialized decode kernel` | infra,perf | main | - |
| - | [#69444](https://github.com/vllm-project/vllm/pull/69444) `[Core][Inkling2] Back only readable conv history in the KV cache` | perf | main | - |
| - | [#69447](https://github.com/vllm-project/vllm/pull/69447) `[ROCm][DBO] Don't reserve comm SMs when nothing partitions them` | rocm | main | - |
| - | [#69448](https://github.com/vllm-project/vllm/pull/69448) `[Bugfix][Spec Decode] Report the fused GDN verify-window fallback at startup` | bug,perf | main | - |
| - | [#69449](https://github.com/vllm-project/vllm/pull/69449) `[Model][LoRA] Refactor LoRA implementation for Inkling2 ` |  | main | - |
| - | [#69453](https://github.com/vllm-project/vllm/pull/69453) `[Bugfix][Multimodal] Treat non-positive fps as unset for video/jpeg and the GLM-GA loader` | bug | main | - |
| - | [#69454](https://github.com/vllm-project/vllm/pull/69454) `[Bugfix][Metrics] Diagnose Prometheus multiprocess scrape read failures` | bug | main | - |
| - | [#69455](https://github.com/vllm-project/vllm/pull/69455) `[Benchmark] Compare parallel-sampling serving results` | infra,perf | main | - |
| - | [#69456](https://github.com/vllm-project/vllm/pull/69456) `[Benchmark] Measure Whisper encoder-admission timing coverage` | perf | main | - |
| - | [#69458](https://github.com/vllm-project/vllm/pull/69458) `[Perf][KV Connector] Mooncake store: build lookup keys natively, without the GIL` | infra,perf | main | - |
| - | [#69459](https://github.com/vllm-project/vllm/issues/69459) `[Bug]: Codex code mode: namespaced grammar custom tool functions.exec is dropped from Responses requests` | bug | ? | - |
| - | [#69460](https://github.com/vllm-project/vllm/pull/69460) `[Frontend] Compute and serve render_fingerprint (rf1)` |  | main | - |
| - | [#69462](https://github.com/vllm-project/vllm/pull/69462) `[Bugfix] Reject stop strings when no tokenizer is loaded` | bug | main | - |
| - | [#69464](https://github.com/vllm-project/vllm/issues/69464) `[Performance]: CPU backend reserves a core for the scheduler process since v0.20.0 (#36487), decode ~1.6x slow` | perf | ? | - |
| - | [#69465](https://github.com/vllm-project/vllm/pull/69465) `[Bugfix][DSv3.2] Fix DCP ShardQ crash and keep models with shared indexer layers on the DCP path` | bug | main | - |
| - | [#69469](https://github.com/vllm-project/vllm/pull/69469) `[Bugfix][CPU] Skip scheduler CPU reservation when it would leave a worker with a single core` | bug | main | - |
| - | [#69470](https://github.com/vllm-project/vllm/pull/69470) `[Bugfix][Compile] Fix startup from a compile cache copied to another path` | bug,infra,perf | main | - |
| - | [#69471](https://github.com/vllm-project/vllm/pull/69471) `[ROCm] Lower the extensible KV cache margin floor back to 2 GiB` | perf,rocm | main | - |
| - | [#69473](https://github.com/vllm-project/vllm/issues/69473) `[Bug]: Qwen3-VL video prompt nests the per-frame vision markers inside an outer pair with transformers >= 5.10` |  | ? | - |
| - | [#69474](https://github.com/vllm-project/vllm/pull/69474) `[Bugfix][Multimodal] Fix nested vision markers for Qwen3-VL video with transformers >= 5.10` | bug | main | - |
| - | [#69477](https://github.com/vllm-project/vllm/pull/69477) `[ROCm][RDNA][Perf] Hybrid W4A16: Triton 3.9 prep` | perf,quant,rocm | main | - |
| - | [#69478](https://github.com/vllm-project/vllm/pull/69478) `[Model] Gemma 4 slot decision models (bison-1, groundhog-1)` | infra,nvidia | main | - |
| - | [#69479](https://github.com/vllm-project/vllm/pull/69479) `[ROCm][Qwen4Exp] Support PLE disk offload on ROCm` | infra,rocm | main | - |
| - | [#69480](https://github.com/vllm-project/vllm/pull/69480) `[ROCm][RDNA][MoE] Add a WMMA HIP kernel for hybrid W4A16 MoE prefill GEMM1` | infra,perf,quant,rocm | main | - |
| - | [#69481](https://github.com/vllm-project/vllm/pull/69481) `[KV Connector] Unify pipeline-stage pairing for NIXL and Mooncake` | perf | main | - |
| - | [#69482](https://github.com/vllm-project/vllm/pull/69482) `Add community/ tuning notes, analytic models, tests and micro-benchmarks (120 commits)` | nvidia,perf | main | - |
| - | [#69485](https://github.com/vllm-project/vllm/pull/69485) `[Perf][Core] Copy prompt-embeds rows to the GPU per step` | perf | main | - |
| - | [#69486](https://github.com/vllm-project/vllm/pull/69486) `[Model][Hardware] Inkling 2: allow the FP8 KV cache on Hopper (SM90)` | infra,nvidia,perf,quant | main | - |
| - | [#69487](https://github.com/vllm-project/vllm/pull/69487) `[Core][DP] Prefill hold: drop local no-decode exemption` | infra | main | - |
| - | [#69488](https://github.com/vllm-project/vllm/pull/69488) `[Feature] Batch invariance for the Qwen GatedDeltaNet (GDN_ATTN) layers` | perf | main | - |
| - | [#69489](https://github.com/vllm-project/vllm/issues/69489) `[Security]: vLLM 0.33.0 FastAPI upper bound blocks the fix for GHSA-f56c-v883-vx8r` | bug | ? | - |
| - | [#69492](https://github.com/vllm-project/vllm/pull/69492) `[Perf][Startup] Defer torch.compile on shared engine and worker import paths` | infra,perf | main | - |
| - | [#69493](https://github.com/vllm-project/vllm/pull/69493) `[Perf][Startup] Add opt-in Linux zygote multiprocessing method` | perf | main | - |
| - | [#69494](https://github.com/vllm-project/vllm/pull/69494) `[Bugfix][Spec Decode] Allow DP dummy runs to skip drafts` | bug | main | - |
| - | [#69495](https://github.com/vllm-project/vllm/pull/69495) `[Core][DP] Skip 1 ms empty-step sleep before dummy batch and no-op empty execute_model RPCs` |  | main | - |
| - | [#69496](https://github.com/vllm-project/vllm/pull/69496) `[Core][DP] Pipeline non-blocking execute_dummy_batch in batch_queue` |  | main | - |
| - | [#69498](https://github.com/vllm-project/vllm/issues/69498) `[Bug]: MoEPermuteScratch crashes on an empty first batch` | bug | ? | - |
| - | [#69499](https://github.com/vllm-project/vllm/pull/69499) `[Bugfix][MoE] Allocate permute scratch buffers on the first reserve(0)` | bug | main | - |
| P1 | [#69501](https://github.com/vllm-project/vllm/pull/69501) `[Bugfix][ROCm] Pad K to 64 in the hipBLASLt per-token FP8 linear kernel` | bug,perf,quant,rocm | main | - |
| - | [#69502](https://github.com/vllm-project/vllm/pull/69502) `[Feature][MRV2] Enable token-granular DBO for GDN and Mamba2` | perf | main | - |
| - | [#69505](https://github.com/vllm-project/vllm/pull/69505) `[KV Offload][Scheduler] Re-admit promoted waiting requests and wire P2P async load` |  | main | - |
| - | [#69506](https://github.com/vllm-project/vllm/pull/69506) `[Bugfix][Kimi-K3] Refuse the specialized decode on TP groups without a shared NVLink fabric` | bug,perf | main | - |
| - | [#69507](https://github.com/vllm-project/vllm/pull/69507) `[Perf][Core] Check extra_args integer range with msgspec before walking` | perf | main | - |
| - | [#69508](https://github.com/vllm-project/vllm/pull/69508) `[Kernel][Batch Invariance] Run MXFP8 linear layers on FlashInfer's batch-invariant quantizer and GEMM instead ` | infra,nvidia,perf,quant | main | - |
| - | [#69511](https://github.com/vllm-project/vllm/pull/69511) `[ROCm] DeepSeek-V4: share the FP8 WO_A cos/sin cache across layers` | perf,quant,rocm | main | - |
| - | [#69512](https://github.com/vllm-project/vllm/pull/69512) `[Perf][PCP] Treat cached single-token prefill requests as decode` | perf | main | - |
| - | [#69514](https://github.com/vllm-project/vllm/pull/69514) `[Bugfix][RL] Coordinate weight checker resets across workers` | bug,infra | main | - |
| - | [#69516](https://github.com/vllm-project/vllm/pull/69516) `[Bugfix][DCP] Pre-reserve A2A fallback buffers` | bug,infra | main | - |
| - | [#69517](https://github.com/vllm-project/vllm/pull/69517) `[Bugfix] Warm DeepGEMM EP request-time kernels` | bug,perf | main | - |
| - | [#69518](https://github.com/vllm-project/vllm/pull/69518) `[Bugfix] Warm grouped DeepGEMM FP4 experts` | bug,quant | main | - |
| - | [#69522](https://github.com/vllm-project/vllm/pull/69522) `[ROCm][Perf] Fuse RMSNorm with the MXFP4 activation quant before AITER GEMMs on gfx950` | infra,perf,quant,rocm | main | - |
| - | [#69523](https://github.com/vllm-project/vllm/pull/69523) `[Model] Nemotron Decide: structured decisions with shared-context packed reads` |  | main | - |
| - | [#69525](https://github.com/vllm-project/vllm/pull/69525) `[Bugfix][Frontend] Preserve SageMaker handler overrides with nested FastAPI routers` | bug | main | - |
| - | [#69526](https://github.com/vllm-project/vllm/pull/69526) `[Misc] Preserve Kimi attempt34 diagnostics on server baseline` | infra,nvidia,perf | main | - |
| - | [#69527](https://github.com/vllm-project/vllm/pull/69527) `[KVConnector][Mooncake] Isolate compression sessions and support hybrid KV transfer` |  | main | - |
| - | [#69528](https://github.com/vllm-project/vllm/pull/69528) `[KVConnector][Mooncake Store] Add opt-in KV cache compression for the storage tier` | perf | main | - |
| - | [#69531](https://github.com/vllm-project/vllm/pull/69531) `[Bugfix][Kernel] Disable DeepGEMM when the host compiler predates C++20` | bug,perf | main | - |
| - | [#69532](https://github.com/vllm-project/vllm/pull/69532) `[Bugfix][Spec Decode] Guard Triton GDN deferred-state capacity (stacked on #61434)` | bug,infra,rocm | main | - |
| - | [#69533](https://github.com/vllm-project/vllm/pull/69533) `[Bugfix][Benchmark] Preserve numeric-looking labels in sweep plot filters` | bug,perf | main | - |
| - | [#69535](https://github.com/vllm-project/vllm/pull/69535) `[Docs] Add CUDA hardware support page with RTX 50 series validation` | nvidia | main | - |
| - | [#69536](https://github.com/vllm-project/vllm/pull/69536) `[Doc] Serve Qwen3-Omni on four Ascend 910B NPUs` |  | main | - |
| - | [#69537](https://github.com/vllm-project/vllm/pull/69537) `[Do Not Merge][Build] Point vllm-flash-attn at vllm-project/flash-attention#227 for CI` | infra,nvidia | main | - |
| - | [#69538](https://github.com/vllm-project/vllm/pull/69538) `[Perf][Attention] Apply the causal sliding window in the V load at head size 256 in Triton unified attention` | perf,rocm | main | - |
| - | [#69542](https://github.com/vllm-project/vllm/pull/69542) `[Bugfix][Quantization] Run CompressedTensorsWNA8Int's declared INT8 activations` | bug,quant | main | - |
| - | [#69543](https://github.com/vllm-project/vllm/pull/69543) `[Perf] Raise the SM100 TP8 AR+RMSNorm fusion cap from 1 MB to 16 MB` | nvidia,perf | main | - |
| - | [#69544](https://github.com/vllm-project/vllm/pull/69544) `Bump actions/create-github-app-token from 3.3.0 to 3.4.0` | infra | main | - |
| - | [#69545](https://github.com/vllm-project/vllm/pull/69545) `[CI] Write test_areas steps per device` | infra,nvidia | main | - |
| - | [#69546](https://github.com/vllm-project/vllm/pull/69546) `Bump astral-sh/setup-uv from 10.3.3 to 10.4.0` | infra | main | - |
| P1 | [#69547](https://github.com/vllm-project/vllm/pull/69547) `[ROCm] Check skinny-GEMM kernel launches instead of returning empty()` | perf,rocm | main | - |
| - | [#69548](https://github.com/vllm-project/vllm/pull/69548) `[Config][MoE] Let platforms enable sequence-parallel MoE when DP=1` |  | main | - |
| - | [#69549](https://github.com/vllm-project/vllm/pull/69549) `[Model][MoE] Support sequence-parallel MoE in Step3p5 and Step3p5MTP` | infra | main | - |
| - | [#69550](https://github.com/vllm-project/vllm/pull/69550) `[Bugfix][Spec Decode] Inherit resolved target quantization for same-checkpoint DSpark drafts` | bug,quant | main | - |
| - | [#69551](https://github.com/vllm-project/vllm/pull/69551) `[Bugfix][Benchmarks] Use the last completion for multi-turn throughput` | bug,perf | main | - |
| - | [#69552](https://github.com/vllm-project/vllm/pull/69552) `[Perf] Replay Whisper decoder CUDA graphs on audio admission` | nvidia,perf | main | - |
| - | [#69554](https://github.com/vllm-project/vllm/issues/69554) `[Bug]: P2P KV offload: a batched-prompt request with one shared transfer ID kills EngineCore` |  | ? | - |
| - | [#69555](https://github.com/vllm-project/vllm/pull/69555) `chore(community): scaffold the sprint workspace` | nvidia | main | - |
| - | [#69556](https://github.com/vllm-project/vllm/pull/69556) `docs(community): add design note on pagedattention and kv memory layout` | nvidia | main | - |
| - | [#69558](https://github.com/vllm-project/vllm/pull/69558) `docs(community): add design note on continuous batching at iteration granularity` | nvidia | main | - |
| - | [#69559](https://github.com/vllm-project/vllm/pull/69559) `Bump fsspec from 2024.12.0 to 2026.9.0` | infra | main | - |
| - | [#69560](https://github.com/vllm-project/vllm/pull/69560) `docs(community): add design note on prefix caching and block reuse` | nvidia | main | - |
| - | [#69561](https://github.com/vllm-project/vllm/pull/69561) `docs(community): add design note on chunked prefill and step budgeting` | nvidia | main | - |
| - | [#69562](https://github.com/vllm-project/vllm/pull/69562) `docs(community): add design note on speculative decoding economics` | nvidia | main | - |
| - | [#69563](https://github.com/vllm-project/vllm/pull/69563) `docs(community): add design note on tensor parallelism communication cost` |  | main | - |
| - | [#69565](https://github.com/vllm-project/vllm/pull/69565) `Bump protobuf from 6.33.6 to 7.36.2` | infra | main | - |
| - | [#69567](https://github.com/vllm-project/vllm/pull/69567) `[Refactor] Add a per-model KernelWarmup, like ModelState` | nvidia,perf | main | - |
| - | [#69568](https://github.com/vllm-project/vllm/issues/69568) `[RFC]: Grammar-as-a-Drafter (GaaD): Composing Grammar-Forced Tokens with Speculative Decoding` |  | ? | - |
| - | [#69569](https://github.com/vllm-project/vllm/issues/69569) `[Feature]: HY4 Flash sparse attention on NVIDIA Ada (SM89 / RTX 4090)` | nvidia | ? | - |
| - | [#69570](https://github.com/vllm-project/vllm/pull/69570) `[Bugfix][KV Connector] Deduplicate MultiConnector finished_recving and guard scheduler against untracked reque` | bug | main | - |
| - | [#69571](https://github.com/vllm-project/vllm/pull/69571) `[Bugfix][Benchmark] Parse non-streaming multi-turn responses as a single JSON document` | bug,infra,perf | main | - |
| - | [#69574](https://github.com/vllm-project/vllm/pull/69574) `[Quantization][Online] Support `--quantization-config.lm_head` and `--quantization-config.draft_lm_head` verif` | quant | main | - |
| - | [#69575](https://github.com/vllm-project/vllm/pull/69575) `[Bugfix][Benchmark] Make `vllm bench forward --profile-dir` robust at large batches` | bug,perf | main | - |
| - | [#69576](https://github.com/vllm-project/vllm/pull/69576) `[ROCm][Perf][MoE] OCP MX emulation: dequantize only routed experts also with expert biases` | perf,quant,rocm | main | - |
| - | [#69577](https://github.com/vllm-project/vllm/pull/69577) `[Bugfix][Mooncake] Preserve SWA layer views across heterogeneous PP` | bug | main | - |
| - | [#69582](https://github.com/vllm-project/vllm/pull/69582) `[KV Offload] Leave chunks the secondary tiers hold out of an oversized store` |  | main | - |
| - | [#69583](https://github.com/vllm-project/vllm/pull/69583) `[ROCm][Perf] Enable the split-D Triton encoder prefill attention on RDNA4 (gfx12)` | perf,rocm | main | - |
| - | [#69585](https://github.com/vllm-project/vllm/pull/69585) `[ZenCPU][torch.compile] Fuse zentorch gate/up linear + SiluAndMul on Zen CPUs` | perf | main | - |
| - | [#69586](https://github.com/vllm-project/vllm/pull/69586) `[Feature][MoE] Add FineGrainedTPConfig for orthogonal DP/PCP/TP vocabulary sharding` | infra,nvidia,perf | main | - |
| - | [#69587](https://github.com/vllm-project/vllm/pull/69587) `[Bugfix][KV Offload] Reject shared P2P transfer IDs in batched requests` | bug | main | - |
| - | [#69588](https://github.com/vllm-project/vllm/pull/69588) `[XPU][Attention] Add XPU_ATTN backend` | nvidia | main | - |
| - | [#69590](https://github.com/vllm-project/vllm/issues/69590) `[RFC] Fault Tolerance for RL Workloads in vLLM` | quant,rocm | ? | - |
| - | [#69591](https://github.com/vllm-project/vllm/pull/69591) `[Bugfix][Multimodal] Flush PyAV audio resampling at EOF` | bug | main | - |
| - | [#69592](https://github.com/vllm-project/vllm/pull/69592) `[ROCm] Warm Qwen W4A16 and attention Triton kernels on gfx1151 to avoid inference-time JIT` | perf,quant,rocm | main | - |
| - | [#69594](https://github.com/vllm-project/vllm/pull/69594) `[Bugfix][Quantization] Fall back per layer when FlashInfer TRT-LLM MXFP8 cannot run a layer's K` | bug,nvidia,quant | main | - |
| - | [#69595](https://github.com/vllm-project/vllm/pull/69595) `[Perf][Kernel] Split large-M FP8 and NVFP4 GEMMs into row chunks on GB10` | nvidia,perf,quant | main | - |
| - | [#69596](https://github.com/vllm-project/vllm/pull/69596) `[CP] Overlap PCP new-row all-gather with projections in sparse MLA` | nvidia,perf | main | - |
| - | [#69597](https://github.com/vllm-project/vllm/pull/69597) `[Bugfix][KV Connector] Mooncake store: keep an earlier Mamba hit when the prompt-end state is stored` | bug | main | - |
| - | [#69599](https://github.com/vllm-project/vllm/pull/69599) `[Bugfix][Multimodal] Don't nest Qwen3-VL per-frame vision markers in the chat template's outer pair` | bug | main | - |
| - | [#69606](https://github.com/vllm-project/vllm/pull/69606) `[Feat] [AMD] dspark: UltraQuant verify decode and windowed AITER draft` | perf,quant,rocm | main | - |
| - | [#69607](https://github.com/vllm-project/vllm/pull/69607) `[Bugfix][Benchmark] Preserve non-finite values in PyTorch JSON exports` | bug,perf | main | - |
| - | [#69608](https://github.com/vllm-project/vllm/pull/69608) `[Bugfix][Examples] Return all tool results in the Responses client example` | bug,infra | main | - |
| - | [#69609](https://github.com/vllm-project/vllm/pull/69609) `[V1][KV Cache] Bind GDN and FlashInfer NVFP4 caches with get_runtime_views` | nvidia,perf,quant,rocm | main | - |
| - | [#69610](https://github.com/vllm-project/vllm/pull/69610) `[Bugfix][KV Cache] Align prefix replay start and replay-group accounting` | bug,perf | main | - |
| - | [#69612](https://github.com/vllm-project/vllm/issues/69612) `[Bug]: MoRIIO WRITE producer: preempted request's deferred write submits reallocated blocks` | rocm | ? | - |
| - | [#69615](https://github.com/vllm-project/vllm/pull/69615) `[Core][Metrics] Publish an engine-side TTFT forecast for routers` |  | main | - |
| P0 | [#69616](https://github.com/vllm-project/vllm/pull/69616) `[ROCm][Bugfix][MoE] Keep fused shared experts computed once per token under DP + EP with AG/RS dispatch` | bug,perf,rocm | main | - |
| P1 | [#69617](https://github.com/vllm-project/vllm/pull/69617) `[ROCm][KV Offload] Register only each worker's slots of a shared offload region` | rocm | main | - |
| - | [#69619](https://github.com/vllm-project/vllm/pull/69619) `[Parser] Remove redundant extract_reasoning override in Ling3Parser` |  | main | - |
| - | [#69620](https://github.com/vllm-project/vllm/pull/69620) `[Docs][Preload] Remove reference to a non-existent --weight-cache-vmm-max-allocation-bytes flag` | perf | main | - |
| - | [#69623](https://github.com/vllm-project/vllm/pull/69623) `[Bugfix][Kimi-K3] Return 400 instead of 500 when the checkpoint encoder rejects a thinking effort` | bug | main | - |
| - | [#69628](https://github.com/vllm-project/vllm/pull/69628) `[Perf] Reduce parallel sampling prefill on Ada GPUs` | infra,perf | main | - |
| - | [#69629](https://github.com/vllm-project/vllm/pull/69629) `[Bugfix][Multimodal] Normalize PCM and de-interleave packed frames in load_audio_pyav` | bug | main | - |
| - | [#69630](https://github.com/vllm-project/vllm/pull/69630) `[Bugfix][Attention] TurboQuant: take spec-verify causal lengths from GPU seq_lens` | bug,quant | main | - |
| - | [#69631](https://github.com/vllm-project/vllm/pull/69631) `[Bugfix][Scheduler] Flag the invalid-blocks rollback as a rewound count move` | bug,infra | main | - |
| - | [#69632](https://github.com/vllm-project/vllm/issues/69632) `[Bug] v1: after a block-level KV-load failure the recompute fallback uses a stale worker-side num_computed_tok` |  | ? | - |
| - | [#69633](https://github.com/vllm-project/vllm/pull/69633) `[Bugfix][Scheduler] Refuse speculative decoding under kv_load_failure_policy='repair' at init` | bug,infra,perf | main | - |
| - | [#69634](https://github.com/vllm-project/vllm/pull/69634) `[Docs] Clarify shared reasoning budget and native Inkling 2 effort` |  | main | - |
| - | [#69635](https://github.com/vllm-project/vllm/issues/69635) `[RFC]: Engine-side time-to-first-token forecast for routers` |  | ? | - |
| - | [#69638](https://github.com/vllm-project/vllm/pull/69638) `[Perf][Core] Append each step's detokenized text once` | perf | main | - |
| - | [#69639](https://github.com/vllm-project/vllm/pull/69639) `[Kernel][Fusion] Fuse Qwen3 SiLU-mul with MXFP8 activation quantization` | perf,quant | main | - |
| - | [#69643](https://github.com/vllm-project/vllm/issues/69643) `[Bug]: Long non-streaming outputs block the API server event loop until liveness kills it` |  | ? | - |
| - | [#69644](https://github.com/vllm-project/vllm/pull/69644) `[BYOG][Phase 0] Lean end-to-end walking skeleton (umbrella CI demo)` | infra | main | - |
| - | [#69645](https://github.com/vllm-project/vllm/pull/69645) `[1/9][byog] Add execution contracts and plugin/launcher interfaces` |  | main | - |
| - | [#69646](https://github.com/vllm-project/vllm/pull/69646) `[2/9][byog] Add result, eval record, and manifest schemas` |  | khluu/byog-v2-1 | - |
| - | [#69647](https://github.com/vllm-project/vllm/pull/69647) `[3/9][byog] Add auto-discovered catalog and single-job spec resolver` |  | khluu/byog-v2-2 | - |
| - | [#69648](https://github.com/vllm-project/vllm/pull/69648) `[4/9][byog] Add result packaging, eval JSONL writer, and bundle validator` | nvidia | khluu/byog-v2-3 | - |
| - | [#69649](https://github.com/vllm-project/vllm/pull/69649) `[5/9][byog] Add NVIDIA server launcher with PGID cleanup and VRAM check` | nvidia | khluu/byog-v2-4 | - |
| - | [#69650](https://github.com/vllm-project/vllm/pull/69650) `[6/9][byog] Add job coordinator for server lifecycle, timeouts, and cleanup` |  | khluu/byog-v2-5 | - |
| - | [#69651](https://github.com/vllm-project/vllm/pull/69651) `[7/9][byog] Add thin byog CLI entrypoint` |  | khluu/byog-v2-6 | - |
| - | [#69652](https://github.com/vllm-project/vllm/pull/69652) `[8/9][byog] Add Phase 0 example GSM8K eval plugin and smoke suite` | infra | khluu/byog-v2-7 | - |
| - | [#69654](https://github.com/vllm-project/vllm/pull/69654) `[9/9][byog] Add Dockerfile.byog, lockfile, CPU test rig, and Buildkite CI` | infra | khluu/byog-v2-8 | - |
| - | [#69655](https://github.com/vllm-project/vllm/pull/69655) `[Perf][Batch Invariance] Optimize small-M padding for batch-invariant BMM on CUDA` | infra,nvidia,perf | main | - |
| - | [#69657](https://github.com/vllm-project/vllm/issues/69657) `[Bug] rotary_embedding crashes the process with SIGFPE when num_tokens == 0 (0/0 at pos_encoding_kernels.cu:14` | bug | ? | - |
| - | [#69658](https://github.com/vllm-project/vllm/issues/69658) `[Bug] apply_repetition_penalties_ crashes with SIGFPE when vocab_size == 0 (tile_num can be 0)` | bug | ? | - |
| - | [#69659](https://github.com/vllm-project/vllm/pull/69659) `[ROCm][MiniMax-M3] Opt-in AITER nvfp4 index scorers for the NVFP4 indexer` | quant,rocm | main | - |
| - | [#69661](https://github.com/vllm-project/vllm/issues/69661) `[Bug]: --otlp-traces-endpoint sends no spans when another integration owns the global tracer provider` |  | ? | - |
| - | [#69662](https://github.com/vllm-project/vllm/issues/69662) `[KVConnector] Fall back to legacy IPC when the extensible KV cache is unavailable` | perf | ? | - |
| - | [#69663](https://github.com/vllm-project/vllm/issues/69663) `[Bug]: activation/gating ops accept non-contiguous inputs and silently compute wrong results; strided outputs ` | bug,risk | ? | - |
| - | [#69667](https://github.com/vllm-project/vllm/pull/69667) `[Docs] Surface reinforcement learning rollouts in main entry points` |  | main | - |
| - | [#69668](https://github.com/vllm-project/vllm/pull/69668) `fix(kernels): guard against SIGFPE in repetition penalty when vocab_size == 0 (#69658)` | bug,perf | main | - |
| - | [#69670](https://github.com/vllm-project/vllm/pull/69670) `[KV Offload] Pass startup_timeout_seconds from the KVCR tier config to KVCR` |  | main | - |
| - | [#69671](https://github.com/vllm-project/vllm/pull/69671) `[Bugfix][Rust Frontend] Accept multimodal parts in Responses function_call_output` | bug | main | - |
| - | [#69672](https://github.com/vllm-project/vllm/pull/69672) `[Perf][Frontend] Send `prompt_embeds` to EngineCore over `torch_shm`` | perf | main | - |
| - | [#69679](https://github.com/vllm-project/vllm/pull/69679) `[Bugfix][Kimi-K3] Cap the persistent experts grid at the SM count` | bug | main | - |
| - | [#69680](https://github.com/vllm-project/vllm/pull/69680) `[XPU] Forward softcap to FA2 and register the fail-closed opt-in env var` | nvidia | main | - |
| - | [#69681](https://github.com/vllm-project/vllm/pull/69681) `[Spec Decode][DFlash] Resolve the drafter's own quant_config` | quant | main | - |
| - | [#69682](https://github.com/vllm-project/vllm/issues/69682) `[Bug][ROCm][NemotronH] FillFunctor<int> kernel consumes 32.7% of decode kernel time on MI350 (120B-A12B-FP8, T` | perf,quant,rocm | ? | - |
| - | [#69685](https://github.com/vllm-project/vllm/pull/69685) `[ROCm][CI] Run the per-PR MI355 8-GPU steps only on the csrc files they use` | infra,rocm | main | - |
| - | [#69686](https://github.com/vllm-project/vllm/pull/69686) `[ROCm][RDNA][MoE] Hybrid W4A16 MoE: Triton 3.9 prep` | infra,quant,rocm | main | - |
| - | [#69687](https://github.com/vllm-project/vllm/pull/69687) `[Quantization] Quantize online MoE experts one at a time while loading` | quant | main | - |
| - | [#69688](https://github.com/vllm-project/vllm/pull/69688) `[Bugfix] Report missing Quark checkpoint metadata` | bug,infra,rocm | main | - |
| - | [#69691](https://github.com/vllm-project/vllm/pull/69691) `[Bugfix][MoE][MXFP4] Fix emulation fallback ordering and input scale reduction in MXFP4 MoE oracle` | bug,quant | main | - |
| - | [#69692](https://github.com/vllm-project/vllm/issues/69692) `[Bug]: Triton MXFP4 MoE (gpt-oss on SM90): reload_weights keeps a second copy of the experts; OOM after level-` | nvidia,quant,rocm | ? | - |
| - | [#69694](https://github.com/vllm-project/vllm/pull/69694) `[Perf][Attention] Overlap the sparse indexer with same-layer work for Kimi K3.1 and DeepSeek-V4.1` | perf | main | - |
| - | [#69699](https://github.com/vllm-project/vllm/issues/69699) `[Feature]: Migrate All Mamba Prefix-Caching Models to Internal Prefill Checkpoints` | rocm | ? | - |
| - | [#69700](https://github.com/vllm-project/vllm/pull/69700) `[ROCm][Perf][gfx942] Use AITER's FlyDSL top-k for DSA indexer decode on gfx942` | perf,rocm | main | - |
| - | [#69702](https://github.com/vllm-project/vllm/pull/69702) `[Bugfix][Kernel] rotary_embedding: return early on an empty batch` | bug,perf | main | - |
| - | [#69704](https://github.com/vllm-project/vllm/pull/69704) `[Bugfix][Parser] Preserve bare Gemma 4 tool argument types` | bug | main | - |
| - | [#69708](https://github.com/vllm-project/vllm/pull/69708) `[Bugfix][Structured Output] Fix outlines regex universal start state check` | bug | main | - |
| - | [#69709](https://github.com/vllm-project/vllm/pull/69709) `[Bugfix][Tool Calling] Enable Gemma 4's native tool-call grammar` | bug | main | - |
| - | [#69710](https://github.com/vllm-project/vllm/pull/69710) `[KV Connector][Mooncake] Add stride-based boundary-state offload throttling` |  | main | - |
| - | [#69711](https://github.com/vllm-project/vllm/pull/69711) `[Perf][Model] Tune Inkling 2 Mini prefill on Hopper` | nvidia,perf | main | - |
| - | [#69713](https://github.com/vllm-project/vllm/pull/69713) `[Model Loader] Stage oversized DeepSeek V4.1 shards on CPU` | infra | main | - |
| - | [#69714](https://github.com/vllm-project/vllm/pull/69714) `[ROCm][Model] Beam DFlash2: model-local split-KV sliding-window drafter attention` | infra,rocm | main | - |
| - | [#69715](https://github.com/vllm-project/vllm/issues/69715) `[Bug]: Inkling 2 Mini: conv-state KV groups reserve window + max_in_flight_tokens, so reported/admission KV ca` |  | ? | - |
| - | [#69716](https://github.com/vllm-project/vllm/pull/69716) `[ROCm][DSv4] Route gfx1151 C4A paged-MQA decode to Triton` | rocm | main | - |
| - | [#69717](https://github.com/vllm-project/vllm/pull/69717) `[Stacked on #69694][Perf][Attention] Die-local sparse indexer decode on GPUs with two locality domains` | infra,perf | main | - |
| - | [#69718](https://github.com/vllm-project/vllm/pull/69718) `[ROCm][CI] Run aiter unified attention tests on RDNA` | infra,rocm | main | - |
| - | [#69719](https://github.com/vllm-project/vllm/pull/69719) `[ROCm][CI] Add an aiter unified attention decode test mirroring FlashInfer XQA` | infra,nvidia,rocm | main | - |
| - | [#69720](https://github.com/vllm-project/vllm/pull/69720) `[KVConnector] Fall back to legacy IPC when extensible KV cache is unavailable (#69662)` | perf | main | - |
| - | [#69721](https://github.com/vllm-project/vllm/pull/69721) `[Perf][MoE] Tune Qwen3 BF16 expert tiles on A100 80GB PCIe` | perf | main | - |
| - | [#69722](https://github.com/vllm-project/vllm/pull/69722) `[MoE] Move MegaMoE checkpoint format handling into the shared layer` |  | main | - |
| - | [#69723](https://github.com/vllm-project/vllm/pull/69723) `[Model] Add NemotronForDecision: bidirectional decision reads, one per question or packed` | infra | main | - |
| - | [#69728](https://github.com/vllm-project/vllm/pull/69728) `[KVConnector][MoRIIO] Cancel deferred write tasks on request preemption (#69612)` | rocm | main | - |
| - | [#69730](https://github.com/vllm-project/vllm/pull/69730) `[Bugfix][Spec Decode] Guard compressed-tensors kv_cache_scheme fp8 override to SM90+ to fix CUDA crash on SM89` | bug,nvidia,quant | main | - |
| - | [#69731](https://github.com/vllm-project/vllm/pull/69731) `[Bugfix][CPU Offload] Fall back to libc/syscall when os.memfd_create is unavailable (#68625)` | bug | main | - |
| - | [#69733](https://github.com/vllm-project/vllm/pull/69733) `[Bugfix][KV Connector] Delay LMCache block free only when a store was scheduled` | bug | main | - |
| P1 | [#69734](https://github.com/vllm-project/vllm/pull/69734) `[ROCm][Perf][MiniMax-M3.1] Mono decode over the NVFP4 K/V and index caches` | infra,perf,quant,rocm | main | - |
| - | [#69737](https://github.com/vllm-project/vllm/pull/69737) `[Attention] Opt in to native FlashInfer QMUL4 for FP8-K/NVFP4-V` | nvidia,quant | main | - |
| - | [#69739](https://github.com/vllm-project/vllm/issues/69739) `[Feature]: Let an out-of-tree platform name the device of a parallel group` |  | ? | - |
| - | [#69740](https://github.com/vllm-project/vllm/issues/69740) `[Bug][ROCm]: GPU arch is read from the first amdsmi handle, not the visible device, on hosts with mixed AMD GP` | rocm | ? | - |
| - | [#69741](https://github.com/vllm-project/vllm/pull/69741) `[Perf][Core] Do remote KV loads' prefix-cache bookkeeping while waiting for step output` | perf | main | - |
| - | [#69742](https://github.com/vllm-project/vllm/issues/69742) `[Bug][ROCm]: Extensible KV cache makes decode ~44% slower on gfx1201 (Radeon AI PRO R9700, Gemma-4 W4A16)` | perf,quant,rocm | ? | - |
| - | [#69744](https://github.com/vllm-project/vllm/pull/69744) `[Perf][Model] Pixtral HF: use vLLM kernels in the eager vision encoder` | infra,perf | main | - |
| - | [#69746](https://github.com/vllm-project/vllm/pull/69746) `[Perf][DiffusionGemma] Canvas swap: resume the unfinished block of a preempted request` | perf | main | - |
| - | [#69747](https://github.com/vllm-project/vllm/pull/69747) `[Perf][DiffusionGemma] Default to 16 concurrent requests instead of 8` | perf | main | - |
| - | [#69748](https://github.com/vllm-project/vllm/pull/69748) `[Config] Skip compiler source hashing when compilation is disabled` | infra | main | - |
| - | [#69753](https://github.com/vllm-project/vllm/pull/69753) `[Bugfix][Attention] Size FlashInfer and FA3 request buffers for chunked local virtual batches` | bug,nvidia | main | - |
| - | [#69754](https://github.com/vllm-project/vllm/pull/69754) `[Bugfix][Core] Keep prefix caching off for encoder-decoder models` | bug,perf | main | - |
| - | [#69755](https://github.com/vllm-project/vllm/pull/69755) `[Bugfix][Kimi-K3] Refuse an fp8 KV cache without an fp8 prefill query at startup` | bug,perf,quant | main | - |
| - | [#69756](https://github.com/vllm-project/vllm/pull/69756) `[Bugfix][KV Connector][Mooncake] Transfer only the Mamba running-state slot` | bug | main | - |
| - | [#69757](https://github.com/vllm-project/vllm/pull/69757) `[Bugfix][NIXL] Refuse P/D peers whose Mamba conv states have different rows` | bug,perf | main | - |
| - | [#69758](https://github.com/vllm-project/vllm/pull/69758) `[Bugfix][Core] Re-derive MLA alignment padding when a spec is rewritten` | bug,perf | main | - |
| - | [#69759](https://github.com/vllm-project/vllm/pull/69759) `[1/6][-1G/11G CI test image][CI/Build][Docker] Drop unused CUDA static archives and .git from CUDA images` | infra,nvidia | main | - |
| - | [#69760](https://github.com/vllm-project/vllm/pull/69760) `[2/6][-178M/11G CI test image][CI/Build][Docker] Extract KV connector, EFA, and CUDA uv install scripts` | infra,nvidia | main | - |
| - | [#69761](https://github.com/vllm-project/vllm/issues/69761) `[Bug]: KV event snapshots (#57789) omit parents of ~3-5% of live full-attention blocks on a hybrid (mixed bloc` |  | ? | - |
| - | [#69762](https://github.com/vllm-project/vllm/pull/69762) `[Feature] Add GigaChat4 support` | quant | main | - |
| - | [#69763](https://github.com/vllm-project/vllm/issues/69763) `[Feature]: Track batch invariance for multimodal vision attention kernels` | perf,quant | ? | - |
| - | [#69764](https://github.com/vllm-project/vllm/pull/69764) `[Recipe] Add Kimi-K3 single-node B200 UVA CPU offload with optional DSpark` | infra,nvidia | main | - |
| - | [#69767](https://github.com/vllm-project/vllm/pull/69767) `[Kernel][Perf] Inkling2: NVFP4 experts on SM90 DeepGEMM Mega MoE` | infra,nvidia,perf,quant | main | - |
| - | [#69768](https://github.com/vllm-project/vllm/pull/69768) `[Frontend] Structured Outputs w Reasoning and strict tool calling for Muse 1/N` |  | main | - |
| - | [#69769](https://github.com/vllm-project/vllm/pull/69769) `[Bugfix][Rust Frontend] Match rendered video markers in tokenized prompts` | bug | main | - |
| - | [#69770](https://github.com/vllm-project/vllm/pull/69770) `[Bugfix] Reject --video-pruning-rate for models without video pruning support` | bug | main | - |
| - | [#69772](https://github.com/vllm-project/vllm/pull/69772) `[Model] Nemotron Shortcut: EVS video token pruning for frames and tubelets` |  | main | - |
| - | [#69775](https://github.com/vllm-project/vllm/pull/69775) `[Kernel] ReplaySSM: cache SSM inputs for faster Gated DeltaNet speculative decode` | perf | main | - |
| - | [#69776](https://github.com/vllm-project/vllm/issues/69776) `[Feature]: [KV Connector] Support for heterogeneous GPU-CPU Prefill-Decode disaggregation` |  | ? | - |
| - | [#69777](https://github.com/vllm-project/vllm/pull/69777) `[Core] Schedule completed KV loads at their admission position` |  | main | - |
| - | [#69779](https://github.com/vllm-project/vllm/pull/69779) `[Model][HY4 Flash] Enable sparse and sliding-window attention on Ada` | infra | main | - |
| P1 | [#69781](https://github.com/vllm-project/vllm/issues/69781) `[Bug]: Online FP8 with TP > 1 quantizes layers with wrong scales when multi-thread safetensors loading is on` | quant,rocm | ? | - |
| - | [#69782](https://github.com/vllm-project/vllm/pull/69782) `[Bugfix][Model Loader] Yield multi-thread safetensors shards in file order` | bug | main | - |
| - | [#69784](https://github.com/vllm-project/vllm/pull/69784) `[XPU] Add MiniCPM5 MoE specialized decode` | infra,nvidia | main | - |
| - | [#69785](https://github.com/vllm-project/vllm/pull/69785) `[ROCm][Perf] Default the ViT attention backend to TRITON_ATTN on RDNA4` | nvidia,perf,rocm | main | - |
| - | [#69786](https://github.com/vllm-project/vllm/issues/69786) `[Feature]: KV connectors with external_launcher: shared request IDs, TP-scoped save quorum, public pending-wor` |  | ? | - |
| - | [#69788](https://github.com/vllm-project/vllm/pull/69788) `[XPU] add e2e spec decode test for XPU` | nvidia | main | - |
| - | [#69789](https://github.com/vllm-project/vllm/issues/69789) `[Tracking Issue] HY4 / HY4-Flash support and performance roadmap` | perf,rocm | ? | - |
| - | [#69790](https://github.com/vllm-project/vllm/issues/69790) `[Bug]: qwen3_xml and k2_horizon tool parsers return HTTP 500 when tool properties is not a dict` |  | ? | - |
| - | [#69791](https://github.com/vllm-project/vllm/issues/69791) `[Bug]: Malformed message-level input on the DeepSeek-V4 and V4.1 chat encoders returns HTTP 500 instead of 400` | rocm | ? | - |
| - | [#69792](https://github.com/vllm-project/vllm/pull/69792) `[MoE][FT] Add --all2all-timeout-ms to set the all2all GPU kernel timeout` | perf | main | - |
| - | [#69796](https://github.com/vllm-project/vllm/pull/69796) `[Model] Migrate Nemotron Labs Diffusion to Transformers backend` | perf | main | - |
| - | [#69797](https://github.com/vllm-project/vllm/pull/69797) `[ROCm] ViT: fall back from FLASH_ATTN when flash_attn cannot run on the GPU` | nvidia,rocm | main | - |
| - | [#69798](https://github.com/vllm-project/vllm/pull/69798) `[Bugfix][Tool Parser] Treat non-dict tool properties as empty dict` | bug | main | - |
| - | [#69799](https://github.com/vllm-project/vllm/pull/69799) `[KV Offload] SimpleCPUOffload lazy mode: store cached blocks when the allocator reuses them` | perf | main | - |
| - | [#69800](https://github.com/vllm-project/vllm/pull/69800) `[Bugfix][Core] Route request spans through the tracer the engine configured` | bug | main | - |
| - | [#69802](https://github.com/vllm-project/vllm/pull/69802) `[Perf][Inkling2] SM12x: optional e4m3 decode weights for the low-M projections` | perf,quant | main | - |
| - | [#69803](https://github.com/vllm-project/vllm/pull/69803) `[Perf][Model Loader] Stage checkpoint tensors through the GPU for tensor-parallel loads (on by default)` | perf | main | - |
| - | [#69804](https://github.com/vllm-project/vllm/pull/69804) `[Recipe] Add Oruk Fourier 2B` | infra | main | - |
| - | [#69806](https://github.com/vllm-project/vllm/pull/69806) `[Perf][Parser] Coalesce ARG_VALUE_CHUNK events per chunk in StreamingParserEngine` | perf | main | - |
| - | [#69807](https://github.com/vllm-project/vllm/pull/69807) `[Bugfix][Distributed] Hold shared memory handle through the barrier` | bug | main | - |
| - | [#69808](https://github.com/vllm-project/vllm/pull/69808) `[Model][Inkling2] Add Pipeline Parallelism (SupportsPP) for Inkling2 and Inkling2Loop` | infra | main | - |
| P1 | [#69809](https://github.com/vllm-project/vllm/pull/69809) `[Perf][LoRA] Early-exit Triton Punica shrink/expand kernels by per-adapter rank` | perf,rocm | main | - |
| - | [#69810](https://github.com/vllm-project/vllm/pull/69810) `[Perf][Attention] Enable 3D split-KV for multi-query INT4 per-token-head attention` | perf,quant | main | - |
| - | [#69811](https://github.com/vllm-project/vllm/issues/69811) `[RFC][LoRA]: Static 2-bucket slot pooling with upward overflow for heterogeneous-rank Multi-LoRA` | risk | ? | - |
| - | [#69812](https://github.com/vllm-project/vllm/pull/69812) `[Perf][Qwen3.5] Fuse dynamic per-token FP8 input quant into GDN gated RMSNorm and attention sigmoid gate` | perf,quant | main | - |
| - | [#69815](https://github.com/vllm-project/vllm/pull/69815) `[Bugfix][Core] Rebuild stop_token_ids_set after merging generation-config EOS ids` | bug | main | - |
| - | [#69817](https://github.com/vllm-project/vllm/pull/69817) `[Doc] Add a guide to estimating KV cache capacity and concurrency` | perf | main | - |
| - | [#69818](https://github.com/vllm-project/vllm/pull/69818) `perf(cpu): skip prompt/union work in CPUPenalties for frequency/presence-only batches` | perf | main | - |
| - | [#69820](https://github.com/vllm-project/vllm/issues/69820) `[Bug]: `created_cache_tokens` is 0 on a cold request for hybrid models with `--prefix-match-unit`` | bug | ? | - |
| - | [#69821](https://github.com/vllm-project/vllm/pull/69821) `[Feature] Report engine idle state with iteration metrics` |  | main | - |
| - | [#69822](https://github.com/vllm-project/vllm/pull/69822) `[Feature] Container snapshot lifecycle support (Model Runner V2)` |  | main | - |
| - | [#69823](https://github.com/vllm-project/vllm/pull/69823) `[Core] Startup plan and FlashInfer autotune: key the sizing settings and the environment` | nvidia,perf | main | - |
| - | [#69824](https://github.com/vllm-project/vllm/pull/69824) `[Bugfix][Core] Count the moved Mamba partial tail in created_cache_tokens` | bug,perf | main | - |
| - | [#69825](https://github.com/vllm-project/vllm/pull/69825) `[ROCm][Build] Declare every file hipify writes as a byproduct of hipify_all` | infra,rocm | main | - |
| - | [#69829](https://github.com/vllm-project/vllm/issues/69829) `[Bug][UMA][DGX Spark] Terminating a CPU-only process causes vLLM memory profiling assertion during startup` | bug | ? | - |
| - | [#69830](https://github.com/vllm-project/vllm/pull/69830) `[Perf][Inkling2-Mini] Enable grouped BF16 QKV projection on SM90` | nvidia,perf | main | - |
| - | [#69831](https://github.com/vllm-project/vllm/pull/69831) `[Distributed][PP] Support heterogeneous per-stage TP/EP sizes in pipeline parallelism` | infra,perf | main | - |
| - | [#69832](https://github.com/vllm-project/vllm/issues/69832) `[Doc/UX] The --async-scheduling x speculative-decoding restriction is undocumented and its two failure modes a` |  | ? | - |
| - | [#69833](https://github.com/vllm-project/vllm/pull/69833) `[Bugfix][P/D] Run prefill and decode concurrently in toy proxy for NIXL push` | bug | main | - |
| - | [#69834](https://github.com/vllm-project/vllm/pull/69834) `[ZenCPU][CI] Re-land the zen5 CPU tests as optional steps` | infra | main | - |
| - | [#69835](https://github.com/vllm-project/vllm/pull/69835) `[RL] Aux outputs: routed experts under pipeline parallelism` | infra | main | - |
| - | [#69836](https://github.com/vllm-project/vllm/pull/69836) `[Transformers backend] Give each pass of a looped model its own KV cache` | perf | main | - |
| - | [#69839](https://github.com/vllm-project/vllm/issues/69839) `[Bug][ROCm] num_compute_units() is half the card's CU count on gfx1201, so grid-sized ops run at half occupanc` | rocm | ? | - |
| - | [#69840](https://github.com/vllm-project/vllm/pull/69840) `[Feature][CPU] Export ShortConv checkpoints during prefill` | infra | main | - |
| - | [#69841](https://github.com/vllm-project/vllm/pull/69841) `[Bugfix][Core] Reserve windowed KV blocks across shared prefix hits` | bug,perf | main | - |
| - | [#69843](https://github.com/vllm-project/vllm/pull/69843) `[Core] Opt-in KV load/recompute policy with dual-threshold window` |  | main | - |
| - | [#69844](https://github.com/vllm-project/vllm/issues/69844) `[RFC][Multimodal]: Preemptible vision encoding via zero-cross-frame micro-chunking and layer-boundary yields o` |  | ? | - |
| - | [#69845](https://github.com/vllm-project/vllm/pull/69845) `[XPU] Implement pyzes-based ZesXPUPlatform and enable auto NUMA binding` | infra,nvidia | main | - |
| - | [#69846](https://github.com/vllm-project/vllm/pull/69846) `[Security] Harden decoded image size checks` |  | main | - |
| - | [#69847](https://github.com/vllm-project/vllm/pull/69847) `[Security] Size Dynamic NTK RoPE cache for the served context` | perf | main | - |
| - | [#69849](https://github.com/vllm-project/vllm/pull/69849) `[Perf][Multimodal] Skip redundant RGB copies in DeepSeek V4.1` | perf | main | - |
| - | [#69850](https://github.com/vllm-project/vllm/pull/69850) `[Docs] Fix Read The Docs Link` | bug | main | - |
| - | [#69851](https://github.com/vllm-project/vllm/pull/69851) `[Quantization][FP8] Expose input_quant_key on Fp8LinearMethod and Fp8PerTensorOnlineLinearMethod` | quant | main | - |
| - | [#69853](https://github.com/vllm-project/vllm/pull/69853) `[Docs] Scope MoRIIO worker discovery to the worker network` | rocm | main | - |
| - | [#69854](https://github.com/vllm-project/vllm/issues/69854) `[RFC]: Low-Rank Recurrent State Compression for Mamba2 Hybrid Models (SPARE)` | quant | ? | - |
| - | [#69855](https://github.com/vllm-project/vllm/issues/69855) `[Bug]: /generative_scoring tokenizes oversized text before truncation, blocking the API server` | risk | ? | - |
| - | [#69857](https://github.com/vllm-project/vllm/pull/69857) `[Perf][KVConnector] Forward-anchored producer send readiness for Mooncake & NIXL Push` | perf | main | - |
| - | [#69859](https://github.com/vllm-project/vllm/pull/69859) `[Recipe] Remove stale NVIDIA-only N-gram offload note` | infra,nvidia | main | - |
| - | [#69860](https://github.com/vllm-project/vllm/issues/69860) `[Bug]: VLLM_USE_MODELSCOPE requires ModelScope before checking local paths` |  | ? | - |
| - | [#69861](https://github.com/vllm-project/vllm/pull/69861) `[Model][HY4 Flash] Load compressed-tensors W4A16 expert shape metadata` | quant | main | - |
| - | [#69866](https://github.com/vllm-project/vllm/pull/69866) `[Core] Plan KV cache capacity in blocks` | perf | main | - |
| - | [#69867](https://github.com/vllm-project/vllm/pull/69867) `[Bugfix] Defer ModelScope initialization for local checkpoints` | bug | main | - |
| - | [#69869](https://github.com/vllm-project/vllm/pull/69869) `[KV Offload] Honor kv.pin hints in the CPU offloading tier` | infra | main | - |
| - | [#69871](https://github.com/vllm-project/vllm/pull/69871) `[Security] Bound request collection validation errors` |  | main | - |
| - | [#69872](https://github.com/vllm-project/vllm/pull/69872) `[Security] Bound nested SDK request validation` |  | main | - |
| - | [#69873](https://github.com/vllm-project/vllm/pull/69873) `[KV Offload] Offload the last retained Mamba/GDN decode state to CPU` | perf | main | - |
| - | [#69874](https://github.com/vllm-project/vllm/pull/69874) `[Feature][DSA] Add whole-batch sequence parallelism for DeepSeek-V3.2 sparse MLA` |  | main | - |
| - | [#69875](https://github.com/vllm-project/vllm/pull/69875) `[Bugfix][Spec Decode][PP] Allocate aux hidden-state receive buffers in residual dtype` | bug | main | - |
| - | [#69876](https://github.com/vllm-project/vllm/issues/69876) `[RFC]: Near memory-neutral NVFP4 x FP8 MoE prefill on Hopper: on-the-fly decode from Marlin tensors` | nvidia,quant | ? | - |
| - | [#69877](https://github.com/vllm-project/vllm/pull/69877) `[ROCm][RDNA] ROCM_RDNA_ATTN: gfx1100 (RDNA3) support with its own decode table` | infra,perf,rocm | main | - |
| - | [#69878](https://github.com/vllm-project/vllm/pull/69878) `[ROCm][Qwen4Exp] Load the AttnFP8-PLEFP8 checkpoint with MTP` | rocm | main | - |
| - | [#69879](https://github.com/vllm-project/vllm/pull/69879) `[ROCm][Perf] gfx1100: use wvSplitK for decode GEMMs with 6-8 rows` | perf,rocm | main | - |
| - | [#69880](https://github.com/vllm-project/vllm/pull/69880) `[Bugfix][Kernel] Skip torch FP8 scaled-mm kernels for dims not divisible by 16` | bug,perf,quant | main | - |
| - | [#69881](https://github.com/vllm-project/vllm/pull/69881) `[Core] Sub-block prefix-cache hits for a single full-attention KV group` | perf | main | - |
| - | [#69884](https://github.com/vllm-project/vllm/pull/69884) `[Bugfix][Frontend] Offload generative scoring tokenization` | bug | main | - |
| - | [#69885](https://github.com/vllm-project/vllm/pull/69885) `[Bugfix][Attention] Fix encoder-only backend selection for sinks` | bug,infra | main | - |
| - | [#69886](https://github.com/vllm-project/vllm/pull/69886) `[Perf][Attention] Batch-invariant split-KV decode for TRITON_ATTN` | perf | main | - |
| - | [#69887](https://github.com/vllm-project/vllm/pull/69887) `[Perf][Scheduler] Skip spec padding once the batch is nonuniform` | perf | main | - |
| - | [#69888](https://github.com/vllm-project/vllm/issues/69888) `[RFC]: CPU Offloading Tier: Best-Effort KV Hint Retention` |  | ? | - |
| - | [#69891](https://github.com/vllm-project/vllm/pull/69891) `[Bugfix] Respect draft KV cache dtype in hybrid page size alignment` | bug,perf | main | - |
| - | [#69892](https://github.com/vllm-project/vllm/pull/69892) `[ROCm][Perf][Kimi-K3.1] Fold q_b_proj and W_UK into one GEMM for the …` | perf,rocm | main | - |
| - | [#69894](https://github.com/vllm-project/vllm/pull/69894) `[Platform][Distributed] Add Platform.get_group_device hook for out-of-tree platforms (#69739)` | infra | main | - |
| - | [#69895](https://github.com/vllm-project/vllm/issues/69895) `[RFC]: Qwen3.6-27B DMTP speculative decoding with native MTP and DFlash2` |  | ? | - |
| - | [#69896](https://github.com/vllm-project/vllm/pull/69896) `[WIP][KVConnector][NIXL] Chunk-wise push on top of the early whole-request push` |  | main | - |
| - | [#69897](https://github.com/vllm-project/vllm/issues/69897) `[Bug][XPU] Memory query remains free == total after allocations on WSL2, inflating KV cache budget` | bug,nvidia,perf | ? | - |
| - | [#69899](https://github.com/vllm-project/vllm/pull/69899) `[Bugfix][Core] Track unmaterialized blocks in BlockPool to prevent same-step CoW hazards` | bug,perf | main | - |
| - | [#69902](https://github.com/vllm-project/vllm/issues/69902) `[Bug]: I'm using the CPU version of vLLM, and the memory usage keeps growing continuously. Has anyone else enc` | bug | ? | - |
| - | [#69903](https://github.com/vllm-project/vllm/pull/69903) `support PCP with GLM-5.3-Flash` | infra,nvidia | main | - |
| - | [#69905](https://github.com/vllm-project/vllm/pull/69905) `[Core][MRV2] Make a KV consumer's step output wait for the drafter` |  | main | - |
| - | [#69907](https://github.com/vllm-project/vllm/pull/69907) `[Kernel] gemm BF16 set FI cute-dsl for small BS be default` | nvidia,perf | main | - |
| - | [#69909](https://github.com/vllm-project/vllm/pull/69909) `[Bugfix][Attention] Make the FlexAttention query contiguous before the compiled call` | bug | main | - |
| - | [#69910](https://github.com/vllm-project/vllm/pull/69910) `[Core][DP] Prefix-affinity routing policy for the internal DP load balancer` |  | main | - |
| - | [#69912](https://github.com/vllm-project/vllm/pull/69912) `[Perf][Sparse MLA][GLM-5.3] Opt-in masked-MHA prefill on quantized KV caches` | perf,quant,rocm | main | - |
| - | [#69913](https://github.com/vllm-project/vllm/pull/69913) `[Rust Frontend] Support DP+EP fault tolerance (#44280)` |  | main | - |
| - | [#69915](https://github.com/vllm-project/vllm/pull/69915) `[Bugfix][Model] Fix Nemotron Shortcut GDP prefill on Hopper` | bug,infra,nvidia | main | - |
| - | [#69916](https://github.com/vllm-project/vllm/pull/69916) `[Model][HY4 Flash] Enable DFly speculative decoding on NVIDIA Ada` | infra,nvidia | main | - |
| - | [#69919](https://github.com/vllm-project/vllm/pull/69919) `[ROCm] Replace deprecated __hip_atomic_load with __scoped_atomic_load_n` | rocm | main | - |
| - | [#69920](https://github.com/vllm-project/vllm/pull/69920) `[KV Offload] Store the TP-replicated KV regions only once in SimpleCPUOffloadConnector` | nvidia | main | - |
| - | [#69921](https://github.com/vllm-project/vllm/pull/69921) `[Rust Frontend] return sampling mask validation` |  | main | - |
| - | [#69922](https://github.com/vllm-project/vllm/pull/69922) `[ROCm][DSv41] Mono MoE: LDS mid-result staging for the non-tuned down rounds` | perf,rocm | main | - |
| - | [#69923](https://github.com/vllm-project/vllm/pull/69923) `[Perf][MRV2] Copy batch metadata without the H2D copy engine` | infra,perf | main | - |
| - | [#69924](https://github.com/vllm-project/vllm/issues/69924) `[Performance]: Large CPU-to-GPU cache transfers stall the next decode step` | perf | ? | - |
| - | [#69925](https://github.com/vllm-project/vllm/pull/69925) `[Model][MM] Support encoder CUDA graphs for ColUltraVBERT` | nvidia | main | - |
| - | [#69927](https://github.com/vllm-project/vllm/pull/69927) `[Bugfix] Measure a step of many short prompts when sizing the extensible KV cache` | bug,perf | main | - |
| - | [#69928](https://github.com/vllm-project/vllm/issues/69928) `[RFC]: NixlConnector: KV block metadata pool for transfer content validation` |  | ? | - |
| - | [#69930](https://github.com/vllm-project/vllm/pull/69930) `[Mamba] Run ShortConv on the per-layer conv1d kernels; fail CPU speculative decoding at startup` | infra,nvidia,perf | main | - |
| - | [#69931](https://github.com/vllm-project/vllm/pull/69931) `[Mamba] Add FlashInfer causal conv1d kernels behind --conv1d-{prefill,decode}-backend` | infra,nvidia,perf | main | - |
| - | [#69932](https://github.com/vllm-project/vllm/pull/69932) `[Bugfix] Keep static sink lengths local to attention` | bug | main | - |
| - | [#69933](https://github.com/vllm-project/vllm/issues/69933) `[RFC]: Pinned-host all-reduce for TP=2 on GPUs without peer access` | infra | ? | - |
| - | [#69935](https://github.com/vllm-project/vllm/pull/69935) `[Bench][ROCm] Support ROCm in vllm bench forward` | perf,rocm | main | - |
| - | [#69937](https://github.com/vllm-project/vllm/pull/69937) ` [CPU][Spec Decode] Run DSpine on CPU` |  | main | - |
| - | [#69938](https://github.com/vllm-project/vllm/pull/69938) `[CPU] Honour a per-group weight in rms_norm` | infra | main | - |
| - | [#69940](https://github.com/vllm-project/vllm/pull/69940) `[Security] Bound SciPy audio resampling filter size` |  | main | - |
| - | [#69941](https://github.com/vllm-project/vllm/pull/69941) `[Perf][Spec Decode] Skip the K=0 draft forward for drafters without their own KV cache` | perf | main | - |
| - | [#69942](https://github.com/vllm-project/vllm/pull/69942) `[Core] Settle the batch queue before scheduling while a request waits on remote KV` |  | main | - |
| - | [#69943](https://github.com/vllm-project/vllm/pull/69943) `[Perf][HiSparse] Stage only top-k selected KV rows during prefill` | perf | main | - |
| - | [#69945](https://github.com/vllm-project/vllm/pull/69945) `[Bugfix] Fix NVFP4 weight loading under NVIDIA Confidential Computing` | bug,nvidia,quant | main | - |
| - | [#69946](https://github.com/vllm-project/vllm/pull/69946) `[KV Connector][NIXL] Read from a mixed-memory (HiSparse) producer` |  | main | - |
| - | [#69948](https://github.com/vllm-project/vllm/pull/69948) `[Docs][Spec Decode] Explain scheduling and CUDA graph compatibility` | nvidia | main | - |
| - | [#69949](https://github.com/vllm-project/vllm/pull/69949) `[Perf] Run small-M block-FP8 GEMMs on FlashInfer's TRT-LLM kernel on SM100 and SM103` | nvidia,perf,quant | main | - |
| - | [#69950](https://github.com/vllm-project/vllm/pull/69950) `[ROCm][Kernel] Migrate quick reduce to libtorch stable` | infra,perf,rocm | main | - |
| - | [#69951](https://github.com/vllm-project/vllm/pull/69951) `[ROCm] Install AITER from AMD's prebuilt release wheel` | infra,rocm | main | - |
| P0 | [#69953](https://github.com/vllm-project/vllm/pull/69953) `[Bugfix][ROCm][MLA] Give padded single-token decode uniform dummy rows in ROCM_AITER_MLA (garbage output with ` | bug,nvidia,risk,rocm | main | - |
| - | [#69954](https://github.com/vllm-project/vllm/pull/69954) `[EPLB][ROCm] Make the sync-EPLB skip-rearrange threshold configurable (`min_rearrange_gain`)` | rocm | main | - |
| - | [#69956](https://github.com/vllm-project/vllm/pull/69956) `[Core][Experimental] Session KV cache: state-tree KV reuse with a content resolver` | perf | main | - |
| - | [#69957](https://github.com/vllm-project/vllm/pull/69957) `[Bugfix] Replace a FlashInfer autotune file saved under other library versions` | bug,nvidia,perf | main | - |
| - | [#69958](https://github.com/vllm-project/vllm/pull/69958) `[NixlConnector] Spec-driven TP slicing for NIXL` | nvidia | main | - |
| - | [#69959](https://github.com/vllm-project/vllm/pull/69959) `[Core] kv-cache-host-pinned: guard bidirectional KV transfers` | infra,nvidia,perf | main | - |
| - | [#69962](https://github.com/vllm-project/vllm/pull/69962) `[ROCm][Perf][MLA] AITER Gluon MLA decode: split rebalance and fp8 query` | perf,quant,rocm | main | - |
| - | [#69963](https://github.com/vllm-project/vllm/pull/69963) `[Bugfix][Tool Parser] Allow empty Qwen XML tool calls without extra newline` | bug | main | - |
| - | [#69964](https://github.com/vllm-project/vllm/pull/69964) `[Security] Validate DiffusionGemma sampling at engine admission` | perf | main | - |
| - | [#69965](https://github.com/vllm-project/vllm/pull/69965) `[Security] Assign internal IDs to KV rejection cleanup requests` |  | main | - |
| - | [#69966](https://github.com/vllm-project/vllm/pull/69966) `[Security] Add a deadline for online pooling preprocessing` |  | main | - |
| - | [#69968](https://github.com/vllm-project/vllm/pull/69968) `[Security] Bound cache keys for thinking parser configurations` | perf | main | - |
| - | [#69970](https://github.com/vllm-project/vllm/pull/69970) `Fix: [Bug]: Qwen3-Next-80B next-token top-10 set changes between default splitting and splitting_ops=[] under ` | bug | main | - |
| - | [#69971](https://github.com/vllm-project/vllm/pull/69971) `[Online quantization] Use FP32 intermediary in online re-quantization` | quant,rocm | main | - |
| - | [#69972](https://github.com/vllm-project/vllm/pull/69972) `[Perf][Kernel] Use the packed fused_add_rms_norm kernel under VLLM_BATCH_INVARIANT` | perf | main | - |
| - | [#69973](https://github.com/vllm-project/vllm/pull/69973) `[KV Offload] Rebuild native CPU KV tier across process checkpoints` | infra | main | - |
| - | [#69974](https://github.com/vllm-project/vllm/pull/69974) `[Bugfix][Gemma4] Keep `mm_prefix` ranges off mtp draft layers in FA4` | bug,nvidia | main | - |
| - | [#69976](https://github.com/vllm-project/vllm/pull/69976) `[Model][Perf] Warm up the batch shapes Inkling 2 serving reaches at startup` | nvidia,perf | main | - |
| - | [#69977](https://github.com/vllm-project/vllm/pull/69977) `[Feature] Add experimental uniform SPARE for Granite Mamba2` | infra | main | - |
| - | [#69979](https://github.com/vllm-project/vllm/pull/69979) `[Perf][Distributed][Kernel] Pinned-host all-reduce for TP=2 on GPUs without peer access` | infra,nvidia,perf | main | - |
| - | [#69980](https://github.com/vllm-project/vllm/pull/69980) `[CI] Retry the deadsnakes PPA in the CUDA image and fall back to http` | infra,nvidia | main | - |
| - | [#69981](https://github.com/vllm-project/vllm/issues/69981) `[Bug][Nemotron Shortcut]: SDSA + pipeline parallelism fails at startup: "KV cache layout LBHNC cannot express ` | perf | ? | - |
| - | [#69983](https://github.com/vllm-project/vllm/pull/69983) `[Bugfix][KV Cache] Give unmatched layers their own regions in a layer-outer layout (Nemotron Shortcut SDSA + P` | bug,perf | main | - |
| - | [#69984](https://github.com/vllm-project/vllm/pull/69984) `[3/6][CI/Build][Docker] Restructure CUDA build stages around PyTorch and source pins` | infra,nvidia | main | - |
| - | [#69985](https://github.com/vllm-project/vllm/pull/69985) `[4/6][-1.7G/10.9G CI test image][CI/Build][Docker] Layer PyTorch, FlashInfer, and runtime deps in vllm-runtime` | infra,nvidia | main | - |
| - | [#69986](https://github.com/vllm-project/vllm/pull/69986) `[5/6][-181M/717M per-commit pull][CI/Build][Docker] Split the CUDA test image into four COPY --link layers` | infra,nvidia | main | - |
| - | [#69987](https://github.com/vllm-project/vllm/pull/69987) `[6/6][CI/Build][Docker] Organize the CUDA Dockerfile into five phases and drop redundant ARGs/ENVs` | infra,nvidia | main | - |
| - | [#69989](https://github.com/vllm-project/vllm/issues/69989) `[Bug]: Illegal memory access in `copy_kv_cache_blocks_inplace` without pinned memory` | bug,infra,risk | ? | - |
| - | [#69990](https://github.com/vllm-project/vllm/pull/69990) `[CPU][Perf] Optimize dense INT8 GEMM (int8_scaled_mm_with_quant) scheduling and activation buffering` | infra,perf,quant | main | - |
| - | [#69991](https://github.com/vllm-project/vllm/pull/69991) `[Bugfix][KV Cache] Fix block copies crashing without pinned memory` | bug,infra,perf | main | - |
| - | [#69993](https://github.com/vllm-project/vllm/issues/69993) `[Feature]: PD disagg with DeepSeek-V4.1-Flash and MoRI-IO` | rocm | ? | - |
| - | [#69994](https://github.com/vllm-project/vllm/pull/69994) `[ROCm][Bugfix] Use expandable segments under the extensible KV cache's torch memory cap` | bug,infra,perf,rocm | main | - |
| - | [#69997](https://github.com/vllm-project/vllm/pull/69997) `[KV Offload] Initialize Tiering secondary tiers in the background` |  | main | - |
| - | [#70000](https://github.com/vllm-project/vllm/issues/70000) `[Feature]: RowParallelLinear and RowParallelLinearWithLoRA: add the bias after the all-reduce; hook for out-of` |  | ? | - |
| - | [#70002](https://github.com/vllm-project/vllm/pull/70002) `[ROCm][Kernel] Migrate skinny gemms to libtorch stable` | infra,perf,rocm | main | - |
| - | [#70006](https://github.com/vllm-project/vllm/pull/70006) `[Perf][mHC] Hand the fused mHC kernel's NVFP4 output to the NVFP4 MoE…` | nvidia,perf,quant | main | - |
| - | [#70007](https://github.com/vllm-project/vllm/pull/70007) `[ROCm][DSv4] Score the sparse-indexer prefill on ShardQ token slices` | infra,rocm | main | - |
| - | [#70008](https://github.com/vllm-project/vllm/pull/70008) `[Bugfix][Gemma4] Size vision encoder chunks by encoder activations` | bug | main | - |
| - | [#70010](https://github.com/vllm-project/vllm/pull/70010) `[Reasoning] Support per-request reasoning_end_str for thinking_token_budget` | infra,perf | main | - |
| - | [#70012](https://github.com/vllm-project/vllm/pull/70012) `[ROCm][Bugfix] Mask padding rows after AITER top-k in fused_topk` | bug,perf,rocm | main | - |
| - | [#70013](https://github.com/vllm-project/vllm/issues/70013) `[RFC]: Extend automatic NUMA binding to additional accelerator platforms` |  | ? | - |
| - | [#70015](https://github.com/vllm-project/vllm/pull/70015) `[Bugfix][Frontend] Fix Responses input imports on older Python 3.11` | bug | main | - |
| - | [#70016](https://github.com/vllm-project/vllm/pull/70016) `[Bugfix] [Rust Frontend]Prevent gRPC accept busy loops on EMFILE` | bug | main | - |
| - | [#70017](https://github.com/vllm-project/vllm/pull/70017) `[Perf][KV Connector] Fuse circular cache zeroing in DecodeBenchConnector` | perf | main | - |
| - | [#70019](https://github.com/vllm-project/vllm/pull/70019) `[Perf][Qwen4Exp] Tune H20 FP8 QSA and honor live graph counts` | perf,quant | main | - |
| - | [#70021](https://github.com/vllm-project/vllm/pull/70021) `[KV Offload] Keep per-request manager state out of ReqContext` |  | main | - |
| - | [#70022](https://github.com/vllm-project/vllm/pull/70022) `[Bugfix][CLI] Include request setup in chat and completion timing` | bug | main | - |
| - | [#70023](https://github.com/vllm-project/vllm/pull/70023) `[Bugfix][Benchmark] Keep latency benchmark prompts within the model vocabulary` | bug,perf | main | - |
| - | [#70024](https://github.com/vllm-project/vllm/pull/70024) `[Test][Multimodal] Add Qwen3-VL-Embedding correctness test` | bug | main | - |
| - | [#70027](https://github.com/vllm-project/vllm/pull/70027) `[Refactor][Weight Transfer] Reuse IPC engines through minimal device operations` |  | main | - |
| - | [#70028](https://github.com/vllm-project/vllm/pull/70028) `[Perf] Qwen3.5: fuse block-FP8 (group-128) input quant into the input RMSNorm` | nvidia,perf,quant | main | - |
| - | [#70029](https://github.com/vllm-project/vllm/issues/70029) `[Bug]: Image request never gets a first token when embedding count equals batch budget but placeholder span ex` | rocm | ? | - |
| - | [#70030](https://github.com/vllm-project/vllm/issues/70030) `[Bug]: DeepSeek-V3.2 chat completions return HTTP 500 for `[developer, user]` messages with thinking enabled` |  | ? | - |
| - | [#70033](https://github.com/vllm-project/vllm/pull/70033) `[ROCm][DeepSeek-V4.1] Enable native monokernel decode on the 80-CU MI308X` | rocm | main | - |
| - | [#70034](https://github.com/vllm-project/vllm/pull/70034) `[Bugfix] Inkling 2: keep split-KV decode for large full-layer batches` | bug | main | - |
| - | [#70035](https://github.com/vllm-project/vllm/pull/70035) `[Bugfix] Preserve developer messages in DeepSeek V3.2 thinking mode` | bug | main | - |
| - | [#70037](https://github.com/vllm-project/vllm/pull/70037) `[XPU] FA2 int4 KV decode (opt-in; Triton prefill fallback)` | nvidia,perf,quant,rocm | main | - |
| - | [#70039](https://github.com/vllm-project/vllm/pull/70039) `[Perf][HY4 Flash] Support asynchronous prefetch for Engram lookups` | perf | main | - |
| - | [#70040](https://github.com/vllm-project/vllm/pull/70040) `[Bugfix][Spec Decode] Fix packed_modules_mapping for quantized draft models` | bug,quant | main | - |
| - | [#70041](https://github.com/vllm-project/vllm/issues/70041) `[Performance]: Cross-NUMA API tokenization increases TTFT on DeepSeek-V4-Pro with Ray` | perf | ? | - |
| - | [#70043](https://github.com/vllm-project/vllm/issues/70043) `[Bug]: Inkling 2: copies of a prompt in one batch differ run to run with prefix caching on` | perf | ? | - |
| - | [#70045](https://github.com/vllm-project/vllm/pull/70045) `[Bugfix][Attention] Reject differing FlexAttention sliding windows under full CUDA graphs` | bug,nvidia | main | - |
| - | [#70047](https://github.com/vllm-project/vllm/pull/70047) `[KV Offload] Make OffloadingEvent serializable without ReqContext` |  | main | - |
| - | [#70048](https://github.com/vllm-project/vllm/pull/70048) `[KV Offload] Make ReqContext a frozen, call-scoped value` |  | main | - |
| - | [#70049](https://github.com/vllm-project/vllm/issues/70049) `FusedMoE default loader skips e_score_correction_bias and misses the router parameter alias` | perf | ? | - |
| - | [#70050](https://github.com/vllm-project/vllm/pull/70050) `[Bugfix][Frontend] Fix Unicode logprob offsets for echoed prompts` | bug | main | - |
| - | [#70051](https://github.com/vllm-project/vllm/issues/70051) `[RFC]: Async Pre-Allocation Wait State in Scheduler for External KV Transfer and Lookup` |  | ? | - |
| - | [#70053](https://github.com/vllm-project/vllm/issues/70053) `[Bug]: /v1/responses` streaming crashes with `ValidationError: ResponseFunctionToolCallItem.name ... NoneType`` | bug | ? | - |
| - | [#70054](https://github.com/vllm-project/vllm/issues/70054) `[Bug]: Rust frontend (vllm-rs) silently hangs on unbounded ZMQ input send while /health continues returning 20` | bug,risk | ? | - |
| - | [#70055](https://github.com/vllm-project/vllm/issues/70055) `[Bug]: HiSparse completes a wasted host import after the request is aborted` |  | ? | - |
| - | [#70056](https://github.com/vllm-project/vllm/issues/70056) `[Bug]: Mistral parser emits blank tool names followed by orphaned streaming argument deltas` |  | ? | - |
| - | [#70057](https://github.com/vllm-project/vllm/issues/70057) `[Feature]: DFlash2 best-first tree verification for Qwen3.5/GDN on Model Runner V2` |  | ? | - |
| - | [#70060](https://github.com/vllm-project/vllm/issues/70060) `[RFC]: Extend Mamba Internal Prefill Checkpoints to Non-Final Chunks` |  | ? | - |
| - | [#70062](https://github.com/vllm-project/vllm/pull/70062) `[Perf][Gemma4] Add eager sequence parallelism for Gemma 4 31B` | infra,perf | main | - |
| - | [#70064](https://github.com/vllm-project/vllm/issues/70064) `[Bug]: GDN ReplaySSM loses the state update of a resumed one-token prefill chunk` |  | ? | - |
| - | [#70065](https://github.com/vllm-project/vllm/pull/70065) `[Bugfix][Mamba] Fix GDN ReplaySSM losing the state update of a one-token prompt chunk` | bug | main | - |
| - | [#70071](https://github.com/vllm-project/vllm/pull/70071) `[Benchmarks] Compare prefix-cache alignment on multi-turn traces` | infra,perf | main | - |
| - | [#70073](https://github.com/vllm-project/vllm/pull/70073) `[KV Offload] Refactor the CPU offload worker behind a per-platform API` | nvidia | main | - |
| - | [#70078](https://github.com/vllm-project/vllm/pull/70078) `[Perf][Frontend] Initialize unscored prompt logprobs in bulk` | perf | main | - |
| - | [#70079](https://github.com/vllm-project/vllm/pull/70079) `[Bugfix][Spec Decode] Guard _should_share against quantized and mismatched weights` | bug,quant | main | - |
| - | [#70080](https://github.com/vllm-project/vllm/pull/70080) `[Bugfix] causal_conv1d_fn: skip pad_slot_id entries in fwd kernel` | bug,perf | main | - |
| - | [#70081](https://github.com/vllm-project/vllm/pull/70081) `[Security] Validate storage before scheduling background Responses` |  | main | - |
| - | [#70082](https://github.com/vllm-project/vllm/pull/70082) `[Security] Validate transferred M-RoPE positions` |  | main | - |
| - | [#70083](https://github.com/vllm-project/vllm/pull/70083) `[Security] Clear DeepStack scratch before preparing each batch` |  | main | - |
| - | [#70084](https://github.com/vllm-project/vllm/pull/70084) `[Security] Preserve stop-token bounds over engine transport` |  | main | - |
| - | [#70085](https://github.com/vllm-project/vllm/pull/70085) `[Bugfix][ROCm] Skip unavailable all-reduce fusion without AITER` | bug,perf,rocm | main | - |
| - | [#70087](https://github.com/vllm-project/vllm/pull/70087) `[ROCm][AITER] Support in-place fused add RMSNorm` | perf,rocm | main | - |
| - | [#70088](https://github.com/vllm-project/vllm/pull/70088) `fix(memory): fallback to allocated weights memory when mem_get_info returns static free memory` | bug | main | - |
| - | [#70094](https://github.com/vllm-project/vllm/pull/70094) `[Models][LoRA] Support Muse Spark packed attention and routed experts on Hopper` | infra,nvidia | main | - |
| - | [#70097](https://github.com/vllm-project/vllm/pull/70097) `[Refactor][Kimi K3.1] Clean up dead code, duplication, and state bugs from K3.1 PRs` | infra,nvidia,rocm | main | - |
| - | [#70098](https://github.com/vllm-project/vllm/issues/70098) `[Bug]: Rust frontend silently accepts `thinking_token_budget` when no reasoning config is set` | risk | ? | - |
| - | [#70099](https://github.com/vllm-project/vllm/pull/70099) `[Recipe] Inkling 2 Mini on Hopper; Inkling 2 Small MXFP8 as a variant; MiniMax-M3.1-Flash MI355X PD topology` | infra,nvidia,quant,rocm | main | - |
| - | [#70100](https://github.com/vllm-project/vllm/issues/70100) `[Bug]: Muse Spark rejects attention-only LoRA for its packed QKV and output gate` | bug | ? | - |
| - | [#70101](https://github.com/vllm-project/vllm/pull/70101) `[Kernel] Add CUTLASS FP8 scaled_mm kernels for SM110` | infra,nvidia,perf,quant | main | - |
| - | [#70102](https://github.com/vllm-project/vllm/pull/70102) `[ROCm] AITER cascade (shared-prefix) decode attention integration for ROCm backends` | rocm | main | - |
| - | [#70103](https://github.com/vllm-project/vllm/pull/70103) `[Kernel] Fuse group-128 FP8 input quantization into DeepSeek V4 mHC` | perf,quant | main | - |
| - | [#70104](https://github.com/vllm-project/vllm/issues/70104) `[Bug]: Streaming input ignores per-chunk skip_special_tokens changes` | bug | ? | - |
| - | [#70106](https://github.com/vllm-project/vllm/issues/70106) `[Bug]: Weight-only block FP8 (input_activations: null) fails with AssertionError in CompressedTensorsW8A16Fp8` | quant | ? | - |
| - | [#70107](https://github.com/vllm-project/vllm/pull/70107) `[Bugfix][Frontend] Honor per-chunk skip_special_tokens` | bug | main | - |
| - | [#70110](https://github.com/vllm-project/vllm/pull/70110) `[Perf][Frontend] Prune offline beam candidates before copying their histories` | perf | main | - |
| - | [#70111](https://github.com/vllm-project/vllm/issues/70111) `[Performance]: Avoid copying discarded histories in offline LLM.beam_search` | perf | ? | - |
| - | [#70112](https://github.com/vllm-project/vllm/pull/70112) `[Core/Scheduler] Fix infinite stall when unchunked MM placeholder span exceeds batch budget (#70029)` | bug | main | - |
| - | [#70113](https://github.com/vllm-project/vllm/pull/70113) `[Spec Decode] DNeo parallel drafter on the DFlash runtime` |  | main | - |
| - | [#70115](https://github.com/vllm-project/vllm/pull/70115) `[Model] Migrate Idefics3 and SmolVLM to Transformers modeling backend` | nvidia | main | - |
| - | [#70117](https://github.com/vllm-project/vllm/pull/70117) `[Bugfix][KV Offload] Cover the MTP-retained tail in sliding-window hits and retention` | bug,perf | main | - |
| - | [#70118](https://github.com/vllm-project/vllm/pull/70118) `[KV Connector][NIXL] Validate received KV blocks against a producer metadata pool` |  | main | - |
| - | [#70120](https://github.com/vllm-project/vllm/pull/70120) `[Bugfix][Rust Frontend] Bound ZMQ input sends and propagate send failures to client health` | bug | main | - |
| - | [#70122](https://github.com/vllm-project/vllm/issues/70122) `[Performance]: DeepSeek-V4 SP gathers four residual streams before the final HC head` | perf | ? | - |
| - | [#70123](https://github.com/vllm-project/vllm/issues/70123) `[Performance]: Offline beam search retains finished hypotheses beyond beam width` | perf | ? | - |
| - | [#70124](https://github.com/vllm-project/vllm/pull/70124) `[Perf][Frontend] Bound finished histories in offline beam search` | perf | main | - |
| - | [#70125](https://github.com/vllm-project/vllm/pull/70125) `[Perf][Model] Gather the reduced HC head output for sequence-parallel DeepSeek-V4` | perf | main | - |
| - | [#70126](https://github.com/vllm-project/vllm/pull/70126) `[ROCm][Perf][Qwen4Exp] QSA: FP8 K/V sparse attention launch table for 128-CU gfx950 (MI350P)` | perf,quant,rocm | main | - |
| - | [#70127](https://github.com/vllm-project/vllm/issues/70127) `[Bug][XPU] Qwen3.6-35B-A3B MXFP4: more dropped items in long json_schema outputs after #64687` | nvidia,quant | ? | - |
| - | [#70128](https://github.com/vllm-project/vllm/issues/70128) `[ROCm][MoE] MORI EP: experts process the full capacity-sized receive buffer, so per-step cost scales with `max` | quant,rocm | ? | - |
| - | [#70129](https://github.com/vllm-project/vllm/pull/70129) `[ROCm][MoE] MORI EPv1: bound expert rows to the receivable tokens` | rocm | main | - |
| - | [#70130](https://github.com/vllm-project/vllm/pull/70130) `[V1][KV Cache] Create backend runtime views during allocation` | nvidia,perf | main | - |
| - | [#70131](https://github.com/vllm-project/vllm/pull/70131) `[Model] GLM-5.3-Flash: KDA ReplaySSM decode and verify kernel` | infra,nvidia,perf | main | - |
| - | [#70132](https://github.com/vllm-project/vllm/pull/70132) `Reuse metadata across KV cache groups for any builder` | perf | main | - |
| - | [#70135](https://github.com/vllm-project/vllm/pull/70135) `[Bugfix][Benchmark] Fix peak concurrent request calculation in serving benchmark` | bug,perf | main | - |
| - | [#70137](https://github.com/vllm-project/vllm/pull/70137) `[Model][DSv4.1] DeepSeek-V4.1 with DFly2` | infra | main | - |
| - | [#70138](https://github.com/vllm-project/vllm/pull/70138) `[Bugfix] Skip the profiling max_split limit under expandable segments` | bug | main | - |
| - | [#70139](https://github.com/vllm-project/vllm/pull/70139) `[Bugfix][Transformers backend] Attribute per-image and per-token rows of Molmo2's fields` | bug,quant | main | - |
| - | [#70141](https://github.com/vllm-project/vllm/pull/70141) `[Bugfix][Frontend] Enforce parallel_tool_calls=False in Harmony Responses streaming and terminal output` | bug | main | - |
| - | [#70142](https://github.com/vllm-project/vllm/pull/70142) `[Perf][MoE] Add fused MoE configs for RTX PRO 6000 Blackwell Max-Q` | nvidia,perf | main | - |
| - | [#70143](https://github.com/vllm-project/vllm/pull/70143) `[Model Loader] Allow platforms to provide checkpoint views for direct reload` |  | main | - |
| - | [#70145](https://github.com/vllm-project/vllm/issues/70145) `[Bug]: Nemotron-H MTP speculative decoding with --enable-eplb fails: EPLB requires expert_load_view != None` |  | ? | - |
| - | [#70146](https://github.com/vllm-project/vllm/pull/70146) `[Bugfix][Spec Decode][EPLB] Register the Nemotron-H MTP drafter's experts with EPLB` | bug | main | - |
| - | [#70147](https://github.com/vllm-project/vllm/pull/70147) `[HY4 Flash] Route SM120 to FlashInfer backend` | nvidia | main | - |
| - | [#70148](https://github.com/vllm-project/vllm/pull/70148) `[ROCm][Kernel] Run W4A16 linear layers on hipBLASLt through AITER` | perf,quant,rocm | main | - |
| - | [#70149](https://github.com/vllm-project/vllm/pull/70149) `[Perf][Spec Decode] Skip GPU n-gram lookup when the draft budget is zero` | perf | main | - |
| - | [#70150](https://github.com/vllm-project/vllm/pull/70150) `[CPU][Sampler] Exact C++ top-k/top-p kernel for x86` | infra,perf | main | - |
| - | [#70153](https://github.com/vllm-project/vllm/pull/70153) `[Model] Migrate Phi4MM to TransformersMultiModalForCausalLM` |  | main | - |
| - | [#70154](https://github.com/vllm-project/vllm/pull/70154) `[Perf][Model] Add INT8 Inkling2 DSpark draft projections` | infra,perf,quant | main | - |
| - | [#70156](https://github.com/vllm-project/vllm/pull/70156) `[Bugfix][Rust Frontend] Reject thinking_token_budget without a reasoning config` | bug | main | - |
| - | [#70157](https://github.com/vllm-project/vllm/pull/70157) `[Model] Migrate `MiniCPMV` 2.5/4.0 LLM backbone to TransformersForCausalLM` |  | main | - |
| - | [#70158](https://github.com/vllm-project/vllm/issues/70158) `[ROCm][AMD] Mistral Large 4 gfx942 / MI300X / MI325X Performance Optimization` | perf,quant,rocm | ? | - |
| - | [#70162](https://github.com/vllm-project/vllm/pull/70162) `[Bugfix] Load packed INT4 shared-expert gates in Qwen3.5 and Qwen3.6 MoE` | bug,infra,quant | main | - |
| - | [#70163](https://github.com/vllm-project/vllm/pull/70163) `Add Drex v1.5 support to the structured decision API` | perf | main | - |
| - | [#70164](https://github.com/vllm-project/vllm/pull/70164) `[Watermarking] Add SynthID-Text tournament sampling` |  | main | - |
| - | [#70165](https://github.com/vllm-project/vllm/issues/70165) `[Bug]: Gemma-4 E4B OOMs during torch.compile on 16 GB GPUs: Inductor benchmarks the 5.25 GiB per-layer embeddi` | perf,rocm | ? | - |
| - | [#70168](https://github.com/vllm-project/vllm/issues/70168) `[Feature]: Support greedy token parity for GLM-5.3-Flash DFlash2 on GB10` | quant | ? | - |
| - | [#70170](https://github.com/vllm-project/vllm/pull/70170) `[Perf][HY4 Flash] Sequence parallelism for iHC` | infra,perf | main | - |
| - | [#70171](https://github.com/vllm-project/vllm/pull/70171) `[Bugfix] Eagerly admit streaming requests before HTTP response starts` | bug | main | - |
| - | [#70172](https://github.com/vllm-project/vllm/issues/70172) `[ROCm][Performance]: --kv-cache-dtype-skip-layers makes fp8 KV decode ~14x slower on MI300X (custom paged atte` | perf,quant,rocm | ? | - |
| - | [#70173](https://github.com/vllm-project/vllm/pull/70173) `[Bugfix][Reasoning] Handle unfinished Gemma4 thought blocks in parse_thinking_output` | bug | main | - |
| - | [#70174](https://github.com/vllm-project/vllm/pull/70174) `[Feat][Admission] Add sliding-window preemption-rate overload protection` |  | main | - |
| - | [#70175](https://github.com/vllm-project/vllm/pull/70175) `[Kernel][Perf] Add HopperMxfp8Gemv  for DeepSeek-V4.1` | nvidia,perf,quant | main | - |
| - | [#70176](https://github.com/vllm-project/vllm/pull/70176) `[Fast Start][ROCm] Share AITER's compiled kernels through one store bundle` | infra,nvidia,perf,rocm | main | - |
| - | [#70177](https://github.com/vllm-project/vllm/pull/70177) `[Model][HY4 Flash] Support DP-shared CPU Engram tables` |  | main | - |
| - | [#70180](https://github.com/vllm-project/vllm/issues/70180) `[Feature]: --enable-cache-reset: expose the dev cache-reset routes without VLLM_SERVER_DEV_MODE` | perf | ? | - |
| - | [#70181](https://github.com/vllm-project/vllm/issues/70181) `[Bug]: vllm-ascend `npu_ring_mla` crashes on an MLA model with 32 heads (v_head_dim 192): AtbRingMLAGetWorkspa` | bug,perf | ? | - |
| - | [#70182](https://github.com/vllm-project/vllm/issues/70182) `[Bug]: Hybrid model + drafter with non-dividing KV pages: lcm page inflates the scheduler block and prefix cac` | perf | ? | - |
| - | [#70183](https://github.com/vllm-project/vllm/pull/70183) `[Bugfix] Size the hybrid block for the larger drafter page, not the lcm` | bug | main | - |
| - | [#70184](https://github.com/vllm-project/vllm/pull/70184) `[Bugfix][Compile] Skip Inductor kernel benchmarking that cannot fit an input copy` | bug,perf | main | - |
| - | [#70186](https://github.com/vllm-project/vllm/pull/70186) `[Perf][DSV4.1] Overlap Hopper wo_b GEMM and reduce-scatter` | nvidia,perf | main | - |
| - | [#70189](https://github.com/vllm-project/vllm/pull/70189) `[Perf][XPU] Expose per-token FP8 input quant key in XPU W8A8 kernel` | nvidia,perf,quant | main | - |
| - | [#70191](https://github.com/vllm-project/vllm/pull/70191) `[Perf][Spec Decode] Refill DSpark verification budget after DP sync` | perf | main | - |
| - | [#70193](https://github.com/vllm-project/vllm/issues/70193) `[Performance]: Fix remaining engine step stalls during CPU KV restore (idx_mapping H2D + in-flight copy cap)` | bug,perf | ? | - |
| - | [#70194](https://github.com/vllm-project/vllm/pull/70194) `[Tests] Consolidate online quantization numerics coverage` | infra,quant,rocm | main | - |
| - | [#70195](https://github.com/vllm-project/vllm/pull/70195) `[Perf][Core] Capture fewer default CUDA graphs when speculative decode fits the shared grid` | nvidia,perf | main | - |
| - | [#70196](https://github.com/vllm-project/vllm/pull/70196) `[Bugfix][Model] MiMo-V2: load the ModelOpt NVFP4 checkpoint (fused qkv_proj, mimo_fp8 scales, MTP draft)` | bug,infra,perf,quant | main | - |
| - | [#70199](https://github.com/vllm-project/vllm/issues/70199) `[Bug]: FA3 gives wrong output for causal sliding-window prefill at head dim 128/256 on H100` | nvidia,risk | ? | - |
| - | [#70201](https://github.com/vllm-project/vllm/pull/70201) `[Rust Frontend] Add Cohere Command 4 unified parser` |  | main | - |
| - | [#70203](https://github.com/vllm-project/vllm/pull/70203) `[Bugfix][Model Loader] Honor allow_patterns_overrides in the RunAI streamer loader` | bug | main | - |
| - | [#70205](https://github.com/vllm-project/vllm/pull/70205) `[Perf] Add a CuTe DSL skinny block-FP8 GEMM to the small-M dispatch on SM103` | nvidia,perf,quant | main | - |
| - | [#70206](https://github.com/vllm-project/vllm/issues/70206) `[Bug]: Fault-tolerance recovery leaves the PP idle-step gate set, so kept requests stall (PP>1, DP=1, recomput` |  | ? | - |
| - | [#70207](https://github.com/vllm-project/vllm/pull/70207) `[Bugfix][Core] Reset the PP idle-step gate on fault-tolerance recovery` | bug | main | - |
| - | [#70208](https://github.com/vllm-project/vllm/pull/70208) `[Bugfix] Reject stream and tools in /v1/chat/completions/batch` | bug | main | - |
| - | [#70209](https://github.com/vllm-project/vllm/pull/70209) `[ROCm][Perf] W4A16: per-dtype dense prefill threshold, bf16 from M=65` | perf,quant,rocm | main | - |
| - | [#70210](https://github.com/vllm-project/vllm/issues/70210) `In-process sleep(level=1) / cache-clearing pause raises while a connector transfer still holds a finished requ` | perf | ? | - |
| - | [#70211](https://github.com/vllm-project/vllm/pull/70211) `[ROCm][Perf][Qwen4Exp] Tune the Triton QSA indexer on gfx942 and gfx950` | perf,rocm | main | - |
| - | [#70212](https://github.com/vllm-project/vllm/pull/70212) `[Transformers backend] Support DeepSeek Sparse Attention` |  | main | - |
| - | [#70213](https://github.com/vllm-project/vllm/pull/70213) `[Bugfix] Keep the tensors a partial layerwise reload does not write` | bug | main | - |
| - | [#70215](https://github.com/vllm-project/vllm/pull/70215) `[Quantization] Allow online weight-only NVFP4 for the model's own lm_head` | quant | main | - |
| - | [#70217](https://github.com/vllm-project/vllm/pull/70217) `[Frontend] Keep completed batch output after upload failure on request` |  | main | - |
| - | [#70218](https://github.com/vllm-project/vllm/pull/70218) `[−1.9 min image build][CI/Build] Stamp the vLLM version into the cached vllm-rs instead of relinking` | infra | main | - |
| - | [#70219](https://github.com/vllm-project/vllm/issues/70219) `[Bug]: Cohere tool parser returns HTTP 500 for a malformed tool schema that should be HTTP 400` | rocm | ? | - |
| P0 | [#70220](https://github.com/vllm-project/vllm/pull/70220) `[ROCm][Perf] Use CDNA paged attention for dense LBHNC KV caches` | perf,rocm | main | - |
| - | [#70221](https://github.com/vllm-project/vllm/pull/70221) `[Docs] Build from source with the CUDA wheels from PyPI` | infra,nvidia | main | - |
| - | [#70222](https://github.com/vllm-project/vllm/issues/70222) `[Feature][ROCm]: ShardQ with ROCM_AITER_MLA_SPARSE` | rocm | ? | - |
| - | [#70223](https://github.com/vllm-project/vllm/pull/70223) `[ROCm][Perf] Default GPU_MAX_HW_QUEUES=2 for single-GPU engines on RDNA4` | perf,rocm | main | - |
| - | [#70227](https://github.com/vllm-project/vllm/pull/70227) `[Bugfix][Parser] Reject blank Mistral tool-call names` | bug | main | - |
| P0 | [#70230](https://github.com/vllm-project/vllm/pull/70230) `[ROCm] ShardQ in ROCM_AITER_MLA_SPARSE` | infra,rocm | main | - |
| - | [#70231](https://github.com/vllm-project/vllm/issues/70231) `[Performance]: LFM2 tool parser re-parses the whole tool call on every delta` | perf | ? | - |
| - | [#70233](https://github.com/vllm-project/vllm/issues/70233) `[Feature][ROCm]: Decode FULL cudagraphs under PCP` | rocm | ? | - |
| - | [#70235](https://github.com/vllm-project/vllm/pull/70235) `[Perf][Tool Parser] Avoid reparsing plain LFM2 string deltas` | perf | main | - |
| - | [#70236](https://github.com/vllm-project/vllm/pull/70236) `[Perf][Multimodal] Skip the Qwen-VL image transform when render needs no tensors` | perf | main | - |
| - | [#70237](https://github.com/vllm-project/vllm/pull/70237) `[ROCm][MonoKernel][gfx1151] Add Qwen3-1.7B dense specialized decode` | infra,rocm | main | - |
| - | [#70238](https://github.com/vllm-project/vllm/pull/70238) `[ROCm][KV Offload] SimpleCPUOffload: keep the CPU KV cache unregistered, copy through a staging buffer` | perf,rocm | main | - |
| - | [#70239](https://github.com/vllm-project/vllm/pull/70239) `[Recipe] MiniMax-M3.1-Flash: sync the GB200 Dynamo AgentX presets to the cu135 frontier points (InferenceX #52` | infra,nvidia | main | - |
| - | [#70240](https://github.com/vllm-project/vllm/issues/70240) `[Bug]: `--kv-cache-dtype` is ignored for Falcon models with rotary or ALiBi attention` | perf | ? | - |
| - | [#70241](https://github.com/vllm-project/vllm/pull/70241) `[Bugfix][Model] Pass cache_config to Falcon rotary and ALiBi attention` | bug | main | - |
| - | [#70242](https://github.com/vllm-project/vllm/pull/70242) `[Bugfix][Scheduler] Free encoder cache hits on zero-token waiting skip` | bug,perf | main | - |
| - | [#70243](https://github.com/vllm-project/vllm/pull/70243) `[Perf][Parser] Parse closed MiniMax M2 parameters once while streaming` | perf | main | - |
| - | [#70247](https://github.com/vllm-project/vllm/pull/70247) `[Bugfix][Attention] Keep model-dtype query on SM100 without TRTLLM-GEN` | bug,nvidia | main | - |
| - | [#70250](https://github.com/vllm-project/vllm/pull/70250) `[Perf][HY4] SM90 split-K sparse MLA decode for 8/16-head layers` | infra,nvidia,perf | main | - |
| - | [#70251](https://github.com/vllm-project/vllm/pull/70251) `[KV Offload] Carry Request.session_id into ReqContext` |  | main | - |
| - | [#70252](https://github.com/vllm-project/vllm/pull/70252) `[Perf][Frontend] Whisper: encode audio once for beam search and language auto-detection` | perf | main | - |
| - | [#70254](https://github.com/vllm-project/vllm/pull/70254) `[Core] Reject prefix match units off the Mamba checkpoint alignment` | perf | main | - |
| - | [#70255](https://github.com/vllm-project/vllm/pull/70255) `[Spec Decode] Tensor parallelism for the context-aware sparse draft head` | infra,nvidia,quant | main | - |
| - | [#70256](https://github.com/vllm-project/vllm/pull/70256) `[Bugfix][Core] Count only recyclable held blocks against the SWA admission cap` | bug,perf | main | - |
| - | [#70257](https://github.com/vllm-project/vllm/issues/70257) `[Bug]: KV event publisher binds or connects depending on how the same IPv6 address is spelled` |  | ? | - |
| - | [#70259](https://github.com/vllm-project/vllm/pull/70259) `[Perf][HiSparse] Batch Host row DMA descriptor preparation` | perf | main | - |
| - | [#70260](https://github.com/vllm-project/vllm/pull/70260) `[Bugfix] Fix Responses API tool-call streaming when delta omits function.name` | bug | main | - |
| - | [#70261](https://github.com/vllm-project/vllm/pull/70261) `[Bugfix][Model] Laguna: load the MoE router's e_score_correction_bias` | bug | main | - |
| - | [#70262](https://github.com/vllm-project/vllm/pull/70262) `[Bugfix][Model Loader] Layerwise reload: accept weight loaders without __name__` | bug | main | - |
| - | [#70263](https://github.com/vllm-project/vllm/pull/70263) `[Bugfix][Model Loader] Layerwise reload: start over after a reload that raised` | bug | main | - |
| - | [#70264](https://github.com/vllm-project/vllm/issues/70264) `[Feature]: Support adaptive verification together with LoRA` |  | ? | - |
| - | [#70265](https://github.com/vllm-project/vllm/issues/70265) `[Feature]: Write the resolved vllm serve settings to a YAML file that --config can load` |  | ? | - |
| - | [#70266](https://github.com/vllm-project/vllm/issues/70266) `[Bug]: Inkling 2 Mini: prefix caching changes greedy output of image requests sent one at a time` | bug,perf | ? | - |
| - | [#70267](https://github.com/vllm-project/vllm/issues/70267) `[Bug]: Inkling 2 Mini: DSpark greedy output differs from no speculation on plain-text prompts, deterministical` |  | ? | - |
| - | [#70269](https://github.com/vllm-project/vllm/pull/70269) `[Perf][Model] Inkling 2: low-M projections on SM80 and SM86` | infra,perf | main | - |
| - | [#70270](https://github.com/vllm-project/vllm/pull/70270) `[Bugfix][Multimodal] Reject text fallback matches that change special tokens` | bug | main | - |
| P0 | [#70272](https://github.com/vllm-project/vllm/issues/70272) `[Bug][ROCm]: AITER kernels return different bits for identical calls on MI355X (gfx950)` | perf,rocm | ? | - |
| - | [#70273](https://github.com/vllm-project/vllm/issues/70273) `[Bug]: Muse-Glimmer-30B-NVFP4 hangs or crashes with "illegal memory access" on RTX PRO 5000 Blackwell when ano` | bug,nvidia,quant,risk | ? | - |
| - | [#70274](https://github.com/vllm-project/vllm/pull/70274) `[Test] Cache-path canary: a cached KV read must keep its answer next to a longer fresh prompt` | perf | main | - |
| - | [#70275](https://github.com/vllm-project/vllm/issues/70275) `[Bug]: Custom JSONL object prompts are sent as strings by the pooling benchmark` | perf | ? | - |
| - | [#70276](https://github.com/vllm-project/vllm/pull/70276) `[Bugfix][Benchmark] Preserve structured prompts in custom JSONL datasets` | bug,perf | main | - |
| - | [#70278](https://github.com/vllm-project/vllm/pull/70278) `[Frontend] Enable cache reset without developer mode` | infra,perf | main | - |
| - | [#70282](https://github.com/vllm-project/vllm/pull/70282) `[Bugfix][KV Offload] Report failed filesystem stores after a flush` | bug | main | - |
| - | [#70283](https://github.com/vllm-project/vllm/issues/70283) `[Performance][Multimodal] Encoder DP: single-image batches still pay shard + padded all-gather while other ran` | perf | ? | - |
| - | [#70284](https://github.com/vllm-project/vllm/pull/70284) `[Performance] Run single-item encoder DP batches locally on every rank` | nvidia,perf | main | - |
| - | [#70287](https://github.com/vllm-project/vllm/issues/70287) `[Bug]: With VLLM_USE_NCCL_SYMM_MEM=1, all-reduces over non-TP groups (e.g. DCP) silently return the TP group's` | bug,risk | ? | - |
| - | [#70290](https://github.com/vllm-project/vllm/pull/70290) `[Bugfix][Rust Frontend] Prevent explicit Abort from overtaking Add` | bug | main | - |
| - | [#70291](https://github.com/vllm-project/vllm/issues/70291) `[Bug]: Per-request speculative decoding metrics disappear when a custom stop string ends generation` | bug | ? | - |
| - | [#70292](https://github.com/vllm-project/vllm/pull/70292) `[Bugfix][Spec Decode] Preserve per-request metrics for frontend stop strings` | bug | main | - |
| P0 | [#70294](https://github.com/vllm-project/vllm/pull/70294) `[Bugfix][ROCm][DSv4.1] Keep the FNUZ NaN byte out of the indexer K cache on gfx942` | bug,perf,risk,rocm | main | - |
| - | [#70296](https://github.com/vllm-project/vllm/issues/70296) `[Bug]: Skipping prompt logprob rows can erase the decoded text of a scored Unicode token` | bug | ? | - |
| - | [#70297](https://github.com/vllm-project/vllm/pull/70297) `[Bugfix][Frontend] Preserve unscored prompt context for byte-fallback logprobs` | bug | main | - |
| - | [#70298](https://github.com/vllm-project/vllm/issues/70298) `[Bug]: Inkling 2 Mini: tool call written as XML text or never emitted, even with the official parsers (RTX 509` |  | ? | - |
| - | [#70299](https://github.com/vllm-project/vllm/pull/70299) `[Perf][Sampler] Use the sort path for single-row top-p before SM80` | perf | main | - |
| - | [#70301](https://github.com/vllm-project/vllm/pull/70301) `[Refactor][Fast Start] Reorganize preload daemon implementation layout` | infra,nvidia | main | - |
| - | [#70302](https://github.com/vllm-project/vllm/pull/70302) `[Bugfix][KV Offload] Store producer partial tails on request finish` | bug | main | - |
| - | [#70303](https://github.com/vllm-project/vllm/pull/70303) `[Spec Decode] Add D-Cut predecessor surprise to the online acceptance estimator` |  | main | - |
| - | [#70304](https://github.com/vllm-project/vllm/pull/70304) `[Bugfix][Parser] Return 400 for malformed Cohere tool schemas` | bug | main | - |
| - | [#70306](https://github.com/vllm-project/vllm/issues/70306) `[Feature]: Disk-backed Engram tables for HY4 Flash` |  | ? | - |
| - | [#70308](https://github.com/vllm-project/vllm/pull/70308) `[ROCm][Perf][Sampler] Add bounded top-k sampling with AITER` | perf,rocm | main | - |
| - | [#70309](https://github.com/vllm-project/vllm/pull/70309) `[ROCm][Perf] ROCM_AITER_UNIFIED_ATTN: separate decode and prefill launches, Triton 2D hd256 prefill on gfx950` | perf,rocm | main | - |
| - | [#70310](https://github.com/vllm-project/vllm/pull/70310) `[ROCm][Perf][Gemma4] Opt-in FP8 lm_head (VLLM_ROCM_FP8_LM_HEAD)` | perf,quant,rocm | main | - |
| - | [#70311](https://github.com/vllm-project/vllm/pull/70311) `[ROCm][Perf] Fuse GeluAndMul(tanh) with per-token FP8 quantization of the down_proj input` | perf,quant,rocm | main | - |
| - | [#70312](https://github.com/vllm-project/vllm/pull/70312) `[ROCm][Perf][Gemma4] One Triton kernel for q/k/v RMSNorm + RoPE + FP8 quant + KV cache write` | perf,quant,rocm | main | - |
| - | [#70313](https://github.com/vllm-project/vllm/pull/70313) `[Perf][Gemma4] Per-layer inputs for the self-decoder layers only under --kv-sharing-fast-prefill` | perf | main | - |
| - | [#70314](https://github.com/vllm-project/vllm/pull/70314) `[ROCm][Perf] FlyDSL FP8 GEMM and fused gated-MLP kernels for per-token FP8 linears on gfx950` | perf,quant,rocm | main | - |
| - | [#70315](https://github.com/vllm-project/vllm/pull/70315) `[ROCm][Perf][Gemma4] Fuse the per-layer residual / RMSNorm chain into three row-wise Triton kernels` | perf,rocm | main | - |
| - | [#70316](https://github.com/vllm-project/vllm/pull/70316) `[ROCm][Perf][Gemma4] Fuse the per-layer-input (PLE) branch` | perf,rocm | main | - |
| - | [#70317](https://github.com/vllm-project/vllm/pull/70317) `[ROCm][Perf][Gemma4] Opt-in FlyDSL FP8 gate_up with bf16 down_proj (VLLM_ROCM_FLYDSL_GATEUP_BF16)` | perf,quant,rocm | main | - |
| - | [#70318](https://github.com/vllm-project/vllm/pull/70318) `[ROCm][Perf][Gemma4] Opt-in 4-bit (e2m1) KV cache for the global hd512 layers` | perf,rocm | main | - |
| - | [#70324](https://github.com/vllm-project/vllm/pull/70324) `[Model][HY4 Flash] Support disk-backed Engram tables` |  | main | - |
| - | [#70326](https://github.com/vllm-project/vllm/pull/70326) `[Model] Enable experimental Qwen4Exp prefill context parallelism on NVIDIA` | infra,nvidia | main | - |
| - | [#70328](https://github.com/vllm-project/vllm/issues/70328) `[Bug]: Intermittent IMA in MLA on SM120 with cuBLAS 13.5.x / 13.6.0: nvjet GEMM over-reads the interleaved W_U` | nvidia | ? | - |
| - | [#70330](https://github.com/vllm-project/vllm/issues/70330) `[Bug]: Untyped tool parameters return null as the string "null" (Python parsers; Rust frontend returns null)` |  | ? | - |
| - | [#70331](https://github.com/vllm-project/vllm/pull/70331) `[ROCm][MoE] Overlap large eager routed MoE dispatch and combine on gfx950` | perf,rocm | main | - |
| - | [#70335](https://github.com/vllm-project/vllm/pull/70335) `[Bugfix][MoE] Use the real first local expert when EP does not divide num_experts` | bug,nvidia,quant | main | - |
| - | [#70336](https://github.com/vllm-project/vllm/issues/70336) `[Bug]: Inkling 2 renderer closes text-array assistant continuations and mishandles assistant refusal history` |  | ? | - |
| - | [#70337](https://github.com/vllm-project/vllm/pull/70337) `[Security][Transformers backend] Reject images and videos over max_model_len before preprocessing` |  | main | - |
| - | [#70338](https://github.com/vllm-project/vllm/pull/70338) `[Bugfix][Frontend] Fix Inkling 2 assistant content part rendering` | bug | main | - |
| - | [#70339](https://github.com/vllm-project/vllm/pull/70339) `[Bugfix] Use a 64-bit output offset in the Qwen3-VL pos-embed Triton kernel` | bug,perf,rocm | main | - |
| - | [#70346](https://github.com/vllm-project/vllm/pull/70346) `[Transformers backend][LoRA] Load adapters of modules the checkpoint converters split` |  | main | - |
| - | [#70350](https://github.com/vllm-project/vllm/issues/70350) `[Bug]: ECMooncakeConnector producer never releases per-consumer-address ZMQ sockets/topology cache; fd exhaust` | bug,infra,perf | ? | - |
| - | [#70351](https://github.com/vllm-project/vllm/pull/70351) `Fix/gemma4 constrained tool branch` | bug | main | - |
| - | [#70352](https://github.com/vllm-project/vllm/pull/70352) `[KV Connector][NIXL] Expose unmatched push registrations and finished requests` |  | main | - |
| - | [#70353](https://github.com/vllm-project/vllm/pull/70353) `[Bugfix][GPT-OSS] Match <\|end\|> by token ID after constrained JSON in Harmony` | bug | main | - |
| - | [#70354](https://github.com/vllm-project/vllm/pull/70354) `[Bugfix][Tool Parser] Skip an unpaired closing <\|"\|> in Gemma 4 tool arguments` | bug | main | - |
| - | [#70358](https://github.com/vllm-project/vllm/pull/70358) `[Feature][KV Connector][Mooncake] Support producer PP for HiSparse host-pool imports` |  | main | - |
| - | [#70360](https://github.com/vllm-project/vllm/pull/70360) `[Bugfix][UMBP] Touch what a hit loads, and shorten the hit past objects lost since the lookup` | bug | main | - |
| - | [#70364](https://github.com/vllm-project/vllm/pull/70364) `[Bugfix][RL] Block resume_scheduler when weight update is incomplete` | bug | main | - |
| - | [#70366](https://github.com/vllm-project/vllm/pull/70366) `[Bugfix][Structured Output] Reject grammars that match no output with 400 instead of failing mid-generation` | bug | main | - |
| - | [#70367](https://github.com/vllm-project/vllm/issues/70367) `[Bug]: Engine core accepts a malformed multimodal PlaceholderRange from an engine client and fails in the sche` |  | ? | - |
| - | [#70368](https://github.com/vllm-project/vllm/pull/70368) `[Bugfix][Core] Validate multimodal placeholder ranges from engine clients` | bug,infra | main | - |
| - | [#70369](https://github.com/vllm-project/vllm/pull/70369) `[Spec Decode][MRV2] Profile adaptive verification on verify-shaped batches` | infra | main | - |
| - | [#70370](https://github.com/vllm-project/vllm/issues/70370) `[Bug]: Rust frontend audio processor pads every clip to the longest in a batch, costing item count × longest c` |  | ? | - |
| - | [#70371](https://github.com/vllm-project/vllm/pull/70371) `[Bugfix][Batch Invariance] Make CUDA reduce-scatter independent of destination rank` | bug,infra,nvidia | main | - |
| - | [#70372](https://github.com/vllm-project/vllm/pull/70372) `[Perf] DCP sparse MLA: convert the top-k once per index group` | perf | main | - |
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
| - | [#70384](https://github.com/vllm-project/vllm/pull/70384) `[Bugfix][KV Offload] Hold chunks of requests waiting on a promotion` | bug | main | - |
| - | [#70385](https://github.com/vllm-project/vllm/issues/70385) `[Bug][Frontend]: chat_template_kwargs["tools"] overrides server-built tools and triggers HTTP 500 KeyError on ` |  | ? | - |
| - | [#70386](https://github.com/vllm-project/vllm/pull/70386) `[Bugfix][Benchmark] Require a full match for regex benchmark correctness` | bug,perf | main | - |
| - | [#70387](https://github.com/vllm-project/vllm/pull/70387) `[Bugfix][Multimodal] Truncate Gemma 4 audio at the feature extractor limit` | bug,risk | main | - |
| - | [#70388](https://github.com/vllm-project/vllm/pull/70388) `[Feat] Unified test and benchmark suite for the DSA indexer` | infra,perf | main | - |
| - | [#70389](https://github.com/vllm-project/vllm/pull/70389) `[Bugfix][Kernel] Guard hadacore_transform on strided inputs and empty batches` | bug,nvidia,perf | main | - |
| - | [#70390](https://github.com/vllm-project/vllm/pull/70390) `[Bugfix][Frontend] Reserve tools, conversation, messages, and image_order in chat_template_kwargs` | bug | main | - |
| - | [#70391](https://github.com/vllm-project/vllm/pull/70391) `[ROCm][Kernel] Migrate rocm paged attention to torch stable abi` | infra,perf,rocm | main | - |
| - | [#70392](https://github.com/vllm-project/vllm/pull/70392) `[Bugfix] Fix IPv6 endpoints for cache event publishers` | bug,perf | main | - |
| - | [#70393](https://github.com/vllm-project/vllm/pull/70393) `[Bugfix] Fix DeepEP JIT kernel loading with CUDA 13.5` | bug,nvidia,perf | main | - |
| - | [#70394](https://github.com/vllm-project/vllm/pull/70394) `[Perf] Tune cooperative TopK SM100/SM90: 8-CTA clusters for 9-15 rows` | nvidia,perf | main | - |
| - | [#70395](https://github.com/vllm-project/vllm/pull/70395) `[Bugfix] FP8: keep layers inside modules_to_not_convert modules unquantized` | bug,quant | main | - |
| P0 | [#70396](https://github.com/vllm-project/vllm/pull/70396) `[ROCm] PCP with FULL cudagraphs during decode` | nvidia,rocm | main | - |
| - | [#70398](https://github.com/vllm-project/vllm/issues/70398) `[Bug]: nemotron_v3 / granite_thinking_parser ignore force_nonempty_content set via --default-chat-template-kwa` |  | ? | - |
| - | [#70399](https://github.com/vllm-project/vllm/pull/70399) `[Bugfix][Parser] Honor server-default force_nonempty_content in Nemotron V3 and Granite 4.2 parsers` | bug | main | - |
| - | [#70400](https://github.com/vllm-project/vllm/pull/70400) `[Bugfix][Quantization] Keep per-shard FP8 weight scales on CUTLASS` | bug,nvidia,quant | main | - |
| - | [#70401](https://github.com/vllm-project/vllm/issues/70401) `[Feature][ROCm]: ShardQ for DeepSeek V4.1` | rocm | ? | - |
| - | [#70402](https://github.com/vllm-project/vllm/issues/70402) `[Feature][ROCm]: ShardQ for DeepSeek V4` | rocm | ? | - |
| - | [#70403](https://github.com/vllm-project/vllm/issues/70403) `[Feature][ROCm]: ShardQ for GLM-5.3-Flash` | rocm | ? | - |
| - | [#70404](https://github.com/vllm-project/vllm/pull/70404) `[Fix] cache: Respect row strides in convert_fp8` | bug,perf | main | - |
| - | [#70405](https://github.com/vllm-project/vllm/pull/70405) `Fix: preserve skip_special_tokens in Qwen3Parser when thinking and tools are disabled` | bug | main | - |
| - | [#70407](https://github.com/vllm-project/vllm/pull/70407) `[1/N][Kernel] TopK-v3: dynamic cluster-cooperative TopK` | perf | main | - |
| - | [#70408](https://github.com/vllm-project/vllm/issues/70408) `[Bug]: KV a connector loads is prefix-cached as if vLLM computed it, so requests with the same tokens reuse it` |  | ? | - |
| - | [#70410](https://github.com/vllm-project/vllm/issues/70410) `[RFC]: cross-model KV translation (speculative encoding)` | quant | ? | - |
| - | [#70411](https://github.com/vllm-project/vllm/pull/70411) `[2/N][Kernel] TopK-v3: multi-launch cluster-cooperative TopK` | perf | main | - |
| - | [#70414](https://github.com/vllm-project/vllm/pull/70414) `[Bugfix][Spec Decode] Validate Eagle3/DFlash auxiliary hidden-state layer bounds` | bug | main | - |
| - | [#70415](https://github.com/vllm-project/vllm/issues/70415) `[Bug]: Model Runner V2 `_bias_kernel` can set an allowed token to -inf when `allowed_token_ids` and `logit_bia` | perf | ? | - |
| - | [#70416](https://github.com/vllm-project/vllm/issues/70416) `[Tracking Issue] Stabilizing DSA: correctness and scaling to long-context` | bug | ? | - |
| - | [#70417](https://github.com/vllm-project/vllm/issues/70417) `[Bug]: Multi-module MTP draft-input shift kernels race between warps (`_shift_input_embeds_kernel`, `_shift_in` | bug,perf,risk | ? | - |
| - | [#70419](https://github.com/vllm-project/vllm/issues/70419) `[Bug]: INT4 per-token-head KV cache ignores chunked local attention and R-SWA masks in Triton unified attentio` | perf,quant,rocm | ? | - |
| - | [#70422](https://github.com/vllm-project/vllm/pull/70422) `[Bugfix][ROCm] Measure CUDA graph capture memory by the exact VRAM count` | bug,nvidia,rocm | main | - |
| - | [#70423](https://github.com/vllm-project/vllm/pull/70423) `[Bugfix][Benchmark] Default --hf-split to train for the conversation HF datasets` | bug,perf | main | - |
| - | [#70424](https://github.com/vllm-project/vllm/issues/70424) `[RFC]: let the served model write its own KV cache from per-layer inputs` | perf,quant | ? | - |
| - | [#70425](https://github.com/vllm-project/vllm/issues/70425) `[Bug]: Mamba prefill checkpoint is exported into a relocated speculative block at prefix_cache_retention_inter` |  | ? | - |
| - | [#70426](https://github.com/vllm-project/vllm/pull/70426) `[Bugfix][Mamba] Reserve the prefill checkpoint in a speculative block column` | bug,perf | main | - |
| - | [#70427](https://github.com/vllm-project/vllm/pull/70427) `[Bugfix][Quantization] Keep zero inside the INT4 per-token-head KV cache quantization range` | bug,infra,perf,quant,rocm | main | - |
| - | [#70428](https://github.com/vllm-project/vllm/issues/70428) `[Bug]: GLM-4.7 structural tag builder returns HTTP 500 for a non-dict tool property schema` | rocm | ? | - |
| - | [#70429](https://github.com/vllm-project/vllm/pull/70429) `[Frontend] Replace `VLLM_DEBUG_LOG_API_SERVER_RESPONSE` with `--debug-log-api-server-response`` |  | main | - |
| - | [#70430](https://github.com/vllm-project/vllm/pull/70430) `[Bugfix][Frontend] Convert untyped tool parameter null literals to JSON null` | bug | main | - |
| - | [#70431](https://github.com/vllm-project/vllm/pull/70431) `[Bugfix][Kernel] Handle non-contiguous and empty inputs in hadacore_transform` | bug,nvidia,perf | main | - |
| - | [#70432](https://github.com/vllm-project/vllm/pull/70432) `[Bugfix][Kernel] Honor row strides in convert_fp8` | bug,perf | main | - |
| - | [#70433](https://github.com/vllm-project/vllm/pull/70433) `[Bugfix][Kernel] Honor output row stride in top_k_per_row_prefill` | bug,perf | main | - |
| - | [#70434](https://github.com/vllm-project/vllm/pull/70434) `[Benchmark] Send per-entry extra_body from custom JSONL datasets` | perf | main | - |
| - | [#70436](https://github.com/vllm-project/vllm/pull/70436) `[ROCm][Kernel] Migrate Octave KV cache to libtorch stable` | infra,perf,rocm | main | - |
| - | [#70437](https://github.com/vllm-project/vllm/pull/70437) `[Bugfix][Tool Parser] Handle non-dict tool property schemas in GLM-4.7 structural tag builder` | bug | main | - |
| - | [#70438](https://github.com/vllm-project/vllm/pull/70438) `[Frontend] Replace VLLM_LOG_STATS_INTERVAL with --log-stats-interval` |  | main | - |
| - | [#70439](https://github.com/vllm-project/vllm/pull/70439) `[Bugfix][Spec Decode] Add barrier to in-place MTP draft-input shift kernels` | bug,perf | main | - |
| - | [#70441](https://github.com/vllm-project/vllm/pull/70441) `[Bugfix][RL] Allocate the packed IPC weight buffer outside expandable segments` | bug | main | - |
| - | [#70442](https://github.com/vllm-project/vllm/pull/70442) `[Spec Decode] Share and apply target embed_norm in DFlash/DFlash2 drafters` |  | main | - |
| - | [#70443](https://github.com/vllm-project/vllm/pull/70443) `[ROCm][Perf] Add fused Triton BF16-WMMA fallback for rocm_fp8_mqa_logits` | perf,rocm | main | - |
| - | [#70444](https://github.com/vllm-project/vllm/pull/70444) `[Bugfix][Ray] Spawn the engine core when Ray is initialized in the caller` | bug | main | - |
| - | [#70446](https://github.com/vllm-project/vllm/pull/70446) `[XPU][Bugfix] Repack ARK int4 weights into presized qweight storage` | bug,nvidia,quant | main | - |
| - | [#70447](https://github.com/vllm-project/vllm/pull/70447) `[Bugfix][ROCm][DSv4.1] Guard AMD decoder replay on swa_cache_layer.bounded_replay` | bug,rocm | main | - |
| - | [#70448](https://github.com/vllm-project/vllm/pull/70448) `[Bugfix][ROCm] Allow native fallback in SparseAttnIndexer.forward_hip on non-AITER ROCm` | bug,rocm | main | - |

### sglang — Merged / closed (760 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| - | [#20415](https://github.com/sgl-project/sglang/issues/20415) `[Roadmap] Unified Hybrid Radix Cache Refactor` | perf | ? | - |
| - | [#21065](https://github.com/sgl-project/sglang/issues/21065) `CI Maintenance Mode` | infra | ? | - |
| - | [#21443](https://github.com/sgl-project/sglang/issues/21443) `[Feature][MPS] Better memory management for Apple Silicon Macs` |  | ? | - |
| - | [#21891](https://github.com/sgl-project/sglang/issues/21891) `[Roadmap]  — SGLang Simulator` |  | ? | - |
| - | [#22283](https://github.com/sgl-project/sglang/issues/22283) `[Apple Silicon] Optimize MoE performance` | perf | ? | - |
| - | [#22889](https://github.com/sgl-project/sglang/issues/22889) `[Feature] Free-Threaded Python (3.14t / nogil) Support for SGLang` |  | ? | - |
| - | [#24656](https://github.com/sgl-project/sglang/issues/24656) `[RFC] Agent-Aware KV Cache Phase 1 for Agentic Workloads` | perf | ? | - |
| - | [#24703](https://github.com/sgl-project/sglang/issues/24703) `[RFC] Refactor weight loading code` |  | ? | - |
| - | [#25897](https://github.com/sgl-project/sglang/issues/25897) `[Roadmap] Extended Adapter support for Multimodal LLM` |  | ? | - |
| - | [#27417](https://github.com/sgl-project/sglang/issues/27417) `[ROCm Test-First CI]: Day 0 SGLang MI455X UALoE72 Helios Rack open source community upstream CI by AMD Advanci` | infra,rocm | ? | - |
| - | [#27890](https://github.com/sgl-project/sglang/issues/27890) `[Parity with CUDA H200] MI300/MI325 DeepSeekv4 Pro Support` | nvidia,rocm | ? | - |
| - | [#30809](https://github.com/sgl-project/sglang/issues/30809) `[Feature] Investigate CUTLASS 4.6 dynamic Epilogue Fusions and IKET profiling` | nvidia,perf | ? | - |
| - | [#31915](https://github.com/sgl-project/sglang/issues/31915) `Tool-call parsers lose or corrupt data at streaming chunk boundaries (multiple detectors)` | risk | ? | - |
| - | [#32848](https://github.com/sgl-project/sglang/pull/32848) `[Feat] diffusion/lingbot: Support image conditioning, T2I and refinement` | infra,perf | main | - |
| - | [#33111](https://github.com/sgl-project/sglang/pull/33111) `[Feat] elastic-ep: Runtime scale-down that retires EP ranks via Mooncake deactivate_ranks` | infra,quant | main | - |
| - | [#33164](https://github.com/sgl-project/sglang/issues/33164) `[Bug] --log-requests max_length truncation is bypassed for lists: elided long lists skip per-element truncatio` | risk | ? | - |
| - | [#33355](https://github.com/sgl-project/sglang/issues/33355) `[Feature][DCP] symm_a2a backend: peer-direct A2A for MLA decode on single-node NVLink/NVSwitch` |  | ? | - |
| - | [#33388](https://github.com/sgl-project/sglang/issues/33388) `[Bug] Multimodal tensor views cause 518x pickle memory amplification` |  | ? | - |
| - | [#33397](https://github.com/sgl-project/sglang/issues/33397) `[Bug] DeepSeek-V4-Flash-0731 on 2× H200: progressive output corruption under concurrency (dsv4 + DP attention)` | nvidia,risk | ? | - |
| - | [#33577](https://github.com/sgl-project/sglang/issues/33577) `[Bug] DCP a2a backend NCCL crash at conc=64 (​unhandled cuda error​)` | bug,nvidia | ? | - |
| - | [#33642](https://github.com/sgl-project/sglang/issues/33642) `[Bug] All schedulers hang in cuModuleLoadData on first EAGLE verify (DSA attention, PD-disagg decode), watchdo` | bug | ? | - |
| - | [#33814](https://github.com/sgl-project/sglang/pull/33814) `[Fix] scheduler: Fix context-boundary max_new_tokens clipping` | bug | main | - |
| - | [#33852](https://github.com/sgl-project/sglang/issues/33852) `[RFC] Allow prefill CUDA graph bs below chunked_prefill_size under post-capture KV sizing` | nvidia | ? | - |
| - | [#34419](https://github.com/sgl-project/sglang/issues/34419) `[Bug] [Security tracking] Private advisory GHSA-8374-wrr5-7q7f has received no maintainer response` |  | ? | - |
| - | [#34448](https://github.com/sgl-project/sglang/issues/34448) `[BUG] mxfp4 + sharded_state load format silently drops expert weights (gpt-oss-20b)` | quant,risk | ? | - |
| - | [#34719](https://github.com/sgl-project/sglang/issues/34719) `[Bug] Scheduler crashes with AttributeError ('list' object has no attribute 'tolist') on mixed batches with to` | bug | ? | - |
| - | [#35014](https://github.com/sgl-project/sglang/pull/35014) `[Feat] diffusion/MAGI: Support MAGI-2-preview` | infra,perf | main | - |
| - | [#35080](https://github.com/sgl-project/sglang/issues/35080) `[Bug] Flashinfer backend is not supported on Blackwell GPUs` | nvidia | ? | - |
| - | [#35083](https://github.com/sgl-project/sglang/issues/35083) `[Bug] Reasoning parsers: text before the opening think token is routed four different ways (chunk-dependent, a` |  | ? | - |
| - | [#35562](https://github.com/sgl-project/sglang/issues/35562) `[Bug] llama3 tool-call parser silently deletes any leading JSON object from message content` | risk | ? | - |
| - | [#36429](https://github.com/sgl-project/sglang/issues/36429) `[Bug] #35061 rejects multi-node custom all-reduce v2 without expandable segments, causing ~19% Llama-4 TP8 reg` | bug,nvidia | ? | - |
| - | [#36522](https://github.com/sgl-project/sglang/issues/36522) `[RFC] KV Cache Compression API (KVTC, nvCOMP, ...)` | perf | ? | - |
| - | [#36691](https://github.com/sgl-project/sglang/pull/36691) `[Fix] function_call: Make MiniMax-M2 streaming match detect_and_parse` | bug | main | - |
| - | [#36727](https://github.com/sgl-project/sglang/pull/36727) `[Fix] diffusion: Preserve mapped component weights during low-memory offload` | bug,infra,perf | main | - |
| - | [#36797](https://github.com/sgl-project/sglang/issues/36797) `[Performance] NVFP4 KV cache regresses Qwen4Exp decode ~29% on DGX Spark (SM121) vs fp8_e4m3 — consider arch-g` | nvidia,perf,quant | ? | - |
| - | [#36830](https://github.com/sgl-project/sglang/issues/36830) `[Bug] GLM-5.3-Flash cannot use FP8 KV cache: `index_kpool > 1` excludes `flashmla_kv`, and no CUDA DSA backend` | nvidia,perf,quant | ? | - |
| - | [#36853](https://github.com/sgl-project/sglang/issues/36853) `[Bug][Diffusion] Qwen-Image native SP=4 is killed by host OOM while loading DiT on 4×48GB GPUs` | perf | ? | - |
| - | [#36889](https://github.com/sgl-project/sglang/issues/36889) `[DFLASH] Mamba state cache silently caps effective concurrency on hybrid-KDA models — 5 state slots/request, i` | perf,risk | ? | - |
| - | [#36938](https://github.com/sgl-project/sglang/issues/36938) `[Bug] Prefill input logprobs are served from the wrong request when a batch member is retracted or finished` |  | ? | - |
| - | [#37105](https://github.com/sgl-project/sglang/issues/37105) `[Bug] GLM-5.3-Flash on RTX PRO 6000 (sm_120): two DSA backend blockers after the deep_gemm NameError` |  | ? | - |
| - | [#37333](https://github.com/sgl-project/sglang/pull/37333) `[CI] [CPU] xeon: Add Nightly Test (Xeon) for large-model accuracy + performance` | infra,perf,risk | main | - |
| - | [#37348](https://github.com/sgl-project/sglang/issues/37348) `[Perf] DeepSeek-V4-Flash-0731 on 4×H800 (SM90, TP4, no EP): ~40% lower per-stream decode at conc=32; dp-attent` | nvidia,perf | ? | - |
| - | [#37393](https://github.com/sgl-project/sglang/issues/37393) `[Bug] Kimi-K3 chunked prefill submits different VocabParallelEmbedding ALLREDUCE sizes across TP ranks` |  | ? | - |
| - | [#37460](https://github.com/sgl-project/sglang/pull/37460) `[Refactor] LoRA: Rework linear and LoRA linear common part` | infra,perf | main | - |
| - | [#37712](https://github.com/sgl-project/sglang/issues/37712) `[Bug] GLM-5.3-Flash: CUDA OOM in fp8_mqa_logits during long-context prefill kills all TP ranks` | nvidia | ? | - |
| - | [#37917](https://github.com/sgl-project/sglang/pull/37917) `[Feat] diffusion: Plan component residency from calibrated warmup records (2/4)` | infra,perf | main | - |
| - | [#38002](https://github.com/sgl-project/sglang/issues/38002) `[Bug] Responses cancel endpoint accepts non-background responses` |  | ? | - |
| P1 | [#38707](https://github.com/sgl-project/sglang/issues/38707) `[Bug][ROCm] PP + DSA: HIP fault on multi-chunk prefill; failure threshold tracks --cuda-graph-backend-decode` | nvidia,rocm | ? | - |
| - | [#38800](https://github.com/sgl-project/sglang/pull/38800) `[Doc] [NPU] cookbook: add Qwen3-Next NPU deployment` |  | main | - |
| - | [#38860](https://github.com/sgl-project/sglang/pull/38860) `[Feat] [NPU] DSpark: Load the GLM-5.2 Speculators draft for static decoding on NPU` | infra,quant | main | - |
| P1 | [#39071](https://github.com/sgl-project/sglang/pull/39071) `[Perf] [AMD] qknorm: Use the fused in-place QK norm kernel on ROCm` | infra,perf,rocm | main | - |
| - | [#39096](https://github.com/sgl-project/sglang/issues/39096) `[Bug] --preferred-sampling-params is inert on /v1/chat/completions (re-report of #21816; the five get_param ke` |  | ? | - |
| - | [#39236](https://github.com/sgl-project/sglang/pull/39236) `[Perf] disaggregation: Vectorize staging gather/scatter for aligned KV buffers` | infra,perf | main | - |
| - | [#39277](https://github.com/sgl-project/sglang/issues/39277) `[Bug] b12x-vision dev-v4f-2dgx regresses DSV4 history argument encoding from #28035` |  | ? | - |
| - | [#39380](https://github.com/sgl-project/sglang/pull/39380) `[Feat] xgrammar: Support Lark grammars and bump to 0.2.9` | infra,perf,rocm | main | - |
| - | [#39402](https://github.com/sgl-project/sglang/issues/39402) `[Bug] ep_scatter_from_psum missing expert_start/num_experts args → TypeError on deepep_v2 prefill` | nvidia | ? | - |
| - | [#39515](https://github.com/sgl-project/sglang/issues/39515) `[Bug] NEXTN on B200 silently switches Qwen3.5-122B to triton when --page-size is set; forcing trtllm_mha is 2.` | nvidia,perf,risk,rocm | ? | - |
| P1 | [#39595](https://github.com/sgl-project/sglang/pull/39595) `[Feat] [AMD] linear-attn: Add FlyDSL GDN prefill backend` | infra,rocm | main | - |
| - | [#39675](https://github.com/sgl-project/sglang/issues/39675) `[Bug] Apple Metal (mps) reports no device memory capacity, so mem_fraction_static falls back to 0.95 and prefi` |  | ? | - |
| - | [#39754](https://github.com/sgl-project/sglang/pull/39754) `[Fix] embedding: Keep the trailing [SEP] on auto-truncation and accumulate MEAN pooling in fp32` | bug,infra,risk | main | - |
| - | [#39831](https://github.com/sgl-project/sglang/issues/39831) `[Bug] GLM-5.3-Flash vision silently broken on main: pinned transformers==5.12.1 lacks glm5_next, AutoProcessor` | infra,risk | ? | - |
| P0 | [#39971](https://github.com/sgl-project/sglang/issues/39971) `[KDA] Fused intra-chunk prefill path (`chunk_kda_fwd_intra(fuse_diagonal=True)`) collapses for strong per-chan` | perf | ? | - |
| - | [#40094](https://github.com/sgl-project/sglang/issues/40094) `Prefill CUDA graph reserves ~1.8 GB and starves quantized-KV long-context prefill on small cards (no auto-disa` | nvidia,quant | ? | - |
| - | [#40144](https://github.com/sgl-project/sglang/issues/40144) `[Bug] DFLASH draft layout is assumed, not validated: anchor-first checkpoints shift every position silently` | risk | ? | - |
| - | [#40156](https://github.com/sgl-project/sglang/issues/40156) `[Bug] EAGLE spec-decode: num_token_non_padded is 0 for draft batches, masking all draft topk ids to -1 and cor` | risk | ? | - |
| - | [#40232](https://github.com/sgl-project/sglang/issues/40232) `[Bug] HiCache staged write-back: the 128 KiB batch path passes registered host VAs to cudaMemcpyBatchAsync and` |  | ? | - |
| - | [#40360](https://github.com/sgl-project/sglang/issues/40360) `[Bug] Cache request finalization is tied to cache_finished_req: aborted LMCache sessions can leak` | perf | ? | - |
| - | [#40364](https://github.com/sgl-project/sglang/issues/40364) `[Bug] DP scheduler SIGQUIT terminates the DataParallelController instead of notifying the Engine` |  | ? | - |
| - | [#40393](https://github.com/sgl-project/sglang/issues/40393) `[Bug] 0.5.20: `--quantization humming` crashes at weight load — `BlockQuantScaleParameter` has no attribute `f` | bug,quant | ? | - |
| - | [#40417](https://github.com/sgl-project/sglang/issues/40417) `[Bug] humming MoE runner picks tuning config with a 4x-inflated shape under EP, and the obvious EP-aware fix r` | bug,perf | ? | - |
| - | [#40432](https://github.com/sgl-project/sglang/issues/40432) `4*5090 run nvidia/Qwen3.8-Flash-Next-NVFP4` | nvidia,quant | ? | - |
| - | [#40437](https://github.com/sgl-project/sglang/issues/40437) `[Feature][weight-cache] Support DeepSeek-V4-Flash MXFP4 IPC loading` | perf,quant | ? | - |
| - | [#40441](https://github.com/sgl-project/sglang/issues/40441) `[Feature][DeepSeek-V4.1] Decode graph width is pinned to --context-length; add a decode-phase max_seq_len` | infra | ? | - |
| - | [#40459](https://github.com/sgl-project/sglang/issues/40459) `[Bug] handle_embedding_request does not abort over-length requests before enqueuing` |  | ? | - |
| - | [#40504](https://github.com/sgl-project/sglang/issues/40504) `[Bug] Hardcoded fp32 dtypes in KDA short-convs cause 2x bandwidth waste` | perf | ? | - |
| - | [#40522](https://github.com/sgl-project/sglang/issues/40522) `[RFC] Decouple the SWA sidecar page size from the full-attention page size (DSv4, Hybrid Models)` |  | ? | - |
| - | [#40529](https://github.com/sgl-project/sglang/issues/40529) `[tracking] thinking models + stop_sequences: five related defects — content loss, misreported stop_reason, ena` |  | ? | - |
| - | [#40574](https://github.com/sgl-project/sglang/issues/40574) `[Feature][DSv4.1] Tracking: every backend's two-level candidate indexer behind CandidateIndexer` |  | ? | - |
| - | [#40623](https://github.com/sgl-project/sglang/issues/40623) `[Bug] Illegal memory access in the Triton fused-MoE kernel when `flashinfer_megamoe` is combined with EAGLE sp` | bug,nvidia,perf,quant,risk,rocm | ? | - |
| - | [#40627](https://github.com/sgl-project/sglang/issues/40627) `[Bug] launch_server hangs forever with no error when /tmp is noexec (NUMA wrapper script cannot be executed)` | bug | ? | - |
| - | [#40706](https://github.com/sgl-project/sglang/issues/40706) `[Feature] Add FP8 SSM state pool (`--mamba-ssm-dtype float8`) for GDN hybrid models` | quant | ? | - |
| - | [#40723](https://github.com/sgl-project/sglang/issues/40723) `[Bug] Leaked sgl_shm_mm_* segments fill /dev/shm -> permanent crashloop (load snapshot SIGBUS / NCCL ENOSPC) a` | bug,nvidia | ? | - |
| - | [#40728](https://github.com/sgl-project/sglang/issues/40728) `[Bug] `input_embeds` requests through `/open_session` crash the scheduler` | bug | ? | - |
| - | [#40730](https://github.com/sgl-project/sglang/issues/40730) `[Bug] PD retract rebootstrap is not pinned to the bound prefill DP rank unless the client supplied disagg_pref` | infra | ? | - |
| - | [#40735](https://github.com/sgl-project/sglang/issues/40735) `[Bug] MiniMax-M3 incorrectly routes Ascend FuseEP through the normal MoE path` | perf | ? | - |
| - | [#40739](https://github.com/sgl-project/sglang/issues/40739) `[Bug] `qwen3_coder` non-streaming parser drops visible text after a valid tool call` |  | ? | - |
| - | [#40744](https://github.com/sgl-project/sglang/issues/40744) `[Bug] DSV v4.1 Flash 2x4 H200 TP8/EP8 + DSPARK causes startup deadlock after DSpark draft weight load on dev-c` | nvidia,risk | ? | - |
| - | [#40751](https://github.com/sgl-project/sglang/issues/40751) `[Bug] Kimi-K3 EP32: severe repetition and accuracy regression with MegaMoE, not observed with DeepEP` | bug,nvidia,risk | ? | - |
| - | [#40789](https://github.com/sgl-project/sglang/issues/40789) `[Bug] /v1/responses: accepted `xhigh` reasoning effort aborts the stream inside ResponseCreatedEvent` |  | ? | - |
| - | [#40797](https://github.com/sgl-project/sglang/issues/40797) `[Bug] Sglang 0.5.17 crashing with the following stack trace` | bug | ? | - |
| - | [#40808](https://github.com/sgl-project/sglang/issues/40808) `[Bug] v0.5.19 can't decode image` |  | ? | - |
| - | [#40809](https://github.com/sgl-project/sglang/issues/40809) `[Bug] v0.5.19 tokenizer hang` | bug | ? | - |
| - | [#40817](https://github.com/sgl-project/sglang/issues/40817) `[Feature] Forward unknown tool calls by default; the parse-time drop kills agent loops` |  | ? | - |
| P0 | [#40872](https://github.com/sgl-project/sglang/pull/40872) `[Fix] [AMD] aiter: Fix NEXTN draft extend crash on the CK kernel` | bug,infra,perf,rocm | main | - |
| - | [#40901](https://github.com/sgl-project/sglang/issues/40901) `[Bug]: abort chunk re-sends the full accumulated text under --incremental-streaming-output` |  | ? | - |
| - | [#40926](https://github.com/sgl-project/sglang/issues/40926) `[Bug] HiCache + hybrid (SSM/Mamba): failed cudaHostRegister on a secondary host pool aborts the whole instance` |  | ? | - |
| - | [#40956](https://github.com/sgl-project/sglang/issues/40956) `[RFC] Some details relates to SGLang renderer item 4` |  | ? | - |
| - | [#40959](https://github.com/sgl-project/sglang/issues/40959) `[Bug] Anthropic `/v1/messages`: prior-turn thinking is spliced into content, which breaks the Qwen3.8 chat tem` |  | ? | - |
| - | [#40966](https://github.com/sgl-project/sglang/issues/40966) `[Bug] Gemma 4 31B (attention_k_eq_v) PEFT LoRA adapter fails to load: missing v_proj, wrong per-layer buffer d` |  | ? | - |
| - | [#40973](https://github.com/sgl-project/sglang/issues/40973) `[Bug] Large HiCache UCX startup timeout on downstream build; not reproduced on v0.5.20` | infra | ? | - |
| - | [#40995](https://github.com/sgl-project/sglang/issues/40995) `[Feature] EFA SGLang  image should work out of the box on AWS NVIDIA GPUs (NIXL & Mooncake)` | nvidia | ? | - |
| - | [#41038](https://github.com/sgl-project/sglang/issues/41038) `[Bug] Mooncake DFlash draft KV transfer fails with asymmetric P/D TP on GLM-5.3-Flash` |  | ? | - |
| - | [#41039](https://github.com/sgl-project/sglang/pull/41039) `[Fix] function_call: Release held-back Qwen 2.5 text at end of stream` | bug,infra | main | - |
| - | [#41056](https://github.com/sgl-project/sglang/pull/41056) `[Feat] [NPU] disaggregation: Support PD KV checksum` | infra | main | - |
| - | [#41070](https://github.com/sgl-project/sglang/issues/41070) `[Feature][Spec][XPU] Honor rejection sampling in EAGLE chain verification` | nvidia | ? | - |
| - | [#41077](https://github.com/sgl-project/sglang/issues/41077) `[Bug] DWDP: expert weight copy peaks at 2x local expert memory, causing OOM at startup` |  | ? | - |
| - | [#41089](https://github.com/sgl-project/sglang/issues/41089) `[Bug] /v1/responses drops the request priority` |  | ? | - |
| - | [#41124](https://github.com/sgl-project/sglang/issues/41124) `penalties use one step stale history under the overlap scheduler` | perf | ? | - |
| - | [#41129](https://github.com/sgl-project/sglang/issues/41129) `[Feature] Support configurable retention for request log files` |  | ? | - |
| - | [#41148](https://github.com/sgl-project/sglang/issues/41148) `[Feature] Incremental chat-prompt processing: stop re-tokenizing the whole history on every turn` |  | ? | - |
| - | [#41236](https://github.com/sgl-project/sglang/issues/41236) `[Bug] streaming silently loses up to 5 tokens of text when detokenizer state is evicted mid-request` | risk | ? | - |
| - | [#41244](https://github.com/sgl-project/sglang/issues/41244) `[Bug] Interrupted Mooncake trace download is reused as a complete cache` | perf | ? | - |
| - | [#41269](https://github.com/sgl-project/sglang/pull/41269) `[Fix] speculative: Prevent draft deadlock under DP attention when the DSA seed is missing` | bug,infra,risk | main | - |
| P1 | [#41299](https://github.com/sgl-project/sglang/issues/41299) `[Bug][ROCm] Qwen3.8-Flash-Next (qwen4_exp) crashes with HSAIL hardware exception 0x1016 on the first 16k prefi` | bug,rocm | ? | - |
| - | [#41315](https://github.com/sgl-project/sglang/issues/41315) `[Bug] gpt-oss detector misses tool calls that are the first message or lack <\|constrain\|>json` |  | ? | - |
| - | [#41316](https://github.com/sgl-project/sglang/issues/41316) `[Bug] Gemma4Detector returns null and exponent-notation numbers as strings` |  | ? | - |
| - | [#41317](https://github.com/sgl-project/sglang/issues/41317) `[Bug] DeepSeek V3.2/V4 DSML detector strips whitespace (e.g. trailing newline) from string="true" parameter va` |  | ? | - |
| - | [#41332](https://github.com/sgl-project/sglang/issues/41332) `Optional per-request settlement rail (HTTP 402) for metered self-hosted serving` |  | ? | - |
| - | [#41385](https://github.com/sgl-project/sglang/issues/41385) `EvalPort: portable interchange for BenchmarkResult` | bug,perf | ? | - |
| - | [#41465](https://github.com/sgl-project/sglang/issues/41465) `[Bug] Aborting a constrained request while its grammar compiles returns HTTP 400 `BadRequestError`` |  | ? | - |
| - | [#41470](https://github.com/sgl-project/sglang/issues/41470) `[Bug] A session turn with replace: true and no rid crashes the server ("dictionary changed size during iterati` | bug | ? | - |
| - | [#41471](https://github.com/sgl-project/sglang/issues/41471) `[Bug] Two concurrent requests using DisallowedTokensLogitsProcessor with different token_ids crash the server` | bug | ? | - |
| - | [#41474](https://github.com/sgl-project/sglang/issues/41474) `[Bug] `/abort_request` with a rid also aborts every request whose rid starts with it` |  | ? | - |
| - | [#42137](https://github.com/sgl-project/sglang/issues/42137) `[Bug] deepseekv31 detector (streaming): greedy name regex drops a call and attaches the next call's arguments ` |  | ? | - |
| - | [#42254](https://github.com/sgl-project/sglang/pull/42254) `[Perf] Foundry: adding the adapter of foundry to enable fast CUDA graph save/load` | infra,nvidia,perf,rocm | main | - |
| - | [#42564](https://github.com/sgl-project/sglang/issues/42564) `[Bug][ROCm] FLUX.2-dev fails on gfx1151: NVIDIA PTX inline assembly in residual_gate_add kernel` | nvidia,perf,rocm | ? | - |
| - | [#43094](https://github.com/sgl-project/sglang/issues/43094) `num_matched_prefix_tokens stays 0 for cache-agnostic policies (fcfs, lof, random, routing-key)` | perf | ? | - |
| - | [#43095](https://github.com/sgl-project/sglang/pull/43095) `[Test] scheduler: Test that the admission re-match records num_matched_prefix_tokens` | infra | main | - |
| - | [#43242](https://github.com/sgl-project/sglang/pull/43242) `[Fix] diffusion: keep TP/Ulysses head shards on the unsharded torch SDPA kernel` | bug,infra,perf | main | - |
| - | [#43279](https://github.com/sgl-project/sglang/pull/43279) `[Feat] wan2.2-s2v: Add Wan2.2-S2V-14B speech-to-video with XPU support (port of #21609)` | infra,nvidia,perf | main | - |
| - | [#43480](https://github.com/sgl-project/sglang/pull/43480) `[Perf] [AMD] DSV4.1: Fuse wo_b's GEMM with its all-reduce via mori cco on gfx950` | infra,perf,rocm | main | - |
| - | [#43523](https://github.com/sgl-project/sglang/issues/43523) `[Bug] DeepSeekV3Detector streaming drops the first tool call when two complete calls arrive in one increment` |  | ? | - |
| - | [#43540](https://github.com/sgl-project/sglang/issues/43540) `[Bug] OTEL to Perfetto converter rejects whitespace-prefixed arrays and SMG spans` |  | ? | - |
| - | [#43544](https://github.com/sgl-project/sglang/pull/43544) `[Fix] function_call: Match the first buffered call in DeepSeek V3/V3.1 streaming` | bug | main | - |
| - | [#43820](https://github.com/sgl-project/sglang/issues/43820) `[RFC] Prefill sequence parallelism with replicated MoE for small-TP long-prompt prefill (Qwen3.5 MoE)` |  | ? | - |
| - | [#44015](https://github.com/sgl-project/sglang/pull/44015) `[Fix] pd: Size decode Mamba spec-state scratch by running batch, not decode extra slots` | bug,infra,rocm | main | - |
| - | [#44025](https://github.com/sgl-project/sglang/issues/44025) `[Bug][NPU] GPT-OSS FIA sink attention uses incompatible prefill and eager decode paths` |  | ? | - |
| - | [#44194](https://github.com/sgl-project/sglang/pull/44194) `[Fix] deterministic: Keep the GDN output tile fixed for varlen prefill` | bug,infra,perf | main | - |
| - | [#44265](https://github.com/sgl-project/sglang/pull/44265) `[Feat] [AMD] dsv4: Dispatch Mega-mHC prefill to aiter on gfx950` | infra,rocm | main | - |
| - | [#44320](https://github.com/sgl-project/sglang/pull/44320) `[Perf] [NPU] dcp: DSA extend gathers the prefix KV when that moves fewer bytes` | infra,perf | main | - |
| P0 | [#44415](https://github.com/sgl-project/sglang/pull/44415) `[Fix] [AMD] GLM-5.3-Flash: Keep the MoE correction bias fp32` | bug,infra,rocm | main | - |
| - | [#44651](https://github.com/sgl-project/sglang/pull/44651) `[CI] diffusion: replace FLUX.1/2 nightlies and add FLUX.3 TP2 e2e` | infra,perf | main | - |
| - | [#45077](https://github.com/sgl-project/sglang/issues/45077) `[Bug] Unbounded compiled-grammar cache in BaseGrammarBackend leaks host memory with per-request JSON schemas` | perf | ? | - |
| - | [#45087](https://github.com/sgl-project/sglang/pull/45087) `[Fix] constrained: bound the compiled-grammar cache by host memory (LRU) to stop RSS growth with per-request s` | bug,infra,perf | main | - |
| P1 | [#45196](https://github.com/sgl-project/sglang/pull/45196) `[Perf] [AMD] Qwen3.8: Serve QSA decode with AITER's fused FlyDSL sparse decode on gfx950` | infra,perf,rocm | main | - |
| - | [#45569](https://github.com/sgl-project/sglang/issues/45569) `[Feature] Support symmetric static compressed-tensors W8A8 on Ascend` | quant | ? | - |
| - | [#45808](https://github.com/sgl-project/sglang/pull/45808) `[Refactor] router: align Generate forwarding with the rust server API` | infra | main | - |
| - | [#45894](https://github.com/sgl-project/sglang/pull/45894) `[Feat] sampling: Add per-request SynthID Text watermarking` | infra,perf | main | - |
| - | [#46013](https://github.com/sgl-project/sglang/pull/46013) `[CI] [NPU] Dsv4-Flash: Turn off speculative inference and enable mixChunk` | infra | main | - |
| - | [#46177](https://github.com/sgl-project/sglang/pull/46177) `[Fix] jit: Fix permanent cache misses behind a symlinked cache dir` | bug,infra,perf | main | - |
| - | [#46203](https://github.com/sgl-project/sglang/issues/46203) `[Bug]  Xid 13 "CTA Not Present" in HiCache kvcacheio transfer kernels on Blackwell (B200) — 7 crashes across 4` | bug,nvidia,perf | ? | - |
| - | [#46210](https://github.com/sgl-project/sglang/pull/46210) `[Feat] [NVIDIA] megakernels: DSA / MLA binding view, EAGLE draft capture checks, early draft embedding sharing` | infra,nvidia,perf | main | - |
| - | [#46248](https://github.com/sgl-project/sglang/pull/46248) `[Feat] hicache: Add unified Engram store and support Qwen4-Exp` | infra | main | - |
| - | [#46460](https://github.com/sgl-project/sglang/pull/46460) `[Feat] pd: Extract MooncakeTransport behind a common Transport interface` | infra | main | - |
| P1 | [#46540](https://github.com/sgl-project/sglang/pull/46540) `[Fix] hicache: Move NIXL pages that are not whole O_DIRECT blocks` | bug,infra | main | - |
| - | [#46559](https://github.com/sgl-project/sglang/pull/46559) `[Fix] [CPU] Fix: Qwen3.5-35B-A3B-GPTQ-Int4 quantization rule failure and accuracy degradation` | bug,infra,perf,quant,risk | main | - |
| - | [#46633](https://github.com/sgl-project/sglang/pull/46633) `[Perf] [NVIDIA] gdn: Make ReplaySSM verify pipeline stages configurable` | nvidia,perf | main | - |
| - | [#46661](https://github.com/sgl-project/sglang/issues/46661) `[Bug] InternlmDetector drops every streamed tool call after the first` |  | ? | - |
| - | [#46752](https://github.com/sgl-project/sglang/issues/46752) `[Bug] DSPARK/DFLASH speculative decoding silently ignores repetition_penalty / frequency_penalty / presence_pe` | risk | ? | - |
| - | [#46783](https://github.com/sgl-project/sglang/pull/46783) `[Test] tests: Fix tests broken by recent refactors and pytest helper collection` | bug,infra,nvidia,quant | main | - |
| - | [#46784](https://github.com/sgl-project/sglang/pull/46784) `[Perf] speculative: Fill the DSA MTP draft's prefill KV cache without attention for all but the last token` | infra,perf | main | - |
| - | [#46872](https://github.com/sgl-project/sglang/pull/46872) `[Perf] lingbot-video-moe: compute timestep modulation once per sample` | infra,perf | main | - |
| - | [#47020](https://github.com/sgl-project/sglang/pull/47020) `[Fix] dflash: Apply request penalties under DFLASH and DSPARK` | bug,infra | main | - |
| - | [#47047](https://github.com/sgl-project/sglang/pull/47047) `[Fix] glm5_next: Gather DFlash aux hidden states for every scattered MoE all-to-all backend` | bug | main | - |
| - | [#47278](https://github.com/sgl-project/sglang/pull/47278) `[Perf] [AMD] dsa: gfx950 split-K decode plan for 64-head fp8 sparse MLA` | infra,perf,quant,rocm | main | - |
| - | [#47410](https://github.com/sgl-project/sglang/pull/47410) `[Perf] deterministic: Launch a fixed number of Triton decode blocks for large split budgets` | infra,perf,rocm | main | - |
| - | [#47462](https://github.com/sgl-project/sglang/pull/47462) `[Refactor] pd: Extract MoriTransport behind the common Transport interface` | infra | main | - |
| - | [#47576](https://github.com/sgl-project/sglang/pull/47576) `[Perf] cp: Upload zigzag CP metadata with one pinned non-blocking copy` | infra,perf | main | - |
| - | [#47578](https://github.com/sgl-project/sglang/pull/47578) `[Perf] kv-shard: Batch PageInterleave allocator pops and frees per batch` | perf | main | - |
| - | [#47610](https://github.com/sgl-project/sglang/pull/47610) `[Fix] pd: Pair MiniMax sparse state by layer id under PP` | bug,infra | main | - |
| - | [#47618](https://github.com/sgl-project/sglang/pull/47618) `[Fix] pd: Release PP prefill transfers via PP0 decision once every stage concludes` | bug,infra | main | - |
| - | [#47660](https://github.com/sgl-project/sglang/pull/47660) `[Feat] [NPU] DSV4.1: Support DeepSeek-V4.1 on Ascend A5` | infra,perf | main | - |
| - | [#47677](https://github.com/sgl-project/sglang/pull/47677) `[Perf] [NVIDIA] dspark: Stage draft DP-MoE token counts through persistent buffers` | infra,nvidia,perf | main | - |
| - | [#47824](https://github.com/sgl-project/sglang/pull/47824) `[Fix] [Intel] gemma4: Enable GPTQ INT4 inference on CPU` | bug,infra,nvidia,perf,quant | main | - |
| - | [#47840](https://github.com/sgl-project/sglang/pull/47840) `[Fix] disaggregation: fix HiSparse spec PD transfer on PP>1 prefill` | bug,infra | main | - |
| - | [#47856](https://github.com/sgl-project/sglang/pull/47856) `[Fix] [NPU] profiler: :bug: Fix patches and daemon trace parsing` | bug,infra,perf | main | - |
| - | [#47889](https://github.com/sgl-project/sglang/pull/47889) `[Perf] cosmos3: optimize Sim-Bimanual kv cache management` | infra,perf | main | - |
| - | [#47918](https://github.com/sgl-project/sglang/pull/47918) `[Fix] qwen2.5-vl: use per-frame cu_seqlens for video full attention` | bug | main | - |
| - | [#47920](https://github.com/sgl-project/sglang/pull/47920) `[Fix] qwen: Support prefill CP with whole-expert EP and optimize NIXL KV transfers` | bug,infra,perf | main | - |
| - | [#47939](https://github.com/sgl-project/sglang/pull/47939) `[Fix] attention: Restore block pointers on Triton 3.9 for FLA kernels (cherry-pick #45470)` | bug,perf,rocm | amd_march | - |
| - | [#47959](https://github.com/sgl-project/sglang/pull/47959) `[Chore] sgl-router: decouple preprocessing from app state` | infra | main | - |
| - | [#47978](https://github.com/sgl-project/sglang/pull/47978) `[Chore] sgl-router: move tokenizer prompt logic out of policies` | infra | main | - |
| - | [#48114](https://github.com/sgl-project/sglang/pull/48114) `[Fix] kv-events: Retry replay batches under backpressure` | bug,infra | main | - |
| - | [#48144](https://github.com/sgl-project/sglang/issues/48144) `[RFC] KV Cache Optimization for Cosmos3-Nano-Sim-Bimanual` | perf | ? | - |
| - | [#48154](https://github.com/sgl-project/sglang/pull/48154) `[Perf] [AMD] mla: Use the gfx950 aiter RoPE, RMSNorm and MLA KV-row paths on gfx1250` | infra,perf,rocm | main | - |
| - | [#48208](https://github.com/sgl-project/sglang/pull/48208) `[Perf] speculative: batched top logprobs when every request asks the same k` | infra,perf | main | - |
| - | [#48227](https://github.com/sgl-project/sglang/pull/48227) `[Feat] model-loader: cap the bytes the multithreaded loader keeps in flight` | infra | main | - |
| - | [#48247](https://github.com/sgl-project/sglang/pull/48247) `[Fix] http_server: skip the sglang launcher re-import in spawned uvicorn workers` | bug,infra | main | - |
| - | [#48314](https://github.com/sgl-project/sglang/pull/48314) `[Perf] [NVIDIA] fused_moe: Add H20-3e configs for GLM-5.3-Flash TP8/TP4` | infra,nvidia,perf | main | - |
| - | [#48353](https://github.com/sgl-project/sglang/pull/48353) `[Fix] [XPU] compressed-tensors: Support W8A8 int8 on XPU and quantize Whisper MLP linears.` | bug,infra,nvidia,perf,quant | main | - |
| - | [#48389](https://github.com/sgl-project/sglang/pull/48389) `[Feat] [NPU] mem-cache: support GLM DSA cache layer-split on Ascend` | infra,perf | main | - |
| - | [#48420](https://github.com/sgl-project/sglang/pull/48420) `[Feat] [NPU] kimi-k3.1: Add model support and route DSA attention path on Ascend` | infra,perf | main | - |
| - | [#48462](https://github.com/sgl-project/sglang/issues/48462) `Allow models outside sglang's architecture list to use the MLA KV cache (detect MLA from config, not architect` | perf | ? | - |
| - | [#48592](https://github.com/sgl-project/sglang/pull/48592) `[Feat] speculative: Insert bounded prompt tail on extend in NGRAMWorker` | infra | main | - |
| P0 | [#48649](https://github.com/sgl-project/sglang/pull/48649) `[Perf] [AMD] qsa: Faster decode MQA logits on ROCm (padded Q, group-strided launch)` | infra,perf,rocm | main | - |
| - | [#48678](https://github.com/sgl-project/sglang/pull/48678) `[Feat] docker: Install AWS EFA in the main image; drop the EFA image variant` | infra | main | - |
| - | [#48746](https://github.com/sgl-project/sglang/pull/48746) `[Feat] model_config: Allow external models to opt into MLA caching` | infra | main | - |
| - | [#48850](https://github.com/sgl-project/sglang/pull/48850) `[Fix] deepseek_v4: Capture decoder-tail graphs at startup, never on a step a DP rank skips` | bug,infra | main | - |
| - | [#48890](https://github.com/sgl-project/sglang/pull/48890) `[Perf] diffusion/lora: Keep base weights only while merged` | infra,perf | main | - |
| - | [#48937](https://github.com/sgl-project/sglang/pull/48937) `[Feat] sgl-router: Route DeepSeek image chats by prefix cache` | infra,perf | main | - |
| - | [#48940](https://github.com/sgl-project/sglang/pull/48940) `[Fix] sgl-router: Honor --cache-pending-prefix-consult-below under reorg routing` | bug,infra,perf | main | - |
| - | [#49214](https://github.com/sgl-project/sglang/pull/49214) `[Feat] [MLU] attention: Add GQA and MLA support` | infra,perf | main | - |
| - | [#49216](https://github.com/sgl-project/sglang/pull/49216) `[Fix] muse-spark: Honor decrypted config in architecture probe` | bug,infra | main | - |
| - | [#49347](https://github.com/sgl-project/sglang/pull/49347) `[Perf] [AMD] mla: Read the fused_qkv_a slices in place in the gfx1250 q_a / kv_a RMSNorm, one launch` | infra,perf,rocm | main | - |
| - | [#49415](https://github.com/sgl-project/sglang/pull/49415) `[Doc] blogs: Sync LMSYS SGLang blog cards` |  | main | - |
| - | [#49462](https://github.com/sgl-project/sglang/pull/49462) `[Perf] linker: Build Mooncake grouped load range metadata with numpy` | infra,perf | main | - |
| - | [#49463](https://github.com/sgl-project/sglang/pull/49463) `[Perf] linker: Resolve slot locations before the forward fence` | infra,perf | main | - |
| - | [#49464](https://github.com/sgl-project/sglang/pull/49464) `[Perf] linker: Complete landed Mooncake layer groups between submits` | infra,perf | main | - |
| - | [#49465](https://github.com/sgl-project/sglang/pull/49465) `[Perf] linker: Fill the restorable-prefix mask with one vectorized store` | infra,perf | main | - |
| - | [#49466](https://github.com/sgl-project/sglang/pull/49466) `[Perf] linker: Load DSpark draft KV with the last transfer layers` | infra,perf | main | - |
| - | [#49467](https://github.com/sgl-project/sglang/pull/49467) `[Fix] linker: Cover published prefetch KV with its request's session` | bug,infra,perf | main | - |
| - | [#49468](https://github.com/sgl-project/sglang/pull/49468) `[Perf] linker: Build every Mooncake layer group's range reads before the forward fence` | infra,perf | main | - |
| - | [#49502](https://github.com/sgl-project/sglang/pull/49502) `[Feat] [NPU] dsa: Store the DSA MLA KV cache as INT8 on Ascend A2` | infra,perf,quant | main | - |
| - | [#49535](https://github.com/sgl-project/sglang/pull/49535) `[Fix] [NVIDIA] qwen3.5: Give text-only Qwen3.5 checkpoints the Qwen3 MoE family overrides` | bug,infra,nvidia | main | - |
| - | [#49537](https://github.com/sgl-project/sglang/pull/49537) `[Feat] kv-cache: Metrics for write latency distribution from L2 to L3` | infra,perf | main | - |
| P1 | [#49554](https://github.com/sgl-project/sglang/pull/49554) `[Perf] [AMD] batch-invariant: Faster small-M launch for the segmented bf16 matmul on gfx950` | infra,perf,rocm | main | - |
| - | [#49566](https://github.com/sgl-project/sglang/pull/49566) `[Perf] [AMD] rotary_embedding: tile fused RoPE and KV write for large T on gfx1250` | infra,perf,rocm | main | - |
| - | [#49625](https://github.com/sgl-project/sglang/pull/49625) `[Feat] openai: Support DSV4.1 dynamic tools in Responses and Messages` | infra | main | - |
| - | [#49774](https://github.com/sgl-project/sglang/pull/49774) `[CI] [AMD] schedule: Run the ROCm 7.2.0 and 7.2.4 lanes on weekends only` | infra,rocm | main | - |
| - | [#49804](https://github.com/sgl-project/sglang/pull/49804) `[Fix] compressed-tensors: Treat actorder aliases like their canonical form in WNA16 MoE` | bug,infra,quant | main | - |
| - | [#49874](https://github.com/sgl-project/sglang/issues/49874) `[Feature] Accept `reasoning_content` and `join` in response templates` |  | ? | - |
| - | [#49885](https://github.com/sgl-project/sglang/pull/49885) `[Fix] parser: Accept reasoning_content and empty join in response templates` | bug,infra | main | - |
| - | [#49982](https://github.com/sgl-project/sglang/pull/49982) `[Fix] openai: Decide byte-level BPE from a fast tokenizer's declared decoder` | bug,infra | main | - |
| - | [#49995](https://github.com/sgl-project/sglang/pull/49995) `[Refactor] [NPU] operators: Migrate sgl-kernel-npu calls to public operators entry points` | infra,perf | main | - |
| - | [#50021](https://github.com/sgl-project/sglang/pull/50021) `[Fix] nemotron: Apply the NemotronH defaults to Nemotron 3 Nano Omni` | bug,infra | main | - |
| - | [#50043](https://github.com/sgl-project/sglang/pull/50043) `[Doc] docs: Fix indentation, spelling and formatting issues` | bug,quant | main | - |
| - | [#50065](https://github.com/sgl-project/sglang/pull/50065) `[Feat] muse_spark: Support expert TP (`--ep-size 1`) for NVFP4 checkpoints` | infra,quant | main | - |
| - | [#50088](https://github.com/sgl-project/sglang/pull/50088) `[Fix] scheduler: Count the unprefilled part of a chunked request in total_tokens load` | bug,infra | main | - |
| - | [#50091](https://github.com/sgl-project/sglang/issues/50091) `[Bug] [PPU] DeepSeek-V4.1 (fp4 experts) cannot be served on T-HEAD SAIL with main` | quant | ? | - |
| - | [#50116](https://github.com/sgl-project/sglang/pull/50116) `[Fix] mem_cache: Fix explicit HND initialization` | bug,infra | main | - |
| - | [#50140](https://github.com/sgl-project/sglang/pull/50140) `[Feat] profiler: Emit the forward step span as an NVTX range` | infra | main | - |
| - | [#50150](https://github.com/sgl-project/sglang/pull/50150) `[Feat] platforms: Let OOT platforms provide breakable graph backends (3/3)` | infra,perf | main | - |
| - | [#50195](https://github.com/sgl-project/sglang/pull/50195) `[Fix] [NVIDIA] moe: keep the tuned autotune key for deferred-finalize FP4 TRT-LLM MoE calls` | bug,infra,nvidia,perf,quant | main | - |
| - | [#50205](https://github.com/sgl-project/sglang/pull/50205) `[Feat] [NPU] deepseek-v4.1: Support Ascend A3 W8A8 inference and DSpark` | infra,perf,quant | main | - |
| - | [#50242](https://github.com/sgl-project/sglang/pull/50242) `[Feat] sgl-router: Add runtime worker management API` | infra | main | - |
| - | [#50243](https://github.com/sgl-project/sglang/pull/50243) `[Feat] diffusion: Integrate FlashInfer Ulysses for Wan and MiniMax H3` | infra,nvidia,perf | main | - |
| - | [#50299](https://github.com/sgl-project/sglang/pull/50299) `[Fix] speculative: Reject unsupported DFLASH and DSpark step counts` | bug | main | - |
| - | [#50354](https://github.com/sgl-project/sglang/pull/50354) `[Feat] [AMD] tlx: Add the vendored gfx950 TLX GEMM and Muse MoE kernels on stock Triton via uTLX` | infra,perf,quant,rocm | main | - |
| P1 | [#50469](https://github.com/sgl-project/sglang/pull/50469) `[Perf] hicache: Fence write_back eviction copies on the forward stream instead of blocking the scheduler` | infra,perf | main | - |
| - | [#50546](https://github.com/sgl-project/sglang/pull/50546) `[Fix] environ: Reject invalid environment variable values` | bug,perf | main | - |
| - | [#50602](https://github.com/sgl-project/sglang/pull/50602) `[Perf] diffusion: Fuse ordered mean-square reductions in Nomas VAE` | infra,perf | main | - |
| - | [#50609](https://github.com/sgl-project/sglang/pull/50609) `[Test] function_call: Test streamed tool calls across chunk boundaries for every parser` |  | main | - |
| - | [#50613](https://github.com/sgl-project/sglang/pull/50613) `[Feat] gigachat4: Add GigaChat 4 support` | infra,perf | main | - |
| - | [#50615](https://github.com/sgl-project/sglang/pull/50615) `[Fix] function_call: Process every complete tool call in a streamed chunk` | bug | main | - |
| - | [#50622](https://github.com/sgl-project/sglang/pull/50622) `[Perf] QSA: build the extend row map from the host lengths instead of reading its size back` | infra,perf | main | - |
| P1 | [#50635](https://github.com/sgl-project/sglang/pull/50635) `[Fix] linker: Wait for external linker loads before breakable replays that capture KDA state reads` | bug,infra | main | - |
| - | [#50639](https://github.com/sgl-project/sglang/pull/50639) `[Fix] diffusion: Align Krea-2 request sizes to the 16-pixel patch grid` | bug,infra,perf | main | - |
| - | [#50643](https://github.com/sgl-project/sglang/pull/50643) `[Feat] sgl-router: Reject gateway-only flags with their replacement` |  | main | - |
| - | [#50684](https://github.com/sgl-project/sglang/pull/50684) `[Feat] [NVIDIA] cuda-graph: Prefill CUDA graphs for FlashInfer CuTe DSL MoE and MegaMoE` | infra,nvidia | main | - |
| - | [#50685](https://github.com/sgl-project/sglang/pull/50685) `[Perf] [AMD] muse-spark: Faster FP8 joint router/pooler GEMM for decode and verify` | infra,perf,quant,rocm | main | - |
| - | [#50691](https://github.com/sgl-project/sglang/pull/50691) `[Feat] [NPU] moe: Add MegaMoE fused_op support for prefill and decode` | infra,perf | main | - |
| - | [#50709](https://github.com/sgl-project/sglang/pull/50709) `[Fix] io_struct: Reject list RIDs for single requests` | bug | main | - |
| - | [#50753](https://github.com/sgl-project/sglang/pull/50753) `[Test] openai: Check malformed requests to /generate and OpenAI routes get a 4xx` |  | main | - |
| P1 | [#50779](https://github.com/sgl-project/sglang/pull/50779) `[Fix] [AMD] moe/topk: stop AITER rejecting apply_routed_scaling_factor_on_output` | bug,infra,rocm | main | - |
| - | [#50803](https://github.com/sgl-project/sglang/pull/50803) `[Refactor] srt: Fix silent failures and prune dead code in the runtime core (1/4)` | bug,infra,nvidia,perf,risk | main | - |
| - | [#50804](https://github.com/sgl-project/sglang/pull/50804) `[Refactor] models: Fix silent failures and prune dead code in srt models and layers (2/4)` | bug,infra,nvidia,quant,risk,rocm | main | - |
| - | [#50806](https://github.com/sgl-project/sglang/pull/50806) `[Refactor] diffusion: Fix silent failures and prune dead code in multimodal_gen (4/4)` | bug,infra,perf,quant,risk | main | - |
| - | [#50809](https://github.com/sgl-project/sglang/issues/50809) `[Feature] Support multi-label classification in /v1/classify` |  | ? | - |
| - | [#50817](https://github.com/sgl-project/sglang/pull/50817) `[Fix] srt: Check IPv6 availability for default NCCL ports` | bug,infra,nvidia | main | - |
| - | [#50819](https://github.com/sgl-project/sglang/pull/50819) `[Test] rust-server: Verify disconnect aborts an admitted unary prefill` | infra | main | - |
| - | [#50823](https://github.com/sgl-project/sglang/pull/50823) `[Feat] xpu: Consolidate simple XPU enablements` | infra,nvidia,perf,quant | main | - |
| - | [#50841](https://github.com/sgl-project/sglang/pull/50841) `[Fix] hicache: Keep device-only Mamba checkpoints through write-back eviction` | bug,infra,perf | main | - |
| - | [#50846](https://github.com/sgl-project/sglang/pull/50846) `[Perf] rust-server: Derive a multimodal item's identity from one BLAKE3 digest of its feature` | infra,perf | main | - |
| - | [#50859](https://github.com/sgl-project/sglang/pull/50859) `[Fix] tokenizer: Return sampling masks on requests aborted from the waiting queue` | bug,infra | main | - |
| - | [#50864](https://github.com/sgl-project/sglang/pull/50864) `[Feat] bench: Spread a one-batch benchmark batch over per-DP-rank listeners` | infra,perf | main | - |
| P0 | [#50886](https://github.com/sgl-project/sglang/pull/50886) `[CI] [AMD] QSA: Fit MQA prefill kernels in gfx942 shared memory` | infra,perf,rocm | main | - |
| - | [#50897](https://github.com/sgl-project/sglang/pull/50897) `[Refactor] rust-server: Keep only the test-support helpers that need crate internals` | infra | main | - |
| - | [#50901](https://github.com/sgl-project/sglang/pull/50901) `[Perf] tokenizer_manager: Drop the prompt token list once a single request is dispatched` | infra,perf | main | - |
| - | [#50906](https://github.com/sgl-project/sglang/pull/50906) `[Feat] glm5_next: Support LayerNorm sequence parallelism` | infra | main | - |
| - | [#50928](https://github.com/sgl-project/sglang/pull/50928) `[Perf] [NVIDIA] fused_moe: Add H20-3e Triton 3.8.0 config for E=257,N=256, tuned with real routing` | nvidia,perf,rocm | main | - |
| - | [#50929](https://github.com/sgl-project/sglang/pull/50929) `[Fix] dsa: Make metadata kernel batch size a runtime arg to avoid per-bs Triton recompiles` | bug,infra,perf,rocm | main | - |
| - | [#50931](https://github.com/sgl-project/sglang/pull/50931) `[Fix] [CI] diffusion: Repair cached subfolders and CI recovery` | bug,infra,perf,quant | main | - |
| - | [#50954](https://github.com/sgl-project/sglang/pull/50954) `[Perf] mem_cache: Let the per-path Mamba state cap count host copies` | infra,perf | main | - |
| - | [#50955](https://github.com/sgl-project/sglang/pull/50955) `[Fix] scheduler: Hold a capped chunk's unfinished rest in the prefill budget` | bug,infra | main | - |
| - | [#50962](https://github.com/sgl-project/sglang/pull/50962) `[Fix] hicache: Fail storage attach when the native hash extension cannot build` | bug,infra | main | - |
| - | [#50968](https://github.com/sgl-project/sglang/pull/50968) `[Feat] [NPU] DSA-TAIL: Support PD-transfer and decode-retraction` | infra,perf | main | - |
| - | [#50979](https://github.com/sgl-project/sglang/pull/50979) `[Perf] diffusion: Avoid boolean indexing in placeholder validation` | infra,perf | main | - |
| - | [#51017](https://github.com/sgl-project/sglang/pull/51017) `[Fix] [NPU] dsa: Preserve global DSA top-k for MTP seed export` | bug,infra | main | - |
| - | [#51079](https://github.com/sgl-project/sglang/pull/51079) `[Fix] [AMD] unquant: Keep CPU inputs off the AITER GEMM path` | bug,infra,quant,rocm | main | - |
| - | [#51088](https://github.com/sgl-project/sglang/pull/51088) `[Feat] hicache: Forward request-scoped KV hints to storage backends` | infra,perf | main | - |
| - | [#51098](https://github.com/sgl-project/sglang/issues/51098) `[Bug] `w8a8_block_fp8_matmul_triton`: row offset wraps for inputs with >= 2^31 elements` | quant | ? | - |
| - | [#51099](https://github.com/sgl-project/sglang/issues/51099) `[Bug] `chunked_sgmv_lora_shrink_forward` / `chunked_sgmv_lora_expand_forward`: token row offset wraps for >= 2` |  | ? | - |
| - | [#51103](https://github.com/sgl-project/sglang/issues/51103) `[Bug] `fused_moe_router_shim`: softcapped router weights are NaN for large finite logits` | bug,perf,risk | ? | - |
| - | [#51104](https://github.com/sgl-project/sglang/issues/51104) `[Bug] `per_token_quant_int8`: row offset wraps for inputs with >= 2^31 elements` | quant | ? | - |
| - | [#51106](https://github.com/sgl-project/sglang/issues/51106) `[Bug] `fused_hc_head`: wrong result when `hc_mult` is not a power of 2` | perf | ? | - |
| - | [#51110](https://github.com/sgl-project/sglang/issues/51110) `[Bug] Mamba2 target verify with `--speculative-adaptive` writes intermediate SSM states with the wrong row str` |  | ? | - |
| - | [#51129](https://github.com/sgl-project/sglang/pull/51129) `[Fix] [NPU] eplb: Support packed NZ expert dtype views` | bug,infra | main | - |
| - | [#51138](https://github.com/sgl-project/sglang/pull/51138) `[Fix] moe/router: Keep softcapped router weights finite for large logits` | bug,infra,perf | main | - |
| - | [#51143](https://github.com/sgl-project/sglang/pull/51143) `[Fix] compressed-tensors: Run W4A16 MoE experts with a GELU activation (Gemma 4)` | bug,infra,nvidia,quant | main | - |
| P1 | [#51148](https://github.com/sgl-project/sglang/pull/51148) `[Fix] gemm: Use int64 row offsets in block-scaled FP8/INT8 matmuls` | bug,infra,perf,quant | main | - |
| - | [#51164](https://github.com/sgl-project/sglang/pull/51164) `[Fix] mamba: Use the intermediate state buffer stride during Triton verify` | bug,infra,perf,rocm | main | - |
| - | [#51165](https://github.com/sgl-project/sglang/pull/51165) `[Feat] scheduler: Report where an ignore_eos request's first stop token would have ended it` | infra | main | - |
| - | [#51169](https://github.com/sgl-project/sglang/pull/51169) `[Fix] scheduler: Emit scheduler status while idle` | bug,infra,rocm | main | - |
| - | [#51170](https://github.com/sgl-project/sglang/pull/51170) `[Refactor] [AMD] mxfp8-moe: Remove redundant output zero-fill` | infra,perf,quant,rocm | main | - |
| - | [#51184](https://github.com/sgl-project/sglang/issues/51184) `[Bug] CUDA graph replay returns degenerate output (all token id 0) on sm_120 with NVFP4 + tilelang DSA + Mamba` | nvidia,quant | ? | - |
| - | [#51185](https://github.com/sgl-project/sglang/pull/51185) `[Feat] [NPU] glm5: Add interleaved prefill CP for GLM-5.3-Flash` | infra | main | - |
| - | [#51187](https://github.com/sgl-project/sglang/pull/51187) `[Fix] diffusion: Rebuild the Qwen2.5-VL vision RoPE table on the GPU so Qwen-Image-Edit gives the same image w` | bug,infra,perf | main | - |
| - | [#51189](https://github.com/sgl-project/sglang/pull/51189) `[Fix] diffusion: Exit the worker after a fatal error in a grouped sequential request` | bug,infra,perf | main | - |
| - | [#51196](https://github.com/sgl-project/sglang/pull/51196) `[Fix] kernels/quantization: Use int64 row offsets in the per-token int8 quant kernel` | bug,infra,perf,quant | main | - |
| - | [#51199](https://github.com/sgl-project/sglang/pull/51199) `[Fix] kernels/lora: Use int64 token row offsets in the csgmv shrink and expand kernels` | bug,infra,perf | main | - |
| - | [#51210](https://github.com/sgl-project/sglang/pull/51210) `[Fix] kernels/layernorm: Mask the padded hc stream in fused_hc_head` | bug,infra,perf | main | - |
| - | [#51220](https://github.com/sgl-project/sglang/pull/51220) `[Perf] [H20] fp8-gemm: Take the swapAB kernel for small-M block FP8 GEMM on H20` | infra,perf,quant | main | - |
| - | [#51221](https://github.com/sgl-project/sglang/pull/51221) `[Fix] [AMD] aiter: Read the KV layout of the pool wrapped by HybridLinearKVPool` | bug,infra,rocm | main | - |
| - | [#51234](https://github.com/sgl-project/sglang/pull/51234) `[Feat] pd: Transfer NVFP4 page-row KV between different attention TP sizes` | infra,nvidia,quant,rocm | main | - |
| - | [#51237](https://github.com/sgl-project/sglang/pull/51237) `[Fix] weight_update: Rebuild each CUDA-IPC tensor once for the target and draft runners` | bug,infra,nvidia | main | - |
| - | [#51238](https://github.com/sgl-project/sglang/pull/51238) `[CI] [Intel] ci/xpu: Use per-job container names so XPU runners can share a host` | infra,nvidia | main | - |
| - | [#51251](https://github.com/sgl-project/sglang/pull/51251) `[CI] [Intel] ci/xpu: Run PR Test (XPU) every 6 hours with auto-bisect` | infra,nvidia | main | - |
| - | [#51252](https://github.com/sgl-project/sglang/pull/51252) `[Refactor] hisparse: Route every allocator free through one path that releases the HiSparse mapping` | infra | main | - |
| - | [#51254](https://github.com/sgl-project/sglang/pull/51254) `[Fix] hicache: Clear storage existence beliefs when a new backend is attached` | bug,infra,perf | main | - |
| - | [#51256](https://github.com/sgl-project/sglang/pull/51256) `[Fix] mem_cache: Carry pending request-row resets across static KV storage swaps` | bug,infra | main | - |
| - | [#51257](https://github.com/sgl-project/sglang/pull/51257) `[Fix] scheduler: Admit a chunked ignore-eos streaming-session turn after its prefix` | bug,infra | main | - |
| - | [#51258](https://github.com/sgl-project/sglang/pull/51258) `[Chore] ci: Grant AndyDai-nv CI permissions` | infra | main | - |
| - | [#51260](https://github.com/sgl-project/sglang/pull/51260) `[Fix] diffusion: Do not report ready when a worker dies during warmup` | bug,infra,perf,quant,rocm | main | - |
| - | [#51279](https://github.com/sgl-project/sglang/pull/51279) `[Perf] paged-experts: pre-copy the next layer's predicted experts beside compute` | infra,perf | main | - |
| - | [#51305](https://github.com/sgl-project/sglang/pull/51305) `[Fix] mem_cache: Set FP4 default in page-sharded DSA test mock` | bug,infra,quant | main | - |
| - | [#51312](https://github.com/sgl-project/sglang/pull/51312) `[Fix] model_loader: Split checkpoint prefetch among each node's own ranks` | bug,infra | main | - |
| - | [#51338](https://github.com/sgl-project/sglang/pull/51338) `[Feat] classify: Support independent multi-label probabilities` |  | main | - |
| - | [#51343](https://github.com/sgl-project/sglang/pull/51343) `[Perf] disaggregation: Copy received aux data with one memcpy instead of a per-byte ctypes slice` | perf | main | - |
| - | [#51345](https://github.com/sgl-project/sglang/pull/51345) `[Perf] eplb: Vectorize the greedy loop of balanced_packing over layers` | perf | main | - |
| - | [#51346](https://github.com/sgl-project/sglang/pull/51346) `[Perf] eplb: Compute the dispatch map's first match with scatters instead of a loop over replica slots` | perf | main | - |
| - | [#51348](https://github.com/sgl-project/sglang/pull/51348) `[Perf] [NVIDIA] deep_select: Opt-in multi-wave cluster top-k for long-tailed rows` | nvidia,perf | main | - |
| - | [#51351](https://github.com/sgl-project/sglang/pull/51351) `[Perf] scheduler: Add SGLANG_DISABLE_THP to turn off transparent huge pages` | perf | main | - |
| - | [#51363](https://github.com/sgl-project/sglang/pull/51363) `[Perf] sampling: keep the fast top-p/top-k renorm under attention DP` | infra,perf,rocm | main | - |
| - | [#51366](https://github.com/sgl-project/sglang/pull/51366) `[Refactor] [AMD] kimi-k3: Keep Kimi-K3.1's gfx950 modules off the shared import paths` | infra,rocm | main | - |
| - | [#51398](https://github.com/sgl-project/sglang/pull/51398) `[Fix] scheduler: Handle repeated and retried memory release and resume requests` | bug,infra | main | - |
| - | [#51416](https://github.com/sgl-project/sglang/pull/51416) `[Feat] mooncake: Add opt-in EGM-backed Mooncake Store pool over NVLink` | infra | main | - |
| - | [#51424](https://github.com/sgl-project/sglang/pull/51424) `[CI] [NPU] workflow: Re-enable PR trigger and rerun only the failed nightly jobs` | infra | main | - |
| - | [#51425](https://github.com/sgl-project/sglang/pull/51425) `[Fix] diffusion: Map Wan2.1 I2V image-branch LoRA keys (k_img/v_img)` | bug,infra,perf | main | - |
| - | [#51451](https://github.com/sgl-project/sglang/pull/51451) `[Fix] diffusion: Load diffusers-format LoRAs saved with a transformer. prefix` | bug,infra,perf | main | - |
| - | [#51459](https://github.com/sgl-project/sglang/pull/51459) `[Feat] [CPU] quantization: Add per-token FP8 quantization with AVX10.2 runtime dispatch` | infra,perf,quant | main | - |
| P0 | [#51463](https://github.com/sgl-project/sglang/pull/51463) `[Fix] [AMD] fp8-moe: Mark the AITER-shuffled per-tensor FP8 MoE weights is_shuffled` | bug,quant,rocm | main | - |
| - | [#51464](https://github.com/sgl-project/sglang/pull/51464) `[Fix] diffusion/zimage: Run n > 1 outputs one by one` | bug,infra,perf | main | - |
| - | [#51478](https://github.com/sgl-project/sglang/issues/51478) `[Bug] dsv41: MegaGate row masks are stale in decoder replay-tail CUDA graphs, so short prompts drift` | nvidia | ? | - |
| - | [#51479](https://github.com/sgl-project/sglang/pull/51479) `[Fix] dsv41: Build MegaGate row masks inside the decoder replay-tail graph capture` | bug,infra | main | - |
| - | [#51481](https://github.com/sgl-project/sglang/pull/51481) `[Fix] scheduler/pp: Bound dynamic chunk profiling by free KV capacity` | bug,infra | main | - |
| - | [#51484](https://github.com/sgl-project/sglang/pull/51484) `[Doc] diffusion/wan2.2: Load the high/low-noise LoRA files per expert in the cookbook example` | infra,perf | main | - |
| - | [#51494](https://github.com/sgl-project/sglang/pull/51494) `[Fix] diffusion: Compute fp16 LoRA deltas in the activations' dtype` | bug,infra,perf | main | - |
| - | [#51498](https://github.com/sgl-project/sglang/pull/51498) `[Fix] paged-experts: Cap auto K at the disk tier plan kernel limit` | bug,infra,perf | main | - |
| - | [#51505](https://github.com/sgl-project/sglang/pull/51505) `[Fix] diffusion/wan-ti2v: Build the first-frame mask per sample so n > 1 works` | bug,infra,perf | main | - |
| - | [#51506](https://github.com/sgl-project/sglang/pull/51506) `[Perf] HiSparse: optimize the swap in copy kerne` | infra,perf | main | - |
| - | [#51512](https://github.com/sgl-project/sglang/pull/51512) `[Feat] flashinfer-autotune: Persist single-rank tactics in FlashInfer's managed v2 store` | infra,nvidia,perf | main | - |
| - | [#51514](https://github.com/sgl-project/sglang/pull/51514) `[CI] [AMD] ci: Follow #48617 on AMD, drop the nondeterministic job, and lint AMD nightly flags` | infra,rocm | main | - |
| - | [#51519](https://github.com/sgl-project/sglang/pull/51519) `[Fix] encoder: Abort waiting requests before draining embeddings in the same tick` | bug,infra | main | - |
| - | [#51520](https://github.com/sgl-project/sglang/pull/51520) `[Feat] kimi-k3: Support --enable-layernorm-sp for sequence-parallel prefill` |  | main | - |
| - | [#51523](https://github.com/sgl-project/sglang/pull/51523) `[CI] [AMD] ci: Run 73 more CUDA per-PR tests on AMD in their CUDA tiers` | infra,nvidia,quant,rocm | main | - |
| - | [#51524](https://github.com/sgl-project/sglang/pull/51524) `[CI] [AMD] ci: Run 122 more kernel tests per PR on AMD, as CUDA does` | infra,nvidia,perf,quant,rocm | main | - |
| P1 | [#51525](https://github.com/sgl-project/sglang/pull/51525) `[Fix] [AMD] nixl: Bind AITER's HIP runtime before UCX hooks dlopen` | bug,rocm | main | - |
| - | [#51536](https://github.com/sgl-project/sglang/pull/51536) `[CI] [NPU] chore: Bump SGLang kernel NPU tag to 2026.11.0.post10` | infra,perf | main | - |
| - | [#51552](https://github.com/sgl-project/sglang/pull/51552) `[Test] inkling2: Add a GB300 DSPARK e2e test` | nvidia | main | - |
| - | [#51562](https://github.com/sgl-project/sglang/pull/51562) `[Perf] diffusion/flux3: Replay the text encoder's forward as a CUDA graph` | infra,nvidia,perf | main | - |
| - | [#51563](https://github.com/sgl-project/sglang/pull/51563) `[Refactor] diffusion/cosmos3: Decode on the main CFG rank only, like the generic stage` | infra,perf | main | - |
| - | [#51592](https://github.com/sgl-project/sglang/pull/51592) `[Fix] function_call: Use call order for Gemma4 streaming tool indices` | bug,infra | main | - |
| - | [#51594](https://github.com/sgl-project/sglang/pull/51594) `[CI] diffusion: Give h100-computable-d its own denoise references` | infra,nvidia,perf | main | - |
| - | [#51595](https://github.com/sgl-project/sglang/pull/51595) `[Perf] inkling2: MegaMoE input for this rank's tokens only` | infra,perf | main | - |
| - | [#51598](https://github.com/sgl-project/sglang/pull/51598) `[Fix] diffusion: Stop the worker profiler even if the HTTP profiler fails` | bug,infra,perf | main | - |
| - | [#51609](https://github.com/sgl-project/sglang/pull/51609) `[CI] docker: Publish a CUDA CI job container image to lmsysorg/sglang-ci` | infra,nvidia | main | - |
| - | [#51611](https://github.com/sgl-project/sglang/pull/51611) `[Fix] diffusion: Keep FA4 for Blackwell sub-tile attention in the eager breaks of a graph replay` | bug,infra,nvidia,perf | main | - |
| - | [#51613](https://github.com/sgl-project/sglang/issues/51613) `[Bug] Gemma 4 vision pooling mixes padding into image tokens and overflows in FP16` | risk | ? | - |
| - | [#51614](https://github.com/sgl-project/sglang/issues/51614) `[Bug] Gemma 4 non-streaming tool calls discard subsequent assistant text` |  | ? | - |
| - | [#51615](https://github.com/sgl-project/sglang/pull/51615) `[Fix] gemma4: Exclude padding and preserve range during vision pooling` | bug,infra | main | - |
| - | [#51616](https://github.com/sgl-project/sglang/pull/51616) `[Fix] function_call: Preserve text between and after Gemma 4 tool calls` | bug,infra | main | - |
| - | [#51620](https://github.com/sgl-project/sglang/pull/51620) `[Fix] diffusion: Fall back from K/V-gather for a cross-attention key mask` | bug,infra,perf | main | - |
| - | [#51624](https://github.com/sgl-project/sglang/pull/51624) `[CI] kernels: Widen the Marlin MoE GEMV-vs-GEMM bound to 1e-2` | infra,perf,quant | main | - |
| - | [#51627](https://github.com/sgl-project/sglang/issues/51627) `[Bug] fused_moe_triton tuner: NemotronH is tuned with a gated SiLU shape, but its MoE is non-gated relu2` | perf | ? | - |
| - | [#51631](https://github.com/sgl-project/sglang/pull/51631) `[Perf] [AMD] carv2: SPX-specific gfx1250 table for TP2/TP4` | infra,perf,rocm | main | - |
| - | [#51632](https://github.com/sgl-project/sglang/pull/51632) `[Fix] moe/tuning: Tune NemotronH's non-gated relu2 MoE with its real shape` | bug,infra,perf | main | - |
| - | [#51637](https://github.com/sgl-project/sglang/pull/51637) `[Fix] sgl-router: match the engine's Responses summary events, argument coercion, and error type` | bug,infra | main | - |
| - | [#51641](https://github.com/sgl-project/sglang/pull/51641) `[Fix] scheduler: Fix control requests under PP and local control broadcast` | bug,infra | main | - |
| - | [#51646](https://github.com/sgl-project/sglang/pull/51646) `[Feat] kernels: Hy4-Flash IndexPool, Engram and fused iHC post-pre kernels` | perf | main | - |
| - | [#51648](https://github.com/sgl-project/sglang/pull/51648) `[Test] diffusion: Put the real-checkpoint H3 TP check with manual tests` | infra,perf | main | - |
| - | [#51649](https://github.com/sgl-project/sglang/pull/51649) `[Doc] diffusion: Distinguish plain and pipelined Ulysses transports` | infra,perf | main | - |
| - | [#51652](https://github.com/sgl-project/sglang/pull/51652) `[Doc] diffusion: Clarify FLUX.3 conditioning cache and VAE settings` | infra,perf | main | - |
| - | [#51656](https://github.com/sgl-project/sglang/pull/51656) `[Perf] kimi-k3: Multicast collectives for LayerNorm sequence-parallel prefill` | perf | main | - |
| - | [#51661](https://github.com/sgl-project/sglang/pull/51661) `[Fix] weight-update: Keep fused-pair halves across chunked weight-update calls` | bug,infra,perf | main | - |
| - | [#51662](https://github.com/sgl-project/sglang/pull/51662) `[Test] sgl-router: Run the e2e suite on 4-gpu-h100 with a PD dp-aware 2P+2D test` | infra,nvidia | main | - |
| P1 | [#51666](https://github.com/sgl-project/sglang/pull/51666) `[Fix] [AMD] kimi-k3: Drop the bundled TreeCore and its build-mode default` | bug,infra,rocm | main | - |
| - | [#51668](https://github.com/sgl-project/sglang/pull/51668) `[Feat] models: Hunyuan-4-Flash text model` |  | main | - |
| - | [#51670](https://github.com/sgl-project/sglang/pull/51670) `[Fix] linker: Read linker load-back from storage hits in the linker e2e tests` | bug,perf | main | - |
| - | [#51671](https://github.com/sgl-project/sglang/pull/51671) `[Fix] sgl-router: Count a media tie-break once, at the worker level` | bug,infra | main | - |
| - | [#51676](https://github.com/sgl-project/sglang/pull/51676) `[Refactor] spec/dflash: Take the megakernel out of the DFLASH worker behind a guarded runtime binding` | infra,perf | main | - |
| - | [#51686](https://github.com/sgl-project/sglang/pull/51686) `[Test] sgl-router: Flush caches before the PD dp-aware spread test` | infra | main | - |
| - | [#51688](https://github.com/sgl-project/sglang/pull/51688) `[Perf] beam: Use the tiny FP32 router GEMM for NVFP4 checkpoints` | perf,quant | main | - |
| - | [#51691](https://github.com/sgl-project/sglang/pull/51691) `[Doc] cookbook: Add Hy4` |  | main | - |
| - | [#51700](https://github.com/sgl-project/sglang/pull/51700) `[Doc] cookbook: Align Hy4 installation with the Docker guide` | infra | main | - |
| - | [#51701](https://github.com/sgl-project/sglang/issues/51701) `[Bug] Unvalidated URLs in multimodal_gen /v1/videos (video_path, input_reference/image_path, control_path) lea` |  | ? | - |
| - | [#51702](https://github.com/sgl-project/sglang/pull/51702) `[Fix] humming: Fix MoE finalize grid overflow` | bug,infra,perf,risk | main | - |
| - | [#51707](https://github.com/sgl-project/sglang/pull/51707) `[Fix] distributed: Give the attention-TP subgroup a PyNCCL communicator under attention DP` | bug,infra | main | - |
| - | [#51711](https://github.com/sgl-project/sglang/pull/51711) `[Test] sgl-router: check DeepSeek image chats in processor_fixture_parity` |  | main | - |
| - | [#51715](https://github.com/sgl-project/sglang/pull/51715) `[CI] sgl-router: Restore the prebuilt Rust extensions before the e2e install` | infra | main | - |
| - | [#51716](https://github.com/sgl-project/sglang/issues/51716) `[Bug] Gemma 4 vision encoder inverts the valid-patch mask when pooling is skipped` |  | ? | - |
| - | [#51718](https://github.com/sgl-project/sglang/pull/51718) `[Fix] gemma4: Keep valid vision patches when pooling is skipped` | bug,infra | main | - |
| - | [#51719](https://github.com/sgl-project/sglang/pull/51719) `[Refactor] sampling: Add an algorithm-neutral watermark interface and move Gumbel behind it` | infra | main | - |
| - | [#51721](https://github.com/sgl-project/sglang/pull/51721) `[Feat] cp: Replay zigzag prefill CP breakable graph on PP stages` |  | main | - |
| - | [#51725](https://github.com/sgl-project/sglang/pull/51725) `[Feat] logprob: Add token_ids_logprob_rows, token ids per scored input position` | infra | main | - |
| - | [#51728](https://github.com/sgl-project/sglang/pull/51728) `[Feat] weight_cache: Add the load-diff format: walk, storages, values as data` | infra | main | - |
| - | [#51734](https://github.com/sgl-project/sglang/pull/51734) `[Test] multimodal_gen: Fake the platform in the MiniMax-H3 video config` | infra,perf | main | - |
| - | [#51737](https://github.com/sgl-project/sglang/pull/51737) `[Feat] diffusion: [sglang-miles] Set the SDE kernel of each extra rollout stream` | perf | sglang-miles | - |
| - | [#51747](https://github.com/sgl-project/sglang/pull/51747) `[Fix] [NPU] hicache: Drop the MemFabric giant-page flag for AICPU` | bug,infra | main | - |
| - | [#51753](https://github.com/sgl-project/sglang/pull/51753) `[Fix] diffusion/nomas: Run each requested video of a /v1/videos job as its own sample` | bug,infra,perf | main | - |
| - | [#51759](https://github.com/sgl-project/sglang/pull/51759) `[Doc] agents: Require kernel-organization before changing python/sglang/kernels` | bug,perf | main | - |
| - | [#51760](https://github.com/sgl-project/sglang/pull/51760) `[Doc] [AMD] cookbook: Muse Spark Open MI355X HiCache frees out-of-window SWA slots` | rocm | main | - |
| - | [#51763](https://github.com/sgl-project/sglang/pull/51763) `[Chore] release: Cherry-pick [CI] [AMD] QSA: Fit MQA prefill kernels in gfx942 shared memory to release/v1.0.0` | infra,perf,rocm | release/v1.0.0 | - |
| - | [#51765](https://github.com/sgl-project/sglang/pull/51765) `[CI] npu: Lower the 3.5k/1.5k GPQA concurrency to fix pinned host OOM` | bug,infra | main | - |
| - | [#51766](https://github.com/sgl-project/sglang/pull/51766) `[Chore] release: Cherry-pick [Fix] [AMD] unquant: Keep CPU inputs off the AITER GEMM path to release/v1.0.0 (#` | bug,infra,quant,rocm | release/v1.0.0 | - |
| - | [#51767](https://github.com/sgl-project/sglang/pull/51767) `[Chore] release: Cherry-pick [Fix] [AMD] fp8-moe: Mark the AITER-shuffled per-tensor FP8 MoE weights is_shuffl` | bug,infra,quant,rocm | release/v1.0.0 | - |
| - | [#51771](https://github.com/sgl-project/sglang/pull/51771) `[Chore] release: Cherry-pick [Fix] [AMD] nixl: Bind AITER's HIP runtime before UCX hooks dlopen to release/v1.` | bug,infra,rocm | release/v1.0.0 | - |
| P1 | [#51777](https://github.com/sgl-project/sglang/issues/51777) `[Bug] Gemma 4 Triton image masks make full-attention layers bidirectional` | rocm | ? | - |
| - | [#51779](https://github.com/sgl-project/sglang/pull/51779) `[Fix] speculative: Read the current DP attention field in EAGLE draft` | bug,infra | main | - |
| - | [#51780](https://github.com/sgl-project/sglang/pull/51780) `[Feat] linker: synchronize cache flushes across pipeline stages` | infra,perf | main | - |
| - | [#51783](https://github.com/sgl-project/sglang/pull/51783) `[Fix] diffusion: Reject a LoRA adapter that matches no LoRA layer` | bug,infra,perf | main | - |
| - | [#51784](https://github.com/sgl-project/sglang/pull/51784) `[Fix] diffusion: Load musubi-tuner Wan LoRAs` | bug,infra,perf | main | - |
| - | [#51786](https://github.com/sgl-project/sglang/pull/51786) `[Fix] diffusion/serving: Protect request privacy and scope media jobs to tenants` | bug,infra,perf | main | - |
| - | [#51787](https://github.com/sgl-project/sglang/pull/51787) `[Fix] [NPU] mem_cache: Fix out-of-bounds KPool index writes in GLM-5.3-Flash` | bug,infra | main | - |
| - | [#51788](https://github.com/sgl-project/sglang/pull/51788) `[Fix] speculative: Feed every accepted token to the penalizers` | bug | main | - |
| - | [#51790](https://github.com/sgl-project/sglang/pull/51790) `[Fix] rust-server: Answer the PD decode heartbeat on /health without a generation probe` | bug | main | - |
| - | [#51817](https://github.com/sgl-project/sglang/pull/51817) `[Chore] release: Cherry-pick [Fix] [AMD] kimi-k3: Drop the bundled TreeCore and its build-mode default to rele` | bug,infra,rocm | release/v1.0.0 | - |
| - | [#51818](https://github.com/sgl-project/sglang/pull/51818) `[CI] [NPU] docker: Bump CANN to 9.2.0 and NPU kernel to 2026.11.0.post14` | infra,perf | main | - |
| - | [#51825](https://github.com/sgl-project/sglang/pull/51825) `[Perf] diffusion: Quantize and LANCZOS-resize MiniMax-H3 image output on the GPU` | infra,perf,quant | main | - |
| - | [#51828](https://github.com/sgl-project/sglang/issues/51828) `[Bug] Gemma 4 malformed vision features reach model forward and terminate the scheduler` |  | ? | - |
| - | [#51849](https://github.com/sgl-project/sglang/pull/51849) `[Fix] simulator: Declare mock storage KV hints capability` | bug,infra | main | - |
| - | [#51865](https://github.com/sgl-project/sglang/issues/51865) `[Feature] muse-spark: trtllm_mha is ~12% faster than the default fa3 on H200 (TP8/EP8, FP8 KV, DFLASH)` | nvidia,perf,quant | ? | - |
| - | [#51866](https://github.com/sgl-project/sglang/issues/51866) `[Feature] muse-spark: Cap Marlin M blocks at 16 rows for small batches under EP` | quant | ? | - |
| - | [#51867](https://github.com/sgl-project/sglang/pull/51867) `[Perf] qwen-vl: Stop checking the CUDA cache after every image preprocess` | nvidia,perf | main | - |
| - | [#51880](https://github.com/sgl-project/sglang/pull/51880) `[Feat] cp: Let zigzag CP keep a batch with a request shorter than 2 x cp_size` | infra | main | - |
| - | [#51881](https://github.com/sgl-project/sglang/pull/51881) `[Feat] rust-server: Export frontend queue depth, queue-full refusals and media fetch slot waits` | infra | main | - |
| - | [#51882](https://github.com/sgl-project/sglang/pull/51882) `[Fix] disaggregation: A parked optimistic prefill yields its KV when a bootstrapped request is blocked on KV` | bug,perf | main | - |
| - | [#51885](https://github.com/sgl-project/sglang/pull/51885) `[Perf] moe/humming: Reduce host overhead in prepare_buffers` | infra,perf | main | - |
| - | [#51889](https://github.com/sgl-project/sglang/pull/51889) `[Feat] cuda-graph: Let a model declare the dtype of the prefill input_embeds buffer` | infra,nvidia | main | - |
| - | [#51891](https://github.com/sgl-project/sglang/pull/51891) `[Fix] http_server: Write a single /generate stream's finishing event and [DONE] together` | bug,infra | main | - |
| - | [#51892](https://github.com/sgl-project/sglang/pull/51892) `[Fix] disaggregation: A prefill request without a decode reservation yields its storage prefetch to a bootstra` | bug,infra,perf | main | - |
| - | [#51895](https://github.com/sgl-project/sglang/pull/51895) `[Fix] rust-server: Honor return_prompt_token_ids on /generate and return_token_ids on /v1/completions` | bug | main | - |
| - | [#51897](https://github.com/sgl-project/sglang/pull/51897) `[Feat] rust-server: Let a processor publish multimodal features in its own transport` | infra | main | - |
| - | [#51899](https://github.com/sgl-project/sglang/pull/51899) `[Feat] logprob: Let a request choose its prompt logprob candidates in place of the top-k` | infra | main | - |
| - | [#51900](https://github.com/sgl-project/sglang/pull/51900) `[Perf] kimi-k3: Order shared-expert side-stream frees on the current stream` | perf | main | - |
| - | [#51904](https://github.com/sgl-project/sglang/pull/51904) `[Perf] rust-server: Cut request-log and crash-dump copies and recorder lock holds` | bug,perf | main | - |
| - | [#51908](https://github.com/sgl-project/sglang/pull/51908) `[Perf] diffusion: Replay the Qwen3 text encoder graph under tensor parallelism` | infra,perf | main | - |
| - | [#51909](https://github.com/sgl-project/sglang/pull/51909) `[Feat] logprob: Return an input candidate selector's weights with the prompt logprobs` | infra | main | - |
| - | [#51913](https://github.com/sgl-project/sglang/pull/51913) `[CI] diffusion: Calibrate Hunyuan3D shape denoising on computable-e H100s` | infra,perf | main | - |
| - | [#51914](https://github.com/sgl-project/sglang/pull/51914) `[CI] diffusion: Tighten H100 and B200 latency baselines` | infra,nvidia,perf | main | - |
| - | [#51926](https://github.com/sgl-project/sglang/pull/51926) `[Feat] inkling2: Support Inkling-2-Mini` | infra,perf,quant,rocm | main | - |
| - | [#51927](https://github.com/sgl-project/sglang/pull/51927) `[Doc] cookbook: Add Inkling-2-Mini cookbook` |  | main | - |
| - | [#51928](https://github.com/sgl-project/sglang/pull/51928) `[CI] ci-permissions: Add micyan01 and gausah01 with 30 min cooldown` | infra | main | - |
| - | [#51929](https://github.com/sgl-project/sglang/pull/51929) `[Feat] [NVIDIA] jit: Let a module build for its arch family (sm_100f) instead of the arch-specific target` | infra,nvidia,perf | main | - |
| - | [#51930](https://github.com/sgl-project/sglang/pull/51930) `[Doc] cookbook: Point the Inkling-2-Mini install at its pull request` |  | main | - |
| - | [#51932](https://github.com/sgl-project/sglang/pull/51932) `[Refactor] rust-server: Remove the attention-DP generation relay` |  | main | - |
| - | [#51933](https://github.com/sgl-project/sglang/pull/51933) `[Perf] [AMD] diffusion: MiniMax-H3 packed attention on aiter's batch and MHA v4 kernels` | infra,perf,rocm | main | - |
| - | [#51934](https://github.com/sgl-project/sglang/pull/51934) `[Perf] [AMD] diffusion: Run the BigVGAN vocoder's convolutions in MIOpen's summation orders from Triton` | infra,perf,rocm | main | - |
| - | [#51935](https://github.com/sgl-project/sglang/pull/51935) `[Fix] diffusion: Follow the Pika-H3-Flex reference pipeline in keyframe fitting, audio length and reference re` | bug,infra,perf | main | - |
| - | [#51936](https://github.com/sgl-project/sglang/pull/51936) `[Feat] marlin: Run MXFP8 (E4M3 weights, E8M0 group-32 scales) MoE experts on the Marlin kernel` | infra,perf,quant | main | - |
| - | [#51937](https://github.com/sgl-project/sglang/pull/51937) `[Feat] models: Hunyuan-4-Flash vision-language support` |  | main | - |
| - | [#51939](https://github.com/sgl-project/sglang/pull/51939) `[Perf] diffusion: Fetch a MiniMax-H3 request's remote condition inputs concurrently` | infra,perf | main | - |
| - | [#51943](https://github.com/sgl-project/sglang/pull/51943) `[Fix] cli: Detect the rtxpro6000 Cookbook hardware id as an RTX PRO 6000` | bug,infra | main | - |
| - | [#51945](https://github.com/sgl-project/sglang/pull/51945) `[Perf] rust-server: Decode each chunk's own bytes for byte-level BPE tokenizers` | perf | main | - |
| - | [#51946](https://github.com/sgl-project/sglang/pull/51946) `[Fix] rust-server: Serve /internal/peer only to the launch's own listeners` | bug,infra | main | - |
| - | [#51948](https://github.com/sgl-project/sglang/pull/51948) `[Test] diffusion: Check that popular Hub LoRAs reach the layers they train` | infra,perf | main | - |
| - | [#51949](https://github.com/sgl-project/sglang/pull/51949) `[Fix] diffusion/media: Scope temporary inputs to the request lifetime` | bug,infra,perf | main | - |
| - | [#51951](https://github.com/sgl-project/sglang/pull/51951) `[Doc] cookbook: Use one hardware id, rtxpro6000, for the RTX PRO 6000` | infra | main | - |
| - | [#51953](https://github.com/sgl-project/sglang/pull/51953) `[Doc] cookbook: Use the rtx6000 hardware id for Inkling-2-Mini` |  | main | - |
| - | [#51954](https://github.com/sgl-project/sglang/pull/51954) `[Fix] diffusion/media: Limit the environment inherited by local codecs` | bug,infra,perf | main | - |
| - | [#51957](https://github.com/sgl-project/sglang/pull/51957) `[Feat] scheduler: Load-scaled class boundary and token budget for shortest-prefill-first` | infra | main | - |
| - | [#51961](https://github.com/sgl-project/sglang/pull/51961) `[Perf] reject_sampling: Vocabulary-tiled block-verification accept` | perf | main | - |
| - | [#51962](https://github.com/sgl-project/sglang/pull/51962) `[Fix] diffusion/media: Keep request URLs out of download errors` | bug,infra,perf | main | - |
| - | [#51965](https://github.com/sgl-project/sglang/pull/51965) `[Perf] diffusion: Memoize MiniMax-H3 block AdaLN projections per timestep set` | infra,perf | main | - |
| - | [#51967](https://github.com/sgl-project/sglang/pull/51967) `[Fix] attention: Default to triton when FlashInfer FA2 can't serve the head dims` | bug,infra,nvidia,rocm | main | - |
| - | [#51969](https://github.com/sgl-project/sglang/pull/51969) `[Fix] hunyuan_v4_flash: Read TP size and rank through get_parallel() and list its fusion gate` | bug,perf | main | - |
| - | [#51971](https://github.com/sgl-project/sglang/pull/51971) `[Fix] diffusion: Keep request content out of automatic media filenames` | bug,infra,perf | main | - |
| - | [#51972](https://github.com/sgl-project/sglang/pull/51972) `[Fix] diffusion/attention: Use private sample IDs for STA calibration artifacts` | bug,infra,perf | main | - |
| - | [#51973](https://github.com/sgl-project/sglang/pull/51973) `[Fix] sgl-router: defer discovery restore while an API worker owns the URL` | bug,infra | main | - |
| - | [#51974](https://github.com/sgl-project/sglang/pull/51974) `[Test] layers: Expect Kimi QKV on the KDA sharding group in the repeated/batched parallel-group test` |  | main | - |
| - | [#51978](https://github.com/sgl-project/sglang/pull/51978) `[Test] ci: Fix two base-a-test-cpu stubs broken by #51668 and #51788` | bug,infra | main | - |
| - | [#51979](https://github.com/sgl-project/sglang/pull/51979) `[Test] disaggregation: Run the Kimi-Linear PD+DCP prefill at hybrid checkpoint level 3` |  | main | - |
| - | [#51983](https://github.com/sgl-project/sglang/pull/51983) `[Fix] kernel_plugins: Let the K3.1 verify megakernel serve its own request buckets` | bug,perf | main | - |
| - | [#51987](https://github.com/sgl-project/sglang/pull/51987) `[Doc] diffusion/storage: Prefer workload credentials for S3 uploads` | perf | main | - |
| - | [#51995](https://github.com/sgl-project/sglang/pull/51995) `[Fix] moe: Pre-allocate the trtllm-gen MXFP4 MoE workspace at weight load` | bug,infra,quant | main | - |
| - | [#51999](https://github.com/sgl-project/sglang/pull/51999) `[Perf] diffusion/ltx-2.3: Reuse the cond pass's prefix blocks for the STG pass` | infra,perf | main | - |
| - | [#52001](https://github.com/sgl-project/sglang/pull/52001) `[Perf] diffusion: Keep the Ulysses pipeline pool through first-sight checks and grow it with headroom` | infra,perf | main | - |
| - | [#52002](https://github.com/sgl-project/sglang/pull/52002) `[Refactor] sampling: Merge penaltylib into one penalties module` |  | main | - |
| - | [#52012](https://github.com/sgl-project/sglang/pull/52012) `[Feat] diffusion: Request watchdog, /health 503 when a request runs past its limit` | infra,perf | main | - |
| - | [#52023](https://github.com/sgl-project/sglang/pull/52023) `[Feat] diffusion: Serve MiniMax-H3 fl2va and ref2va from one server (--model-variant fl2va+ref2va)` | infra,perf | main | - |
| - | [#52027](https://github.com/sgl-project/sglang/pull/52027) `[Perf] [AMD] diffusion: Speed up the MiniMax-H3 video VAE decode on ROCm (gfx950)` | infra,perf,rocm | main | - |
| - | [#52030](https://github.com/sgl-project/sglang/pull/52030) `[Fix] diffusion: Fail the request whose Ulysses peer wait expired, and bound the head-group pipeline's waits` | bug,infra,perf | main | - |
| - | [#52035](https://github.com/sgl-project/sglang/pull/52035) `[Feat] sampling: Count penalty history right after sampling in a per-request pool` | infra | main | - |
| - | [#52039](https://github.com/sgl-project/sglang/pull/52039) `[CI] diffusion: Isolate platform overrides in unit tests` | infra,perf | main | - |
| - | [#52042](https://github.com/sgl-project/sglang/pull/52042) `[Doc] cookbook: Add the Inkling-2 model introductions and hardware tables` |  | main | - |
| - | [#52050](https://github.com/sgl-project/sglang/pull/52050) `[Perf] diffusion: Reuse the MP4 encoder's staging buffer for smaller frames` | infra,perf | main | - |
| - | [#52051](https://github.com/sgl-project/sglang/pull/52051) `[Perf] diffusion: Decode the MiniMax-H3 audio beside the video tiles` | infra,perf | main | - |
| - | [#52054](https://github.com/sgl-project/sglang/pull/52054) `[Feat] speculative: Apply exact per-row sampling penalties in verify` | infra,perf | main | - |
| - | [#52059](https://github.com/sgl-project/sglang/issues/52059) `[Bug] [XPU] Startup crash on WSL2 iGPU: torch.xpu.mem_get_info() requires Level Zero Sysman, unavailable under` | bug,nvidia | ? | - |
| - | [#52060](https://github.com/sgl-project/sglang/pull/52060) `[Fix] xpu: fall back to core API when Sysman memory query is unavailable` | bug,infra,nvidia | main | - |
| - | [#52064](https://github.com/sgl-project/sglang/pull/52064) `[Perf] diffusion/lora: Compute fp32 dynamic adapters in the activations' dtype` | infra,perf | main | - |
| - | [#52066](https://github.com/sgl-project/sglang/pull/52066) `[Feat] [NPU] kimi-k3.1: Enable prefill context parallelism` | infra | main | - |
| - | [#52069](https://github.com/sgl-project/sglang/pull/52069) `[CI] [Intel] ci/xpu: Add an Arc Pro B70 diffusion perf baseline and pick it per device` | infra,nvidia,perf | main | - |
| - | [#52074](https://github.com/sgl-project/sglang/pull/52074) `[Fix] kernels: Guard zero-token launch in grouped_gemma_rmsnorm` | bug,infra,perf | main | - |
| - | [#52077](https://github.com/sgl-project/sglang/pull/52077) `[Fix] benchmark: Validate serving request rates before setup` | bug,infra,perf | main | - |
| - | [#52079](https://github.com/sgl-project/sglang/issues/52079) `[Bug] FA4 hd256 on SM90 copies the whole paged KV cache on every call when the cache is a strided view (unifie` | nvidia,perf | ? | - |
| - | [#52084](https://github.com/sgl-project/sglang/pull/52084) `[CI] [AMD] qknorm: Register test_qknorm to the base-a-jit-kernel-unit stage` | infra,perf,rocm | main | - |
| - | [#52085](https://github.com/sgl-project/sglang/pull/52085) `[Test] weight_update: Stub the control-request barrier in the tensor-rank test` | infra | main | - |
| - | [#52108](https://github.com/sgl-project/sglang/issues/52108) `[Bug] benchmark_vllm_vs_sglang_fused_moe_triton.py calls fused_moe with an outdated signature` | perf | ? | - |
| - | [#52111](https://github.com/sgl-project/sglang/pull/52111) `[Fix] benchmark: Use current SGLang and vLLM fused MoE APIs` | bug,infra,perf | main | - |
| - | [#52113](https://github.com/sgl-project/sglang/pull/52113) `[Test] mem_cache: Give the stage-capacity test's stub scheduler _embedding_preserve_last_token_id` | infra | main | - |
| - | [#52117](https://github.com/sgl-project/sglang/pull/52117) `[Fix] jit: Keep strides when the benchmark marker clones inputs` | bug,infra,perf | main | - |
| - | [#52118](https://github.com/sgl-project/sglang/pull/52118) `[Test] transformers: Fix three unit tests that fail on transformers main` | bug,infra | main | - |
| - | [#52119](https://github.com/sgl-project/sglang/pull/52119) `[Fix] diffusion/krea2: Prepare one latent row per requested output` | bug,infra,perf | main | - |
| - | [#52120](https://github.com/sgl-project/sglang/pull/52120) `[Fix] hicache: Sample the explicit-size host budget once before any local rank pins` | bug,infra,rocm | main | - |
| - | [#52121](https://github.com/sgl-project/sglang/pull/52121) `[Perf] diffusion/qwen-image: Batch the two CFG branches into one forward when the DiT streams` | infra,perf | main | - |
| - | [#52126](https://github.com/sgl-project/sglang/pull/52126) `[Fix] jit: Import the rotation helper from marker.timing in the Gemma4 AR fusion benchmark` | bug,infra,perf | main | - |
| - | [#52132](https://github.com/sgl-project/sglang/pull/52132) `[CI] jit: Nightly JIT kernel benchmark baseline and per-PR regression report` | bug,infra,perf,quant | main | - |
| - | [#52158](https://github.com/sgl-project/sglang/pull/52158) `[Refactor] sampling: Build watermark rows per step` | infra | main | - |
| - | [#52159](https://github.com/sgl-project/sglang/pull/52159) `[Refactor] speculative: One definition of logit adjustments and truncated sampling for verify gates` | risk | main | - |
| - | [#52164](https://github.com/sgl-project/sglang/pull/52164) `[Refactor] speculative: Describe verify accepts with VerifyAccept and commit them in one call` |  | main | - |
| - | [#52168](https://github.com/sgl-project/sglang/pull/52168) `[Chore] release: Cherry-pick [Fix] moe: Pre-allocate the trtllm-gen MXFP4 MoE workspace at weight load to rele` | bug,infra,quant | release/v1.0.0 | - |
| - | [#52170](https://github.com/sgl-project/sglang/pull/52170) `[Refactor] sampling: Build sampler params per step` | infra | main | - |
| - | [#52171](https://github.com/sgl-project/sglang/pull/52171) `[Perf] rust-server: Let a full request-log buffer drop lines instead of stalling workers` | infra,perf | main | - |
| - | [#52173](https://github.com/sgl-project/sglang/pull/52173) `[Perf] custom-all-reduce: Map each peer graph-input allocation once at registration` | infra,perf | main | - |
| - | [#52174](https://github.com/sgl-project/sglang/pull/52174) `[Refactor] speculative: One target-verify ring for EAGLE, NGRAM and DSpark` |  | main | - |
| - | [#52180](https://github.com/sgl-project/sglang/pull/52180) `[Fix] constrained: Let llguidance accept an EOS id the grammar itself ends on` | bug,infra | main | - |
| - | [#52183](https://github.com/sgl-project/sglang/pull/52183) `[Perf] diffusion/loader: Read remote DiT shard headers concurrently` | infra,perf | main | - |
| - | [#52184](https://github.com/sgl-project/sglang/pull/52184) `[Refactor] speculative: Share one verify logits-adjust stage across EAGLE, NGRAM, DSpark and DFlash` | perf | main | - |
| - | [#52185](https://github.com/sgl-project/sglang/pull/52185) `[Refactor] sampling: Run sampling-stage adjustments through one ordered pipeline` |  | main | - |
| - | [#52192](https://github.com/sgl-project/sglang/pull/52192) `[Refactor] sampling: Apply the grammar mask as a pipeline stage` |  | main | - |
| - | [#52196](https://github.com/sgl-project/sglang/pull/52196) `[Fix] pp: Copy the output message's device logprob rows to the host before pickling (AsyncPP 1/9)` | bug | main | - |
| - | [#52208](https://github.com/sgl-project/sglang/issues/52208) `[Bug] AWQ: `modules_to_not_convert` never matches a fused layer, so Qwen3.5/3.6 AWQ attention is built quantiz` | perf,quant,risk | ? | - |
| - | [#52209](https://github.com/sgl-project/sglang/issues/52209) `[Bug] compressed-tensors: models without `packed_modules_mapping` build ignored q/k/v and gate/up layers quant` | infra,quant,risk | ? | - |
| - | [#52214](https://github.com/sgl-project/sglang/pull/52214) `[Fix] cuda-graph: Initialize Breakable backend flag in prefill test fixture` | bug,nvidia | main | - |
| - | [#52216](https://github.com/sgl-project/sglang/pull/52216) `[CI] [AMD] diffusion: Check the CUDA partition plan against its own registry` | infra,nvidia,perf,rocm | main | - |
| - | [#52218](https://github.com/sgl-project/sglang/pull/52218) `[Perf] diffusion/registry: Skip native discovery for metadata-only lookups` | infra,perf | main | - |
| - | [#52220](https://github.com/sgl-project/sglang/pull/52220) `[Perf] diffusion: replay launches for six more hot Triton wrappers` | infra,perf,rocm | main | - |
| - | [#52223](https://github.com/sgl-project/sglang/pull/52223) `[Feat] diffusion/minimax_h3: Serve pi-H3 2/4-step adapters with decoder-free video` | infra,perf | main | - |
| - | [#52224](https://github.com/sgl-project/sglang/pull/52224) `[Perf] diffusion: No request-path recompiles of the VSA-H3 kernels and the exact scaled residual add` | infra,perf | main | - |
| - | [#52225](https://github.com/sgl-project/sglang/pull/52225) `[Perf] diffusion: Build MiniMax-H3's vision-tower cuDNN attention kernels in the warm-up` | infra,perf | main | - |
| - | [#52226](https://github.com/sgl-project/sglang/pull/52226) `[Fix] diffusion/lora: Snapshot the offloaded weight when committing a merged LoRA as the base` | bug,infra,perf | main | - |
| - | [#52234](https://github.com/sgl-project/sglang/pull/52234) `[Fix] [AMD] qknorm: Fall back from fused QK norm on ROCm when norm weights differ in dtype` | bug,infra,perf,rocm | main | - |
| - | [#52257](https://github.com/sgl-project/sglang/pull/52257) `[Fix] moe: Honor swiglu_limit in FlashInfer TRT-LLM BF16` | bug,infra,nvidia,quant | main | - |
| - | [#52270](https://github.com/sgl-project/sglang/pull/52270) `[Refactor] sampling: Build seeds and sampling-mask rows per step; drop SamplingBatchInfo filter/merge` | infra | main | - |
| - | [#52277](https://github.com/sgl-project/sglang/pull/52277) `[Fix] sampling: Draw filler seeds per request with a secure RNG` | bug | main | - |
| - | [#52283](https://github.com/sgl-project/sglang/pull/52283) `[Test] disaggregation: Give the non-last PP stage boundary test a Mooncake transport` |  | main | - |
| - | [#52373](https://github.com/sgl-project/sglang/pull/52373) `[Fix] cookbook: Render AgentX linker options with --unified-cache-external-linker-config` | bug,perf | main | - |
| - | [#52406](https://github.com/sgl-project/sglang/pull/52406) `[Refactor] sampling: Run decode and every speculative verify through one stage order` | infra,perf | main | - |
| - | [#52411](https://github.com/sgl-project/sglang/pull/52411) `[CI] ci: Mask Hugging Face tokens in CUDA job logs and keep them out of lmms-eval` | infra,nvidia | main | - |
| - | [#52416](https://github.com/sgl-project/sglang/pull/52416) `[Test] [AMD] diffusion: Skip the CUDA-only mapped-weight snapshot residency tests on ROCm` | infra,nvidia,perf,rocm | main | - |
| - | [#52418](https://github.com/sgl-project/sglang/pull/52418) `[Refactor] [NPU] laser_attn: use the public sgl_kernel_npu operator entry` | infra,perf | main | - |
| - | [#52431](https://github.com/sgl-project/sglang/pull/52431) `[CI] [NPU] tests: CANN 9.2.0 nightly images, scheduled PR-run detection, 397b w4a8 env cleanup` | infra,perf | main | - |
| - | [#52437](https://github.com/sgl-project/sglang/pull/52437) `[Fix] hicache: Wait for stream-fenced write-back copies before reporting idle` | bug,infra,perf | main | - |
| - | [#52438](https://github.com/sgl-project/sglang/pull/52438) `[Fix] kernel_plugins: Let a draft megakernel spec this server does not meet decline instead of refusing the se` | bug,perf | main | - |
| - | [#52451](https://github.com/sgl-project/sglang/pull/52451) `[Perf] dsa: Compile the Prims-TS sparse MLA kernels when the backend is built, not on first use` | perf | main | - |
| - | [#52452](https://github.com/sgl-project/sglang/pull/52452) `[Perf] speculative: Build the DFlash committed block in one launch` | infra,perf | main | - |
| - | [#52460](https://github.com/sgl-project/sglang/pull/52460) `[Doc] [AMD] glm-5.2: PD disaggregation on MI355X with the Infera router` | rocm | main | - |
| - | [#52480](https://github.com/sgl-project/sglang/pull/52480) `[Perf] [NVIDIA] diffusion: Read both TP ranks' partial sums in MiniMax-H3's gate kernels` | infra,nvidia,perf | main | - |
| - | [#52482](https://github.com/sgl-project/sglang/issues/52482) `[Bug] --radix-eviction-policy priority silently degrades to LRU without --enable-priority-scheduling` | risk | ? | - |
| - | [#52484](https://github.com/sgl-project/sglang/pull/52484) `[CI] [NPU] test: Collect pod logs on failure and add L3 Mooncake HiCache to the GLM-5.3 PCP GPQA case` | infra | main | - |
| - | [#52488](https://github.com/sgl-project/sglang/pull/52488) `[Doc] README: Put the adoption logo wall on a white background` |  | main | - |
| - | [#52491](https://github.com/sgl-project/sglang/pull/52491) `[Perf] [NVIDIA] kernels: Look up the rounded SiLU in its table on Hopper too` | infra,nvidia,perf | main | - |
| - | [#52494](https://github.com/sgl-project/sglang/pull/52494) `[Fix] scheduler: Release finished prefill requests before observers defer responses` | bug,infra | release/v1.0.0 | - |
| - | [#52495](https://github.com/sgl-project/sglang/pull/52495) `[Feat] kernel_plugins: Bind the DFLASH worker's own round phases for a runtime that composes its round` | perf | main | - |
| - | [#52510](https://github.com/sgl-project/sglang/pull/52510) `[Fix] scheduler: Release finished prefill requests before observers defer responses` | bug,infra | main | - |
| - | [#52514](https://github.com/sgl-project/sglang/issues/52514) `[Bug] NGRAM speculative decoding on a PD decode worker crashes at startup since v0.5.14: `build_disagg_draft_i` | bug | ? | - |
| - | [#52518](https://github.com/sgl-project/sglang/pull/52518) `[Feat] [NPU] kimi-k3.1: Enable DFLASH speculative decoding on Ascend` | infra | main | - |
| - | [#52522](https://github.com/sgl-project/sglang/pull/52522) `[Perf] diffusion/minimax_h3: Preserve live packed bounds and capture single-GPU varlen attention in BCG` | infra,perf | main | - |
| - | [#52528](https://github.com/sgl-project/sglang/pull/52528) `[Feat] diffusion/lingbot: Add optional prompt rewriting` | infra,perf | main | - |
| P1 | [#52533](https://github.com/sgl-project/sglang/pull/52533) `[Chore] [AMD] mono-kernel: Pin sgl-amd-mono at ba75a45 for the Qwen3.5 FP8 smallm_router and Triton 3.8 GEMV f` | infra,perf,quant,rocm | main | - |
| - | [#52535](https://github.com/sgl-project/sglang/pull/52535) `[Chore] [AMD] aiter: Bump gfx1250 AITER pin to 58b435276` | infra,rocm | main | - |
| - | [#52545](https://github.com/sgl-project/sglang/pull/52545) `[Fix] [NPU] tests: drop pin_memory expandable segments and fix parallel-config mock` | bug,perf | main | - |
| - | [#52550](https://github.com/sgl-project/sglang/pull/52550) `[Doc] cookbook: Refresh SemiAnalysis AgentX launches to InferenceX main 1f8cf90a` |  | main | - |
| - | [#52551](https://github.com/sgl-project/sglang/pull/52551) `[Fix] speculative: Add an NGRAM draft-input builder for PD decode` | bug,infra | main | - |
| - | [#52567](https://github.com/sgl-project/sglang/pull/52567) `[Doc] [NPU] docs: upgrade the supported CANN version to 9.2.0` |  | main | - |
| - | [#52570](https://github.com/sgl-project/sglang/pull/52570) `[Perf] sampling: Reuse the sampler params of an unchanged batch` | bug,infra,perf | main | - |
| - | [#52588](https://github.com/sgl-project/sglang/pull/52588) `[Perf] diffusion: Leave components LTX-2.5 does not load out of the all-resident auto tier` | infra,perf | main | - |
| - | [#52598](https://github.com/sgl-project/sglang/pull/52598) `[Doc] cookbook: Add Ling-3.2-air` |  | main | - |
| - | [#52601](https://github.com/sgl-project/sglang/pull/52601) `[Perf] diffusion: Resolve the default output quality with the request's data type` | infra,perf | main | - |
| - | [#52609](https://github.com/sgl-project/sglang/pull/52609) `[Doc] cookbook: Document FP32 state for Qwen3.5-122B FP8 on two H200s` | infra,quant | main | - |
| - | [#52626](https://github.com/sgl-project/sglang/pull/52626) `[Doc] cookbook: Update ERNIE 5.5 Flash for the Preview release` | infra | main | - |
| - | [#52627](https://github.com/sgl-project/sglang/pull/52627) `[Fix] kimi-k3: wait on the PDL primary before the first attention-residual bank load` | bug,perf | main | - |
| - | [#52632](https://github.com/sgl-project/sglang/pull/52632) `[Perf] [NVIDIA] kimi-k3: Push the fused all-reduce up to 2 MB on SM107` | nvidia,perf | main | - |
| - | [#52635](https://github.com/sgl-project/sglang/pull/52635) `[Fix] processor: render an explicit Kimi K3 tool_choice="none" without tools` | bug,infra | main | - |
| P0 | [#52641](https://github.com/sgl-project/sglang/pull/52641) `[Fix] [AMD] docker: Use a ROCm 10.0 Triton build that fixes masked loads into LDS` | bug,infra,rocm | main | - |
| - | [#52643](https://github.com/sgl-project/sglang/pull/52643) `[Feat] [NVIDIA] kda: Run the FlashInfer KDA prefill on SM107` | nvidia | main | - |
| - | [#52644](https://github.com/sgl-project/sglang/pull/52644) `[Fix] [AMD] moe: Fall back to the Triton MoE runner on gfx1250 for FP8 and BF16 experts` | bug,infra,quant,rocm | main | - |
| - | [#52649](https://github.com/sgl-project/sglang/issues/52649) `[Bug] Responses API drops images from function_call_output` |  | ? | - |
| - | [#52651](https://github.com/sgl-project/sglang/pull/52651) `[CI] slash-command-handler: always run the handler from the default branch` | infra | main | - |
| - | [#52652](https://github.com/sgl-project/sglang/pull/52652) `[CI] pr-test: Run on pull_request_target with a one-shot, commit-bound run-ci` | infra,perf,rocm | main | - |
| - | [#52654](https://github.com/sgl-project/sglang/pull/52654) `[Fix] pd: Keep a drained transfer Success when an abort lands late` | bug,infra | main | - |
| - | [#52655](https://github.com/sgl-project/sglang/pull/52655) `[Perf] diffusion/wan: Load the UMT5 text encoder in BF16 by default` | infra,perf | main | - |
| - | [#52657](https://github.com/sgl-project/sglang/pull/52657) `[Perf] diffusion/cosmos3: Capture Bimanual denoise blocks with breakable CUDA graphs` | infra,nvidia,perf | main | - |
| - | [#52661](https://github.com/sgl-project/sglang/pull/52661) `[Refactor] diffusion: [sglang-miles] Record the rollout denoising env from the pos and neg forward kwargs each` | perf | sglang-miles | - |
| - | [#52663](https://github.com/sgl-project/sglang/pull/52663) `[Fix] sgl-router: Bump url to 2.5.9 for RUSTSEC-2026-0592` | bug,infra | main | - |
| - | [#52687](https://github.com/sgl-project/sglang/pull/52687) `[CI] ci-lark-notify: Remove the runner-health card` | infra | main | - |
| - | [#52690](https://github.com/sgl-project/sglang/pull/52690) `[CI] run-ci: Approve commits by command only, with CI_PERMISSIONS.json as the approver source; prune the file` | infra | main | - |
| - | [#52705](https://github.com/sgl-project/sglang/pull/52705) `[Feat] rust-server: Cancel a request's multimodal processing when it is aborted` | infra | main | - |
| - | [#52706](https://github.com/sgl-project/sglang/pull/52706) `[CI] pr-gate: Gate MLU and sgl-router on per-commit approval; move sgl-router to pull_request_target` | infra | main | - |
| - | [#52709](https://github.com/sgl-project/sglang/pull/52709) `[Fix] cuda-graph: Size the default decode graph ceiling to the per-rank running limit` | bug,infra,nvidia | main | - |
| - | [#52710](https://github.com/sgl-project/sglang/pull/52710) `[CI] [NPU] docker: Bump SGLANG_KERNEL_NPU_TAG to post14` | infra | main | - |
| - | [#52726](https://github.com/sgl-project/sglang/pull/52726) `[Feat] [AMD] inkling2: Add the MI35x attention kernels` | infra,perf,rocm | main | - |
| P1 | [#52727](https://github.com/sgl-project/sglang/pull/52727) `[Feat] [AMD] inkling2: Add the MI35x MoE routing and expert GEMM kernels` | infra,nvidia,perf,rocm | main | - |
| - | [#52728](https://github.com/sgl-project/sglang/pull/52728) `[Feat] [AMD] inkling2: Add the MI35x norm, sconv and MTP kernels` | infra,perf,rocm | main | - |
| - | [#52747](https://github.com/sgl-project/sglang/pull/52747) `[Fix] hunyuan_v4_flash: Stop IndexPool kernels from compiling per batch shape` | bug,infra,perf | main | - |
| - | [#52753](https://github.com/sgl-project/sglang/pull/52753) `[CI] pr-test: Allow the gated fork-PR checkout under pull_request_target` | infra | main | - |
| - | [#52754](https://github.com/sgl-project/sglang/pull/52754) `[Doc] cookbook: Point the ERNIE 5.5 Flash recipes at the Preview ckpt` |  | main | - |
| - | [#52759](https://github.com/sgl-project/sglang/issues/52759) `[Feature] Validate DeepSeek-OCR-2 accuracy on Xeon CPU and add a nightly test` | risk | ? | - |
| - | [#52776](https://github.com/sgl-project/sglang/pull/52776) `[Perf] kimi-k3: Extend deferred-finalize push AR+RMSNorm window to 2 MB (M <= 292)` | infra,perf | main | - |
| - | [#52782](https://github.com/sgl-project/sglang/pull/52782) `[CI] coredump-tracker: Fail the step when the artifact listing fails, instead of posting` | infra | main | - |
| - | [#52788](https://github.com/sgl-project/sglang/pull/52788) `[CI] pr-states: Drop the duplicate dispatch from pr-test and pr-test-extra; workflow_run already refreshes on ` | infra | main | - |
| - | [#52804](https://github.com/sgl-project/sglang/pull/52804) `[CI] run-ci: Skip the commit approval on /tag-and-rerun-ci when the PR author may approve` | infra | main | - |
| - | [#52810](https://github.com/sgl-project/sglang/pull/52810) `[CI] diffusion: Stabilize stage polling and make gated Praxis HTTP tests opt-in` | infra,perf | main | - |
| - | [#52831](https://github.com/sgl-project/sglang/pull/52831) `[CI] slash-commands: Add an atomic /approve-ci and remove /tag-run-ci-label` | infra | main | - |
| - | [#52843](https://github.com/sgl-project/sglang/pull/52843) `[Fix] test: Stub is_batch_invariant_mode_enabled in the GDN chunk output dispatch test` | bug | main | - |
| - | [#52848](https://github.com/sgl-project/sglang/pull/52848) `[Test] gdn: Stub is_batch_invariant_mode_enabled in the chunk_fwd_o dispatch test` |  | main | - |
| - | [#52851](https://github.com/sgl-project/sglang/pull/52851) `[Doc] [NPU] docs: restore frozen image versions in ascend-npus` |  | main | - |
| - | [#52855](https://github.com/sgl-project/sglang/pull/52855) `[Perf] Diffusion: Reuse fixed Anima text K/V within eager denoising` | infra,perf | main | - |
| - | [#52857](https://github.com/sgl-project/sglang/pull/52857) `[CI] [NPU] test: Fail fast on dead launchers and share multi-node startup mixins` | infra | main | - |
| - | [#52870](https://github.com/sgl-project/sglang/pull/52870) `[Refactor] minimax_sparse: Split MiniMax sparse attention into platform/quantization subpackage` | infra,nvidia,quant,rocm | main | - |
| P1 | [#52873](https://github.com/sgl-project/sglang/pull/52873) `[Fix] [AMD] docker: Pin apache-tvm-ffi==0.1.11 in ROCm image for xgrammar 0.2.9` | bug,infra,rocm | main | - |
| - | [#52883](https://github.com/sgl-project/sglang/issues/52883) `[Bug] [XPU] TP2xPP2 stalls / DEVICE_LOST on Intel when a PP irecv is posted behind queued TP all-reduce` | nvidia | ? | - |
| - | [#52897](https://github.com/sgl-project/sglang/pull/52897) `[Perf] Diffusion: Fuse Anima LayerNorm and timestep modulation during graph replay` | infra,perf | main | - |
| - | [#52899](https://github.com/sgl-project/sglang/pull/52899) `[Perf] diffusion: Build every head-group copy width when the Ulysses pipeline first plans` | infra,perf | main | - |
| - | [#52904](https://github.com/sgl-project/sglang/pull/52904) `[Fix] mem_cache: Clip a unified-memory request's decode by the shared arena alone` | bug | main | - |
| - | [#52906](https://github.com/sgl-project/sglang/pull/52906) `[Perf] linker: Bound the ranges per Mooncake ranged get so large load batches keep their bandwidth` | perf | main | - |
| - | [#52907](https://github.com/sgl-project/sglang/issues/52907) `[CI] test_flashinfer_fa2_attention.py fails on main: No module named 'imageio'` | infra,nvidia | ? | - |
| - | [#52908](https://github.com/sgl-project/sglang/pull/52908) `[CI] diffusion: Run test_flashinfer_fa2_attention in the kernel-unit lane` | infra,nvidia,perf | main | - |
| - | [#52918](https://github.com/sgl-project/sglang/pull/52918) `[Perf] diffusion/hy-nomas: Capture single-event offline denoising with breakable CUDA graphs` | infra,nvidia,perf | main | - |
| - | [#52924](https://github.com/sgl-project/sglang/pull/52924) `[Doc] monitoring: Keep the Grafana password in .env and change it in place` | bug | main | - |
| - | [#52925](https://github.com/sgl-project/sglang/pull/52925) `[Doc] monitoring: Bind the example stack to loopback, require a Grafana admin password, and warn before exposi` |  | main | - |
| P0 | [#52926](https://github.com/sgl-project/sglang/pull/52926) `[Fix] mem_cache: Size req_to_token rows from the per-decode allocation reach` | bug | main | - |
| - | [#52929](https://github.com/sgl-project/sglang/pull/52929) `[Feat] diffusion: Require API keys on the server, with the admin key for weight, LoRA, memory, and profiling r` | infra,perf | main | - |
| - | [#52934](https://github.com/sgl-project/sglang/pull/52934) `[CI] slash-commands: Comment only when a command fails; react on success` | infra | main | - |
| - | [#52935](https://github.com/sgl-project/sglang/pull/52935) `[Feat] cookbook: Add per-recipe ratings to the deployment configurator` |  | main | - |
| - | [#52936](https://github.com/sgl-project/sglang/pull/52936) `[Perf] [NVIDIA] diffusion/pixelumm: Fuse block-FP8 activation quantization on SM103` | infra,nvidia,perf,quant | main | - |
| - | [#52947](https://github.com/sgl-project/sglang/pull/52947) `[Fix] mooncake: Fall back to egm_numa_nodes="auto" when the GPU NUMA probe raises` | bug | main | - |
| - | [#52948](https://github.com/sgl-project/sglang/pull/52948) `[Fix] kimi-k3: Reject a MegaMoE expert layout DeepGEMM cannot hold when the model is built` | bug | main | - |
| - | [#52949](https://github.com/sgl-project/sglang/pull/52949) `[Fix] nemotron_h: Expose the pipeline stage's layer range` | bug,infra | main | - |
| - | [#52952](https://github.com/sgl-project/sglang/pull/52952) `[Fix] function_call: Keep a split InternLM start marker after the first call` | bug | main | - |
| - | [#52954](https://github.com/sgl-project/sglang/pull/52954) `[Fix] hicache: Admit a buffer-mode child whose parent was split while the parent's storage write is in flight` | bug,infra | main | - |
| - | [#52956](https://github.com/sgl-project/sglang/pull/52956) `[Fix] hicache: store the SWA window a storage query finds missing in buffer mode` | bug,infra,perf | main | - |
| - | [#52957](https://github.com/sgl-project/sglang/pull/52957) `[Feat] metrics: Export total_kv_bytes_usage, the used-page share of a unified KV pool's bytes` | infra | main | - |
| - | [#52958](https://github.com/sgl-project/sglang/pull/52958) `[Fix] rust-server: Report pre-admission refusals of /generate to the generate hook` | bug | main | - |
| - | [#52959](https://github.com/sgl-project/sglang/pull/52959) `[Fix] scheduler: Retire sliding-window KV behind the window when a streaming session extends its own row` | bug,infra | main | - |
| - | [#52961](https://github.com/sgl-project/sglang/pull/52961) `[Feat] observability: Report cumulative storage-prefetch token counters in the load snapshot` | infra,perf | main | - |
| - | [#52964](https://github.com/sgl-project/sglang/pull/52964) `[Fix] server-args: Raise the prefill token budget to the chunked prefill size` | bug,infra | main | - |
| - | [#52969](https://github.com/sgl-project/sglang/pull/52969) `[Feat] rust-server: Keep the launch core partition on the server instance` | infra | main | - |
| - | [#52970](https://github.com/sgl-project/sglang/pull/52970) `[Test] [NPU] test: Lower the DSV4-Pro W4A8 L2 hit-rate GSP input to 28k to fit the prefill KV pool` |  | main | - |
| - | [#52971](https://github.com/sgl-project/sglang/pull/52971) `[CI] [AMD] diffusion: Scope H100 diffusion tests` | infra,nvidia,perf,rocm | main | - |
| - | [#52975](https://github.com/sgl-project/sglang/pull/52975) `[CI] [NPU] Dsv4-Flash: disable mix-chunk and re-enable DSPARK speculative inference` | infra | main | - |
| - | [#52976](https://github.com/sgl-project/sglang/pull/52976) `[Fix] disaggregation: Make update_status's read-modify-write atomic` | bug,infra | main | - |
| - | [#52986](https://github.com/sgl-project/sglang/pull/52986) `[Perf] observability: Reuse the per-stage request latency histogram child per stage` | infra,perf | main | - |
| - | [#52988](https://github.com/sgl-project/sglang/pull/52988) `[Doc] [NPU] docs: use Ascend Docker Runtime for the container commands` | infra | main | - |
| - | [#52990](https://github.com/sgl-project/sglang/pull/52990) `[CI] rerun-test: Stop sourcing a 5090 profile that some runners no longer have` | infra | main | - |
| - | [#53005](https://github.com/sgl-project/sglang/issues/53005) `[CI] test_page_interleave_gather_multi_gpu.py fails on main: AssertionError (0, 15), no Memcpy PtoP events pro` | infra | ? | - |
| - | [#53007](https://github.com/sgl-project/sglang/pull/53007) `[CI] [Intel] ci/xpu: Run PR Test (XPU) on pull_request_target with the commit-bound run-ci gate` | infra,nvidia | main | - |
| - | [#53008](https://github.com/sgl-project/sglang/pull/53008) `[CI] [Intel] ci/xpu: Keep PR-controlled code and images out of the XPU release jobs` | infra,nvidia | main | - |
| - | [#53018](https://github.com/sgl-project/sglang/pull/53018) `[CI] [Intel] ci/xpu: Read-only tokens and no persisted git credentials in the Intel XPU nightly, release and m` | infra,nvidia | main | - |
| - | [#53019](https://github.com/sgl-project/sglang/pull/53019) `[CI] pr-test: Prefetch each partition's Hugging Face models in a trusted step that alone holds the token` | infra | main | - |
| - | [#53024](https://github.com/sgl-project/sglang/pull/53024) `[Perf] [NVIDIA] DSA: Enable DCP top-k merge for DCP groups of 2 and 4` | nvidia,perf | main | - |
| - | [#53032](https://github.com/sgl-project/sglang/pull/53032) `[Perf] [NVIDIA] dsv41: Lift 1024-row decode limits in fused mHC post and FlashInfer MXFP8 autotune` | nvidia,perf,quant | main | - |
| - | [#53037](https://github.com/sgl-project/sglang/pull/53037) `[Fix] disaggregation: Hold the status lock while clear() pops a room` | bug,infra | main | - |
| - | [#53050](https://github.com/sgl-project/sglang/pull/53050) `[Feat] kimi-k3: Support online EPLB expert relocation` |  | main | - |
| - | [#53052](https://github.com/sgl-project/sglang/pull/53052) `[Doc] cookbook: Refresh SemiAnalysis AgentX launches to InferenceX main ad39ddd2` |  | main | - |
| - | [#53060](https://github.com/sgl-project/sglang/pull/53060) `[Feat] hicache: Add --model, --chat-template-kwargs, and --extra-request-body to bench_multiturn` | infra,perf | main | - |
| - | [#53064](https://github.com/sgl-project/sglang/pull/53064) `[Fix] tokenizer: Release multimodal SHM on failed dispatch and transfer ownership at enqueue` | bug,infra | main | - |
| - | [#53068](https://github.com/sgl-project/sglang/pull/53068) `[Perf] rust-server: Decode large /generate bodies on the blocking pool` | perf | main | - |
| - | [#53077](https://github.com/sgl-project/sglang/pull/53077) `[Fix] gdn: Initialize ReplaySSM verify stages in direct-commit test` | bug | main | - |
| - | [#53082](https://github.com/sgl-project/sglang/pull/53082) `[Doc] cookbook: Update Ling-3.2-air MTP benchmarks` | perf | main | - |
| - | [#53102](https://github.com/sgl-project/sglang/pull/53102) `[CI] [NPU] docker: Bump NPU kernel to 2026.11.0.post15` | infra,perf | main | - |
| - | [#53106](https://github.com/sgl-project/sglang/pull/53106) `[Fix] [NPU] CI: Align workflows and diffusion GT with CANN 9.2.0` | bug,infra,perf | main | - |
| - | [#53107](https://github.com/sgl-project/sglang/pull/53107) `[Fix] dsa: Drop the stale act_quant argument from the KPool skip-logits K-cache fill` | bug,infra,perf,quant | main | - |
| - | [#53109](https://github.com/sgl-project/sglang/pull/53109) `[Doc] skills: Add the commit-approval, fork-approval, and rebase gates to babysit-pr-to-pass-ci` | infra | main | - |
| - | [#53115](https://github.com/sgl-project/sglang/pull/53115) `[Feat] xing4_0: Forward unknown tool calls and number calls by response order` | infra | main | - |
| - | [#53128](https://github.com/sgl-project/sglang/pull/53128) `[Refactor] unified_cache: Drop the unreachable legacy linker config fallback` | infra,perf | main | - |
| - | [#53131](https://github.com/sgl-project/sglang/pull/53131) `[Fix] [AMD] docker: Bump TileLang to v0.1.12 for apache-tvm-ffi 0.1.11` | bug,infra,rocm | main | - |
| - | [#53132](https://github.com/sgl-project/sglang/pull/53132) `[CI] mem_cache: Count the multicast gather copies as enqueued instead of profiled` | infra | main | - |
| - | [#53145](https://github.com/sgl-project/sglang/pull/53145) `[CI] [Intel] ci/xpu: Keep the HF token and shared caches away from PR jobs` | infra,nvidia | main | - |
| - | [#53147](https://github.com/sgl-project/sglang/pull/53147) `[Fix] scheduler: Count all non-idle time in the PD prefill busy counter` | bug,infra | main | - |
| - | [#53149](https://github.com/sgl-project/sglang/issues/53149) `Hybrid SWA + state radix cache: windows on state-less nodes outlive prompt-end checkpoint windows, causing ful` | perf | ? | - |
| - | [#53150](https://github.com/sgl-project/sglang/pull/53150) `[Fix] kernel_plugins: Offer the hybrid target verify's rows, verify scratch and auxiliary taps again` | bug,perf | main | - |
| - | [#53152](https://github.com/sgl-project/sglang/pull/53152) `[Feat] mem_cache: Build the Rust tree core from an empty index tensor instead of a device string` | infra | main | - |
| - | [#53153](https://github.com/sgl-project/sglang/pull/53153) `[Feat] pd: Answer a one-token request on the prefill server without a decode` | infra | main | - |
| - | [#53157](https://github.com/sgl-project/sglang/pull/53157) `[Test] Diffusion: Refresh Wan2.1 I2V LoRA H100 reference frames` | infra,nvidia,perf | main | - |
| - | [#53160](https://github.com/sgl-project/sglang/pull/53160) `[CI] cuda_graph: Compare the prebuilt-state line with its own rank's capture line` | infra | main | - |
| - | [#53171](https://github.com/sgl-project/sglang/pull/53171) `[Doc] cookbook: Rename the VLA section to Action Models and add a Robotics & Physical AI index` | perf | main | - |
| - | [#53174](https://github.com/sgl-project/sglang/pull/53174) `[Doc] skills: Rename the diffusion add-model skill to add-diffusion-model and align it with the new-model guid` | perf | main | - |
| - | [#53175](https://github.com/sgl-project/sglang/pull/53175) `[Doc] skills: Point the diffusion performance skill at the cookbook and keep the FlashInfer version check on` | infra,nvidia,perf | main | - |
| - | [#53177](https://github.com/sgl-project/sglang/issues/53177) `[Bug] Nemotron VL: every video request returns HTTP 500 on the default GPU video decode` |  | ? | - |
| - | [#53178](https://github.com/sgl-project/sglang/issues/53178) `[Bug] Nemotron 3.5 Super VL: video frames are resized to a 224 px square instead of the checkpoint's aspect-pr` |  | ? | - |
| - | [#53179](https://github.com/sgl-project/sglang/issues/53179) `[Bug] Nemotron VL: a text prompt with several images puts every image at the first placeholder` |  | ? | - |
| - | [#53185](https://github.com/sgl-project/sglang/pull/53185) `[Fix] attention: Size per-request tables from the req_to_token row width` | bug,nvidia | main | - |
| - | [#53187](https://github.com/sgl-project/sglang/pull/53187) `[Perf] [NVIDIA] kimi-k3: Run SP's side-stream reduce-scatter on 8 blocks` | nvidia,perf | main | - |
| - | [#53191](https://github.com/sgl-project/sglang/pull/53191) `[Chore] release: Cherry-pick the req_to_token row and attention table fixes to release/v1.0.0 (#52926, #53185,` | infra,nvidia | release/v1.0.0 | - |
| - | [#53195](https://github.com/sgl-project/sglang/pull/53195) `[CI] [MLU] workflows: Update runner group and labels` | infra | main | - |
| - | [#53196](https://github.com/sgl-project/sglang/pull/53196) `[Perf] kimi_k3: Enable the SP collective for 2-rank attention groups` | perf | main | - |
| - | [#53201](https://github.com/sgl-project/sglang/pull/53201) `[CI] permissions: set cooldown interval to 0 minutes for dlal-sgl` | infra | main | - |
| - | [#53212](https://github.com/sgl-project/sglang/pull/53212) `[Fix] kimi_k3: skip SP exit gather when PP>1 last stage has no embeds` | bug,infra | main | - |
| - | [#53213](https://github.com/sgl-project/sglang/pull/53213) `[Test] [NPU] deepseek-v4-pro: Raise prefill mem-fraction-static to 0.85` |  | main | - |
| - | [#53214](https://github.com/sgl-project/sglang/pull/53214) `[Fix] [NPU] kimi-k3: Fix graph capture with shared-expert overlap` | bug,infra,perf | main | - |
| - | [#53225](https://github.com/sgl-project/sglang/pull/53225) `[Fix] tests: Stabilize replay expiry and cover GigaChat4 streaming` | bug | main | - |
| - | [#53238](https://github.com/sgl-project/sglang/pull/53238) `[Fix] qsa: Give the indexer test fake the index_n_heads that _forward_impl reads` | bug | main | - |
| - | [#53241](https://github.com/sgl-project/sglang/pull/53241) `[CI] Diffusion: Guard free GPU memory during Wan request tests` | infra,perf | main | - |
| - | [#53249](https://github.com/sgl-project/sglang/pull/53249) `[Refactor] mem_cache: Own the req_to_token row width on the pool as row_width` | nvidia,perf | main | - |
| - | [#53253](https://github.com/sgl-project/sglang/pull/53253) `[Doc] cookbook: Add Qwen3.5 GB300 PP2 AgentX deployments / 补充 Qwen3.5 GB300 PP2 AgentX 部署` | nvidia | main | - |
| - | [#53259](https://github.com/sgl-project/sglang/pull/53259) `[Fix] test: Add missing moe runtime context to CPU graph fixture` | bug,infra | main | - |
| - | [#53280](https://github.com/sgl-project/sglang/pull/53280) `[Doc] cookbook: Pin the Qwen3.5 H200 AgentX lanes of InferenceX #5236 to its measured run` | infra,nvidia | main | - |
| - | [#53289](https://github.com/sgl-project/sglang/pull/53289) `[CI] inkling2: Run the vision attention unit test eagerly on aarch64 hosts` | infra | main | - |
| - | [#53293](https://github.com/sgl-project/sglang/pull/53293) `[Feat] disaggregation: Choose when a PD decode server streams the first token` | infra | main | - |
| - | [#53294](https://github.com/sgl-project/sglang/pull/53294) `[Feat] rust-server: Warm a VLM up with its image on both frontends, P/D prefill included` | infra | main | - |
| - | [#53296](https://github.com/sgl-project/sglang/pull/53296) `[Fix] disaggregation: Use row_width in decode Mamba pool tests` | bug,infra | main | - |
| - | [#53305](https://github.com/sgl-project/sglang/pull/53305) `[Doc] diffusion: Align the add-diffusion-model skill's BCG output check with the performance guide` | perf | main | - |
| - | [#53307](https://github.com/sgl-project/sglang/pull/53307) `[CI] diffusion: Keep the FlashInfer version check on in the BCG Z-Image tests` | infra,nvidia,perf | main | - |
| - | [#53312](https://github.com/sgl-project/sglang/pull/53312) `[Fix] diffusion: Warm up each BCG benchmark run at its own quality` | bug,infra,perf | main | - |
| - | [#53314](https://github.com/sgl-project/sglang/pull/53314) `[Refactor] attention: Derive each backend's KV table bounds once from the pool` | nvidia | main | - |
| - | [#53322](https://github.com/sgl-project/sglang/pull/53322) `[CI] [NPU] test: Require Mooncake for the DSV4-Flash 0731 W8A8 PD GPQA case` | infra,quant | main | - |
| - | [#53327](https://github.com/sgl-project/sglang/issues/53327) `[Bug] multimodal: grayscale JPEG decoded by nvJPEG keeps 1 channel and crashes the Gemma 4 scheduler (CMYK kee` | bug | ? | - |
| - | [#53339](https://github.com/sgl-project/sglang/pull/53339) `[Fix] spec/eagle: Size the FULL_MASK fallback from the req_to_token row width` | bug | release/v1.0.0 | - |
| - | [#53340](https://github.com/sgl-project/sglang/pull/53340) `[CI] speculative: Set _use_triton_accept_bonus on the DFlash ragged verify test worker` | infra | main | - |
| - | [#53341](https://github.com/sgl-project/sglang/issues/53341) `[CI] Nightly Docker images not published since 2026-11-22: build runners moirai-a10-runner-0 and labubu stoppe` | infra | ? | - |
| - | [#53348](https://github.com/sgl-project/sglang/pull/53348) `[Fix] attention: Size the remaining KV row bounds by the req_to_token row width` | bug,nvidia,perf | main | - |
| - | [#53365](https://github.com/sgl-project/sglang/pull/53365) `[Fix] [NPU] disaggregation: switch layer split transfer backend to mooncake` | bug,infra | main | - |
| - | [#53368](https://github.com/sgl-project/sglang/pull/53368) `[Perf] [NVIDIA] inkling2: SM120 low-M MoE routing and metadata` | infra,nvidia,perf | main | - |
| - | [#53369](https://github.com/sgl-project/sglang/pull/53369) `[Perf] [NVIDIA] inkling2: SM120 low-M MXFP8 MoE grouped GEMM and BF16 combine` | infra,nvidia,perf,quant | main | - |
| - | [#53370](https://github.com/sgl-project/sglang/pull/53370) `[Perf] [NVIDIA] inkling2: SM120 low-M NVFP4 MoE grouped GEMM and fused quant` | infra,nvidia,perf,quant | main | - |
| - | [#53390](https://github.com/sgl-project/sglang/pull/53390) `[Doc] cookbook: Refresh SemiAnalysis AgentX launches to InferenceX main 90afb027` |  | main | - |
| - | [#53392](https://github.com/sgl-project/sglang/pull/53392) `[Fix] kimi-k3: Allow the fake PD transfer backend under K3.1 DCP` | bug | main | - |
| - | [#53411](https://github.com/sgl-project/sglang/issues/53411) `[CI] test_flashmla_sched_meta.py fails on main: 'DeepseekSparseAttnBackend' object has no attribute 'max_kv_le` | infra,nvidia | ? | - |
| - | [#53412](https://github.com/sgl-project/sglang/pull/53412) `[Fix] dsa: Set max_kv_len in the FlashMLA graph test backend after #53314` | bug,infra,nvidia | main | - |
| - | [#53413](https://github.com/sgl-project/sglang/issues/53413) `[CI] diffusion: fast_hunyuan_video VAE decode ~1.8 s slower at quality="exact" since #50806 (H100 perf flake)` | infra,nvidia,perf | ? | - |
| - | [#53429](https://github.com/sgl-project/sglang/pull/53429) `[Doc] diffusion: Document offline Wan2.2 speech-to-video generation` | infra,perf | main | - |
| - | [#53430](https://github.com/sgl-project/sglang/pull/53430) `[Refactor] diffusion: Keep the MAGI-2 MoE layers with the DiT` | infra,perf | main | - |
| - | [#53435](https://github.com/sgl-project/sglang/pull/53435) `[Fix] CPU: Unlink shared memory after mapping` | bug,infra,perf | main | - |
| - | [#53444](https://github.com/sgl-project/sglang/pull/53444) `[Doc] cookbook: Add JoyAI-Image-Edit, FireRed-Image-Edit, and Hunyuan3D-2 pages` |  | main | - |
| - | [#53447](https://github.com/sgl-project/sglang/issues/53447) `[Bug] openai: a malformed legacy response_format.schema returns HTTP 500 instead of 400` |  | ? | - |
| - | [#53451](https://github.com/sgl-project/sglang/pull/53451) `[Test] [NPU] deepseek-v4-pro: Reduce the 1P1D 32P W4A8 GPQA prefill memory footprint` | perf | main | - |
| - | [#53452](https://github.com/sgl-project/sglang/pull/53452) `[Perf] diffusion/magi2: Run the text encoder on the GPU, streamed layer by layer` | infra,perf | main | - |
| - | [#53453](https://github.com/sgl-project/sglang/pull/53453) `[Refactor] attention: Rename length names that collide with the row-width vocabulary` |  | main | - |
| - | [#53460](https://github.com/sgl-project/sglang/pull/53460) `[CI] [NPU] docker: Bump sgl-kernel NPU tag to 2026.11.0.post16` | infra,perf | main | - |
| - | [#53461](https://github.com/sgl-project/sglang/issues/53461) `[CI] test_collectives.py::test_inkling2_fp32_oneshot_matches_multimem fails on main: assert None is not None w` | infra | ? | - |
| - | [#53462](https://github.com/sgl-project/sglang/issues/53462) `[CI] test_inkling2_fp32_oneshot_matches_multimem fails on main: one-shot buffer gets no multicast mapping on 4` | infra,nvidia | ? | - |
| - | [#53464](https://github.com/sgl-project/sglang/pull/53464) `[Refactor] mem_cache: Size every decode's write-ahead with one set of functions` |  | main | - |
| - | [#53465](https://github.com/sgl-project/sglang/pull/53465) `[Test] inkling2: Skip the FP32 one-shot all-reduce test below 4 ranks` |  | main | - |
| - | [#53468](https://github.com/sgl-project/sglang/pull/53468) `[Doc] [NPU] docs: update npu supported features` |  | main | - |
| - | [#53471](https://github.com/sgl-project/sglang/issues/53471) `[CI] check-changes fails on main: base-c-test-2-gpu-gb300 needs 2 shards but has only 1 test file` | bug,infra,nvidia | ? | - |
| - | [#53476](https://github.com/sgl-project/sglang/pull/53476) `[CI] dsv41: Split base accuracy evaluations into separate shards` | infra,risk | main | - |
| - | [#53480](https://github.com/sgl-project/sglang/issues/53480) `Optimization` | perf | ? | - |
| - | [#53483](https://github.com/sgl-project/sglang/pull/53483) `[CI] diffusion: Re-baseline fast_hunyuan_video for the eager VAE decode at quality=exact` | infra,perf | main | - |
| - | [#53485](https://github.com/sgl-project/sglang/issues/53485) `[CI] test_scheduler_recv_skipper.py fails on main: 'Scheduler' object has no attribute 'server_args'` | infra | ? | - |
| - | [#53486](https://github.com/sgl-project/sglang/pull/53486) `[Doc] [AMD] GLM-5.3: Add the MI355X FP8 DCP4 recipe for concurrency 16-24` | infra,quant,rocm | main | - |
| - | [#53491](https://github.com/sgl-project/sglang/pull/53491) `[Fix] minimax: Cap MSA-v1 decode plan pages at the indexer limit` | bug,infra | main | - |
| - | [#53492](https://github.com/sgl-project/sglang/pull/53492) `[Fix] test: Give the bare Scheduler server_args in test_scheduler_recv_skipper after #33111` | bug | main | - |
| - | [#53513](https://github.com/sgl-project/sglang/pull/53513) `[Test] hicache: Retain checkpoints for branching KL tests` | perf | main | - |
| - | [#53516](https://github.com/sgl-project/sglang/pull/53516) `[Doc] [NPU] cookbook: add Kimi K3.1 Pro A3 Series deployment` |  | main | - |
| - | [#53517](https://github.com/sgl-project/sglang/pull/53517) `[Test] [NPU] acc: detect the PR pipeline by workflow ref` | infra | main | - |
| - | [#53532](https://github.com/sgl-project/sglang/pull/53532) `[Test] inkling2: Add Inkling-2-Mini e2e test` |  | main | - |
| - | [#53546](https://github.com/sgl-project/sglang/pull/53546) `[Fix] ci: Skip short first-attempt runs of every event in the runner utilization scan` | bug,infra | main | - |
| - | [#53547](https://github.com/sgl-project/sglang/issues/53547) `[Bug] Qwen3.6-27B response_template loses the reasoning end token for counting and JSON Schema` |  | ? | - |
| - | [#53554](https://github.com/sgl-project/sglang/pull/53554) `[Fix] test: Stub flush_wrapper in the PP loop stage-capacity test` | bug | main | - |
| - | [#53557](https://github.com/sgl-project/sglang/pull/53557) `[Perf] [NVIDIA] inkling2: Gate low-M MXFP8 MoE grouped GEMM on SM121 to T=1` | nvidia,perf,quant | main | - |
| - | [#53594](https://github.com/sgl-project/sglang/pull/53594) `[CI] diffusion: Fix Python startup during model prefetch` | bug,infra,perf | main | - |
| - | [#53597](https://github.com/sgl-project/sglang/issues/53597) `[Bug] sampling: a custom_params that is not an object of scalars crashes the scheduler` | bug | ? | - |
| - | [#53602](https://github.com/sgl-project/sglang/pull/53602) `[Doc] cookbook: Refresh NEW tags on diffusion pages` | perf | main | - |
| - | [#53608](https://github.com/sgl-project/sglang/pull/53608) `[Test] custom-all-reduce: Pass get_all_reduce_config's spx keyword through the hier test stub` | infra | main | - |
| - | [#53617](https://github.com/sgl-project/sglang/issues/53617) `[Bug] round_bf16_to_fp32 turns NaN into 0 (or finite values) in the bit-exact diffusion and page2d RoPE Triton` | bug,perf,risk,rocm | ? | - |
| - | [#53632](https://github.com/sgl-project/sglang/pull/53632) `[Test] ci: Use loopback for single-node Mooncake and torchrun tests` | infra | main | - |
| - | [#53633](https://github.com/sgl-project/sglang/pull/53633) `[CI] lychee: Exclude x.com and deeplearning.ai from the nightly link check` | infra | main | - |
| - | [#53634](https://github.com/sgl-project/sglang/pull/53634) `[CI] coverage: Give the editable install time to build the Rust extensions` | infra | main | - |
| - | [#53642](https://github.com/sgl-project/sglang/pull/53642) `[CI] sgl-router: Ignore RUSTSEC-2026-0600 in cargo deny` | infra | main | - |

### sglang — Open / submitted (1031 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| - | [#51659](https://github.com/sgl-project/sglang/pull/51659) `[Fix] function_call: Default DeepSeek tool strictness to false` | bug | main | - |
| - | [#51660](https://github.com/sgl-project/sglang/pull/51660) `[Fix] openai: Accept ECMA regex patterns in non-strict tools` | bug | main | - |
| - | [#51663](https://github.com/sgl-project/sglang/pull/51663) `[Feat] qwen4_exp: Support --language-model-only` |  | main | - |
| - | [#51664](https://github.com/sgl-project/sglang/pull/51664) `[Fix] debug_utils: Update safetensors index size after model truncation` | bug,risk | main | - |
| - | [#51665](https://github.com/sgl-project/sglang/pull/51665) `[Fix] function_call: Support signed numeric/tuple literals and isolate invalid dict/arg AST nodes in PythonicD` | bug | main | - |
| - | [#51667](https://github.com/sgl-project/sglang/pull/51667) `[Refactor] scheduler: Split SchedulePolicy into per-policy rankers and SchedulePlanner` | infra,perf | main | - |
| - | [#51669](https://github.com/sgl-project/sglang/pull/51669) `[Fix] dsv41: Slice the fused low-ratio compressor's out-loc metadata to the live rows` | bug,perf | main | - |
| - | [#51672](https://github.com/sgl-project/sglang/pull/51672) `[Feat] Hy4: Add model and DFly speculative decoding support` | infra,perf | main | - |
| - | [#51674](https://github.com/sgl-project/sglang/pull/51674) `[Test] mem_cache: Test that a running chunk's checkpoint keeps retired window pages pending` |  | main | - |
| - | [#51675](https://github.com/sgl-project/sglang/pull/51675) `[Test] mem_cache: Test that multi-window and lazy COW-source early releases keep evicted pages pending` | infra | main | - |
| - | [#51677](https://github.com/sgl-project/sglang/issues/51677) `[Feature] Return per-token predictions from /v1/classify` | quant | ? | - |
| - | [#51679](https://github.com/sgl-project/sglang/pull/51679) `[Fix] RL: drain the device before sleep mode unmaps memory` | bug | main | - |
| - | [#51680](https://github.com/sgl-project/sglang/pull/51680) `[Perf] [NVIDIA] attention/qsa: Optimize BF16 QSA prefill for H20` | nvidia,perf | main | - |
| - | [#51681](https://github.com/sgl-project/sglang/pull/51681) `[Fix] dspark: Prevent Philox rounding from selecting a masked token` | bug,perf | main | - |
| - | [#51682](https://github.com/sgl-project/sglang/pull/51682) `[Fix] mem_cache: Carry running requests' window growth across admission passes` | bug | main | - |
| - | [#51685](https://github.com/sgl-project/sglang/pull/51685) `[Fix] mem_cache: Bound and price hybrid SWA + Mamba window retention when checkpoints stall` | bug,perf | main | - |
| - | [#51687](https://github.com/sgl-project/sglang/pull/51687) `[Perf] [NVIDIA] dsa: skip KPool scoring for short decode batches` | nvidia,perf | main | - |
| - | [#51689](https://github.com/sgl-project/sglang/pull/51689) `[Feat] [NPU] dcp: Support Kimi K3.1` | perf | main | - |
| - | [#51692](https://github.com/sgl-project/sglang/pull/51692) `[Fix] dspark: Stabilize blockwise rejection sampling under logit shifts` | bug,perf | main | - |
| - | [#51693](https://github.com/sgl-project/sglang/pull/51693) `[Feat] spec: Add mixed-window DFlash KV storage and context-boundary tails` | perf | main | - |
| - | [#51696](https://github.com/sgl-project/sglang/pull/51696) `[Feat] spec: Share DFlash drafts across attention-DP owners with TP cohorts` | perf | main | - |
| - | [#51697](https://github.com/sgl-project/sglang/pull/51697) `[Feat] spec: Capture DFlash cohort forwards separately from target verification` | perf | main | - |
| - | [#51698](https://github.com/sgl-project/sglang/pull/51698) `[Feat] disaggregation: Transfer typed DFlash KV between asymmetric TP layouts` | perf | main | - |
| - | [#51699](https://github.com/sgl-project/sglang/issues/51699) `[Bug] Sleep mode does not restore plain tensor attributes: only parameters and buffers survive release/resume` | infra | ? | - |
| - | [#51704](https://github.com/sgl-project/sglang/pull/51704) `[Feat] hicache: add Google Cloud Storage L3 backend` |  | main | - |
| - | [#51705](https://github.com/sgl-project/sglang/pull/51705) `[Feat] observability: classify HiCache storage transfer outcomes` | perf | main | - |
| - | [#51706](https://github.com/sgl-project/sglang/pull/51706) `[Perf] [CPU] model: Performance Optimization of Phi-4-multimodal-instruct on CPU` | infra,perf,quant | main | - |
| - | [#51708](https://github.com/sgl-project/sglang/pull/51708) `[Feat] [NPU] runtime: Add registered target and NextN megakernel bindings` | perf | main | - |
| - | [#51712](https://github.com/sgl-project/sglang/pull/51712) `[Feat] [NVIDIA] attention: Support Hopper DSA DCP with pooled index` | nvidia,perf | main | - |
| - | [#51713](https://github.com/sgl-project/sglang/pull/51713) `[Perf] [NVIDIA] attention: Shard pooled decode index rows across DCP ranks` | nvidia,perf | main | - |
| - | [#51714](https://github.com/sgl-project/sglang/pull/51714) `[Feat] [NVIDIA] attention: Shard the pooled DSA index cache across DCP ranks` | nvidia,perf | main | - |
| - | [#51722](https://github.com/sgl-project/sglang/pull/51722) `[Perf] kv-shard: Free sharded KV pages without a host sync` | perf | main | - |
| - | [#51723](https://github.com/sgl-project/sglang/pull/51723) `[Fix] utils: Honor configured temporary directories for downloads` | bug | main | - |
| - | [#51724](https://github.com/sgl-project/sglang/pull/51724) `[Feat] hicache: Back L2 with remote Grace memory` | perf | main | - |
| - | [#51726](https://github.com/sgl-project/sglang/issues/51726) `[Feature] diffusion/pi05: real-time chunking (RTC)` | perf | ? | - |
| - | [#51727](https://github.com/sgl-project/sglang/pull/51727) `[Feat] [Intel] giga-embeddings: Serve the bidirectional DeepSeek-V3 embedding model.` |  | main | - |
| - | [#51729](https://github.com/sgl-project/sglang/pull/51729) `[Feat] weight_cache: Implement load_diff: record_construction, export, install` | quant | main | - |
| - | [#51730](https://github.com/sgl-project/sglang/pull/51730) `[Feat] weight_cache: Serve and install a load-diff snapshot, always` | quant | main | - |
| - | [#51731](https://github.com/sgl-project/sglang/pull/51731) `[Fix] mem_cache: Make host-pool registration resilient to fragmented hosts` | bug | main | - |
| - | [#51732](https://github.com/sgl-project/sglang/pull/51732) `[Feat] nemotron-decision: Add shared-state packing` |  | main | - |
| - | [#51733](https://github.com/sgl-project/sglang/issues/51733) `[RFC] HiCache: Size and stage for unified memory (GB10 / DGX Spark)` |  | ? | - |
| - | [#51735](https://github.com/sgl-project/sglang/pull/51735) `[CI] [MUSA] release-whl-kernel: Support musa52 release and stack checks` | infra,perf | main | - |
| - | [#51740](https://github.com/sgl-project/sglang/issues/51740) `[Benchmark] Qwen3.8-27B-FP8 at 256K on one RTX 4090 48GB: 18-batch code review — SGLang 0.5.23 vs FastLLM 1.9.` | perf,quant | ? | - |
| - | [#51741](https://github.com/sgl-project/sglang/pull/51741) `[Fix] openai: Read the SGLANG_DEFAULT_THINKING env default in the explicit_thinking grammar gate` | bug | main | - |
| - | [#51742](https://github.com/sgl-project/sglang/pull/51742) `[Fix] disaggregation: Refuse a PD peer with another metadata buffer layout` | bug,infra,perf | main | - |
| - | [#51744](https://github.com/sgl-project/sglang/pull/51744) `[Feat] sampling: Return sampling logprobs and masks through two independent flags` | infra | jiajun/pd-aux-layout-check | - |
| - | [#51745](https://github.com/sgl-project/sglang/pull/51745) `[Feat] sampling: Omit the sampling fields for a request that filters nothing` | infra | jiajun/sampling-two-flags | - |
| - | [#51749](https://github.com/sgl-project/sglang/pull/51749) `[Feat] deepseek-v4.1: Support PD-prefill CP with BCG and bounded decoder replay` | infra | main | - |
| - | [#51751](https://github.com/sgl-project/sglang/pull/51751) `[Fix] [Ascend] dsa: Gather global Top-K rows for MTP seed export` | bug | main | - |
| - | [#51752](https://github.com/sgl-project/sglang/pull/51752) `[Fix] spec: DSpark simulated acceptance draws the stop-row bonus from the rejection residual (opt-in)` | bug,infra,perf | main | - |
| - | [#51757](https://github.com/sgl-project/sglang/pull/51757) `[Fix] [Intel] sarvam: Serve Sarvam-105B FP8 MLA on XPU` | bug,nvidia,quant | main | - |
| P0 | [#51758](https://github.com/sgl-project/sglang/pull/51758) `[Feat] [AMD] mori: Add the AMD_GEM custom memory pool for KV caches on ROCm` | rocm | main | - |
| - | [#51761](https://github.com/sgl-project/sglang/pull/51761) `[Perf] [NPU] dflash: Optimize Kimi K3.1 decode preparation on Ascend` | perf | main | - |
| - | [#51762](https://github.com/sgl-project/sglang/pull/51762) `[Fix] dflash: Avoid long-context OOM in verify page-table, custom-mask, and KV-materialize workspace` | bug,infra,perf | main | - |
| - | [#51764](https://github.com/sgl-project/sglang/pull/51764) `[Perf] hicache: skip the attention-TP/CP drain collective when the linker is idle` | perf | main | - |
| - | [#51774](https://github.com/sgl-project/sglang/pull/51774) `[Perf] diffusion/loader: Prefetch checkpoint files into the page cache during startup` | perf | main | - |
| - | [#51781](https://github.com/sgl-project/sglang/pull/51781) `[Feat] linker: support pipeline parallelism in prefetch mode` | perf | main | - |
| - | [#51782](https://github.com/sgl-project/sglang/pull/51782) `[Feat] linker: support pipeline parallelism in layer-wise mode` | perf | main | - |
| - | [#51785](https://github.com/sgl-project/sglang/pull/51785) `[Chore] disaggregation: Remove unused pre_lens list in prepare_for_prebuilt` |  | main | - |
| - | [#51813](https://github.com/sgl-project/sglang/pull/51813) `[Feat] linker: support persistent CUDA IPC registration for Mooncake linker` | nvidia | main | - |
| - | [#51814](https://github.com/sgl-project/sglang/pull/51814) `[Fix] kernels: Fix CuTe DSL GDN dtypes, strides, and input validation` | bug,infra,perf | main | - |
| - | [#51815](https://github.com/sgl-project/sglang/pull/51815) `[Perf] [NVIDIA] gdn: Prefer Triton when prefill graph capture is eligible` | infra,nvidia,perf,rocm | main | - |
| - | [#51819](https://github.com/sgl-project/sglang/pull/51819) `[Perf] moe: Align ModelOpt FP8 intermediate weights for Triton` | infra,perf,quant,rocm | main | - |
| - | [#51823](https://github.com/sgl-project/sglang/pull/51823) `[Fix] pd: Wait for the forward before transferring intermediate PP prefill chunks` | bug | main | - |
| - | [#51824](https://github.com/sgl-project/sglang/pull/51824) `[Perf] pp: Forward requests and transfer outcomes before the PP prefill launch` | perf | main | - |
| P1 | [#51826](https://github.com/sgl-project/sglang/pull/51826) `[Perf] [AMD] diffusion: Pass strided Q/K/V to aiter varlen attention without copying` | perf,rocm | main | - |
| - | [#51827](https://github.com/sgl-project/sglang/issues/51827) `[Bug] GLM-5.3-Flash PD decode with MTP and attention TP > 1 fails the PD warmup: `assert seq_lens.shape[0] >= ` |  | ? | - |
| - | [#51830](https://github.com/sgl-project/sglang/pull/51830) `[Fix] dsa: Skip MLP-sync padded key rows in the kpool decode compress-write` | bug | main | - |
| - | [#51831](https://github.com/sgl-project/sglang/pull/51831) `[Perf] [XPU] gdn: avoid prefill projection copies` | nvidia,perf | main | - |
| - | [#51832](https://github.com/sgl-project/sglang/issues/51832) `SGLang: /configure_logging dump folder is not validated, enabling arbitrary-path file writes` |  | ? | - |
| - | [#51833](https://github.com/sgl-project/sglang/issues/51833) `SGLang: structured output parameters are compiled without length or complexity limits, enabling denial of serv` |  | ? | - |
| - | [#51834](https://github.com/sgl-project/sglang/issues/51834) `SGLang: stop_regex is evaluated on the scheduler thread, so a crafted regex blocks all decoding for minutes` |  | ? | - |
| - | [#51835](https://github.com/sgl-project/sglang/issues/51835) `SGLang: max_new_tokens and n have no server-side upper bounds, so one request can monopolize the scheduler` |  | ? | - |
| - | [#51836](https://github.com/sgl-project/sglang/issues/51836) `SGLang: /slow_down accepts an unbounded sleep value without authentication, stalling every subsequent inferenc` |  | ? | - |
| - | [#51837](https://github.com/sgl-project/sglang/issues/51837) `SGLang: multimodal requests accept unvalidated local file paths, enabling server-side arbitrary file reads` |  | ? | - |
| - | [#51838](https://github.com/sgl-project/sglang/pull/51838) `[Feat] dspark-dflash: Sample greedy drafts at temperature 1 by default under simulated acceptance` | infra,perf | main | - |
| - | [#51839](https://github.com/sgl-project/sglang/pull/51839) `[Fix] speculative: Prune quantized lm_head rows for --speculative-token-map` | bug,quant | main | - |
| - | [#51840](https://github.com/sgl-project/sglang/pull/51840) `[Doc] encoders: Document position_ids in the Qwen2.5-VL forward docstring` | perf | main | - |
| - | [#51841](https://github.com/sgl-project/sglang/pull/51841) `[Feat] [PPU] monokernels: Add the T-Head SAIL monokernel backend` | infra,perf | main | - |
| - | [#51842](https://github.com/sgl-project/sglang/pull/51842) `[Perf] [NVIDIA] kernels: Add fused SiLU-and-mul per-token FP8 quantization JIT kernel` | nvidia,perf,quant | main | - |
| - | [#51844](https://github.com/sgl-project/sglang/pull/51844) `[Perf] dflash: Write greedy results directly to the output buffer` | perf | main | - |
| - | [#51845](https://github.com/sgl-project/sglang/pull/51845) `[Perf] hicache: Coalesce contiguous staged write-back copies` | perf | main | - |
| - | [#51846](https://github.com/sgl-project/sglang/issues/51846) `[Feature] Rust bench: allow a constant-interval (and tunable-burstiness) arrival process` | perf | ? | - |
| - | [#51847](https://github.com/sgl-project/sglang/pull/51847) `[Perf] [NVIDIA] quantization: Add tuned channelwise FP8 GEMM tile configs for RTX PRO 6000 Blackwell Max-Q` | infra,nvidia,perf,quant | main | - |
| - | [#51848](https://github.com/sgl-project/sglang/pull/51848) `[Feat] bench: add --qps-fixed-interval for constant-rate open-loop load` | perf | main | - |
| - | [#51850](https://github.com/sgl-project/sglang/issues/51850) `[Bug] CLI misclassifies remote diffusion pipelines with only a modular index` | perf | ? | - |
| - | [#51851](https://github.com/sgl-project/sglang/pull/51851) `[Fix] cli: Detect remote diffusion pipelines with a modular index` | bug,perf | main | - |
| - | [#51852](https://github.com/sgl-project/sglang/pull/51852) `[Perf] dsv41: Bound request-window query JIT variants` | perf | main | - |
| - | [#51853](https://github.com/sgl-project/sglang/issues/51853) `[Perf] DSv4.1 on Hopper: stabilize mixed-prefill TTFT and small-batch decode latency` | nvidia,perf | ? | - |
| - | [#51854](https://github.com/sgl-project/sglang/pull/51854) `[Perf] [NPU] dsa: Token-sharded residual stream under DCP (opt-in)` | perf | main | - |
| - | [#51855](https://github.com/sgl-project/sglang/pull/51855) `[Fix] sglang-server: Preserve tool preamble phases in terminal Responses events` | bug | main | - |
| - | [#51859](https://github.com/sgl-project/sglang/pull/51859) `[Fix] sglang-server: Return the served model for Responses requests` | bug | main | - |
| - | [#51861](https://github.com/sgl-project/sglang/issues/51861) `[Bug] Gemma 4 FA4 image masks ignore sliding_layers_only on full-attention layers` | nvidia | ? | - |
| - | [#51862](https://github.com/sgl-project/sglang/pull/51862) `[Fix] weight_exporter: Return failure for an uninitialized send group instead of crashing` | bug | main | - |
| - | [#51863](https://github.com/sgl-project/sglang/pull/51863) `[Fix] sgl-router: Preserve Responses input_image options in convert_content` | bug | main | - |
| - | [#51864](https://github.com/sgl-project/sglang/pull/51864) `[Fix] serving: Validate /slow_down forward_sleep_time (finite, capped)` | bug | main | - |
| - | [#51868](https://github.com/sgl-project/sglang/pull/51868) `[Perf] attention: Capture translated FA3 verify metadata in the decode graph` | nvidia,perf | main | - |
| - | [#51869](https://github.com/sgl-project/sglang/pull/51869) `[Perf] mem_cache: Share speculative conv windows in unified-memory scratch` | perf | main | - |
| - | [#51870](https://github.com/sgl-project/sglang/pull/51870) `[Perf] mem_cache: Cut unified-memory decode-step host work` | perf | main | - |
| - | [#51871](https://github.com/sgl-project/sglang/pull/51871) `[Perf] dflash: Fuse draft block gathering and KV translation` | perf | main | - |
| - | [#51872](https://github.com/sgl-project/sglang/pull/51872) `[Perf] dflash: Store committed draft KV in the norm/RoPE kernel (unified memory)` | perf | main | - |
| - | [#51873](https://github.com/sgl-project/sglang/pull/51873) `[Perf] dflash: Skip device preparation when decode reservations fit` | perf | main | - |
| - | [#51874](https://github.com/sgl-project/sglang/pull/51874) `[Fix] mem_cache: Size the non-PD hybrid pool's spec scratch by the padded verify batch` | bug | main | - |
| - | [#51875](https://github.com/sgl-project/sglang/issues/51875) `HiCache write-through issues one host copy per token with `page_first` and a small page size` |  | ? | - |
| P1 | [#51876](https://github.com/sgl-project/sglang/pull/51876) `[Perf] hicache: Merge adjacent host pages in the staged page_first write` | perf | main | - |
| - | [#51877](https://github.com/sgl-project/sglang/pull/51877) `[Feat] distributed: Exact reduce-scatter for deterministic inference` |  | main | - |
| - | [#51878](https://github.com/sgl-project/sglang/pull/51878) `[Feat] [NPU] moe: Add eager Paged Experts support on Ascend` |  | main | - |
| - | [#51879](https://github.com/sgl-project/sglang/pull/51879) `[Fix] [SM120] diffusion: Requantize dense block-FP8 weights to UE8M0 when DeepGEMM runs them` | bug,nvidia,perf,quant | main | - |
| - | [#51884](https://github.com/sgl-project/sglang/pull/51884) `[Fix] gemma4: Scope FA4 image masks to sliding-window layers` | bug,infra,nvidia | main | - |
| - | [#51887](https://github.com/sgl-project/sglang/pull/51887) `[Fix] model_loader: Wire SGLANG_CPU_QUANTIZATION into DefaultModelLoader and quantize in-place on device` | bug,quant | main | - |
| - | [#51888](https://github.com/sgl-project/sglang/pull/51888) `[Perf] Inkling2: add opt-in small tiles for routed NVFP4 GEMMs` | nvidia,perf,quant | main | - |
| - | [#51896](https://github.com/sgl-project/sglang/issues/51896) `[Feature] Inkling 2 on SM12x (GB10 / DGX Spark): three SM100/multicast gates keep it off; the GPU has the kern` | nvidia,perf | ? | - |
| - | [#51898](https://github.com/sgl-project/sglang/pull/51898) `Npu dcp extend kv prefetch` |  | main | - |
| - | [#51901](https://github.com/sgl-project/sglang/issues/51901) `[Bug] Hybrid models at --hybrid-cache-checkpoints-level 2: an identical repeat restores 0 tokens when the prev` | perf | ? | - |
| - | [#51902](https://github.com/sgl-project/sglang/issues/51902) `[Bug] Hybrid models: no fork-point Mamba checkpoint when the fork lies in a prefill chunk that starts off the ` |  | ? | - |
| - | [#51905](https://github.com/sgl-project/sglang/pull/51905) `Npu dcp extend kv prefetch rebased` |  | main | - |
| - | [#51906](https://github.com/sgl-project/sglang/pull/51906) `[Fix] sgl-router: Learn the KV block-hash mode from published events` | bug | main | - |
| - | [#51911](https://github.com/sgl-project/sglang/pull/51911) `[Perf] [SM120] moe: Fuse SiTU for large Triton MoE batches` | nvidia,perf,rocm | main | - |
| P1 | [#51915](https://github.com/sgl-project/sglang/pull/51915) `[Fix] scheduler: Keep chunked prefill cuts on the QSA compress grid` | bug | main | - |
| - | [#51931](https://github.com/sgl-project/sglang/pull/51931) `[Refactor] [NVIDIA] bf16-gemm: Run the cute_ext GEMM from FlashInfer` | nvidia,perf | main | - |
| P1 | [#51941](https://github.com/sgl-project/sglang/pull/51941) `[Fix] [AMD] attention: preserve DCP LSE through prefill graph wrappers` | bug,infra,rocm | main | - |
| - | [#51942](https://github.com/sgl-project/sglang/pull/51942) `[Fix] disaggregation: Clamp routed_experts_start_len to prompt length on PD decode` | bug,infra | main | - |
| - | [#51944](https://github.com/sgl-project/sglang/pull/51944) `[Fix] mamba: Align chunked prefill cuts ahead of mamba_branching_seqlen` | bug | main | - |
| - | [#51947](https://github.com/sgl-project/sglang/pull/51947) `[Fix] kernels: Acquire the DSMEM mailbox barriers of inkling2_attn_res and the split-K GEMM epilogue at cluste` | bug,perf | main | - |
| - | [#51950](https://github.com/sgl-project/sglang/pull/51950) `[Fix] hicache: Account for pending writes in fast_file min_free_space check` | bug | main | - |
| - | [#51952](https://github.com/sgl-project/sglang/pull/51952) `[Perf] scheduler: Send a finished request's final output before its KV release` | infra,perf | main | - |
| - | [#51955](https://github.com/sgl-project/sglang/pull/51955) `[Fix] hicache: Account for pending writes in file backend min_free_space check` | bug | main | - |
| - | [#51956](https://github.com/sgl-project/sglang/pull/51956) `[Fix] granite: backend-dependent sliding-window off-by-1 size error` | bug | main | - |
| - | [#51959](https://github.com/sgl-project/sglang/pull/51959) `[Perf] kernels: Persist the CuTe DSL GDN/KDA decode kernels in the CuTe AOT cache` | perf | main | - |
| - | [#51963](https://github.com/sgl-project/sglang/pull/51963) `[Feat] inkling2: Honor --init-expert-location for static expert placement` |  | main | - |
| - | [#51968](https://github.com/sgl-project/sglang/pull/51968) `[Fix] hicache: Scope HiCacheFile.clear() to owned suffixes and handle unlin…` | bug | main | - |
| - | [#51970](https://github.com/sgl-project/sglang/pull/51970) `[Fix] pd: Fail a prefill room whose KV transfer never ends (default off)` | bug,infra | main | - |
| - | [#51975](https://github.com/sgl-project/sglang/pull/51975) `[Fix] hicache: Let every CP rank write its legacy MLA pages` | bug | main | - |
| - | [#51976](https://github.com/sgl-project/sglang/pull/51976) `[Perf] [NVIDIA] qsa: FlashInfer prims-ts sparse decode attention backend (opt-in)` | infra,nvidia,perf | main | - |
| - | [#51980](https://github.com/sgl-project/sglang/issues/51980) `[Bug] PD disaggregation (NIXL): a decode request that reuses a live `bootstrap_room` gets the other request's ` |  | ? | - |
| - | [#51982](https://github.com/sgl-project/sglang/pull/51982) `[Fix] diffusion/qvg: Import quant-videogen under Triton 3.9` | bug,infra,perf,quant,rocm | em-dreyer/torch215-cu134 | - |
| - | [#51984](https://github.com/sgl-project/sglang/pull/51984) `[Perf] nemotron_h: Precompile Mamba2 prefill kernels before serving` | infra,perf | main | - |
| - | [#51986](https://github.com/sgl-project/sglang/pull/51986) `[Perf] pd: Allow the KV transfer wait-poll under speculative prefill` | infra,perf | main | - |
| - | [#51988](https://github.com/sgl-project/sglang/pull/51988) `[Perf] scheduler: Freeze the GC heap every N batches on a busy scheduler (default off)` | perf | main | - |
| - | [#51989](https://github.com/sgl-project/sglang/pull/51989) `[Perf] muse_spark: Enable the split-BF16 router on Blackwell` | nvidia,perf | main | - |
| - | [#51990](https://github.com/sgl-project/sglang/issues/51990) `[Bug] Dual-stream MoE blocks read the MoE input on one stream while the in-place triton runner overwrites it o` | rocm | ? | - |
| P1 | [#51991](https://github.com/sgl-project/sglang/pull/51991) `[Fix] moe: make FusedMoE out of place by default (dual-stream shared-expert race)` | bug,perf,risk | main | - |
| - | [#51992](https://github.com/sgl-project/sglang/pull/51992) `[Feat] molmo2: Support Molmo2 image input` |  | main | - |
| - | [#51993](https://github.com/sgl-project/sglang/pull/51993) `[Fix] dsa: Align DP token counts to attention TP in cal_padded_tokens` | bug | main | - |
| - | [#51996](https://github.com/sgl-project/sglang/issues/51996) `[Bug] HiCache backup of oversized request evicts all host-cached prefixes before giving up` |  | ? | - |
| - | [#51997](https://github.com/sgl-project/sglang/pull/51997) `[Test] kernels: Cover the Hy4 iHC fused post+pre+RMSNorm paths` | infra,perf | main | - |
| - | [#51998](https://github.com/sgl-project/sglang/pull/51998) `[Fix] [AMD] tlx: Accept llvm_cl_opts on ROCm Triton 3.8 in add_missing_hip_options` | bug,perf,rocm | main | - |
| - | [#52000](https://github.com/sgl-project/sglang/pull/52000) `[CI] metrics: Record test metrics as structured JSON, printed by a ci-metrics job` | infra | main | - |
| - | [#52003](https://github.com/sgl-project/sglang/pull/52003) `[Fix] sgl-router: Bound decoded reasoning state per Responses request` | bug | main | - |
| - | [#52004](https://github.com/sgl-project/sglang/pull/52004) `[Fix] sgl-router: Normalize nested worker errors on the Responses route` | bug | main | - |
| - | [#52005](https://github.com/sgl-project/sglang/pull/52005) `[Fix] sgl-router: Reject worker replies without a chat completion` | bug | main | - |
| - | [#52006](https://github.com/sgl-project/sglang/pull/52006) `[Fix] sgl-router: Reject explicit storage on stateless Responses requests` | bug | main | - |
| - | [#52007](https://github.com/sgl-project/sglang/pull/52007) `[Fix] sgl-router: Return a JSON error for oversized Responses requests` | bug | main | - |
| - | [#52008](https://github.com/sgl-project/sglang/pull/52008) `[Perf] sgl-router: Release converted Responses input before dispatch` | infra,perf | main | - |
| - | [#52009](https://github.com/sgl-project/sglang/pull/52009) `[Fix] sgl-router: Preserve assistant phase boundaries in Responses history` | bug | main | - |
| - | [#52010](https://github.com/sgl-project/sglang/pull/52010) `[Fix] sgl-router: Preserve unfinished parallel tool call statuses` | bug | main | - |
| - | [#52011](https://github.com/sgl-project/sglang/pull/52011) `[Fix] sgl-router: Retain buffered Responses text when a stream fails` | bug | main | - |
| - | [#52013](https://github.com/sgl-project/sglang/pull/52013) `[Fix] sgl-router: Disambiguate repeated tool call IDs in Responses` | bug | main | - |
| - | [#52014](https://github.com/sgl-project/sglang/pull/52014) `[Fix] sgl-router: Set assistant phases on Responses output messages` | bug | main | - |
| - | [#52015](https://github.com/sgl-project/sglang/pull/52015) `[Fix] sgl-router: Honor remembered image placement in reorg cache routing` | bug,perf | main | - |
| - | [#52016](https://github.com/sgl-project/sglang/pull/52016) `[Fix] sgl-router: Keep input_image chat parts on the multimodal path` | bug | main | - |
| - | [#52017](https://github.com/sgl-project/sglang/pull/52017) `[Fix] sgl-router: Require an eligible media owner for the cache floor exemption` | bug,perf | main | - |
| - | [#52018](https://github.com/sgl-project/sglang/pull/52018) `[Fix] sgl-router: Exclude image routing tags from request token counts` | bug | main | - |
| - | [#52019](https://github.com/sgl-project/sglang/pull/52019) `[Perf] sgl-router: Reuse the media placement chain for DP rank recording` | perf | main | - |
| - | [#52020](https://github.com/sgl-project/sglang/pull/52020) `[Fix] sgl-router: Honor media rendezvous for short image prompts` | bug | main | - |
| - | [#52021](https://github.com/sgl-project/sglang/pull/52021) `[Fix] sglang-server: Order cross-DP weight updates through DP rank 0's listener` | bug | main | - |
| - | [#52022](https://github.com/sgl-project/sglang/pull/52022) `[Fix] hicache: Skip host eviction when a KV backup exceeds host pool capacity` | bug,perf | main | - |
| - | [#52025](https://github.com/sgl-project/sglang/pull/52025) `[Fix] weight_cache: Free view-held cycles before vmm_fd packing and report retained originals` | bug,quant | main | - |
| - | [#52026](https://github.com/sgl-project/sglang/pull/52026) `[Fix] scheduler: Warn when the KV pool clips an explicit max_new_tokens` | bug | main | - |
| - | [#52028](https://github.com/sgl-project/sglang/pull/52028) `[Fix] scheduler: Apply each control request in the same step on every attention-DP group` | bug | main | - |
| P1 | [#52029](https://github.com/sgl-project/sglang/pull/52029) `[Perf] [NVIDIA] moe/mlp: Fuse SiLU-and-mul with blockwise FP8 quant in Triton MoE and Qwen2MoeMLP` | nvidia,perf,quant,rocm | main | - |
| - | [#52031](https://github.com/sgl-project/sglang/issues/52031) `[Bug] update_weights_from_disk: the rollback after a failed load reloads the new checkpoint, not the original` |  | ? | - |
| - | [#52032](https://github.com/sgl-project/sglang/pull/52032) `[Fix] update_weights_from_disk: Roll back to the checkpoint served before a failed load` | bug | main | - |
| - | [#52036](https://github.com/sgl-project/sglang/pull/52036) `[Feat] scheduler: Make schedule_conservativeness live in set_internal_state` |  | main | - |
| - | [#52037](https://github.com/sgl-project/sglang/pull/52037) `[Feat] scheduler: Make schedule_policy live in set_internal_state` |  | main | - |
| - | [#52038](https://github.com/sgl-project/sglang/pull/52038) `[Perf] dsa: Fuse no-RoPE index-K norm and FP8 cache store on SM120` | infra,nvidia,perf,quant,rocm | main | - |
| - | [#52040](https://github.com/sgl-project/sglang/issues/52040) `SGLang: multimodal chunking parameters have no upper bound, enabling CPU and memory exhaustion from a single r` |  | ? | - |
| - | [#52041](https://github.com/sgl-project/sglang/issues/52041) `SGLang: stop_regex passes validation but a 24-byte pattern causes MemoryError that escapes the safety net and ` |  | ? | - |
| - | [#52043](https://github.com/sgl-project/sglang/pull/52043) `[Feat] apertus: Add Apertus 1.5 multimodal support` |  | main | - |
| - | [#52046](https://github.com/sgl-project/sglang/pull/52046) `[Perf] dsa: Fuse KPool query Hadamard and FP8 gate quantization on SM120` | nvidia,perf,quant | main | - |
| - | [#52047](https://github.com/sgl-project/sglang/pull/52047) `[Perf] [NVIDIA] qwen3_5: Fuse GDN RMSNormGated and attention sigmoid_mul with blockwise FP8 quant` | infra,nvidia,perf,quant | main | - |
| - | [#52049](https://github.com/sgl-project/sglang/pull/52049) `[Feat] weight_cache: Serve the speculative decoding draft` |  | main | - |
| - | [#52053](https://github.com/sgl-project/sglang/pull/52053) `[Doc] [AMD] dsv41: Align MI355X agentic recipes with InferenceX #5034` | rocm | main | - |
| P0 | [#52055](https://github.com/sgl-project/sglang/pull/52055) `[Fix] [AMD] dsa: Reuse one buffer for the FlyDSL prefill indexer logits` | bug,rocm | main | - |
| P1 | [#52056](https://github.com/sgl-project/sglang/pull/52056) `[Fix] disaggregation: Bind a bootstrap room to the request that claims it` | bug | main | - |
| - | [#52057](https://github.com/sgl-project/sglang/pull/52057) `[Fix] comparator: Preserve _dim_names across concat_steps and smart token aligners` | bug | main | - |
| - | [#52058](https://github.com/sgl-project/sglang/pull/52058) `[Fix] diffusion: Reserve streaming headroom before pinning layerwise weights` | bug,perf | main | - |
| - | [#52061](https://github.com/sgl-project/sglang/pull/52061) `[Fix] triton: Add constexpr wrapping for next_power_of_2 and avoid double wrapping` | bug,infra,perf,rocm | main | - |
| - | [#52062](https://github.com/sgl-project/sglang/pull/52062) `[Feat] gdn: Support compact ragged speculative verify with ReplaySSM` | perf | main | - |
| - | [#52063](https://github.com/sgl-project/sglang/pull/52063) `[Perf] [NVIDIA] moe: Use BLOCK_SIZE_K 64 in the default unquantized fused MoE tile on sm120` | nvidia,perf,quant | main | - |
| - | [#52065](https://github.com/sgl-project/sglang/pull/52065) `[Fix] weight-update: Keep GLM-4.7-Flash QKV-A halves across buckets` | bug | main | - |
| - | [#52067](https://github.com/sgl-project/sglang/pull/52067) `[Perf] [NPU] dsa: Shard PCP prefill queries across attention TP ranks` | perf | main | - |
| P1 | [#52070](https://github.com/sgl-project/sglang/pull/52070) `[Feat] [NVIDIA] dsa: Add an opt-in NVFP4 MLA KV cache for prims_ts (--kv-cache-dtype nvfp4_ds_mla)` | nvidia,perf,quant | main | - |
| - | [#52075](https://github.com/sgl-project/sglang/pull/52075) `[Perf] dsv4: Shard Hopper dense candidate prefill indexers` | nvidia,perf | main | - |
| - | [#52078](https://github.com/sgl-project/sglang/pull/52078) `[Fix] benchmark: Report empty serving workloads before warmup` | bug,perf | main | - |
| - | [#52082](https://github.com/sgl-project/sglang/pull/52082) `[Fix] [NVIDIA] mem_cache: Keep the fp8 KV cache for DFLASH fa4 drafts on SM90` | bug,infra,nvidia,perf,quant | main | - |
| - | [#52086](https://github.com/sgl-project/sglang/pull/52086) `[Perf] [AMD] muse-spark: Faster DFlash draft host path and lighter monokernel steps on gfx950` | perf,rocm | main | - |
| - | [#52088](https://github.com/sgl-project/sglang/pull/52088) `[Perf] diffusion/minimax_h3: decode VAE image frames into a cached pinned host buffer` | infra,perf | main | - |
| - | [#52089](https://github.com/sgl-project/sglang/pull/52089) `[Feat] multimodal: Support glob matching in allowed media domains` |  | main | - |
| - | [#52090](https://github.com/sgl-project/sglang/issues/52090) `SGLang: /parse_function_call triggers catastrophic regex backtracking in tool call detectors, blocking the eve` |  | ? | - |
| - | [#52091](https://github.com/sgl-project/sglang/issues/52091) `SGLang: /get_weights_by_name materializes the full weight tensor before truncation, enabling memory exhaustion` | risk | ? | - |
| - | [#52092](https://github.com/sgl-project/sglang/pull/52092) `[Fix] models: Truncate inspected weights before materialization` | bug,risk | main | - |
| - | [#52093](https://github.com/sgl-project/sglang/pull/52093) `[Fix] longcat: Preserve fused weight halves across update buckets` | bug,perf | main | - |
| - | [#52094](https://github.com/sgl-project/sglang/pull/52094) `[Perf] [NVIDIA] mlp: Wire fused SiLU-and-mul per-token FP8 quant into DenseSiluAndMulQuant` | nvidia,perf,quant | main | - |
| - | [#52095](https://github.com/sgl-project/sglang/pull/52095) `[Perf] kernels: Vectorize CuTe DSL GDN decode kernel and support BF16/FP16 state pools` | perf | main | - |
| - | [#52097](https://github.com/sgl-project/sglang/pull/52097) `[Fix] diffusion: decode each VAE tile through spatial-parallel decode` | bug,perf | main | - |
| - | [#52098](https://github.com/sgl-project/sglang/pull/52098) `[Feat] qwen3: opt-in HF-compatible numerics for the diffusion text encoder` | perf | main | - |
| - | [#52099](https://github.com/sgl-project/sglang/pull/52099) `[Feat] ovis-image: native Ovis-Image DiT (1/3)` | perf | main | - |
| - | [#52100](https://github.com/sgl-project/sglang/pull/52100) `[Feat] ovis-image: pipeline, serving, and cookbook (2/3)` | perf | main | - |
| - | [#52101](https://github.com/sgl-project/sglang/pull/52101) `[Feat] ovis-image: keep TP and Ulysses on the reference numerics (3/3)` | perf | main | - |
| - | [#52102](https://github.com/sgl-project/sglang/pull/52102) `[Fix] multimodal: Bound request-supplied dynamic patch caps` | bug | main | - |
| - | [#52103](https://github.com/sgl-project/sglang/pull/52103) `[Fix] function_call: Merge combinator and $ref properties in get_schema_properties` | bug | main | - |
| - | [#52104](https://github.com/sgl-project/sglang/pull/52104) `[Fix] hicache: Agree on write-through backups across pipeline stages` | bug,perf | main | - |
| - | [#52106](https://github.com/sgl-project/sglang/pull/52106) `[Fix] profile_merger: Fix ProfileMerger handling of events without pid/args and TP directory paths` | bug | main | - |
| - | [#52107](https://github.com/sgl-project/sglang/pull/52107) `[Perf] [NPU] qwen3.8-flash-next: Optimize sparse attention and prefill on A3` | perf | main | - |
| - | [#52110](https://github.com/sgl-project/sglang/pull/52110) `[Fix] parser: Route reasoning prefixes consistently across stream chunks` | bug | main | - |
| - | [#52128](https://github.com/sgl-project/sglang/pull/52128) `[Fix] scheduler: sync grammar before launching mixed step under overlap spec decoding` | bug,perf | main | - |
| - | [#52129](https://github.com/sgl-project/sglang/pull/52129) `[Perf] http: Serialize tokenize responses in one pass` | perf | main | - |
| - | [#52130](https://github.com/sgl-project/sglang/pull/52130) `[Perf] function_call: Buffer non-string ERNIE tool parameters in chunks` | perf | main | - |
| - | [#52131](https://github.com/sgl-project/sglang/pull/52131) `[Perf] multimodal: Vectorize ERNIE video position construction` | perf | main | - |
| - | [#52138](https://github.com/sgl-project/sglang/pull/52138) `[Perf] multimodal: Token-bucketed ViT CUDA graphs for Qwen3-VL and Qwen3.5` | nvidia,perf | main | - |
| - | [#52139](https://github.com/sgl-project/sglang/pull/52139) `[Fix] dcp: fix prefix selection for mixed-batch rows` | bug | main | - |
| - | [#52143](https://github.com/sgl-project/sglang/pull/52143) `[Perf] mem_cache: Cut unified-memory relocation cost once the pool fills` | perf | main | - |
| - | [#52148](https://github.com/sgl-project/sglang/pull/52148) `[Perf] qwen3-omni/asr: Batch uneven audio and replay the audio tower from CUDA graphs` | nvidia,perf | main | - |
| - | [#52153](https://github.com/sgl-project/sglang/pull/52153) `[Fix] siglip: Use the checkpoint's hidden_act instead of QuickGELU` | bug | main | - |
| - | [#52156](https://github.com/sgl-project/sglang/pull/52156) `[Test] [CPU] cpu-graph: Give the graph-setup exec mock a moe namespace` |  | main | - |
| - | [#52181](https://github.com/sgl-project/sglang/pull/52181) `[Perf] gemma4: Replay the audio encoder from frame-bucket CUDA graphs` | nvidia,perf | main | - |
| - | [#52191](https://github.com/sgl-project/sglang/issues/52191) `[Bug] Diffusion orchestrator: deeply nested result frame escapes per-request handler and stops routing loop` | perf | ? | - |
| - | [#52197](https://github.com/sgl-project/sglang/pull/52197) `[Fix] pp: Wait a stage's un-waited gloo sends before the torch profiler stops (AsyncPP 2/9)` | bug,perf | main | - |
| - | [#52198](https://github.com/sgl-project/sglang/pull/52198) `[Feat] pp: Receive PP host messages ahead on a thread; split recv_tensor_dict's host half (AsyncPP 3/9)` | infra | main | - |
| - | [#52199](https://github.com/sgl-project/sglang/pull/52199) `[Feat] pp: Choose the layer split at boot from each GPU's measured speed (AsyncPP 9/9)` | perf | main | - |
| - | [#52202](https://github.com/sgl-project/sglang/pull/52202) `[Fix] dflash: Include verify block in compact draft seq_lens_cpu` | bug | main | - |
| - | [#52203](https://github.com/sgl-project/sglang/pull/52203) `[Feat] parser: Support custom reasoning delimiters from CLI` |  | main | - |
| - | [#52204](https://github.com/sgl-project/sglang/pull/52204) `[Feat] clover: Add reference pure block diffusion decoding` | perf | main | - |
| - | [#52205](https://github.com/sgl-project/sglang/pull/52205) `[Fix] multimodal: Remove unnecessary pin_memory() in CPU video decoding and preprocessing` | bug | main | - |
| - | [#52210](https://github.com/sgl-project/sglang/pull/52210) `[Fix] glm47: Keep string-typed tool-call argument values verbatim` | bug | main | - |
| - | [#52211](https://github.com/sgl-project/sglang/pull/52211) `[Fix] hicache: fold page-layout tag into HiCacheFile key suffix` | bug | main | - |
| - | [#52212](https://github.com/sgl-project/sglang/pull/52212) `[Fix] disaggregation: Don't count a request-aborted prefill KV send as a transfer failure` | bug | main | - |
| - | [#52213](https://github.com/sgl-project/sglang/issues/52213) `[Perf] hicache: unconditional _all_reduce_attn_groups in the drain collective when the linker is idle` | perf | ? | - |
| - | [#52215](https://github.com/sgl-project/sglang/issues/52215) `[Bug][CP] DeepSeek-V4.1-Flash pre_from_prev + CP8: vision MoE router input_ids shape mismatch in moe_fused_gat` | perf | ? | - |
| - | [#52221](https://github.com/sgl-project/sglang/pull/52221) `[Perf] hicache: Enqueue load-back layers on demand so forwards do not wait on the transfer queue` | infra,perf | main | - |
| - | [#52222](https://github.com/sgl-project/sglang/pull/52222) `[Fix] quant: serve llm-compressor Kimi-K3.1-Pro VLM checkpoints in FP8 shared experts` | bug,quant | main | - |
| - | [#52228](https://github.com/sgl-project/sglang/pull/52228) `[Fix] server: Detect silent stalls that keep /health returning 200` | bug,risk | main | - |
| - | [#52230](https://github.com/sgl-project/sglang/pull/52230) `[Fix] multimodal: Fall back to CPU reliably when image preprocessing runs out of GPU memory` | bug | main | - |
| - | [#52231](https://github.com/sgl-project/sglang/pull/52231) `[Doc] metrics: Explain scheduler queue time` |  | main | - |
| - | [#52233](https://github.com/sgl-project/sglang/pull/52233) `[Feat] spec/dflash: Add opt-in prompt lookup that drafts from a request's own tokens` |  | main | - |
| - | [#52236](https://github.com/sgl-project/sglang/pull/52236) `[Perf] deepep: tune intranode dispatch and combine SMs on single-node SM100` | infra,nvidia,perf | main | - |
| - | [#52238](https://github.com/sgl-project/sglang/pull/52238) `[Perf] openai: Skip the prompt decode for text-only chats on multimodal models` | perf | main | - |
| - | [#52241](https://github.com/sgl-project/sglang/pull/52241) `[Perf] kimi-k3: Ship cached images as encoded bytes instead of re-decoding them` | perf | main | - |
| - | [#52255](https://github.com/sgl-project/sglang/pull/52255) `[Fix] [AMD] diffusion/mxfp8: Import block-scaled scaled_mm lazily in MXFP8 online quantization` | bug,perf,quant,rocm | main | - |
| - | [#52256](https://github.com/sgl-project/sglang/pull/52256) `[Fix] [AMD] cosmos3: Pass flex attention BACKEND only on torch 2.10+` | bug,perf,rocm | main | - |
| - | [#52259](https://github.com/sgl-project/sglang/pull/52259) `[Fix] lang: Support role and var_scope context managers in TracerProgramState` | bug | main | - |
| - | [#52263](https://github.com/sgl-project/sglang/pull/52263) `[Fix] [NVIDIA] attention: Honor the DSA dense-prefill threshold on SM12x` | bug,nvidia | main | - |
| - | [#52268](https://github.com/sgl-project/sglang/pull/52268) `[Perf] deepseek-v4.1: Fuse the ViT RMSNorm, residual adds and SiLU*up` | perf | main | - |
| P1 | [#52274](https://github.com/sgl-project/sglang/issues/52274) `[Bug] gemma4: Vision attention ignores the padding mask on fa3 / fa4 / triton_attn` | nvidia | ? | - |
| - | [#52276](https://github.com/sgl-project/sglang/pull/52276) `[Feat] nemotron_shortcut: Support Nemotron Shortcut models` |  | main | - |
| - | [#52289](https://github.com/sgl-project/sglang/pull/52289) `[Perf] [NVIDIA] qwen3.5: Fuse norms with FP8 / NVFP4 input quant and use 4-row GDN decode tiles on SM10x` | nvidia,perf,quant | main | - |
| - | [#52291](https://github.com/sgl-project/sglang/pull/52291) `[Fix] [NVIDIA] vision: Keep padded image batches aligned with cu_seqlens in Triton and FA3` | bug,infra,nvidia,rocm | main | - |
| - | [#52295](https://github.com/sgl-project/sglang/pull/52295) `[Perf] [AMD] diffusion/minimax-h3-vae: Force math-SDPA fast path on gfx1151` | perf,rocm | main | - |
| P1 | [#52297](https://github.com/sgl-project/sglang/pull/52297) `[Fix] quant: resolve fused-layer shard names in ignore/skip checks` | bug,perf,quant | main | - |
| - | [#52300](https://github.com/sgl-project/sglang/pull/52300) `[Fix] quantization: Skip fused AWQ layers whose shards are all in modules_to_not_convert` | bug,perf,quant | main | - |
| - | [#52310](https://github.com/sgl-project/sglang/pull/52310) `[Perf] diffusion: Accelerate Wan2.2 and Cosmos3 VAE decoding with Winograd Conv3D` | infra,perf | main | - |
| - | [#52318](https://github.com/sgl-project/sglang/issues/52318) `[Bug] Qwen3-Omni: vision and audio layers are built under names the quantization ignore list never matches, so` | quant | ? | - |
| - | [#52326](https://github.com/sgl-project/sglang/pull/52326) `[Perf] [NVIDIA] moe: Add A800 BF16 fused MoE config for E=256, N=512` | nvidia,perf | main | - |
| - | [#52327](https://github.com/sgl-project/sglang/pull/52327) `[Doc] cookbook: Tune Hy4 High-Throughput concurrency` | infra,perf | main | - |
| - | [#52328](https://github.com/sgl-project/sglang/pull/52328) `[Feat] diffusion: Support LingBot-VLA 2.0` | perf | main | - |
| - | [#52329](https://github.com/sgl-project/sglang/pull/52329) `[Fix] sampling: Prebuild FlashInfer sampling and top-k kernels before serving` | bug,nvidia,perf | main | - |
| - | [#52330](https://github.com/sgl-project/sglang/pull/52330) `[Fix] quantization: Restore dense GPTQ/AWQ Marlin layers for online weight updates` | bug,quant | main | - |
| - | [#52335](https://github.com/sgl-project/sglang/issues/52335) `[Feature] Support microsoft/Aion-1.0-Instruct-2.3B` |  | ? | - |
| - | [#52337](https://github.com/sgl-project/sglang/pull/52337) `[Fix] deepseek: align MoE token ids with the CP router row view` | bug | main | - |
| - | [#52345](https://github.com/sgl-project/sglang/issues/52345) `[Bug] Unbounded `instances` list in `POST /vertex_generate` causes ZMQ REQ socket / file-descriptor exhaustion` |  | ? | - |
| - | [#52350](https://github.com/sgl-project/sglang/pull/52350) `[Doc] [MUSA] platform: Document MTT S5000 model coverage` |  | main | - |
| - | [#52351](https://github.com/sgl-project/sglang/pull/52351) `[Fix] profiler: Reject path separators in profile_id and profile_prefix` | bug | main | - |
| - | [#52352](https://github.com/sgl-project/sglang/pull/52352) `[Feat] aion: Support Aion-1.0-Instruct-2.3B` |  | main | - |
| - | [#52353](https://github.com/sgl-project/sglang/issues/52353) `[Bug] multimodal_gen: Client-controlled `profile` parameters on `/v1/images/generations` allow unbounded profi` |  | ? | - |
| - | [#52354](https://github.com/sgl-project/sglang/pull/52354) `[Fix] function-call: start qwen3_coder structural tag on the <tool_call> token` | bug | main | - |
| - | [#52368](https://github.com/sgl-project/sglang/pull/52368) `[Fix] tokenizer: Wait for the scheduler to drain in an abort-mode pause` | bug | main | - |
| - | [#52370](https://github.com/sgl-project/sglang/pull/52370) `[Fix] multimodal_gen: Gate per-request torch profiling behind a server opt-in` | bug,infra,perf | main | - |
| - | [#52374](https://github.com/sgl-project/sglang/pull/52374) `[Feat] hicache: Support HiCache on a state-free PD decode radix tree` |  | main | - |
| - | [#52384](https://github.com/sgl-project/sglang/pull/52384) `[Perf] cuda-graph: Restore padded SM120 GDN prefills with row-invariant kernels` | nvidia,perf,quant | main | - |
| - | [#52386](https://github.com/sgl-project/sglang/pull/52386) `[Fix] multimodal: Return MultimodalProcessorOutput in LFM2-VL text-only path and handle null/multi-image defau` | bug | main | - |
| - | [#52387](https://github.com/sgl-project/sglang/pull/52387) `[Perf] [NVIDIA] flashinfer-autotune: also tune NVFP4 GEMMs for compressed-tensors W4A4 checkpoints` | nvidia,perf,quant | main | - |
| - | [#52388](https://github.com/sgl-project/sglang/pull/52388) `[Perf] [NVIDIA] fp8-gemm: Add tuned W8A8 channelwise FP8 Triton configs for RTX PRO 6000 Blackwell Workstation` | nvidia,perf,quant,rocm | main | - |
| - | [#52389](https://github.com/sgl-project/sglang/issues/52389) `[Feature] FP8 prefill attention on SM120 via FlashInfer cute-dsl-prims (2-2.35× vs FA2 with FP8 KV)` | nvidia,quant | ? | - |
| - | [#52392](https://github.com/sgl-project/sglang/pull/52392) `[Fix] qwen3-omni: Build vision/audio layers under names the quantization ignore list matches` | bug,infra,quant | main | - |
| - | [#52399](https://github.com/sgl-project/sglang/pull/52399) `[CI] nixl: Bump the CUDA CI pin for PyTorch 2.14` | infra,nvidia | main | - |
| - | [#52401](https://github.com/sgl-project/sglang/pull/52401) `[Fix] gemma3: Bidirectional image attention on the FlashAttention backends` | bug | main | - |
| - | [#52408](https://github.com/sgl-project/sglang/issues/52408) `[Fix] sse: Drop the complete remainder of oversized physical lines` | bug | ? | - |
| - | [#52409](https://github.com/sgl-project/sglang/pull/52409) `[Fix] sse: Drop the remainder of oversized physical lines` | bug | main | - |
| - | [#52412](https://github.com/sgl-project/sglang/pull/52412) `[Perf] deep_gemm: Enable fast warmup by default` | perf | main | - |
| - | [#52413](https://github.com/sgl-project/sglang/pull/52413) `[Fix] quantization: Pad unaligned block-FP8 MoE TP shards` | bug,perf,quant | main | - |
| - | [#52414](https://github.com/sgl-project/sglang/pull/52414) `[Fix] dLLM: Reject unsupported LoRA settings at startup` | bug | main | - |
| - | [#52417](https://github.com/sgl-project/sglang/pull/52417) `[Fix] disaggregation: Clear a DeepSeek-V4 decode row's request state after its previous forward` | bug | main | - |
| - | [#52419](https://github.com/sgl-project/sglang/pull/52419) `[Feat] engram: Add Qwen PLE NVLink peer lookup` |  | main | - |
| - | [#52420](https://github.com/sgl-project/sglang/pull/52420) `[Fix] [AMD] muse-spark: Keep aiter's tuned grouped MoE tables for the other models on gfx1250` | bug,infra,perf,rocm | main | - |
| - | [#52421](https://github.com/sgl-project/sglang/pull/52421) `[Perf] [NVIDIA] moe: Add H100 NVL block-FP8 Triton fused MoE config for Qwen3.6-35B-A3B (TP1)` | nvidia,perf,quant,rocm | main | - |
| - | [#52422](https://github.com/sgl-project/sglang/pull/52422) `[Fix] disaggregation: Skip Mooncake registration for aux buffers sent over TCP` | bug | main | - |
| - | [#52423](https://github.com/sgl-project/sglang/issues/52423) `[Bug] radix_eviction_policy=priority ignores --schedule-low-priority-values-first, evicting highest-priority p` |  | ? | - |
| - | [#52424](https://github.com/sgl-project/sglang/pull/52424) `[Fix] eplb: exclude fused shared slots from DeepEP stat_approx counts` | bug,nvidia,perf | main | - |
| P1 | [#52425](https://github.com/sgl-project/sglang/pull/52425) `[Fix] [AMD] quantization: Run INT8 W8A8 linears on ROCm through triton_scaled_mm` | bug,perf,quant,rocm | main | - |
| - | [#52426](https://github.com/sgl-project/sglang/pull/52426) `[Perf] multimodal: Distribute Qwen VL image preprocessing across TP ranks` | perf | main | - |
| - | [#52427](https://github.com/sgl-project/sglang/pull/52427) `[Feat] [NPU] deepseek-v4.1: Capture low-ratio sources and attention in the prefill graph` | infra | main | - |
| - | [#52430](https://github.com/sgl-project/sglang/pull/52430) `[Feat] weight_cache: Carry the owner's expert map in the load diff and adopt it` | quant | main | - |
| - | [#52432](https://github.com/sgl-project/sglang/issues/52432) `[Bug] bench_serving crashes with IndexError when every request fails` | bug,perf | ? | - |
| - | [#52433](https://github.com/sgl-project/sglang/pull/52433) `[Fix] [AMD] aiter: Keep the persistent MLA decode kernel on gfx942 for an fp8 KV cache at 16 heads` | bug,perf,quant,rocm | main | - |
| - | [#52434](https://github.com/sgl-project/sglang/pull/52434) `[CI] [NPU] TEMPORARY: trigger the Kimi-K3 128k decode case with the pinned a3 image` | infra | main | - |
| - | [#52435](https://github.com/sgl-project/sglang/pull/52435) `[Feat] sampling: Support trace replay for normal decoding` | perf | main | - |
| - | [#52436](https://github.com/sgl-project/sglang/pull/52436) `[Fix] bench_serving: Avoid IndexError when every request fails` | bug,perf | main | - |
| - | [#52439](https://github.com/sgl-project/sglang/pull/52439) `[Feat] mem_cache: Back the GLM DSA KV pool with one fixed FABRIC allocation` |  | main | - |
| - | [#52440](https://github.com/sgl-project/sglang/pull/52440) `[Feat] mem_cache: Add CPU page identity and the SlotGuard guarded paged allocator` | perf | main | - |
| - | [#52441](https://github.com/sgl-project/sglang/pull/52441) `[Fix] constrained: Keep special tokens out of JSON output` | bug | main | - |
| - | [#52442](https://github.com/sgl-project/sglang/pull/52442) `[Fix] [Apple] mlx: Read Gemma 3 sliding windows from sliding_window_pattern` | bug | main | - |
| - | [#52443](https://github.com/sgl-project/sglang/pull/52443) `[Fix] [NPU] nemotron-h: Fix Mamba2 continuation, session KV reuse and attention` | bug,perf | main | - |
| - | [#52444](https://github.com/sgl-project/sglang/pull/52444) `[Fix] radix: Honor --schedule-low-priority-values-first in priority radix eviction` | bug,perf | main | - |
| - | [#52445](https://github.com/sgl-project/sglang/pull/52445) `[Fix] mem_cache: Honor scheduling priority direction in cache eviction` | bug,perf | main | - |
| - | [#52446](https://github.com/sgl-project/sglang/pull/52446) `[Perf] flashinfer: Fuse static SWA index translation into pack_read_stream and drop host syncs` | nvidia,perf | main | - |
| - | [#52447](https://github.com/sgl-project/sglang/pull/52447) `[Perf] sampling: Add fused in-place Triton temperature softmax for non-Blackwell GPUs` | nvidia,perf,rocm | main | - |
| - | [#52448](https://github.com/sgl-project/sglang/pull/52448) `[Perf] [AMD] diffusion: Drop the redundant fp32 casts and self-copy from the ROCm norm chain` | infra,perf,rocm | main | - |
| - | [#52450](https://github.com/sgl-project/sglang/pull/52450) `[Perf] [AMD] kimi-k3: Run the row-sharded front's packed gather under the shared experts` | perf,rocm | main | - |
| - | [#52453](https://github.com/sgl-project/sglang/pull/52453) `[Perf] speculative: Capture the DFlash aux graphs and rehearse sampling for every decode graph batch size befo` | perf | main | - |
| - | [#52454](https://github.com/sgl-project/sglang/pull/52454) `[Fix] serving: Bound max_new_tokens and n by default so one request cannot monopolize the scheduler` | bug | main | - |
| - | [#52455](https://github.com/sgl-project/sglang/pull/52455) `[Fix] radix_cache: honor priority direction in priority eviction` | bug,infra,perf | main | - |
| - | [#52456](https://github.com/sgl-project/sglang/issues/52456) `[Bug] Humming does not apply checkpoint exclusions to fused layers` | perf | ? | - |
| - | [#52457](https://github.com/sgl-project/sglang/pull/52457) `[Fix] quant: Respect checkpoint exclusions for fused Humming layers` | bug,perf,quant | main | - |
| - | [#52458](https://github.com/sgl-project/sglang/issues/52458) `[Tracking] [XPU] GGUF quantization support on Intel GPU` | nvidia,quant | ? | - |
| - | [#52461](https://github.com/sgl-project/sglang/pull/52461) `[Fix] [Intel] xpu: Query device-wide free memory` | bug,infra,nvidia,perf | main | - |
| - | [#52463](https://github.com/sgl-project/sglang/pull/52463) `[Perf] clover: Add experimental fast pure block decoding` | perf | main | - |
| - | [#52464](https://github.com/sgl-project/sglang/pull/52464) `[Fix] logging: Validate dump folders set by /configure_logging` | bug | main | - |
| - | [#52479](https://github.com/sgl-project/sglang/pull/52479) `[Feat] [AMD] kimi-k3: Sequence-parallel prefill (--enable-layernorm-sp) on gfx950` | rocm | main | - |
| - | [#52481](https://github.com/sgl-project/sglang/issues/52481) `[Bug] Negative --priority-scheduling-preemption-threshold livelocks same-priority requests` |  | ? | - |
| - | [#52483](https://github.com/sgl-project/sglang/issues/52483) `[Bug] --max-running-requests 0 or negative is silently clamped to 1` | risk | ? | - |
| - | [#52485](https://github.com/sgl-project/sglang/pull/52485) `[Fix] server_args: validate priority-scheduling and scheduling-limit arguments` | bug,infra | main | - |
| - | [#52486](https://github.com/sgl-project/sglang/pull/52486) `[Fix] diffusion/lora: Preserve pre-merge snapshot for exact LTX-2 stage-1 base restore` | bug,perf | main | - |
| - | [#52487](https://github.com/sgl-project/sglang/pull/52487) `[Perf] [AMD] diffusion: enable the portable Qwen-Image 2.1 VAE decoder fast paths on ROCm` | perf,rocm | main | - |
| - | [#52489](https://github.com/sgl-project/sglang/issues/52489) `[Bug] multimodal_gen: AttributeError: 'DiffusersTI2VPipelineConfig' object has no attribute 'distilled_sigmas'` | perf | ? | - |
| - | [#52490](https://github.com/sgl-project/sglang/pull/52490) `[Feat] KVShard: Track logical KV page ownership across ranks` | perf | main | - |
| - | [#52492](https://github.com/sgl-project/sglang/pull/52492) `[Fix] [NPU] moe: Honor SwiGLU clipping for GLM-5.3-Flash-BF16` | bug | main | - |
| - | [#52493](https://github.com/sgl-project/sglang/pull/52493) `[Doc] [AMD] cookbook: Add GLM-5.2 MI325X commands measured with the InferenceX AgentX harness` | rocm | main | - |
| - | [#52498](https://github.com/sgl-project/sglang/pull/52498) `[Feat] [XPU] attention: Support topk > 1 speculative decoding with paged KV and XPU graphs on intel_xpu` | infra,nvidia | main | - |
| - | [#52499](https://github.com/sgl-project/sglang/pull/52499) `[Feat] KVShard: unified arena allocation` | perf | main | - |
| - | [#52500](https://github.com/sgl-project/sglang/pull/52500) `[Feat] KVShard: Unify admission eviction acrsss ranks` | perf | main | - |
| - | [#52501](https://github.com/sgl-project/sglang/issues/52501) `[Bug] DeepSeek-V4.1 MegaMoE BCG tail capture calls full_like on absent DP counts` |  | ? | - |
| - | [#52503](https://github.com/sgl-project/sglang/pull/52503) `[Feat] kimi_k3: Capture the prefix stream for speculators-format DSpark drafts` | infra | main | - |
| P0 | [#52504](https://github.com/sgl-project/sglang/pull/52504) `[Feat] [AMD] speculative: Add per-request sliding-window draft KV ring for GQA DSpark on ROCm` | infra,perf,rocm | main | - |
| - | [#52505](https://github.com/sgl-project/sglang/pull/52505) `[Fix] qwen4-exp: Scale BF16 PLE shards before FP8 storage` | bug,quant | main | - |
| - | [#52506](https://github.com/sgl-project/sglang/issues/52506) `DSPARK draft MoE crashes on SM120: HybridFp8NvFp4Config unconditionally uses TRT-LLM-gen (sm100-only cubins) f` | bug,nvidia,quant | ? | - |
| - | [#52507](https://github.com/sgl-project/sglang/pull/52507) `[Fix] cuda-graph: Keep full aux hidden states in breakable prefill replays with SP` | bug,nvidia | main | - |
| - | [#52508](https://github.com/sgl-project/sglang/pull/52508) `[Fix] layernorm_sp: Reserve Torch symmetric-memory workspace for the largest SP pass` | bug | main | - |
| - | [#52509](https://github.com/sgl-project/sglang/pull/52509) `[Fix] dsv4: Preserve absent DP counts in decoder tail BCG capture` | bug | main | - |
| - | [#52511](https://github.com/sgl-project/sglang/pull/52511) `[Fix] [NPU] distributed: Keep HCCL graph buffers mapped during TMS offload` | bug | main | - |
| - | [#52516](https://github.com/sgl-project/sglang/pull/52516) `[Fix] function_call: Fix Llama32Detector offset decoding, leading whitespace, and separator advance` | bug | main | - |
| - | [#52517](https://github.com/sgl-project/sglang/pull/52517) `[Feat] dsv4: Add opt-in Engram host table provider with in-forward prefetch for IAA/CPU decompression` |  | main | - |
| - | [#52519](https://github.com/sgl-project/sglang/pull/52519) `[Doc] rust-server: Document the experimental Rust frontend server and its unsupported settings` |  | main | - |
| - | [#52520](https://github.com/sgl-project/sglang/pull/52520) `[Perf] lfm2_moe: enable fused ShortConv and mamba extra-buffer scheduling on SM80` | perf | main | - |
| - | [#52521](https://github.com/sgl-project/sglang/pull/52521) `[Fix] [NPU] distributed: Stage HCCL graph collectives for TMS offload` | bug | main | - |
| - | [#52523](https://github.com/sgl-project/sglang/issues/52523) `[NPU] [Roadmap] Optimization of GLM-5.2 (DSA / sparse-MLA) inference on Ascend NPU` | perf | ? | - |
| - | [#52524](https://github.com/sgl-project/sglang/pull/52524) `[Feat] [CPU] graph: Allow skipping Dynamo guard evaluation on graph replay` |  | main | - |
| - | [#52525](https://github.com/sgl-project/sglang/pull/52525) `[Perf] glm5_next: Fuse expert ID mapping and write FP8 scales in DeepGEMM layout` | perf,quant | main | - |
| - | [#52526](https://github.com/sgl-project/sglang/pull/52526) `[Feat] [NPU] attention: Add paged encoder-decoder decode and graph replay` |  | main | - |
| - | [#52527](https://github.com/sgl-project/sglang/pull/52527) `[Scheduler] Expose cancellation accounting and decode queue log hooks` |  | main | - |
| - | [#52529](https://github.com/sgl-project/sglang/pull/52529) `[Fix] dspark: Key sampling-accept buffers by verify graph` | bug | main | - |
| - | [#52530](https://github.com/sgl-project/sglang/pull/52530) `[Fix] dspark: Size chain verify buffers at startup for sampling-accept graphs` | bug | main | - |
| - | [#52531](https://github.com/sgl-project/sglang/pull/52531) `[Perf] dspark: Warm up and capture sampling-accept graphs on the shared capture stream` | perf | main | - |
| - | [#52532](https://github.com/sgl-project/sglang/pull/52532) `[Perf] dspark: Run top-p steps through sampling-accept graphs` | perf | main | - |
| - | [#52534](https://github.com/sgl-project/sglang/pull/52534) `[Fix] benchmark: Count ragged prompt tokens in one-batch throughput` | bug,perf | main | - |
| - | [#52537](https://github.com/sgl-project/sglang/pull/52537) `[Test] [NPU] rl: Phase 3 coverage for LoRA tensor loading and weight-version spans` |  | main | - |
| - | [#52538](https://github.com/sgl-project/sglang/pull/52538) `[Fix] mem_cache: Allocate DSA compress-tail buffers under the KV memory-saver region` | bug | main | - |
| - | [#52539](https://github.com/sgl-project/sglang/pull/52539) `[Fix] model_executor: Pass graph token count to routed-experts capturer` | bug | main | - |
| - | [#52540](https://github.com/sgl-project/sglang/pull/52540) `[Fix] models: Accept rope_parameters in GLM4V mRoPE detection` | bug | main | - |
| - | [#52541](https://github.com/sgl-project/sglang/pull/52541) `[Fix] server: Add /server_info timeout and reuse the in-flight internal-state query` | bug | main | - |
| - | [#52542](https://github.com/sgl-project/sglang/pull/52542) `[Fix] multimodal_gen: Guard Cosmos3-specific pipeline_config attrs under diffusers backend` | bug,perf | main | - |
| - | [#52543](https://github.com/sgl-project/sglang/issues/52543) `[Bug] multimodal_gen: Unfiltered `diffusers_kwargs` in `POST /v1/videos` allows validation bypass and GPU OOM` | perf | ? | - |
| - | [#52544](https://github.com/sgl-project/sglang/pull/52544) `[Feat] weight_cache: Add load-time rank agreement coordinator` |  | main | - |
| - | [#52546](https://github.com/sgl-project/sglang/issues/52546) `[Bug] DFLASH: start-up sampling rehearsal OOMs at memory fractions where serving fits` |  | ? | - |
| - | [#52547](https://github.com/sgl-project/sglang/pull/52547) `[Fix] minimax_h3: Register the video VAE fast-path gate outside CUDA` | bug,nvidia,perf | main | - |
| - | [#52548](https://github.com/sgl-project/sglang/pull/52548) `[Fix] DFLASH: rehearse verify sampling on the shared logits buffer, a…` | bug | main | - |
| - | [#52549](https://github.com/sgl-project/sglang/pull/52549) `[SRT] Prewarm local HF modules before launching scheduler processes` |  | main | - |
| - | [#52552](https://github.com/sgl-project/sglang/pull/52552) `[Perf] [AMD] kda: Write the prefill conv's q/k/v as planes for the Triton extends too` | perf,rocm | main | - |
| P0 | [#52553](https://github.com/sgl-project/sglang/pull/52553) `[Fix] [AMD] sgl-kernel: Fix Wave-64 warpReduceMax and FULL_MASK in AOT utils.h` | bug,perf,rocm | main | - |
| - | [#52554](https://github.com/sgl-project/sglang/pull/52554) `[Fix] sgl-kernel: Avoid shift-by-32 UB in AOT fused_qknorm_rope_kernel.cu` | bug,perf | main | - |
| - | [#52555](https://github.com/sgl-project/sglang/issues/52555) `[Feature] How to use DeepEP transfer Engram fragments likely DeepInfer?` | nvidia | ? | - |
| - | [#52557](https://github.com/sgl-project/sglang/pull/52557) `[Perf] kimi-k3: Route and quantize SP MoE input on each rank's rows` | perf,quant | main | - |
| - | [#52558](https://github.com/sgl-project/sglang/pull/52558) `[Perf] kimi-k3: Fuse o_proj with its reduce-scatter under LayerNorm SP` | perf | main | - |
| - | [#52559](https://github.com/sgl-project/sglang/pull/52559) `[Perf] kimi-k3: Move LayerNorm SP collectives to shared NVLS kernels` | perf | main | - |
| - | [#52560](https://github.com/sgl-project/sglang/pull/52560) `[Fix] anthropic: Pass thinking history as reasoning_content to templates that read it` | bug,infra | main | - |
| - | [#52561](https://github.com/sgl-project/sglang/pull/52561) `[Perf] openai: Size the chat-prompt segment cache for many concurrent conversations` | perf | main | - |
| - | [#52562](https://github.com/sgl-project/sglang/pull/52562) `[Perf] openai: Skip the prompt decode for text-only requests on multimodal models` | perf | main | - |
| - | [#52563](https://github.com/sgl-project/sglang/pull/52563) `[Perf] openai: Stop rescanning the chat history for every streamed chunk` | perf | main | - |
| - | [#52564](https://github.com/sgl-project/sglang/pull/52564) `[Feat] openai: Add --harness-stream-interval for agent-harness streaming` |  | main | - |
| - | [#52566](https://github.com/sgl-project/sglang/pull/52566) `[Fix] [NPU] Support page-interleaved DCP over Mooncake PD` | bug | main | - |
| - | [#52568](https://github.com/sgl-project/sglang/pull/52568) `[Doc] fla: Fix chunk_gated_delta_rule docstring arguments and returns` | bug,perf | main | - |
| - | [#52569](https://github.com/sgl-project/sglang/pull/52569) `[Feat] bench: Add a token-ids dataset to sglang-bench` | perf | main | - |
| - | [#52571](https://github.com/sgl-project/sglang/pull/52571) `[Perf] mem_cache: Stage freed pages lazily in default KV allocators and coalesce RadixCache.evict` | perf | main | - |
| - | [#52572](https://github.com/sgl-project/sglang/pull/52572) `[Feat] engram: Share Qwen4 PLE tables over NVLink` |  | main | - |
| - | [#52573](https://github.com/sgl-project/sglang/pull/52573) `[Feat] llguidance: Support xgrammar-native structural tags for Kimi-K3` |  | main | - |
| - | [#52574](https://github.com/sgl-project/sglang/issues/52574) `[NPU] [Roadmap] DeepSeek-V4.1 Ascend Development & Optimization` | perf | ? | - |
| - | [#52575](https://github.com/sgl-project/sglang/issues/52575) `[Bug] sgl-kv-indexer: a prefix query holds the single RwLock read guard for the whole scan, starving apply` |  | ? | - |
| - | [#52576](https://github.com/sgl-project/sglang/pull/52576) `[Perf] dspark: Pack compact verify inputs directly into graph buffers` | perf | main | - |
| - | [#52577](https://github.com/sgl-project/sglang/pull/52577) `[Perf] dspark: Sample and accept compact verify outputs without dense scatter` | perf | main | - |
| - | [#52578](https://github.com/sgl-project/sglang/pull/52578) `[Perf] dspark: Fold optional compact engram history and future relay into verify graphs` | perf | main | - |
| - | [#52579](https://github.com/sgl-project/sglang/pull/52579) `[Perf] [Ascend] engram: Bound gate workspace for long prefills` | perf | main | - |
| - | [#52580](https://github.com/sgl-project/sglang/pull/52580) `[Fix] [Ascend] moe: Honor BF16-only experts in DeepEP dispatch` | bug,nvidia | main | - |
| - | [#52581](https://github.com/sgl-project/sglang/pull/52581) `[Fix] [Ascend] loader: Read ModelSlim layer schemes for backend-only HF configs` | bug,quant | main | - |
| - | [#52582](https://github.com/sgl-project/sglang/pull/52582) `[Feat] [Ascend] engram: Read TP-sharded INT8 tables from host memory` | quant | main | - |
| - | [#52583](https://github.com/sgl-project/sglang/pull/52583) `[Fix] [Ascend] graph: Warm DeepEP before colocated V4.1 metadata capture` | bug,nvidia | main | - |
| - | [#52584](https://github.com/sgl-project/sglang/pull/52584) `[Fix] [Ascend] mhc: Add a row-bounded V4.1 post fallback for 910B` | bug | main | - |
| - | [#52585](https://github.com/sgl-project/sglang/pull/52585) `[Fix] diffusion/lora: Avoid extra host copies when restoring resident weights` | bug,infra,perf | main | - |
| - | [#52586](https://github.com/sgl-project/sglang/pull/52586) `[Test] [NPU] disaggregation: Cover configurable top-logprobs capacity` |  | main | - |
| - | [#52589](https://github.com/sgl-project/sglang/pull/52589) `[Perf] [NVIDIA] fla: Skip padded chunks in chunk_o and recompute_w_u` | infra,nvidia,perf | main | - |
| - | [#52590](https://github.com/sgl-project/sglang/pull/52590) `[Feat] ernie55: Add FlashIndexer head selection and fused MQA-logits top-k` | perf,quant | main | - |
| - | [#52591](https://github.com/sgl-project/sglang/pull/52591) `[Perf] [NVIDIA] dsa: Add opt-in LiteTopK prefill for GLM-5.3-Flash KPool4 on SM100` | nvidia,perf | main | - |
| - | [#52592](https://github.com/sgl-project/sglang/pull/52592) `[Fix] scheduler: Retry prefill when asynchronous cache unlocks restore capacity` | bug,perf | main | - |
| - | [#52593](https://github.com/sgl-project/sglang/pull/52593) `[Feat] models: Support Ling-3.2 VLM with native MTP and DSpark` | infra,perf | main | - |
| - | [#52594](https://github.com/sgl-project/sglang/pull/52594) `[Feat] rust/grpc: Check render fingerprints on Generate requests` | infra | main | - |
| - | [#52595](https://github.com/sgl-project/sglang/pull/52595) `[Perf] diffusion/ltx: Bit-exact LTX video VAE decode fast paths` | infra,perf | main | - |
| - | [#52596](https://github.com/sgl-project/sglang/pull/52596) `[Fix] mem_cache: Align Mamba branch checkpoints to the restored prefix` | bug,perf | main | - |
| - | [#52597](https://github.com/sgl-project/sglang/pull/52597) `[Doc] [NVIDIA] cookbook: Qwen3.8-Flash-Next H200, add FP8 KV + HiCache commands for concurrency 16-24` | nvidia,quant | main | - |
| - | [#52602](https://github.com/sgl-project/sglang/pull/52602) `[Fix] tokenizer_manager: Give each tokenizer worker its own rid namespace` | bug | main | - |
| - | [#52603](https://github.com/sgl-project/sglang/pull/52603) `[Feat] ernie55: Add low-latency decode backend` | perf,quant | main | - |
| - | [#52604](https://github.com/sgl-project/sglang/pull/52604) `[Fix] benchmark: Exclude post-run operations from serving duration` | bug,perf | main | - |
| - | [#52605](https://github.com/sgl-project/sglang/pull/52605) `[Fix] benchmark: Carry ITL across stream chunks that retokenize to zero tokens` | bug,perf | main | - |
| - | [#52606](https://github.com/sgl-project/sglang/pull/52606) `[Fix] benchmark: Stop multi-turn replay when a request fails` | bug,perf | main | - |
| - | [#52607](https://github.com/sgl-project/sglang/pull/52607) `[Fix] benchmark: Reject Rust client for steady-state reporting before launch` | bug,perf | main | - |
| - | [#52608](https://github.com/sgl-project/sglang/pull/52608) `[Fix] benchmark: Reject generation-only goodput targets for embeddings` | bug,perf | main | - |
| - | [#52612](https://github.com/sgl-project/sglang/issues/52612) `[Bug] Kimi-K3: a marker quoted in the answer cuts it short or is dropped with --reasoning-parser kimi_k3` |  | ? | - |
| - | [#52613](https://github.com/sgl-project/sglang/pull/52613) `[Perf] [AMD] diffusion: Use a 2-tile swizzle group for the gfx1250 TDM GEMM on large-M linears` | infra,perf,rocm | main | - |
| P0 | [#52615](https://github.com/sgl-project/sglang/issues/52615) `[Tracking] [AMD] MiMo-V2.6 serving performance on AMD Instinct MI355X (gfx950)` | perf,rocm | ? | - |
| - | [#52616](https://github.com/sgl-project/sglang/pull/52616) `[Perf] [NPU] dcp: packed rank-major KV read, gather prime, and chunked context gathers` | perf | main | - |
| - | [#52617](https://github.com/sgl-project/sglang/pull/52617) `[Fix] multimodal_gen: Reject diffusers_kwargs overrides of validated fields` | bug,infra,perf | main | - |
| - | [#52618](https://github.com/sgl-project/sglang/issues/52618) `[Bug] /v1/classify returns probs=[1.0] for every input on single-output models (reward, binary and regression ` | bug | ? | - |
| - | [#52619](https://github.com/sgl-project/sglang/issues/52619) `[Roadmap] Fully asynchronous pipeline-parallel prefill (AsyncPP)` |  | ? | - |
| - | [#52620](https://github.com/sgl-project/sglang/pull/52620) `[Fix] openai: Fix /v1/classify output for single-logit, regression, and reward models (#52618)` | bug | main | - |
| - | [#52621](https://github.com/sgl-project/sglang/pull/52621) `[Fix] LoRA: deduplicate remote config snapshot_download and handle untracked eviction candidates` | bug | main | - |
| - | [#52623](https://github.com/sgl-project/sglang/pull/52623) `[Fix] [Intel] model_loader: Run the remote-instance weight loader on XPU` | bug,infra,nvidia | main | - |
| - | [#52625](https://github.com/sgl-project/sglang/pull/52625) `[Perf] [NVIDIA] nemotron_decision: Speed up packed reads on Blackwell` | infra,nvidia,perf | main | - |
| - | [#52628](https://github.com/sgl-project/sglang/pull/52628) `[Fix] kimi_k3: Keep markers quoted in a Kimi-K3 answer through the reasoning parser` | bug | main | - |
| - | [#52629](https://github.com/sgl-project/sglang/pull/52629) `[Perf] [AMD] dsa: Allow opting into AITER's Gluon prefill logits kernel on gfx950` | infra,perf,rocm | main | - |
| - | [#52630](https://github.com/sgl-project/sglang/pull/52630) `[Perf] kernels: add device::math::rcp_nr_ftz and use in inkling2 routed_quant` | perf,quant | main | - |
| P0 | [#52631](https://github.com/sgl-project/sglang/pull/52631) `[Fix] [AMD] server_args: Honor an explicit --mem-fraction-static with the aiter backend` | bug,rocm | main | - |
| - | [#52634](https://github.com/sgl-project/sglang/pull/52634) `[Perf] minimax-m3.1: Preprocess images on GPU, identify them by bytes, and size them from headers on PD decode` | perf | main | - |
| - | [#52636](https://github.com/sgl-project/sglang/pull/52636) `[Perf] chat: Pass rendered prompt ids to multimodal processors that take ids` | perf | main | - |
| - | [#52637](https://github.com/sgl-project/sglang/pull/52637) `[Fix] diffusion: don't fail the platform import when one GPU can't be queried` | bug,perf | main | - |
| - | [#52638](https://github.com/sgl-project/sglang/pull/52638) `[Perf] diffusion/qwen-image-2.1: Build the VAE decoder's JIT modules together at mount` | infra,perf | main | - |
| - | [#52639](https://github.com/sgl-project/sglang/pull/52639) `[Feat] platforms: Let out-of-tree platforms supply mxfp8, SWA and DSv4 KV pools` | infra,quant | main | - |
| - | [#52640](https://github.com/sgl-project/sglang/pull/52640) `[CI] ci: Let check-changes pass the maintenance gate on main` | bug,infra | main | - |
| - | [#52642](https://github.com/sgl-project/sglang/pull/52642) `[Fix] deps: require runai-model-streamer >= 0.17.2 (#37369)` | bug,infra | sglang-miles | - |
| - | [#52645](https://github.com/sgl-project/sglang/pull/52645) `[Perf] function_call: Stop rescanning the buffer on every chunk of a DeepSeek DSML tool call` | perf | main | - |
| - | [#52646](https://github.com/sgl-project/sglang/pull/52646) `[Doc] [AMD] cookbook: Add the GLM-5.3 MXFP4 MI355X command with the AMD monokernel` | quant,rocm | main | - |
| - | [#52647](https://github.com/sgl-project/sglang/issues/52647) `[Bug] Gemma 4 non-streaming responses leak tool-call markup when max_tokens cuts the call` |  | ? | - |
| - | [#52648](https://github.com/sgl-project/sglang/pull/52648) `[Fix] function_call: Drop Gemma 4 tool calls cut off by max_tokens` | bug,infra | main | - |
| - | [#52658](https://github.com/sgl-project/sglang/pull/52658) `[Perf] logprobs: Keep dense decode top logprobs as arrays` | perf | main | - |
| - | [#52659](https://github.com/sgl-project/sglang/issues/52659) `[Feature] ModelOpt NVFP4 checkpoints: opt-in load-time block-FP8 for BF16 dense layers` | quant | ? | - |
| - | [#52660](https://github.com/sgl-project/sglang/pull/52660) `[Fix] hicache: Extend a refused Mamba host load-back from the device anchor's state, not a cleared slot` | bug,perf | main | - |
| - | [#52662](https://github.com/sgl-project/sglang/pull/52662) `[Perf] [NVIDIA] kvcache: Fuse ordinary FP8 KV-cache stores` | infra,nvidia,perf,quant | main | - |
| - | [#52664](https://github.com/sgl-project/sglang/issues/52664) `[Bug] cache_aware prefix tree ignores cache_salt` |  | ? | - |
| - | [#52665](https://github.com/sgl-project/sglang/pull/52665) `[Fix] openai: Apply --preferred-sampling-params on /v1/completions and /v1/responses` | bug | main | - |
| - | [#52666](https://github.com/sgl-project/sglang/pull/52666) `[Fix] disaggregation: Stop repeated CHUNK_READY from stalling the PD staging ring` | bug | main | - |
| - | [#52667](https://github.com/sgl-project/sglang/pull/52667) `[Fix] [NVIDIA] attention: Run only the planned rows of a DP-padded batch` | bug,nvidia | main | - |
| - | [#52668](https://github.com/sgl-project/sglang/pull/52668) `[Feat] RL: [sglang-miles] True on-policy (TOP): bitwise-equal rollout and trainer log-probs` | perf,quant | sglang-miles | - |
| - | [#52669](https://github.com/sgl-project/sglang/pull/52669) `[Fix] [NVIDIA] mooncake_store: Keep an RDMA store on RDMA when PD forces MNNVL` | bug,nvidia | main | - |
| - | [#52670](https://github.com/sgl-project/sglang/pull/52670) `[Fix] disaggregation: Give every PD decode extra slot a metadata row` | bug | main | - |
| - | [#52671](https://github.com/sgl-project/sglang/pull/52671) `[Feat] scheduler: Agree on the NVIDIA runtime switches across ranks at startup` | nvidia | main | - |
| - | [#52672](https://github.com/sgl-project/sglang/pull/52672) `[Feat] [NVIDIA] megakernels: verify-shard head, gathered sampler and draft attention seams` | nvidia,perf | main | - |
| - | [#52673](https://github.com/sgl-project/sglang/pull/52673) `[Feat] [NVIDIA] disaggregation: Reduce the PD decode queue flags through the shared-memory exchange` | bug,nvidia | main | - |
| - | [#52674](https://github.com/sgl-project/sglang/pull/52674) `[Perf] disaggregation: Admit into decode slots freed in the same pass` | perf | main | - |
| - | [#52675](https://github.com/sgl-project/sglang/pull/52675) `[Perf] [NVIDIA] cuda-graph: Capture CUDA graphs at SGLANG_PLB_STREAM_PRIORITY` | nvidia,perf | main | - |
| - | [#52676](https://github.com/sgl-project/sglang/pull/52676) `[Perf] [NVIDIA] moe: Finalize TRT-LLM Gen NVFP4 rows into the A2A combine buffer` | nvidia,perf,quant | main | - |
| - | [#52677](https://github.com/sgl-project/sglang/pull/52677) `[Perf] [NVIDIA] gemm: Tuned cuBLASLt algorithms for per-tensor FP8 bmm_fp8 shapes` | nvidia,perf,quant | main | - |
| - | [#52678](https://github.com/sgl-project/sglang/pull/52678) `[Perf] [NVIDIA] logits: Write the TP LM-head all-to-all blocks straight into fp32 logits` | nvidia,perf | main | - |
| - | [#52679](https://github.com/sgl-project/sglang/pull/52679) `[Perf] [NVIDIA] linear-attn: Wider gated-norm and GDN-gating prefill tiles, one-launch state copies` | nvidia,perf | main | - |
| - | [#52680](https://github.com/sgl-project/sglang/pull/52680) `[Perf] [NVIDIA] moe: Keep the 64-row CuTe DSL NVFP4 MoE layout on a PD prefill` | nvidia,perf,quant | main | - |
| - | [#52681](https://github.com/sgl-project/sglang/pull/52681) `[Feat] disaggregation: Seat landed PD decode requests in arrival order` |  | main | - |
| - | [#52682](https://github.com/sgl-project/sglang/pull/52682) `[Perf] hicache: Make the L3 storage tier an opt-in victim tier of the host tier` | perf | main | - |
| - | [#52683](https://github.com/sgl-project/sglang/pull/52683) `[Perf] disaggregation: Overlap the stages of a PP PD prefill` | perf | main | - |
| - | [#52684](https://github.com/sgl-project/sglang/issues/52684) `[Bug] sgl-kernel: apply_shuffle_mul_sum crashes on empty, narrow or unaligned inputs` | bug,perf | ? | - |
| - | [#52685](https://github.com/sgl-project/sglang/pull/52685) `[Fix] sgl-kernel: Fix empty, narrow and unaligned inputs in apply_shuffle_mul_sum` | bug,perf | main | - |
| - | [#52688](https://github.com/sgl-project/sglang/pull/52688) `[Fix] bench: Preserve results when server_info is unavailable` | bug,perf | main | - |
| - | [#52691](https://github.com/sgl-project/sglang/pull/52691) `[Feat] diffusion: Profile disk weight update phases` | perf | main | - |
| - | [#52694](https://github.com/sgl-project/sglang/issues/52694) `[Feature] HiCache: make L3 an overflow (victim) tier of L2 instead of a mirror` | risk | ? | - |
| - | [#52696](https://github.com/sgl-project/sglang/pull/52696) `[Fix] [NVIDIA] deterministic: Make the MXFP8 dense path batch-invariant on SM107 with FlashInfer's batch-invar` | bug,infra,nvidia,quant | main | - |
| - | [#52697](https://github.com/sgl-project/sglang/pull/52697) `[Fix] observability: Propagate init op and parent span link in TraceReqContextAsync.copy_for_thread and clear ` | bug,infra | main | - |
| - | [#52698](https://github.com/sgl-project/sglang/pull/52698) `[Feat] [CPU] inkling2: Add Intel Xeon AMX and speculative decoding support for Inkling-2-Mini` | nvidia,perf,quant | main | - |
| - | [#52700](https://github.com/sgl-project/sglang/pull/52700) `[Fix] benchmark: Publish complete shared-prefix dataset caches atomically` | bug,perf | main | - |
| - | [#52702](https://github.com/sgl-project/sglang/pull/52702) `[Fix] linker: Load refused or evicted prefetch hits layer-wise at admission` | bug,infra,perf | main | - |
| - | [#52704](https://github.com/sgl-project/sglang/pull/52704) `[Fix] hf_transformers: load strict-dataclass configs and abstract tokenizer_class checkpoints` | bug | main | - |
| - | [#52708](https://github.com/sgl-project/sglang/pull/52708) `[Feat] bench: Add the openai dataset to sglang-bench` | perf | main | - |
| - | [#52711](https://github.com/sgl-project/sglang/pull/52711) `[Doc] cookbook: add A100 80 GB to MiniMax-H3-Image with a measured recipe` |  | main | - |
| - | [#52714](https://github.com/sgl-project/sglang/pull/52714) `[Perf] Scheduler: Retire out-of-window SWA rows when a prefill completes` | infra,perf | main | - |
| - | [#52715](https://github.com/sgl-project/sglang/pull/52715) `[Fix] engine: Let the schedulers release in userspace on Engine.shutdown, and confirm their connection at star` | bug,infra | main | - |
| - | [#52716](https://github.com/sgl-project/sglang/pull/52716) `[CI] vlm: Expand audio OpenAI server coverage` | infra | main | - |
| - | [#52717](https://github.com/sgl-project/sglang/pull/52717) `[Fix] cuda_graph: Release captured graphs before tearing down distributed state` | bug,infra | main | - |
| - | [#52718](https://github.com/sgl-project/sglang/pull/52718) `[Fix] llama4: Load NVIDIA's ModelOpt NVFP4 Llama 4 checkpoints` | bug,nvidia,quant | main | - |
| - | [#52719](https://github.com/sgl-project/sglang/pull/52719) `[Perf] scheduler: Skip the min-free-slots delay when the waiting requests fit` | perf | main | - |
| P1 | [#52720](https://github.com/sgl-project/sglang/issues/52720) `[Bug] Hybrid cache: the second turn of a chat prefills the whole prompt again on Qwen3.5 / Qwen3.8` | perf | ? | - |
| - | [#52721](https://github.com/sgl-project/sglang/pull/52721) `[Feat] hy4_flash: Support CPU host Engram table (UVA) and opt-in host_backend 4-layer relay prefetch for IAA/C` | perf | main | - |
| - | [#52723](https://github.com/sgl-project/sglang/pull/52723) `[Feat] [NPU] Engram: offload DSV4.1 tables to the memfabric acc_offload host pool(A3/A5)` | infra,perf | main | - |
| - | [#52724](https://github.com/sgl-project/sglang/pull/52724) `[Fix] mem_cache: Keep a hybrid model's prompt-end checkpoint at checkpoint level 2` | bug,perf | main | - |
| - | [#52725](https://github.com/sgl-project/sglang/pull/52725) `[Doc] gemma4: Document text serving on two Tesla T4 GPUs` |  | main | - |
| - | [#52729](https://github.com/sgl-project/sglang/pull/52729) `[Fix] kernels/gemm: Order fused_hc_mix launches across CUDA streams` | bug,nvidia,perf | main | - |
| - | [#52730](https://github.com/sgl-project/sglang/pull/52730) `[Fix] lora: Support partial fused projections in weight normalization` | bug,perf | main | - |
| - | [#52731](https://github.com/sgl-project/sglang/pull/52731) `[Feat] [Intel] attention: Support Dense MLA Decode Context Parallelism` |  | main | - |
| - | [#52732](https://github.com/sgl-project/sglang/issues/52732) `DeepSeek-V4.1 CP8 + Mooncake: eliminate external KV storage amplification with per-pool sharing and SWA replay` |  | ? | - |
| - | [#52736](https://github.com/sgl-project/sglang/issues/52736) `[Feature] Align deterministic Triton decode and single-chain EAGLE3 verification for reproducible greedy outpu` | rocm | ? | - |
| - | [#52737](https://github.com/sgl-project/sglang/pull/52737) `[Feat] [MLX] sampling: Add in-graph sampling penalties and min_new_tokens` |  | main | - |
| - | [#52739](https://github.com/sgl-project/sglang/pull/52739) `[Perf] moe: Add H200 block-FP8 MoE configs for GLM-5.3-Flash TP8` | nvidia,perf,quant | main | - |
| - | [#52740](https://github.com/sgl-project/sglang/pull/52740) `[Fix] [Intel] attn: allocate MLA flash_mla workspace before CUDA-graph capture/replay` | bug,infra,nvidia | main | - |
| - | [#52741](https://github.com/sgl-project/sglang/pull/52741) `[Fix] disaggregation: Stage a PP prefill's KV by position when the peers report no layer ids` | bug,perf | main | - |
| - | [#52742](https://github.com/sgl-project/sglang/pull/52742) `[Weight Cache] [Intel] Add Level Zero VMM backend for XPU` | nvidia,perf | main | - |
| - | [#52745](https://github.com/sgl-project/sglang/pull/52745) `[Feat] diffusion: wire progressive resolution into the Qwen-Image 2.1 pipeline` | perf | main | - |
| - | [#52746](https://github.com/sgl-project/sglang/pull/52746) `[Perf] [NVIDIA] batch-invariant: enable segmented split-K bf16 matmul on SM80` | nvidia,perf | main | - |
| - | [#52750](https://github.com/sgl-project/sglang/pull/52750) `[Fix] [Intel] mm-global-cache: Run the multimodal embedding cache on XPU` | bug,nvidia,perf | main | - |
| - | [#52752](https://github.com/sgl-project/sglang/pull/52752) `[Fix] disaggregation: Fail a mismatched bootstrap_room across the decode attention-TP group at the metadata ga` | bug | main | - |
| - | [#52755](https://github.com/sgl-project/sglang/pull/52755) `[Fix] hicache/mooncake: actionable warmup errors, warn on inherited nvlink protocol` | bug | main | - |
| - | [#52757](https://github.com/sgl-project/sglang/pull/52757) `[Fix] scheduler: Avoid premature preemption while HiCache storage prefetch is pending` | bug | main | - |
| - | [#52760](https://github.com/sgl-project/sglang/pull/52760) `[Fix] diffusion/minimax-h3-image: Skip the Diffusers-layout weight copies at download` | bug,perf | main | - |
| - | [#52761](https://github.com/sgl-project/sglang/issues/52761) `[Bug] [Diffusion] MiniMax-H3-Image does not start on a 24 GB GPU + 32 GB host (plain command and derived 4090 ` | perf | ? | - |
| - | [#52762](https://github.com/sgl-project/sglang/issues/52762) `[Feature] diffusion: Q4 roadmap proposal: fast MiniMax-H3 image ↔ video switching on consumer GPUs` | perf | ? | - |
| P1 | [#52764](https://github.com/sgl-project/sglang/pull/52764) `[Perf] [AMD] GLM-5.3-Flash: Faster DSA decode and verify steps on gfx950` | infra,perf,rocm | main | - |
| - | [#52765](https://github.com/sgl-project/sglang/pull/52765) `[Perf] [AMD] GLM-5.3-Flash: Lighter NextN draft step on ROCm` | infra,perf,rocm | main | - |
| - | [#52766](https://github.com/sgl-project/sglang/pull/52766) `[Perf] [AMD] spec: Fewer launches per EAGLE step on HIP` | infra,perf,rocm | main | - |
| P0 | [#52767](https://github.com/sgl-project/sglang/pull/52767) `[Fix] [AMD] dsv4: Make the gfx942 fp8 cast match torch's e4m3fnuz` | bug,perf,quant,rocm | main | - |
| - | [#52768](https://github.com/sgl-project/sglang/pull/52768) `[Doc] cookbook: Add an RTX PRO 6000 High-Throughput recipe for DeepSeek-V4.1` | perf | main | - |
| - | [#52770](https://github.com/sgl-project/sglang/pull/52770) `[Perf] [AMD] dsv41: Scheduler-side engram row staging on HIP` | infra,perf,rocm | main | - |
| - | [#52771](https://github.com/sgl-project/sglang/pull/52771) `[Perf] scheduler: Load-adaptive prefill budget for the coalescing prefill delayer` | infra,perf,rocm | main | - |
| - | [#52772](https://github.com/sgl-project/sglang/pull/52772) `[Feat] hicache: Export host window pool usage and host evictions for hybrid-SWA models` | perf | main | - |
| - | [#52773](https://github.com/sgl-project/sglang/pull/52773) `[Perf] [NPU] kimi-k3.1: Prefill and DFLASH speculative decoding optimizations` | perf | main | - |
| - | [#52775](https://github.com/sgl-project/sglang/pull/52775) `[Fix] diffusion/ltx2: Take the guider rescale std over the whole latent under sequence parallelism` | bug,infra,perf | main | - |
| - | [#52778](https://github.com/sgl-project/sglang/pull/52778) `[Feat] entrypoints: Add --warmups all and bound warmup input lengths by context_len` |  | main | - |
| - | [#52781](https://github.com/sgl-project/sglang/pull/52781) `[Feat] api.v1: Add per-rank scheduler load snapshots` | infra | main | - |
| - | [#52783](https://github.com/sgl-project/sglang/pull/52783) `[Fix] moe/quantization: Dispatch hybrid MXFP4 by GPU architecture` | bug,quant | main | - |
| - | [#52785](https://github.com/sgl-project/sglang/pull/52785) `[Fix] tests: Restore torch default device after LoRA and quantization tests` | bug,nvidia,quant | main | - |
| - | [#52786](https://github.com/sgl-project/sglang/pull/52786) `[Fix] qsa: Add index_n_heads to the DP padding test's fake indexer` | bug,infra | main | - |
| - | [#52789](https://github.com/sgl-project/sglang/pull/52789) `[Perf] inkling2: widen the fused MoE preprocess position pack to 13 bits` | perf | main | - |
| - | [#52791](https://github.com/sgl-project/sglang/pull/52791) `[Feat] [NPU] DFlash2: Enable selector rejection sampling with row-wise target-filter fallback` |  | qwen_optimize | - |
| - | [#52792](https://github.com/sgl-project/sglang/pull/52792) `[Fix] attention: Expose the serving child's forward_metadata on HybridAttnBackend` | bug,infra | main | - |
| - | [#52794](https://github.com/sgl-project/sglang/pull/52794) `[Fix] attention: Fence SM12x FA4 K/V reads before a TMA-loaded stage is released` | bug,infra,nvidia,perf | main | - |
| - | [#52795](https://github.com/sgl-project/sglang/pull/52795) `[Fix] [NVIDIA] nvfp4: Pad 96-wide gated MoE shards for Marlin` | bug,infra,nvidia,quant | main | - |
| - | [#52796](https://github.com/sgl-project/sglang/pull/52796) `[Fix] [NVIDIA] modelopt-nvfp4: Keep w3's global scale on FlashInfer CUTLASS and CuTe DSL` | bug,infra,nvidia,quant | main | - |
| - | [#52797](https://github.com/sgl-project/sglang/issues/52797) `[Bug] BF16 autotuning exceeds DeepEP dispatch capacity at startup on MiMo-V2.6-Flash-RL` | nvidia,perf | ? | - |
| - | [#52798](https://github.com/sgl-project/sglang/pull/52798) `[Fix] observability: Guard MooncakeTrace nil/exception slices and None startup_time fields` | bug,infra | main | - |
| - | [#52800](https://github.com/sgl-project/sglang/pull/52800) `[Perf] DeepSeek-V4: Keep logical decode graph sizes under CP decode attention TP` | perf | main | - |
| - | [#52801](https://github.com/sgl-project/sglang/pull/52801) `[Perf] kimi-k3: Merge KDA [qkvg \| f_a \| b] and MLA [qkv_a \| g_proj] projections on CUDA` | nvidia,perf | main | - |
| - | [#52802](https://github.com/sgl-project/sglang/pull/52802) `[Fix] lora: Skip the CuTeDSL MoE LoRA tests on SM12x` | bug | main | - |
| - | [#52803](https://github.com/sgl-project/sglang/pull/52803) `[Fix] gemm: Compare dsv3_fused_a_gemm against an FP32 reference` | bug,perf | main | - |
| - | [#52805](https://github.com/sgl-project/sglang/pull/52805) `[Fix] kernels: Skip HiCache TMA and tiny-GEMM API tests the device declines` | bug,perf | main | - |
| - | [#52806](https://github.com/sgl-project/sglang/pull/52806) `[Perf] linker: Answer scheduling probes from a waiting request's last store lookup` | perf | main | - |
| - | [#52807](https://github.com/sgl-project/sglang/pull/52807) `[Fix] megamoe: Size token budgets per SP-MoE rank` | bug | main | - |
| - | [#52808](https://github.com/sgl-project/sglang/issues/52808) `[Bug] MegaMoE compares DP-group token counts against per-rank cap under attention DP + SP-MoE` |  | ? | - |
| - | [#52811](https://github.com/sgl-project/sglang/pull/52811) `[Perf] [AMD] muse-spark: Expert placement for the gfx950 MXFP4 experts` | infra,perf,quant,rocm | main | - |
| - | [#52812](https://github.com/sgl-project/sglang/pull/52812) `[Perf] [AMD] muse-spark: Faster prefill-width QKV/O, pooler/unpooler and BF16 expert GEMMs` | infra,perf,rocm | main | - |
| - | [#52814](https://github.com/sgl-project/sglang/pull/52814) `[Feat] [AMD] muse-spark: Run the ROCm model as pipeline stages` | rocm | main | - |
| - | [#52815](https://github.com/sgl-project/sglang/pull/52815) `[Feat] disaggregation: Whole-page KV transfer into a decode with fewer attention-TP ranks (MoRI)` |  | main | - |
| - | [#52816](https://github.com/sgl-project/sglang/pull/52816) `[Perf] [AMD] muse-spark: Faster dense GEMMs and less per-layer overhead in the decode / verify step` | infra,perf,rocm | main | - |
| - | [#52817](https://github.com/sgl-project/sglang/pull/52817) `[Feat] [AMD] dflash: Transfer the draft KV under PD on full-attention slots or with the window state` | rocm | main | - |
| - | [#52818](https://github.com/sgl-project/sglang/issues/52818) `[Feature] Add opt-in FlashTopK prefill indexer top-k backend for DSA and KPool (SM90 + SM100)` | nvidia | ? | - |
| - | [#52819](https://github.com/sgl-project/sglang/pull/52819) `[Fix] decisions: Accept cache_salt and report cached tokens` | bug,infra | main | - |
| - | [#52821](https://github.com/sgl-project/sglang/issues/52821) `[Bug] scheduler: after a KV-budget rejection the queue waits for a request to finish, though the budget grows ` |  | ? | - |
| - | [#52822](https://github.com/sgl-project/sglang/pull/52822) `[Perf] [NVIDIA] attention: Add opt-in FlashTopK prefill indexer top-k for DSA and KPool on SM90 and SM100` | infra,nvidia,perf | main | - |
| - | [#52823](https://github.com/sgl-project/sglang/issues/52823) `[Feature] HiCache: choose between L3 fetch and prefill from estimated completion times` |  | ? | - |
| - | [#52824](https://github.com/sgl-project/sglang/pull/52824) `[Fix] moe: Bound BF16 autotune batches by DeepEP decode capacity` | bug,infra,nvidia,perf | main | - |
| - | [#52826](https://github.com/sgl-project/sglang/pull/52826) `[Feat] unified_cache: Run the UMBP direct linker on pipeline stages` | perf | main | - |
| - | [#52827](https://github.com/sgl-project/sglang/pull/52827) `[Feat] [AMD] muse-spark: Run the ROCm model under attention DP with MORI-EP experts` | perf,rocm | main | - |
| - | [#52829](https://github.com/sgl-project/sglang/pull/52829) `[Feat] [AMD] muse-spark: PD KV transfer from pipeline-stage prefill to TP decode` | rocm | main | - |
| - | [#52832](https://github.com/sgl-project/sglang/pull/52832) `[Perf] qwen3_vl: Use channels-last F.interpolate for ViT position embeddings` | perf | main | - |
| - | [#52833](https://github.com/sgl-project/sglang/issues/52833) `Out-of-vocab or negative token ids in custom_logit_processor / token_ids_logprobs crash the engine or silently` | bug,risk | ? | - |
| - | [#52835](https://github.com/sgl-project/sglang/pull/52835) `[Fix] sampling: validate and bound token_ids against vocabulary (#52833)` | bug | main | - |
| - | [#52837](https://github.com/sgl-project/sglang/pull/52837) `[Fix] scheduler: Retry admission while the new token ratio decays` | bug | main | - |
| - | [#52838](https://github.com/sgl-project/sglang/pull/52838) `[Perf] scheduler: Avoid copying cached prefix tokens in prepare_for_extend` | perf | main | - |
| - | [#52841](https://github.com/sgl-project/sglang/pull/52841) `[Perf] dsv4: Route Hopper candidate scoring through paged DeepGEMM` | nvidia,perf | main | - |
| - | [#52842](https://github.com/sgl-project/sglang/pull/52842) `[Feat] Hy4-Flash: Support FP8 KV cache with learnable attention sinks on Hopper` | nvidia,perf,quant | main | - |
| - | [#52844](https://github.com/sgl-project/sglang/pull/52844) `[Fix] tests: Clear is_sm120 in the mHC prenorm-refresh platform override` | bug,nvidia | main | - |
| - | [#52845](https://github.com/sgl-project/sglang/pull/52845) `[Fix] parser: Fall back to the checkpoint chat template when tml-renderers cannot bind` | bug | main | - |
| - | [#52846](https://github.com/sgl-project/sglang/pull/52846) `[Perf] function_call: Resolve Hunyuan tool tokens in one vocabulary scan` | perf | main | - |
| - | [#52847](https://github.com/sgl-project/sglang/pull/52847) `[Fix] tests: Skip the DeepGEMM paged MQA metadata comparison on SM12x` | bug | main | - |
| - | [#52849](https://github.com/sgl-project/sglang/pull/52849) `[Feat] [NPU] DSpark: Enable DeepSeek V4.1 compact verify on Ascend A3 and A5` | perf | main | - |
| - | [#52850](https://github.com/sgl-project/sglang/pull/52850) `[Fix] quantization: Compare JIT and AOT per-token-group quant v2 within one FP8 step` | bug,perf,quant | main | - |
| - | [#52852](https://github.com/sgl-project/sglang/pull/52852) `[Perf] multimodal: Convert CPU image features to BF16 before GPU transfer` | perf | main | - |
| - | [#52854](https://github.com/sgl-project/sglang/issues/52854) `[Bug] Scheduler deadlocks silently on VLM request admission with --mm-feature-transport cuda_ipc (TP>1): perma` | bug,risk | ? | - |
| - | [#52856](https://github.com/sgl-project/sglang/pull/52856) `[Fix] kda: Run FlashInfer decode and verify with the safe gate` | bug,nvidia | main | - |
| - | [#52859](https://github.com/sgl-project/sglang/pull/52859) `[Perf] diffusion: Exchange a replicated K/V prefix's Q/K/V in one packed all-to-all` | bug,perf | main | - |
| - | [#52860](https://github.com/sgl-project/sglang/pull/52860) `[Perf] [AMD] diffusion: Run the Qwen-Image-2.1 Triton RoPE, QK-norm and fused residual-modulation paths on ROC` | perf,rocm | main | - |
| - | [#52861](https://github.com/sgl-project/sglang/pull/52861) `[Perf] [AMD] diffusion: Enable the Qwen-Image-2.1 VAE decoder fast paths on ROCm` | perf,rocm | main | - |
| - | [#52862](https://github.com/sgl-project/sglang/pull/52862) `[Perf] [AMD] diffusion: Run Qwen-Image-2.1 Q/K/V and gate/up as packed GEMMs on ROCm` | perf,rocm | main | - |
| - | [#52864](https://github.com/sgl-project/sglang/pull/52864) `[Fix] [NVIDIA] kda_kernels: Fence SM120 NVFP4 GEMM stage reads before the TMA refill` | bug,nvidia,perf,quant | main | - |
| - | [#52865](https://github.com/sgl-project/sglang/pull/52865) `[Fix] [NVIDIA] attention: Fence SM120 FA4 K/V stage reads before the TMA refill` | bug,nvidia,perf | main | - |
| - | [#52866](https://github.com/sgl-project/sglang/pull/52866) `[Fix] function_call: Keep raw text for scalar values of string-typed GLM-4.5 arguments` | bug | main | - |
| - | [#52867](https://github.com/sgl-project/sglang/pull/52867) `Feat/vpp fixed tp` | perf | main | - |
| - | [#52868](https://github.com/sgl-project/sglang/pull/52868) `[Fix] tbo: Build consistent children for MIXED batches and seq-boundary splits` | bug,infra | main | - |
| - | [#52869](https://github.com/sgl-project/sglang/pull/52869) `[Perf] tbo: Overlap TP all-reduces with the other micro-batch on plain-TP Qwen3-MoE prefill` | perf | main | - |
| - | [#52871](https://github.com/sgl-project/sglang/pull/52871) `[Feat] disaggregation: Support deferred decode KV allocation with NIXL` |  | main | - |
| - | [#52872](https://github.com/sgl-project/sglang/pull/52872) `[Feat] disaggregation: Support GLM5Next CP/TP group sharing with NIXL` |  | main | - |
| - | [#52875](https://github.com/sgl-project/sglang/pull/52875) `[Feat] sgl-router: Add model attribution to responses` |  | main | - |
| - | [#52876](https://github.com/sgl-project/sglang/pull/52876) `[Fix] multimodal/transport: Bound the CUDA IPC feature ready wait` | bug,infra,nvidia | main | - |
| - | [#52878](https://github.com/sgl-project/sglang/issues/52878) `[Bug] glm47 streaming emits duplicate JSON keys when a tool parameter is repeated` |  | ? | - |
| - | [#52879](https://github.com/sgl-project/sglang/pull/52879) `[Fix] glm47: Keep the first value of repeated tool parameters` | bug | main | - |
| - | [#52880](https://github.com/sgl-project/sglang/pull/52880) `[Perf] gdn: Key the decode ReplaySSM ring by request row` | perf | main | - |
| - | [#52881](https://github.com/sgl-project/sglang/pull/52881) `[Feature] HiCache: egm storage backend (host memory over NVLink fabric handles)` |  | main | - |
| - | [#52884](https://github.com/sgl-project/sglang/pull/52884) `[Perf] [NVIDIA] muse_spark/moe: Localize the decode routed MoE across SM107 locality domains` | nvidia,perf | main | - |
| - | [#52886](https://github.com/sgl-project/sglang/pull/52886) `[Fix] observability: Make func_timer and cpu_monitor registration idempotent and prevent decorator label mutat` | bug | main | - |
| - | [#52887](https://github.com/sgl-project/sglang/pull/52887) `[Fix] quantization: Pad the hidden size of compressed-tensors NVFP4 MoE on TRT-LLM` | bug,nvidia,quant | main | - |
| - | [#52888](https://github.com/sgl-project/sglang/issues/52888) `[Bug] HiCache: L3 reads run at half speed while the scheduler waits for them` | perf | ? | - |
| - | [#52889](https://github.com/sgl-project/sglang/pull/52889) `[Perf] hicache: Wait on the request socket while storage I/O is in flight` | perf | main | - |
| - | [#52890](https://github.com/sgl-project/sglang/pull/52890) `[Fix] hicache: Drain cache-mode PP storage queues only up to what every stage has received` | bug,perf | main | - |
| - | [#52891](https://github.com/sgl-project/sglang/issues/52891) `[Bug] HiCache cache mode: with a store slower than prefill, recently used prompts end up in neither L2 nor L3` | perf | ? | - |
| - | [#52892](https://github.com/sgl-project/sglang/pull/52892) `[Fix] npu: Use %-style formatting in the _call_once debug log` | bug | main | - |
| - | [#52893](https://github.com/sgl-project/sglang/pull/52893) `[Fix] scheduler: Correct overcounting of tokens waiting for prefill` | bug | main | - |
| - | [#52898](https://github.com/sgl-project/sglang/pull/52898) `[Perf] diffusion/flux2: Drop the text encoder layers after the last hidden state read` | perf | main | - |
| - | [#52902](https://github.com/sgl-project/sglang/pull/52902) `[Feat] [AMD] inkling2: Serve Quark-quantized Inkling-2-Mini on MI355X` | nvidia,perf,quant,rocm | main | - |
| - | [#52903](https://github.com/sgl-project/sglang/pull/52903) `[Fix] [Intel] mem_cache: Serve hybrid Mamba models on intel_xpu with the radix cache on` | bug,perf | main | - |
| - | [#52905](https://github.com/sgl-project/sglang/pull/52905) `[Feat] disaggregation: Support DCP-M to DCP-N PD KV relayout for MLA and hybrid-MLA` |  | main | - |
| - | [#52909](https://github.com/sgl-project/sglang/pull/52909) `[Fix] [Intel] mem_cache: Serve hybrid Mamba models on intel_xpu with the radix cache on (validation copy of #5` | bug,perf | main | - |
| - | [#52910](https://github.com/sgl-project/sglang/pull/52910) `[Feat] [NVIDIA] beam: Serve NVFP4 Beam on RTX PRO 6000 (SM120)` | infra,nvidia,quant | main | - |
| - | [#52915](https://github.com/sgl-project/sglang/pull/52915) `[Perf] diffusion/kernels: Keep request sizes out of the LTX-2, Anima and Nomas RoPE constexprs` | infra,perf | main | - |
| - | [#52917](https://github.com/sgl-project/sglang/pull/52917) `[CI] [AMD] mono-kernel: Check that sgl-amd-mono's sglang imports resolve` | infra,perf,rocm | main | - |
| - | [#52921](https://github.com/sgl-project/sglang/pull/52921) `[Refactor] runtime: Enable general optimizations by default` | infra,perf | main | - |
| - | [#52922](https://github.com/sgl-project/sglang/pull/52922) `[Doc] [Intel] xpu: Note v0.5.23 pinning, tag index gap, venv pip, and setvars shadowing` | nvidia | main | - |
| - | [#52928](https://github.com/sgl-project/sglang/pull/52928) `[Fix] scheduler: reject pathological stop_regex before match` | bug | main | - |
| - | [#52931](https://github.com/sgl-project/sglang/pull/52931) `[Doc] diffusion/minimax-h3-image: Add measured RTX 4090 and image + video server guidance` | perf | main | - |
| - | [#52932](https://github.com/sgl-project/sglang/pull/52932) `[Feat] diffusion/minimax-h3: Add a converter to native QKV layout` | perf | main | - |
| - | [#52939](https://github.com/sgl-project/sglang/pull/52939) `[Fix] rust-server: Accept bare base64 JPEG in image_data` | bug,infra | main | - |
| - | [#52940](https://github.com/sgl-project/sglang/pull/52940) `[Fix] mem-cache: Retain SWA behind the replay-trimmed prefix frontier` | bug,perf | main | - |
| - | [#52941](https://github.com/sgl-project/sglang/pull/52941) `[Fix] diffusion: Require msgpack 1.2.3 or newer across manifests` | bug,infra,perf | main | - |
| - | [#52944](https://github.com/sgl-project/sglang/pull/52944) `[Fix] diffusion/pi05: Validate and use bundled checkpoint tokenizers` | bug,infra,perf | main | - |
| - | [#52945](https://github.com/sgl-project/sglang/pull/52945) `[Perf] forward-batch: Dispatch local token counts through platform operators` | infra,perf | main | - |
| - | [#52950](https://github.com/sgl-project/sglang/pull/52950) `[Doc] cookbook: Enable the Hunyuan reasoning and tool-call parsers for Hy4-flash` |  | main | - |
| - | [#52951](https://github.com/sgl-project/sglang/pull/52951) `[Fix] parser: Fix code completion template handling when request.suffix is None` | bug | main | - |
| - | [#52953](https://github.com/sgl-project/sglang/pull/52953) `[Feat] [NPU] hicache: Share host capacity between native BF16 V4.1 full and sliding-window pages` |  | main | - |
| P1 | [#52963](https://github.com/sgl-project/sglang/pull/52963) `[Feat] distributed: Keep eager collectives on PyNccl with SGLANG_PYNCCL_OUTSIDE_GRAPHS` |  | main | - |
| - | [#52967](https://github.com/sgl-project/sglang/pull/52967) `[Refactor] sgl-router: separate routing from request forwarding` |  | main | - |
| - | [#52972](https://github.com/sgl-project/sglang/pull/52972) `[Perf] [NVIDIA] kimi-k3: Add an opt-in die-local routed MoE for DFlash target verify on two-die GPUs` | nvidia,perf,quant | main | - |
| - | [#52977](https://github.com/sgl-project/sglang/pull/52977) `[Fix] [AMD] custom_all_reduce: stage through uncached memory without XGMI` | bug,rocm | main | - |
| - | [#52978](https://github.com/sgl-project/sglang/pull/52978) `[Fix] [AMD] sgl-kernel: build the ROCm AOT kernels with C++20 and honor AMDGPU_TARGET` | bug,infra,perf,rocm | main | - |
| - | [#52979](https://github.com/sgl-project/sglang/pull/52979) `[Fix] [AMD] diffusion: let auto mode choose layerwise offload on ROCm` | bug,perf,rocm | main | - |
| - | [#52981](https://github.com/sgl-project/sglang/pull/52981) `[Perf] [NVIDIA] kv-cache: fuse the fp8 K/V cast into the pool store and write fp8 q from the RoPE kernel (Gemm` | infra,nvidia,perf,quant | main | - |
| - | [#52982](https://github.com/sgl-project/sglang/issues/52982) `[RFC] Upstream reusable SGLang changes from slime's rollout patches` | bug | ? | - |
| - | [#52983](https://github.com/sgl-project/sglang/pull/52983) `[Fix] benchmark: Reject empty embedding responses` | bug,perf | main | - |
| - | [#52989](https://github.com/sgl-project/sglang/pull/52989) `[Perf] models: Skip redundant hidden_states.clone() in Qwen2Moe dual-stream when experts are non-inplace` | perf | main | - |
| - | [#52991](https://github.com/sgl-project/sglang/pull/52991) `[Fix] [NPU] kvcache: Match DeepSeek V4 pool budget to physical allocations` | bug,infra | main | - |
| - | [#52992](https://github.com/sgl-project/sglang/issues/52992) `[Bug] dsa: FP4 indexer query changes during DFLASH target verification` | bug,quant | ? | - |
| - | [#52993](https://github.com/sgl-project/sglang/pull/52993) `[Fix] dsa: Keep FP4 indexer query projection on the current stream during verify capture` | bug,quant | main | - |
| - | [#52994](https://github.com/sgl-project/sglang/pull/52994) `[Fix] frontend: Preserve RuntimeEndpoint streaming errors` | bug | main | - |
| - | [#52995](https://github.com/sgl-project/sglang/issues/52995) `[Bug] Out-of-vocab or negative token ids in custom_logit_processor / token_ids_logprobs crash the engine or si` | bug,risk | ? | - |
| - | [#52997](https://github.com/sgl-project/sglang/pull/52997) `[Fix] http_server: Exit tokenizer workers when the launcher dies` | bug | main | - |
| - | [#52998](https://github.com/sgl-project/sglang/pull/52998) `[Perf] model_loader: Stage checkpoint tensors on the GPU for tensor-parallel loads` | perf | main | - |
| - | [#52999](https://github.com/sgl-project/sglang/pull/52999) `[Perf] attention: Count the m blocks a mixed SM12x FA4 batch really runs when picking splits` | nvidia,perf | main | - |
| - | [#53000](https://github.com/sgl-project/sglang/issues/53000) `[Tracking] Remove the DSv4.1 runtime switches from main` |  | ? | - |
| - | [#53001](https://github.com/sgl-project/sglang/pull/53001) `[Fix] sampling: validate disallowed token IDs before indexing` | bug | main | - |
| - | [#53002](https://github.com/sgl-project/sglang/pull/53002) `[Perf] [NPU] sampling: fuse the verify top-p/top-k renorm in one kernel` | infra,perf | main | - |
| - | [#53003](https://github.com/sgl-project/sglang/pull/53003) `[Perf] [AMD] kimi-k3: Fuse the DSA decode/verify prologue on gfx950 (Hyperloom)` | infra,perf,rocm | main | - |
| - | [#53004](https://github.com/sgl-project/sglang/pull/53004) `[Perf] spec: Take the draft top-1 token on vocab shards under TP` | perf | main | - |
| - | [#53006](https://github.com/sgl-project/sglang/pull/53006) `[Fix] benchmark: Report token totals for sampled requests` | bug,perf | main | - |
| - | [#53010](https://github.com/sgl-project/sglang/pull/53010) `[Feat] qwen3-asr: Support native Hugging Face checkpoint format` |  | main | - |
| - | [#53011](https://github.com/sgl-project/sglang/pull/53011) `[Perf] kernel: Pack multiple rows per CTA in silu_mul_clamp_kernel for small out_dim` | perf,quant | main | - |
| - | [#53012](https://github.com/sgl-project/sglang/pull/53012) `[Fix] flashinfer: Replay ragged verify under CUDA graphs` | bug,nvidia | main | - |
| - | [#53013](https://github.com/sgl-project/sglang/pull/53013) `[Perf] moe: Fuse silu_and_mul_clamp into FP8 per_token_group_quant for Triton block-FP8 MoE` | perf,quant,rocm | main | - |
| - | [#53014](https://github.com/sgl-project/sglang/pull/53014) `[Fix] parser: Keep streamed Harmony analysis tool-call arguments out of reasoning` | bug | main | - |
| - | [#53015](https://github.com/sgl-project/sglang/pull/53015) `[CI] lint: Normalize test paths in check_registered_tests on Windows` | infra | main | - |
| - | [#53016](https://github.com/sgl-project/sglang/pull/53016) `[Fix] sampling: Correct grammar in the logit_bias out-of-range error` | bug | main | - |
| - | [#53020](https://github.com/sgl-project/sglang/pull/53020) `[Feat] mem_cache: Save Mamba checkpoints where the next turn resumes` | perf | main | - |
| - | [#53021](https://github.com/sgl-project/sglang/pull/53021) `[Perf] attention: Gather a cached prefix's KV and run dense FA4 for long SM12x extends` | nvidia,perf | main | - |
| - | [#53023](https://github.com/sgl-project/sglang/pull/53023) `[Perf] [AMD] dsv41: Faster prefill small kernels (SwiGLU MXFP8, indexer top-k, MXFP8 quant)` | infra,perf,quant,rocm | main | - |
| - | [#53025](https://github.com/sgl-project/sglang/pull/53025) `[Fix] speculative: DSpark RoPE head-count under TP>1` | bug,infra | main | - |
| - | [#53027](https://github.com/sgl-project/sglang/pull/53027) `[Perf] radix-cache: Avoid RadixKey copies during Python prefix lookups` | infra,perf | main | - |
| - | [#53030](https://github.com/sgl-project/sglang/pull/53030) `[Fix] models: Keep the checkpoint name in Qwen2 legacy weight loading fallback` | bug | main | - |
| - | [#53038](https://github.com/sgl-project/sglang/issues/53038) `[Bug] HTTP tokenizer workers keep the listening port after the launcher receives SIGKILL` |  | ? | - |
| - | [#53039](https://github.com/sgl-project/sglang/pull/53039) `[Fix] connector: Keep S3 downloads within the local model directory` | bug,infra | main | - |
| - | [#53040](https://github.com/sgl-project/sglang/pull/53040) `[Perf] scheduler: Stop copying a waiting request's token ids on every pass` | perf | main | - |
| - | [#53041](https://github.com/sgl-project/sglang/pull/53041) `[Fix] connector: Honor KV file filters and validate download paths` | bug,infra | main | - |
| - | [#53042](https://github.com/sgl-project/sglang/pull/53042) `[Perf] [AMD] diffusion: Run ROCm Wan VAE Conv3d as native BF16 conv3d behind SGLANG_ROCM_VAE_NATIVE_CONV3D` | infra,perf,rocm | main | - |
| - | [#53043](https://github.com/sgl-project/sglang/pull/53043) `[Feat] mamba: Add an opt-in auto_high_throughput capacity policy` | perf | main | - |
| - | [#53044](https://github.com/sgl-project/sglang/pull/53044) `[Perf] [AMD] diffusion: Add opt-in FP32 Triton LayerNorm scale/shift for Wan on ROCm behind SGLANG_ROCM_TRITON` | infra,perf,quant,rocm | main | - |
| - | [#53047](https://github.com/sgl-project/sglang/pull/53047) `[Perf] [AMD] diffusion: Route Wan BF16 head-dim-128 attention to MHA v4 on ROCm behind SGLANG_ROCM_MHA_V4` | infra,perf,rocm | main | - |
| - | [#53048](https://github.com/sgl-project/sglang/pull/53048) `[Fix] connector: Honor credentials in Redis model URLs` | bug,infra | main | - |
| - | [#53049](https://github.com/sgl-project/sglang/pull/53049) `[Fix] constrained: Enforce length and complexity limits on structured output grammars` | bug | main | - |
| - | [#53051](https://github.com/sgl-project/sglang/pull/53051) `[Perf] [NVIDIA] dcp: Zero-SM copy-engine KV prefetch for MLA extend` | nvidia,perf | main | - |
| - | [#53054](https://github.com/sgl-project/sglang/pull/53054) `[Fix] [AMD] attention: guard None custom_mask in aiter CUDA-graph verify (DSpark MLA+TP)` | bug,infra,nvidia,rocm | main | - |
| - | [#53055](https://github.com/sgl-project/sglang/pull/53055) `[Feat] rust-server: Serve Qwen3.5, Qwen3.6, qwen4_exp, GLM-5.3-Flash and Nemotron 3.5 Super VL multimodal` | infra | main | - |
| - | [#53058](https://github.com/sgl-project/sglang/pull/53058) `[Perf] layer-boundary: Prefer fixed-size reduce-scatter for equal-length DP batches` | perf | main | - |
| - | [#53059](https://github.com/sgl-project/sglang/pull/53059) `[Perf] [NVIDIA] fp8: Add RTX PRO 6000 Max-Q block-FP8 configs for the MLA fused A projection` | nvidia,perf,quant | main | - |
| - | [#53061](https://github.com/sgl-project/sglang/pull/53061) `[Perf] [NVIDIA] fused_moe: Add RTX PRO 6000 Max-Q Triton 3.8.0 configs for Qwen3, GLM, DeepSeek-V2-Lite, Nemot` | nvidia,perf,quant,rocm | main | - |
| - | [#53062](https://github.com/sgl-project/sglang/issues/53062) `[Refactor] WIP features in PR50205` |  | ? | - |
| - | [#53063](https://github.com/sgl-project/sglang/pull/53063) `[Perf] [AMD] gfx115x: route FP32-output lm_head to the split-K Triton head` | perf,rocm | main | - |
| - | [#53065](https://github.com/sgl-project/sglang/pull/53065) `[Fix] function_call: Keep whitespace in DeepSeek DSML string arguments` | bug,infra | main | - |
| - | [#53066](https://github.com/sgl-project/sglang/issues/53066) `[Feature] Discover individual workers from headless Service DNS in sgl-router` |  | ? | - |
| - | [#53070](https://github.com/sgl-project/sglang/pull/53070) `[Fix] hicache: stage Mamba CoW from device prefix when load-back falls back` | bug,perf | main | - |
| - | [#53071](https://github.com/sgl-project/sglang/pull/53071) `[Perf] MoE: Skip inactive MXFP4 Marlin EP rows during top-k reduction` | perf,quant | main | - |
| - | [#53072](https://github.com/sgl-project/sglang/pull/53072) `[Perf] [AMD] gdn: Fuse the Qwen3.8 GDN prefill prologue (Conv1D, QKV split, gates) on gfx950` | perf,rocm | main | - |
| - | [#53073](https://github.com/sgl-project/sglang/pull/53073) `[Fix] serving_chat: Drop message-level tools from the DSV3.2 prompt under tool_choice=none` | bug,infra | main | - |
| - | [#53074](https://github.com/sgl-project/sglang/pull/53074) `[Fix] tbo: Rebase child extend offsets and capture aux hidden states in overlapped layers` | bug | main | - |
| - | [#53075](https://github.com/sgl-project/sglang/pull/53075) `[Fix] hicache: Throttle write-through backup to prevent host eviction starvation` | bug,perf | main | - |
| - | [#53076](https://github.com/sgl-project/sglang/pull/53076) `[Perf] kv-shard: Remove host syncs in sharded extend and write plans (2/4)` | perf | main | - |
| - | [#53078](https://github.com/sgl-project/sglang/issues/53078) `[Feature] Precompile the Mamba2 prefill kernels for every Mamba2 model` | perf | ? | - |
| - | [#53079](https://github.com/sgl-project/sglang/issues/53079) `[Feature] rust/grpc: External DP-rank routing and disaggregation metadata parity on sglang.api.v1` |  | ? | - |
| - | [#53080](https://github.com/sgl-project/sglang/pull/53080) `[Feat] rust/grpc: Read DP rank and override metadata on Generate requests` |  | main | - |
| - | [#53081](https://github.com/sgl-project/sglang/pull/53081) `[Feat] WeightCache: Define the weight snapshot protocol, schema, and config` | infra,quant | main | - |
| - | [#53083](https://github.com/sgl-project/sglang/pull/53083) `[Feat] scheduler: Add opt-in starvation protection for shortest-prefill-first` |  | main | - |
| - | [#53084](https://github.com/sgl-project/sglang/pull/53084) `[Fix] [Ascend] hicache: Prewarm DeepSeek-V4 AiCPU kernels before Mooncake L3 setup` | bug,infra,perf | main | - |
| - | [#53085](https://github.com/sgl-project/sglang/issues/53085) `[Bug] Glm5Next compressed-tensors NVFP4 (RedHatAI/GLM-5.3-Flash-NVFP4): f_a_proj startup ValueError and silent` | perf,quant,risk | ? | - |
| - | [#53086](https://github.com/sgl-project/sglang/pull/53086) `[Fix] glm5_next: fix compressed-tensors ignore mapping and shared-experts fusion gate` | bug,perf,quant | main | - |
| - | [#53090](https://github.com/sgl-project/sglang/pull/53090) `[Fix] utils: Wake waiting readers when a queued writer is cancelled in RWLock.acquire_writer` | bug | main | - |
| - | [#53091](https://github.com/sgl-project/sglang/pull/53091) `[Fix] benchmark: Handle all-failed runs` | bug,perf | main | - |
| - | [#53092](https://github.com/sgl-project/sglang/issues/53092) `[Bug] DeepSeek-V4.1 Flash with DSpark hits a CUDA gather assertion on H100` | nvidia | ? | - |
| - | [#53093](https://github.com/sgl-project/sglang/pull/53093) `[Perf] diffusion/flux: Skip building the complex RoPE table on platforms that never read it` | perf | main | - |
| - | [#53094](https://github.com/sgl-project/sglang/pull/53094) `[Fix] deepseek-v4: Reserve RoPE rows for DSpark lookahead` | bug | main | - |
| - | [#53095](https://github.com/sgl-project/sglang/pull/53095) `[Perf] [AMD] deepseek-v4.1: Opt-in fused MoE routing (top-k + sort + MXFP8 quant) for verify steps of 257-2048` | perf,quant,rocm | main | - |
| P1 | [#53097](https://github.com/sgl-project/sglang/pull/53097) `[Perf] [AMD] deepseek-v4.1: Token-parallel prefill on gfx950` | perf,quant,rocm | main | - |
| - | [#53098](https://github.com/sgl-project/sglang/pull/53098) `[Perf] [AMD] deepseek-v4.1: Warm up token-parallel prefill at server start` | perf,rocm | main | - |
| - | [#53099](https://github.com/sgl-project/sglang/pull/53099) `[Fix] bench: Count tokens, not chunks, in peak output throughput` | bug,infra,perf | main | - |
| P1 | [#53101](https://github.com/sgl-project/sglang/pull/53101) `[Feat] [AMD] Mistral-Large-4: Serve the Quark MXFP4 checkpoint on MI35x (on top of #47271)` | infra,quant,rocm | main | - |
| - | [#53103](https://github.com/sgl-project/sglang/pull/53103) `[Perf] [NVIDIA] Qwen3.8-Flash-Next Blackwell optimizations (tcgen05 HC, FlashInfer QSA prefill/gvr_2, MNNVL AR` | nvidia,perf,quant | main | - |
| - | [#53104](https://github.com/sgl-project/sglang/pull/53104) `[CI] [NPU] multi-node: evaluate DeepSWE on a dedicated amd64 DinD pod` | infra | main | - |
| - | [#53105](https://github.com/sgl-project/sglang/pull/53105) `[Feat] [NPU] diffusion: Enable and optimize MiniMax-H3-Image on Ascend A3` | infra,perf | main | - |
| - | [#53110](https://github.com/sgl-project/sglang/pull/53110) `[Fix] deepseek-v4: Reject unsupported explicit attention backend and page size` | bug | main | - |
| - | [#53118](https://github.com/sgl-project/sglang/pull/53118) `[Fix] score: Validate label_token_ids against model token_id_vocab_size` | bug,infra | main | - |
| - | [#53119](https://github.com/sgl-project/sglang/pull/53119) `[Fix] benchmark: warn when fixed-length serving requests finish early` | bug,perf | main | - |
| - | [#53120](https://github.com/sgl-project/sglang/pull/53120) `[Fix] dsa: Gather packed FP8 KV for FlashMLA sparse decode` | bug,nvidia,perf,quant | main | - |
| - | [#53121](https://github.com/sgl-project/sglang/pull/53121) `[Fix] profiler: initialize stage counters without num_steps` | bug | main | - |
| - | [#53122](https://github.com/sgl-project/sglang/issues/53122) `[Question] Public kernel and benchmark for Strata Figure 5 (H200 GPU-assisted KV I/O)` | nvidia,perf | ? | - |
| - | [#53123](https://github.com/sgl-project/sglang/issues/53123) `[DSV4.1][SM90] Prefill indexer per-request torch loop dominates the scheduler thread; SGLANG_OPT_DSV41_SM90_DE` | nvidia | ? | - |
| - | [#53124](https://github.com/sgl-project/sglang/pull/53124) `[Fix] openai: Return per-choice spec_tokens_details for batched completion prompts` | bug,infra | main | - |
| - | [#53125](https://github.com/sgl-project/sglang/pull/53125) `[Fix] tokenizer_manager: Do not resend streamed text and logprobs in an incremental abort chunk` | bug | main | - |
| - | [#53126](https://github.com/sgl-project/sglang/pull/53126) `[Fix] glm47: End the tool grammar's reasoning at the `</think>` token, not at its spelling` | bug | main | - |
| - | [#53129](https://github.com/sgl-project/sglang/pull/53129) `[Perf] mem_cache: Keep only the newest Mamba state of each radix path in external storage` | infra,perf | main | - |
| - | [#53130](https://github.com/sgl-project/sglang/pull/53130) `[Fix] [AMD] mla: Make the ROCm _mono_pre handoff honor DCP q-replicate and non-DSA MLA` | bug,infra,rocm | main | - |
| - | [#53133](https://github.com/sgl-project/sglang/pull/53133) `[Fix] Beam: Allow the Marlin MoE runner for ModelOpt NVFP4` | bug,nvidia,quant | main | - |
| - | [#53134](https://github.com/sgl-project/sglang/pull/53134) `[Doc] dsv4: Document DeepSeek-V4 attention backend` |  | main | - |
| - | [#53135](https://github.com/sgl-project/sglang/pull/53135) `[Fix] Invariant checker: drop ended requests on admission, not only at idle` | bug | main | - |
| - | [#53136](https://github.com/sgl-project/sglang/pull/53136) `[Fix] linker: Key direct-linker storage objects by their page layout and TP width` | bug,infra | main | - |
| - | [#53138](https://github.com/sgl-project/sglang/pull/53138) `[Fix] hicache: Move HiCache and linker storage keys with every weight update` | bug,infra,perf | main | - |
| - | [#53139](https://github.com/sgl-project/sglang/pull/53139) `[CI] [AMD] nightly-benchmark: Add fixed-length serving benchmarks for owner recipes on MI35x` | infra,perf,rocm | main | - |
| - | [#53140](https://github.com/sgl-project/sglang/pull/53140) `[Feat] [Intel] weight-cache: Serve vmm_fd on Intel XPU over Level Zero` | nvidia,perf | main | - |
| - | [#53141](https://github.com/sgl-project/sglang/pull/53141) `[Feat] bench: Support --cache-report in sglang-bench` | perf | main | - |
| - | [#53142](https://github.com/sgl-project/sglang/pull/53142) `[Fix] openai: Cache compiled Jinja rerank templates and harden logprob/multimodal validation` | bug,perf | main | - |
| - | [#53143](https://github.com/sgl-project/sglang/pull/53143) `[Feat] mem_cache: Support pipeline parallelism in linker layer-wise mode` | infra,perf | main | - |
| - | [#53144](https://github.com/sgl-project/sglang/pull/53144) `[Fix] benchmark: Finish offline CUDA-only profiling without waiting for a Torch trace` | bug,nvidia,perf | main | - |
| - | [#53146](https://github.com/sgl-project/sglang/issues/53146) `[Perf] DSpark verify builds full-vocab logprobs for selected tokens` | perf | ? | - |
| - | [#53148](https://github.com/sgl-project/sglang/pull/53148) `[Perf] dspark: Fuse selected-token logprobs after verification` | perf | main | - |
| - | [#53151](https://github.com/sgl-project/sglang/issues/53151) `[Feature] Ahead-of-Time (AOT) Pinned Prefix Caching via KV-Cartridges in RadixAttention` | infra | ? | - |
| - | [#53154](https://github.com/sgl-project/sglang/issues/53154) `[Bug] Gumbel watermark initialization overflows int32 on multimodal padding IDs` | risk | ? | - |
| - | [#53155](https://github.com/sgl-project/sglang/pull/53155) `[Feat] multimodal: [sglang-miles] DeepSeek-V4.1 token-space strategy and serving spec` |  | sglang-miles | - |
| - | [#53158](https://github.com/sgl-project/sglang/pull/53158) `[Feat] observability: Set one request's trace level from its tracestate` |  | main | - |
| - | [#53159](https://github.com/sgl-project/sglang/pull/53159) `[CI] health-check: Read PR labels only when a sibling job has failed` | infra | main | - |
| - | [#53161](https://github.com/sgl-project/sglang/pull/53161) `[Fix] [AMD] quantization: Make aiter optional for the Quark schemes every model imports` | bug,quant,rocm | main | - |
| - | [#53162](https://github.com/sgl-project/sglang/pull/53162) `[Feat] kv-events: Add an opt-in Rust ZMQ publisher` | infra | main | - |
| - | [#53164](https://github.com/sgl-project/sglang/pull/53164) `[Feat] pd: Add NullTransport, a Transport that moves no bytes` |  | main | - |
| - | [#53165](https://github.com/sgl-project/sglang/pull/53165) `[Fix] scheduler: respect KV cache page size when deferring requests with a shared prefix` | bug,perf | main | - |
| - | [#53166](https://github.com/sgl-project/sglang/pull/53166) `[Fix] gguf: Restore CUDA MoE inference and remove redundant zero fills` | bug,nvidia,perf,quant | main | - |
| - | [#53167](https://github.com/sgl-project/sglang/pull/53167) `[Perf] dsa: Split prims_ts prefill attention by rows across head-sharded ranks (ShardQ)` | perf | main | - |
| - | [#53169](https://github.com/sgl-project/sglang/pull/53169) `[Refactor] diffusion: Qwen3-VL text encoders run on srt's Qwen3LLMModel` | infra,perf | main | - |
| - | [#53170](https://github.com/sgl-project/sglang/pull/53170) `[Refactor] scheduler: Turn shortest-prefill-first load scaling into policy hooks` |  | main | - |
| - | [#53172](https://github.com/sgl-project/sglang/issues/53172) `[Bug] Gemma 4 video preprocessing fails for Torch tensor frames` |  | ? | - |
| - | [#53173](https://github.com/sgl-project/sglang/pull/53173) `[Fix] gemma4: Accept tensor video frames` | bug | main | - |
| - | [#53176](https://github.com/sgl-project/sglang/pull/53176) `[Feat] diffusion: Serve LingBot-VA with batched realtime action sessions` | perf | main | - |
| - | [#53180](https://github.com/sgl-project/sglang/pull/53180) `[CI] ppu: Print full runtime docker.log on ppu-sanity failure` | infra | main | - |
| - | [#53184](https://github.com/sgl-project/sglang/pull/53184) `[Fix] scheduler: Hold the non-stream forced output on a stop-string prefix` | bug | main | - |
| - | [#53188](https://github.com/sgl-project/sglang/pull/53188) `[Fix] gdn: Fold the speculative ReplaySSM ring every commit under no_buffer` | bug,infra,perf | main | - |
| - | [#53190](https://github.com/sgl-project/sglang/pull/53190) `[Feat] [NVIDIA] quant: Enable CUDA Blackwell MXFP8 W8A8 dense linear backends for compressed-tensors` | nvidia,quant | main | - |
| - | [#53193](https://github.com/sgl-project/sglang/pull/53193) `[Feat] nemotron_h: Add ReplaySSM spec verify for Mamba2 layers` | perf | main | - |
| - | [#53194](https://github.com/sgl-project/sglang/pull/53194) `[Doc] muse-glimmer: H100 BF16 deployment recipes` | nvidia | main | - |
| - | [#53199](https://github.com/sgl-project/sglang/pull/53199) `[Feat] megakernel: Register providers by device target` | infra,perf | main | - |
| - | [#53200](https://github.com/sgl-project/sglang/pull/53200) `[Feat] speculative: Support quantized DFlash/DSpark drafts and speculators config handling` | quant | main | - |
| - | [#53202](https://github.com/sgl-project/sglang/pull/53202) `[Feat] megakernel: Select providers for out-of-tree platforms` | perf | main | - |
| - | [#53203](https://github.com/sgl-project/sglang/issues/53203) `[Roadmap] SGLang Diffusion Physical AI and Robotics Serving, Simulation, and Post-Training` | perf | ? | - |
| - | [#53205](https://github.com/sgl-project/sglang/pull/53205) `[Feat] nemotron_h: Add ReplaySSM spec verify for Mamba2 layers on FlashInfer` | nvidia,perf | main | - |
| - | [#53206](https://github.com/sgl-project/sglang/pull/53206) `[Fix] watermarking: fold wide multimodal padding ids into the int32 context` | bug | main | - |
| - | [#53207](https://github.com/sgl-project/sglang/pull/53207) `[Feat] megakernel: Install and dispatch out-of-tree providers` | perf | main | - |
| - | [#53208](https://github.com/sgl-project/sglang/pull/53208) `[Feat] megakernel: Validate requests in the tokenizer` | perf | main | - |
| - | [#53209](https://github.com/sgl-project/sglang/pull/53209) `[Feat] megakernel: Carry the attention-DP cohort snapshot` | perf | main | - |
| - | [#53211](https://github.com/sgl-project/sglang/pull/53211) `[Fix] multimodal: [sglang-miles] Scope the item feature cache key by the config a strategy reads` | bug,perf | sglang-miles | - |
| - | [#53215](https://github.com/sgl-project/sglang/issues/53215) `[Bug] sgl-kernel 0.3.21: FA3 import fails with nvidia-cutlass-dsl>=4.8 because the FA4 guard only catches Impo` | nvidia,perf | ? | - |
| - | [#53216](https://github.com/sgl-project/sglang/pull/53216) `[Doc] srt: Fix docstring arguments that do not match their signatures` | bug,perf | main | - |
| - | [#53217](https://github.com/sgl-project/sglang/pull/53217) `[Refactor] pd: Add the Transport control plane and move Mooncake onto it` |  | main | - |
| - | [#53218](https://github.com/sgl-project/sglang/pull/53218) `[Fix] scheduler: Size the min-free-slots threshold to the admission cap` | bug,infra | main | - |
| - | [#53219](https://github.com/sgl-project/sglang/pull/53219) `[Fix] minimax-m3: Build the MSA-v1 page table with one 2-D gather` | bug,infra | main | - |
| - | [#53220](https://github.com/sgl-project/sglang/pull/53220) `[Perf] gdn: optimize INT8 ReplaySSM commit on SM120` | nvidia,perf,quant | main | - |
| - | [#53221](https://github.com/sgl-project/sglang/pull/53221) `[Refactor] [Ascend] deepseek-v4: Separate device layout and checkpoint handling from the shared model` |  | main | - |
| - | [#53223](https://github.com/sgl-project/sglang/pull/53223) `[Perf] gdn: support INT8 checkpoints in ReplaySSM verification` | perf,quant | main | - |
| - | [#53224](https://github.com/sgl-project/sglang/pull/53224) `[Perf] [Ascend] dspark: dspark accept folded into graph on npu` | perf | main | - |
| - | [#53226](https://github.com/sgl-project/sglang/pull/53226) `[Perf] gdn: fuse INT8 checkpoint transforms into Triton prefill` | perf,quant,rocm | main | - |
| - | [#53229](https://github.com/sgl-project/sglang/issues/53229) `[Bug] Hy-Nomas offline generation fails with VAE CPU offload` |  | ? | - |
| - | [#53230](https://github.com/sgl-project/sglang/pull/53230) `[Fix] diffusion/vae: Handle inference tensors during in-place normalization` | bug,infra,perf | main | - |
| - | [#53231](https://github.com/sgl-project/sglang/pull/53231) `[Fix] lang: Count 0.0 token logprobs in select's normalized prompt logprob` | bug | main | - |
| - | [#53234](https://github.com/sgl-project/sglang/pull/53234) `[Fix] moe: Use 64-bit row offsets in Triton act_and_mul` | bug,perf,rocm | main | - |
| - | [#53235](https://github.com/sgl-project/sglang/pull/53235) `[Feat] hicache: Add an earliest_completion storage prefetch policy` | perf | main | - |
| - | [#53236](https://github.com/sgl-project/sglang/pull/53236) `[Fix] beam_search: Wait for KV mapping writes before cleanup` | bug | main | - |
| - | [#53237](https://github.com/sgl-project/sglang/pull/53237) `[Perf] Hisparse: Optimize the swap in kernel` | perf | main | - |
| - | [#53239](https://github.com/sgl-project/sglang/pull/53239) `[Feat] steering: Add per-request activation steering vector support` |  | main | - |
| - | [#53240](https://github.com/sgl-project/sglang/issues/53240) `[Feature] Hy4-flash sparse MLA on NVIDIA Ada (SM89 / L40)` | nvidia | ? | - |
| - | [#53242](https://github.com/sgl-project/sglang/pull/53242) `[Feat] [NVIDIA] dsa: Add opt-in Hy4-flash sparse MLA on Ada` | nvidia,perf | main | - |
| - | [#53244](https://github.com/sgl-project/sglang/pull/53244) `[Fix] quantization: honor GPTQ dynamic exclusions for fused MoE prefixes` | bug,perf,quant | main | - |
| - | [#53245](https://github.com/sgl-project/sglang/pull/53245) `[Perf] dsv4: Score only candidate blocks in paged consumer decode and enable grouped verify on SM120` | nvidia,perf | main | - |
| - | [#53246](https://github.com/sgl-project/sglang/pull/53246) `[Fix] logprob: Keep the last vocabulary id in prompt logprobs` | bug | main | - |
| - | [#53250](https://github.com/sgl-project/sglang/pull/53250) `[Perf] [NPU] glm-5.2: Overlap shared down projection with routed combine` | perf | main | - |
| - | [#53252](https://github.com/sgl-project/sglang/pull/53252) `[Perf] linker/umbp: Probe window pools one window at a time on lookup` | perf | main | - |
| - | [#53254](https://github.com/sgl-project/sglang/pull/53254) `[Perf] dsv4.1: Replay text-only chunks with prefill CP` | perf | main | - |
| - | [#53255](https://github.com/sgl-project/sglang/pull/53255) `[Perf] disaggregation: Build Mooncake KV transfer ranges from NumPy runs` | infra,perf | main | - |
| - | [#53256](https://github.com/sgl-project/sglang/pull/53256) `[Feat] [NVIDIA] mem_cache: Allocate the unified KV arena from the Mooncake custom memory pool` | infra,nvidia | main | - |
| - | [#53257](https://github.com/sgl-project/sglang/pull/53257) `[Fix] [NVIDIA] attention: trtllm_mha ENCODER_ONLY verify reads the window page table of a fused window draft` | bug,infra,nvidia,perf | main | - |
| - | [#53258](https://github.com/sgl-project/sglang/pull/53258) `[Perf] qsa: Direct paged FP8 prefill, batch metadata caching, MQA scale fusion, and prefill prewarm` | infra,perf,quant | main | - |
| - | [#53260](https://github.com/sgl-project/sglang/pull/53260) `[Feature] speculative: Support EAGLE pipeline-parallel PD decode` |  | main | - |
| - | [#53261](https://github.com/sgl-project/sglang/pull/53261) `[Perf] mhc: Tune SM120 bf16x3 projection tiles` | nvidia,perf | main | - |
| - | [#53262](https://github.com/sgl-project/sglang/pull/53262) `[Test] [NPU] glm5.3-flash: Add GLM-5.3-Flash W8A8 1P1D 16P perf and accuracy cases` | perf,quant,risk | main | - |
| - | [#53263](https://github.com/sgl-project/sglang/pull/53263) `[Perf] mimo-audio: Keep tokenizer batch lengths on the host` | perf | main | - |
| - | [#53264](https://github.com/sgl-project/sglang/pull/53264) `[Fix] [XPU] model_hook: Allow intel_xpu for Exaone4 with hybrid SWA` | bug,nvidia | main | - |
| - | [#53265](https://github.com/sgl-project/sglang/pull/53265) `[Chore] [XPU] deps: Bump sglang-kernel-xpu to 0.7.0` | infra,nvidia,perf | main | - |
| - | [#53266](https://github.com/sgl-project/sglang/pull/53266) `[Perf] dflash: Materialize only the draft KV ring rows a prefill keeps` | infra,perf | main | - |
| - | [#53268](https://github.com/sgl-project/sglang/pull/53268) `[Perf] spec: Share draft embed_tokens and lm_head before KV pool sizing` | perf | main | - |
| - | [#53269](https://github.com/sgl-project/sglang/pull/53269) `[Feat] [NVIDIA] inkling2: run Inkling-2-Mini on pre-Hopper GPUs (A100)` | nvidia,perf,quant | main | - |
| - | [#53270](https://github.com/sgl-project/sglang/pull/53270) `[Perf] hicache: Batch layer_first direct copies by page run` | perf | main | - |
| - | [#53271](https://github.com/sgl-project/sglang/issues/53271) `[Bug] Adaptive speculative decoding crashes at steps=0 when the overlap scheduler is off` | bug,perf | ? | - |
| - | [#53273](https://github.com/sgl-project/sglang/pull/53273) `[Perf] [NPU] deepseek-v4.1: Use CANN MhcPost on non-arch35 NPUs` | perf | main | - |
| - | [#53274](https://github.com/sgl-project/sglang/issues/53274) `[Perf] Kimi K3: default startup warmup leaves the large-grid KDA prefill kernel to compile on the first long r` | perf | ? | - |
| - | [#53275](https://github.com/sgl-project/sglang/pull/53275) `[Feat] [NPU] Unlimited-OCR-2: Support Unlimited-OCR-2 on Ascend NPU` | perf | main | - |
| - | [#53277](https://github.com/sgl-project/sglang/issues/53277) `[CI] test_inkling2.py fails on main: 4-gpu-gb300 runner g++ rejects -march=armv9-a` | infra,nvidia | ? | - |
| - | [#53278](https://github.com/sgl-project/sglang/pull/53278) `[Fix] minimax_h3: Follow the loaded single file for the VSA compression gate` | bug,perf | main | - |
| - | [#53279](https://github.com/sgl-project/sglang/pull/53279) `[Fix] minimax_h3: Keep the checkpoint weight_scale name in the diffusers mapping` | bug,perf | main | - |
| - | [#53281](https://github.com/sgl-project/sglang/pull/53281) `[Fix] dllm: Keep parked dLLM requests busy, avoid empty rounds, and break KV deadlocks` | bug,risk | main | - |
| - | [#53282](https://github.com/sgl-project/sglang/pull/53282) `[CI] npu: Remove internal cache-service references from NPU workflows (cherry-pick #46728)` | infra,perf | release/v0.5.23 | - |
| - | [#53283](https://github.com/sgl-project/sglang/pull/53283) `[Feat] [Intel] attention: Default XPU MHA attention to intel_xpu` | nvidia | main | - |
| - | [#53285](https://github.com/sgl-project/sglang/pull/53285) `[Fix] speculative: Pass int64 candidates to verify at adaptive steps=0` | bug,infra | main | - |
| - | [#53286](https://github.com/sgl-project/sglang/pull/53286) `[Fix] mem_cache: Count the multimodal and draft KV ring reservations in the KV budget hint` | bug,infra | main | - |
| - | [#53287](https://github.com/sgl-project/sglang/pull/53287) `[Fix] moe: slice NVFP4 MoE input scales to local experts on the remaining runners` | bug,nvidia,quant | main | - |
| - | [#53288](https://github.com/sgl-project/sglang/pull/53288) `[Perf] attention: Precompile both Kimi K3 Triton KDA prefill grids on Hopper` | nvidia,perf,rocm | main | - |
| - | [#53290](https://github.com/sgl-project/sglang/pull/53290) `[Feat] [NPU] moe: Tune the dynamic EPLB interval for colocated and disaggregated serving` | perf | main | - |
| - | [#53291](https://github.com/sgl-project/sglang/pull/53291) `[Feat] [Intel] weight-cache: Per-platform quantization allowlist and XPU parity gate` | nvidia,perf,quant | main | - |
| - | [#53292](https://github.com/sgl-project/sglang/pull/53292) `[Feat] beam-search: Support recurrent hybrid-attention and looped transformer models` | perf | main | - |
| - | [#53295](https://github.com/sgl-project/sglang/pull/53295) `[Perf] diffusion: Build the package-distributions mapping once per worker` | infra,perf | main | - |
| - | [#53304](https://github.com/sgl-project/sglang/pull/53304) `[Fix] minimax_h3_vae: Alias the Comfy/FastVideo VAE class names` | bug,perf | main | - |
| - | [#53308](https://github.com/sgl-project/sglang/pull/53308) `[Fix] function_call: Avoid exponential regex backtracking in PythonicDetector` | bug | main | - |
| - | [#53309](https://github.com/sgl-project/sglang/issues/53309) `[Bug] TP startup hangs when same-host Pods share /dev/shm` | bug | ? | - |
| - | [#53310](https://github.com/sgl-project/sglang/pull/53310) `[Doc] distributed: Document the message queue workaround for same-host TP Pods` |  | main | - |
| - | [#53311](https://github.com/sgl-project/sglang/pull/53311) `[Fix] function_call: Parse Hunyuan tool call blocks in linear time` | bug | main | - |
| - | [#53313](https://github.com/sgl-project/sglang/pull/53313) `[Fix] grammar: Skip negative draft token IDs during speculative verification` | bug | main | - |
| - | [#53316](https://github.com/sgl-project/sglang/pull/53316) `[Feat] sail: support MegaMoE fused MoE and MegaGate routing [6/N]` | infra,perf,quant | main | - |
| - | [#53317](https://github.com/sgl-project/sglang/pull/53317) `[Fix] attention: Wait for HiCache loads before DSA KV prefetch and avoid MegaMoE deadlocks` | bug,risk | main | - |
| - | [#53319](https://github.com/sgl-project/sglang/issues/53319) `[Bug] Qwen3 embedding pooling indexes global token positions in a sequence-parallel shard` |  | ? | - |
| - | [#53320](https://github.com/sgl-project/sglang/pull/53320) `[Fix] qwen3: Gather sequence-parallel token rows before embedding pooling` | bug | main | - |
| - | [#53324](https://github.com/sgl-project/sglang/pull/53324) `[Perf] [NVIDIA] DeepSeek-V4.1: Score only candidate blocks on masked decode indexer layers` | nvidia,perf | main | - |
| - | [#53325](https://github.com/sgl-project/sglang/pull/53325) `[Fix] kimi_k3: Drop an unrequested think-close from streamed content` | bug | main | - |
| - | [#53326](https://github.com/sgl-project/sglang/pull/53326) `[Perf] api.v1: mmap large immutable local media files` | perf | main | - |
| - | [#53328](https://github.com/sgl-project/sglang/pull/53328) `[Fix] benchmark: Skip pacing after the final request` | bug,perf | main | - |
| - | [#53329](https://github.com/sgl-project/sglang/issues/53329) `[Performance] Raw embedding responses over pickle IPC repeatedly encode the backing batch storage` | perf | ? | - |
| - | [#53330](https://github.com/sgl-project/sglang/pull/53330) `[Perf] embedding: Avoid pickling an entire batch for each raw tensor row` | perf | main | - |
| - | [#53331](https://github.com/sgl-project/sglang/issues/53331) `Reduce temporary memory for mean-pooled embedding requests on CUDA` | nvidia | ? | - |
| - | [#53332](https://github.com/sgl-project/sglang/pull/53332) `[Perf] [NVIDIA] embedding: Reduce packed sequences independently for mean pooling` | nvidia,perf | main | - |
| - | [#53333](https://github.com/sgl-project/sglang/pull/53333) `[Feat] scheduler: Support priority scheduling with the hrrn policy` |  | main | - |
| - | [#53334](https://github.com/sgl-project/sglang/pull/53334) `[Fix] diffusion: Unpickle broadcast batches onto the receiving rank's device` | bug,perf | main | - |
| - | [#53336](https://github.com/sgl-project/sglang/pull/53336) `[Feat] minimax_m3_vl: Support `--language-model-only`` |  | main | - |
| - | [#53337](https://github.com/sgl-project/sglang/pull/53337) `[Perf] [AMD] diffusion: Copy-engine Ulysses head-group all-to-all for ROCm` | perf,rocm | main | - |
| - | [#53338](https://github.com/sgl-project/sglang/pull/53338) `[Perf] [AMD] diffusion: MiniMax-H3 AdaLN request batching and pre-shuffled AITER GEMM` | perf,rocm | main | - |
| - | [#53343](https://github.com/sgl-project/sglang/issues/53343) `[Question] debug_utils/dumper: how to group dumps per step when a draft model has no root forward()` |  | ? | - |
| - | [#53345](https://github.com/sgl-project/sglang/pull/53345) `[Perf] [NVIDIA] fp8-gemm: Add cold-L2 tuned W8A8 Block-FP8 GEMM configs for RTX 4090 D` | nvidia,perf,quant | main | - |
| - | [#53346](https://github.com/sgl-project/sglang/pull/53346) `[Feat] [NVIDIA] diffusion: Add SM100/SM103 fused LTX-2 Q/K RMSNorm + split-RoPE backend` | nvidia,perf | main | - |
| - | [#53349](https://github.com/sgl-project/sglang/pull/53349) `[Doc] [AMD] diffusion: Tuned GEMM selection with PyTorch TunableOp for MiniMax-H3 on ROCm` | perf,rocm | main | - |
| - | [#53350](https://github.com/sgl-project/sglang/pull/53350) `[Fix] mamba: Size the unified state pool from lazy initial slots` | bug,infra | main | - |
| - | [#53352](https://github.com/sgl-project/sglang/issues/53352) `[Bug] SIGQUIT handler logs from signal context; `RuntimeError: reentrant call inside <_io.BufferedWriter name=` |  | ? | - |
| - | [#53353](https://github.com/sgl-project/sglang/pull/53353) `[Fix] entrypoints: Write SIGQUIT handler messages without re-entering stderr` | bug | main | - |
| - | [#53354](https://github.com/sgl-project/sglang/pull/53354) `[Fix] monitoring: update grafana dashboard spec example` | bug | main | - |
| - | [#53356](https://github.com/sgl-project/sglang/pull/53356) `feat: support native Ling v3.1 Flash DSpark BF16 and INT4 inference` | quant | main | - |
| P1 | [#53357](https://github.com/sgl-project/sglang/pull/53357) `[Perf] [AMD] mistral-large-4: Add in-tree aiter tuned rows for TP4 MXFP4` | perf,quant,rocm | main | - |
| - | [#53358](https://github.com/sgl-project/sglang/pull/53358) `[Fix] responses: emit Harmony built-in tool completion events after backend execution` | bug | main | - |
| - | [#53359](https://github.com/sgl-project/sglang/pull/53359) `[Fix] responses: stream non-Harmony message deltas immediately without full-response buffering` | bug | main | - |
| - | [#53360](https://github.com/sgl-project/sglang/pull/53360) `[Fix] dsa: enable GLM-5.3-Flash on the SM120 flashinfer_sparse_mla path` | bug,nvidia,perf | main | - |
| - | [#53361](https://github.com/sgl-project/sglang/pull/53361) `[Perf] SM12x: route the BF16-output LM head through the SM12x GEMV` | perf,quant | main | - |
| - | [#53362](https://github.com/sgl-project/sglang/pull/53362) `[Fix] dsa: Bound CUDA DCP prefill gather scratch` | bug,nvidia | main | - |
| - | [#53366](https://github.com/sgl-project/sglang/issues/53366) `[Bug] Inkling2: a non-FA4 attention backend is accepted, then fails in prefill CUDA-graph capture or a model a` | nvidia | ? | - |
| - | [#53367](https://github.com/sgl-project/sglang/pull/53367) `[Fix] inkling: Reject non-FA4 attention backends for Inkling2 at launch` | bug,nvidia | main | - |
| - | [#53376](https://github.com/sgl-project/sglang/pull/53376) `[Fix] hf3fs: recover USRBIO rings after timeouts and map completions by userdata` | bug | main | - |
| - | [#53377](https://github.com/sgl-project/sglang/pull/53377) `[Perf] [AMD] diffusion: Fuse MiniMax-H3 q/k norm, RoPE and pack into the ROCm copy-engine exchange` | bug,perf,rocm | main | - |
| - | [#53378](https://github.com/sgl-project/sglang/pull/53378) `[Perf] [AMD] diffusion: Shorten the last head group of the ROCm copy-engine pipeline` | perf,rocm | main | - |
| - | [#53379](https://github.com/sgl-project/sglang/pull/53379) `[Fix] qwen_vl: Charge each cached image artifact only its own patches` | bug | main | - |
| - | [#53380](https://github.com/sgl-project/sglang/pull/53380) `[Fix] kimi_k3: Charge each cached image artifact only its own patches` | bug | main | - |
| - | [#53381](https://github.com/sgl-project/sglang/pull/53381) `[Perf] glm4v: Reuse image preprocessing through the shared artifact cache` | perf | main | - |
| - | [#53382](https://github.com/sgl-project/sglang/pull/53382) `[Fix] [NPU] docker: Bump the v0.5.21 kernel pin to 2026.9.0.post11` | bug,infra,perf | release/v0.5.21 | - |
| - | [#53383](https://github.com/sgl-project/sglang/pull/53383) `[Perf] multimodal: Single-flight token-space item preprocessing` | perf | rockdu-dev-mm-v2/15-item-feature-cache-write-once | - |
| - | [#53384](https://github.com/sgl-project/sglang/pull/53384) `[Perf] [Ascend] mem_cache: Delegate MambaPool.clear_slots to sgl_kernel_npu int64 Triton operator with fallbac` | perf,rocm | main | - |
| - | [#53385](https://github.com/sgl-project/sglang/pull/53385) `[Perf] [Ascend] quantization: Enable native MXFP8 SwiGLU and RMSNorm fusions on Ascend 950` | perf,quant | main | - |
| - | [#53386](https://github.com/sgl-project/sglang/pull/53386) `[Perf] [Ascend] attention: Wire Ascend 950 fused Triton GDN prefill and decode operators from sgl_kernel_npu` | perf,rocm | main | - |
| - | [#53387](https://github.com/sgl-project/sglang/pull/53387) `[Fix] benchmark: Handle usage-only text completion chunks` | bug,perf | main | - |
| - | [#53388](https://github.com/sgl-project/sglang/pull/53388) `[Fix] benchmark: Handle zero-token chunks in ITL metrics` | bug,perf | main | - |
| - | [#53391](https://github.com/sgl-project/sglang/pull/53391) `[Feat] [NPU] attention: Add decode context parallelism for GQA` |  | main | - |
| - | [#53393](https://github.com/sgl-project/sglang/pull/53393) `[Perf] detokenizer: Keep only the active streaming token window` | perf | main | - |
| - | [#53394](https://github.com/sgl-project/sglang/pull/53394) `[Fix] scheduler: Reject shared-weight memory release before pausing caches` | bug,infra | main | - |
| - | [#53395](https://github.com/sgl-project/sglang/pull/53395) `[Perf] [AMD] diffusion: Store linear weights as [in, out] on gfx942 for Z-Image and FLUX.2` | perf,rocm | main | - |
| - | [#53399](https://github.com/sgl-project/sglang/pull/53399) `[Fix] [NPU] mtp: Fix MTP decode crash for GLM5.2` | bug,infra | main | - |
| - | [#53401](https://github.com/sgl-project/sglang/pull/53401) `[Perf] [NPU] graph_runner: Add 2-slot ping-pong and async update for NPUCudaGraphBackend` | perf | main | - |
| - | [#53402](https://github.com/sgl-project/sglang/pull/53402) `[Perf] inkling2: static expert placement for expert parallelism` | perf | main | - |
| - | [#53403](https://github.com/sgl-project/sglang/pull/53403) `[Perf] diffusion/joy-image: Run the strided image QK norm+RoPE on SM120` | nvidia,perf | main | - |
| - | [#53405](https://github.com/sgl-project/sglang/pull/53405) `[Feat] sampling: Support bounded top-p-only masks and align prefill rows` |  | main | - |
| - | [#53406](https://github.com/sgl-project/sglang/pull/53406) `[Fix] hicache/mha: Rebuild MiniMax K-only host buffers and pointer tables` | bug | main | - |
| - | [#53409](https://github.com/sgl-project/sglang/pull/53409) `[Feat] pp: Support DeepSeek-V4.1 pipeline-parallel PD prefill` |  | main | - |
| - | [#53410](https://github.com/sgl-project/sglang/pull/53410) `[Feat] sampling: Capture committed rows from the CUDA tree verifier` | nvidia | main | - |
| - | [#53414](https://github.com/sgl-project/sglang/pull/53414) `[Fix] multimodal_gen: Cap /vertex_generate instances and bound concurrent forwards` | bug,perf | main | - |
| - | [#53415](https://github.com/sgl-project/sglang/pull/53415) `[Fix] hicache/host-backing: Preserve buffers and fences when waits fail` | bug | main | - |
| - | [#53416](https://github.com/sgl-project/sglang/pull/53416) `[Feat] weight_sync: Publish versioned checkpoints for overlapping disk reloads` |  | yueming/rl-pull-weights | - |
| - | [#53417](https://github.com/sgl-project/sglang/pull/53417) `[Test] weight_sync: Check restarted pull ranks converge after a host failure` |  | yueming/rl-pull-weights | - |
| - | [#53420](https://github.com/sgl-project/sglang/pull/53420) `[Fix] hicache/unified-cache: Avoid double-freeing decode retraction backups` | bug,perf | main | - |
| - | [#53422](https://github.com/sgl-project/sglang/pull/53422) `[Doc] [AMD] cookbook: Qwen3.8-Flash-Next, add the MXFP4 option on MI355X` | quant,rocm | main | - |
| - | [#53423](https://github.com/sgl-project/sglang/pull/53423) `[Perf] lora: Eliminate 4 unused cross-target vocab buffers in init_embedding_buffer` | perf | main | - |
| - | [#53424](https://github.com/sgl-project/sglang/pull/53424) `[Perf] [AMD] dsa: Enable --enable-dsa-fp4-indexer on DCP1 for gfx950` | infra,perf,quant,rocm | main | - |
| - | [#53425](https://github.com/sgl-project/sglang/pull/53425) `[Perf] moe: Size block-wise FP8 Triton MoE BLOCK_SIZE_M by M_eff` | perf,quant,rocm | main | - |
| - | [#53426](https://github.com/sgl-project/sglang/issues/53426) `[Bug] Rust benchmark sleeps after the final request and inflates duration` | perf | ? | - |
| - | [#53427](https://github.com/sgl-project/sglang/pull/53427) `[Fix] bench: Skip the final arrival gap in the Rust client` | bug,infra,perf | main | - |
| - | [#53431](https://github.com/sgl-project/sglang/issues/53431) `[Bug][Perf] Decode batches above the largest captured CUDA graph run eagerly and the server stays in a slow st` | nvidia,perf | ? | - |
| - | [#53432](https://github.com/sgl-project/sglang/pull/53432) `[Feat] model: Support PPLX-Decider v1.3 protocol-v4 checkpoints` |  | main | - |
| - | [#53433](https://github.com/sgl-project/sglang/pull/53433) `[Perf] cuda-graph: Raise the decode graph ceiling default to 128 for 20 to 35 GiB GPUs` | infra,nvidia,perf | main | - |
| - | [#53434](https://github.com/sgl-project/sglang/pull/53434) `[Fix] openai: Report the final cumulative ASR token limit` | bug | main | - |
| - | [#53436](https://github.com/sgl-project/sglang/pull/53436) `[Perf] gemma4: Replace dense one_hot with F.embedding in Gemma4VisionPatchEmbedder` | perf | main | - |
| - | [#53438](https://github.com/sgl-project/sglang/pull/53438) `[Perf] batch-invariant: Size row-kernel blocks by row width and merge log_softmax passes` | perf | main | - |
| - | [#53439](https://github.com/sgl-project/sglang/issues/53439) `[Bug] inkling2 on SM12x: `route_metadata` asks for more shared memory than a GB10 block has once a step routes` |  | ? | - |
| - | [#53440](https://github.com/sgl-project/sglang/pull/53440) `[Perf] mamba2: Read-write prefill SSM states directly from the pool` | infra,perf | main | - |
| - | [#53441](https://github.com/sgl-project/sglang/pull/53441) `[Fix] disaggregation: CommonKVSender.abort keeps the cause of a local failure` | bug | main | - |
| - | [#53442](https://github.com/sgl-project/sglang/pull/53442) `[Fix] benchmark: Skip empty OpenAI requests before applying --num-prompts` | bug,perf | main | - |
| - | [#53443](https://github.com/sgl-project/sglang/pull/53443) `[Fix] disaggregation: Bound staged KV writes and order room completion` | bug | main | - |
| - | [#53445](https://github.com/sgl-project/sglang/pull/53445) `[Fix] shm_broadcast: Only use the local reader when ranks share a network namespace` | bug | main | - |
| - | [#53446](https://github.com/sgl-project/sglang/pull/53446) `[Fix] kernels: Check a kernel's shared memory against the device before launch` | bug,perf | main | - |
| - | [#53449](https://github.com/sgl-project/sglang/pull/53449) `[Fix] sgl-router: Forward cache_salt on /v1/messages` | bug | main | - |
| - | [#53450](https://github.com/sgl-project/sglang/pull/53450) `[Fix] parser: Flush held-back suffix in InklingDetector.finish` | bug | main | - |
| - | [#53455](https://github.com/sgl-project/sglang/pull/53455) `[Fix] responses: bound zlib decompression size in decode_reasoning_state` | bug | main | - |
| - | [#53457](https://github.com/sgl-project/sglang/pull/53457) `[Fix] [MUSA] fix Qwen3.8-Flash-Next compatibility` | bug,quant | main | - |
| - | [#53458](https://github.com/sgl-project/sglang/pull/53458) `[Feat] [NPU] attention: Stack Ascend950 packed C8 KV offload on the shared sparse KV path` | perf | main | - |
| - | [#53459](https://github.com/sgl-project/sglang/pull/53459) `[Feat] diffusion/pi05: Schedule segmented actions by deadline` | infra,perf | main | - |
| - | [#53463](https://github.com/sgl-project/sglang/pull/53463) `[Feat] [NVIDIA] kimi-k3: Add opt-in GC MoE for decode` | nvidia | main | - |
| - | [#53466](https://github.com/sgl-project/sglang/pull/53466) `[Perf] entrypoints/openai: Force the tokenizers pool for multimodal long-prompt encode` | perf | main | - |
| - | [#53467](https://github.com/sgl-project/sglang/pull/53467) `[Perf] [AMD] quark: Block FP8 for excluded BF16 linears on gfx1250` | perf,quant,rocm | main | - |
| - | [#53470](https://github.com/sgl-project/sglang/pull/53470) `[Perf] openai/rerank: Reuse Transformers chat template caching` | perf | main | - |
| - | [#53474](https://github.com/sgl-project/sglang/pull/53474) `[Perf] [NPU] dsv4.1: Fuse clipped INT8 MoE activation on A3- #20` | perf,quant | main | - |
| - | [#53478](https://github.com/sgl-project/sglang/pull/53478) `[Perf] cuda_graph: Remove per-step host syncs from encoder-decoder decode` | perf | main | - |
| - | [#53482](https://github.com/sgl-project/sglang/pull/53482) `[Perf] rust-server: Avoid cloning streamed chat responses before serialization` | perf | main | - |
| - | [#53484](https://github.com/sgl-project/sglang/pull/53484) `[Perf] diffusion/llada-image: Fuse QK norm+RoPE straight off the packed projection` | perf | main | - |
| - | [#53487](https://github.com/sgl-project/sglang/pull/53487) `[CI] diffusion/pi05: Skip the ModelOpt FP8 test below SM89` | infra,perf,quant | main | - |
| - | [#53488](https://github.com/sgl-project/sglang/pull/53488) `[Fix] diffusion/pi05: Initialize the parallel context in the benchmark's Python API path` | bug,perf | main | - |
| - | [#53490](https://github.com/sgl-project/sglang/pull/53490) `[Feat] [Intel] xpu: Enable MiniCPM5 monokernel decode and DSpark K7` | nvidia,perf | main | - |
| - | [#53493](https://github.com/sgl-project/sglang/pull/53493) `[Refactor] diffusion: Qwen3-VL text encoders keep only srt's implementation` | infra,perf | main | - |
| - | [#53497](https://github.com/sgl-project/sglang/pull/53497) `[Feat] weight_cache: Implement the coordinator's vote` | quant | main | - |
| - | [#53498](https://github.com/sgl-project/sglang/pull/53498) `[Feat] weight_cache: Implement the snapshot validator` | quant | main | - |
| - | [#53499](https://github.com/sgl-project/sglang/pull/53499) `[Feat] [NPU] attention: Add DeepSeek V4.1 INT8 KV cache on Ascend A3` | perf,quant | main | - |
| - | [#53503](https://github.com/sgl-project/sglang/pull/53503) `[Perf] [NVIDIA] dsv41-flash: Decode paged Indexer fp4 keys to bf16 with packed PTX` | nvidia,perf,quant | main | - |
| - | [#53504](https://github.com/sgl-project/sglang/pull/53504) `[Perf] [NVIDIA] dsv41-flash: Gluon paged Indexer kernel that feeds fp4 keys straight to mma_v2` | nvidia,perf,quant,rocm | main | - |
| - | [#53505](https://github.com/sgl-project/sglang/pull/53505) `[Refactor] hisparse: Share the allocator extend, last-loc and free paths in the base class` | infra | main | - |
| - | [#53507](https://github.com/sgl-project/sglang/pull/53507) `[Fix] glm45: mask <\|observation\|> during strict thinking` | bug | main | - |
| - | [#53510](https://github.com/sgl-project/sglang/issues/53510) `Cache-aware scheduling builds a temporary radix tree for a fixed-length waiting-queue comparison` | perf | ? | - |
| - | [#53511](https://github.com/sgl-project/sglang/pull/53511) `[Perf] scheduler: Use exact prefix keys for in-batch prefill deduplication` | perf | main | - |
| - | [#53512](https://github.com/sgl-project/sglang/pull/53512) `[Fix] lang: Keep streamed text with --incremental-streaming-output` | bug | main | - |
| - | [#53514](https://github.com/sgl-project/sglang/pull/53514) `[Fix] lang: Stop gen() from modifying the caller's stop list` | bug | main | - |
| - | [#53515](https://github.com/sgl-project/sglang/pull/53515) `[Fix] constrained: Synchronize grammar admission across attention CP ranks` | bug,infra | main | - |
| - | [#53518](https://github.com/sgl-project/sglang/pull/53518) `[Fix] tokenizer: Stop GLM-5.3 at a generated assistant turn marker` | bug | main | - |
| - | [#53519](https://github.com/sgl-project/sglang/pull/53519) `[Fix] function_call: Parse Spark25 argument pairs in linear time` | bug | main | - |
| - | [#53522](https://github.com/sgl-project/sglang/pull/53522) `[Feat] unified_cache: Support PP prefill and DSA PD decode in the Mooncake external linker` | perf | main | - |
| - | [#53523](https://github.com/sgl-project/sglang/pull/53523) `[Fix] multimodal: Load GLM-5.3-Flash media processors with a separate tokenizer` | bug | main | - |
| - | [#53524](https://github.com/sgl-project/sglang/pull/53524) `[Feat] profiler: Add backend-neutral profiler_kwargs support to ProfileReq and OOT platforms` |  | main | - |
| - | [#53526](https://github.com/sgl-project/sglang/pull/53526) `[Fix] [AMD] distributed: Sum bf16 in f32 for QuickReduce FP and rotate the two-shot send order` | bug,perf,rocm | main | - |
| - | [#53528](https://github.com/sgl-project/sglang/pull/53528) `[Perf] [AMD] dspark: Hooks for an in-graph verify head on vocab shards; batched decode-round copies` | infra,perf,rocm | main | - |
| - | [#53529](https://github.com/sgl-project/sglang/pull/53529) `[Fix] function_call: Parse K2V3 XML arguments in linear time` | bug | main | - |
| - | [#53531](https://github.com/sgl-project/sglang/pull/53531) `[Perf] inkling2: data-parallel image encoding under --mm-enable-dp-encoder` | perf | main | - |
| - | [#53533](https://github.com/sgl-project/sglang/pull/53533) `[Test] [NPU] deepseek_v4/glm5_3: enable breakable prefill graph in accuracy cases` | risk | main | - |
| - | [#53534](https://github.com/sgl-project/sglang/pull/53534) `[CI] [NPU] nightly: validate the three prefill-graph cases on B060 from a PR` | infra | main | - |
| - | [#53536](https://github.com/sgl-project/sglang/pull/53536) `[Fix] diffusion/cache: Propagate runtime CFG mode to Cache-DiT` | bug,perf | main | - |
| - | [#53537](https://github.com/sgl-project/sglang/pull/53537) `[Fix] attention: Preserve GDN state for NGRAM proposal trees` | bug | main | - |
| - | [#53538](https://github.com/sgl-project/sglang/pull/53538) `[Feat] spec: Support AngelSpec DFly2 speculative decoding for DeepSeek-V4.1-Flash` |  | main | - |
| - | [#53540](https://github.com/sgl-project/sglang/pull/53540) `[Fix] anthropic: report cache_read_input_tokens=0 on a cache miss` | bug,perf | main | - |
| - | [#53541](https://github.com/sgl-project/sglang/pull/53541) `[Fix] scheduler: Send the timeout reason for a request aborted in chu…` | bug,infra | main | - |
| - | [#53542](https://github.com/sgl-project/sglang/pull/53542) `[Perf] [AMD] qwen3: Fuse the 1x128 FP8 input quant into RMSNorm and SiLU-and-mul for block-FP8 linears on gfx9` | perf,quant,rocm | main | - |
| - | [#53544](https://github.com/sgl-project/sglang/pull/53544) `[Feat] RL: [sglang-miles] Staged weight update that does not pause generation` |  | sglang-miles | - |
| - | [#53549](https://github.com/sgl-project/sglang/pull/53549) `[Perf] [AMD] diffusion: Merge Ulysses output heads on ROCm straight into the FLUX.2 GEMM input` | infra,perf,rocm | main | - |
| - | [#53550](https://github.com/sgl-project/sglang/pull/53550) `[Perf] [AMD] diffusion: Apply FLUX.2 Q/K RMSNorm and RoPE inside the Ulysses QKV pack` | infra,perf,rocm | main | - |
| - | [#53551](https://github.com/sgl-project/sglang/pull/53551) `[Perf] [AMD] diffusion: Fuse the FLUX.2 gated residual, LayerNorm and modulate on ROCm` | perf,rocm | main | - |
| - | [#53552](https://github.com/sgl-project/sglang/issues/53552) `[CI] Shared GITHUB_TOKEN quota (15k/h) runs out daily at ~08:55–09:20 UTC; CI jobs fail with "API rate limit e` | infra | ? | - |
| - | [#53558](https://github.com/sgl-project/sglang/pull/53558) `[Fix] session: Reject lora_id changes in streaming sessions` | bug | main | - |
| - | [#53559](https://github.com/sgl-project/sglang/pull/53559) `[Perf] qwen3-vl: Drop the Hopper default prefill-decode interval of 22` | nvidia,perf | main | - |
| - | [#53560](https://github.com/sgl-project/sglang/issues/53560) `[RFC] Runtime Scheduling Policy Registration and Hot Switching` |  | ? | - |
| - | [#53561](https://github.com/sgl-project/sglang/pull/53561) `[Fix] qwen_vl: Normalize pretokenized image spans` | bug | main | - |
| - | [#53563](https://github.com/sgl-project/sglang/issues/53563) `[CI] extra-b-test-8-gpu-h200 fails on main: socket.gaierror resolving the runner hostname in MooncakeTestServi` | infra,nvidia | ? | - |
| - | [#53564](https://github.com/sgl-project/sglang/pull/53564) `[Fix] openai: Reject malformed legacy response_format.schema with 400 instead of 500` | bug | main | - |
| - | [#53566](https://github.com/sgl-project/sglang/pull/53566) `[Perf] [NVIDIA] spec/dsa: GB300 GLM-5.3 low-latency MTP decode & verify optimizations` | nvidia,perf,quant | main | - |
| - | [#53567](https://github.com/sgl-project/sglang/issues/53567) `[Bug] attention DP + speculative decoding: a DP rank with zero local tokens enters _forward_prefill_batch and ` | bug | ? | - |
| - | [#53568](https://github.com/sgl-project/sglang/issues/53568) `[Bug] two servers on one host with attention DP: derived TCP port blocks overlap, second server dies with ZMQE` | perf | ? | - |
| - | [#53569](https://github.com/sgl-project/sglang/pull/53569) `[Fix] [NVIDIA] runtime: Add opt-in Triton replay-prep warmup and post-capture lazy-load sync guard` | bug,nvidia,rocm | main | - |
| - | [#53570](https://github.com/sgl-project/sglang/issues/53570) `[Feature] sgl-router should honor the live PD role on EndpointSlice rediscovery` |  | ? | - |
| - | [#53571](https://github.com/sgl-project/sglang/issues/53571) `[Bug] mxfp4: the SM120 CUTLASS preprocessing assumes GPT-OSS pair-wise w13 rows and hardcodes its SwiGLU scala` | nvidia,quant | ? | - |
| - | [#53572](https://github.com/sgl-project/sglang/pull/53572) `[Feat] scheduler: Support runtime scheduling policy switching` |  | main | - |
| - | [#53573](https://github.com/sgl-project/sglang/pull/53573) `[Fix] constrained: Reject grammars that admit no token with 400 instead of failing mid-generation` | bug | main | - |
| - | [#53574](https://github.com/sgl-project/sglang/pull/53574) `[Fix] attention: Isolate single-node attention DP endpoints between local servers` | bug | main | - |
| - | [#53575](https://github.com/sgl-project/sglang/pull/53575) `[Fix] quantization: Preserve routed scaling for compressed-tensors MXFP4 MoE` | bug,quant | main | - |
| - | [#53577](https://github.com/sgl-project/sglang/issues/53577) `[Bug] [sgl_kernel] apply_token_bitmask_inplace_cuda: SIGFPE divide-by-zero when batch or indices is empty` |  | ? | - |
| - | [#53578](https://github.com/sgl-project/sglang/issues/53578) `[Bug] [sgl_kernel] rotary_embedding: SIGFPE divide-by-zero on empty batch (num_tokens=0)` |  | ? | - |
| - | [#53579](https://github.com/sgl-project/sglang/issues/53579) `[Bug] [sgl_kernel] sgl_per_token_quant_fp8: triggers cudaErrorMisalignedAddress on non-16B-aligned offset view` | quant | ? | - |
| - | [#53580](https://github.com/sgl-project/sglang/pull/53580) `[Fix] mem_cache: Avoid retaining free-ID storage in allocation results` | bug | main | - |
| - | [#53582](https://github.com/sgl-project/sglang/issues/53582) `[Bug] [sgl_kernel] ggml_mul_mat_a8 / ggml_mul_mat_vec_a8: wrong values on non-contiguous activation input` |  | ? | - |
| - | [#53583](https://github.com/sgl-project/sglang/issues/53583) `[Bug] [sgl_kernel] moe_sum: overwrites memory outside strided output slice and returns wrong values` |  | ? | - |
| - | [#53584](https://github.com/sgl-project/sglang/issues/53584) `[Bug] [sgl_kernel] shuffle_rows / apply_shuffle_mul_sum: ignores stride and overwrites out-of-slice memory` |  | ? | - |
| - | [#53585](https://github.com/sgl-project/sglang/issues/53585) `[CI] diffusion-4-gpu-b200 fails on main: HF 401 on gated FLUX.2-dev and ideogram-4-fp8` | infra,nvidia,perf,quant | ? | - |
| - | [#53587](https://github.com/sgl-project/sglang/pull/53587) `[Fix] mem_cache: Prevent startup OOMs from unbudgeted request-to-token tables` | bug | main | - |
| - | [#53589](https://github.com/sgl-project/sglang/pull/53589) `[Fix] chat_parsing: Preserve quoted strings and handle whitespace around bare keys` | bug | main | - |
| - | [#53590](https://github.com/sgl-project/sglang/pull/53590) `[Feat] custom-all-reduce: Add a pair all-reduce for 4 PCIe GPUs on two switches` | perf | main | - |
| - | [#53591](https://github.com/sgl-project/sglang/pull/53591) `[Feat] [SM80] gemm: Add an address-invariant Triton backend for BF16 x BF16 -> FP32 GEMMs` | perf,rocm | main | - |
| - | [#53592](https://github.com/sgl-project/sglang/pull/53592) `[Fix] kernel: Guard rotary_embedding against division by zero on empty batch` | bug,perf | main | - |
| - | [#53593](https://github.com/sgl-project/sglang/pull/53593) `[Fix] hicache: Handle missing Mamba checkpoints and preserve PD request state` | bug,perf | main | - |
| - | [#53596](https://github.com/sgl-project/sglang/pull/53596) `[Fix] function_call: Preserve streamed tool arguments with exponents` | bug | main | - |
| - | [#53600](https://github.com/sgl-project/sglang/pull/53600) `[Fix] spec_decode: Skip empty local batch in speculative attention DP` | bug,perf | main | - |
| - | [#53601](https://github.com/sgl-project/sglang/pull/53601) `[Fix] kernel: Avoid SIGFPE on empty token bitmask batches` | bug,perf | main | - |
| - | [#53603](https://github.com/sgl-project/sglang/pull/53603) `[Fix] kimi_k3: Key image identities by decode route and preprocessing library versions` | bug | main | - |
| - | [#53604](https://github.com/sgl-project/sglang/pull/53604) `[Fix] sglang-server: Preserve invalidations during model facts refresh` | bug | main | - |
| - | [#53605](https://github.com/sgl-project/sglang/pull/53605) `[Fix] openai: Use the served model for Python Responses requests that omit model` | bug | main | - |
| - | [#53607](https://github.com/sgl-project/sglang/pull/53607) `[Fix] moe: Write the route-quant padded-rows flag only when it is set` | bug,infra,quant | main | - |
| - | [#53609](https://github.com/sgl-project/sglang/pull/53609) `[Fix] hicache: roll back hybrid attach after registration failures` | bug | main | - |
| - | [#53610](https://github.com/sgl-project/sglang/pull/53610) `[Fix] kda: Keep varlen KDA prefill free of host syncs under torch.compile` | bug,infra,perf | main | - |
| - | [#53611](https://github.com/sgl-project/sglang/pull/53611) `[Fix] connector: honor NCCL group initialization result` | bug,nvidia | main | - |
| - | [#53612](https://github.com/sgl-project/sglang/pull/53612) `[Fix] connector: preserve relative paths for Azure HTTPS URLs` | bug | main | - |
| - | [#53613](https://github.com/sgl-project/sglang/pull/53613) `[Fix] hicache: propagate storage clear failures` | bug | main | - |
| - | [#53614](https://github.com/sgl-project/sglang/pull/53614) `[Fix] scheduler: use synchronous receive for UOCR input blockers` | bug | main | - |
| - | [#53615](https://github.com/sgl-project/sglang/issues/53615) `[Bug] Jet-Nemotron/JetVLM with --enable-unified-memory never write back their linear-attention state (plain @i` | perf | ? | - |
| - | [#53616](https://github.com/sgl-project/sglang/issues/53616) `[Bug] lightning_attention prefill (linear_backend="minimax") applies one decay step too few to the carried sta` | risk | ? | - |
| - | [#53618](https://github.com/sgl-project/sglang/issues/53618) `[Bug] Experimental TRT-LLM dense LoRA: sgemm_lora_b_fwd contracts over unwritten shrink columns, NaN outputs f` | bug,risk | ? | - |
| - | [#53619](https://github.com/sgl-project/sglang/pull/53619) `[Fix] hicache: validate repeated storage config updates` | bug,perf | main | - |
| - | [#53620](https://github.com/sgl-project/sglang/pull/53620) `[CI] xing4_0: Move test_xing4_0_model from base-b to nightly` | infra | main | - |
| - | [#53623](https://github.com/sgl-project/sglang/pull/53623) `[Feat] r3: Replay a retracted request's routed experts in its re-prefill` |  | sglang-miles | - |
| - | [#53624](https://github.com/sgl-project/sglang/pull/53624) `[Fix] openai: preserve HTTP errors before streaming starts` | bug | main | - |
| - | [#53625](https://github.com/sgl-project/sglang/pull/53625) `[Fix] pd: Start bootstrap server before launching prefill schedulers` | bug | main | - |
| - | [#53626](https://github.com/sgl-project/sglang/pull/53626) `[Fix] openai: close completion streams on client disconnect` | bug | main | - |
| - | [#53627](https://github.com/sgl-project/sglang/pull/53627) `[Fix] model_loader: preserve nested metadata paths` | bug | main | - |
| - | [#53628](https://github.com/sgl-project/sglang/pull/53628) `[Fix] scheduler: include retracted output in HRRN work` | bug | main | - |
| - | [#53630](https://github.com/sgl-project/sglang/pull/53630) `[Bug] Keep unified-memory strides for FusedRecurrentUpdateFunction state pool` | perf | main | - |
| - | [#53635](https://github.com/sgl-project/sglang/pull/53635) `[Fix] fla: Make KDA kernel launch decisions symbolic-shape safe` | bug,infra,perf | main | - |
| - | [#53637](https://github.com/sgl-project/sglang/pull/53637) `[Fix] kda: Launch KDA Triton kernels on contiguous storage under torch.compile` | bug,infra,perf,rocm | main | - |
| - | [#53638](https://github.com/sgl-project/sglang/pull/53638) `[Refactor] diffusion: [sglang-miles] Drop Krea-2's encoder_hidden_states_mask from the denoising env` | perf | sglang-miles | - |
| - | [#53639](https://github.com/sgl-project/sglang/pull/53639) `[Fix] score: Reject token-ID items with a text query` | bug,infra | main | - |
| - | [#53640](https://github.com/sgl-project/sglang/pull/53640) `[Feat] muse-glimmer: Add native video modality support and image delimiter parity` |  | main | - |
| - | [#53641](https://github.com/sgl-project/sglang/pull/53641) `[Fix] attention: Correct carried-state decay in Minimax lightning prefill` | bug,perf | main | - |
| P0 | [#53643](https://github.com/sgl-project/sglang/pull/53643) `[Fix] [AMD] scheduler: Enable the WAR barrier by default on ROCm` | bug,rocm | main | - |
| - | [#53644](https://github.com/sgl-project/sglang/pull/53644) `[Fix] lora: Fuse dense shrink rank padding into its epilogue` | bug,perf | main | - |

### sgl-amd-mono — Merged / closed (23 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| P1 | [#132](https://github.com/sgl-project/sgl-amd-mono/pull/132) `[Feat] [MI355X] kimi_k3: Support FP8 attention and bf16 ReplaySSM state safely` | infra,quant,rocm | main | - |
| P0 | [#141](https://github.com/sgl-project/sgl-amd-mono/pull/141) `[Feat] [MI355X] glm53_flash: Run on a bf16 KDA state` | infra,rocm | main | - |
| P1 | [#142](https://github.com/sgl-project/sgl-amd-mono/pull/142) `[Perf] [MI355X] muse_spark: Faster TEP8 decode and DFlash2 draft` | perf,rocm | main | - |
| P0 | [#153](https://github.com/sgl-project/sgl-amd-mono/pull/153) `[Perf] [MI355X] muse_spark: Faster target-layer monokernel, c6 +5.4% and c10 +19.8% P90` | infra,perf,rocm | main | - |
| P0 | [#178](https://github.com/sgl-project/sgl-amd-mono/pull/178) `[Fix] [MI355X] qwen35_a17b: Fix ImportError that crashed the FP8 monokernel server during decode graph capture` | bug,quant,rocm | main | - |
| P0 | [#179](https://github.com/sgl-project/sgl-amd-mono/pull/179) `[Fix] [MI355X] qwen35_a17b: Compile the FP8 decode GEMV on Triton 3.8` | bug,quant,rocm | main | - |
| P1 | [#184](https://github.com/sgl-project/sgl-amd-mono/pull/184) `[Fix] ci: Keep the tests and specs working on current SGLang` | bug,infra | main | - |
| - | [#185](https://github.com/sgl-project/sgl-amd-mono/pull/185) `[CI] ci: Run Qwen3.5-397B-A17B FP8 in the nightly` | infra,quant | main | - |
| - | [#187](https://github.com/sgl-project/sgl-amd-mono/pull/187) `[CI] ci: Fail a model's job when its Judge step finds a failed check` | infra | main | - |
| - | [#190](https://github.com/sgl-project/sgl-amd-mono/pull/190) `[CI] ci: Keep the run-ci label and rerun the PR test on every push` | infra | main | - |
| P0 | [#193](https://github.com/sgl-project/sgl-amd-mono/pull/193) `[Fix] test: Bring the unit tests main fails back to green on current SGLang` | bug | main | - |
| - | [#194](https://github.com/sgl-project/sgl-amd-mono/pull/194) `[CI] ci: Run CPU contract tests automatically` | infra | main | - |
| - | [#196](https://github.com/sgl-project/sgl-amd-mono/pull/196) `[CI] ci: Run Kimi-K3's MMMU-Pro in the weekly run only` | infra | main | - |
| - | [#197](https://github.com/sgl-project/sgl-amd-mono/pull/197) `[CI] ci: Drop the stale "not on shared storage" notes for GLM-5.3-Flash and Qwen3.8-Flash-Next` | infra | main | - |
| - | [#198](https://github.com/sgl-project/sgl-amd-mono/pull/198) `[CI] ci: Shorter PR tests: a tests tier and quick kernel widths` | infra,perf | main | - |
| - | [#200](https://github.com/sgl-project/sgl-amd-mono/pull/200) `[CI] ci: Cancel a PR's runs when it closes` | infra | main | - |
| - | [#201](https://github.com/sgl-project/sgl-amd-mono/pull/201) `[CI] ci: Fail "AMD PR test" without run-ci, and keep the runners to this repo's CI jobs` | infra,rocm | main | - |
| - | [#206](https://github.com/sgl-project/sgl-amd-mono/pull/206) `[CI] ci: Show a PR test's place in the GPU runners' queue in its status` | infra | main | - |
| - | [#207](https://github.com/sgl-project/sgl-amd-mono/pull/207) `[CI] ci: Run a PR that changes code in more than 3 models at the smoke tier` | bug,infra | main | - |
| - | [#210](https://github.com/sgl-project/sgl-amd-mono/pull/210) `[CI] ci: Leave GLM-5.3 MXFP4 out of the PR test until its checkpoint is staged` | infra,quant | main | - |
| - | [#211](https://github.com/sgl-project/sgl-amd-mono/pull/211) `[CI] ci: Leave outdated models out of the PR test` | infra | main | - |
| - | [#213](https://github.com/sgl-project/sgl-amd-mono/pull/213) `[CI] ci: Run PR-tested models at the tests tier in the nightly` | infra | main | - |
| - | [#214](https://github.com/sgl-project/sgl-amd-mono/pull/214) `[CI] ci: Run common first as stage A; the model jobs start only once it passes` | infra | main | - |

### sgl-amd-mono — Open / submitted (14 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| P0 | [#173](https://github.com/sgl-project/sgl-amd-mono/issues/173) `[MI355X] qwen38_flash_next: TP1 monokernel optimization series (#163 - #171)` | perf,rocm | ? | - |
| P1 | [#174](https://github.com/sgl-project/sgl-amd-mono/pull/174) `[Perf] [MI355X] qwen38_a95b_mxfp4: Run the GDN front of 16-row decode steps as one launch` | perf,quant,rocm | main | - |
| P1 | [#176](https://github.com/sgl-project/sgl-amd-mono/issues/176) `[Chore] flydsl: Depend only on FlyDSL's stable APIs, not its internals or IR text` | rocm | ? | - |
| P1 | [#180](https://github.com/sgl-project/sgl-amd-mono/pull/180) `[Perf] [MI355X] qwen38_a95b_mxfp4: Run the layers of 32-row steps as wide launches` | perf,quant,rocm | main | - |
| P0 | [#183](https://github.com/sgl-project/sgl-amd-mono/pull/183) `[Fix] [MI355X] glm53: Run a draft extend between kernel widths at the next width` | bug,infra,perf,rocm | main | - |
| P1 | [#186](https://github.com/sgl-project/sgl-amd-mono/pull/186) `[Feat] [MI355X] glm53_flash: Run wide MTP verify steps on one launch a layer` | rocm | main | - |
| P1 | [#189](https://github.com/sgl-project/sgl-amd-mono/pull/189) `[Perf] [MI355X] glm53_flash: Run a KDA verify task's draft rows together` | infra,perf,rocm | main | - |
| - | [#202](https://github.com/sgl-project/sgl-amd-mono/pull/202) `[CI] ci: Stream each step's output while it runs, and reap leftover processes` | infra | main | - |
| P0 | [#204](https://github.com/sgl-project/sgl-amd-mono/pull/204) `[Fix] [MI355X] qwen38_flash_next: Keep the draft's graph captures out of SGLang's capture check` | bug,rocm | main | - |
| - | [#208](https://github.com/sgl-project/sgl-amd-mono/pull/208) `[CI] ci: Run a model's weekly-only benchmarks as their own weekly job` | infra,perf | main | - |
| - | [#209](https://github.com/sgl-project/sgl-amd-mono/pull/209) `[CI] ci: Fit a PR test into about an hour: smoke by default, a serve tier for broad changes` | bug,infra | main | - |
| - | [#218](https://github.com/sgl-project/sgl-amd-mono/pull/218) `[CI] ci: A parallel-stages label starts the model jobs with stage A` | infra | main | - |
| P0 | [#220](https://github.com/sgl-project/sgl-amd-mono/pull/220) `[Perf] [MI355X] kimi_k3: Enable the wide monokernel for Kimi-K3 with FP8 attention, bf16 SSM state and 60-requ` | infra,perf,quant,rocm | main | - |
| P1 | [#221](https://github.com/sgl-project/sgl-amd-mono/pull/221) `[Perf] [MI355X] deepseek_v41: Verify head in the static graph, verify-indexer row split, compressor in K1, and` | infra,perf,rocm | main | - |

### ATOM — Merged / closed (138 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| - | [#623](https://github.com/ROCm/ATOM/issues/623) `[Bug] vLLM+ATOM_OOT (gpt-oss-120b) server crashes for particular sequence lengths` | bug | ? | - |
| - | [#1696](https://github.com/ROCm/ATOM/issues/1696) `[Feature]: Structure Output support` |  | ? | - |
| - | [#2037](https://github.com/ROCm/ATOM/pull/2037) `feat(v4): mixed prefill/decode batching with DSpark` | infra | main | - |
| - | [#2636](https://github.com/ROCm/ATOM/pull/2636) `[Qwen 3.8] LMCache offload for QSA + GDN + PLE state` | infra | main | - |
| P0 | [#2811](https://github.com/ROCm/ATOM/issues/2811) `[Issue]: Freeing a mono PeerBuffer's uncached memory corrupts later allocations on MI355X (step_begin faults, ` | risk,rocm | ? | - |
| - | [#2846](https://github.com/ROCm/ATOM/pull/2846) `[PD] MiniMax PP-to-TP PAGE staging and landing` | infra | main | - |
| - | [#2877](https://github.com/ROCm/ATOM/pull/2877) `[DSV4.1] DSpark lossless draft: four launches per draft position up to 16 rows (whole vocab and TP-sharded)` | infra | main | - |
| P1 | [#2915](https://github.com/ROCm/ATOM/pull/2915) `perf(mla): decode Kimi-K3's dense MLA layers at 12 query heads for an 8-token verify` | infra,perf | main | - |
| P1 | [#2942](https://github.com/ROCm/ATOM/pull/2942) `feat(kimi-k3): record prefill as token graphs` | infra | main | - |
| P1 | [#2945](https://github.com/ROCm/ATOM/pull/2945) `feat(k3-mono): run on an fp16 KDA recurrent state pool` |  | main | - |
| P1 | [#2949](https://github.com/ROCm/ATOM/pull/2949) `perf(minimax-m3): consume sparse PA prequant output` | perf,quant | main | - |
| - | [#3186](https://github.com/ROCm/ATOM/pull/3186) `feat(dsv41): EPLB on the layers before the decoder` | infra | main | - |
| P1 | [#3187](https://github.com/ROCm/ATOM/pull/3187) `[MoE] MegaMoE: let AITER pick small/large/staged routes from the DP-group max rows; single-stream shared exper` | infra,rocm | main | - |
| - | [#3197](https://github.com/ROCm/ATOM/pull/3197) `fix(graphs): a token-graph recording keeps no argument its region takes live` | bug | main | - |
| - | [#3236](https://github.com/ROCm/ATOM/pull/3236) `feat(model_loader): keep loaded weights on the GPU across server restarts (ATOM_PRELOAD)` | infra | main | - |
| - | [#3255](https://github.com/ROCm/ATOM/pull/3255) `docs(recipes): Qwen3.5 AgentX recipe for the MXFP4 InferenceX submission` | quant | main | - |
| - | [#3311](https://github.com/ROCm/ATOM/pull/3311) `Cut Kimi-K3.1's DCP sparse prefill overhead in its DSA layers` | infra | main | - |
| - | [#3323](https://github.com/ROCm/ATOM/pull/3323) `Reset the restore fields when a request gets a fresh allocation` | infra | main | - |
| - | [#3344](https://github.com/ROCm/ATOM/pull/3344) `feat(mesh): KV events 5/5 — tiered scoring: cache_aware weighs Mooncake Store hits` | infra | main | - |
| - | [#3353](https://github.com/ROCm/ATOM/pull/3353) `[DP] ATOM_DP_LM_HEAD_MODE=argmax: exchange the DP-sharded LM head's greedy ids, not logits` | bug,infra | main | - |
| - | [#3355](https://github.com/ROCm/ATOM/pull/3355) `[atomrl] AtomRL initial import and refactor` |  | main | - |
| P1 | [#3402](https://github.com/ROCm/ATOM/pull/3402) `feat(kimi-k3): fold the E8M0 per-1x128 q_b_proj quant into the MLA q/kv norm` | infra,quant | main | - |
| - | [#3407](https://github.com/ROCm/ATOM/pull/3407) `feat(mesh): key routing by image identity and log the media count per selection` | infra | main | - |
| - | [#3410](https://github.com/ROCm/ATOM/pull/3410) `feat(engine): multimodal PD through the chat path` | infra | main | - |
| - | [#3411](https://github.com/ROCm/ATOM/pull/3411) `feat(engine): image embedding transport over Mooncake` |  | main | - |
| - | [#3412](https://github.com/ROCm/ATOM/pull/3412) `feat(engine): encoder-only openai_server; prefill reads E's image embeddings` |  | main | - |
| - | [#3418](https://github.com/ROCm/ATOM/pull/3418) `[SGLang plugin] DeepSeek-V4.1-Flash: eager serving (1/11)` | infra | main | - |
| - | [#3419](https://github.com/ROCm/ATOM/pull/3419) `[SGLang plugin] DeepSeek-V4.1-Flash: decode CUDA graphs, decoder replay and radix cache` | infra,nvidia,perf | main | - |
| - | [#3434](https://github.com/ROCm/ATOM/pull/3434) `perf(dspark): run the confidence head as one fused GEMV` | infra,perf | main | - |
| - | [#3435](https://github.com/ROCm/ATOM/pull/3435) `perf(dsv4): add the shared expert output in the MegaMoE combine on the single-stream path` | infra,perf | main | - |
| - | [#3437](https://github.com/ROCm/ATOM/pull/3437) `perf(dsv41): settle an owed mHC post into the collapse and the DSpark tap mean in one aiter launch` | infra,perf,rocm | main | - |
| - | [#3438](https://github.com/ROCm/ATOM/pull/3438) `perf(dsv41): build the initial mHC state from the embeddings in one launch, sharing the draft block's kernel` | infra,perf | main | - |
| - | [#3448](https://github.com/ROCm/ATOM/pull/3448) `Avoid redundant M3 top-k score-stride alignment specialization` | infra | main | - |
| P1 | [#3469](https://github.com/ROCm/ATOM/pull/3469) `fix(engine): yield the GIL in the engine loop so finished outputs ship at once` | bug,infra | main | - |
| - | [#3471](https://github.com/ROCm/ATOM/pull/3471) `[PD] Head runs of named widths: cut and land pages whose runs differ in width` | infra | main | - |
| P1 | [#3472](https://github.com/ROCm/ATOM/pull/3472) `[MiniMax-M3.1] NVFP4 KV and index caches over Mooncake P/D and the Mooncake Store` | infra,quant | main | - |
| - | [#3475](https://github.com/ROCm/ATOM/pull/3475) `feat(offload): opt-in save pipeline for KV-store offload (ATOM_STORE_SAVE_BATCH_CHUNKS)` | infra | main | - |
| - | [#3481](https://github.com/ROCm/ATOM/pull/3481) `feat(mesh): count in-flight prefill tokens per worker (url@rank)` | infra | main | - |
| - | [#3482](https://github.com/ROCm/ATOM/pull/3482) `feat(kv): umbp_pool KV connector that provides the KV pool (private / UMBP-managed split, async fetch)` | infra | main | - |
| - | [#3493](https://github.com/ROCm/ATOM/pull/3493) `feat(mesh): under idx2idx, select decode first and prefill on its rank` | infra | main | - |
| - | [#3497](https://github.com/ROCm/ATOM/pull/3497) `review-pr: refuse a finding that opens with an internal rule code` | perf | main | - |
| - | [#3501](https://github.com/ROCm/ATOM/pull/3501) `Build Kimi ladder, demand and anchor checkpoints with head re-runs` | infra | main | - |
| - | [#3508](https://github.com/ROCm/ATOM/pull/3508) `Keep raw state out of the KV padding block` | infra | main | - |
| - | [#3514](https://github.com/ROCm/ATOM/pull/3514) `ci(atomesh): Mooncake Store decode owners on every decode-only node, packed_nodes included` | infra | main | - |
| - | [#3516](https://github.com/ROCm/ATOM/pull/3516) `[Sgl Atom][perf] GDN wrapper: forward-level track state and one-time pool views` | infra,perf | main | - |
| - | [#3519](https://github.com/ROCm/ATOM/pull/3519) `ci(mesh): gate mesh PRs on unit tests and standalone and 1P1D accuracy, move the DeepSeek-V4 smoke from PRs to` | infra,risk | main | - |
| P1 | [#3521](https://github.com/ROCm/ATOM/pull/3521) `[sgl+atom] Fix Qwen3.8 TP2/TP4 MoE padding and BF16 MTP on gfx942` | bug,rocm | main | - |
| - | [#3533](https://github.com/ROCm/ATOM/pull/3533) `Add opt-in async Mooncake Store lease renewal` |  | main | - |
| - | [#3535](https://github.com/ROCm/ATOM/pull/3535) `perf(dsv41): fold indexer weights_proj into the FP4 query quant` | infra,perf,quant | main | - |
| - | [#3539](https://github.com/ROCm/ATOM/pull/3539) `fix(mesh): prefix_match refreshes only a tenant the node holds` | bug,infra | main | - |
| P0 | [#3547](https://github.com/ROCm/ATOM/pull/3547) `[DCP] Sparse MLA prefill: all-gather the KV instead of q (64K TTFT −17% to −32%)` | infra | main | - |
| - | [#3549](https://github.com/ROCm/ATOM/pull/3549) `feat(dp): sync DP state every ATOM_DP_SYNC_INTERVAL busy rounds` |  | main | - |
| P1 | [#3552](https://github.com/ROCm/ATOM/pull/3552) `[Sgl Atom][fix] GDN target verify: zero padded rows in the batched recurrence` | bug,infra | main | - |
| - | [#3553](https://github.com/ROCm/ATOM/pull/3553) `[Sgl Atom][Native] FlyDSL GDN follow-ups: check HIP before the arch, import AITER directly, document the GDN b` | infra,rocm | main | - |
| - | [#3556](https://github.com/ROCm/ATOM/pull/3556) `review-pr: say which check refused, instead of always saying "prompts drifted"` | perf | main | - |
| P1 | [#3563](https://github.com/ROCm/ATOM/pull/3563) `fix(minimax-m3): launch the sparse decode index only for requests that have rows` | bug,infra | main | - |
| - | [#3570](https://github.com/ROCm/ATOM/pull/3570) `fix(moriio): keep answering the remote-prefill lookup until the receive is queued` | bug,infra,rocm | main | - |
| - | [#3571](https://github.com/ROCm/ATOM/pull/3571) `feat(pd): free a finished request's KDA slot on P through state transfer slots` |  | main | - |
| - | [#3577](https://github.com/ROCm/ATOM/pull/3577) `Allocate Kimi's block-residual bank once per forward` | infra | main | - |
| - | [#3586](https://github.com/ROCm/ATOM/pull/3586) `docs: add a guide for using Claude Code with ATOM` |  | main | - |
| P1 | [#3588](https://github.com/ROCm/ATOM/pull/3588) `fix(api): refuse over-long /v1/messages prompts and render mid-conversation system messages` | bug,infra,perf | main | - |
| - | [#3589](https://github.com/ROCm/ATOM/pull/3589) `fix(pd): publish only the prompt's KV blocks from a Mooncake producer` | bug,infra | main | - |
| - | [#3591](https://github.com/ROCm/ATOM/pull/3591) `[MiniMax-M3.1] LMCache offload with an NVFP4 KV and a DSpark draft of its own dtype` | quant | main | - |
| - | [#3596](https://github.com/ROCm/ATOM/pull/3596) `feat(mesh): encode the prompts of listed models with fastokens` | infra | main | - |
| - | [#3606](https://github.com/ROCm/ATOM/pull/3606) `qwen36 decode folds 2` |  | alizaidy/gfx1250-qwen-support | - |
| - | [#3607](https://github.com/ROCm/ATOM/pull/3607) `[Qwen3.5/3.6 recipe] 2026-11-19 decode config: agentic_20261119.env and the c32/c64/c128 points` |  | alizaidy/gfx1250-qwen-support | - |
| P1 | [#3609](https://github.com/ROCm/ATOM/pull/3609) `[Qwen3.5/3.6 recipe] c256 and c384 points: dense CUDA-graph capture sizes` | nvidia | alizaidy/gfx1250-qwen-support | - |
| - | [#3610](https://github.com/ROCm/ATOM/pull/3610) `fix(api): fold mid-conversation system messages for templates that cannot take them; tool results before text` | bug,infra | main | - |
| - | [#3612](https://github.com/ROCm/ATOM/pull/3612) `Gather DCP decode candidates in the merge layout` | infra | main | - |
| - | [#3614](https://github.com/ROCm/ATOM/pull/3614) `Read ReplaySSM KDA gate and beta views using token strides` | infra | main | - |
| - | [#3616](https://github.com/ROCm/ATOM/pull/3616) `[MiniMax-M3.1] NVFP4 KV with a DSpark draft of its own dtype over Mooncake P/D and the Mooncake Store` | infra,quant | main | - |
| P1 | [#3618](https://github.com/ROCm/ATOM/pull/3618) `Fix ReplaySSM flush record ordering` | bug,infra | main | - |
| - | [#3621](https://github.com/ROCm/ATOM/pull/3621) `recipe 6p16d c1228 share cache` | perf | main | - |
| - | [#3626](https://github.com/ROCm/ATOM/pull/3626) `ci(atomesh): restore the Spur MI350X nightly on fabric-5,6,7,8` | infra,rocm | main | - |
| P0 | [#3632](https://github.com/ROCm/ATOM/pull/3632) `perf(sglang): Qwen3.8-Flash-Next sequence-parallel reduce-scatter / all-gathers over SDMA (mori)` | perf | main | - |
| - | [#3642](https://github.com/ROCm/ATOM/pull/3642) `[Compile] Skip every pseudo path when hashing the traced files` | infra | main | - |
| P1 | [#3651](https://github.com/ROCm/ATOM/pull/3651) `[gfx1250][Qwen3.5] ATOM_PREFILL_EARLY_PREP: GDN checkpoint targets from pinned memory, no stream drain` | infra,rocm | alizaidy/gfx1250-qwen-support | - |
| - | [#3652](https://github.com/ROCm/ATOM/pull/3652) `[Qwen3.5/3.6 recipe] 2026-11-20 c1024 point: agentic_20261120.env, results and an official-length run` |  | alizaidy/gfx1250-qwen-support | - |
| - | [#3653](https://github.com/ROCm/ATOM/pull/3653) `Refuse a prompt that encodes to no tokens with a 400` | infra,perf | main | - |
| - | [#3672](https://github.com/ROCm/ATOM/pull/3672) `[ATOM gRPC] Engine: token-id prompts reuse block-hash chains; an idle EngineCore waits for input` |  | main | - |
| - | [#3684](https://github.com/ROCm/ATOM/pull/3684) `fix(mesh): upgrade llm-tokenizer to 2.0.0 and take DeepSeek-V4.1 reasoning controls as ATOM does` | bug,infra | main | - |
| - | [#3686](https://github.com/ROCm/ATOM/pull/3686) `embed_head: mask out-of-range ids at TP1 too` |  | main | - |
| - | [#3688](https://github.com/ROCm/ATOM/pull/3688) `Alizaidy/qwen36 c64 drafter host verifyfp8` |  | alizaidy/gfx1250-qwen-support | - |
| - | [#3689](https://github.com/ROCm/ATOM/pull/3689) `[Qwen3.5/3.6 recipe] 2026-11-21: 11-20 settings at every point, LPT prefill order, fixed max optional` |  | alizaidy/gfx1250-qwen-support | - |
| - | [#3690](https://github.com/ROCm/ATOM/pull/3690) `[Qwen3.5/3.6 recipe] 2026-11-21: official-length c1024 run of the recipe default (e2e 137.0, accuracy 0.5615)` | risk | alizaidy/gfx1250-qwen-support | - |
| - | [#3698](https://github.com/ROCm/ATOM/pull/3698) `[atomesh] Rust frontend down to LLMEngine, replacing the Python standalone service` |  | main | - |
| P0 | [#3701](https://github.com/ROCm/ATOM/issues/3701) `[Perf Regression] 38 config(s) regressed @ cccc96a0` | bug,perf | ? | - |
| - | [#3715](https://github.com/ROCm/ATOM/pull/3715) `feat(offload): runtime switch for lmcache_mp tier lookups` | infra | main | - |
| - | [#3716](https://github.com/ROCm/ATOM/pull/3716) `perf(pd): drop the extra block-table copy on the Mooncake decode side` | infra,perf | main | - |
| - | [#3728](https://github.com/ROCm/ATOM/pull/3728) `[structured-output] report availability on /v1/models, require the pinned llguidance` | infra | main | - |
| - | [#3729](https://github.com/ROCm/ATOM/pull/3729) `Install structured output by default (llguidance and RE2 as base dependencies)` |  | main | - |
| - | [#3731](https://github.com/ROCm/ATOM/pull/3731) `[Docs] Add Qwen3.8 AgentX c1-c64 performance recipe` | perf | main | - |
| - | [#3732](https://github.com/ROCm/ATOM/pull/3732) `[SGLang plugin] DeepSeek-V4.1-Flash: DSpark speculative decoding (draft, graphs, radix, sampled verify)` | infra | main | - |
| - | [#3733](https://github.com/ROCm/ATOM/pull/3733) `refactor(kv): share target and draft cache binding` | infra,perf | main | - |
| - | [#3734](https://github.com/ROCm/ATOM/pull/3734) `perf(scheduler): reduce CPU overhead when writing prefill signals` | infra,perf | main | - |
| - | [#3736](https://github.com/ROCm/ATOM/pull/3736) `[DeepSeek-V4.1] Mono TP8: layer kernel, sharded residual, one-launch head, DP-shared Engram tables` | infra,perf | main | - |
| - | [#3738](https://github.com/ROCm/ATOM/pull/3738) `[Bugfix] Read Mono code objects through FlyDSL MLIR` | infra,rocm | main | - |
| P0 | [#3748](https://github.com/ROCm/ATOM/pull/3748) `fix(graphs): ATOM_GRAPH_SIDE_STREAMS=0 records every CUDA graph on one stream` | bug,infra,nvidia | main | - |
| - | [#3758](https://github.com/ROCm/ATOM/issues/3758) `[Perf Regression] 10 config(s) regressed @ ecb2d302` | bug,perf | ? | - |
| - | [#3759](https://github.com/ROCm/ATOM/pull/3759) `[recipe] DeepSeek-V4.1-Flash P/D: 4P4D TTFT config + 4P8D AgentX ladder (c1-c768)` |  | main | - |
| - | [#3764](https://github.com/ROCm/ATOM/pull/3764) `[gfx1250] Attention gate fold: one-shot reduce config from aiter's launch-shape rule (AITER_GFX12_SPLIT_REDUCE` | rocm | alizaidy/gfx1250-qwen-support | - |
| - | [#3765](https://github.com/ROCm/ATOM/pull/3765) `[Qwen3.5/3.6 recipe] 2026-11-23: one-shot reduce sized by the launch, 3D decode XCD rotation + 896 programs at` |  | alizaidy/gfx1250-qwen-support | - |
| - | [#3769](https://github.com/ROCm/ATOM/pull/3769) `Remove unavailable GLM-5.3 MXFP4 accuracy CI model` | infra,quant,risk | main | - |
| - | [#3774](https://github.com/ROCm/ATOM/pull/3774) `[Sgl Atom][test] Check GDN forward-context step ownership` |  | main | - |
| - | [#3777](https://github.com/ROCm/ATOM/pull/3777) `perf(dp): let DP ranks idle while their only work is blocked (on by default on P/D prefill)` | infra,perf | main | - |
| - | [#3804](https://github.com/ROCm/ATOM/pull/3804) `ci: run the vLLM and SGLang PR tests only for plugin changes or their labels` | bug,infra | main | - |
| - | [#3815](https://github.com/ROCm/ATOM/pull/3815) `[gfx1250][Qwen3.5] Low-concurrency decode: fewer kernels and copies per step, graphed post-verify chain (all o` | perf,rocm | alizaidy/gfx1250-qwen-support | - |
| - | [#3816](https://github.com/ROCm/ATOM/pull/3816) `[Qwen3.5/3.6 recipe] 2026-11-24: low-concurrency decode bundle at c64 (+5.9%), XCD rotation at c1024` |  | alizaidy/gfx1250-qwen-support | - |
| - | [#3818](https://github.com/ROCm/ATOM/pull/3818) `feat(mesh): render every chat in Rust, DeepSeek V3.2 / V4 / V4.1 and Kimi-K3 as ATOM renders them` |  | main | - |
| - | [#3829](https://github.com/ROCm/ATOM/issues/3829) `[Perf Regression] 12 config(s) regressed @ 1ec72552` | bug,perf | ? | - |
| P1 | [#3838](https://github.com/ROCm/ATOM/pull/3838) `perf(dsv41): indexer: wide block-maxima grid on gfx950, and candidate-source layers pick their top-k inside th` | infra,perf,rocm | main | - |
| - | [#3839](https://github.com/ROCm/ATOM/pull/3839) `perf(sampler): skip the greedy-row argmax when no request in the batch is greedy` | infra,perf | main | - |
| - | [#3840](https://github.com/ROCm/ATOM/pull/3840) `fix(api_server): run the front-end workers on jemalloc so their memory stops growing` | bug,infra | main | - |
| P0 | [#3842](https://github.com/ROCm/ATOM/pull/3842) `[Fix] Initialize V4.1 DSpark noise embedding before graph warmup` | bug,infra | main | - |
| - | [#3843](https://github.com/ROCm/ATOM/pull/3843) `CI: gate DeepSeek-V4.1 DSpark acceptance` | infra | main | - |
| - | [#3848](https://github.com/ROCm/ATOM/pull/3848) `[CI sandbox - not for main] evaluator design test A` | infra | ci-sandbox/base | - |
| - | [#3849](https://github.com/ROCm/ATOM/pull/3849) `[atomrl] Keep AtomRL and Lumen CI CPU-only` | infra | main | - |
| P0 | [#3854](https://github.com/ROCm/ATOM/pull/3854) `perf(pd): accept prompt ids as base64 packed uint32 to cut decode ingest cost (ATOM_PROMPT_IDS_B64, on by defa` | infra,perf | main | - |
| - | [#3871](https://github.com/ROCm/ATOM/issues/3871) `[Perf Regression] 17 config(s) regressed @ f3d0b30f` | bug,perf | ? | - |
| - | [#3873](https://github.com/ROCm/ATOM/pull/3873) `[PD] Decode side: accept late KV params on /v1/pd/late_kv/chat/completions (ATOM_PD_LATE_KV, default off)` | infra | main | - |
| - | [#3874](https://github.com/ROCm/ATOM/pull/3874) `[atomesh] Dispatch the ATOM decode leg concurrently with prefill (--atom-pd-concurrent, default off)` | infra | main | - |
| - | [#3875](https://github.com/ROCm/ATOM/pull/3875) `[P/D] PP stages push their Mooncake Store load terminals to the head` | infra | main | - |
| - | [#3879](https://github.com/ROCm/ATOM/pull/3879) `test(kimi-k3): complete checkpoint forward context mock` |  | main | - |
| P1 | [#3884](https://github.com/ROCm/ATOM/pull/3884) `[P/D] Mooncake: register on the GPU's PCIe-local NIC, not rdma<HIP index>` | infra,rocm | main | - |
| - | [#3887](https://github.com/ROCm/ATOM/pull/3887) `[SGLang] Transfer Native Qwen4Exp QSA and PLE state in PD` |  | main | - |
| - | [#3889](https://github.com/ROCm/ATOM/pull/3889) `[DSpark][gfx1250] Take the draft block decode's head count from aiter` | rocm | k3-455-dev | - |
| - | [#3892](https://github.com/ROCm/ATOM/pull/3892) `feat(dsv41 mono): run mono decode beside --moe-backend mega` | infra | main | - |
| - | [#3900](https://github.com/ROCm/ATOM/issues/3900) `[Perf Regression] 2 config(s) regressed @ 9d5273cd` | bug,perf | ? | - |
| - | [#3914](https://github.com/ROCm/ATOM/issues/3914) `[Perf Regression] 2 config(s) regressed @ b7bf63dd` | bug,perf | ? | - |
| - | [#3915](https://github.com/ROCm/ATOM/issues/3915) `[Perf Regression] 13 config(s) regressed @ 6180dbcf` | bug,perf | ? | - |
| - | [#3916](https://github.com/ROCm/ATOM/pull/3916) `[recipe] DeepSeek-V4.1-Flash P/D: how to configure the PRs used (#3772/#3773/#3777/#3854/#3873/#3874), high-co` |  | main | - |
| - | [#3921](https://github.com/ROCm/ATOM/pull/3921) `Fix main CI after #3353: read ATOM_DP_LM_HEAD_MODE at admission instead of a processor attribute` | bug,infra | main | - |
| - | [#3926](https://github.com/ROCm/ATOM/issues/3926) `[Perf Regression] 1 config(s) regressed @ eb8a8ade` | bug,perf | ? | - |
| - | [#3927](https://github.com/ROCm/ATOM/pull/3927) `[recipe] DeepSeek-V4.1-Flash P/D: report y with the SemiAnalysis InferenceX formula` |  | main | - |
| - | [#3928](https://github.com/ROCm/ATOM/pull/3928) `ci: keep the SGLang accuracy image cached between cases; pause the scheduled LLM-Booster upload` | infra,risk | main | - |
| - | [#3933](https://github.com/ROCm/ATOM/pull/3933) `MiniMax-M3.1 gfx1250 C4 decode (11-27): AQ, MoE front + tail, DMF, host trims, streamed LM head; kernels in mo` | perf,rocm | xiaobingsuper/m31-c4-gfx1250-opt | - |
| - | [#3945](https://github.com/ROCm/ATOM/issues/3945) `[Perf Regression] 1 config(s) regressed @ 09e813a8` | bug,perf | ? | - |
| P0 | [#3951](https://github.com/ROCm/ATOM/issues/3951) `[Perf Regression] 10 config(s) regressed @ 380aeb8a` | bug,perf | ? | - |

### ATOM — Open / submitted (155 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| - | [#3608](https://github.com/ROCm/ATOM/pull/3608) `feat(scheduler): add the protect prefill admit policy` |  | main | - |
| P1 | [#3611](https://github.com/ROCm/ATOM/pull/3611) `perf(minimax-m3): feed native MXFP8 linears from the fused AR + RMSNorm + MXFP8 quant` | infra,perf,quant | main | - |
| P1 | [#3619](https://github.com/ROCm/ATOM/pull/3619) `perf(minimax-m3): fuse SwiGLU-OAI with the down projection's MXFP8 quant` | infra,perf,quant | main | - |
| - | [#3620](https://github.com/ROCm/ATOM/pull/3620) `feat(mesh): UMBP share groups 2/2 — cache_aware counts prefixes a DP rank copies in from its share group` | infra | zwan/mesh-umbp-share-lanes | - |
| P1 | [#3622](https://github.com/ROCm/ATOM/pull/3622) `Reuse native sparse DCP decode plans across layers` | infra | main | - |
| - | [#3623](https://github.com/ROCm/ATOM/pull/3623) `feat(mesh): RL control plane 2/3 — per-worker engine proxy behind the /v1/rl bearer` |  | main | - |
| - | [#3625](https://github.com/ROCm/ATOM/pull/3625) `feat(kimi-k3.1): stage a PP stage's MLA rows and KDA state for a DCP decode` |  | mengqing/k31-pp-dcp-pd | - |
| - | [#3627](https://github.com/ROCm/ATOM/pull/3627) `feat(mesh): RL control plane 3/3 — selector and control fan-out` |  | main | - |
| P1 | [#3628](https://github.com/ROCm/ATOM/pull/3628) `Fuse Kimi ReplaySSM decode and verify with convolution and gate projection` | infra,perf | main | - |
| - | [#3629](https://github.com/ROCm/ATOM/pull/3629) `feat(kimi-k3.1): send a PP prefill's index cache to a DCP decode` | perf | main | - |
| - | [#3630](https://github.com/ROCm/ATOM/pull/3630) `[MiniMax-M3] Shared expert input from the routed MoE quant (opt-in)` | quant | main | - |
| - | [#3631](https://github.com/ROCm/ATOM/pull/3631) `Deliver exact tokenizer ingress for the shared Store recipe` |  | main | - |
| - | [#3634](https://github.com/ROCm/ATOM/pull/3634) `[MiniMax-M3] NVFP4 sparse attention writes o_proj's MXFP8 input (opt-in)` | quant | yuhzhu/m31-sglang-nvfp4-kernels | - |
| - | [#3636](https://github.com/ROCm/ATOM/pull/3636) `Restore Kimi-K3.1 token graphs and qualify zero-addend storage` |  | main | - |
| - | [#3637](https://github.com/ROCm/ATOM/pull/3637) `Merge Kimi BF16 MoE front and combine its reductions` | infra | main | - |
| - | [#3638](https://github.com/ROCm/ATOM/pull/3638) `Port Kimi column-tail and auxiliary dataflow to main` |  | main | - |
| - | [#3639](https://github.com/ROCm/ATOM/pull/3639) `perf(dsv41): fuse draft embedding gather, indices and block state` | perf | main | - |
| - | [#3640](https://github.com/ROCm/ATOM/pull/3640) `perf(minimax-m3): overlap independent shared and routed MoE` | perf | main | - |
| - | [#3641](https://github.com/ROCm/ATOM/pull/3641) `feat(mesh): split Entrypoints out of Mesh behind a token-level Backend` |  | main | - |
| - | [#3643](https://github.com/ROCm/ATOM/pull/3643) `ci(sglang): add MI308 Qwen3.8 and Qwen3.5 PTPC cases (base, MTP, DFlash)` | infra,rocm | main | - |
| - | [#3644](https://github.com/ROCm/ATOM/pull/3644) `perf(dp): opt-in short-first prefill and confirmed prefix-owner routing` | perf | main | - |
| - | [#3645](https://github.com/ROCm/ATOM/pull/3645) `perf(dsv41): DEP8 kernel/model integration and BF16 guards (on #3639)` | perf | xytpai/dsv41-fused-draft-prologue-20261120 | - |
| P0 | [#3646](https://github.com/ROCm/ATOM/pull/3646) `[ROCm][ATOMesh][CI] Add MiniMax-M3 MoRIIO write 1P1D and 2P1D gsm8k` | infra,rocm | main | - |
| P1 | [#3648](https://github.com/ROCm/ATOM/pull/3648) `profiler: clear inherited ROCPROFILER_REGISTER_LIBRARY before spawning GPU workers` |  | main | - |
| - | [#3649](https://github.com/ROCm/ATOM/issues/3649) `[Perf Regression] 20 config(s) regressed @ fb130472` | bug,perf | ? | - |
| - | [#3650](https://github.com/ROCm/ATOM/pull/3650) `[ATOMesh] Add GLM-5.3-Quark-MXFP4-AttnFP8 disagg tests` | quant,rocm | main | - |
| - | [#3655](https://github.com/ROCm/ATOM/pull/3655) `fix(pd): Mooncake registers a rank on the HCA behind its GPU's PCIe switch, not rdma<HIP ordinal>` | bug,rocm | main | - |
| - | [#3656](https://github.com/ROCm/ATOM/pull/3656) `[draft][PD][Kimi-K3] moriio: PP prefill producer for TP/DCP/DP+EP decode, release protocol, PP-aware ATOM_MORI` | infra,rocm | main | - |
| - | [#3657](https://github.com/ROCm/ATOM/issues/3657) `[RFC] ATOM gRPC interface for atomesh: token ids in, token ids out` |  | ? | - |
| - | [#3677](https://github.com/ROCm/ATOM/pull/3677) `[ATOM gRPC] atomesh: structured output to ATOM gRPC workers; answers as ATOM's HTTP routes give them` |  | main | - |
| - | [#3678](https://github.com/ROCm/ATOM/pull/3678) `[ATOM gRPC] atomesh: the Session link to an ATOM instance` |  | jasen/atom-grpc-f-mesh-chat-render | - |
| - | [#3679](https://github.com/ROCm/ATOM/pull/3679) `[ATOM gRPC] atomesh: route ATOM requests over the Session (--atom-grpc-session)` |  | jasen/atom-grpc-g-mesh-session-link | - |
| - | [#3680](https://github.com/ROCm/ATOM/pull/3680) `perf(minimax-m3): fold the routed scale and shared-expert add into the MoE gather-reduce` | perf,quant | main | - |
| - | [#3682](https://github.com/ROCm/ATOM/pull/3682) `perf(moe): route from the router weight; MiniMax-M3 router GEMM + top-k in one aiter launch` | perf,rocm | main | - |
| - | [#3683](https://github.com/ROCm/ATOM/pull/3683) `perf(minimax-m3): sequence-parallel residual for prefill-sized all-reduce + RMSNorm` | perf | main | - |
| - | [#3685](https://github.com/ROCm/ATOM/pull/3685) `fix(mesh): render GLM-5 chats under ATOM's reasoning controls` | bug,infra | zwan/mesh-llm-tokenizer-v2-full | - |
| P0 | [#3687](https://github.com/ROCm/ATOM/issues/3687) `[Perf Regression] 17 config(s) regressed @ cccc96a0` | bug,perf | ? | - |
| - | [#3691](https://github.com/ROCm/ATOM/pull/3691) `fix(offload): an early-load take-back gives back the tier hit its admission spent` | bug | main | - |
| - | [#3692](https://github.com/ROCm/ATOM/issues/3692) `[Perf Regression] 28 config(s) regressed @ cccc96a0` | bug,perf | ? | - |
| - | [#3693](https://github.com/ROCm/ATOM/pull/3693) `kimi_k3: 64-bit row offsets in the SiTUv2-and-mul kernel` | perf | main | - |
| - | [#3694](https://github.com/ROCm/ATOM/pull/3694) `[Kimi-K3][PP] A per-stage store for PP state checkpoints` |  | main | - |
| - | [#3695](https://github.com/ROCm/ATOM/pull/3695) `fix(mla): 64-bit offsets in the fused QKV quant past 2**31 elements` | bug,perf,quant | main | - |
| - | [#3696](https://github.com/ROCm/ATOM/pull/3696) `fix(compile): key the torch.compile cache by each PP stage's layers` | bug,perf | main | - |
| - | [#3697](https://github.com/ROCm/ATOM/pull/3697) `state checkpoints: LRU policy for an anchor's first restore (REFRESH / DEMOTE)` |  | main | - |
| - | [#3702](https://github.com/ROCm/ATOM/pull/3702) `perf(offload): ship in-process LMCache saves as pre-hashed chunks` | perf | main | - |
| - | [#3705](https://github.com/ROCm/ATOM/pull/3705) `perf(minimax-m3): MoE front on the sequence-parallel owner rows in prefill` | perf | main | - |
| - | [#3706](https://github.com/ROCm/ATOM/pull/3706) `perf(minimax-m3): MoE glue into the decode all-reduce: routed chain first, tail in the AR` | perf | main | - |
| - | [#3707](https://github.com/ROCm/ATOM/pull/3707) `perf(minimax-m3): fuse the DSpark draft's all-reduces into its norms` | perf | main | - |
| - | [#3711](https://github.com/ROCm/ATOM/pull/3711) `perf(minimax-m3): merge the NVFP4 sparse decode's top-k window inside the paged attention` | perf,quant | yuhzhu/m31-sglang-nvfp4-kernels | - |
| - | [#3713](https://github.com/ROCm/ATOM/pull/3713) `perf(minimax-m3): prefill index block scores through aiter's FlyDSL scorer on the FP4 index cache` | perf,quant,rocm | yuhzhu/m31-sglang-nvfp4-kernels | - |
| - | [#3714](https://github.com/ROCm/ATOM/pull/3714) `perf(minimax-m3): the fused router writes the MoE input as MXFP4 rows for GEMM1` | perf,quant | main | - |
| P1 | [#3719](https://github.com/ROCm/ATOM/pull/3719) `[vLLM] Make the FlyDSL GDN opt-in require its dependency` | infra,rocm | main | - |
| - | [#3724](https://github.com/ROCm/ATOM/pull/3724) `[MiniMax-M3.1] Step watchdog and GPU guard for Mono decode stalls` |  | main | - |
| P1 | [#3725](https://github.com/ROCm/ATOM/pull/3725) `fix(pd): raise the RLIMIT_MEMLOCK soft limit to the hard limit at server start` | bug | main | - |
| P1 | [#3727](https://github.com/ROCm/ATOM/pull/3727) `Fix FP8 block MoE loading for TP shards smaller than a quantization block` | bug,quant | main | - |
| - | [#3739](https://github.com/ROCm/ATOM/pull/3739) `perf(qwen38): Triton router top-k and fused hyper-connection mix on gfx1250` | perf,rocm | main | - |
| - | [#3740](https://github.com/ROCm/ATOM/pull/3740) `fix(kv): a MoRIIO prefill frees an unread request's blocks after ATOM_MORIIO_SEND_TIMEOUT_S` | bug,rocm | main | - |
| - | [#3741](https://github.com/ROCm/ATOM/pull/3741) `perf(dp): the per-step DP sync packs and reads its rows in one call each` | perf | main | - |
| - | [#3742](https://github.com/ROCm/ATOM/pull/3742) `fix(pd): a Mooncake producer opens each consumer once, when first named, off the send path` | bug | main | - |
| - | [#3743](https://github.com/ROCm/ATOM/pull/3743) `fix(tbo): a released UBatchWrapper's workers stop and join` | bug,infra | main | - |
| P0 | [#3744](https://github.com/ROCm/ATOM/pull/3744) `fix(fla): with ATOM_FLA_PIN_AUTOTUNE=1 every autotuned FLA kernel runs one config in every process` | bug,perf | main | - |
| - | [#3745](https://github.com/ROCm/ATOM/pull/3745) `perf(gdn): an MTP verify lays its metadata out from the previous verdict on the device` | perf | main | - |
| - | [#3746](https://github.com/ROCm/ATOM/pull/3746) `fix(runner): the startup memory profile covers a DP group's unsplit TBO prefill` | bug | main | - |
| - | [#3747](https://github.com/ROCm/ATOM/pull/3747) `fix(rapidserve): an eager decode process compiles its model before READY` | bug | main | - |
| - | [#3749](https://github.com/ROCm/ATOM/pull/3749) `fix(engine): ATOM_WARMUP_PREFILL_BUCKETS=1 builds every prefill row count's kernels at startup` | bug,perf | main | - |
| - | [#3751](https://github.com/ROCm/ATOM/pull/3751) `fix(models): each PP stage builds only the embedding, norm and LM head it uses` | bug | main | - |
| - | [#3752](https://github.com/ROCm/ATOM/pull/3752) `perf(pp): a PP stage posts a frame's RCCL receives without a gloo round trip` | perf,rocm | main | - |
| - | [#3753](https://github.com/ROCm/ATOM/pull/3753) `perf(dsv4): fuse wo_b's input quant into wo_a's GEMM epilogue on gfx1250` | perf,quant,rocm | main | - |
| - | [#3755](https://github.com/ROCm/ATOM/pull/3755) `test(mesh): wait for a worker's registration job in the KV events placement test` | infra | main | - |
| - | [#3757](https://github.com/ROCm/ATOM/pull/3757) `[Feature] IQ2R glm53_moe: load IQ2R-v2 checkpoints (glm53-packed-v2/-v3), shared expert fused into the IQ2R la` | perf | main | - |
| P0 | [#3760](https://github.com/ROCm/ATOM/pull/3760) `[DSV4.1] FP8 KV cache on gfx942 without AITER MXFP8 sparse attention` | infra,perf,quant,rocm | main | - |
| - | [#3761](https://github.com/ROCm/ATOM/pull/3761) `Atom plugin poc` |  | main | - |
| - | [#3762](https://github.com/ROCm/ATOM/pull/3762) `fix(pd): a failed Mooncake write frees prefill's pages, and a matched rail's build no longer fails its first w` | bug,infra | main | - |
| P1 | [#3763](https://github.com/ROCm/ATOM/pull/3763) `[Qwen3.8-Flash-Next] Run the QSA FlyDSL prefill attention unconditionally` | rocm | main | - |
| - | [#3766](https://github.com/ROCm/ATOM/pull/3766) `feat(offload): lazy LMCache save policy that stores what HBM evicts (stacked on #3702)` |  | main | - |
| P1 | [#3767](https://github.com/ROCm/ATOM/pull/3767) `fix(utils): resolve ROCm GPU UUIDs in *_VISIBLE_DEVICES to the physical index` | bug,rocm | main | - |
| P0 | [#3770](https://github.com/ROCm/ATOM/pull/3770) `fix(eplb): bring up the migration communicator at the first migration, not before graph capture` | bug,infra | main | - |
| - | [#3771](https://github.com/ROCm/ATOM/pull/3771) `[gfx1250] Route FP16/BF16 ReplaySSM checkpoints to AITER` | rocm | feat/aiter-replayssm-kda | - |
| - | [#3775](https://github.com/ROCm/ATOM/pull/3775) `[Scheduler] Opt-in prefill policies for decode-heavy serving: prefill caps, duty cycle, finish/ITL-risk holds,` | perf | main | - |
| P0 | [#3779](https://github.com/ROCm/ATOM/pull/3779) `docs(recipes): GLM-5.3-Flash serves with fp8 KV, since bf16 KV past 4 GiB of a layer's cache is misread (#3120` | perf,quant | main | - |
| - | [#3780](https://github.com/ROCm/ATOM/pull/3780) `feat(eplb): gate-permute swap-policy options for a high decode load (DEP8 c1024)` |  | zhiding512/atom-plugin-poc-eplb | - |
| - | [#3782](https://github.com/ROCm/ATOM/pull/3782) `fix(mesh): propagate vLLM Mooncake prefill failures` | bug | main | - |
| - | [#3783](https://github.com/ROCm/ATOM/pull/3783) `[MiniMax-M3] Deterministic GPU test: padded prefill token-graph replay vs eager (#2904)` | infra | main | - |
| - | [#3784](https://github.com/ROCm/ATOM/pull/3784) `[MiniMax-M3] ATOM_MONO_MAX_ROWS caps the decode rows routed to Mono` | infra | main | - |
| P1 | [#3790](https://github.com/ROCm/ATOM/pull/3790) `docs(recipes): MiniMax-M3.1 TP4 AgentX opt-in flags and the PRs that provide them` |  | main | - |
| P1 | [#3791](https://github.com/ROCm/ATOM/pull/3791) `[MiniMax-M3.1] Sparse prefill on the GQA-16 ASM kernel; gfx950 prefill selector from 160 blocks and a post-red` | perf,quant,rocm | main | - |
| - | [#3792](https://github.com/ROCm/ATOM/pull/3792) `[MiniMax-M3.1] FP8 index prefill: one fixed score workspace and aiter's FlyDSL scorer on single-request steps` | quant,rocm | Jasen/m31-pp-sparse-attn-gqa16 | - |
| - | [#3793](https://github.com/ROCm/ATOM/pull/3793) `[MiniMax-M3.1] FP8 index prefill: aiter's fused scorer + top-16 on long single-request steps` | perf,quant,rocm | Jasen/m31-pp-fp8-index-workspace | - |
| P1 | [#3794](https://github.com/ROCm/ATOM/pull/3794) `[MiniMax-M3.1] TP1 prefill: aiter qknorm_v3 for the q/k/index norm, RoPE and cache write from 640 tokens` | perf,rocm | main | - |
| - | [#3795](https://github.com/ROCm/ATOM/pull/3795) `[MiniMax-M3.1] Token-tiled sparse prefill attention at TP1 for contexts up to 32K` |  | main | - |
| - | [#3796](https://github.com/ROCm/ATOM/pull/3796) `[MiniMax-M3.1] TP1 decoder layer: fused add+RMSNorm with MXFP8 outputs, HIP MXFP8 quant, SwiGLU+MXFP8, MoE out` | perf,quant,rocm | main | - |
| - | [#3797](https://github.com/ROCm/ATOM/pull/3797) `[MiniMax-M3.1] TP1 prefill: MXFP8 GEMMs read preshuffled e8m0 activation and weight scales` | quant | Jasen/m31-pp-tp1-layer | - |
| - | [#3798](https://github.com/ROCm/ATOM/pull/3798) `[MiniMax-M3.1] TP1 prefill: MoE per-route rows summed in the next layer's norm, MXFP4 MoE input from the post ` | quant | Jasen/m31-pp-tp1-psc | - |
| - | [#3799](https://github.com/ROCm/ATOM/pull/3799) `[MiniMax-M3.1] TP1 prefill: MoE route rows from aiter's ragged-tile GEMM2` | rocm | Jasen/m31-pp-tp1-moe-routes | - |
| - | [#3800](https://github.com/ROCm/ATOM/pull/3800) `[MiniMax-M3.1] P/D prefill PP stage boundary over HIP IPC: SDMA copies into the next stage's ring, 2x in-fligh` | rocm | main | - |
| - | [#3801](https://github.com/ROCm/ATOM/pull/3801) `[MiniMax-M3.1] DSpark draft context K/V at TP1: one stacked K/V GEMM and one cache write for every draft layer` | perf | main | - |
| P1 | [#3806](https://github.com/ROCm/ATOM/pull/3806) `MiniMax-M3: sparse decode attention writes o_proj's MXFP8 input (ATOM_M3_ATTN_QOUT)` | quant | main | - |
| - | [#3814](https://github.com/ROCm/ATOM/pull/3814) `fix(mesh): resolve DeepSeek-V4.1 chat controls in ATOM's order` | bug | main | - |
| - | [#3819](https://github.com/ROCm/ATOM/pull/3819) `[MiniMax-M3.1] TP1 prefill: MoE route rows from aiter's 8-wave ragged-tile GEMM2` | rocm | Jasen/m31-pp-tp1-moe-g2 | - |
| - | [#3820](https://github.com/ROCm/ATOM/pull/3820) `[MiniMax-M3.1] TP1 prefill: SwiGLU-OAI and down's MXFP8 quant in the gate_up GEMM's epilogue` | quant | Jasen/m31-pp2-tp1-moe-g2-w8 | - |
| - | [#3821](https://github.com/ROCm/ATOM/pull/3821) `[MiniMax-M3.1] TP1 prefill: aiter's one-launch MoE sort as a presort, the GEMM2 on its tile list` | rocm | Jasen/m31-pp2-tp1-gateup-swiglu | - |
| - | [#3822](https://github.com/ROCm/ATOM/pull/3822) `[MiniMax-M3.1] Token-tiled sparse prefill up to 64K context` |  | Jasen/m31-pp-tt16 | - |
| - | [#3823](https://github.com/ROCm/ATOM/pull/3823) `[MiniMax-M3.1] Token-tiled prefill: the step's row and tile maps in one Triton launch` | rocm | Jasen/m31-pp2-tt-gate | - |
| - | [#3824](https://github.com/ROCm/ATOM/pull/3824) `[MiniMax-M3.1] Token-tiled prefill steps select without the page-16 table` |  | Jasen/m31-pp2-tt-tilemap | - |
| - | [#3825](https://github.com/ROCm/ATOM/pull/3825) `[MiniMax-M3.1] gfx950 prefill top-k selector: rows of at most 64 blocks sort one narrow tile` | rocm | Jasen/m31-pp-fused-index-topk | - |
| P1 | [#3826](https://github.com/ROCm/ATOM/pull/3826) `[MiniMax-M3.1] Startup warmup: build the step-size and attention kernels before the first request` | infra,perf | Jasen/m31-pp-ipc | - |
| - | [#3827](https://github.com/ROCm/ATOM/pull/3827) `[MiniMax-M3.1] P/D prefill producer under PP: small prefill steps unless the queued prefill fills full ones` |  | Jasen/m31-pp2-warmup | - |
| - | [#3828](https://github.com/ROCm/ATOM/pull/3828) `feat(kv): opt into native L1 FABRIC sharing across trays` |  | main | - |
| - | [#3831](https://github.com/ROCm/ATOM/pull/3831) `perf(deepseek-v41): fuse and capture quantized prefill attention` | perf,quant | main | - |
| - | [#3832](https://github.com/ROCm/ATOM/pull/3832) `PP: receive and send stage payloads through resident row-bound buffers` |  | main | - |
| - | [#3833](https://github.com/ROCm/ATOM/pull/3833) `Default ATOM_MORI_V2 to on for gfx1250` | rocm | main | - |
| - | [#3835](https://github.com/ROCm/ATOM/pull/3835) `moriio: incremental push and held-prefix verify on the fabric write path (stacked on #3513)` | rocm | yuechguo/m3-pd-fabric-main | - |
| - | [#3841](https://github.com/ROCm/ATOM/issues/3841) `P/D: the prefill engine (kv_producer) runs an extra decode forward per request under non-PP parallelism (defer` |  | ? | - |
| - | [#3845](https://github.com/ROCm/ATOM/pull/3845) `feat(eplb): gate-permute EPLB with a swap policy, no redundant experts (stacked on #3186)` |  | main | - |
| - | [#3855](https://github.com/ROCm/ATOM/pull/3855) `perf(minimax-m3): DSpark draft block metadata in one launch` | perf | main | - |
| - | [#3857](https://github.com/ROCm/ATOM/pull/3857) `NVFP4 MLA decode: KV-only update and Q RoPE in the decoder behind ATOM_MLA_NVFP4_QROPE` | quant | main | - |
| - | [#3858](https://github.com/ROCm/ATOM/pull/3858) `perf(engine): DSpark decode: take the previous verdict on the device, send the output early` | perf | main | - |
| - | [#3859](https://github.com/ROCm/ATOM/pull/3859) `perf(minimax-m3): DSpark draft layer as two launches around the paged attention` | perf | main | - |
| - | [#3860](https://github.com/ROCm/ATOM/pull/3860) `feat(mesh): charge ext-proc and gRPC single-worker streaming prefill` |  | mengqing/mesh-dpa-decode-least-load | - |
| - | [#3861](https://github.com/ROCm/ATOM/pull/3861) `feat(mesh): charge non-streaming single-worker prefill, release on the KV event` | infra | mengqing/mesh-prefill-streaming-charge | - |
| P1 | [#3876](https://github.com/ROCm/ATOM/pull/3876) `perf(dsv41): run gfx942 prefill mHC seams on a row kernel and one hipBLASLt GEMM` | perf,rocm | main | - |
| - | [#3877](https://github.com/ROCm/ATOM/pull/3877) `feat(weight_cache): one daemon entry, stop / load / restore in place, EPLB placement` | infra | main | - |
| - | [#3880](https://github.com/ROCm/ATOM/pull/3880) `[AtomRL] Release the full-model staging memory after FSDP2 sharding` | infra | main | - |
| - | [#3881](https://github.com/ROCm/ATOM/pull/3881) `Budget and retain eager mixed caches before graph capture` | infra | main | - |
| - | [#3882](https://github.com/ROCm/ATOM/pull/3882) `[gfx1250] Mxfp4 MoE: shuffle weight and scale with moe_shuffle_weight_scale for IOD-placed MoE weights` | quant,rocm | main | - |
| - | [#3883](https://github.com/ROCm/ATOM/pull/3883) `feat(eplb): swap placement policy that stops when no swap gains` |  | main | - |
| - | [#3886](https://github.com/ROCm/ATOM/pull/3886) `feat(kv): umbp_pool under tensor-parallel attention, and for MiniMax-M3` |  | main | - |
| - | [#3888](https://github.com/ROCm/ATOM/pull/3888) `[SGL ATOM] Upgrade SGLang to 0.5.23` | infra | main | - |
| - | [#3890](https://github.com/ROCm/ATOM/pull/3890) `feat(mesh): power_of_two reads vLLM /metrics load per url@rank` |  | mengqing/mesh-load-monitor | - |
| P1 | [#3893](https://github.com/ROCm/ATOM/issues/3893) `[gfx1250][FlyDSL] llvm_options restore leaves `unroll-threshold` explicitly 0 after aiter gemm_a16w16 compiles` | perf,rocm | ? | - |
| - | [#3895](https://github.com/ROCm/ATOM/pull/3895) `[Kimi-K3.1] Mono decode: K1 / K2 hand-offs` |  | main | - |
| - | [#3896](https://github.com/ROCm/ATOM/pull/3896) `Kimi-K3.1 KDA prefill: tiled/sliding conv, paged state, FlashKDA schedules, checkpoint split` |  | main | - |
| - | [#3897](https://github.com/ROCm/ATOM/pull/3897) `[MiniMax-M3] TP 1 norms write the native MXFP8 linear's input in one aiter launch (opt-in)` | quant,rocm | main | - |
| - | [#3903](https://github.com/ROCm/ATOM/pull/3903) `[MiniMax-M3.1] DSpark draft window kept as per-request state` |  | Jasen/m31-window-deps | - |
| - | [#3905](https://github.com/ROCm/ATOM/pull/3905) `[PP] Opt in to receiving stage tensors on a separate stream` |  | main | - |
| - | [#3908](https://github.com/ROCm/ATOM/pull/3908) `[3/N atomesh rust runtime] feat(mesh): msgspec EngineCore protocol, Rust EngineClient and DirectDispatcher` |  | main | - |
| - | [#3910](https://github.com/ROCm/ATOM/pull/3910) `feat(mesh): serve P/D legs from ATOM standalone's Rust frontend` |  | main | - |
| - | [#3911](https://github.com/ROCm/ATOM/pull/3911) `[4/N atomesh rust runtime] feat(engine): EngineCore and CoreManager speak msgspec, not pickle` |  | yuechguo/atomesh-direct-3N | - |
| - | [#3912](https://github.com/ROCm/ATOM/pull/3912) `[5/N atomesh rust runtime] feat(atomesh): --engine-dispatch direct, the Rust frontend straight to the EngineCo` |  | yuechguo/atomesh-engine-4N | - |
| P0 | [#3913](https://github.com/ROCm/ATOM/issues/3913) `drain_nccl_works() crashes CUDA graph capture on torch 2.15: "nccl" is now ProcessGroupNCCL2 (nccl2), which la` | bug,nvidia | ? | - |
| - | [#3918](https://github.com/ROCm/ATOM/issues/3918) `[RFC][Feature]: AtomRL Insight, full-stack RL observability and performance analysis` | perf | ? | - |
| - | [#3919](https://github.com/ROCm/ATOM/pull/3919) `feat(kv): Mooncake P/D over a shared umbp_pool, and scheduling for cross-rank prefix copies` |  | main | - |
| P1 | [#3922](https://github.com/ROCm/ATOM/pull/3922) `Perf/kda conv1d opt` | perf | main | - |
| - | [#3923](https://github.com/ROCm/ATOM/pull/3923) `[PP] Draft K3 same-host IPC transport with CPU completion messages` |  | main | - |
| - | [#3925](https://github.com/ROCm/ATOM/pull/3925) `review-pr: add N7 from ATOM#3353 — no mode-specific attributes on common engine objects` | infra | main | - |
| - | [#3929](https://github.com/ROCm/ATOM/pull/3929) ` [rollout] Requantize FP8 experts in an RL weight sync` | quant | main | - |
| - | [#3930](https://github.com/ROCm/ATOM/pull/3930) `MiniMax-M3.1: MegaMoE decode with SwiGLU-OAI, per-model BF16 combine wire, MegaMoE on every step; quant from t` | infra,quant | main | - |
| - | [#3931](https://github.com/ROCm/ATOM/pull/3931) `perf(minimax-m3): opt-in FlyDSL decode indexer on the NVFP4 index cache (ATOM_M3_DECODE_INDEX_TOPK_FLYDSL)` | perf,quant,rocm | main | - |
| - | [#3934](https://github.com/ROCm/ATOM/pull/3934) `perf(lm-head): TDM-streamed LM head for decode rows on gfx1250` | perf,rocm | main | - |
| - | [#3935](https://github.com/ROCm/ATOM/pull/3935) `[MiniMax-M3.1] gfx1250 C4 decode launches under mono/gfx1250 (tracking draft)` | rocm | main | - |
| - | [#3937](https://github.com/ROCm/ATOM/pull/3937) `[atomrl] GRPOPerf: NeMo-RL v0.8's GRPO performance cases on MI355X, running NeMo-RL's GRPO` | perf,rocm | main | - |
| - | [#3944](https://github.com/ROCm/ATOM/pull/3944) `fix(engram): mark the page-locked host shards MADV_NOHUGEPAGE` | bug | main | - |
| - | [#3946](https://github.com/ROCm/ATOM/pull/3946) `feat(mesh): UMBP share groups 1/2 — ATOM's reports and the router's events, index and monitoring` | infra | main | - |
| - | [#3949](https://github.com/ROCm/ATOM/pull/3949) `[PP][Kimi-K3] PP mailbox: stage handoff without NCCL send/recv, inside a tray (HIP IPC) and across trays (UALi` | nvidia,rocm | main | - |
| - | [#3950](https://github.com/ROCm/ATOM/pull/3950) `mono(v41, gfx950): follow in-place weight updates on the layer-kernel and hi decode paths` | infra,perf,rocm | main | - |

### rocm-systems — Merged / closed (464 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| P1 | [#7643](https://github.com/ROCm/rocm-systems/issues/7643) `[Issue]: `amdsmi` returns 0 GPU handles when `librocm_smi64.so.1` is loaded with `RTLD_GLOBAL`` |  | ? | - |
| - | [#7789](https://github.com/ROCm/rocm-systems/pull/7789) `fix(rocprofiler-sdk): Fix OMPT-init deadlock in client discovery` | bug,risk,rocm | develop | - |
| - | [#10558](https://github.com/ROCm/rocm-systems/pull/10558) `feat(ci): enable focused host-ASAN presubmit for runtime components` | infra,rocm | develop | - |
| - | [#10916](https://github.com/ROCm/rocm-systems/pull/10916) `perf(rocprofiler-sdk): kernel replay phase 2: performance optimizations` | perf,rocm | develop | - |
| - | [#11013](https://github.com/ROCm/rocm-systems/pull/11013) `ci(amdsmi): fail the wheel smoke test when the bundled library didn't load` | infra,rocm | develop | - |
| - | [#11032](https://github.com/ROCm/rocm-systems/issues/11032) `[Issue] Linux : rocr-debug-agent — 16 of 45 tests fail across HIP_ENABLE_DEFERRED_LOADING settings` | bug,infra,rocm | ? | - |
| - | [#11187](https://github.com/ROCm/rocm-systems/pull/11187) `[rccl] fix data split logic in net-ib-cast` | bug,rocm | develop | - |
| - | [#11327](https://github.com/ROCm/rocm-systems/issues/11327) `cuid: post-rename chmod TOCTOU and lock-path symlink exposure (CWE-367)` |  | ? | - |
| - | [#11328](https://github.com/ROCm/rocm-systems/issues/11328) `CI: shell=True command injection in import_subrepo_prs.py (CWE-78)` | infra | ? | - |
| - | [#11432](https://github.com/ROCm/rocm-systems/pull/11432) `fix(rocprofiler-sdk): reject --kernel-replay-beta-enabled without --replay-mode kernel` | bug,perf,rocm | develop | - |
| - | [#11450](https://github.com/ROCm/rocm-systems/pull/11450) `feat(kfdtest): [AILIKFD-876] measure P2P bandwidth over the blit engine` | perf,rocm | develop | - |
| - | [#11685](https://github.com/ROCm/rocm-systems/issues/11685) `[Issue] Nightly Linux hip tests `Unit_hipMemGetHandleForAddressRange_VM_PcieFlag` failed` | bug,infra,rocm | ? | - |
| - | [#11826](https://github.com/ROCm/rocm-systems/pull/11826) `fix(rocshmem): [cmake] reorder rocshmem-config.cmake deps for ROCm 10.0` | bug,rocm | develop | - |
| - | [#11919](https://github.com/ROCm/rocm-systems/issues/11919) `[hipfile] ais-stats shows incorrect bandwidth in multithreaded hipfile application` | perf | ? | - |
| - | [#12210](https://github.com/ROCm/rocm-systems/pull/12210) `fix(clr): enable multi-stream exeuction for child graph nodes` | bug,rocm | develop | - |
| - | [#12262](https://github.com/ROCm/rocm-systems/pull/12262) `feat(rocprofiler-systems): Allow attaching to multiple running processes` | rocm | develop | - |
| - | [#12409](https://github.com/ROCm/rocm-systems/pull/12409) `rocprofiler-sdk fix flaky MI325 memory access faults with sync barriers` | bug,rocm | develop | - |
| - | [#12495](https://github.com/ROCm/rocm-systems/issues/12495) `[Issue]: [rocprofiler-sdk] WSL: GPU agents are not enumerated when only the versioned librocdxg.so.1 is instal` |  | ? | - |
| - | [#12732](https://github.com/ROCm/rocm-systems/pull/12732) `feat(rocprofiler-sdk): report hardware pipe on kernel dispatch records` | bug,perf,rocm | develop | - |
| - | [#12777](https://github.com/ROCm/rocm-systems/issues/12777) `[Issue]: Repeated "Invalid processor info" errors during vLLM container bring-up on Power10 with AMD MI210 GPU` | rocm | ? | - |
| - | [#12850](https://github.com/ROCm/rocm-systems/pull/12850) `feat(clr): cache memory-object range lookups in hipMemcpyBatchAsync` | perf,rocm | develop | - |
| - | [#13177](https://github.com/ROCm/rocm-systems/issues/13177) `[Issue]: [rocprofiler-sdk] Signal pool exhausts KFD events, leaving AsyncEventsLoop polling at idle` |  | ? | - |
| P1 | [#13179](https://github.com/ROCm/rocm-systems/pull/13179) `fix(rocprofiler-sdk): shrink HSA signal pool batch to stop KFD event exhaustion` | bug | develop | - |
| - | [#13201](https://github.com/ROCm/rocm-systems/pull/13201) `fix(clr): allow managed vars to be searched via hipGetSymbol* APIs` | bug,rocm | develop | - |
| - | [#13243](https://github.com/ROCm/rocm-systems/pull/13243) `fix(rccl): return ncclInvalidArgument for a NULL comm in collectives that read it early` | bug,rocm | develop | - |
| - | [#13319](https://github.com/ROCm/rocm-systems/issues/13319) `rocprofiler-sdk CI: Unnecessary ROCm 7.2 install for Ubuntu images in Dockerfile.ci` | infra,rocm | ? | - |
| - | [#13323](https://github.com/ROCm/rocm-systems/pull/13323) `rocprofiler-sdk: Install and use only TheRock nightly libraries in Docker CI images` | infra,rocm | develop | - |
| - | [#13367](https://github.com/ROCm/rocm-systems/pull/13367) `feat(HipFile): Move async IO out of Hip Stream host function callbacks.` | rocm | develop | - |
| - | [#13445](https://github.com/ROCm/rocm-systems/issues/13445) `[Issue] Linux : rocprofiler-sdk failures — ATT attach-once validate and app-coordinated-shutdown-fork` | bug,infra | ? | - |
| - | [#13494](https://github.com/ROCm/rocm-systems/issues/13494) `[rccl] Build failure on POWER` | bug,infra,rocm | ? | - |
| P1 | [#13563](https://github.com/ROCm/rocm-systems/pull/13563) `perf(rccl): avoid symmetric preparation threads for ordinary collectives` | perf,rocm | develop | - |
| - | [#13576](https://github.com/ROCm/rocm-systems/pull/13576) `fix(rocprofiler-sdk): align WSL thunk loading with ROCr` | bug,rocm | develop | - |
| - | [#13588](https://github.com/ROCm/rocm-systems/pull/13588) `fix(amdsmi): Fix status messaging for TIMEOUT, MORE_DATA, & CORRUPTED_EEPROM` | bug,risk,rocm | develop | - |
| - | [#13610](https://github.com/ROCm/rocm-systems/issues/13610) `[Issue]: legacy goamdsmi fails to build and has shim crashes` | bug,infra | ? | - |
| - | [#13611](https://github.com/ROCm/rocm-systems/pull/13611) `fix(amdsmi): make the Go bindings build, link without ESMI and stop crashing` | bug,infra,rocm | develop | - |
| - | [#13850](https://github.com/ROCm/rocm-systems/pull/13850) `feat(rocr): option for TSAN compilation added` | rocm | develop | - |
| - | [#13999](https://github.com/ROCm/rocm-systems/pull/13999) `test(rccl): cover NCCL_CE_INTRA_GPU_MEMCPY_ENABLE on the CE batch path` | rocm | develop | - |
| - | [#14002](https://github.com/ROCm/rocm-systems/pull/14002) `test(rccl): pin the NIC gate on the graph search even-channel preference` | infra,rocm | develop | - |
| - | [#14005](https://github.com/ROCm/rocm-systems/pull/14005) `fix(cuid): same CUID components for every caller and container (2.1.1)` | bug,rocm | develop | - |
| - | [#14006](https://github.com/ROCm/rocm-systems/pull/14006) `fix(cuid): follow the CUID spec's Stage 1 component rules (2.2.0)` | bug,rocm | develop | - |
| - | [#14036](https://github.com/ROCm/rocm-systems/pull/14036) `test(amdsmi): cover malformed FCLK tables` | rocm | develop | - |
| - | [#14053](https://github.com/ROCm/rocm-systems/issues/14053) `[amd-smi] CLI localization support (gettext) and Russian translation` | rocm | ? | - |
| - | [#14071](https://github.com/ROCm/rocm-systems/pull/14071) `fix(rdc): give embedded RDC its own AMD SMI session` | bug,rocm | develop | - |
| - | [#14072](https://github.com/ROCm/rocm-systems/pull/14072) `fix(rdc): end policy streams with their clients and cap them in rdcd` | bug,rocm | develop | - |
| - | [#14073](https://github.com/ROCm/rocm-systems/pull/14073) `fix(rdc): harden rdcd's lock files, options and signal handler` | bug,rocm | develop | - |
| - | [#14077](https://github.com/ROCm/rocm-systems/pull/14077) `fix(rdc): define the field values RDC reads from AMD SMI` | bug,rocm | develop | - |
| - | [#14080](https://github.com/ROCm/rocm-systems/pull/14080) `fix(rdc): limit rdcd to two diagnostics and return their status` | bug,rocm | develop | - |
| - | [#14086](https://github.com/ROCm/rocm-systems/pull/14086) `fix(rdc): field names, ROCm paths, log lines, groups and rdctst's rdcd` | bug,rocm | develop | - |
| - | [#14113](https://github.com/ROCm/rocm-systems/pull/14113) `test(rccl): check the AllGather in-place flag in the tuning input` | perf,rocm | develop | - |
| - | [#14143](https://github.com/ROCm/rocm-systems/pull/14143) `fix(rccl): bound Rome model NIC search and harden topo parsers` | bug,rocm | develop | - |
| - | [#14183](https://github.com/ROCm/rocm-systems/issues/14183) `[rocprofiler-sdk] Installed pc_sampling unit tests abort: Metric file 'config.yaml' not found` |  | ? | - |
| - | [#14188](https://github.com/ROCm/rocm-systems/pull/14188) `feat(rocr): report and honour an agent's broadcast destination ceiling` | rocm | develop | - |
| - | [#14314](https://github.com/ROCm/rocm-systems/pull/14314) `rccl: install test fixtures to libdir instead of bindir` | rocm | develop | - |
| - | [#14317](https://github.com/ROCm/rocm-systems/pull/14317) `fix(rocshmem): scope SDMA peer connect to node-local ranks, not the fabric pod` | bug,rocm | develop | - |
| - | [#14353](https://github.com/ROCm/rocm-systems/pull/14353) `refactor(rocprofiler-compute): Extract ML API tracing foundations` | rocm | rocprofiler-compute-develop | - |
| - | [#14354](https://github.com/ROCm/rocm-systems/pull/14354) `[hip-tests] Remove dead compiler-output negative tests` | rocm | develop | - |
| - | [#14390](https://github.com/ROCm/rocm-systems/pull/14390) `chore(amdsmi): bump version to 27.3.0 and correct the 10.x changelog` | bug,infra,rocm | develop | - |
| - | [#14426](https://github.com/ROCm/rocm-systems/pull/14426) `test(rocprofv3): skip kernel-replay sanity counters the agent does not implement` | perf,rocm | develop | - |
| - | [#14531](https://github.com/ROCm/rocm-systems/pull/14531) `rocprofiler-systems: Parser Library configuration store - Part 2` | infra,rocm | develop | - |
| - | [#14534](https://github.com/ROCm/rocm-systems/pull/14534) `rccl/test_runner: shareable HTML reports, coverage gaps, live results for automated functional runs` | rocm | develop | - |
| - | [#14540](https://github.com/ROCm/rocm-systems/pull/14540) `fix(rccl): drain the whole device.elf for device code coverage` | bug,rocm | develop | - |
| - | [#14545](https://github.com/ROCm/rocm-systems/pull/14545) `refactor(profiler-hub): support for schema generations at configure time` | rocm | develop | - |
| - | [#14550](https://github.com/ROCm/rocm-systems/pull/14550) `rocprofiler-systems: Parser Library - add default, environment, and CLI parsers - Part 3` | infra,rocm | develop | - |
| - | [#14555](https://github.com/ROCm/rocm-systems/pull/14555) `rocprofiler-systems: Parser library - add file and preset parsers with precedence - Part 4` | infra,rocm | develop | - |
| - | [#14556](https://github.com/ROCm/rocm-systems/pull/14556) `rocprofiler-systems: Parser library - add a backend registry for dynamic choices - Part 5` | infra,rocm | develop | - |
| - | [#14558](https://github.com/ROCm/rocm-systems/pull/14558) `rocprofiler-systems: Parser library - add the public configuration API - Part 6` | infra,rocm | develop | - |
| - | [#14599](https://github.com/ROCm/rocm-systems/pull/14599) `test(rccl): add a test for gin_anvil_sdma_create with several ranks` | rocm | develop | - |
| - | [#14604](https://github.com/ROCm/rocm-systems/pull/14604) `test(rccl): add a host microtest for ncclMemoryStackAlloc zeroing` | rocm | develop | - |
| - | [#14629](https://github.com/ROCm/rocm-systems/pull/14629) `[rocjitsu][fi] Add an offline code-object mutation CLI.` | rocm | develop | - |
| - | [#14646](https://github.com/ROCm/rocm-systems/pull/14646) `refactor(rocprofiler-compute): Extract ML API tracing analysis` | rocm | users/habajpai-amd/ml-api-tracing-foundations | - |
| - | [#14669](https://github.com/ROCm/rocm-systems/pull/14669) `[hip-tests][NFC] Drop some old tests` | rocm | develop | - |
| - | [#14722](https://github.com/ROCm/rocm-systems/pull/14722) `perf(rccl): tune gfx950 2-node AllReduce, AllGather and ReduceScatter` | perf,rocm | develop | - |
| - | [#14788](https://github.com/ROCm/rocm-systems/pull/14788) `[rocjitsu] Replace instructions through the shared BI pipeline` | rocm | develop | - |
| - | [#14789](https://github.com/ROCm/rocm-systems/pull/14789) `[rocjitsu][fi] Drop complete barriers through Instrumentor.` | rocm | develop | - |
| - | [#14809](https://github.com/ROCm/rocm-systems/pull/14809) `[rocjitsu] Match MI300X rounding in low-precision MFMA` | rocm | develop | - |
| - | [#14839](https://github.com/ROCm/rocm-systems/pull/14839) `fix(rocprofiler-sdk): align fork handling with supported fork+exec use` | bug,rocm | develop | - |
| - | [#14844](https://github.com/ROCm/rocm-systems/issues/14844) `HIP 1D and 2D layered surface accessors use the layer as a mip level` | bug,rocm | ? | - |
| - | [#14845](https://github.com/ROCm/rocm-systems/issues/14845) `HIP texture-object helpers misforward overloads, channels, LOD and derivatives` | bug,rocm | ? | - |
| - | [#14849](https://github.com/ROCm/rocm-systems/pull/14849) `fix: HIP 1D and 2D layered surface coordinates` | bug,rocm | develop | - |
| - | [#14850](https://github.com/ROCm/rocm-systems/pull/14850) `fix: Correct HIP texture-object helper arguments` | bug,rocm | develop | - |
| P1 | [#14875](https://github.com/ROCm/rocm-systems/pull/14875) `perf(rccl): cap gfx942 alltoall P2P channels without slowing sendrecv` | perf,rocm | develop | - |
| - | [#14896](https://github.com/ROCm/rocm-systems/pull/14896) `feat(rccl): link all device code into one image registered once` | rocm | develop | - |
| - | [#14904](https://github.com/ROCm/rocm-systems/pull/14904) `feat(rocprofiler-systems): add self-benchmark tool` | infra,perf,rocm | develop | - |
| - | [#14906](https://github.com/ROCm/rocm-systems/pull/14906) `refactor(rocprofiler-compute): Extract ML tracing reports and selection` | rocm | users/habajpai-amd/ml-api-tracing-analysis | - |
| - | [#14936](https://github.com/ROCm/rocm-systems/issues/14936) `[rocprofiler-sdk] CI: Code Coverage • mi325 • ubuntu-22.04 job takes ~90 min: runs all tests twice in three   ` | infra,rocm | ? | - |
| - | [#14952](https://github.com/ROCm/rocm-systems/pull/14952) `fix(rocr): honor WSL/DXG AQL timestamp epoch offset in TranslateTime` | bug,rocm | develop | - |
| P1 | [#14961](https://github.com/ROCm/rocm-systems/pull/14961) `fix(rocprofiler-compute): Normalize uncached read traffic` | bug,rocm | rocprofiler-compute-develop | - |
| P1 | [#14982](https://github.com/ROCm/rocm-systems/pull/14982) `fix(rccl/gin): IB-CAST RMA backend and per-context uDMA pipelines for GIN on AINIC` | bug,rocm | develop | - |
| - | [#14988](https://github.com/ROCm/rocm-systems/pull/14988) `fix(rccl): honor MNNVL clique/UUID env overrides` | bug,rocm | develop | - |
| - | [#15020](https://github.com/ROCm/rocm-systems/pull/15020) `fix(clr): reject OpenCL launches whose work-group count exceeds the hardware limit` | bug,rocm | develop | - |
| - | [#15022](https://github.com/ROCm/rocm-systems/pull/15022) `fix(rccl): give the DDA IPC mailbox its own allocation` | bug,rocm | develop | - |
| - | [#15037](https://github.com/ROCm/rocm-systems/issues/15037) `[Feature]: Order split barriers at each wave's signal and wait` |  | ? | - |
| - | [#15039](https://github.com/ROCm/rocm-systems/issues/15039) `[Feature]: Model LDS barrier cells` |  | ? | - |
| - | [#15041](https://github.com/ROCm/rocm-systems/pull/15041) `fix(rocrtst): move rocrtst gfx-specific binaries from bin to share/lib` | bug,rocm | develop | - |
| - | [#15050](https://github.com/ROCm/rocm-systems/pull/15050) `feat(rccl): scale up allgather using GIN` | quant,rocm | develop | - |
| - | [#15052](https://github.com/ROCm/rocm-systems/pull/15052) `fix(rocDecode): Distinguish a failed VA profile probe from unsupported decode hardware` | bug,rocm | develop | - |
| - | [#15056](https://github.com/ROCm/rocm-systems/issues/15056) `[RCCL] GIN proxy: flush in the same kernel as a put times out with DWORDX4_INTRINSICS_FORCE_OFF (descriptor no` | perf,rocm | ? | - |
| - | [#15065](https://github.com/ROCm/rocm-systems/pull/15065) `rocprofiler-sdk: fix pc-sampling unit test abort error` | bug,rocm | develop | - |
| - | [#15076](https://github.com/ROCm/rocm-systems/pull/15076) `[AICOMRCCL-3540] [ci] Check out JAX tests at the installed jax's commit` | infra,rocm | develop | - |
| - | [#15080](https://github.com/ROCm/rocm-systems/pull/15080) `fix(rocprofiler-compute): Check every panel equation with format_yaml` | bug,rocm | users/xuchen-amd/analysis_config_redesign/pre_b_gfx90a_fabric_counters | - |
| - | [#15104](https://github.com/ROCm/rocm-systems/pull/15104) `refactor(rocprofiler-compute): Extract ML tracing recording` | rocm | users/habajpai-amd/ml-api-tracing-presentation | - |
| P0 | [#15117](https://github.com/ROCm/rocm-systems/pull/15117) `perf(rccl): fuse the hierarchical ReduceScatter done event` | perf,rocm | develop | - |
| - | [#15170](https://github.com/ROCm/rocm-systems/pull/15170) `rocprofiler-systems: Add `--base merge-base` selector to `clang-tidy-check`` | infra,rocm | develop | - |
| P1 | [#15181](https://github.com/ROCm/rocm-systems/pull/15181) `fix(clr): avoid locking a destroyed device VA cache during teardown` | bug,perf,rocm | develop | - |
| - | [#15186](https://github.com/ROCm/rocm-systems/pull/15186) `test(rccl): check the single-node gfx12 LL bandwidth cap in the cost model` | perf,rocm | develop | - |
| - | [#15187](https://github.com/ROCm/rocm-systems/pull/15187) `test(rccl): check LSA CTA selection keeps the legacy rule` | rocm | develop | - |
| - | [#15188](https://github.com/ROCm/rocm-systems/pull/15188) `test(rccl): check the proxy service rejects malformed Init and cross-peer ops` | rocm | develop | - |
| - | [#15190](https://github.com/ROCm/rocm-systems/pull/15190) `test(rccl): check nccl4py exposes the NCCL 2.31 communicator properties and config fields` | nvidia,rocm | develop | - |
| - | [#15197](https://github.com/ROCm/rocm-systems/pull/15197) `test(rccl): check a rejected profiler plugin is logged at ATTN` | rocm | develop | - |
| - | [#15204](https://github.com/ROCm/rocm-systems/pull/15204) `test(rccl): cover comm init with an arch-less first CPU in NCCL_TOPO_FILE` | rocm | develop | - |
| - | [#15215](https://github.com/ROCm/rocm-systems/pull/15215) `fix(rocprofiler-systems): Make GPU AMD-SMI metrics collection respect config` | bug,rocm | develop | - |
| - | [#15252](https://github.com/ROCm/rocm-systems/pull/15252) `[rocjitsu] Return execution and queue-service failures` | rocm | develop | - |
| - | [#15254](https://github.com/ROCm/rocm-systems/pull/15254) `[rocjitsu] Return startup and VM construction failures` | rocm | develop | - |
| - | [#15256](https://github.com/ROCm/rocm-systems/pull/15256) `[rocjitsu] Return PCI reset and VFIO session failures` | rocm | develop | - |
| - | [#15260](https://github.com/ROCm/rocm-systems/pull/15260) `[rocjitsu] Propagate execution and multiplexer fuzz failures` | rocm | develop | - |
| - | [#15262](https://github.com/ROCm/rocm-systems/pull/15262) `[rocjitsu] Preserve native wait cleanup without exception unwinding` | rocm | develop | - |
| - | [#15276](https://github.com/ROCm/rocm-systems/pull/15276) `fix(rocprofiler-sdk/aqlprofile): add gfx12 SQ odd-lane SPM control` | bug,rocm | develop | - |
| P1 | [#15281](https://github.com/ROCm/rocm-systems/pull/15281) `perf(rccl): use 16 KB tiles in the symmetric AllGather's 16B-aligned TDM tier` | perf,rocm | develop | - |
| - | [#15360](https://github.com/ROCm/rocm-systems/pull/15360) `feat(clr): add hipArrayGetMemoryRequirements API` | infra,rocm | develop | - |
| - | [#15406](https://github.com/ROCm/rocm-systems/pull/15406) `ci(amdsmi): update hw health check` | infra,rocm | develop | - |
| - | [#15425](https://github.com/ROCm/rocm-systems/pull/15425) ` fix(rocprofiler-sdk): search ROCm's rocm_sysdeps for libdw` | bug,rocm | develop | - |
| - | [#15441](https://github.com/ROCm/rocm-systems/pull/15441) `feat(clr): ABCE host copy path` | rocm | develop | - |
| - | [#15448](https://github.com/ROCm/rocm-systems/pull/15448) `refactor(rocprof-sys): resolve SDK domain requests via tracing_config` | rocm | develop | - |
| - | [#15461](https://github.com/ROCm/rocm-systems/pull/15461) `fix(hipfile): skip async fastpath tests if fastpath unavailable` | bug,rocm | develop | - |
| - | [#15462](https://github.com/ROCm/rocm-systems/pull/15462) `fix(rccl): count every RCCL GPU allocation in the per-device allocTracker` | bug,rocm | develop | - |
| - | [#15464](https://github.com/ROCm/rocm-systems/pull/15464) `[RCCL][TUNING] Tune and Optimize hierarchical LSA AllGather` | perf,rocm | develop | - |
| - | [#15465](https://github.com/ROCm/rocm-systems/pull/15465) `fix(rocr): never cache a queueless blit from a copy-status query (ROCM-33639)` | bug,perf,rocm | develop | - |
| - | [#15468](https://github.com/ROCm/rocm-systems/pull/15468) `test(rccl): check the typed ReduceCopy thunks in librccl_device.bc` | rocm | develop | - |
| - | [#15531](https://github.com/ROCm/rocm-systems/pull/15531) `[rocjitsu] Add execution plugin code owner` | rocm | develop | - |
| - | [#15532](https://github.com/ROCm/rocm-systems/pull/15532) `ci(rocprofiler-compute): Add Navi4 gfx120X CI runners` | infra,rocm | develop | - |
| - | [#15550](https://github.com/ROCm/rocm-systems/pull/15550) `ci(hrr): install the CPU-only HRR tests as a relocatable ctest tree` | infra,rocm | develop | - |
| P1 | [#15555](https://github.com/ROCm/rocm-systems/pull/15555) `fix(rccl): report cost-model time from ncclGroupSimulateEnd` | bug,rocm | develop | - |
| - | [#15562](https://github.com/ROCm/rocm-systems/pull/15562) `[rocjitsu] Migrate CDNA FP32 and FP64 arithmetic` | rocm | develop | - |
| - | [#15566](https://github.com/ROCm/rocm-systems/pull/15566) `[rocjitsu] Migrate CDNA math and division arithmetic` | rocm | develop | - |
| - | [#15568](https://github.com/ROCm/rocm-systems/pull/15568) `[rocjitsu] Migrate gfx1250 dual arithmetic` | rocm | develop | - |
| - | [#15596](https://github.com/ROCm/rocm-systems/pull/15596) `[rocjitsu] Prevent rejected memory accesses from hanging the host` | bug,rocm | develop | - |
| - | [#15599](https://github.com/ROCm/rocm-systems/pull/15599) `fix(rocprofiler-systems): validate transferBench link metrics per GPU` | bug,perf,rocm | develop | - |
| - | [#15611](https://github.com/ROCm/rocm-systems/pull/15611) `[internal-env] rccl(feat): broadcast DDA LL128 two shot` | rocm | develop | - |
| - | [#15613](https://github.com/ROCm/rocm-systems/pull/15613) `fix(rocprofiler-SDK): fix rocpd summary markers, adding rank and filename legend` | bug,rocm | develop | - |
| - | [#15647](https://github.com/ROCm/rocm-systems/pull/15647) `feat(rccl): Add hierarchical RS (scale-up) for gfx1250 partition mode` | quant,rocm | develop | - |
| - | [#15653](https://github.com/ROCm/rocm-systems/issues/15653) `[Issue] Linux gfx90a nightly: rocprofiler-sdk `rocprofv3-avail-cli-test` fails` | infra | ? | - |
| - | [#15674](https://github.com/ROCm/rocm-systems/pull/15674) `fix(rocprof-sys): exit without NULL deref when causal perf backend fails to open` | bug,perf,rocm | develop | - |
| - | [#15687](https://github.com/ROCm/rocm-systems/pull/15687) `Integrate profiler-hub from develop-optiq` | rocm | develop | - |
| - | [#15698](https://github.com/ROCm/rocm-systems/pull/15698) `ci(amdsmi): add a UBSan leg to the ASAN GPU job` | infra,rocm | develop | - |
| - | [#15731](https://github.com/ROCm/rocm-systems/pull/15731) `[hipFile] Enable fallback on ENOTTY when KFD does not have the AIS ioctl` | rocm | develop | - |
| - | [#15739](https://github.com/ROCm/rocm-systems/pull/15739) `[rocjitsu][consan] Extend barrier-loop analysis to all native LDS targets` | rocm | develop | - |
| - | [#15742](https://github.com/ROCm/rocm-systems/pull/15742) `ci(rccl): manual MADEngine RCCL history sweep across releases` | infra,rocm | develop | - |
| - | [#15758](https://github.com/ROCm/rocm-systems/pull/15758) `fix(clr): avoid queue-state updates during graph packet capture` | bug,rocm | develop | - |
| - | [#15759](https://github.com/ROCm/rocm-systems/pull/15759) `fix(rocprofiler-compute): Use SQ_WAVE_CYCLES for the gfx1201 wave occupancy and life` | bug,rocm | rocprofiler-compute-develop | - |
| P0 | [#15760](https://github.com/ROCm/rocm-systems/pull/15760) `fix(rccl): clear the HIP last error after expected-failure probes` | bug,rocm | develop | - |
| - | [#15767](https://github.com/ROCm/rocm-systems/pull/15767) `fix(rccl): make GIN proxy GFD stores CPU-visible with DWORDX4 fallback` | bug,rocm | develop | - |
| - | [#15782](https://github.com/ROCm/rocm-systems/pull/15782) `refactor(rocprofiler-compute): Find roofline ceilings through the validator's member arch lookup` | perf,rocm | rocprofiler-compute-develop | - |
| - | [#15783](https://github.com/ROCm/rocm-systems/pull/15783) `refactor(rocprofiler-compute): Derive the CLI table style in code` | rocm | rocprofiler-compute-develop | - |
| - | [#15809](https://github.com/ROCm/rocm-systems/pull/15809) `fix(rccl): gfx1250 AllToAll DDA LL bank layout, SPX DDA ceilings and in-place Direct fallback` | bug,rocm | develop | - |
| - | [#15817](https://github.com/ROCm/rocm-systems/pull/15817) `perf(rccl): tune gfx1250 SPX AllReduce DDA block widths and caps and the ReduceScatter Ring LL128 range for 1–` | perf,rocm | develop | - |
| - | [#15821](https://github.com/ROCm/rocm-systems/pull/15821) `[hipFile] Disable fastpath backend on ENOTTY` | rocm | develop | - |
| - | [#15831](https://github.com/ROCm/rocm-systems/pull/15831) `[AICOMRCCL-3638] [ci] Report framework test setup failures` | infra,rocm | develop | - |
| - | [#15838](https://github.com/ROCm/rocm-systems/pull/15838) `feat(rocshmem): Anvil SDMA queues for remote-host peers, spread local queues by load` | rocm | develop | - |
| P0 | [#15844](https://github.com/ROCm/rocm-systems/pull/15844) `fix(rccl): DDA RS IPC regression fix` | bug,rocm | develop | - |
| - | [#15846](https://github.com/ROCm/rocm-systems/pull/15846) `fix(rocprofiler-compute): Correct reviewed metric library descriptions` | bug,rocm | rocprofiler-compute-develop | - |
| P0 | [#15852](https://github.com/ROCm/rocm-systems/issues/15852) `[Issue]: hipFree spins forever in sched_yield with the GPU idle in about 1% of fresh processes on MI355X (gfx9` | rocm | ? | - |
| - | [#15866](https://github.com/ROCm/rocm-systems/pull/15866) `style(rocprofiler-compute): Apply description style to metric library` | rocm | users/xuchen-amd/analysis_config_redesign/pre_b_metric_descriptions | - |
| - | [#15867](https://github.com/ROCm/rocm-systems/pull/15867) `fix(rocprofiler-compute): Read gfx90a fabric writes from TCC_EA counters` | bug,rocm | users/xuchen-amd/analysis_config_redesign/pre_b_analysis_configs_cleanup | - |
| - | [#15875](https://github.com/ROCm/rocm-systems/pull/15875) `refactor(rocprofiler-compute): Move pipeline table, drop unused loader` | rocm | rocprofiler-compute-develop | - |
| - | [#15900](https://github.com/ROCm/rocm-systems/pull/15900) `fix(rocprofiler-systems): Guard shared grow_functors registry with a spin lock` | bug,rocm | develop | - |
| - | [#15902](https://github.com/ROCm/rocm-systems/pull/15902) `[rocjitsu][fi] Separate source facts from Drop qualification` | rocm | develop | - |
| - | [#15907](https://github.com/ROCm/rocm-systems/pull/15907) `[rocjitsu][fi] Add LDS address fault injection` | rocm | develop | - |
| - | [#15917](https://github.com/ROCm/rocm-systems/pull/15917) `[rocjitsu][fi] Extend LDS address profiles across scalar widths and two-address forms` | rocm | develop | - |
| - | [#15919](https://github.com/ROCm/rocm-systems/pull/15919) `[rocjitsu][fi] Add concrete subword and transpose LDS address profiles` | rocm | develop | - |
| - | [#15928](https://github.com/ROCm/rocm-systems/pull/15928) `[rocjitsu][bi] Expose complete kernel ownership for source instructions` | perf,rocm | develop | - |
| P1 | [#15940](https://github.com/ROCm/rocm-systems/pull/15940) `perf(clr): lock hipHostRegister memory to every GPU in one call` | perf,rocm | develop | - |
| - | [#15946](https://github.com/ROCm/rocm-systems/pull/15946) `fix(hipfile): Correct bandwidth reporting for multithreaded IO.` | bug,perf,rocm | develop | - |
| - | [#15953](https://github.com/ROCm/rocm-systems/pull/15953) `feat(rocprofiler-systems): rocsys uses new arg parser library` | infra,rocm | develop | - |
| - | [#15961](https://github.com/ROCm/rocm-systems/pull/15961) `feat(rocr): add env var to make CPU access to device memory fault` | risk,rocm | develop | - |
| - | [#15975](https://github.com/ROCm/rocm-systems/pull/15975) `[rocjitsu] Assume the default host FP environment everywhere` | rocm | develop | - |
| - | [#15980](https://github.com/ROCm/rocm-systems/pull/15980) `perf(rccl): DDA allreduce LL128 SPX scaling` | perf,rocm | develop | - |
| - | [#15988](https://github.com/ROCm/rocm-systems/pull/15988) `fix(hipfile): Stop exporting C++20 as a usage requirement` | bug,infra,rocm | develop | - |
| - | [#15990](https://github.com/ROCm/rocm-systems/pull/15990) `[rocjitsu][fi] Admit LDS sites with complete execution ownership` | rocm | develop | - |
| - | [#15992](https://github.com/ROCm/rocm-systems/pull/15992) `[rocjitsu] Enable DS address field replacement on gfx1100 and gfx1251` | rocm | develop | - |
| - | [#15993](https://github.com/ROCm/rocm-systems/pull/15993) `[rocjitsu][fi] Support LDS address faults on gfx1100 and gfx1251` | rocm | develop | - |
| - | [#16002](https://github.com/ROCm/rocm-systems/pull/16002) `[rocjitsu] Read RDNA4 SHADER_CYCLES_LO/HI from the CU cycle counter` | rocm | develop | - |
| - | [#16010](https://github.com/ROCm/rocm-systems/pull/16010) `fix(amdsmi): remove undefined behavior in IO link and boot decode` | bug,rocm | develop | - |
| - | [#16020](https://github.com/ROCm/rocm-systems/pull/16020) `[rocjitsu] Order split barriers at each wave's signal and wait on gfx1250 for `race_detector`` | rocm | develop | - |
| P0 | [#16021](https://github.com/ROCm/rocm-systems/pull/16021) `fix(rccl): keep DDA under NCCL_LAUNCH_ORDER_IMPLICIT=1` | bug,rocm | develop | - |
| - | [#16026](https://github.com/ROCm/rocm-systems/pull/16026) `test(rocrtst): Cover VMM pointer-info base for an interior address` | rocm | develop | - |
| - | [#16028](https://github.com/ROCm/rocm-systems/pull/16028) `docs(amdsmi): help the review agents catch silent drops and weak tests` | risk,rocm | develop | - |
| - | [#16029](https://github.com/ROCm/rocm-systems/pull/16029) `fix(rocprofiler-sdk): accept compatible KFD profiler ABI 7` | bug,rocm | develop | - |
| - | [#16034](https://github.com/ROCm/rocm-systems/pull/16034) `fix(hip-tests): remove CMAKE_HIP_ARCHITECTURES OFF from sample 12` | bug,rocm | develop | - |
| - | [#16041](https://github.com/ROCm/rocm-systems/pull/16041) `fix(rocprofiler-sdk): enable COPY_DATA remote mode in gfx12 cmd builder` | bug,rocm | develop | - |
| - | [#16044](https://github.com/ROCm/rocm-systems/pull/16044) `fix(amdsmi): account for WSL environment in nic_shutdown_test` | bug,rocm | develop | - |
| P1 | [#16045](https://github.com/ROCm/rocm-systems/pull/16045) `fix(rocr): Return when AQL ring allocation fails` | bug,rocm | develop | - |
| - | [#16046](https://github.com/ROCm/rocm-systems/pull/16046) `[rocjitsu] Migrate older dot products to rj-arith` | rocm | develop | - |
| - | [#16047](https://github.com/ROCm/rocm-systems/pull/16047) `[rocjitsu] Migrate older carry and multiword arithmetic to rj-arith` | rocm | develop | - |
| - | [#16048](https://github.com/ROCm/rocm-systems/pull/16048) `[rocjitsu] Migrate older floating-point classification to rj-arith` | rocm | develop | - |
| - | [#16051](https://github.com/ROCm/rocm-systems/pull/16051) `[rocjitsu] Migrate older FP32 and FP64 conversions to rj-arith` | rocm | develop | - |
| - | [#16052](https://github.com/ROCm/rocm-systems/pull/16052) `[rocjitsu] Migrate older word integer arithmetic to rj-arith` | rocm | develop | - |
| - | [#16053](https://github.com/ROCm/rocm-systems/pull/16053) `[rocjitsu] Migrate older packed integer arithmetic to rj-arith` | rocm | develop | - |
| - | [#16056](https://github.com/ROCm/rocm-systems/pull/16056) `fix(hip-tests)(samples): Fix the failure in cookbook sample12` | bug,rocm | develop | - |
| - | [#16061](https://github.com/ROCm/rocm-systems/pull/16061) `Bump `rocjitsu-test-corpus` pin to include gfx1250 `async-store` and `counter-capacity` tests` | infra,rocm | develop | - |
| - | [#16070](https://github.com/ROCm/rocm-systems/pull/16070) `fix(rocprofiler-sdk): restore dispatch ATT capture on reattach` | bug,rocm | develop | - |
| - | [#16073](https://github.com/ROCm/rocm-systems/pull/16073) `fix(rccl): do not penalize gfx1250 FP8 ring below the DDA LL128 ceiling` | bug,quant,rocm | develop | - |
| - | [#16078](https://github.com/ROCm/rocm-systems/pull/16078) `test: Attach YAML tags to hip-tests declared with TEST_CASE` | rocm | develop | - |
| - | [#16081](https://github.com/ROCm/rocm-systems/pull/16081) `fix(rocprofiler-sdk/aqlprofile): report copy failures and free buffers when packet creation fails` | bug,rocm | develop | - |
| - | [#16083](https://github.com/ROCm/rocm-systems/pull/16083) `fix(rocprofiler-compute): Divide gfx1250 busy metrics by XCD count` | bug,rocm | rocprofiler-compute-develop | - |
| - | [#16090](https://github.com/ROCm/rocm-systems/pull/16090) `fix(rocprofiler-sdk): namespace aqlprofile DEBUG_TRACE macro, fix bro…` | bug,rocm | develop | - |
| - | [#16093](https://github.com/ROCm/rocm-systems/pull/16093) `[rocjitsu][bi] Plan instrumentation independently for disjoint entries` | rocm | develop | - |
| - | [#16107](https://github.com/ROCm/rocm-systems/pull/16107) `docs(hipfile): State the examples' CMake minimum in their README` | rocm | develop | - |
| - | [#16111](https://github.com/ROCm/rocm-systems/pull/16111) `fix(rccl): set correct UALoE bw for graph search` | bug,rocm | develop | - |
| - | [#16115](https://github.com/ROCm/rocm-systems/pull/16115) `fix(clr) - Reject COV4 and earlier code objects on ext_dispatch_packet devices` | bug,rocm | develop | - |
| P1 | [#16119](https://github.com/ROCm/rocm-systems/pull/16119) `feat(rccl): enable contrib/nccl_m2n with ROCm support` | rocm | develop | - |
| - | [#16120](https://github.com/ROCm/rocm-systems/pull/16120) `[rocjitsu][consan] Add owning image facts for selected and native entries` | rocm | develop | - |
| - | [#16121](https://github.com/ROCm/rocm-systems/pull/16121) `ci(hipfile): Add a CI job that checks the IWYU build still works` | infra,rocm | develop | - |
| - | [#16128](https://github.com/ROCm/rocm-systems/pull/16128) `fix(rocprofiler-compute): Register the Radeon AI PRO R9700 chip id on gfx1201` | bug,rocm | develop | - |
| - | [#16133](https://github.com/ROCm/rocm-systems/pull/16133) `perf(rccl): narrow the -R 0 vs -R 1 gap with single-read multi-destination TDM copies in reduceCopyTdm` | perf,rocm | develop | - |
| - | [#16135](https://github.com/ROCm/rocm-systems/pull/16135) `refactor(rocr): Widen the compute microcode version to 16 bits` | rocm | develop | - |
| - | [#16139](https://github.com/ROCm/rocm-systems/pull/16139) `[rocjitsu] Run Azure fuzzing with a fixed TSan address layout` | rocm | develop | - |
| - | [#16147](https://github.com/ROCm/rocm-systems/pull/16147) `fix(rocdecode): Unify RocVideoDecoder plane copies and fix luma overrun` | bug,rocm | develop | - |
| - | [#16148](https://github.com/ROCm/rocm-systems/pull/16148) `[Feature] Model lds barrier cells for `race_detector`` | rocm | develop | - |
| - | [#16157](https://github.com/ROCm/rocm-systems/pull/16157) `fix(rocdecode): fix copied-mode frame store on decoder reconfigure` | bug,rocm | develop | - |
| - | [#16160](https://github.com/ROCm/rocm-systems/pull/16160) `[rocjitsu] Back RDNA3/RDNA4 HW_ID2 ME_ID/STATE_ID and RDNA4 GPR_ALLOC` | rocm | develop | - |
| - | [#16161](https://github.com/ROCm/rocm-systems/pull/16161) `[rocjitsu] Report STATUS.IDLE clear to the wave reading its own STATUS` | rocm | develop | - |
| - | [#16163](https://github.com/ROCm/rocm-systems/issues/16163) `rocjitsu interposer forwards a null pointer for OFD fcntl commands (EFAULT)` |  | ? | - |
| - | [#16164](https://github.com/ROCm/rocm-systems/pull/16164) `fix(rocjitsu): pass the lock pointer for OFD fcntl commands in the interposer` | bug | develop | - |
| - | [#16177](https://github.com/ROCm/rocm-systems/pull/16177) `fix(rocshmem): fabric probe fails in TheRock builds` | bug,rocm | develop | - |
| - | [#16180](https://github.com/ROCm/rocm-systems/pull/16180) `build(hipfile): Harden the C++ standard library with safe buffers` | infra,rocm | develop | - |
| - | [#16181](https://github.com/ROCm/rocm-systems/pull/16181) `test(rocdecode): Add --mem_type option to conformance and samples scripts` | rocm | develop | - |
| - | [#16183](https://github.com/ROCm/rocm-systems/pull/16183) `fix(rocprofiler-compute): Speed up pass packing and per-pass analyze` | bug,perf | develop | - |
| - | [#16187](https://github.com/ROCm/rocm-systems/pull/16187) `[rocjitsu] Check VGPR ownership and return links at callable probes.` | rocm | develop | - |
| - | [#16192](https://github.com/ROCm/rocm-systems/pull/16192) `CODEOWNERS: add libhsakmt virtio owners` | rocm | develop | - |
| - | [#16193](https://github.com/ROCm/rocm-systems/pull/16193) `[rocjitsu][ci] Reduce benchmark CI setup overhead` | infra,perf,rocm | develop | - |
| P1 | [#16195](https://github.com/ROCm/rocm-systems/pull/16195) `fix(rccl): cap gfx942 P2P batch fusion at 1 MiB per peer when threshold unset` | bug,perf,rocm | develop | - |
| - | [#16196](https://github.com/ROCm/rocm-systems/pull/16196) `Users/neon60/hip docs fix` | bug,rocm | develop | - |
| - | [#16203](https://github.com/ROCm/rocm-systems/pull/16203) `fix(rocprofiler-systems): Keep SDK client registered on detach` | bug,rocm | develop | - |
| - | [#16204](https://github.com/ROCm/rocm-systems/pull/16204) `feat(RCCL): widen tuning masks to 128 bits` | perf,rocm | develop | - |
| - | [#16206](https://github.com/ROCm/rocm-systems/pull/16206) `rocprofiler-sdk code coverage: run each test only once` | rocm | develop | - |
| P1 | [#16207](https://github.com/ROCm/rocm-systems/pull/16207) `perf(clr): size the BatchCopyOp vectors up front in hipMemcpyBatchAsync` | perf,rocm | develop | - |
| P1 | [#16209](https://github.com/ROCm/rocm-systems/pull/16209) `fix(clr): keep the prior signal from being rearmed during a batch copy` | bug,rocm | develop | - |
| P1 | [#16210](https://github.com/ROCm/rocm-systems/pull/16210) `fix(rccl): post the GDR flush scratchpad write inline` | bug,rocm | develop | - |
| - | [#16211](https://github.com/ROCm/rocm-systems/pull/16211) `perf(rccl): gfx1250 Ring Simple store-free step barriers and buffer stores` | perf,rocm | develop | - |
| - | [#16219](https://github.com/ROCm/rocm-systems/pull/16219) `feat(amdsmi): add driver info v2 API with amdgpu build and package` | infra,rocm | develop | - |
| - | [#16224](https://github.com/ROCm/rocm-systems/pull/16224) `fix(rocr): report the missing trap handler at queue creation` | bug,rocm | develop | - |
| - | [#16226](https://github.com/ROCm/rocm-systems/pull/16226) `test(rccl): split enqueue-test.cc into globbed per-area files` | infra,rocm | develop | - |
| - | [#16228](https://github.com/ROCm/rocm-systems/pull/16228) `[rocjitsu] Accept bit-exact semantics for RDNA FP64, FRACT, FREXP_EXP, conversions, PACK and VINTERP` | rocm | develop | - |
| - | [#16229](https://github.com/ROCm/rocm-systems/pull/16229) `[rocjitsu] Carry the RDNA hardware rules on the bit-exact path for F16 ADD/SUB/SUBREV/MUL, MULLIT and V_S_EXP/` | rocm | develop | - |
| - | [#16230](https://github.com/ROCm/rocm-systems/pull/16230) `[rocjitsu] Accept RDNA3 output modifiers on V_DIV_SCALE, V_DIV_FMAS and V_DIV_FIXUP_F16 in bit-exact mode` | rocm | develop | - |
| - | [#16231](https://github.com/ROCm/rocm-systems/pull/16231) `[rocjitsu] Share one hardware-fitted FP status rule for MUL, scalar FP and FP16 FMA` | rocm | develop | - |
| - | [#16232](https://github.com/ROCm/rocm-systems/pull/16232) `[Feature] `Plugin Hooks` for Order split barriers at each wave's signal and wait on gfx1250 for `race_detector` | rocm | develop | - |
| - | [#16238](https://github.com/ROCm/rocm-systems/pull/16238) `fix(rocprofiler-compute): Fix the gfx90a L2 Cache BW peak` | bug,perf,rocm | rocprofiler-compute-develop | - |
| - | [#16239](https://github.com/ROCm/rocm-systems/pull/16239) `fix(rocprofiler-compute): Round memory chart values once` | bug,rocm | rocprofiler-compute-develop | - |
| - | [#16240](https://github.com/ROCm/rocm-systems/pull/16240) `fix(rocprofiler-compute): Align the memory chart compute box with other panels` | bug,rocm | rocprofiler-compute-develop | - |
| - | [#16242](https://github.com/ROCm/rocm-systems/issues/16242) `[rocprofiler-sdk] Code Coverage job: counter-tests hit the 45 s ctest timeout in 40+ failed jobs (sync_counter` |  | ? | - |
| - | [#16247](https://github.com/ROCm/rocm-systems/pull/16247) `doc(hip): Update doxygen in event and stream related APIs` | rocm | develop | - |
| P0 | [#16248](https://github.com/ROCm/rocm-systems/pull/16248) `revert(rocr): AsyncEventsLoop PollSentinel` | rocm | develop | - |
| - | [#16249](https://github.com/ROCm/rocm-systems/pull/16249) `rocprofiler-sdk: increase counter-tests timeout to 60 sec, test timeouts often with 45 sec limit ` | rocm | develop | - |
| - | [#16254](https://github.com/ROCm/rocm-systems/pull/16254) `test(rocdecode): run validate conformance in other output memory types` | rocm | develop | - |
| - | [#16264](https://github.com/ROCm/rocm-systems/pull/16264) `fix(rccl): match the WarpSpeed channel doubling to the halving condition` | bug,perf,rocm | develop | - |
| - | [#16266](https://github.com/ROCm/rocm-systems/pull/16266) `feat(hsakmt): Add GFX13 support to libhsakmt and KFDTests` | rocm | develop | - |
| - | [#16275](https://github.com/ROCm/rocm-systems/pull/16275) `docs(hipFile): Cherry-picked p2pdma support and Frameworks and applications using hipFile changes to docs/10.2` | bug,rocm | docs/10.2.0 | - |
| - | [#16278](https://github.com/ROCm/rocm-systems/pull/16278) `Update amdgpu-windows-interop wkmi: 38931aba61633e1076e5a557e57c7d39cd4c957c` | rocm | develop | - |
| - | [#16284](https://github.com/ROCm/rocm-systems/pull/16284) `[rocjitsu] Use published Vulkan CTS artifacts in CI` | infra,rocm | develop | - |
| - | [#16288](https://github.com/ROCm/rocm-systems/pull/16288) `fix(rocdxg): use ASCII hyphen in runtime diagnostic messages` | bug,rocm | develop | - |
| - | [#16292](https://github.com/ROCm/rocm-systems/pull/16292) `[hipfile] Add CI leg running system tests on ext4 partition on NVMeoF.` | infra,rocm | develop | - |
| - | [#16293](https://github.com/ROCm/rocm-systems/pull/16293) `fix(rocddi) Get ROCr tests to pass.` | bug,rocm | develop | - |
| - | [#16303](https://github.com/ROCm/rocm-systems/pull/16303) `test(hip-tests): check that HIP init creates no hardware queue` | rocm | develop | - |
| - | [#16305](https://github.com/ROCm/rocm-systems/pull/16305) `fix(rocprofiler-sdk/aqlprofile): fix gfx9 thread trace idle wait and ATT error handling` | bug,rocm | develop | - |
| - | [#16306](https://github.com/ROCm/rocm-systems/pull/16306) `Update TheRock reference to (990742a)` |  | develop | - |
| - | [#16307](https://github.com/ROCm/rocm-systems/pull/16307) `[rocjitsu] Isolate image address helpers from instruction encoding` | rocm | develop | - |
| - | [#16308](https://github.com/ROCm/rocm-systems/pull/16308) `fix(rocdecode): flush pending AV1 frames before a reconfigure` | bug,rocm | develop | - |
| - | [#16309](https://github.com/ROCm/rocm-systems/pull/16309) `[rocjitsu] Narrow arithmetic includes in simulator execution code` | rocm | develop | - |
| - | [#16310](https://github.com/ROCm/rocm-systems/pull/16310) `Use default build parallelism for rocjitsu embedding CI` | infra,rocm | develop | - |
| - | [#16313](https://github.com/ROCm/rocm-systems/pull/16313) `ci(hipfile): Test ROCm 10.2.0 and nightly, drop the NVIDIA CI` | infra,nvidia,rocm | develop | - |
| - | [#16324](https://github.com/ROCm/rocm-systems/pull/16324) `chore(hipfile): Remove docs reviewers as CODEOWNERS of CHANGELOG.md` | bug,rocm | develop | - |
| - | [#16325](https://github.com/ROCm/rocm-systems/pull/16325) `docs(hipfile): Fix stale mutex names in FileMap and BufferMap comments` | bug,rocm | develop | - |
| - | [#16327](https://github.com/ROCm/rocm-systems/pull/16327) `fix(rocdbapi): fix kmd_driver_t::enable-debug rollback` | bug,rocm | develop | - |
| - | [#16337](https://github.com/ROCm/rocm-systems/pull/16337) `ci(rccl): use uv binary bootstrap and shared scratch for Crusoe CoCo runners` | infra,rocm | develop | - |
| - | [#16338](https://github.com/ROCm/rocm-systems/pull/16338) `test(rccl): update DDA fabric eligibility tests for gfx1250 thresholds` | rocm | develop | - |
| - | [#16339](https://github.com/ROCm/rocm-systems/pull/16339) `fix(hipfile): Remove a redundant cast flagged by clang-tidy` | bug,rocm | develop | - |
| - | [#16340](https://github.com/ROCm/rocm-systems/pull/16340) `[rocjitsu] Migrate older graphics arithmetic` | rocm | develop | - |
| - | [#16341](https://github.com/ROCm/rocm-systems/pull/16341) `[rocjitsu] Complete scalar 32-bit integer migration` | rocm | develop | - |
| - | [#16342](https://github.com/ROCm/rocm-systems/pull/16342) `[rocjitsu] Migrate gfx1150 scalar floating-point arithmetic` | rocm | develop | - |
| - | [#16344](https://github.com/ROCm/rocm-systems/pull/16344) `[rocjitsu] Migrate gfx1150 floating-point comparisons` | rocm | develop | - |
| - | [#16345](https://github.com/ROCm/rocm-systems/pull/16345) `[rocjitsu] Complete FP16 rounding and decomposition` | rocm | develop | - |
| - | [#16346](https://github.com/ROCm/rocm-systems/pull/16346) `[rocjitsu] Complete scalar and packed 64-bit integer arithmetic` | rocm | develop | - |
| - | [#16347](https://github.com/ROCm/rocm-systems/pull/16347) `[rocjitsu] Extend 32-bit integer comparisons` | rocm | develop | - |
| - | [#16350](https://github.com/ROCm/rocm-systems/pull/16350) `[rocjitsu] Migrate older normalized conversions and packing` | rocm | develop | - |
| - | [#16351](https://github.com/ROCm/rocm-systems/pull/16351) `ci(hipfile): Add a placeholder pre-commit check for the PR bot` | infra,rocm | develop | - |
| - | [#16353](https://github.com/ROCm/rocm-systems/pull/16353) `[rocDecode][rocJPEG] Treat an empty AMDGPU_TARGETS/GPU_ARCHS as unset` | rocm | develop | - |
| - | [#16359](https://github.com/ROCm/rocm-systems/pull/16359) `doc(rocSHMEM): replace conduit with backend across the library, #AIROCSHMEM-583` | rocm | develop | - |
| - | [#16364](https://github.com/ROCm/rocm-systems/pull/16364) `build(rocjitsu): Drop the upstreamed libvfio-user BAR patch` | infra,rocm | develop | - |
| - | [#16367](https://github.com/ROCm/rocm-systems/pull/16367) `AICOMRCCL-3704 ci(rccl): run the coco harness from the 1.5.x release branch` | infra,rocm | develop | - |
| - | [#16368](https://github.com/ROCm/rocm-systems/pull/16368) `style(rocjitsu) Normalize naming in docs` | rocm | develop | - |
| - | [#16371](https://github.com/ROCm/rocm-systems/issues/16371) `[rocjitsu] gfx1251: support status and FP64 WMMA completeness` | rocm | ? | - |
| - | [#16373](https://github.com/ROCm/rocm-systems/pull/16373) `test(rocprofiler-compute): Drop internal checks from ML tracing report tests` |  | users/habajpai-amd/ml-api-tracing-presentation | - |
| - | [#16376](https://github.com/ROCm/rocm-systems/pull/16376) `refactor(rocjitsu) Unify code API selection around concrete targets` | perf,rocm | develop | - |
| - | [#16377](https://github.com/ROCm/rocm-systems/pull/16377) `fix(rocprofiler-sdk): busy and finish pending per shader engine` | bug,rocm | develop | - |
| - | [#16380](https://github.com/ROCm/rocm-systems/pull/16380) `refactor(rocjitsu) Remove public B0-to-A0 translation API` | rocm | develop | - |
| - | [#16383](https://github.com/ROCm/rocm-systems/pull/16383) `refactor(rocjitsu) Remove unused instruction flags API` | rocm | develop | - |
| - | [#16385](https://github.com/ROCm/rocm-systems/pull/16385) `refactor(rocjitsu) Group code API declarations by type` | rocm | develop | - |
| P1 | [#16391](https://github.com/ROCm/rocm-systems/pull/16391) `fix(rocprofiler-sdk): avoid dl_load_lock in the code object load callback` | bug,rocm | develop | - |
| - | [#16392](https://github.com/ROCm/rocm-systems/pull/16392) `perf(rocr): Clear only recycled system fragments` | perf,rocm | develop | - |
| P0 | [#16393](https://github.com/ROCm/rocm-systems/pull/16393) `fix(clr): keep SDMA copies on host-memory signals and skip waits a synchronize already completed` | bug,rocm | develop | - |
| - | [#16394](https://github.com/ROCm/rocm-systems/pull/16394) `perf(rocr): read an SDMA copy's completion signal once per submission` | perf,rocm | develop | - |
| P1 | [#16395](https://github.com/ROCm/rocm-systems/pull/16395) `perf(clr,hip-tests): one-dispatch rect fill and unaligned rect copy blit kernels` | perf,rocm | develop | - |
| - | [#16396](https://github.com/ROCm/rocm-systems/pull/16396) `fix(rocddi) Get HIP tests passing` | bug,rocm | develop | - |
| - | [#16398](https://github.com/ROCm/rocm-systems/pull/16398) `[rocjitsu] Honor the system temporary directory in tests` | rocm | develop | - |
| - | [#16400](https://github.com/ROCm/rocm-systems/pull/16400) `[rocjitsu] Stabilize daemon VMM and RCCL tests` | rocm | develop | - |
| - | [#16401](https://github.com/ROCm/rocm-systems/pull/16401) `fix(rocddi) native qualification fixes` | bug | develop | - |
| - | [#16405](https://github.com/ROCm/rocm-systems/pull/16405) `[rocjitsu] Preserve transaction atomicity across shared memory aliases` | perf,rocm | develop | - |
| - | [#16408](https://github.com/ROCm/rocm-systems/pull/16408) `Fix(rocprofiler-sdk): check all matching arch code objects in ATT memory validation` | bug,rocm | develop | - |
| - | [#16409](https://github.com/ROCm/rocm-systems/pull/16409) `[rocjitsu] Decode gfx1250 narrowing scales as E8M0` | quant,rocm | develop | - |
| - | [#16458](https://github.com/ROCm/rocm-systems/pull/16458) `[rocjitsu] Compress private symbols in the installed release library` | infra,rocm | develop | - |
| - | [#16460](https://github.com/ROCm/rocm-systems/pull/16460) `[rocjitsu] Speed up dense and sparse RDNA WMMA on x86` | perf,rocm | develop | - |
| - | [#16467](https://github.com/ROCm/rocm-systems/pull/16467) `[rocjitsu] Vectorize mixed-format matrix operand decoding on x86` | perf,rocm | develop | - |
| - | [#16469](https://github.com/ROCm/rocm-systems/pull/16469) `[rocjitsu] Exercise CPU backends in the execution fuzzer` | rocm | develop | - |
| - | [#16470](https://github.com/ROCm/rocm-systems/pull/16470) `[rocjitsu] Speed up slower x86 arithmetic backends` | perf,rocm | develop | - |
| - | [#16471](https://github.com/ROCm/rocm-systems/pull/16471) `[rocjitsu] Reallocate inactive CDNA MMA helpers to CU dispatch` | perf,rocm | develop | - |
| - | [#16472](https://github.com/ROCm/rocm-systems/pull/16472) `[rocjitsu] Speed up gfx1250 and gfx1251 WMMA on x86` | perf,rocm | develop | - |
| - | [#16473](https://github.com/ROCm/rocm-systems/pull/16473) `[rocjitsu] Use packed integer dots for gfx950 scaled FP4 MFMA` | perf,quant,rocm | develop | - |
| - | [#16474](https://github.com/ROCm/rocm-systems/pull/16474) `[rocjitsu] Speed up RDNA FP32 sine, FMA and vector moves` | perf,rocm | develop | - |
| - | [#16475](https://github.com/ROCm/rocm-systems/pull/16475) `[rocjitsu] Reduce instruction issue and vector memory overhead` | perf,rocm | develop | - |
| - | [#16477](https://github.com/ROCm/rocm-systems/issues/16477) `TheRock Mutli-Arch CI starts failing since #16150` | infra | ? | - |
| - | [#16481](https://github.com/ROCm/rocm-systems/pull/16481) `revert(rocshmem): revert full type coverage and dependent tester fix` | bug,infra,rocm | develop | - |
| - | [#16484](https://github.com/ROCm/rocm-systems/pull/16484) `fix(abce): reserve the native SDMA submission tail` | bug,rocm | develop | - |
| - | [#16485](https://github.com/ROCm/rocm-systems/pull/16485) `fix(clr): put null-stream GPU prefetches on the current device's null stream` | bug,rocm | develop | - |
| - | [#16490](https://github.com/ROCm/rocm-systems/pull/16490) `ci(rocprofiler-sdk): drop sparse-checkout and check out the full repo` | infra,rocm | develop | - |
| - | [#16493](https://github.com/ROCm/rocm-systems/pull/16493) `fix(rocprof-sys): fix state machine races and push() atomicity` | bug,rocm | develop | - |
| - | [#16494](https://github.com/ROCm/rocm-systems/pull/16494) `fix(rocprofiler-systems): Fix overflow sampling on hardware events` | bug,risk,rocm | develop | - |
| - | [#16497](https://github.com/ROCm/rocm-systems/pull/16497) `[rocjitsu][consan] Prepare selected kernels in one whole image` | perf,rocm | develop | - |
| - | [#16498](https://github.com/ROCm/rocm-systems/pull/16498) `[rocjitsu][consan] Route whole-image dispatches through entry bindings` | rocm | develop | - |
| - | [#16506](https://github.com/ROCm/rocm-systems/pull/16506) `[rocjitsu] Update arithmetic tests to IsaFamily` | rocm | develop | - |
| - | [#16507](https://github.com/ROCm/rocm-systems/pull/16507) `feat(ci): bump hash to d48ffb2 (2026-11-23)` | infra,rocm | develop | - |
| - | [#16509](https://github.com/ROCm/rocm-systems/pull/16509) `feat(kfdtest): Add KFDUALinkTests` | rocm | develop | - |
| - | [#16520](https://github.com/ROCm/rocm-systems/pull/16520) `feat(rccl): promote 9 RCCL PRs from develop to BKC therock-10.3-20261117` | rocm | release/bkc/therock-10.3-20261117 | - |
| - | [#16521](https://github.com/ROCm/rocm-systems/pull/16521) `ci(lstt): add two more hosts to the hardware check` | infra,rocm | develop | - |
| - | [#16525](https://github.com/ROCm/rocm-systems/pull/16525) `[rocjitsu] Migrate remaining register moves and lane routing` | rocm | develop | - |
| - | [#16527](https://github.com/ROCm/rocm-systems/pull/16527) `[rocjitsu] Extend 16-bit integer comparisons` | rocm | develop | - |
| - | [#16528](https://github.com/ROCm/rocm-systems/pull/16528) `[rocjitsu] Extend 64-bit integer comparisons` | rocm | develop | - |
| - | [#16529](https://github.com/ROCm/rocm-systems/pull/16529) `[rocjitsu] Migrate gfx908 floating-point comparisons` | rocm | develop | - |
| - | [#16531](https://github.com/ROCm/rocm-systems/pull/16531) `[rocjitsu] Migrate gfx90a floating-point comparisons` | rocm | develop | - |
| - | [#16532](https://github.com/ROCm/rocm-systems/pull/16532) `[rocjitsu] Complete floating-point selection migration` | rocm | develop | - |
| - | [#16533](https://github.com/ROCm/rocm-systems/pull/16533) `[rocjitsu] Complete scalar and packed FP16 arithmetic` | rocm | develop | - |
| - | [#16534](https://github.com/ROCm/rocm-systems/pull/16534) `[rocjitsu] Complete narrow and subword conversions` | rocm | develop | - |
| - | [#16537](https://github.com/ROCm/rocm-systems/pull/16537) `feat(rocshmem): promote 3 rocSHMEM PRs from develop to BKC therock-10.3-20261117` | rocm | release/bkc/therock-10.3-20261117 | - |
| - | [#16540](https://github.com/ROCm/rocm-systems/pull/16540) `[hipFile/CI] Use ROCm nightly images primarily` | infra,rocm | develop | - |
| - | [#16546](https://github.com/ROCm/rocm-systems/pull/16546) `[hipfile] Accept NFSoRDMA mounts in ais-check.` | rocm | develop | - |
| - | [#16548](https://github.com/ROCm/rocm-systems/pull/16548) `fix(rocr): rocr changes after the linux kernel is rebased` | bug,perf,rocm | amd-unified-interface | - |
| - | [#16552](https://github.com/ROCm/rocm-systems/pull/16552) `ci(lstt): stop the BMC job depending on the shared workspace` | infra,rocm | develop | - |
| - | [#16561](https://github.com/ROCm/rocm-systems/pull/16561) `fix(rccl): split gfx1250 MNNVL trees at the same threshold as the channel doubling` | bug,rocm | develop | - |
| - | [#16573](https://github.com/ROCm/rocm-systems/issues/16573) `[rocjitsu] gfx942 aqlprofile SQTT test collects no thread-trace data` | rocm | ? | - |
| - | [#16596](https://github.com/ROCm/rocm-systems/pull/16596) `fix(rocprofiler-compute): List gfx908 once in TCC_EA counter definitions` | bug,rocm | rocprofiler-compute-develop | - |
| - | [#16603](https://github.com/ROCm/rocm-systems/issues/16603) `[runtimes] Managed-global mapping fails in child forked before first HIP call` | rocm | ? | - |
| - | [#16613](https://github.com/ROCm/rocm-systems/pull/16613) `[AICOMRCCL-4001] [ci] Run PyTorch c10d tests on the default (nccl2) backend` | infra,rocm | develop | - |
| - | [#16614](https://github.com/ROCm/rocm-systems/pull/16614) `[rocjitsu] Retune synchronous CDNA CPU allocation granules` | perf,rocm | develop | - |
| - | [#16619](https://github.com/ROCm/rocm-systems/pull/16619) `[rocjitsu] Reduce constexpr work for image address equations` | rocm | develop | - |
| - | [#16620](https://github.com/ROCm/rocm-systems/pull/16620) `[rocjitsu] Add braces to tools, fuzzers, and tests` | rocm | develop | - |
| - | [#16622](https://github.com/ROCm/rocm-systems/pull/16622) `[rocjitsu] Add braces to code processing and runtime hooks` | rocm | develop | - |
| - | [#16624](https://github.com/ROCm/rocm-systems/pull/16624) `[rocjitsu] Add braces to simulation and runtime code` | rocm | develop | - |
| - | [#16626](https://github.com/ROCm/rocm-systems/pull/16626) `[rocjitsu] Add braces to handwritten ISA and arithmetic code` | rocm | develop | - |
| - | [#16628](https://github.com/ROCm/rocm-systems/pull/16628) `[rocjitsu] Add braces to generated ISA and DBT code` | rocm | develop | - |
| - | [#16630](https://github.com/ROCm/rocm-systems/pull/16630) `docs(rocprofiler-systems): Document ROCPROFSYS_GPU_PERF_COUNTERS and CAP_PERFMON requirement` | infra,rocm | develop | - |
| - | [#16632](https://github.com/ROCm/rocm-systems/pull/16632) `[rocjitsu] Support bit-exact gfx942 sparse MFMA` | rocm | develop | - |
| - | [#16633](https://github.com/ROCm/rocm-systems/pull/16633) `fix(rocprofiler-compute): Accept a numpy version range in analyze` | bug,rocm | develop | - |
| - | [#16639](https://github.com/ROCm/rocm-systems/pull/16639) `ci(rocprofiler-compute): Add JAX to CI and the ML API Docker image` | infra,rocm | develop | - |
| - | [#16641](https://github.com/ROCm/rocm-systems/pull/16641) `[rocjitsu] Support FP16_OVFL in exact gfx942 MFMA and SMFMAC` | rocm | develop | - |
| - | [#16642](https://github.com/ROCm/rocm-systems/pull/16642) `[rocjitsu] Support bit-exact gfx942 conversions, PACK, PKACCUM, and FP64` | rocm | develop | - |
| - | [#16643](https://github.com/ROCm/rocm-systems/pull/16643) `build(hipfile): Use a requires clause in get_variant_ptr()` | infra,rocm | develop | - |
| - | [#16644](https://github.com/ROCm/rocm-systems/pull/16644) `fix(hipfile): Fix GCC 15 -Wnrvo error in StreamMap::deregisterStream()` | bug,rocm | develop | - |
| - | [#16645](https://github.com/ROCm/rocm-systems/pull/16645) `[rocjitsu][consan] Capture byte ranges for additional native LDS accesses.` | rocm | develop | - |
| - | [#16651](https://github.com/ROCm/rocm-systems/pull/16651) `test(rccl): share the RAS client and ncclUniqueId hex test helpers` | rocm | develop | - |
| - | [#16659](https://github.com/ROCm/rocm-systems/pull/16659) `Update TheRock reference to (4175866)` |  | develop | - |
| - | [#16660](https://github.com/ROCm/rocm-systems/pull/16660) `[rocjitsu][consan] Detect races between relaxed LDS atomics and ordinary accesses.` | rocm | develop | - |
| - | [#16661](https://github.com/ROCm/rocm-systems/pull/16661) `test(hip-tests): add and extend tests for CRUX coverage` | rocm | develop | - |
| - | [#16666](https://github.com/ROCm/rocm-systems/pull/16666) `[rocjitsu] Validate image equations without exceptions` | rocm | develop | - |
| - | [#16667](https://github.com/ROCm/rocm-systems/pull/16667) `[rocjitsu] Remove raw backing gate allocation handlers` | rocm | develop | - |
| - | [#16669](https://github.com/ROCm/rocm-systems/pull/16669) `[rocjitsu] Remove daemon startup exception handlers` | rocm | develop | - |
| - | [#16670](https://github.com/ROCm/rocm-systems/pull/16670) `[rocjitsu] Return peer fabric configuration failures` | rocm | develop | - |
| - | [#16671](https://github.com/ROCm/rocm-systems/pull/16671) `[rocjitsu] Propagate race detector failures without exceptions` | bug,risk,rocm | develop | - |
| - | [#16672](https://github.com/ROCm/rocm-systems/pull/16672) `[rocjitsu] Check concurrent dispatch fuzz failures` | rocm | develop | - |
| - | [#16673](https://github.com/ROCm/rocm-systems/pull/16673) `[rocjitsu] Return checked cache maintenance validation failures` | perf,rocm | develop | - |
| - | [#16680](https://github.com/ROCm/rocm-systems/pull/16680) `[rocjitsu] Remove passive VM config exception handling` | rocm | develop | - |
| - | [#16681](https://github.com/ROCm/rocm-systems/pull/16681) `[rocjitsu][dbi] Replay complete three-dword observation anchors.` | rocm | develop | - |
| - | [#16682](https://github.com/ROCm/rocm-systems/pull/16682) `[rocjitsu][consan] Observe proven B32 Group-FLAT loads and stores.` | rocm | develop | - |
| - | [#16683](https://github.com/ROCm/rocm-systems/pull/16683) `[rocjitsu][consan] Record conditional Group-FLAT accesses.` | rocm | develop | - |
| - | [#16684](https://github.com/ROCm/rocm-systems/pull/16684) `[rocjitsu][consan] Observe halfword and wide Group-FLAT accesses to LDS.` | rocm | develop | - |
| - | [#16685](https://github.com/ROCm/rocm-systems/pull/16685) `[rocjitsu][consan] Observe scalar-based gfx1250 Group-FLAT accesses.` | rocm | develop | - |
| - | [#16686](https://github.com/ROCm/rocm-systems/pull/16686) `[rocjitsu][consan] Observe terminal dword accesses in local hip-moi helpers.` | rocm | develop | - |
| - | [#16687](https://github.com/ROCm/rocm-systems/pull/16687) `feat(rocr,rocminfo)Add Opt-In CMake Code-Coverage Option for rocr-run…` | rocm | develop | - |
| - | [#16707](https://github.com/ROCm/rocm-systems/pull/16707) `test(kfdtest): skip KFDASMTest targets the linked LLVM does not support` | rocm | develop | - |
| - | [#16711](https://github.com/ROCm/rocm-systems/pull/16711) `[rocjitsu] Return checked runtime and daemon failures` | rocm | develop | - |
| - | [#16712](https://github.com/ROCm/rocm-systems/pull/16712) `[rocjitsu] Return RCCL test transport failures without exceptions` | rocm | develop | - |
| - | [#16714](https://github.com/ROCm/rocm-systems/pull/16714) `[rocjitsu] Remove remaining VFIO exception handlers` | rocm | develop | - |
| - | [#16715](https://github.com/ROCm/rocm-systems/pull/16715) `[rocjitsu] Use native error paths in interposer and remote driver` | rocm | develop | - |
| - | [#16722](https://github.com/ROCm/rocm-systems/pull/16722) `docs(hipFile): Add "NIXL" support to hipFile Integrations` | rocm | develop | - |
| - | [#16736](https://github.com/ROCm/rocm-systems/issues/16736) `[rocprofiler-sdk] flaky test_validate_pc_sampling_stochastic_specific_json: gfx9 validator checks arb_state_st` |  | ? | - |
| - | [#16738](https://github.com/ROCm/rocm-systems/pull/16738) `[rocjitsu] Calibrate gfx950 FP8/BF8/BF16/F16 conversions and I8 MFMA saturation` | quant,rocm | develop | - |
| - | [#16739](https://github.com/ROCm/rocm-systems/pull/16739) `[rocjitsu] Support bit-exact gfx950 v_cvt_scalef32_* conversions` | rocm | develop | - |
| - | [#16740](https://github.com/ROCm/rocm-systems/pull/16740) `[rocjitsu] Support bit-exact gfx950 selection, conversions, and FP64` | rocm | develop | - |
| - | [#16741](https://github.com/ROCm/rocm-systems/pull/16741) `Revert "fix(clr) - Reject COV4 and earlier code objects on ext_dispat…` | bug,infra,rocm | develop | - |
| - | [#16744](https://github.com/ROCm/rocm-systems/pull/16744) `(media-libs) Add gfx1251 support` | rocm | develop | - |
| - | [#16747](https://github.com/ROCm/rocm-systems/pull/16747) `docs(rccl): document NCCL_NET_GDR_MLOPART` | rocm | develop | - |
| - | [#16748](https://github.com/ROCm/rocm-systems/pull/16748) `rocprofiler-sdk: fix PC sampling VALU check` | bug,rocm | develop | - |
| - | [#16771](https://github.com/ROCm/rocm-systems/issues/16771) `[Issue]: [rocprof-trace-decoder] An `execmask` entry can point to the wrong instruction after an `s_barrier_wa` | rocm | ? | - |
| - | [#16772](https://github.com/ROCm/rocm-systems/pull/16772) `fix(rocprof-trace-decoder): update instruction indices in execmask entries after inserting s_barrier_wait reco` | bug | develop | - |
| - | [#16775](https://github.com/ROCm/rocm-systems/pull/16775) `test(rocprofiler-compute): Skip PC sampling tests on the renamed Navi48 models` | rocm | develop | - |
| - | [#16776](https://github.com/ROCm/rocm-systems/pull/16776) `[rocjitsu][bi] Preserve source fields when replacing memory offsets` | rocm | develop | - |
| - | [#16777](https://github.com/ROCm/rocm-systems/pull/16777) `[rocjitsu][fi] Add source-bound atomic address mutation` | rocm | develop | - |
| - | [#16778](https://github.com/ROCm/rocm-systems/pull/16778) `[rocjitsu][fi] Mutate modern Buffer atomic byte offsets` | rocm | develop | - |
| - | [#16779](https://github.com/ROCm/rocm-systems/pull/16779) `[rocjitsu][fi] Extend atomic offset mutation to more GPU target DS forms` | rocm | develop | - |
| - | [#16791](https://github.com/ROCm/rocm-systems/pull/16791) `Revert "feat(rccl): link all device code into one image registered once"` | infra,rocm | develop | - |
| - | [#16808](https://github.com/ROCm/rocm-systems/pull/16808) `Revert "[rocjitsu] Return RCCL test transport failures without exceptions"` | infra,rocm | develop | - |
| - | [#16817](https://github.com/ROCm/rocm-systems/pull/16817) `fix(rocprofiler-sdk): Documentation updates for ATT` | bug,rocm | develop | - |
| - | [#16818](https://github.com/ROCm/rocm-systems/issues/16818) `[Documentation]: Table for CL_DEVICE_GFXIP_MAJOR_AMD / CL_DEVICE_GFXIP_MINOR_AMD` |  | ? | - |
| - | [#16831](https://github.com/ROCm/rocm-systems/pull/16831) `feat(rocprofiler-compute): Add experimental gfx1200 support` | rocm | develop | - |
| - | [#16833](https://github.com/ROCm/rocm-systems/pull/16833) `[rocjitsu] Reland checked RCCL bootstrap failures` | rocm | develop | - |
| - | [#16834](https://github.com/ROCm/rocm-systems/pull/16834) `rccl: add ppc64le weak TOC stubs for host microtest linking` | rocm | develop | - |
| - | [#16836](https://github.com/ROCm/rocm-systems/pull/16836) `fix(rocprofiler-compute): Map gfx1250 roofline AI metrics and add LDS level` | bug,perf,rocm | rocprofiler-compute-develop | - |
| - | [#16838](https://github.com/ROCm/rocm-systems/pull/16838) `test(rocprofiler-systems): disable rocpd reader track-name tests` | rocm | develop | - |
| - | [#16839](https://github.com/ROCm/rocm-systems/pull/16839) `fix(rocprofiler-compute): Drop literal 2 on gfx1250 TXA bus metrics` | bug,rocm | rocprofiler-compute-develop | - |
| - | [#16843](https://github.com/ROCm/rocm-systems/pull/16843) `[rocjitsu] Complete older dense MFMA and WMMA migration` | rocm | develop | - |
| - | [#16844](https://github.com/ROCm/rocm-systems/pull/16844) `[rocjitsu] Complete older FP32 arithmetic and dual execution` | rocm | develop | - |
| - | [#16845](https://github.com/ROCm/rocm-systems/pull/16845) `[rocjitsu] Complete older FP64 arithmetic and rounding` | rocm | develop | - |
| - | [#16846](https://github.com/ROCm/rocm-systems/pull/16846) `[rocjitsu] Migrate older floating-point decomposition and FP32 rounding` | rocm | develop | - |
| - | [#16847](https://github.com/ROCm/rocm-systems/pull/16847) `[rocjitsu] Complete older math and division migration` | rocm | develop | - |
| - | [#16848](https://github.com/ROCm/rocm-systems/pull/16848) `[rocjitsu] Migrate gfx10 FP32 and FP64 comparisons to rj-arith` | rocm | develop | - |
| - | [#16850](https://github.com/ROCm/rocm-systems/pull/16850) `[rocjitsu] Speed up CDNA matrix arithmetic on x86` | perf,rocm | develop | - |
| - | [#16851](https://github.com/ROCm/rocm-systems/pull/16851) `[rocjitsu] Speed up RDNA matrix arithmetic on x86` | perf,rocm | develop | - |
| - | [#16857](https://github.com/ROCm/rocm-systems/pull/16857) `[rocjitsu] Complete FP16 root and elementary math migration` | rocm | develop | - |
| - | [#16858](https://github.com/ROCm/rocm-systems/pull/16858) `[rocjitsu] Migrate remaining gfx10 FP16 comparisons to rj-arith` | rocm | develop | - |
| - | [#16859](https://github.com/ROCm/rocm-systems/pull/16859) `[rocjitsu] Retire migrated half, conversion and math models` | rocm | develop | - |
| - | [#16860](https://github.com/ROCm/rocm-systems/pull/16860) `[rocjitsu] Retire superseded arithmetic SIMD dispatch` | rocm | develop | - |
| - | [#16861](https://github.com/ROCm/rocm-systems/pull/16861) `[rocjitsu] Retire unused VM and utility arithmetic helpers` | rocm | develop | - |
| - | [#16862](https://github.com/ROCm/rocm-systems/pull/16862) `[rocjitsu] Replace obsolete numerical lowering with scalar state emission` | rocm | develop | - |
| - | [#16863](https://github.com/ROCm/rocm-systems/pull/16863) `[rocjitsu] Retire remaining legacy floating-point emitters and models` | rocm | develop | - |
| - | [#16864](https://github.com/ROCm/rocm-systems/pull/16864) `[rocjitsu] Retire superseded matrix and DOT numerical models` | rocm | develop | - |
| - | [#16865](https://github.com/ROCm/rocm-systems/pull/16865) `fix(hip-tests): check g++ for __bf16/_Float16 before building` | bug,rocm | develop | - |
| - | [#16866](https://github.com/ROCm/rocm-systems/pull/16866) `[rocjitsu] Document speedup thresholds for arithmetic code paths` | perf,rocm | develop | - |
| - | [#16867](https://github.com/ROCm/rocm-systems/pull/16867) `ci(hipfile): Fix shellcheck findings in workflow run blocks` | bug,infra,rocm | develop | - |
| - | [#16868](https://github.com/ROCm/rocm-systems/pull/16868) `Revert "fix(rocrtst): move rocrtst gfx-specific binaries from bin to share/lib"` | bug | develop | - |
| - | [#16870](https://github.com/ROCm/rocm-systems/pull/16870) `[hipFile/CI] Disable provenance for CI images` | infra,rocm | develop | - |
| - | [#16876](https://github.com/ROCm/rocm-systems/pull/16876) `fix(rocprofiler-systems): Guard OMPT start tool on SDK version` | bug,rocm | develop | - |
| - | [#16878](https://github.com/ROCm/rocm-systems/issues/16878) `[rocprofiler-sdk] Code Coverage flaky kernel_replay_snapshot budget test gets 1 piece, expects 2.` | perf | ? | - |
| - | [#16880](https://github.com/ROCm/rocm-systems/pull/16880) `[rocjitsu] Calibrate gfx950 f8f6f4 and scale_f8f6f4 MFMA exact mode` | rocm | develop | - |
| - | [#16883](https://github.com/ROCm/rocm-systems/pull/16883) `docs(rocprofiler-compute): Say a reattach cannot change counters` | bug,rocm | rocprofiler-compute-develop | - |
| - | [#16884](https://github.com/ROCm/rocm-systems/pull/16884) `[rocjitsu] Avoid Clang 17 crash in BF16 WMMA broadcasts` | bug,rocm | develop | - |
| - | [#16887](https://github.com/ROCm/rocm-systems/pull/16887) `[rocjitsu] Calibrate gfx950 SFU transcendentals, FP64 rcp/rsq/sqrt, and division helpers` | rocm | develop | - |
| - | [#16888](https://github.com/ROCm/rocm-systems/pull/16888) `ci(hipfile): Update GitHub Actions to the latest releases` | infra,rocm | develop | - |
| - | [#16889](https://github.com/ROCm/rocm-systems/pull/16889) `[rocjitsu] Calibrate gfx950 FP32/FP64 dense MFMA and mixed DOT2 instructions` | rocm | develop | - |
| - | [#16892](https://github.com/ROCm/rocm-systems/issues/16892) `rocprofiler CTF generator fails on HSA enum expressions` |  | ? | - |
| - | [#16894](https://github.com/ROCm/rocm-systems/pull/16894) `Update TheRock reference to (35d0ff7)` |  | develop | - |
| - | [#16895](https://github.com/ROCm/rocm-systems/pull/16895) `fix(rccl): find the device profile runtime under the amdgpu triple` | bug,rocm | develop | - |
| - | [#16897](https://github.com/ROCm/rocm-systems/pull/16897) `fix(rocprofiler-compute): Limit counter definitions to the profiled GPU` | bug,rocm | develop | - |
| - | [#16915](https://github.com/ROCm/rocm-systems/pull/16915) `[rocjitsu] Speed up CDNA4 V_PERM_B32` | perf,rocm | develop | - |
| - | [#16917](https://github.com/ROCm/rocm-systems/pull/16917) `[rocjitsu] Copy wide scalar L1 hits in one operation` | rocm | develop | - |
| - | [#16920](https://github.com/ROCm/rocm-systems/pull/16920) `Update TheRock reference to (ca768a2)` |  | develop | - |
| - | [#16921](https://github.com/ROCm/rocm-systems/pull/16921) `[rocjitsu] Speed up wave permutes and DPP routing` | perf,rocm | develop | - |
| - | [#16925](https://github.com/ROCm/rocm-systems/pull/16925) `ci(hipfile): Don't persist checkout credentials` | infra,rocm | develop | - |
| - | [#16928](https://github.com/ROCm/rocm-systems/pull/16928) `ci(hipfile): Grant packages: write only to the image push jobs` | infra,rocm | develop | - |
| - | [#16930](https://github.com/ROCm/rocm-systems/pull/16930) `ci(hipfile): Fix shellcheck findings in in-container scripts` | bug,infra,rocm | develop | - |
| - | [#16948](https://github.com/ROCm/rocm-systems/pull/16948) `[rocjitsu] Fix gfx1250 FP8 and BF8 Block16 scale lanes` | bug,quant,rocm | develop | - |
| - | [#16949](https://github.com/ROCm/rocm-systems/pull/16949) `[rocjitsu] Replace experimental SIMD operand transport with owned register blocks` | rocm | develop | - |
| - | [#16954](https://github.com/ROCm/rocm-systems/pull/16954) `[rocjitsu] Keep retired float-format conversion models in test support` | rocm | develop | - |
| - | [#16955](https://github.com/ROCm/rocm-systems/pull/16955) `[rocjitsu] Preserve guest rounding without changing host FP controls` | bug,rocm | develop | - |
| - | [#16959](https://github.com/ROCm/rocm-systems/pull/16959) `[rocjitsu] Coalesce tensor loads across LDS padding` | perf,rocm | develop | - |
| - | [#16965](https://github.com/ROCm/rocm-systems/pull/16965) `rocjitsu: suppress GCC 15 -Werror=array-bounds on ppc64le tests` | rocm | develop | - |

### rocm-systems — Open / submitted (291 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| - | [#16298](https://github.com/ROCm/rocm-systems/issues/16298) `[rocjitsu] Add a daemon listing command` |  | ? | - |
| - | [#16299](https://github.com/ROCm/rocm-systems/pull/16299) `fix(rccl): point SQTT instrumentation at the LLVM-bundled pass and header` | bug,rocm | develop | - |
| - | [#16300](https://github.com/ROCm/rocm-systems/issues/16300) `[hip] memcpy_async direct-to-LDS path is wider than the CDNA3/CDNA4 guide` | rocm | ? | - |
| - | [#16301](https://github.com/ROCm/rocm-systems/issues/16301) `[Feature]: amd-smi: report the compute partition and the full-chip CU count in an SR-IOV VF guest` | rocm | ? | - |
| - | [#16302](https://github.com/ROCm/rocm-systems/pull/16302) `fix(amdsmi): read the partition mode of a secondary partition from its GPU` | bug,rocm | develop | - |
| P1 | [#16311](https://github.com/ROCm/rocm-systems/pull/16311) `fix(rocprofiler-sdk): relay device-resident dispatch completion signals` | bug | develop | - |
| - | [#16312](https://github.com/ROCm/rocm-systems/pull/16312) `fix(amdsmi): read MI450 xGMI bandwidth accumulators as data counters` | bug,perf,rocm | develop | - |
| - | [#16314](https://github.com/ROCm/rocm-systems/pull/16314) `docs(rocprofiler-sdk): fix page titles that render as raw source on GitHub` | bug,rocm | develop | - |
| - | [#16315](https://github.com/ROCm/rocm-systems/pull/16315) `ci(amdsmi): check the shipped system ABI` | infra,rocm | develop | - |
| - | [#16316](https://github.com/ROCm/rocm-systems/issues/16316) `[amdsmi] CPU core handles from socket 1 target cores on socket 0` |  | ? | - |
| - | [#16317](https://github.com/ROCm/rocm-systems/pull/16317) `fix(amdsmi): route CPU core operations to the selected core and socket` | bug,rocm | develop | - |
| - | [#16318](https://github.com/ROCm/rocm-systems/pull/16318) `fix(amdsmi): return amdsmi_name_value_t from PM metrics and reg table` | bug,rocm | develop | - |
| - | [#16319](https://github.com/ROCm/rocm-systems/issues/16319) `[amdsmi] GPU metrics queries format the full table even when debug logging is off` |  | ? | - |
| - | [#16320](https://github.com/ROCm/rocm-systems/pull/16320) `perf(amdsmi): skip metrics table dumps when debug logging is disabled` | perf,rocm | develop | - |
| - | [#16321](https://github.com/ROCm/rocm-systems/pull/16321) `[ROCM-34675] Test repeated HIP VMM lifecycles with COMGR loaded` | rocm | develop | - |
| - | [#16322](https://github.com/ROCm/rocm-systems/pull/16322) `[ROCM-34676] Test mixed HIP allocations and recovery after allocation errors` | rocm | develop | - |
| - | [#16323](https://github.com/ROCm/rocm-systems/pull/16323) `fix(clr): fix hipMipmappedArrayGetMemoryRequirements` | bug,infra,rocm | develop | - |
| - | [#16328](https://github.com/ROCm/rocm-systems/pull/16328) `fix(rocprofiler-sdk): make the sdma-copy ctests robust and use the test helper` | bug,rocm | develop | - |
| - | [#16329](https://github.com/ROCm/rocm-systems/issues/16329) `[HIP] Code object file stays locked after hipModuleUnload on Windows` | rocm | ? | - |
| - | [#16332](https://github.com/ROCm/rocm-systems/pull/16332) `fix(rocr): close StoreReleaseAndNotify/WaitRelaxed race (ROCM-33636)` | bug,infra,risk,rocm | develop | - |
| P1 | [#16334](https://github.com/ROCm/rocm-systems/pull/16334) `perf(rccl): cheaper min/max for f16, bf16 and fp8 reductions` | perf,quant,rocm | develop | - |
| - | [#16336](https://github.com/ROCm/rocm-systems/pull/16336) `feat(rocr): Support stand alone GPU core dumps` | rocm | develop | - |
| - | [#16343](https://github.com/ROCm/rocm-systems/pull/16343) `feat(rocr): implement hipMalloc via the drm interface` | rocm | amd-unified-interface | - |
| - | [#16349](https://github.com/ROCm/rocm-systems/issues/16349) `[runtimes] Track HIP test failures with rocddi HSA` | rocm | ? | - |
| - | [#16352](https://github.com/ROCm/rocm-systems/pull/16352) `docs(amdsmi): fix the documented units of amdsmi_process_info_t` | bug,rocm | develop | - |
| - | [#16354](https://github.com/ROCm/rocm-systems/pull/16354) `fix(rocr): share a reserved KFD event once interrupt signals run out of events` | bug,rocm | develop | - |
| P0 | [#16355](https://github.com/ROCm/rocm-systems/issues/16355) `[clr] One XCD's kernel writes lost after hipFree and hipMalloc` | bug,perf | ? | - |
| - | [#16356](https://github.com/ROCm/rocm-systems/pull/16356) `fix: Don't let a passing check run hide a failing one with the same name` | bug,rocm | develop | - |
| - | [#16363](https://github.com/ROCm/rocm-systems/pull/16363) `[rocjitsu] Build a standalone C API embedding library` | infra,rocm | develop | - |
| - | [#16366](https://github.com/ROCm/rocm-systems/pull/16366) `test(rocprofiler-compute): Add HipRTC transpose and nbody perf test` | perf,rocm | develop | - |
| - | [#16369](https://github.com/ROCm/rocm-systems/pull/16369) `feat(clr) - Add CUMask support wiht env var interface.` | rocm | develop | - |
| - | [#16370](https://github.com/ROCm/rocm-systems/issues/16370) `rdc: one rdcd lock file for every user` |  | ? | - |
| - | [#16378](https://github.com/ROCm/rocm-systems/pull/16378) `feat(rccl-tests): add experimental native Windows build` | infra,rocm | users/dhanavikram/rccl-windows-bringup | - |
| - | [#16386](https://github.com/ROCm/rocm-systems/pull/16386) `feat(rocshmem4py): build a cp312-abi3 wheel with the Python stable ABI` | infra,rocm | develop | - |
| - | [#16388](https://github.com/ROCm/rocm-systems/issues/16388) `rdc: follow-ups from the review of #14071: GPUs identified late, events of several handlers, CPU entities` |  | ? | - |
| - | [#16390](https://github.com/ROCm/rocm-systems/pull/16390) `test(amdsmi): unit tests no longer depend on the host driver or skip silently` | risk,rocm | develop | - |
| - | [#16399](https://github.com/ROCm/rocm-systems/issues/16399) `[rocr] AsyncEventsLoop spins a core once KFD events run out; Whisper up to 20% slower on R9700` | perf | ? | - |
| - | [#16402](https://github.com/ROCm/rocm-systems/pull/16402) `fix(amdsmi): Return nonzero exit code on PTL failure` | bug,rocm | release/therock-7.14 | - |
| - | [#16403](https://github.com/ROCm/rocm-systems/pull/16403) `fix(rocprofiler-compute, hip-tests): Guard feature-gated AMDGCN builtins with is_invocable for amdgcnspirv` | bug,rocm | develop | - |
| - | [#16404](https://github.com/ROCm/rocm-systems/issues/16404) `OpenCL 10.2 Debian packages: system ICD loader cannot discover installed AMD runtime` | rocm | ? | - |
| - | [#16406](https://github.com/ROCm/rocm-systems/issues/16406) `[Issue]: [KFD/SDMA] In-flight SDMA copy completes wrongly (corruption or SDMA0 fault) when queues are evicted ` | risk,rocm | ? | - |
| - | [#16407](https://github.com/ROCm/rocm-systems/pull/16407) `fix(hip-tests): allow discovery without GPUs and probe generic targets` | bug,rocm | develop | - |
| - | [#16410](https://github.com/ROCm/rocm-systems/issues/16410) `[amdsmi] amdsmi_get_gpu_cpu_links() returns FILE_ERROR when the process can only access some GPUs (Slurm/k8s p` | bug,infra,rocm | ? | - |
| - | [#16411](https://github.com/ROCm/rocm-systems/issues/16411) `[Issue] Linux gfx950-dcgpu: rocprofiler-sdk thread-trace-api-* execute tests intermittently time out` | rocm | ? | - |
| P1 | [#16412](https://github.com/ROCm/rocm-systems/pull/16412) `fix(clr): wait for 2D/3D copies from pageable host memory before returning` | bug,rocm | develop | - |
| - | [#16413](https://github.com/ROCm/rocm-systems/issues/16413) `rdc: event listeners of one GPU under a flat ID and a partition ID` |  | ? | - |
| - | [#16414](https://github.com/ROCm/rocm-systems/pull/16414) `perf(rccl): LDS-staged async wire for the DDA LL128 AllGather one-shot` | perf,rocm | develop | - |
| - | [#16416](https://github.com/ROCm/rocm-systems/pull/16416) `test(rccl): Inspector JSON per-collective algo/proto (NCCL 2.32.6)` | nvidia,rocm | develop | - |
| - | [#16417](https://github.com/ROCm/rocm-systems/pull/16417) `test(rccl): ncclCommGrow existing ranks ignore uniqueId (NCCL v2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16418](https://github.com/ROCm/rocm-systems/pull/16418) `test(rccl): cover CX9 rail mapping helper ncclIbCx9RailId (NCCL 2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16419](https://github.com/ROCm/rocm-systems/pull/16419) `test(rccl): check NIC topology ids keep their NUMA id (NCCL 2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16420](https://github.com/ROCm/rocm-systems/pull/16420) `test(rccl): example profiler skips CE events under stream capture (NCCL v2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16421](https://github.com/ROCm/rocm-systems/pull/16421) `test(rccl): cover P2P LL selection past the per-channel threshold (NCCL v2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16422](https://github.com/ROCm/rocm-systems/pull/16422) `test(rccl): cover symmetric VA sizing for NCCL_WIN_STRIDE < -1 (NCCL 2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16423](https://github.com/ROCm/rocm-systems/pull/16423) `test(rccl): load GIN v15 / RMA v17 external plugins (NCCL 2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16424](https://github.com/ROCm/rocm-systems/pull/16424) `test(rccl): check nccl4py bindings record the librccl version (NCCL 2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16425](https://github.com/ROCm/rocm-systems/pull/16425) `test(rccl): check SM100 inter-node search speed step 90.1 (NCCL 2.32.6-1)` | nvidia,perf,rocm | develop | - |
| - | [#16426](https://github.com/ROCm/rocm-systems/pull/16426) `test(rccl): search steps reuse the cached NET selection and log no allocation (NCCL 2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16427](https://github.com/ROCm/rocm-systems/pull/16427) `test(rccl): Inspector records per-call profiler tag in coll_perf (NCCL 2.32.6)` | nvidia,rocm | develop | - |
| - | [#16428](https://github.com/ROCm/rocm-systems/pull/16428) `test(rccl): skip legacy IPC export for same-process P2P direct mappings (NCCL v2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16430](https://github.com/ROCm/rocm-systems/pull/16430) `test(rccl): pin two-signal floor of GIN barrier requirement (NCCL 2.32.6-1)` | infra,nvidia,rocm | develop | - |
| - | [#16431](https://github.com/ROCm/rocm-systems/pull/16431) `test(rccl): LSA Flow processor peer exchange (NCCL 2.32.6-1)` | bug,nvidia,rocm | develop | - |
| - | [#16432](https://github.com/ROCm/rocm-systems/pull/16432) `test(rccl): cover symk LL window/multi-GPU gating in the symmetric cost model (NCCL 2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16433](https://github.com/ROCm/rocm-systems/pull/16433) `test(rccl): cover GIN proxy compact GFDs, cached credits and request pool (NCCL 2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16434](https://github.com/ROCm/rocm-systems/pull/16434) `test(rccl): profiler v8 NCCL-stamped CPU timestamps (NCCL 2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16435](https://github.com/ROCm/rocm-systems/pull/16435) `test(rccl): fix nccl4py UniqueId setitem check for read-only propagation (NCCL 2.32.6)` | bug,nvidia,rocm | develop | - |
| - | [#16436](https://github.com/ROCm/rocm-systems/pull/16436) `test(rccl): NetPlugin profiler mask starts no proxy events (NCCL 2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16437](https://github.com/ROCm/rocm-systems/pull/16437) `test(rccl): cover multiple concurrent profiler plugins (NCCL v2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16438](https://github.com/ROCm/rocm-systems/pull/16438) `test(rccl): pin AlltoAll NET receive-peer hint envelope (NCCL 2.32.6-1)` | infra,nvidia,rocm | develop | - |
| - | [#16439](https://github.com/ROCm/rocm-systems/pull/16439) `test(rccl): GIN barrier all-contexts flush/signal ordering (NCCL 2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16441](https://github.com/ROCm/rocm-systems/pull/16441) `test(rccl): cover nccl4py nccl.core.set_encryption (NCCL 2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16442](https://github.com/ROCm/rocm-systems/pull/16442) `test(rccl): P2P chunk-size params ignore values <= 0 and log the clamp (NCCL 2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16443](https://github.com/ROCm/rocm-systems/pull/16443) `test(rccl): net plugin one-off profiler events reach every plugin (NCCL 2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16444](https://github.com/ROCm/rocm-systems/pull/16444) `test(rccl): cover node-local LSA domain wider than the LSA team (NCCL 2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16445](https://github.com/ROCm/rocm-systems/pull/16445) `test(rccl): profiler metadata on batched broadcasts (NCCL v2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16446](https://github.com/ROCm/rocm-systems/pull/16446) `test(rccl): cover RAS net device speed source and reduced output (NCCL 2.32.6-1)` | nvidia,perf,rocm | develop | - |
| - | [#16447](https://github.com/ROCm/rocm-systems/pull/16447) `test(rccl): cover nccl4py header/library version mismatch check (NCCL 2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16448](https://github.com/ROCm/rocm-systems/pull/16448) `test(rccl): cover Flow credit scaling across FIFO depths (NCCL 2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16449](https://github.com/ROCm/rocm-systems/pull/16449) `test(rccl): NCCL_SYM_GENK_ENABLE is ignored without a SYM_GENK build (NCCL v2.32.6-1)` | infra,nvidia,rocm | develop | - |
| - | [#16450](https://github.com/ROCm/rocm-systems/pull/16450) `test(rccl): cover hierarchical CE multi-context RMA mapping (NCCL 2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16451](https://github.com/ROCm/rocm-systems/pull/16451) `test(rccl): cover host RMA rail peer mapping (NCCL 2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16452](https://github.com/ROCm/rocm-systems/pull/16452) `test(rccl): cover typed IB params with AUTO and range checks (NCCL 2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16454](https://github.com/ROCm/rocm-systems/pull/16454) `test(rccl): cover NCCL_CE_BATCH_CAPTURE_ENABLE captured CE batch gating (NCCL 2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16455](https://github.com/ROCm/rocm-systems/pull/16455) `test(rccl): check init peer loop completes for nonuniform host layouts (NCCL 2.32.6-1)` | nvidia,rocm | develop | - |
| - | [#16456](https://github.com/ROCm/rocm-systems/pull/16456) `test(rccl): Regression tests for the NCCL v2.32.6-1 sync` | bug,nvidia,rocm | develop | - |
| P1 | [#16457](https://github.com/ROCm/rocm-systems/issues/16457) `[Issue]: ROCr 10.2.0 with HSA_USERPTR_FOR_PAGED_MEM=0 (SVM-paged host memory): a hipHostMalloc buffer taken ag` | rocm | ? | - |
| P0 | [#16459](https://github.com/ROCm/rocm-systems/pull/16459) `fix(rocprofiler-sdk): lock pool release before the size check` | bug,infra,rocm | develop | - |
| - | [#16461](https://github.com/ROCm/rocm-systems/issues/16461) `[Feature]: Add support for memory allocation in specific locality domains` |  | ? | - |
| - | [#16462](https://github.com/ROCm/rocm-systems/issues/16462) `[Feature]: Add support for programmatic dependent launch` |  | ? | - |
| - | [#16465](https://github.com/ROCm/rocm-systems/pull/16465) `fix(clr): honor the per-block LDS limit and launch bounds in occupancy` | bug,rocm | develop | - |
| - | [#16466](https://github.com/ROCm/rocm-systems/pull/16466) `fix(clr): keep graph allocation pointers registered and order AutoFreeOnLaunch relaunch without direct dispatc` | bug,rocm | develop | - |
| - | [#16468](https://github.com/ROCm/rocm-systems/issues/16468) `[rocjitsu] RDNA2 check of the transcendental models; exact rcp/rsq/sqrt datapath (no residual tables); v_rcp/r` |  | ? | - |
| - | [#16476](https://github.com/ROCm/rocm-systems/pull/16476) `perf(rccl): raise the gfx1250 SPX AllToAll LL128 ceiling to 64M` | perf,rocm | develop | - |
| - | [#16479](https://github.com/ROCm/rocm-systems/pull/16479) `docs(rocdecode): update CLAUDE.md with Windows/VA-API loading and BUILD_TESTS guidance` | rocm | develop | - |
| - | [#16480](https://github.com/ROCm/rocm-systems/pull/16480) `perf(rccl): keep the symmetric TDM AllGather to 1G across trays under graph capture` | perf,rocm | develop | - |
| P0 | [#16486](https://github.com/ROCm/rocm-systems/issues/16486) `rocprofiler-sdk aborts the process on hipGraphLaunch when CLR completes a dispatch with a device-resident orde` |  | ? | - |
| - | [#16487](https://github.com/ROCm/rocm-systems/issues/16487) `[Issue] Linux gfx1151 nightly: `rocprofiler-sdk sdma-copy-profiling` tests fail` | infra,rocm | ? | - |
| - | [#16489](https://github.com/ROCm/rocm-systems/pull/16489) `fix(rocprofiler-systems): Look up librocprof-sys-rt.so for runtime instrumentation` | bug,infra,rocm | develop | - |
| - | [#16491](https://github.com/ROCm/rocm-systems/pull/16491) `fix(rocprofiler-compute): complete gfx1201 counter coverage` | bug,rocm | develop | - |
| - | [#16496](https://github.com/ROCm/rocm-systems/issues/16496) `[Issue] Linux gfx1151/gfx110X nightly: amdsmi RAS_FEATURES unit tests fail only on shark/strix-halo pool runne` | infra,rocm | ? | - |
| - | [#16499](https://github.com/ROCm/rocm-systems/issues/16499) `[Issue]: amd-smi per-process metrics are wrong` | rocm | ? | - |
| - | [#16500](https://github.com/ROCm/rocm-systems/issues/16500) `[Issue]: amdsmi_get_gpu_process_list reports aggregated data instead of per-gpu data` |  | ? | - |
| - | [#16501](https://github.com/ROCm/rocm-systems/issues/16501) `[Issue]: amdsmi_get_gpu_process_list provides inconsistent data depending on the order (and timing) of its cal` |  | ? | - |
| - | [#16502](https://github.com/ROCm/rocm-systems/pull/16502) `ci(rccl): gate madengine training A/B on the iteration median` | infra,rocm | develop | - |
| - | [#16503](https://github.com/ROCm/rocm-systems/pull/16503) `test(rocprofiler-sdk): range replay week of 2026-11-23: C7, C14 (stacked)` | rocm | users/vkale/range-replay-tests-2026-11-16-with-cursor-fixes-help | - |
| - | [#16505](https://github.com/ROCm/rocm-systems/pull/16505) `feat(amdsmi): add amdsmi_get_gpu_process_info_self()` | rocm | develop | - |
| - | [#16508](https://github.com/ROCm/rocm-systems/pull/16508) `fix(hip-tests): fix Unit_hipOccupancyMaxActiveClusters_Positive_RangeValidation` | bug,rocm | develop | - |
| - | [#16512](https://github.com/ROCm/rocm-systems/pull/16512) `[hip-tests] Introduce mechanism to make `ctest` skip tests for optional features` | rocm | develop | - |
| - | [#16513](https://github.com/ROCm/rocm-systems/issues/16513) `rdc: a diagnostic whose client went away keeps its slot until it ends` |  | ? | - |
| - | [#16518](https://github.com/ROCm/rocm-systems/pull/16518) `[Draft] rocprof-trace-decoder: attribute SPM counters to source lines with marker traces` | rocm | develop | - |
| - | [#16519](https://github.com/ROCm/rocm-systems/pull/16519) `[Draft] rocprof-trace-decoder: load-time site markers for unmodified GPU code objects` | rocm | users/mragupat/lds-conflict-fit | - |
| - | [#16522](https://github.com/ROCm/rocm-systems/issues/16522) `[runtimes] Host pool allocation returns RESOURCE_BUSY during CLR staging setup` |  | ? | - |
| - | [#16523](https://github.com/ROCm/rocm-systems/pull/16523) `fix(clr): return hipErrorOutOfMemory when the device VA range runs out, instead of crashing or a null pointer` | bug,rocm | develop | - |
| - | [#16524](https://github.com/ROCm/rocm-systems/pull/16524) `fix(clr): stop the hostcall listener spinning a core when the doorbell has no interrupt` | bug,rocm | develop | - |
| - | [#16526](https://github.com/ROCm/rocm-systems/pull/16526) `fix(libhsakmt): stop the WSL AQL-to-PM4 thread spinning while the GPU is busy` | bug,rocm | develop | - |
| - | [#16530](https://github.com/ROCm/rocm-systems/pull/16530) `fix(clr): implement batch memory operations on PAL` | bug,rocm | develop | - |
| P0 | [#16535](https://github.com/ROCm/rocm-systems/issues/16535) `[RCCL] NCCL_CUMEM_ENABLE=1: cross-node sends fail with "local access violation" on ionic NICs without peer mem` | rocm | ? | - |
| - | [#16542](https://github.com/ROCm/rocm-systems/pull/16542) `Move rocSHMEM changelog entries for code merged after the ROCm 10.2.0 branch to the Unreleased - rocSHMEM 3.9.` | bug,infra,rocm | develop | - |
| - | [#16543](https://github.com/ROCm/rocm-systems/pull/16543) `Move RCCL changelog entries for code merged after the ROCm 10.2.0 branch to the RCCL 2.32.3 for ROCm 10.3.0 (U` | bug,infra,rocm | develop | - |
| - | [#16544](https://github.com/ROCm/rocm-systems/issues/16544) `[runtimes] gfx950 HIP tests abort in queue-error callbacks` | rocm | ? | - |
| - | [#16545](https://github.com/ROCm/rocm-systems/pull/16545) `[rccl] NaN protocol: buffer FIFO accesses and partial store drain on gfx1250` | bug,risk,rocm | users/abreslow/nan_generic | - |
| - | [#16549](https://github.com/ROCm/rocm-systems/pull/16549) `fix(rocddi): size GFX9 queue debug backing for saved waves` | bug,rocm | develop | - |
| - | [#16550](https://github.com/ROCm/rocm-systems/issues/16550) `[rocgdb][gfx942] Postsubmit GPU tests fail across 42 files and time out after PR #16224` | bug,rocm | ? | - |
| - | [#16551](https://github.com/ROCm/rocm-systems/issues/16551) `[CI][rocr-runtime] Post-merge sync of PR #16224 fails to apply patch to ROCR-Runtime develop` | bug,infra | ? | - |
| P1 | [#16553](https://github.com/ROCm/rocm-systems/pull/16553) `fix(rocprofiler-sdk): prevent GPU reset with rocprofv3 --att --selected-regions` | bug,rocm | develop | - |
| - | [#16555](https://github.com/ROCm/rocm-systems/issues/16555) `[rocjitsu] vfio-user mode runs shader code on one host thread and pays ~10 syscalls per memory access` |  | ? | - |
| - | [#16560](https://github.com/ROCm/rocm-systems/pull/16560) `ci(amdsmi): build Rust and Go bindings in CI` | infra,rocm | develop | - |
| - | [#16563](https://github.com/ROCm/rocm-systems/pull/16563) `fix(rocprofiler-sdk): avoid dl_load_lock in per-thread state used inside runtime calls` | bug,rocm | develop | - |
| - | [#16567](https://github.com/ROCm/rocm-systems/pull/16567) `Move ROCprofiler-SDK changelog entries for code merged after the ROCm 10.2.0 branch to the Unreleased section` | bug,infra,rocm | develop | - |
| - | [#16569](https://github.com/ROCm/rocm-systems/pull/16569) `fix(rccl): [WIP] post sync 2.32.6 fixes for navi` | bug,rocm | develop | - |
| - | [#16572](https://github.com/ROCm/rocm-systems/issues/16572) `[rocjitsu] gfx942 rocjpeg and rocdecode cannot open the VA-API decoder` | rocm | ? | - |
| - | [#16574](https://github.com/ROCm/rocm-systems/pull/16574) `doc(hipFile): Move hipFile changelog entries for code merged after the ROCm 10.2.0 branch to the (Unreleased) ` | bug,infra,rocm | develop | - |
| - | [#16575](https://github.com/ROCm/rocm-systems/pull/16575) `fix(libhsa): honor default virtual reservation alignment` | bug,rocm | develop | - |
| - | [#16576](https://github.com/ROCm/rocm-systems/pull/16576) `fix(libhsa): preserve byte-sized unregistered reservations` | bug,rocm | develop | - |
| - | [#16577](https://github.com/ROCm/rocm-systems/issues/16577) `[runtimes] Preserve failed CLR prefetch command errors through HIP synchronization` | rocm | ? | - |
| - | [#16578](https://github.com/ROCm/rocm-systems/issues/16578) `[clr] hipFree and hipHostUnregister abort on interior or device-VA pointers of registered host memory` | bug | ? | - |
| - | [#16580](https://github.com/ROCm/rocm-systems/issues/16580) `[runtimes] KFD hardware exceptions use the wrong payload field order` |  | ? | - |
| - | [#16590](https://github.com/ROCm/rocm-systems/pull/16590) `fix(rocddi): decode hardware exceptions using the KFD UAPI layout` | bug,rocm | develop | - |
| - | [#16591](https://github.com/ROCm/rocm-systems/issues/16591) `[DXG] No published artifact, and a Linux build can't be done from open sources alone` | infra | ? | - |
| - | [#16594](https://github.com/ROCm/rocm-systems/pull/16594) `contrib/nccl_m2n: spread copy DIRECT over several CTAs per peer on AMD` | rocm | users/ilkosare/m2n-threaded-direct-gin-fix | - |
| - | [#16597](https://github.com/ROCm/rocm-systems/issues/16597) `[clr] hipGraphicsGLRegisterBuffer fails when libGL is loaded RTLD_LOCAL` | bug | ? | - |
| - | [#16598](https://github.com/ROCm/rocm-systems/pull/16598) `fix(clr): include the HSA status in prefetch failure logs` | bug,rocm | develop | - |
| - | [#16599](https://github.com/ROCm/rocm-systems/pull/16599) `fix(libhsa): retain a measured GPU clock map for profiling` | bug,rocm | develop | - |
| - | [#16601](https://github.com/ROCm/rocm-systems/pull/16601) `[rocjitsu] Speed up the vfio-user server's dispatch and memory paths` | perf,rocm | develop | - |
| - | [#16602](https://github.com/ROCm/rocm-systems/pull/16602) `fix(rocprofiler-sdk): hold fork-handler locks across `fork()`` | bug,rocm | develop | - |
| - | [#16604](https://github.com/ROCm/rocm-systems/issues/16604) `[rocjitsu] Race detector reports a TDM zero fill of LDS bytes that already hold zero` | bug,risk | ? | - |
| - | [#16605](https://github.com/ROCm/rocm-systems/pull/16605) `fix(rocprofiler-sdk): prevent PC sampling reference underflow during attach` | bug,rocm | develop | - |
| - | [#16606](https://github.com/ROCm/rocm-systems/pull/16606) `fix(rocJPEG): write the V plane of YUV planar output with its own pitch` | bug,rocm | develop | - |
| - | [#16607](https://github.com/ROCm/rocm-systems/pull/16607) `[rocjitsu] Share one VGPR writeback across vector memory and DS loads` | rocm | develop | - |
| - | [#16608](https://github.com/ROCm/rocm-systems/pull/16608) `[rocjitsu] Compute GLOBAL and FLAT lane addresses four lanes at a time with AVX2` | rocm | develop | - |
| - | [#16609](https://github.com/ROCm/rocm-systems/pull/16609) `[rocjitsu] Skip L2 flushes: invalidate only the caches GL0/GL1_INV and GLOBAL_INV name` | rocm | develop | - |
| - | [#16610](https://github.com/ROCm/rocm-systems/pull/16610) `[rocjitsu] Bypass L1V/L2: copy functional vector loads and stores directly to host memory` | rocm | users/yashjha123/vmem-pr1-cache-inv | - |
| - | [#16611](https://github.com/ROCm/rocm-systems/pull/16611) `[rocjitsu] Vectorized lanes: complete direct vector requests per request and as strided runs` | rocm | users/yashjha123/vmem-pr2-direct-host | - |
| - | [#16612](https://github.com/ROCm/rocm-systems/pull/16612) `[rocjitsu] Dedup reads: read broadcast and gapped vector loads once` | rocm | users/yashjha123/vmem-pr3-request-direct | - |
| - | [#16616](https://github.com/ROCm/rocm-systems/pull/16616) `[rocjitsu] Match RDNA3/4 swizzled buffer payload layout` | rocm | develop | - |
| - | [#16621](https://github.com/ROCm/rocm-systems/issues/16621) `[runtimes] HIP graph memory tests terminate with SIGSEGV using rocddi HSA` | rocm | ? | - |
| - | [#16623](https://github.com/ROCm/rocm-systems/issues/16623) `[runtimes] gfx950 default-stream graph tests return incorrect results` | rocm | ? | - |
| - | [#16625](https://github.com/ROCm/rocm-systems/issues/16625) `[runtimes] gfx90a AQL barrier child fails the normal exit check` |  | ? | - |
| P1 | [#16629](https://github.com/ROCm/rocm-systems/pull/16629) `fix(rccl): keep DDA LL128 AR/AG/RS tier choice rank-uniform under misaligned buffers` | bug,rocm | develop | - |
| - | [#16636](https://github.com/ROCm/rocm-systems/pull/16636) `fix(clr): close the code object file handle in pal::Program::setKernels` | bug,rocm | develop | - |
| - | [#16637](https://github.com/ROCm/rocm-systems/pull/16637) `fix(rocprofiler-sdk): prevent queue interposition drain hangs` | bug,rocm | develop | - |
| - | [#16638](https://github.com/ROCm/rocm-systems/pull/16638) `docs(rocprofiler-compute): Add RDNA 4 performance modelling` | perf,rocm | rocprofiler-compute-develop | - |
| P1 | [#16646](https://github.com/ROCm/rocm-systems/pull/16646) `fix(rocr): share one reserved KFD event after signal events run out` | bug | develop | - |
| - | [#16653](https://github.com/ROCm/rocm-systems/pull/16653) `[rocjitsu][consan] Separate trace and LDS prefill integration cases` | rocm | develop | - |
| - | [#16655](https://github.com/ROCm/rocm-systems/pull/16655) `[rocjitsu][consan] Prepare all kernels with bounded compilation fallback` | perf,rocm | users/hanhanW/consan-cov-pr06-e2e | - |
| P1 | [#16656](https://github.com/ROCm/rocm-systems/issues/16656) `[Issue]: rocprofiler-compute roofline: LDS peak depends on leftover LDS contents` | perf | ? | - |
| - | [#16657](https://github.com/ROCm/rocm-systems/pull/16657) `[rocjitsu][consan] Qualify application capture across native targets` | rocm | users/hanhanW/consan-cov-pr09-application-report | - |
| - | [#16658](https://github.com/ROCm/rocm-systems/pull/16658) `fix(rccl): limit AINIC AlltoAll to channels per peer that fit the pool` | bug,rocm | rccl/drop_2026-11_candidate-3 | - |
| - | [#16663](https://github.com/ROCm/rocm-systems/issues/16663) `[RCCL] Device linker: librccl carries several device images, and a static librccl.a can't be used outside its ` | infra,rocm | ? | - |
| - | [#16665](https://github.com/ROCm/rocm-systems/pull/16665) `test(rccl): keep the GraphCaptureStreamOrdering Socket test on loopback` | rocm | develop | - |
| - | [#16676](https://github.com/ROCm/rocm-systems/pull/16676) `ci(amdsmi): keep the CI summary short by excerpting logs` | infra,rocm | develop | - |
| - | [#16677](https://github.com/ROCm/rocm-systems/issues/16677) `One signal leaked at exit after freeing into a created mempool` |  | ? | - |
| - | [#16679](https://github.com/ROCm/rocm-systems/pull/16679) `[rccl] Add support for ThinLTO build` | infra,rocm | develop | - |
| - | [#16688](https://github.com/ROCm/rocm-systems/pull/16688) `fix(hip): honor HSA memory allocation and discard contracts` | bug,rocm | users/agutierr/hip-fixes-01-test-build | - |
| - | [#16690](https://github.com/ROCm/rocm-systems/pull/16690) `clr: load ROCr and comgr with dlopen by default on Linux` | rocm | develop | - |
| - | [#16695](https://github.com/ROCm/rocm-systems/pull/16695) `perf(rccl): shrink the gfx1250 CE-registered AllReduce and AllGather windows in SPX and DPX` | perf,rocm | develop | - |
| - | [#16696](https://github.com/ROCm/rocm-systems/issues/16696) `[Issue]: RCCL silently compiles out its system-scope b128 paths with compilers that lack __builtin_amdgcn_glob` | risk,rocm | ? | - |
| - | [#16697](https://github.com/ROCm/rocm-systems/pull/16697) `fix(rccl): use the system-scope b128 macros in the kernels and tests` | bug,perf,rocm | develop | - |
| - | [#16698](https://github.com/ROCm/rocm-systems/pull/16698) `Fix[amdsmi]: CPU/core handle validation for wrong-type handles` | bug,rocm | develop | - |
| - | [#16699](https://github.com/ROCm/rocm-systems/pull/16699) `fix(hip): preserve source lifetimes in multidimensional copies` | bug,rocm | users/agutierr/hip-fixes-02-memory-contracts | - |
| - | [#16700](https://github.com/ROCm/rocm-systems/pull/16700) ` fix(hip): enforce grid limits and correct constant memory reporting` | bug,rocm | users/agutierr/hip-fixes-03-copy-lifetimes | - |
| - | [#16701](https://github.com/ROCm/rocm-systems/pull/16701) ` fix(hip): correct execution context timing and resource tests` | bug,rocm | users/agutierr/hip-fixes-04-launch-metadata | - |
| - | [#16703](https://github.com/ROCm/rocm-systems/pull/16703) `fix(hip): correct image handling and EGL interoperability` | bug,rocm | users/agutierr/hip-fixes-05-events-resources | - |
| - | [#16704](https://github.com/ROCm/rocm-systems/pull/16704) `test(hip): correct math references and accuracy validation` | risk,rocm | users/agutierr/hip-fixes-06-images-interop | - |
| - | [#16705](https://github.com/ROCm/rocm-systems/pull/16705) `test(hip): restore AMD coverage and correct test assumptions` | rocm | users/agutierr/hip-fixes-07-math-accuracy | - |
| - | [#16706](https://github.com/ROCm/rocm-systems/pull/16706) `test(hip): correct performance and stress workloads` | perf,rocm | users/agutierr/hip-fixes-08-platform-coverage | - |
| - | [#16708](https://github.com/ROCm/rocm-systems/pull/16708) `feat(hsakmt): build and run libhsakmt on FreeBSD` | infra | develop | - |
| - | [#16710](https://github.com/ROCm/rocm-systems/pull/16710) `feat(rocr): build and run the HSA runtime on FreeBSD` | infra | develop | - |
| - | [#16716](https://github.com/ROCm/rocm-systems/pull/16716) `[rocjitsu] Add RDNA4 FP status for int-to-float, pack, FP8 narrow, and fix v_sqrt_f32` | bug,quant,rocm | develop | - |
| - | [#16717](https://github.com/ROCm/rocm-systems/pull/16717) `[rocjitsu] Add RDNA4 FP32 ADD/SUB/FMA/VOPD status and align Compatibility parity` | rocm | develop | - |
| - | [#16718](https://github.com/ROCm/rocm-systems/pull/16718) `ci(amdsmi): verify the install with or without a GPU.` | infra,rocm | develop | - |
| - | [#16720](https://github.com/ROCm/rocm-systems/pull/16720) `Run amdisa tests in parallel in rocjitsu CI` | infra,rocm | develop | - |
| - | [#16721](https://github.com/ROCm/rocm-systems/pull/16721) `Reduce diagnostic uploads for passing rocjitsu corpus runs` | rocm | develop | - |
| - | [#16723](https://github.com/ROCm/rocm-systems/pull/16723) `perf(rccl): don't emit line tables for device code` | perf,rocm | develop | - |
| P0 | [#16725](https://github.com/ROCm/rocm-systems/pull/16725) `fix(rccl): use one peermem/DMA-BUF rule for RMA and GIN proxies` | bug,rocm | develop | - |
| - | [#16726](https://github.com/ROCm/rocm-systems/pull/16726) `feat(rccl): add device data mover with GIN Anvil SDMA backend` | rocm | develop | - |
| - | [#16727](https://github.com/ROCm/rocm-systems/pull/16727) `[rocjitsu] Share RDNA 3 bit-exact entry points and qualify RDNA 3.5 for mode 2` | rocm | develop | - |
| - | [#16728](https://github.com/ROCm/rocm-systems/issues/16728) `[rocjitsu] gfx942 rocprofv3 aborts with "Function not implemented" (ENOSYS), failing rocprofiler-sdk and rocpr` | rocm | ? | - |
| - | [#16729](https://github.com/ROCm/rocm-systems/pull/16729) `fix(amdsmi): restage Python package when its sources change` | bug,rocm | develop | - |
| - | [#16730](https://github.com/ROCm/rocm-systems/issues/16730) `[Issue]: ROCm SMI lib crashes with the iGPU Ryzen 5 5600G on linux with amdgpu` | bug,rocm | ? | - |
| - | [#16731](https://github.com/ROCm/rocm-systems/issues/16731) `[hip-tests][host-ASan] gfx90a atomic/RTC tests skip with missing assembly file and fail in CTest` | rocm | ? | - |
| - | [#16732](https://github.com/ROCm/rocm-systems/issues/16732) `[host-ASan] gfx90a LeakSanitizer reports fail test jobs after the llvm #5405 pin` | infra | ? | - |
| P0 | [#16733](https://github.com/ROCm/rocm-systems/pull/16733) `fix(rccl): batch P2P only for collectives with rank-uniform per-peer sizes` | bug,rocm | develop | - |
| P1 | [#16737](https://github.com/ROCm/rocm-systems/pull/16737) `fix(rccl) : add separate protocol buffers in DDA` | bug,rocm | develop | - |
| - | [#16742](https://github.com/ROCm/rocm-systems/pull/16742) `[AILITOOLS-299] amdsmi: stop hwmon sensor lookups from throwing out_of_range` | rocm | develop | - |
| - | [#16743](https://github.com/ROCm/rocm-systems/pull/16743) `[rocjitsu] Tensor DMA rows: move dense tensor DMA rows directly between host memory and LDS` | rocm | users/yashjha123/vmem-pr4-overhead | - |
| - | [#16746](https://github.com/ROCm/rocm-systems/pull/16746) `fix(clr): resolve library kernels per device` | bug,perf,rocm | develop | - |
| - | [#16754](https://github.com/ROCm/rocm-systems/issues/16754) `[Issue]: RCCL send/recv alltoallv with uneven sizes hangs on multi-node gfx950 when P2P batching and PXN are b` | bug,rocm | ? | - |
| - | [#16756](https://github.com/ROCm/rocm-systems/pull/16756) `ci(rocprofiler-systems): Update docker images to support 10.x ROCm installs` | infra,rocm | develop | - |
| P1 | [#16758](https://github.com/ROCm/rocm-systems/issues/16758) `[CLR] hipMemcpyToSymbol rejects hipMemcpyDefault` | bug | ? | - |
| - | [#16760](https://github.com/ROCm/rocm-systems/pull/16760) `ROCM-34749 - Use DMA node 2 for sdma queue` | rocm | develop | - |
| - | [#16762](https://github.com/ROCm/rocm-systems/pull/16762) `[rocjitsu] Vectorize CDNA4 E8M0 MFMA scaling and hoist scale VGPR reads` | quant,rocm | develop | - |
| - | [#16763](https://github.com/ROCm/rocm-systems/issues/16763) `rocdbgapi: linked-list move-assignment operators have no return statement` |  | ? | - |
| - | [#16764](https://github.com/ROCm/rocm-systems/issues/16764) `rocprofiler-sdk: get_config_perf_counters() reads a temporary config instead of the global one` |  | ? | - |
| - | [#16765](https://github.com/ROCm/rocm-systems/issues/16765) `libhsakmt virtio: GL handle register closes the caller's fd, which ROCr closes again` |  | ? | - |
| - | [#16766](https://github.com/ROCm/rocm-systems/pull/16766) `fix(rocdbgapi): return *this from linked-list move-assignment` | bug | develop | - |
| - | [#16767](https://github.com/ROCm/rocm-systems/pull/16767) `fix(rocprofiler-sdk): use the global config for perf counter list` | bug,perf | develop | - |
| - | [#16768](https://github.com/ROCm/rocm-systems/pull/16768) `[rccl] test: add GIN-SDMA collectives to rccl-UnitTestsMicroCollectives` | rocm | develop | - |
| - | [#16783](https://github.com/ROCm/rocm-systems/pull/16783) `[rocjitsu][fi] Discover source-bound ordinary acquire operations` | rocm | develop | - |
| - | [#16785](https://github.com/ROCm/rocm-systems/pull/16785) `[rocjitsu][fi] Mutate qualified CDNA5 ordinary load addresses` | rocm | users/hanhanW/fi-task-04-pr08-function-extents | - |
| - | [#16786](https://github.com/ROCm/rocm-systems/pull/16786) `[rocjitsu][fi] Enable RDNA4 ordinary acquire address mutation` | rocm | users/hanhanW/fi-task-04-pr10-ordinary-cdna5 | - |
| - | [#16787](https://github.com/ROCm/rocm-systems/pull/16787) `[rocjitsu][fi] Add CDNA3 and CDNA4 ordinary acquire address recipes` | rocm | users/hanhanW/fi-task-04-pr11-ordinary-rdna4 | - |
| - | [#16788](https://github.com/ROCm/rocm-systems/pull/16788) `[rocjitsu][fi] Support RDNA3 ordinary acquire address mutation` | rocm | users/hanhanW/fi-task-04-pr12-ordinary-cdna43 | - |
| P1 | [#16790](https://github.com/ROCm/rocm-systems/issues/16790) `[Issue]: `__half2{int,uint,short,ushort,ll,ull}_{rd,rn,ru}` ignore their rounding mode and truncate toward zer` | risk | ? | - |
| - | [#16793](https://github.com/ROCm/rocm-systems/issues/16793) `[Issue] RCCL multi-arch ASAN build fails linking librccl.so: ld.lld unknown relocation (0)` | bug,infra,rocm | ? | - |
| - | [#16795](https://github.com/ROCm/rocm-systems/pull/16795) `feat(rocprofiler-compute): Add JAX backend to ML API tracing` | infra,rocm | rocprofiler-compute-develop | - |
| - | [#16796](https://github.com/ROCm/rocm-systems/issues/16796) `[Issue]: amdsmi_vram_info_t::vram_bit_width on MI300X returns wrong value of 2048, should be 8192` | rocm | ? | - |
| - | [#16798](https://github.com/ROCm/rocm-systems/issues/16798) `[Issue]: amdsmi_get_pcie_info segfaults in ROCm 10.2 on MI300X` | bug,risk,rocm | ? | - |
| - | [#16805](https://github.com/ROCm/rocm-systems/pull/16805) `Register OpenCL vendor ICD with system loader` |  | develop | - |
| P1 | [#16806](https://github.com/ROCm/rocm-systems/pull/16806) `testintel: fix defect in EvaluateAST::evaluate (created by gobhardw (@bgopesh))` | bug,rocm | develop | - |
| - | [#16810](https://github.com/ROCm/rocm-systems/pull/16810) `fix(rccl): limit AINIC AlltoAll to channels per peer that fit the pool (develop)` | bug,rocm | develop | - |
| - | [#16811](https://github.com/ROCm/rocm-systems/issues/16811) `[rocjitsu] GCC 13 stringop-overflow error blocks rccl_tcp_bootstrap_test in TheRock ASAN debug builds` | risk | ? | - |
| - | [#16812](https://github.com/ROCm/rocm-systems/pull/16812) `test(rocdbgapi): add feature test infrastructure` | rocm | develop | - |
| - | [#16814](https://github.com/ROCm/rocm-systems/pull/16814) `ref(rocSHMEM): Add clang-format config and reformat the tree, #AIROCSHMEM-507` | rocm | develop | - |
| - | [#16815](https://github.com/ROCm/rocm-systems/pull/16815) `fix(rocprofiler-compute): complete gfx1100 counter coverage` | bug,rocm | rocprofiler-compute-develop | - |
| - | [#16816](https://github.com/ROCm/rocm-systems/pull/16816) `[RCCL][TUNING] Tune hierarchical LSA AllGather (backport #15464)` | perf,rocm | release/bkc/therock-10.3-20261117 | - |
| - | [#16820](https://github.com/ROCm/rocm-systems/pull/16820) `fix(rocprofiler-sdk): filter memory allocation tracing by its own operation` | bug,rocm | develop | - |
| - | [#16823](https://github.com/ROCm/rocm-systems/pull/16823) `Increase rocjitsu dashboard loading concurrency to 32` | rocm | develop | - |
| - | [#16828](https://github.com/ROCm/rocm-systems/pull/16828) `Update amdgpu-windows-interop wkmi: 13c58a970b5d341fbec279f9626522daf0ac5c89` | rocm | develop | - |
| - | [#16829](https://github.com/ROCm/rocm-systems/pull/16829) `[rocjitsu][consan] Retain capture ownership across application images` | rocm | users/hanhanW/consan-cov-pr07-all-kernels | - |
| - | [#16830](https://github.com/ROCm/rocm-systems/pull/16830) `[rocjitsu][consan] Report owning coverage for all supplied application images` | rocm | users/hanhanW/consan-cov-pr08-catalog-runtime | - |
| - | [#16832](https://github.com/ROCm/rocm-systems/issues/16832) `feat(rocprofiler-sdk): kernel replay ` | perf | ? | - |
| - | [#16835](https://github.com/ROCm/rocm-systems/pull/16835) `feat(rocr): select XNACK mode via DRM VM STALLING_FAULT ioctl …` | rocm | amd-unified-interface | - |
| - | [#16841](https://github.com/ROCm/rocm-systems/issues/16841) `[CLR] hipMemcpyDtoHAsync <= 16 KiB not host-visible before later stream work` | bug | ? | - |
| - | [#16842](https://github.com/ROCm/rocm-systems/pull/16842) `feat(rccl): add RCCL_AINIC_SQ_CMB to place AINIC send queues in CMB or host memory [no-behavior-change]` | bug,rocm | develop | - |
| P1 | [#16853](https://github.com/ROCm/rocm-systems/issues/16853) `[Issue]: HIP graphs make GROMACS slower` | perf,rocm | ? | - |
| - | [#16854](https://github.com/ROCm/rocm-systems/pull/16854) `fix(rocprofiler-compute): Pick the lowest roofline ceiling as the kernel limiter` | bug,perf,rocm | rocprofiler-compute-develop | - |
| - | [#16871](https://github.com/ROCm/rocm-systems/pull/16871) `test(rocprofiler-compute): Add roofline AI coverage test for all memory levels` | perf,rocm | rocprofiler-compute-develop | - |
| - | [#16873](https://github.com/ROCm/rocm-systems/pull/16873) `chore(rocprofiler-sdk): Update rocprofv3 tests to test otf2 from rocpd` | rocm | develop | - |
| - | [#16874](https://github.com/ROCm/rocm-systems/issues/16874) `[rocjitsu] Add Dataflow arithmetic semantics` |  | ? | - |
| - | [#16875](https://github.com/ROCm/rocm-systems/pull/16875) `refactor(rccl): merge GIN-SDMA enumerators in rcclAddonAlgos_t` | rocm | develop | - |
| P1 | [#16877](https://github.com/ROCm/rocm-systems/pull/16877) `feat(clr): add HIP_POINTER_ATTRIBUTE_AMD_DMABUF_OFFSET` | rocm | develop | - |
| - | [#16879](https://github.com/ROCm/rocm-systems/pull/16879) `rocprofiler-sdk revert performance optimization due to new flaky test` | perf,rocm | develop | - |
| - | [#16882](https://github.com/ROCm/rocm-systems/pull/16882) `[rocjitsu] Calibrate gfx950 BF16 DOT2 and F16/BF16/FP8 MFMA & SMFMAC exact modes` | quant,rocm | develop | - |
| P1 | [#16885](https://github.com/ROCm/rocm-systems/pull/16885) `fix(rocr): fix IPC socket name collision across pid namespaces` | bug,rocm | develop | - |
| - | [#16886](https://github.com/ROCm/rocm-systems/issues/16886) `[Issue]: hipIpcGetMemHandle failed : invalid argument  in concurrent rccl containers` | rocm | ? | - |
| - | [#16891](https://github.com/ROCm/rocm-systems/pull/16891) `[rocprofiler] Parse integer expressions in CTF enum values` |  | develop | - |
| - | [#16893](https://github.com/ROCm/rocm-systems/pull/16893) `Add v2 version for some of the Graph API functions` | rocm | develop | - |
| - | [#16898](https://github.com/ROCm/rocm-systems/pull/16898) `docs(hipfile):: Update documentation for NFSoRDMA / NVMeoF support.` | rocm | develop | - |
| - | [#16899](https://github.com/ROCm/rocm-systems/pull/16899) `perf(rccl): DDA Broadcast LL one-shot over IPC on gfx950 and gfx942` | perf,rocm | develop | - |
| P0 | [#16900](https://github.com/ROCm/rocm-systems/issues/16900) `[rocprofiler-sdk] Host crash (SIGSEGV / heap corruption) when replaying a HIP graph without syncing and >~16k ` | bug,risk,rocm | ? | - |
| - | [#16904](https://github.com/ROCm/rocm-systems/pull/16904) `fix(hsakmt): Drop the reference a rejected re-registration took` | bug,rocm | develop | - |
| - | [#16905](https://github.com/ROCm/rocm-systems/pull/16905) `fix(hsakmt): Cancel an SVM revoke only when the grant covers its GPUs` | bug,rocm | develop | - |
| - | [#16906](https://github.com/ROCm/rocm-systems/pull/16906) `fix(hsakmt): Reinitialise the SVM revoke sync objects after fork` | bug,rocm | develop | - |
| - | [#16907](https://github.com/ROCm/rocm-systems/pull/16907) `fix(hsakmt): Release the reservation and the buffer object on IPC import errors` | bug,infra,rocm | develop | - |
| - | [#16908](https://github.com/ROCm/rocm-systems/issues/16908) `[Issue]: RCCL's gfx1250 waveStore16() does not compile with assertion-enabled clang, nor at -O0` | rocm | ? | - |
| - | [#16909](https://github.com/ROCm/rocm-systems/pull/16909) `fix(rccl): bind waveStore16's cache policy to a constexpr variable` | bug,perf,rocm | develop | - |
| - | [#16911](https://github.com/ROCm/rocm-systems/pull/16911) `ci(rocprofiler-systems): add ROCm 10.1 build entries for Ubuntu 22.04…` | infra,rocm | users/dgaliffi/update-ci-dockers | - |
| P1 | [#16913](https://github.com/ROCm/rocm-systems/pull/16913) `perf(rccl): per-arch single-node Broadcast Ring LL ceiling that scales with channels and hops` | perf,quant,rocm | develop | - |
| - | [#16918](https://github.com/ROCm/rocm-systems/pull/16918) `[RCCL] Add hierarchical ReduceScatter for gfx1250 partition mode (backport #15647)` | rocm | users/bdoganca/backport-15464-hier-ag-tuning | - |
| - | [#16923](https://github.com/ROCm/rocm-systems/pull/16923) `perf(rccl): address the DDA IPC LL region through the peer table` | perf,rocm | users/pvallem/bc-single-node-ll | - |
| P1 | [#16924](https://github.com/ROCm/rocm-systems/pull/16924) `perf(rccl): DDA LL one-shot for small AllReduce and ReduceScatter over IPC on gfx950 and gfx942` | perf,rocm | users/pvallem/dda-ipc-ll-region | - |
| - | [#16926](https://github.com/ROCm/rocm-systems/pull/16926) `ci(hipfile): Remove template expansions from workflow run blocks` | infra,rocm | develop | - |
| - | [#16932](https://github.com/ROCm/rocm-systems/pull/16932) `feat(rccl): Add TDM support to hierarchical RS kernel` | perf,rocm | develop | - |
| - | [#16934](https://github.com/ROCm/rocm-systems/pull/16934) `Users/ggottipa amd/fix torch scalar args collection` | bug,rocm | rocprofiler-compute-develop | - |
| - | [#16935](https://github.com/ROCm/rocm-systems/pull/16935) `fix(rocdbgapi): Allow 1250-strict code object running on 1250` | bug,rocm | develop | - |
| - | [#16936](https://github.com/ROCm/rocm-systems/pull/16936) `perf(rccl): two-phase DDA Broadcast over IPC on gfx950 and gfx942` | perf,rocm | users/pvallem/bc-single-node-ll | - |
| - | [#16937](https://github.com/ROCm/rocm-systems/pull/16937) `(doc) Fix broken links` | bug,rocm | develop | - |
| - | [#16938](https://github.com/ROCm/rocm-systems/pull/16938) `[docs/10.2.0] Fix broken links and backport wording changes` | bug,rocm | docs/10.2.0 | - |
| - | [#16940](https://github.com/ROCm/rocm-systems/pull/16940) `[docs/10.0.0] Fix broken links` | bug,rocm | docs/10.0.0 | - |
| - | [#16943](https://github.com/ROCm/rocm-systems/pull/16943) `fix(rocprof-sys): skip tail-call main exit points when inserting finalize snippet` | bug,infra,rocm | develop | - |
| - | [#16945](https://github.com/ROCm/rocm-systems/pull/16945) `[rocjitsu] Support source-lane controls in exact gfx942 MFMA` | rocm | develop | - |
| - | [#16946](https://github.com/ROCm/rocm-systems/issues/16946) `[Issue] rocprofiler-systems thread-limit-exhausted-binary-rewrite fails on gfx942: expected thread \|2027>>> ro` | rocm | ? | - |
| - | [#16952](https://github.com/ROCm/rocm-systems/pull/16952) `perf(rccl): single-node Broadcast Ring LL128 window on gfx942` | perf,rocm | users/pvallem/bc-ring-ll-ceiling | - |
| - | [#16958](https://github.com/ROCm/rocm-systems/pull/16958) `chore(deps): bump the github-actions group across 1 directory with 32 updates` | infra | develop | - |
| P0 | [#16960](https://github.com/ROCm/rocm-systems/pull/16960) `fix(rccl): share the Copy Engine proxy stream on every architecture` | bug,rocm | develop | - |
| - | [#16961](https://github.com/ROCm/rocm-systems/pull/16961) `perf(rccl): bank the DDA IPC scratch to skip the trailing barrier` | perf,rocm | users/pvallem/perf5-i8-ll-ipc | - |
| - | [#16969](https://github.com/ROCm/rocm-systems/pull/16969) `test(rccl): run the DDA IPC LL one-shot suites in the test_runner configs` | rocm | users/pvallem/perf5-i8-ll-ipc | - |
| - | [#16970](https://github.com/ROCm/rocm-systems/pull/16970) `test(rocprofiler-systems): reduce sampling frequency and raise timeout for tracing test` | rocm | develop | - |
| - | [#16973](https://github.com/ROCm/rocm-systems/pull/16973) `fix(rocr-runtime): link libdrm_amdgpu, which the runtime calls directly` | bug | develop | - |
| - | [#16976](https://github.com/ROCm/rocm-systems/issues/16976) `[rocr-runtime]: libhsa-runtime64 uses libdrm_amdgpu without linking it` |  | ? | - |

### tokenspeed — Merged / closed (153 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| - | [#3142](https://github.com/lightseekorg/tokenspeed/issues/3142) `[Bug] Failed weight updates leave inference enabled without memory saver` |  | ? | - |
| - | [#3224](https://github.com/lightseekorg/tokenspeed/pull/3224) `perf(engram): sort and dedup large MXFP8 host-table gathers` | perf,quant | main | - |
| - | [#3255](https://github.com/lightseekorg/tokenspeed/pull/3255) `feat(scheduler): fill the budget a holding prefill chunk leaves` |  | main | - |
| - | [#3312](https://github.com/lightseekorg/tokenspeed/pull/3312) `perf(gdn): optimized FlashInfer backend when ReplaySSM chain is disabled` | nvidia,perf | main | - |
| - | [#3328](https://github.com/lightseekorg/tokenspeed/issues/3328) `[Feature] Bound fatal rank shutdown when synchronous logging blocks` |  | ? | - |
| - | [#3381](https://github.com/lightseekorg/tokenspeed/pull/3381) `perf(ple): optimize rank-local host gather and verify state writes` | perf | main | - |
| - | [#3394](https://github.com/lightseekorg/tokenspeed/pull/3394) `feat(pd): let a prefill compute before its decode allocation (opt-in)` |  | main | - |
| - | [#3421](https://github.com/lightseekorg/tokenspeed/pull/3421) `feat(cache): share one Host L2 pool across prefill ranks` | perf | main | - |
| P1 | [#3460](https://github.com/lightseekorg/tokenspeed/pull/3460) `fix(gfx950): stop recompiling rel-MHA prefill kernels per batch size` | bug,perf,rocm | main | - |
| - | [#3523](https://github.com/lightseekorg/tokenspeed/pull/3523) `fix(eagle4): accept the decode_monokernel key startup sets on draft configs` | bug | main | - |
| - | [#3527](https://github.com/lightseekorg/tokenspeed/pull/3527) `feat: enable projection TP for Kimi-K3.1 DSA` |  | main | - |
| - | [#3582](https://github.com/lightseekorg/tokenspeed/pull/3582) `perf(gdn): defer recurrent replay into the next verification step` | perf | main | - |
| - | [#3588](https://github.com/lightseekorg/tokenspeed/pull/3588) `perf(moe): run Kimi-K3 NVFP4 SiTU experts on FlashInfer's CuTe DSL MoE` | nvidia,perf,quant | main | - |
| - | [#3594](https://github.com/lightseekorg/tokenspeed/pull/3594) `perf(moe): tune Qwen3.8 TP1 decode experts on tile 32 from 65 to 512 rows` | perf | main | - |
| - | [#3595](https://github.com/lightseekorg/tokenspeed/pull/3595) `perf(gdn): write q, k and v from the CuTe prefill convolution` | perf | main | - |
| - | [#3600](https://github.com/lightseekorg/tokenspeed/pull/3600) `fix(gdn): plan chunk indices for every chunk size from the host length hint` | bug | main | - |
| - | [#3601](https://github.com/lightseekorg/tokenspeed/pull/3601) `fix(eagle-harness): refuse chain cost measurements narrower than 16 tokens` | bug,perf | main | - |
| P1 | [#3606](https://github.com/lightseekorg/tokenspeed/pull/3606) `perf(amd): run head dim 256 MHA decode on the gfx950 Gluon kernel` | perf,rocm | main | - |
| - | [#3615](https://github.com/lightseekorg/tokenspeed/pull/3615) `ci(kimi-k3.1): gate AMD on the documented DSpark KVP8 recipe with an agentic replay` | infra,rocm | main | - |
| - | [#3635](https://github.com/lightseekorg/tokenspeed/pull/3635) `feat(kda): retain SSM history across verify rounds` |  | main | - |
| - | [#3645](https://github.com/lightseekorg/tokenspeed/pull/3645) `perf(dcp): merge and project K3.1's KVP decode partials in one CuTe DSL launch` | perf | main | - |
| P0 | [#3649](https://github.com/lightseekorg/tokenspeed/pull/3649) `fix(amd): Gluon Petit stage-1 tile thresholds at EP4 for DeepSeek V4.1 Flash` | bug,rocm | main | - |
| - | [#3651](https://github.com/lightseekorg/tokenspeed/pull/3651) `refactor(comm): add gather and scatter projections for owner rows` |  | main | - |
| - | [#3652](https://github.com/lightseekorg/tokenspeed/pull/3652) `build: update tokenspeed-mooncake to 0.3.13.post20261119` | infra,perf | main | - |
| P1 | [#3654](https://github.com/lightseekorg/tokenspeed/pull/3654) `perf(fp8): read block-FP8 activation scales in the quantizer's layout` | perf,quant | main | - |
| - | [#3656](https://github.com/lightseekorg/tokenspeed/pull/3656) `feat(qwen4-exp): support configurable PLE table layouts and NUMA-aware host allocation` |  | main | - |
| - | [#3657](https://github.com/lightseekorg/tokenspeed/pull/3657) `fix(pd): acknowledge Decode cache registrations before using a route` | bug,perf | main | - |
| - | [#3658](https://github.com/lightseekorg/tokenspeed/pull/3658) `fix(pd): revoke a dead writer's access instead of pinning Decode pages` | bug | main | - |
| - | [#3659](https://github.com/lightseekorg/tokenspeed/pull/3659) `perf(dsa): run the head-sharded KVP decode on the Prims-TS core` | perf | main | - |
| - | [#3660](https://github.com/lightseekorg/tokenspeed/pull/3660) `perf(dsa): score and select KVP decode index candidates in two CuTe DSL launches` | perf | main | - |
| - | [#3661](https://github.com/lightseekorg/tokenspeed/pull/3661) `perf(cache): align Host L2 for opt-in host registration` | perf | main | - |
| - | [#3662](https://github.com/lightseekorg/tokenspeed/pull/3662) `perf(comm): fuse scatter projections' GEMM with their reduce-scatter` | perf | main | - |
| - | [#3663](https://github.com/lightseekorg/tokenspeed/pull/3663) `fix(dflash): guard Iris import on unsupported platforms` | bug | main | - |
| - | [#3664](https://github.com/lightseekorg/tokenspeed/pull/3664) `fix(l3): allow cache clears while retaining in-flight I/O buffers` | bug,perf | main | - |
| - | [#3665](https://github.com/lightseekorg/tokenspeed/pull/3665) `perf(kda): replace binary prefill with FlashInfer CuTe kernels` | nvidia,perf | main | - |
| - | [#3667](https://github.com/lightseekorg/tokenspeed/pull/3667) `feat(ascend): suspend and resume ACL graphs with torch-npu-memory-saver` |  | main | - |
| - | [#3668](https://github.com/lightseekorg/tokenspeed/pull/3668) `perf(comm): store transpose projections' outputs in their owners' rows` | perf | main | - |
| - | [#3670](https://github.com/lightseekorg/tokenspeed/pull/3670) `feat: count successful peer READ bytes by holder memory tier` |  | main | - |
| P1 | [#3672](https://github.com/lightseekorg/tokenspeed/pull/3672) `perf(fp8): write FP8 token-group scales in each consumer's layout` | perf,quant | main | - |
| - | [#3673](https://github.com/lightseekorg/tokenspeed/issues/3673) `[Bug] reload-forward targets other engines and succeeds with no workers` |  | ? | - |
| - | [#3675](https://github.com/lightseekorg/tokenspeed/pull/3675) `perf(muse-spark): gfx950 decode gates its output in the kernel; TP4 Lamport two-shot` | perf,rocm | main | - |
| - | [#3676](https://github.com/lightseekorg/tokenspeed/pull/3676) `perf(dsa): run Kimi-K3.1's fused decode front under a KVP placement` | perf | main | - |
| P0 | [#3678](https://github.com/lightseekorg/tokenspeed/pull/3678) `perf(muse-spark): wide MXFP4 MoE prefill tiles and regrouped decode route tiles on gfx950` | perf,quant,rocm | main | - |
| P1 | [#3679](https://github.com/lightseekorg/tokenspeed/pull/3679) `fix(amd): MXFP4 MoE GEMMs compile once across token counts; scale reader in the Iris tests` | bug,quant,rocm | main | - |
| - | [#3680](https://github.com/lightseekorg/tokenspeed/pull/3680) `perf(dcp): gather the KVP decode top-k's scores as float words in one hop` | perf | main | - |
| - | [#3681](https://github.com/lightseekorg/tokenspeed/pull/3681) `docs(recipes): add the Inkling 2 Mini recipe` |  | main | - |
| - | [#3682](https://github.com/lightseekorg/tokenspeed/pull/3682) `feat(model): day 0 support for Inkling 2 Mini` |  | main | - |
| - | [#3683](https://github.com/lightseekorg/tokenspeed/pull/3683) `perf(muse-spark): fused pre-expert gather serves up to 320 rows on gfx950` | perf,rocm | main | - |
| P1 | [#3684](https://github.com/lightseekorg/tokenspeed/pull/3684) `perf(attention): gfx950 grouped extend takes the 8-wave tile for FP8 key and value caches` | perf,quant,rocm | main | - |
| - | [#3685](https://github.com/lightseekorg/tokenspeed/pull/3685) `feat(muse-spark): int8-block16 payloads for the owned-row prefill collectives` | quant | main | - |
| - | [#3686](https://github.com/lightseekorg/tokenspeed/pull/3686) `feat(muse-spark): owned rows follow the prefill chunk size on gfx950` | rocm | main | - |
| - | [#3689](https://github.com/lightseekorg/tokenspeed/pull/3689) `feat(scheduler): bound how long overdue prompts suspend the decode interval; bound a prompt's chunk yields` |  | main | - |
| - | [#3690](https://github.com/lightseekorg/tokenspeed/pull/3690) `perf(amd): gfx950 router launches and the Iris column gather compile their variants at startup` | perf,rocm | main | - |
| - | [#3691](https://github.com/lightseekorg/tokenspeed/pull/3691) `perf(kimi-k3): share target cache planes with sliding drafts` | perf | main | - |
| P1 | [#3692](https://github.com/lightseekorg/tokenspeed/pull/3692) `perf(attention): gfx950 unsplit extend places work-groups by KV head for every grid` | perf,rocm | main | - |
| - | [#3693](https://github.com/lightseekorg/tokenspeed/pull/3693) `feat(muse-spark): owned attention output via heads all-to-all` |  | main | - |
| - | [#3694](https://github.com/lightseekorg/tokenspeed/pull/3694) `feat: add cache recovery observations and bounded debug retractions` | perf | main | - |
| - | [#3695](https://github.com/lightseekorg/tokenspeed/pull/3695) `feat(disk): add a local SSD tier below the Host cache` | perf | main | - |
| - | [#3696](https://github.com/lightseekorg/tokenspeed/pull/3696) `feat: Support peer cache compatibility and device-planned Host regions` | perf | main | - |
| - | [#3698](https://github.com/lightseekorg/tokenspeed/pull/3698) `fix(sampling): wait for the PDL producer in the fused Top-K/Top-P kernels` | bug,perf | main | - |
| P0 | [#3699](https://github.com/lightseekorg/tokenspeed/pull/3699) `fix(gfx950): gated decode reduces heads in the separate gated norm's order at every head count` | bug,rocm | main | - |
| - | [#3700](https://github.com/lightseekorg/tokenspeed/pull/3700) `perf(amd): MI355X TunableOp rows for Muse Spark GEMMs keep the default bits` | perf,rocm | main | - |
| P0 | [#3702](https://github.com/lightseekorg/tokenspeed/pull/3702) `fix(quantization): MXFP4 quantizers bias the scale exponent before narrowing it to uint8` | bug,quant | main | - |
| - | [#3703](https://github.com/lightseekorg/tokenspeed/pull/3703) `test(gfx950): extend work-group placement runs every block and head once` | rocm | main | - |
| P1 | [#3704](https://github.com/lightseekorg/tokenspeed/pull/3704) `perf(amd): one compiled binary per KV-arena kernel; no compile on the first decode graph replay` | perf,rocm | main | - |
| - | [#3705](https://github.com/lightseekorg/tokenspeed/pull/3705) `chore(deps): update tokenspeed-smg and gRPC dependency pins` | infra,perf | main | - |
| - | [#3706](https://github.com/lightseekorg/tokenspeed/pull/3706) `fix(ci): avoid unused multicast setup in MegaMoE graph UT` | bug,infra | main | - |
| - | [#3707](https://github.com/lightseekorg/tokenspeed/pull/3707) `ci: coordinate nightly package publication` | infra | main | - |
| - | [#3708](https://github.com/lightseekorg/tokenspeed/pull/3708) `ci: include engine in biweekly stable releases` | infra | main | - |
| - | [#3709](https://github.com/lightseekorg/tokenspeed/pull/3709) `test: allow an already pinned stable engine fixture` | infra | main | - |
| - | [#3710](https://github.com/lightseekorg/tokenspeed/pull/3710) `docs: update README` |  | main | - |
| P1 | [#3711](https://github.com/lightseekorg/tokenspeed/pull/3711) `perf(amd): BF16 Gluon GEMMs for the Muse Spark pre-expert projection at 9-128 rows on gfx950` | perf,rocm | main | - |
| P1 | [#3712](https://github.com/lightseekorg/tokenspeed/pull/3712) `feat(muse-spark): FP8 QKV projection in decode on gfx950 (--dense-fp8-small-m qkv)` | quant,rocm | main | - |
| - | [#3713](https://github.com/lightseekorg/tokenspeed/pull/3713) `perf(cache): lift the FlatKV parent cap with int64 QSA write slots` | perf | main | - |
| - | [#3714](https://github.com/lightseekorg/tokenspeed/pull/3714) `fix(inkling2): guard Iris imports on Ascend` | bug | main | - |
| P1 | [#3715](https://github.com/lightseekorg/tokenspeed/pull/3715) `fix(loader): dummy weights get their values before post-processing` | bug | main | - |
| P0 | [#3716](https://github.com/lightseekorg/tokenspeed/pull/3716) `fix(amd): split the TunableOp file into an architecture file and a device file, and warn when GEMMs run untune` | bug,perf,rocm | main | - |
| - | [#3717](https://github.com/lightseekorg/tokenspeed/pull/3717) `perf(residual): run SM107 fused HC on split-K 16 tiles at 17-64 rows` | nvidia,perf | main | - |
| - | [#3719](https://github.com/lightseekorg/tokenspeed/pull/3719) `perf(dspark): fuse the K3 draft's all-reduce into its boundary norms` | perf | main | - |
| - | [#3720](https://github.com/lightseekorg/tokenspeed/pull/3720) `perf(mla): project a KVP decode's values as the CuTe MLA merge combines them` | perf | main | - |
| - | [#3722](https://github.com/lightseekorg/tokenspeed/pull/3722) `perf(dsa): absorb the owned KVP decode query beside the top-k` | perf | main | - |
| - | [#3724](https://github.com/lightseekorg/tokenspeed/pull/3724) `perf(layernorm): normalize eight gated RMSNorm rows per program and loop row blocks at prefill sizes` | perf | main | - |
| - | [#3725](https://github.com/lightseekorg/tokenspeed/pull/3725) `perf(qsa): overlap FP8 operand conversion and attention` | perf,quant | main | - |
| - | [#3726](https://github.com/lightseekorg/tokenspeed/pull/3726) `perf(dsa): take the token-major KVP decode query from the score gather` | perf | main | - |
| - | [#3727](https://github.com/lightseekorg/tokenspeed/pull/3727) `fix(moe): register FP8 block MoE kernels only where they run` | bug,perf,quant | main | - |
| - | [#3730](https://github.com/lightseekorg/tokenspeed/pull/3730) `fix(attention): hold the output gate without pinning it in prefill graphs` | bug | main | - |
| - | [#3731](https://github.com/lightseekorg/tokenspeed/pull/3731) `perf(dwdp): submit peer weight copies in bounded batches` | perf | main | - |
| P1 | [#3733](https://github.com/lightseekorg/tokenspeed/pull/3733) `fix(kernel): compute rmsnorm gated sigmoid row offsets in int64` | bug,perf | main | - |
| - | [#3736](https://github.com/lightseekorg/tokenspeed/pull/3736) `feat(attention): expose model operations through backend composites` |  | main | - |
| - | [#3737](https://github.com/lightseekorg/tokenspeed/pull/3737) `feat: share the live peer port per node and use configured model revisions` |  | main | - |
| - | [#3738](https://github.com/lightseekorg/tokenspeed/pull/3738) `fix(pd): reject duplicate active bootstrap rooms with 409` | bug | main | - |
| - | [#3739](https://github.com/lightseekorg/tokenspeed/pull/3739) `feat(moe): add FlashInfer MXFP4 MegaMoE support` | nvidia,quant | main | - |
| P1 | [#3740](https://github.com/lightseekorg/tokenspeed/pull/3740) `fix(gdn): apply beta after KKT accumulation` | bug | main | - |
| - | [#3742](https://github.com/lightseekorg/tokenspeed/pull/3742) `feat(dflash): sample base DFLASH block proposals under --enable-speculative-sampling` |  | main | - |
| - | [#3743](https://github.com/lightseekorg/tokenspeed/pull/3743) `feat: add native EPD encoder metrics and model observation hooks` |  | main | - |
| - | [#3744](https://github.com/lightseekorg/tokenspeed/pull/3744) `fix(control): emit terminal abort on prefill NaN` | bug,risk | main | - |
| - | [#3746](https://github.com/lightseekorg/tokenspeed/pull/3746) `fix(cache): drop clean Host entries before dirty ones in write-back placement` | bug,perf | main | - |
| - | [#3747](https://github.com/lightseekorg/tokenspeed/pull/3747) `fix(residual): keep fused HC workspaces in the memory saver's workspace region` | bug,perf | main | - |
| - | [#3749](https://github.com/lightseekorg/tokenspeed/pull/3749) `perf(muse-spark): own NVIDIA forward rows from 2048 tokens` | nvidia,perf | main | - |
| - | [#3750](https://github.com/lightseekorg/tokenspeed/pull/3750) `perf(moe): launch one finalize program per row once column programs fill the GPU` | perf | main | - |
| - | [#3751](https://github.com/lightseekorg/tokenspeed/pull/3751) `fix(client): close local streams on explicit cancellation` | bug | main | - |
| - | [#3754](https://github.com/lightseekorg/tokenspeed/pull/3754) `feat(dsa): add BF16 paged scoring for SM90` | nvidia | main | - |
| P0 | [#3755](https://github.com/lightseekorg/tokenspeed/pull/3755) `perf(k3.1): fuse and speed up the c1 decode's small DSA and KDA kernels on gfx950` | perf,rocm | main | - |
| - | [#3757](https://github.com/lightseekorg/tokenspeed/pull/3757) `revert: use job-local Triton caches for AMD unit tests` | rocm | main | - |
| P1 | [#3759](https://github.com/lightseekorg/tokenspeed/pull/3759) `perf(amd): multi-request FP8 extend launches share CUs from two rounds of work-group pairs on gfx950` | perf,quant,rocm | main | - |
| P1 | [#3760](https://github.com/lightseekorg/tokenspeed/pull/3760) `feat(mha): serve head dim 256 through the gfx950 Gluon extend` | rocm | main | - |
| P1 | [#3762](https://github.com/lightseekorg/tokenspeed/pull/3762) `perf(mla): stop splitting short and near-average decode requests` | perf | main | - |
| - | [#3763](https://github.com/lightseekorg/tokenspeed/pull/3763) `feat(scheduler): owe the prefill/decode interval only above a decode count` |  | main | - |
| - | [#3766](https://github.com/lightseekorg/tokenspeed/pull/3766) `fix(pd): admit deferred prefill without decode announcements` | bug | main | - |
| - | [#3769](https://github.com/lightseekorg/tokenspeed/pull/3769) `feat(cache): add dependency-aware GDS retention across cache tiers` | perf | main | - |
| - | [#3771](https://github.com/lightseekorg/tokenspeed/pull/3771) `perf(dflash): bound the draft DeepSeek YaRN table to serving positions` | perf | main | - |
| - | [#3773](https://github.com/lightseekorg/tokenspeed/pull/3773) `perf(npu): accumulate packed row offsets in int32` | perf | main | - |
| - | [#3774](https://github.com/lightseekorg/tokenspeed/pull/3774) `docs(engine): refresh stale README and rank-process descriptions` |  | main | - |
| P0 | [#3777](https://github.com/lightseekorg/tokenspeed/pull/3777) `perf(amd): EP4 MXFP4 expert route tiles hold 32 routes from 96 rows on gfx950` | perf,quant,rocm | main | - |
| - | [#3780](https://github.com/lightseekorg/tokenspeed/pull/3780) `feat(kda): share the retained-history count across KDA layers` |  | main | - |
| - | [#3781](https://github.com/lightseekorg/tokenspeed/pull/3781) `feat(peer): progress single-member KV reads independently of forwards` |  | main | - |
| - | [#3784](https://github.com/lightseekorg/tokenspeed/pull/3784) `perf(runtime): batch checkpoint metadata uploads` | perf | main | - |
| P1 | [#3787](https://github.com/lightseekorg/tokenspeed/pull/3787) `feat(quantization): add FP8 block W8A16 execution` | quant | main | - |
| - | [#3788](https://github.com/lightseekorg/tokenspeed/pull/3788) `feat(engine): return request timing metadata on terminal outputs` |  | main | - |
| - | [#3789](https://github.com/lightseekorg/tokenspeed/pull/3789) `feat(metrics): report request-level PD handoff outcomes and latency` | perf | main | - |
| - | [#3791](https://github.com/lightseekorg/tokenspeed/pull/3791) `fix(ascend): bind MLA cache geometry during runtime setup` | bug,perf | main | - |
| - | [#3792](https://github.com/lightseekorg/tokenspeed/pull/3792) `perf(kda): copy verify history records into shared memory on 64-row window tiles` | perf | main | - |
| P0 | [#3795](https://github.com/lightseekorg/tokenspeed/pull/3795) `fix(state): bound source and destination page indices in prefill state kernels` | bug,perf | main | - |
| - | [#3797](https://github.com/lightseekorg/tokenspeed/pull/3797) `fix(cache): release the graph probe arena before rebind` | bug,infra,perf | main | - |
| - | [#3798](https://github.com/lightseekorg/tokenspeed/pull/3798) `fix(loader): retry transient Hugging Face Hub errors` | bug | main | - |
| - | [#3799](https://github.com/lightseekorg/tokenspeed/pull/3799) `build: replace xgrammar with tokenspeed-xgrammar` | infra,perf | main | - |
| - | [#3801](https://github.com/lightseekorg/tokenspeed/issues/3801) `[Question] Expected model support list for Ascend NPU` |  | ? | - |
| - | [#3806](https://github.com/lightseekorg/tokenspeed/pull/3806) `fix(grammar): enable LongCat reasoning token accounting` | bug | main | - |
| - | [#3808](https://github.com/lightseekorg/tokenspeed/pull/3808) `feat(disk,peer,scheduler): harden SSD KV tier and peer prefix sharing for large-scale clusters` | quant | main | - |
| - | [#3809](https://github.com/lightseekorg/tokenspeed/pull/3809) `feat(peer): support kvp/tp for peer prefix sharing` |  | main | - |
| - | [#3810](https://github.com/lightseekorg/tokenspeed/pull/3810) `feat(model-loader): add Run:ai Model Streamer support for local and object-store safetensors` |  | main | - |
| - | [#3816](https://github.com/lightseekorg/tokenspeed/pull/3816) `fix(comm): recycle Lamport packet epochs at wraparound` | bug | dev/rel261126 | - |
| - | [#3819](https://github.com/lightseekorg/tokenspeed/pull/3819) `perf(qsa): reuse PrimTS metadata and generalize fused hyperconnections` | perf | main | - |
| - | [#3820](https://github.com/lightseekorg/tokenspeed/pull/3820) `fix(control): acknowledge metadata demotion before the next forward` | bug | dev/rel261126 | - |
| - | [#3825](https://github.com/lightseekorg/tokenspeed/pull/3825) `fix(client): close request streams on abort` | bug | main | - |
| - | [#3828](https://github.com/lightseekorg/tokenspeed/pull/3828) `perf(startup): reduce headless launcher overhead` | perf | main | - |
| - | [#3832](https://github.com/lightseekorg/tokenspeed/pull/3832) `feat: support head-sharded sliding-window drafts in peer prefix reads` |  | main | - |
| - | [#3835](https://github.com/lightseekorg/tokenspeed/pull/3835) `feat(peer): support Disk-tier peer prefix sharing for v1 TP/KVP` |  | main | - |
| - | [#3840](https://github.com/lightseekorg/tokenspeed/pull/3840) `build: release tokenspeed-mla 2.0.13` | infra,perf | main | - |
| - | [#3841](https://github.com/lightseekorg/tokenspeed/pull/3841) `build: require tokenspeed-mla 2.0.13` | infra,perf | main | - |
| - | [#3845](https://github.com/lightseekorg/tokenspeed/pull/3845) `perf(kda): skip non-recording CTA stores and redundant 128-row L2 prefetches in CuTe verify kernels` | perf | main | - |
| - | [#3853](https://github.com/lightseekorg/tokenspeed/pull/3853) `test(runtime): fix metrics relay PYTHONPATH and TorchMemorySaverAdapter device arg` | bug | main | - |
| - | [#3854](https://github.com/lightseekorg/tokenspeed/pull/3854) `fix(shared-l2): serve the owner's request loop inside one block_on` | bug | main | - |
| - | [#3860](https://github.com/lightseekorg/tokenspeed/pull/3860) `test(agentic): add the Kimi K3 AgentX DWDP16 + DEP16 disaggregated recipe` |  | main | - |
| - | [#3862](https://github.com/lightseekorg/tokenspeed/pull/3862) `feat(numerics): support model-owned policies for the rl-bitwise contract` |  | main | - |
| - | [#3864](https://github.com/lightseekorg/tokenspeed/pull/3864) `feat(peer): Decouple TP8/KVP8 peer-prefix lookup from scheduler forward execution` |  | main | - |
| - | [#3865](https://github.com/lightseekorg/tokenspeed/pull/3865) `feat(peer): support device-only Decode prefix sharing without Host L2` |  | main | - |
| - | [#3867](https://github.com/lightseekorg/tokenspeed/pull/3867) `feat(npu): add HBM-staged batched SDMA Host cache transfer` | perf | main | - |
| - | [#3869](https://github.com/lightseekorg/tokenspeed/pull/3869) `perf(startup): reduce headless launcher overhead` | perf | dev/rel261126 | - |
| - | [#3870](https://github.com/lightseekorg/tokenspeed/pull/3870) `perf(metadata): gather decode pages by request row` | perf | main | - |
| - | [#3876](https://github.com/lightseekorg/tokenspeed/pull/3876) `feat(npu,dwdp): support NPU-only online weight updates and memory saver for peer weights` |  | main | - |
| - | [#3882](https://github.com/lightseekorg/tokenspeed/pull/3882) `test(cache): stub StagingBuffer and warmup in host executor unit tests` | perf | main | - |
| - | [#3888](https://github.com/lightseekorg/tokenspeed/pull/3888) `test(cudagraph): give the probe-arena stub view a real cache contract` | perf | main | - |

### tokenspeed — Open / submitted (44 items)

| # | item | tags | base | claim |
| --- | --- | --- | --- | --- |
| P0 | [#3655](https://github.com/lightseekorg/tokenspeed/pull/3655) `fix(sampling): count a chain's earlier draft tokens in triton_full verify penalties` | bug | main | - |
| - | [#3723](https://github.com/lightseekorg/tokenspeed/pull/3723) `perf(grammar): render reasoning structural-tag skeletons once` | perf | main | - |
| - | [#3732](https://github.com/lightseekorg/tokenspeed/pull/3732) `feat(metrics): export per-request PD phase timings` |  | main | - |
| - | [#3734](https://github.com/lightseekorg/tokenspeed/pull/3734) `feat(dsv41): support W4A8 PD on RTX 6000D (SM120)` | nvidia | main | - |
| P1 | [#3741](https://github.com/lightseekorg/tokenspeed/pull/3741) `perf(eagle4): add draft decode monokernel` | perf | main | - |
| P1 | [#3752](https://github.com/lightseekorg/tokenspeed/pull/3752) `perf(moe): keep the gfx1250 one-launch route to 1024 tokens when it q…` | perf,rocm | main | - |
| - | [#3756](https://github.com/lightseekorg/tokenspeed/pull/3756) `fix: apply client aborts while cache recovery is pending` | bug,perf | main | - |
| - | [#3758](https://github.com/lightseekorg/tokenspeed/pull/3758) `feat: observe actual request execution and verification` |  | main | - |
| P1 | [#3761](https://github.com/lightseekorg/tokenspeed/pull/3761) `fix(compile-monitor): serialize Gluon constexpr objects by cache key` | bug,perf,rocm | main | - |
| - | [#3764](https://github.com/lightseekorg/tokenspeed/pull/3764) `test(ci/npu): add CPU-only unit tests for the NPU phase runner` | infra | main | - |
| P1 | [#3767](https://github.com/lightseekorg/tokenspeed/pull/3767) `fix(sampling): verify each request of a mixed-filter batch against the DFlash2 draft q by its own filter kind` | bug | main | - |
| P1 | [#3772](https://github.com/lightseekorg/tokenspeed/pull/3772) `feat(amd): Gluon draft-tree decode over BF16 and FP8 E4M3 KV on gfx950` | quant,rocm | main | - |
| P1 | [#3775](https://github.com/lightseekorg/tokenspeed/pull/3775) `feat(cache): compose peer and shared L3 restores into Device cache` | perf | main | - |
| P1 | [#3778](https://github.com/lightseekorg/tokenspeed/pull/3778) `perf(amd): skinny BF16 GEMM for Muse Spark TP8 verify-row projections on gfx950` | perf,rocm | main | - |
| P1 | [#3783](https://github.com/lightseekorg/tokenspeed/pull/3783) `fix(qsa): wait for the last O stage on every cluster rank before freeing TMEM` | bug | main | - |
| - | [#3786](https://github.com/lightseekorg/tokenspeed/pull/3786) `fix(cache): size and replay the Qwen GDN verify window for model-free DUMMY drafts` | bug,perf | main | - |
| - | [#3804](https://github.com/lightseekorg/tokenspeed/pull/3804) `fix(client): retain control reply ownership after cancellation` | bug | main | - |
| P0 | [#3805](https://github.com/lightseekorg/tokenspeed/pull/3805) `feat(attention): add MXFP4 KV cache for paged MHA` | perf,quant | main | - |
| - | [#3812](https://github.com/lightseekorg/tokenspeed/pull/3812) `fix(model-loader): chunk sub-16-bit dummy weight initialization` | bug | main | - |
| - | [#3814](https://github.com/lightseekorg/tokenspeed/pull/3814) `fix(comm): gate NVLS multicast reachability on device multicast support` | bug | main | - |
| - | [#3817](https://github.com/lightseekorg/tokenspeed/pull/3817) `fix(kimi-k3): fall back to all-reduce in K3MoeTailComm without NVLS multicast` | bug | main | - |
| - | [#3822](https://github.com/lightseekorg/tokenspeed/pull/3822) `fix(dflash2): absorb MLA kv_b_proj in post_load_weights for dummy loading` | bug | main | - |
| - | [#3823](https://github.com/lightseekorg/tokenspeed/pull/3823) `feat(scheduler): add request-aware block allocation with O(1) occupancy index` |  | main | - |
| - | [#3824](https://github.com/lightseekorg/tokenspeed/pull/3824) `feat(pd): route decode state shards across cache owners` | perf | main | - |
| - | [#3826](https://github.com/lightseekorg/tokenspeed/pull/3826) `fix(runtime): manage breakable graph storage across memory release` | bug,infra | main | - |
| - | [#3827](https://github.com/lightseekorg/tokenspeed/pull/3827) `perf(kernel): use row-wise gather for decode page lookup` | perf | main | - |
| - | [#3830](https://github.com/lightseekorg/tokenspeed/pull/3830) `fix(runtime): admit decode graphs for independent DP replicas` | bug | main | - |
| P1 | [#3833](https://github.com/lightseekorg/tokenspeed/pull/3833) `fix(kernel): avoid Triton serving-time recompilations for strides, layer flags, and warmup buckets` | bug,perf,rocm | main | - |
| P1 | [#3834](https://github.com/lightseekorg/tokenspeed/pull/3834) `fix(kernel): drop no-op smem_floor from FusedVerifyWindow compile cache key` | bug,perf | main | - |
| - | [#3836](https://github.com/lightseekorg/tokenspeed/pull/3836) `fix(kernel): warm smaller power-of-two Prims-TS DSA buckets at startup` | bug,perf | main | - |
| - | [#3838](https://github.com/lightseekorg/tokenspeed/pull/3838) `feat(kimi-k3): support TP+EP and DEP with MegaMoE` |  | main | - |
| P1 | [#3839](https://github.com/lightseekorg/tokenspeed/pull/3839) `feat(kimi-k3): support sliding-window MLA draft group for DFlash2 with KVP/DCP` |  | main | - |
| - | [#3842](https://github.com/lightseekorg/tokenspeed/pull/3842) `fix(dflash2): enable MLA block prefill graphs and chunked fused KV write` | bug,perf | main | - |
| P0 | [#3846](https://github.com/lightseekorg/tokenspeed/pull/3846) `fix(sampling): sample top-p-only rows from their exact nucleus on triton` | bug,rocm | main | - |
| - | [#3847](https://github.com/lightseekorg/tokenspeed/pull/3847) `fix(warmup): warm short MLA prologue extend and prefill-only block draft` | bug | main | - |
| - | [#3863](https://github.com/lightseekorg/tokenspeed/pull/3863) `perf(dsv41): vectorize prefill metadata/workspace dispatch and warm MXFP8 buckets` | perf,quant | main | - |
| - | [#3868](https://github.com/lightseekorg/tokenspeed/pull/3868) `feat: enable narrowing prefill CUDA graphs under attention DP` | nvidia | main | - |
| - | [#3873](https://github.com/lightseekorg/tokenspeed/pull/3873) `perf(prefill): fuse DFlash2 MLA context KV, skip mid-chunk drafts, pack DCP indexer gather` | perf | main | - |
| P1 | [#3879](https://github.com/lightseekorg/tokenspeed/pull/3879) `perf(dcp): size KVP decode float exchange dynamically up to 16 MiB` | bug,perf | main | - |
| P0 | [#3886](https://github.com/lightseekorg/tokenspeed/pull/3886) `feat(kv-cache): MXFP4 MLA latent KV cache for Kimi-K3.1 DSA sparse MLA on gfx950` | perf,quant,rocm | main | - |
| - | [#3890](https://github.com/lightseekorg/tokenspeed/pull/3890) `feat(dsv41): GPU-HBM peer-sharded Engram, packed scale gather, and async prefetch` | quant | main | - |
| - | [#3894](https://github.com/lightseekorg/tokenspeed/pull/3894) `feat(deepseek): add BF16 MegaGate routing and direct MegaMHC staging` |  | main | - |
| - | [#3897](https://github.com/lightseekorg/tokenspeed/pull/3897) `fix(shared_l2): enable zmq.IPV6 on OwnerConnection REQ sockets` | bug | main | - |
| - | [#3898](https://github.com/lightseekorg/tokenspeed/pull/3898) `perf(dspark): fuse sampled DSpark Markov softmax, renorm, scatter, and sampling` | perf | main | - |
