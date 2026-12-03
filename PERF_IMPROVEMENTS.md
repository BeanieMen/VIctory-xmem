# VIctory performance improvements

Bench: FSR4 Quality 1440p to 4K, no framegen, RX 6800 XT, nort (RT off), 4 min of frames after warmup.
Reference (clean env, full clocks): 17.9 avg / 9.8 1% low (run 20261203-200746).
Original baseline: 17.5 avg / 9.7 1% low (run 20261203-190711).
Rule: PASS needs the gain repeated unless it is over ~5%; defaults only change on PASS.

| # | Change | Verdict | Delta | Why |
|---|--------|---------|-------|-----|
| 1 | AddressHash for root/sweep tables (712406d) | PASS, kept | ~0% at 4K | CPU-only hash win; bench is GPU-bound, helps CPU-bound 1080p play |
| 2 | Unwatched-refresh gate VICTORY_UNWATCHED_EVERY (5d8e336) | PASS, kept (opt-in, default 1) | 0% | code path cold at bench settings (heap_buffer_passes=0); N>1 needs a cutscene check before any claim |
| 3 | LATE_MOST 512 + LATE_FENCE=1 (knob 58b7ae0) | FAIL, reverted to defaults | avg +1% noise, lows 9.8 to 8.5 | GPU stalls inside lists; queue depth and late fence are not the limit |
| 4 | BVH-aware UAV-barrier skip (6fcf1c3) | PASS, kept | avg ~0%, lows +0.3 (noise) | skips full-GPU barrier when BVH untouched; RT path mostly cold at nort |
| 5 | Stop forcing nosam (0390c05, d23017a) | PASS, made default | avg 17.9 to 18.4-18.7 (+3-4.5%), lows +0.4-0.7 | resizable-BAR path active; two consecutive runs above reference |
| 6 | Sweep full-drain interval 1500 to 8000 ms | TESTING | - | drain ~1 frame in 27 lands in the 1% low; longer interval, memory-growth watch |
| 7 | Memory bundle B6: PAGES_SEEN=1 + MOVE_MB=128 + PASS_MS=200 + CARD_KEPT_MB=9216 | SPLIT: avg PASS, lows FAIL (not shipped as-is) | avg 19.4 (+8% vs ref 17.9), 1% low 9.1 (-7%) | residency knobs give the avg; MOVE_MB=128 holds the page-write guard about 4x longer and lands in the lows. Use MOVE_MB=64 |
| 8 | B7 full stack at 872f711: bvh v4 + relay/late-wait priority (0001) + jobs batched take (0002) + translator priority (0003) + card page-job barrier narrowing + counted-loop (wrap-safe, TRANSLATOR_VERSION 14) + heaps dedup (0006) + um_all4 (off) + MOVE_MB=64 + the memory knobs | PASS (one run, LOG=info; repeat pending) | avg 20.2 / 1% low 10.7 (run 20261203-214203): +12.8% avg, +9.2% lows vs ref 17.9/9.8; +15.4% / +10.3% vs original 17.5/9.7 | stacked on request, so no per-patch attribution. Only wait left is "256 lists in the air" (GPU backpressure, about 22 ms/frame). Relay read-backs and lists 2.48 ms/frame |
| 9 | B8: B7 plus VICTORY_MEMO=1 (0008b) and priority gates POOL/HEAP_SYNC/AHEAD/XMA (0004, 0007, 0009, 0010) at 210fbd9, 2-min measured run | PASS for memo (see 10-11) | avg 20.8 / lows 11.5 (2-min run 20261203-215143) | memo needs a screenshot check for builder/BVH glitches; bisect via the gates if it regresses |
| 10 | B9: B8 with VICTORY_MEMO off (priority gates on) | A/B control | avg 20.6 / 1% low 10.2, lowest 10.9 (run 20261203-215659) | the four priority gates alone are neutral vs B7 (within noise) |
| 11 | Memo fast path (0008b, VICTORY_MEMO=1) | PASS, repeated | B8 20.8/11.5 and B10 20.6/11.4 (lowest 15.0 and 14.4) vs memo-off B9 20.6/10.2 (lowest 10.9): lows +12%, avg unchanged | skips the builder's repeated work, which removes the worst-second stalls. Made default on, VICTORY_MEMO=0 turns it off. Screen check for builder/BVH glitches still owed |
| 12 | B11: um_all4 knobs STRIKE_DECAY=1 + PAGE_SWAP=1 + PAGE_ADAPTIVE=1 on top of the memo-default stack, 2 min | FAIL (not promoted) | avg 20.7 / 1% low 10.6, lowest 11.9 (run 20261203-220824) vs B10 20.6/11.4, lowest 14.4 | avg unchanged, lows lower. "warm pages left in RAM" settled counts barely moved (pool 7: 800 to 781, pool 15: 903 to 887), so decay does not free the settled pages. Knobs stay off |
| - | GPU clock pinning theory | NOT A BUG | - | 2485 MHz at 95-99% busy under load; 500 MHz was idle downclock |
| - | LATE_LOW wakeup batching | DROPPED | - | waits are few and long (~3/frame, 22 ms), not many and short |
| - | Present-path trim, list.rs UAV elision | DROPPED | - | nothing redundant / unverifiable (patch-prep) |
| - | Barrier joining "restore" | NO-OP | - | already unconditional since 2773fdf |
| - | Memory-residency knobs (CARD_KEPT, PAGE_MOVE_MB, RESERVE) | QUEUED | - | strongest stall-inside-lists lead; log lines needed first |


