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
| - | GPU clock pinning theory | NOT A BUG | - | 2485 MHz at 95-99% busy under load; 500 MHz was idle downclock |
| - | LATE_LOW wakeup batching | DROPPED | - | waits are few and long (~3/frame, 22 ms), not many and short |
| - | Present-path trim, list.rs UAV elision | DROPPED | - | nothing redundant / unverifiable (patch-prep) |
| - | Barrier joining "restore" | NO-OP | - | already unconditional since 2773fdf |
| - | Memory-residency knobs (CARD_KEPT, PAGE_MOVE_MB, RESERVE) | QUEUED | - | strongest stall-inside-lists lead; log lines needed first |
