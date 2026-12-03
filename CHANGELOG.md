# Bar.Log changelog

What changed and why, newest first. The short hash points to the commit, whose message has the full detail (`git show <hash>`). Where a commit recorded no reason, this says so rather than guessing.

Add an entry with every change that affects how the app behaves, including the reason.

## 2026-12

- **Dec 3: Max tests come due by sessions trained, not by weeks; dips and push ups get max tests; the longest wait goes first.** Why: you noticed tuck lever coming up for a test again while dips and push ups never had one, and a week and a half off made the test feel too soon. The old rule (Oct 6, no reason recorded) made a max due six weeks after the last result, so days off counted as if you had trained. Now a max is due once that exercise has been trained in 6 full sessions since its last result. Light sessions, wrist-break sessions of palms-down exercises and max days don't count. Tuck lever is in A and C, so it still comes round about twice as often as a lift that sits in one workout. Dips and push ups in B now pair with new Max dips and Max push ups entries in the benchmark session; never-tested lifts are due straight away. When more than one max is due, the one with the most sessions since its last result goes first (before, the first one listed won, which favoured the lever over pull ups on C). Unchanged: at most one max a week, none on a light session or wrist break, and you can still switch a test off or pick another. Saved plans get the dips and push-up tests once, only where those exercises still have their default names, so a push-up stage you've moved to (pike) is left alone.

## 2026-11

- **Nov 20: Shorter rests across the workouts.** Why: you asked for more intensity from shorter rest. Strength and volume work came down the most, and skill work only a little so the holds and singles stay clean. Old to new, in seconds: tuck front lever 90 to 75; explosive pull ups 150 to 120; pull ups 120 to 90; false grip ring rows 90 to 60; HSPU singles and deficit HSPU 180 to 150; dips 120 to 90; push ups 90 to 60; hanging leg raises 90 to 60; planche lean (C) 60 to 45; tuck planche 120 to 90; feet-on-ground planche lean 90 to 75; ring support hold 60 to 45; band rotations 45 to 30. Unchanged: fingertip hold (60) and max tests. The rest wording in the notes was updated to match. Saved plans move once, only where the rest still matched the old default, so a rest you set yourself is kept. If a session feels too rushed or the quality of a hold or single drops, lengthen that one rest instead of undoing them all.
- **Nov 20: Equipment shown beside the sets.** Why: you were scrolling through the sets to see what each workout needs. Each exercise now shows its equipment at the right end of its set buttons (no extra height): floor for one-arm shifts and the fingertip hold, pull-up bar for the lever, pull ups and leg raises, rings for ring rows and ring support, blocks or floor for freestanding HSPU, 1 ft bars for the deficit HSPU, low parallettes for push ups and planche work, dip bar or rings for dips, light band, and the rice bag (home). Wrist-break ring swaps show Rings. HSPU on blocks versus the floor is deliberately one label: you pick whichever your wrist tolerates, and both count the same.
- **Nov 20: Fingertip hold stages by finger count, 3 → 2 → 1.** Why: the old ladder counted seconds and tracked only a single fingertip hold, but what you are actually working through is how many fingertips are on the floor (at about 3, at best 2). It is now "Fingertip hold · 3 fingers" (3 × 5s up to 3 × 10s), then 2 fingers (restart at 3 × 3s), then 1 finger (restart at 3 × 2s). Saved plans are renamed once; personal notes are kept. The recorded max of 25s from Nov 10 is untouched in your log.
- **Nov 13: Wrist-break workout swap offered on B and D, and a second swap keeps the workout owed.** Why: you usually skip the palms-down workouts on a wrist break rather than train them on parallettes, and the swap card had stopped appearing. It only showed when a workout lost more than half its exercises, and the Oct 19 change (planche stays in, one-arm prep has alternatives) meant no workout did. It now appears whenever B or D is today's workout on a wrist break, offering A or C, whichever you trained longest ago. If you swap again while the workout is still owed, it stays owed, and when you finally train it the cycle skips the sessions you swapped in (C, B, then D).
- **Nov 13: Band rotation step ups need two clean sessions, not one.** Why: you were being asked to step up on band rotations far more than anything else. It was the only ladder that combined one clean session, a +1 rep step and a ladder shared by B and D, so a session of either workout could re-open the card. It now matches the lever, dips and pull-up ladders. Targets, steps and the 2 × 20 top are unchanged. Commit titled "Band external rotations need two clean sessions to step up".
- **7c8d10c, Nov 13: Next up follows plan order; a workout swapped out for a wrist break is owed once.** Why: since the Oct 6 "longest ago" rule, sessions had settled into A, C, B, D, so A was always followed by C. The rule only continued whatever order was most recent, and wrist days that pushed C ahead of B once kept it that way. Next up is now the workout after the latest one trained (D wraps to A). A workout dropped by a wrist-break swap is owed once, then the cycle resumes after the swap. Found by replaying the Nov 13 backup.

## 2026-10