## External audit candidates (user-supplied, 49 items, triaged 2026-12-03)

Source: an outside code audit of the perf branch. Every claim is a hypothesis until read in code. Status: DONE = already in tree, INFLIGHT = being benched, QUEUED = credible, will bench, HOLD = needs a reviewer or a diag first, REJECTED = with reason. Context: the bench is GPU-bound at 4K (about 22 ms/frame of "256 lists in the air"), so CPU-side items mostly help the lows, not the average.

| # | Item | Status | Why |
|---|------|--------|-----|
| 1 | NULL UAV barrier on any buffer barrier (list.rs barrier) | HOLD | same site as the earlier list.rs elision that was dropped as unverifiable; vkd3d culls some barriers already; needs the reviewer on correctness |
| 2 | Unconditional UAV barrier in list::sync | HOLD | same as 1, and it is a console sync so narrowing can change ordering |
| 3 | waits::after always widens to ALL_SHADING | HOLD | verify the Asked bits first; ordering risk |
| 4 | wait_for_all (SYNC_ALL) right after COPY_DEST to COPY_SOURCE in place_copy/place_source | INFLIGHT, VICTORY_PLACE_TRIM=1 (off by default) in B12 | confirmed in code at host/place.rs 276 and 340; the transition already orders the copy; needs a check that the global barrier is not covering placed-resource aliasing |
| 5 | uav_barrier before UAV to INDIRECT_ARGUMENT transition in indirect.rs | INFLIGHT, VICTORY_INDIRECT_TRIM=1 (off by default) in B12 | confirmed at indirect.rs 617-624; batch.rs already runs without it |
| 6 | ambient.rs global barriers and 16-thread group | REJECTED for now | only active when the ambient stand-in is on; not on in the bench |
| 7 | unbatched ensure_state barriers | QUEUED | CPU-side, small |
| 8 | extra RENDER_TARGET/COPY_DEST hops on the 4K back buffer | HOLD | possible DCC cost on the 4K target every frame; needs the present path read |
| 9 | route compute queues to a host compute queue | REJECTED for now | large change, ordering risk, GPU already saturated |
| 10 | CARD_KEPT 12 GiB cap | DONE | VICTORY_CARD_KEPT_MB knob (bcce184), 9216 used in B6 to B10. Making 9216 the default is QUEUED |
| 11 | CROWDED never cleared | REJECTED | the flag is never cleared, but the existing diag line shows w_crowd=0 in every pool in B8 and B11, so no page is stuck by it in this workload |
| 12 | adaptive / decay / swap off by default | FAIL (B11) | tested, see row 12 above; knobs stay off. 800-900 warm pages per big pool stay in RAM as settled (CPU strikes), decay does not release them |
| 13 | tick() builds vectors on non-pass ticks | QUEUED | CPU-side, trivial |
| 14 | RUN 1 MiB cap and MOVING write lock | HOLD | ties to the MOVE_MB guard that hurt lows in B6; test with care |
| 15 | 3 GiB render-target reservation, 20 s settle | QUEUED | cheap knob if it is one |
| 16 | between() bypasses card_pool | QUEUED | with 4 |
| 17 | unpooled 64 KiB upload buffers in card::add | QUEUED | CPU-side |
| 18 | per-page card::record dispatches | DONE (part) | barrier narrowing in 22437d2; fresh-page CopyBufferRegion is the open extension |
| 19 | COPY queue for uploads | REJECTED for now | large change |
| 20 | send::take gap coalescing | HOLD | needs a measurement |
| 21 | vectorize digest() | QUEUED | CPU-side |
| 22 | per-mip detile on refresh | QUEUED | CPU-side |
| 23 | update_free latches NOT_WATCHED | HOLD | needs a log to show it happens |
| 24 | REST 5 s pool retention, zeroing | HOLD | memory-growth risk |
| 25 | s_barrier over-fenced | HOLD, shader reviewer | correctness risk on LDS barriers |
| 26 | double fence around atomics | HOLD, shader reviewer | correctness risk |
| 27 | opt::WIDE off | HOLD, shader reviewer | the off default was deliberate; needs a diff of what it breaks |
| 28 | scalar cbufferLoadLegacy | QUEUED | shader |
| 29 | DOM_LOADS off, weak folding | HOLD, shader reviewer | as 27 |
| 30 | no fast-math flags | REJECTED for now | changes float results; quality risk |
| 31 | legacy_fmad unconditional expansion | QUEUED | shader, mirrors legacy_mul fast path |
| 32 | NAN_GUARD bloat | HOLD | quality tradeoff, user decision |
| 33 | trig_turns and exact rcp | REJECTED for now | accuracy risk |
| 34 | NonUniform waterfall loops | HOLD, shader reviewer | high potential, needs a uniformity proof |
| 35 | double load on _d16 loads | QUEUED | shader |
| 36 | begin_guarded fragmentation | QUEUED | shader |
| 37 | guarded readfirstlane expansion | HOLD | needs the wave-size check |
| 38 | UDiv in norm_quotient | QUEUED | shader |
| 39 | redundant root rebinds | QUEUED | CPU-side, per-draw, could help lows |
| 40 | copystat global allocator always on | QUEUED | confirmed at copystat.rs 384; gating it loses the diag counters in bench builds, so measure with and without |
| 41 | descriptor mirror locks pending first | QUEUED | CPU-side |
| 42 | VIEWS global RwLock | HOLD | larger refactor |
| 43 | pipeline queue notify_all and polling | QUEUED | CPU-side |
| 44 | redundant CheckFeatureSupport | QUEUED | trivial |
| 45 | xasync / dstorage lock churn | HOLD | not on the render path |
| 46 | describe() allocations | QUEUED | CPU-side |
| 47 | scratch allocations | QUEUED | CPU-side |
| 48 | SipHash on hot maps | DONE (part) | AddressHash for root/sweep tables (712406d); the rest is QUEUED |
| 49 | fat LTO, target-cpu=native, PGO | QUEUED | build-flag test, quality-neutral; needs a baseline rebuild comparison |

