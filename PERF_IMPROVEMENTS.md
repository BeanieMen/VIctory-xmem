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
| 9 | B8: B7 plus VICTORY_MEMO=1 (0008b) and priority gates POOL/HEAP_SYNC/AHEAD/XMA (0004, 0007, 0009, 0010) at 210fbd9, 2-min measured run | TESTING | - | memo needs a screenshot check for builder/BVH glitches; bisect via the gates if it regresses |
| - | GPU clock pinning theory | NOT A BUG | - | 2485 MHz at 95-99% busy under load; 500 MHz was idle downclock |
| - | LATE_LOW wakeup batching | DROPPED | - | waits are few and long (~3/frame, 22 ms), not many and short |
| - | Present-path trim, list.rs UAV elision | DROPPED | - | nothing redundant / unverifiable (patch-prep) |
| - | Barrier joining "restore" | NO-OP | - | already unconditional since 2773fdf |
| - | Memory-residency knobs (CARD_KEPT, PAGE_MOVE_MB, RESERVE) | QUEUED | - | strongest stall-inside-lists lead; log lines needed first |