- **2b162f6, Oct 27: Calendar weeks run Monday to Sunday; quick session note.** No reason recorded in the commit.
- **22705a2, Oct 19: Planche work stays on wrist breaks; one-arm prep offers parallettes or a ring alternative.** Why: you only know on the day whether the wrist tolerates parallettes, so the choice is made on the day instead of being dropped outright. Side effect, not intended and not noted at the time: with fewer exercises dropped outright, no workout lost more than half its exercises any more, so the wrist-break workout swap card stopped appearing from this date. Fixed Nov 13 (see above).
- **80a7561, Oct 6: Offer another workout when a wrist break drops most of this one.** Why: a wrist break left D with only 2 of 6 exercises, so the app offers the workout trained longest ago that keeps at least half of its own. (Its "comes back next time" promise was reworked on Nov 13.)
- **8f4d228, Oct 6: Remove the missed-session form.** Why: logging after the fact was a one-off need; sessions are logged live.
- **6cbbf13, Oct 6: Next up is the workout trained longest ago.** Why: an out-of-order week (A, C, B) left D waiting while C came round again. Replaced on Nov 13 because the rule kept an A, C, B, D order going by itself.
- **1b11f47, Oct 6: Remove the Edit tab.** Why: targets move through step ups and stage switches, so the manual editor was unused.
- **f0cea3b and cf59e1e, Oct 6: Staged progressions for the front lever, ring support and planche.** Why: the milestones now offer the next named stage (advanced tuck, one-leg, straddle; flat tuck to band-assisted straddle) instead of a plain reset.
- **1d29564, Oct 6: Max tests scheduled automatically, one per workout when due.** Due after six weeks without a result, at most one a week, never on a light session or wrist break.
- **28b08ad, Oct 6: Per-workout wrist break.** Palms-down exercises are dimmed with a bar swap or a skip, and those sessions never count toward their ladders.
- **1f1f87d, Oct 6: Pike push ups offered at the push-up milestone.** Ladders can now list stages in order.
- **2b1e1e7, Oct 6: Alternate grip on C pull ups** (overhand and underhand by session).
- **e1d4e53, Oct 6: Backups share as a .txt file, and fall back to saving in Downloads.** Why: Chrome on Android refused to share .json, so Back up now reported "Share failed".

## 2026-09

- **ce66a3a, Sep 30: Per-workout light session replaces the sticky Reduced toggle.** The same ~60% set reduction, but it ends when you finish or the day ends.
- **b3f04bf, Sep 30: Soreness check targets the latest session, even one after midnight.** Why: A on 30/09 was skipped in favour of D on 28/09. Finished sessions now record `finishedAt`.
- **06f71c3, Sep 30: "When to progress" shows only for exercises without a ladder.** Laddered exercises already show their rule in the step card.
- **309e142, Sep 30: Shared ladders across workouts; step ups gated on next-day soreness.** The tuck front lever (A, C) and band external rotations (B, D) share one ladder each. A once-a-day Fresh, A bit sore or Too sore question gates step ups.
- **ebdf771, Sep 30: Faster lever and planche ladders; keep screen awake during a workout; check-in review; Review with AI; backup reminders; GitHub Actions test run.** Holds go up "some sets, then all" so lever 6s to 8s takes 4 rungs instead of 10.
- **4cfe97a, Sep 30: Suggested step ups, finish check-in (Clean, Grindy, Ache) and milestones.** Nothing changes until you accept a suggestion. Only clean sessions at the current target with every set met count.
- **3048794 and adff0b8, Sep 25: Deliberate workout selection; real benchmark results; calendar weeks derived from dates.** Recovery targets separated from rotation. No reason recorded in the commits. The Sept 25 calendar repair is archived in `~/Documents/BarLog-recovery/`.
- **8380377, Sep 25: Clarified deficit HSPU singles and slow descent.**
- **e894b19, b45afde, a11c960, 2580f75, 178bd3a, Sep 24: Reworked B and D around pressing and one-arm handstand.** D became "OAHS / planche" with straddle shifts first while fresh. B holds the provisional dips. A and C carry 3 minutes of OAHS shift practice. The planche progresses slowly, with holds only after two clean, ache-free sessions. Ring support replaced the dip-bar support hold because rings are less stable. Added fingertip hold and tuck planche as optional benchmarks.
- **2d3e8fc, Sep 24: Removed the hold stopwatch and shortened coaching notes.** Seconds are logged with the chips and corrected with Fix last.
- **671ac80, Sep 24: Offline support, last-results display, stopwatch input fix.** The app opens with no signal; the last two results show per exercise.
- **f602a53 and 721cfc7, Sep 21: Easy A/C handstand practice, optional week-four reductions, and rice-bag wrist work restored** without resetting routines you had adopted.
- **02a4d64, Sep 20: Revised skill routine; compact workout history.**

## 2026-09 and earlier

- **09afc42, 45444dc, 608caae, Sep 3: Stabilized workout volume and tracked band assistance; revised muscle-up, flag and core progressions; fixed the plan-migration assignment.**
- **Aug 21: First upload of the app** (three upload commits).

## Where else the history lives

- Commit messages in this repo (`git log`).
- `README.md` describes how things work now.
- Backups of your log are in Google Drive under `6 Personal/Health and Fitness/Workout App/Records`.