Order after B10: (a) default VICTORY_MEMO on and CARD_KEPT 9216, (b) um_all4 knob A/B (12), (c) CROWDED counter then fix (11), (d) place.rs and indirect.rs barrier removals (4, 5) after reviewer eyes, (e) build flags (49), (f) CPU-side batch (7, 13, 39, 41, 43).


## Status checklist (2026-12-03 22:30 IST)

Legend: ✅ pass / done, ❌ fail / rejected, ➖ neutral, ⏳ testing or queued, 🔒 env-gated off by default. Visual check of the B8-B12 runs: CLEAN (no flicker, no odd geometry), reported by the user.

### Benched
- ✅ AddressHash root/sweep tables (712406d): default on, ~0% at 4K (CPU-bound only)
- ✅ nosam off / resizable BAR (0390c05, d23017a): default on, +3-4.5% avg
- ✅ Memo fast path 0008b: default on (VICTORY_MEMO=0 turns off), lows +12%, repeated twice, visually clean
- ✅ Memory bundle PAGES_SEEN=1, PASS_MS=200, CARD_KEPT_MB=9216, MOVE_MB=64: avg +4-5%, applied via bench env
- ❌ MOVE_MB=128 (B6): avg up, 1% low 9.1, not shipped
- ❌ LATE_MOST 512 + LATE_FENCE=1: lows worse, reverted
- ❌ um_all4 DECAY+SWAP+ADAPTIVE (B11): lows down, stay off 🔒
- ➖ Priority gates POOL / HEAP_SYNC / AHEAD / XMA (0004, 0007, 0009, 0010): neutral, 🔒 off
- ➖ PLACE_TRIM + INDIRECT_TRIM (B12, audit 4/5): 20.8/11.6 vs 20.6/11.4, neutral, 🔒 off
- ✅ BVH-aware UAV barrier skip (6fcf1c3): kept, RT cold at nort
- ✅ Unwatched-refresh gate (5d8e336): kept, default 1, 0% here
- ✅ B7 stack (jobs batched take, translator priority, card page-job barrier narrowing, counted-loop v14, heaps dedup, thin priority): 20.2/10.7 vs ref 17.9/9.8, default on
- ⏳ Fat LTO + target-cpu=native (audit 49): B13 running, uncommitted
- ⏳ Sweep full-drain interval 1500 to 8000 ms: testing
- ❌ GPU clock pinning theory: not a bug. LATE_LOW batching, present-path trim: dropped

### Default on
- AddressHash, nosam off, memo, jobs batched take, translator priority, heaps dedup, card barrier narrowing, counted-loop, BVH skip, lane poll (0005)

### Env-gated, off by default
- 🔒 PAGE_MOVE_MB, PAGES_SEEN, PAGE_PASS_MS, CARD_KEPT_MB (bench env only)
- 🔒 POOL / HEAP_SYNC / AHEAD / XMA priority
- 🔒 um_all4 knobs, PLACE_TRIM, INDIRECT_TRIM
- 🔒 UNWATCHED_EVERY>1
- 🔒 VICTORY_BARRIER_FENCE (audit 25): ported, uncommitted, not yet compiled or benched
- ⏳ UAV_DEDUP and BARRIER_NARROW (audit 3): patches in hand, not yet ported

### Audit candidates (49)
- ✅ done: 10 (CARD_KEPT knob), 18 part, 48 part
- ⏳ testing: 4, 5 (B12 neutral), 25 (ported, gated), 49 (B13)
- ⏳ queued: 7, 13, 15, 16, 17, 21, 22, 28, 31, 35, 36, 38, 39, 40, 41, 43, 44, 46, 47
- ⏳ queued, patch in hand: 3 (viable, union rule, reviewer before default-on), NULL-UAV dedup (new)
- 🔍 measure first: 34 (nonuniform diag)
- HOLD: 1 (do not narrow, bvh relies on it), 2 (needs flag decoding), 8, 14, 20, 23, 24, 26 (likely N/A, BVH builder off), 32 (user decision), 37, 42, 45
- ❌ rejected: 6, 9, 11 (w_crowd=0), 12 (B11 fail), 19, 27 (WIDE worthless), 29 rest, 30, 33

### Audit items 1-49, one line each
✅ done/in tree | ➖ neutral | ❌ fail/rejected | ⏳ queued/testing | 🔍 measure first | ⏸ hold
- ⏸ 1 NULL UAV barrier in barrier(): do NOT narrow, bvh v3 relies on it; only dedupe consecutive NULL barriers (patch in hand, gated)
- ⏸ 2 UAV barrier in sync(): needs flag decoding first, risky
- ⏳ 3 waits::after widens to ALL_SHADING: viable with union rule, patch in hand, reviewer before default-on
- ➖ 4 SYNC_ALL after COPY_DEST->SOURCE: PLACE_TRIM neutral in B12, off
- ➖ 5 UAV barrier before INDIRECT_ARG transition: INDIRECT_TRIM neutral in B12, off
- ❌ 6 ambient.rs barriers: not active in bench
- ⏳ 7 unbatched ensure_state barriers: CPU, small
- ⏸ 8 extra RT/COPY_DEST hops on 4K back buffer: read present path first
- ❌ 9 host compute queue: big, ordering risk, GPU saturated
- ✅ 10 CARD_KEPT cap: knob done (bcce184), 9216 in bench env
- ❌ 11 CROWDED never cleared: w_crowd=0 everywhere
- ❌ 12 adaptive/decay/swap: B11 fail, stay off
- ⏳ 13 tick() vectors: CPU, trivial
- ⏸ 14 RUN 1 MiB cap / MOVING lock: tied to MOVE_MB, hurt lows in B6
- ⏳ 15 3 GiB RT reservation / 20 s settle
- ⏳ 16 between() bypasses card_pool
- ⏳ 17 unpooled 64 KiB upload buffers
- ✅ 18 per-page card::record: partly done (22437d2); fresh-page copy open
- ❌ 19 COPY queue for uploads: big change
- ⏸ 20 send::take gap coalescing: needs measurement
- ⏳ 21 vectorize digest()
- ⏳ 22 per-mip detile on refresh
- ⏸ 23 update_free NOT_WATCHED: needs a log
- ⏸ 24 REST 5 s retention: memory-growth risk
- ⏳ 25 s_barrier over-fenced: ported gated (VICTORY_SHADER_OPT bit 256), built, not benched, visual check needed
- ⏸ 26 double fence around atomics: likely N/A (BVH builder off)
- ❌ 27 opt::WIDE: worthless
- ⏳ 28 scalar cbufferLoadLegacy: shader
- ❌ 29 DOM_LOADS/folding: rest rejected; DOM_LOADS A/B via SHADER_OPT=191 queued (B14)
- ❌ 30 fast-math flags: quality risk
- ⏳ 31 legacy_fmad expansion: shader
- ⏸ 32 NAN_GUARD bloat: user decision, quality tradeoff
- ❌ 33 trig_turns/exact rcp: accuracy risk
- 🔍 34 NonUniform waterfall: diag-measure first, audit fix unsafe
- ⏳ 35 double load on _d16 loads: shader
- ⏳ 36 begin_guarded fragmentation: shader
- ⏸ 37 guarded readfirstlane: wave-size check (lanes 32/64)
- ⏳ 38 UDiv in norm_quotient: shader
- ⏳ 39 redundant root rebinds: CPU per-draw, may help lows
- ⏳ 40 copystat allocator: measure with/without
- ⏳ 41 descriptor mirror locks: CPU
- ⏸ 42 VIEWS RwLock: big refactor
- ⏳ 43 pipeline queue notify_all/polling: CPU
- ⏳ 44 redundant CheckFeatureSupport: trivial
- ⏸ 45 xasync/dstorage locks: off render path
- ⏳ 46 describe() allocations: CPU
- ⏳ 47 scratch allocations: CPU
- ✅ 48 SipHash hot maps: partly done (AddressHash 712406d)
- ❌ 49 fat LTO + native: B13 20.6/10.9, lowest 8.8, no gain, reverted

### In flight / queued (22:30 IST)
- ⏳ B14: VICTORY_SHADER_OPT=191 (DOM_LOADS) warm vs warm, run twice, first is cold
- ⏳ B15: barrier-fence (audit 25, SHADER_OPT bit 256), built, plus visual check of barrier compute passes
- ⏳ Port UAV_DEDUP and BARRIER_NARROW (audit 3), gated off; reviewer before default-on
- ⏳ Diag run: waits Groups/frame breakdown, Syncs count, Shader.nonuniform_handles sum (audit 34)
- ⏳ CPU batch: 7, 13, 39, 41, 43, 46, 47; shader batch: 28, 31, 35, 36, 38; 40 with/without; 15, 16, 17, 21, 22
- ⏳ Sweep drain 8000 ms test


### Dec 4 00:20 IST - late-night session (all 2-min measured, memo stack CARD_KEPT_MB=9216, on-screen i3)

- Control (memo stack, CoreCtrl raised power limit kept): 20.8 avg / 11.5 1% low
- UAV dedup + barrier narrow (items 1 dedupe + 3, VICTORY_UAV_DEDUP=1 + VICTORY_BARRIER_NARROW=1): 20.5/11.5 - FAIL/neutral, both stay off (0258040, 7b825ca)
- Diag timeline run (RT_STAMPS+PASS_SAMPLE+PORT_TIMES+CARD_SPANS): 15.6/8.3 (instrumentation cost ~25%, proportions valid)
  - GPU 92% busy, 2439 MHz, 114 W of 248 W, mem controller 25% - raw shader-work bound
  - Per frame: compute shaders 26.1 ms (41%), mesh draws 11.5 (18%), classic draws 6.3 (10%), FSR4 upscale 1.2 (2%), texture uploads 1.0, BVH walkers 0.3
  - No single heavy pass: top compute shaders 0.7-1.6 ms each, ~3000 tiny dispatches/frame
  - Conclusion: win is cheaper compute across the board (shader work), not cutting one pass; GS removal skipped
- One-liners committed: 94e5160 aniso point-mip (off, quality knob), 9bdca17 shadow card MB knob, 018362a FSR keep-bvh-clean (off)
- Peephole batch triage:
  - 31 legacy_fmad fast path: WRITTEN f806d1f (SHADER_OPT bit 512, off) - benching (cold ~15 min rebuild)
  - const bfe: REJECTED, FOLD already collapses literal bfe to shift+and (opt.rs simplify folds const bin/cmp/select)
  - root_view hoist: REJECTED as peephole; REUSE already CSEs repeats, loop hoisting would be LICM (new pass)
  - gather4 lod<=0: DEFERRED, needs occurrence counter; correctness-sensitive occlusion-culling path
  - 28/35/36/38 still open in shader batch
- 31 legacy_fmad fast path (SHADER_OPT=575, cold rebuild then measured): 20.2/11.0 vs 20.8/11.5 - FAIL, stays off (f806d1f). Note: run 1 died at 61k/99k shaders on btrfs ENOSPC; relaunch resumed from cache.
