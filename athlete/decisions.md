# Decision Log

Format: date | trigger | what the data showed | decision | what I expect

Review every prediction at the next check-in. This is what makes the coaching adaptive rather than repetitive.

---

## 2026-09-19 — System build and intake

**Trigger:** first session. Forked skill adapted to this athlete.

**Data observed:**
- 8.0 weeks to race (14 Nov). Run longest 6.3 km at 9:44/km; race needs 10 km off the bike.
- Bike already covering 54.8 km at easy HR. FTP 250 W. Not a limiter.
- Swim threshold 2:00/100 m implies 1.5 km in ~30 min. Gap is continuous distance, not speed.
- Whoop: sleep mostly 5-7 h, HRV fallen ~30 to ~25 over 3 weeks, form (CTL-ATL) never positive.
- Knee: green, pain only on cold starts.

**Decisions:**
1. Run is the primary limiter. All other sessions are subordinate to protecting the long run.
2. Sleep is prescribed, not advised. It is the binding constraint on adding gym load.
3. Strength = 2 sessions/week, upper hypertrophy + lower knee rehab in every session.
4. Non-impact power now; plyometrics after the race.
5. intervals.icu is source of truth. Garmin receives planned workouts from it.

**Expected:** run longest reaches ~9-10 km by week 6 if knee stays green. HRV stabilises if sleep reaches 7 h+. If HRV keeps falling, load gets cut, not pushed.

**Review on:** next weekly check-in.

---

## 2026-09-19b — Garmin verified, Hevy dropped, race details settled

**Trigger:** athlete asked to run everything from the watch instead of Hevy, and
asked for certainty because a previous AI coach's Garmin workouts "didn't work".

**Data observed — all from live API tests, not documentation:**
- Creating an event moved `icu_garmin_last_upload` to that second. The
  intervals.icu -> Garmin push is confirmed working.
- intervals.icu compiles a plain-text `description` into structured steps. No
  need to hand-build `workout_doc`.
- Four silent failure modes found, any of which breaks a workout with a 200 OK:
  `400m` compiles to 400 MINUTES; a bare `Z2` becomes a POWER zone; `bpm`
  targets are dropped entirely; `400 m` with a space drops the step.
- His previous bike workouts used bare `Z2`/`Z3`, which compiled to power zones.
  He has no power meter. That is the root cause of the failures.
- `type: WeightTraining` compiles to `workout_doc: []`. intervals.icu cannot
  structure a strength session at all.

**Decisions:**
1. Bike and run prescribed by HEART RATE until the power meter arrives. Never a
   bare Z. Re-test FTP properly once the meter is fitted.
2. Every workout write is followed by a read-back check before telling him it is
   done. Pre-flight checklist in `garmin-workouts.md` §5.
3. Strength routines built by hand once in Garmin Connect, reused for the block.
   Hevy demoted to fallback.
4. FTP 250 W marked untrustworthy. It is probably a Garmin estimate.
5. Race is T100 Dubai, 06:00, open water, no wetsuit. This makes the swim gap
   wider than the pool numbers suggested.

**Expected:** workouts now arrive on the watch with followable targets. The open
-water non-wetsuit swim becomes the second priority after the run.

**Review on:** first week where workouts are pushed — confirm he could actually
follow them on the watch.

---

## 2026-09-19c — Week 1 written and verified

**Trigger:** athlete confirmed Garmin credentials on the environment and said go.

**Data observed:**
- Longest CONTINUOUS run is 2.5 km, not the 6.3 km I inferred from run-walk logs.
  I corrected an earlier statement that 10 km continuous was achievable.
- Open water: never done it. Race is open water, non-wetsuit, mass start, 06:00.
- Rest day requested: Monday, standing.

**Decisions:**
1. Race the run as run-walk. Training builds run-walk volume, not continuous
   distance. Stated plainly to him rather than left to race day.
2. Open water reclassified as the single biggest risk, above the run. Saturday
   is the open-water day. First session is comfort and safety only, no distance.
3. Week 1 written: 8 events to intervals.icu, 9 to the Fitness calendar.
4. All endurance targets are HR or pace. Zero power targets — verified by reading
   back every compiled step.

**Verification performed (not assumed):**
- Every workout read back; all steps carry a real target; no absurd durations.
- `icu_garmin_last_upload` moved to the second of writing, so the watch has them.
- Calendar re-listed and all 11 events confirmed on the right days.
- Caught and fixed: the all-day REST event landed on 20 Sep because a `+04:00`
  offset shifts an all-day event back a day in UTC. Pass a UTC-midday time for
  all-day events.

**Blocked:** Garmin strength workouts. The env vars were set after this container
started, so they are not visible here. Needs a new session.

**Expected:** see the prediction block in `plans/2026-09-21_week1.md`.

**Review on:** Saturday 26 September.

---

## 2026-09-20 — Dashboard built. Two findings corrected.

**Built:** the health dashboard, live on Vercel, six tabs, ten measured
insights. Each insight states its own sample size. No insight prints without
a significance test behind it.

**Corrections to things I told him before:**
1. I said his HRV was falling. It fell from April to June, then FLATTENED.
   The last three months read 28.1, 27.25, 26.89. A decline that stopped is a
   level shift already absorbed, not a problem getting worse.
2. His dashboard showed 22 sessions when he had done 78. intervals.icu returns
   Strava-sourced activities as stubs with no data. Use the athlete-summary
   endpoint to see through them.

**Engine bugs found and fixed (all were producing wrong statements):**
- `Math.abs()` on the form-vs-HRV correlation. r = -0.241 is BACKWARDS, not
  strong. Testing the absolute value called a broken relationship a good one.
- Form counted 149 of 231 days. ctl/atl decay to tiny non-zero values, so days
  with no training looked like training days. Filter `ctl >= 5`. Now 15 of 94.
- Two separate changepoint cards for one event. Merged into one week.
- Bar charts on a truncated y-axis made April and May invisible and exaggerated
  small month-to-month moves. Changed to dot-and-line.

**Tooling note — do not repeat:**
`pkill -f "next start"` matches its own shell command line and kills the shell
(exit 144) while leaving the server running. Find the PID with
`ps -eo pid,args | grep next-server` and `kill <pid>`.

**Still open:**
- Hevy API key never supplied. No Hevy data is in the dashboard.
- Garmin-only metrics (Body Battery, running tolerance, VO2max trend) are not
  in the dashboard yet. They need a Python runtime the serverless app lacks.
- The dashboard URL sits behind Vercel Auth. His call whether to open it up.

---

## 2026-09-20 — The morning brief failed. Root cause and fix.

**What happened:** the 05:45 routine fired into a blank session and reported it
could find no repo, no `athlete/` files and no `skills/tri-coach/`. It refused
to write a brief rather than invent data. That refusal was correct.

**What it was NOT:** the repo was never lost. It is intact in the working
session and pushed. The failing session was a different, empty one.

**Root cause:** the routine has `persist_session: false`. It creates a NEW,
EMPTY session on every fire. `folders: []` — no repository is ever attached.
My prompt opened with "SETUP — read `skills/tri-coach/SKILL.md`...", which
reads as mandatory, so the run stopped at step 1. It had a working
INTERVALS_API_KEY the whole time and could have written the brief.

**Fix applied to the routine prompt:**
- It now states that a blank session is expected, and clones the repo itself:
  `git clone https://github.com/george-gush/claude-coach` (public, no auth).
- A failed clone is explicitly NOT a reason to stop. Write the brief from
  intervals.icu plus the inline KEY CONTEXT.
- Closing line changed to: "A missing repo is not a reason to stop; missing
  DATA is."
- Write-back has a fallback chain: git push → GitHub tools → put the note in
  the reply and say it was not saved.

**Stale facts corrected in the routine prompt at the same time:**
- It said "HRV falling ~17% over three weeks". Wrong on both counts. The fall
  ran April to June and then STOPPED. Prompt now forbids telling him his HRV
  is falling.
- Baseline HRV moved 25 → 27.
- Added: heat is seasonal; form does not measure his recovery (r=-0.241);
  Strava stubs are real sessions, cross-check athlete-summary.

**Limitation to remember:** `update_trigger` cannot attach a repository or
rebind a routine to an existing session. It takes only name, cron, enabled,
model and prompt. Self-cloning is the only fix available from here.

---

## 2026-09-20 — Dashboard redesign, and a finding I had to withdraw

**His feedback:** the screens were not informative. The Insights tab was walls of
text. Nothing was clickable. He wants to read less and click more.

**Audit findings:** 10 prose cards, roughly 800 words before a single number.
Every card carried an always-visible explainer paragraph. Nothing was clickable
except one table. Tabs were named by topic, not by question.

**Rebuilt around one rule: number first, claim second, prose behind a click.**
- Every finding is now a tile: severity dot, one big number, a one-line claim,
  a caption, and the action. The prose is behind "Why this matters".
- Every tile, metric, correlation bar and session row opens a detail sheet with
  the stat tokens, the chart and the method.
- Tabs cut 6 → 5. Body merged into Recovery, where those signals belong.

**A finding I got wrong and have now withdrawn.**
"The weeks you train hardest are the weeks you sleep least" was the top card,
marked critical, r=-0.379 across 32 weeks. I told him this morning it was the
loop most worth breaking. It was an artefact. 18 of those 32 weeks were before
he started training at all, so the correlation was measuring "training versus
not training", not "hard weeks versus easy weeks". Restricted to weeks with
real load: n=14, r=-0.317, NOT significant. Above load>5: r=-0.106, nothing.
The rule now excludes zero-load weeks, the n>=20 gate stops it firing, and the
card is gone. Told him directly rather than letting it disappear quietly.

**Second real bug: a daytime pulse shown as a resting heart rate.**
Today's wellness row carried restingHR 75 with every overnight field null —
Garmin posts an intraday sample hours before Whoop uploads the night. The
dashboard showed 75 at +5.41 SD in red. His true range is 49-57. A day is now
only treated as synced once hrv or sleep has landed; otherwise it falls back to
the last complete day and says so on screen.

**Palette:** validated with the dataviz validator rather than by eye. Light mode
failed the 3:1 contrast floor on green (2.74:1). Darkening green alone broke
green/orange CVD separation (protan ΔE 5.1). Moving both — bike #eb6834 →
#e0552c, run #1baf7a → #17a06f — passes every check in both modes.

**Rule to keep:** a correlation across a regime change is not a finding. Check
what the zero-cluster in a scatter actually is before reporting the r.

**Deployment gotcha found the same day.** Vercel had silently stopped building
on push. The last three commits sat on GitHub undeployed while the live site
served a 10-hour-old build — no errors, no queued builds, nothing to notice.
Two of those commits touched only `athlete/`, so a skipped build was correct;
the third rebuilt the whole dashboard and should have deployed.

Fix that works from here, without a Vercel token or CLI link:
`create_deployment` with `deploymentId` of the last good deploy plus
`withLatestCommit: true` and `forceNew: 1`. It inherits root directory and env
vars and picks up the branch head. Verify with `get_deployment` that `state` is
READY and that `alias` includes `tri-dashboard-george-2fa2.vercel.app` — a READY
build that is not aliased is not the live site.

ALWAYS check the deployed commit SHA after pushing. Do not assume a push means
a deploy.

**Access:** `ssoProtection` is on for `all_except_custom_domains`, so every
vercel.app URL needs a Vercel login. A custom domain would be exempt. Turning
SSO off would put his health data on the open internet. Raised with him; his
call, not mine.

---

## 2026-09-21 — The stress score question, answered with data

**He asked: "can't we get it from Whoop?"** No. Verified, not assumed:
- Whoop's public API exposes sleep, recovery, workouts and cycle strain only.
  No Stress Monitor, no continuous daytime HR or HRV.
- The Whoop -> intervals.icu sync is narrower still: 8 overnight fields.
  `stress` and `baevskySI` are 0 of 233 days. Nothing populates them.
- Everything Whoop gives is measured while he is asleep. That is the structural
  reason a stress score could not be built from it.

**Garmin has it, and it is real.** 480 three-minute samples across a full 24h,
plus Body Battery.

**The independence test — the number that decided this:**
| Candidate                              | Shared variance with overnight HRV |
|----------------------------------------|-----------------------------------|
| Composite of Whoop fields (HRV+RHR+sleep+ATL) | 76% — HRV relabelled       |
| Garmin daytime stress                  | **3.4%** (r=-0.185, n=21)         |
| Body Battery high                      | 10.3% (r=+0.321, n=20)            |

Garmin daytime stress is genuinely new information. The Whoop composite was not.

**But the history is thin: 21 days, from 2026-08-27.** Nothing significant at
that n. A z-scored stress metric needs ~60 days of his own distribution first.
Decision: ingest now, display raw with an explicit "building baseline — N of 60
days" state, score it later. No placeholder number.

**Standing rule for any future composite:** re-test it against overnight HRV.
If |r| > 0.7, it is HRV wearing a hat — drop it.

**Fetch method that works** (the agent found this; the obvious endpoints do not):
`get_user_summary(date)` per day carries stress averages, all four duration
buckets and all four Body Battery values in one call. `get_weekly_stress`
returns only a weekly aggregate; `get_body_battery` rejects ranges over 28 days
and never returns high/low; `get_stress_summary` returns percentages, not
durations. Resume tokens from /root/.garminconnect, 0.25s between days, no 429s.

**Architecture note:** garminconnect is Python; the dashboard is Node on Vercel.
The app cannot call Garmin directly. The daily brief routine already holds the
credentials and runs every morning — it writes a snapshot into the repo and the
dashboard reads that. Up to 24h stale, and it must say so on screen.

**Also fixed today: `correlate()` was conflating significance with effect size.**
It returned "strong" off a t-test alone, so at n=228 breathing rate (r=-0.225)
was labelled exactly as strong as HRV (r=+0.741). Now reports `significant`
(the t-test) and `strength` (the effect size) separately, plus `shared` — r
squared as a percentage, which is the number he can actually use:
  HRV 54.8% · resting HR 24.3% · sleep score 10.2% · sleep hours 6.0% ·
  breathing 5.1%

---

## 2026-09-21 — Verdict layer. The audit's diagnosis, and what it changed.

**Six parallel audit agents, 557k tokens, 7 minutes.** Their one-line diagnosis
was right and worth keeping: *every screen computes a number and then stops one
sentence short — it never says which direction is good, what he should be aiming
at, or what the verdict is.*

**Built:**
- Findings -> **Critical Markers**, four themed sections (heart / sleep /
  activity / fitness). Each has a status header computed from the DATA, not from
  whether a rule fired — a category with no firing rule is not thereby healthy.
- Category is set LITERALLY per rule, never derived from `metric`.
  readiness-redundant and respiration-lead are statements about his autonomic
  signal and belong under heart, not under their own metric.
- Fitness status is coloured by the CTL ramp and NEVER by form. Form correlates
  negatively with his HRV, so a red header off a negative-form streak would be
  actively false for him.
- Recovery gained a "where you are against where you should be" band per metric:
  direction-of-good as TEXT (not colour alone), target = his own 75th percentile
  over 60 days, labelled "your own good days".
- Population references added ONLY where published ranges are firm — resting HR,
  breathing rate, blood oxygen — in smaller italic text marked as external.
  Deliberately NO population HRV band. He chose this.
- Correlations now lead with shared variance as a percentage plus a plain
  sentence. HRV 54.8%, resting HR 24.3%, sleep length 6.0%.
- Sport-correct pace at last: swim min/100m, run min/km, bike km/h. The old
  `pace()` had "/km" baked into the formatter so it could never render a swim,
  and `paceSecPerKm` was computed only for runs, so swims and rides fell through
  to a km/h branch.
- Sessions are badge rows with a plain-English descriptor. Strava stubs render
  greyed and explain themselves rather than looking like a data bug.
- Race readiness strip: swim 75%, bike 137%, run 63% of race distance.
- Strength renders as "not tracked", never as zero.

**Two bugs found while building, both mine:**
1. **The in-progress week was identified by POSITION.** A zero-hour current week
   gets filtered out by `hours > 0`, and `completeWeeks[length-2]` then skipped
   the real last complete week. On a Monday it reported the week before last:
   3.46 h instead of 4.72 h. Now identified by DATE. Fixing it surfaced a
   genuine finding: load jumped 35.9% in one week, which matters for the knee.
2. **The target band clipped any dot beyond p10/p90** at the track edge. Domain
   now padded 8% each side.

**Rule to keep:** identify "the current period" by date, never by array position.
A filter upstream can silently shift what position means.

---

## 2026-09-23 — Brief moves from a fixed fire to polling

**Why:** a fixed 05:45 fire read the wellness row before Whoop had uploaded, so
the brief either carried no overnight numbers or, worse, caught a half-written
row (a daytime pulse sitting in restingHR with everything else null).

**How it works now:** the routine fires hourly and gates itself.
1. Clone, read `athlete/.brief_state` — one line, the date of the last brief.
   Matches today (Dubai) -> exit, reply `no-op: brief already sent today`.
2. Fetch today's wellness. HRV and sleepSecs both null, and before the cutoff ->
   exit, reply `no-op: overnight data has not synced yet`. Next tick retries.
3. Data landed, or cutoff reached -> send. At the cutoff with no data it says so
   plainly and writes the brief from the plan and yesterday's training. It never
   estimates a number.
4. After sending, write today's Dubai date to `.brief_state`, commit, push. That
   is what makes the remaining ticks no-op.

**Two deviations from what he specified, both forced:**
1. **15-minute ticks are rejected.** The platform minimum is 1 hour:
   *"cron expression may fire runs as little as 15 minutes apart; the minimum
   interval is 1 hour"*. Settled on hourly.
2. **His cron was in the wrong timezone.** He gave `0,15,30,45 5-10 * * *` for
   "05:00-10:45 local", but cron is stored in UTC — that expression fires
   09:00-14:45 Dubai. The existing `45 1 * * *` labelled "05:45 Dubai" already
   proved UTC storage. Stored `0 1-6 * * *` = 05:00-10:00 Dubai.

**Failure mode designed for:** if the clone fails the routine cannot read or
write the marker, so it must not send on an early tick or he gets six copies.
It sends only at the cutoff in that case, and says the clone failed.

**Rule to keep:** cron on this platform is UTC and the minimum interval is one
hour. Convert before writing an expression, and never trust a schedule labelled
with a local time without checking the stored value.

---

## 2026-09-23 — Gym A (22 Sep) log corrected in Garmin; first-session lessons

**Corrected in Garmin**, activity 24452568935. Original saved at
`athlete/metrics/garmin_backups/2026-09-22_gymA_exercise_sets_ORIGINAL.json`.
- Tibialis raise set 1: the watch sat on it ~34 min between swim and gym.
  Moved to the minute before its rest; duration 60 s.
- Side lunge set 2 -> 6 reps, bodyweight.
- Med-ball chest pass set 1 -> 12 reps x 6 kg. He confirmed it was a real set but
  did not give the reps; matched to his other three sets. Change if he says otherwise.
- Bulgarian split squat set 2 -> 9 reps. All sets bodyweight (first time).
- Single-leg calf raise: he did 3 x 12 each leg. Set 2 was blank over a 92 s
  window with no gap before the next exercise, so it was split into sets 2 and 3.
- Deleted: end-of-session wall squat (skipped), both Pallof chops (skipped),
  a trailing 8 s unknown set.
- Result: 43 working sets, 0 zero-rep sets bar the two wall-squat holds (holds
  log 0 reps by design). 6,265 kg volume. Lifting 09:42-11:23 Dubai, ~1h41m.

**What cannot be fixed from here:** the activity's TOTAL time (2h26m) and its
calories/average HR come from the recording, not the sets. Editing sets does not
trim the dead 34 minutes out of the activity.

**How the write works** (no MCP tool exists for it):
`client.put("connectapi", f"{garmin_connect_activity}/{id}/exerciseSets",
json={"activityId": id, "exerciseSets": [...]}, api=True)`. The array REPLACES
the whole set list, so deletion is by omission. A new set needs an unused
`messageIndex`. Always back up the GET first, dry-run, then re-read to verify.

**Confirmed by him:**
- Hack squat 62.6 kg is correct — the machine has odd plate weights.
- Side lunge and Bulgarian split squat were bodyweight in week 1.

**Findings that change the programme:**
1. **Power work drifted into conditioning.** Med-ball chest pass is programmed
   4 x 3 at maximum intent with 90 s rest; he did 4 x 12. KB swing is 3 x 8; he did
   3 x 12. Low reps on power moves are the point — tell him before the next A.
2. **Spanish squat appears twice in Session A by design** — Block 0 (2 x 30 s,
   pain-damping before load) and the finisher (3 x 45 s, loading). He did the first
   and skipped the second as redundant. Recommend dropping the finisher hold; the
   Block 0 one is what protects the meniscus. Pending his agreement.
3. **Sessions are running long.** ~1h41m of lifting against an 85 min plan.
4. **Watch habit:** start the workout at the gym, when Block 0 starts — not while
   resting between sessions.

**Back work** is all in Session B by design (A = quad + push, B = hinge + pull):
chest-supported row or weighted pull-up 4 x 6-10, lat pulldown 3 x 12.

**23 Sep:** very sore after his first full Gym A. HRV 32.0 (record), readiness 95,
7.5 h sleep — systemic recovery complete; the soreness is local muscle damage.
Skipped the run intervals and the easy bike. Walk only. Correct call.

---

## 2026-09-23 (later) — Workouts rebuilt: supersets, power loads, no time cap

**His decisions:**
- Remove the end-of-session Spanish squat hold from Gym A. Done.
- **Supersets for isolation moves only** — compounds and power stay straight.
- **No 85-minute cap.** His gym is large and he needs his rests. He is right: the
  cap was my estimate, not a physiological limit. The real rule is no EXTRA
  volume. Week 1 ran long because of 4x the reps on power moves, straight sets
  where the plan had supersets, and 34 min of idle watch time.
- Trimmed Gym B loaded for 24 Sep alongside the full one. He picks in the morning.

**My error, owned:** the plan always had A1/A2 supersets. The first Garmin build
put every exercise on as straight sets, so they never reached his watch.

**On the watch now** (all verified by re-reading from Garmin):
- Gym A `1702370915` — updated in place. Supersets: calf raise + lateral raise;
  cable fly + triceps extension (same cable). Finisher hold gone. Med ball 6 kg
  4 x 3, KB swing 20 kg 3 x 8, each with a note on the watch.
- Gym B full `1702371548` — updated in place. Supersets: band walk + Copenhagen;
  lat pulldown + face pull (same cable); seated calf raise + DB curl. KB swing
  24 kg, sled ~40 kg with notes. Single-leg RDL straight (compound).
- Gym B trimmed `1707522816` — new. Scheduled 24 Sep.
- Stale duplicate Gym B `1702364740` unscheduled from 24 Sep (template kept).
- **Canonical IDs are the ones above.** `1702364739` (A) and `1702364740` (B) are
  stale duplicates from the first build. Never schedule them.
- Originals backed up in `athlete/metrics/garmin_backups/`.

**Mechanics that work:**
- Superset = one RepeatGroupDTO containing [exercise A, exercise B, rest].
- Weight on a step: `weightValue` (kg) + `weightUnit: {unitId: 8, unitKey:
  "kilogram", factor: 1000.0}`. Verified it round-trips.
- Step `description` carries a note shown on the watch.
- Update in place: GET the live workout, replace `workoutSteps` (strip stepId on
  rebuilt steps, renumber stepOrder/childStepId), PUT
  `/workout-service/workout/{id}`. Keeps the ID and the schedule.

**Open gap:** the leg-extension isometric at 60 degrees (Session B, Block 6) is
in the plan but was dropped from the first Garmin build. Not restored yet.

**Superset rule tightened the same evening (his words):** isolation moves on
*completely different muscle groups* — lower + upper. My first pairings broke it:
- Gym A: cable fly + triceps extension — both pressing muscles. Now **leg curl +
  cable fly** (his pairing) and calf raise + lateral raise. Triceps straight.
- Gym B: band walk + Copenhagen (both hip) and lat pulldown + face pull (both
  back; pulldown is a compound). Now **band walk + banded face pull** (same band,
  same spot) and seated calf raise + DB curl. Pulldown, Copenhagen, KB knee raise
  straight — no upper isolation move left to pair them with.
All three workouts re-verified from Garmin's copy after the PUT.

**Leg-extension isometric restored to Gym B** (full and trimmed), 3 x 30 s per
leg, timed, left then right. Garmin has no machine leg extension; mapped to
Banded Exercises / Leg Extension with a watch note. He did not know the exercise
existed — it had never reached his watch.

**Knee, 22 Sep:** pain at the start of Gym A only, gone once warm. No swelling.
Green. He expects the pain to keep fading as he gets stronger — that is the
direction the evidence points (exercise therapy for degenerative meniscus;
see injuries.md).

**Open:** the Block 0 Spanish-squat hold is still encoded as a 1-rep step in both
A and B, so it logs 0 reps. Should become a timed 30 s hold like the leg
extension. Offered, not yet done.

---

## 2026-09-24 — Peak soreness day; holds made timed

**He woke more sore than yesterday, "can barely get out of bed".** That is ~46 h
after Gym A — the normal peak of delayed-onset soreness, which usually tops out
at 24-72 h. Expected after a first full session done at 4x the prescribed power
reps. Not an injury signal on its own.

**Decision:** swim lesson yes (non-weight-bearing; easy legs). Gym B only as the
**upper + knee** version unless the soreness has clearly eased by then. The
second Gym B option on the watch (`1707522816`) was rebuilt from "trimmed" into
"UPPER + KNEE ONLY": Block 0, chest-supported row, lat pulldown, band walk + face
pull, DB curl, leg-extension hold, dead bug. No KB swing, sled, hip thrust or RDL.

**Red flag told to him once:** dark, cola-coloured urine with severe muscle pain
after a big first session means see a doctor the same day (exertional muscle
breakdown). Unlikely, but the scenario fits, so it was named.

**Holds are now timed on the watch** — no more 1-rep placeholders logging as 0:
- Spanish squat (Block 0, Gym A + B): 2 x 30 s.
- Leg-extension isometric (Gym B): 3 x (30 s left + 30 s right).
- Copenhagen plank (Gym B full): 3 x (20 s left + 20 s right), short lever.

## 2026-09-26 Sat — long run missed; missed hinge block moves to today

**What happened this week:** only one run (Mon 33 min) and one watch-recorded
gym session. Wed run + bike, Fri easy run and Sat long run all missed. CTL fell
17.9 → 16.2. He is under-loaded, not tired.

**Sat long run:** cancelled at his request. Sunday is a group ride, so it cannot
move there. The intervals.icu event stays on Sat 26 Sep so it shows as missed.
Week 2 long run repeats 61 min (8 × 5/1). Do not add volume to make it up.

**Missed Gym B hinge work (Thu):** done today, midday, as a ~35-min block.
The earlier "not Saturday" advice was only to protect the long run; that reason
is gone. Trimmed-B volume: Block 0 → KB swing 2 × 8 @ 20 → hip thrust 3 × 8
(40 → 50 → 60 kg, 2 in reserve) → SL RDL 2 × 8/side @ 12 kg DB → Copenhagen
2 × 20 s/side short lever. No sled, no KB knee raise. Finish ≥3 h before the
17:00 open-water swim.

**Sun group ride** replaces the 90-min endurance bike. Instruction: sit in,
mostly zone 2, do not chase surges.

**Update, same day (his call):** swim first (17:00 open water), gym after. Fine:
the swim barely loads the legs, and DOMS peaks ~46 h later, so Monday's rest day
takes it, not Sunday's ride. He asked to go harder and add the KB knee raise, so
today is the **full Gym B lower half** (still no extra volume, and no sled, to
protect the ride): Block 0 → KB swing 4 × 8 @ 24 (20 if the bell stops floating)
→ hip thrust 4 × 8 (50 → 60 → 70 → 70, 2 in reserve; 80 on the last set if 70
is easy) → SL RDL 3 × 8/side @ 14 kg → Copenhagen 3 × 20 s/side short lever →
KB knee raise 3 × 10/side @ 8 kg. Eat between swim and gym.

**Update 2 (his call):** open water pushed to next Saturday (3 Oct), as
inconvenient today. Regular pool swim instead, then the gym.

**Last recorded pool swim = Sun 20 Sep** (Garmin 24431056438, 25 m pool). Tue/Thu
lessons this week are not on the watch. 1,125 m in 40 min: 26 min swimming,
13 min resting. 100 warm-up (free + breast) → 18 × 50 free (+ one 25) on ~40 s
rest → 100 cool-down. 50s: first five ~58 s (1:56/100 m), last five 62–81 s;
median 63 s. Strokes per 50 rose from 22–27 to 31–33 and SWOLF from 40 to 50–56:
**the stroke shortens as he tires.** Speed is fine; holding form over distance is
the gap. Today's progression: same volume in longer reps with shorter rest, and a
stroke-count cap.

## 2026-09-28 Mon — daily brief sent duplicates; sent-marker moved to intervals.icu

**Bug:** `athlete/.brief_state` stayed at 2026-09-23 for five days. The routine
clones the public repo anonymously, so its `git push` always failed and the
marker never saved. Every hourly tick after his data synced sent the brief
again (today: data landed 02:47 UTC, so briefs at ~07:13 and ~08:13 Dubai, with
two more due). His replies to a brief were also never saved, for the same reason.

**Fix:**
- Marker is now an intervals.icu calendar **NOTE named "Daily brief sent"** on
  the Dubai date. Its description holds **the full brief text**, so the Coach
  session can read exactly what he received:
  `GET /events?oldest=D&newest=D&category=NOTE`.
- Anything he tells the brief session is saved as a NOTE named **"Athlete note"**.
  The Coach session must read these and move them into the `athlete/` files.
- Routine prompt updated (trig_016TeKE844SexsGRhdmHitPW). Also corrected the stale
  line saying strength sessions never arrive (Gym A 22 Sep did).
- Today's marker set by hand (NOTE 139492754 + `.brief_state` = 2026-09-28) to
  stop today's remaining duplicates. `.brief_state` is now unused.
- Today's brief text was not captured: routine run transcripts cannot be read
  from the Coach session. From tomorrow, the NOTE holds it.

**Brief content fixes (same day), from the two briefs he pasted:**
1. **Reported a plan as fact.** It asked about "Saturday's heavier hip thrust (up
   to 80 kg)". 80 kg was an *option* in this log. He never reported Saturday's
   gym, and no activity exists. New rule in the prompt: "did" only from an
   activity or his own report; plans and options are never facts; if a planned
   session has no activity, ask.
2. **Process chatter on his phone.** "Data has landed… Proceeding to SEND" and a
   long git-error essay after the brief. New rule: final message = the brief
   only; the marker is saved *before* the brief is printed, so nothing follows it.
3. **Called sleep "moot" on a rest day** at 5.7 h after a 5.4 h night. New rule:
   two nights in a row under 6 h is "slipping badly" and gets one line, rest day
   or not.
4. **Offered to draft week 2.** Plans belong to the Coach session. New rule: never
   offer; if tomorrow is empty (and not Monday), say so in one line.
Also: the brief now reads `strength_log.md` and "Athlete note" NOTEs.

**Real gap it exposed:** week 2 (29 Sep – 4 Oct) is not on the calendar. The
Coach session writes it today.

**Later same day — his answers, and week 2 written:**
- Sat 26 Sep: he did **neither** the pool swim nor the gym. The missed hinge
  block is not made up; Thursday's full Gym B covers it.
- Knee: discomfort at the start of Sunday's ride, gone with early pedalling; no
  stiffness today. Green (injuries.md).
- **New bike with a power meter** (SRAM, Edge 1050) since 27 Sep. He wants bike
  sessions in power. FTP 250 W is wrong → 20-min test Sun 4 Oct. Heart rate
  until then. Routine prompt updated.
- Sunday group ride is occasional. When he does it, it replaces the Sunday
  session.
- **Week 2 = week 1 repeated** (`athlete/plans/2026-09-28_week2.md`). intervals.icu
  events 139495199, 139495205–139495211. Runs carry week 1's step structure
  (workout_doc) — the text descriptions with "@ 12:00/km" do not parse on their
  own. Garmin: Gym A scheduled 29 Sep, Gym B full 1 Oct.

**Week 2 revised with him (Mon 28, ~09:30):** Gym A today (last day of his gym
membership; he overrode Monday rest — last week was light). Tue: run intervals
straight after the swim lesson. **Wed: FTP test on the track.** Thu: lesson +
Gym B. Fri: easy run. Sat: pool swim (open water pushed again). Sun: easy long
ride. I kept the **Sat 06:00 long run-walk** — he had dropped it from his list;
it is the race limiter and has now been missed twice. Garmin Gym A schedule
moved to 28 Sep by PUT on `/workout-service/schedule/{id}` (works; no delete
needed). Open question: **where is Thursday's gym** after the membership ends?

**Block 0 was not on the watch (he spotted it, 28 Sep).** When I built the gym
workouts on 19 Sep I only put 3 of the 8 Block 0 moves on the watch (tibialis,
Cossack as "Side Lunge", Spanish squat). The bike, ankle rock, toe curl, band TKE
and shallow split squat existed only in `strength.md`. My error. Fixed on both
Gym A (`1702370915`) and Gym B (`1702371548`): full Block 0 in the right order,
mapping in `garmin-exercise-map.md`. Gym A also now carries today's reps and
weights. Backups of both before the change in `metrics/garmin_backups/`.
Rule: anything in a written session must also be on the watch.

**Block 0 revised with him (28 Sep, after Gym A):**
- **Correction:** he DID the bike — 10 min, 5 forward + 5 back. The watch showed
  seconds only because he did not log it on the watch. I wrongly said he skipped
  it. So the warm-up lunge pain came *despite* a warm knee: the deep lunge
  positions are the trigger.
- **Removed:** warm-up split squat and Cossack squat (he agreed they add nothing).
- **Kept, his priority:** tibialis raise and toe curls, as the last part before the
  working sets. Tibialis is now **progressive**: 2 × 12–15, +2 kg when both sets
  reach 15. Next: 8 kg.
- Bike step on the watch is now 10 min (5 fwd / 5 back).
- Applied to Garmin Gym A `1702370915` and Gym B `1702371548`, `strength.md`,
  `garmin-exercise-map.md`.
- **Toe curls off the gym workouts (his call, same day):** impossible in gym shoes.
  He does them **at home**, barefoot. Removed from both Garmin workouts. The arch
  work is now his to do at home — ask about it now and then, do not nag.

## 2026-10-11 Sun — long run re-targeted at 8:00/km (his request)
He asked for the long run at "8K pace" — read as **8:00/km** for the run segments
(his recent runs: 5.0 km at 7:24/km avg HR 141 on 8 Oct; 8:28/km incl. walks on
29 Sep). Same structure: 12-min walk warm-up → 8 × (5 min run / 1 min walk) →
5-min walk. intervals.icu event 143484969, today 17:00 → Garmin workout
1725808342. NOTE: no plan exists after week 2 (4 Oct) — weeks 3–4 were never
written. Must be fixed.
- **intervals.icu → Garmin push drops pace targets** (the watch copy arrived with
  "no target" on every step). Fixed on Garmin directly: run steps = pace zone
  7:45–8:15/km, walks = recovery. Check pace targets on the watch after every
  intervals push.

## 2026-10-13 Tue — week 4 loaded after his answers
Gym not open yet (band work at home). Swim lessons still on. Knee fine after the
11 Oct long run. New hip tightness → 8-min hip mobility routine. He asked for a
Thursday brick at Yas Marina (40 km + 7–10 km run): agreed to the brick, but the
run off the bike is capped at 5 × 5/1 (~5 km) — 10 km off the bike is a race
simulation the knee has not earned (longest run 7.2 km incl. walks). Full
rehearsal Sat 24/Sun 25 Oct. FTP test moved to Sunday. Friday run dropped.
Garmin: the intervals push sent both runs as ONE empty step (pushed before the
workout_doc PUT). Rebuilt both on Garmin from scratch with pace zones 7:45–8:15.
**Rule: after any intervals run push, open the Garmin copy and rebuild if needed.**

## 2026-10-20 Tue — gym back; Garmin cleaned up
- **Gym open again** after 3 weeks (last session 28 Sep). He asked for this week's
  gym sessions on the watch.
- **Garmin cleanup (his explicit approval to delete anything not needed):** deleted
  81 workouts — 76 cycling workouts from 2023 (old plan), Gym B "UPPER + KNEE ONLY",
  the unused "FTP test inside a long ride" (18 Oct, not done), "400Wx150R_10REP",
  "20m.40x25", "Pool Workout". List saved in
  `metrics/garmin_backups/2026-10-20_deleted_workouts_list.json`. Kept: Gym A, Gym B,
  "25m.50x20" (he swam it on 10 Oct). No Garmin training plan is enrolled.
- **Loads for the first week back (about 10% lighter, same sets):** Gym A today —
  hack squat 4 × 8 @ 57.5, incline DB 12, shoulder press 8, leg curl 43, tibialis 8.
  **Gym B Thu 22 Oct, light** — first hinge session ever: KB swing 2 × 8 @ 20, hip
  thrust 3 × 8 @ 40, SL RDL 2 × 8 @ 10, no sled, row 25, pulldown 32, KB knee raise
  2 × 10 @ 8. Reason: its soreness peaks ~Sat, and the race rehearsal is this weekend.
- Backups of both workouts before the change: `metrics/garmin_backups/2026-10-20_*`.
- Week 4 outcome (from data): Thu 15 brick did not record (empty activity), Sat 17
  run 4.3 km at HR 165 (hard — ask), no sea swim, no FTP test. Week 5 non-gym
  sessions are not written yet.
- **Med-ball chest throw removed from Gym A (his call, 20 Oct).** He sees no value
  in it. KB swing stays as the power move. Removed on Garmin and in `strength.md`.
- **Core block added to both gym sessions (his request, 20 Oct — "I want my abs to
  start showing").** Gym A ends with hanging knee raise 3 × 10 + side plank 2 × 30 s/side
  (Pallof stays). Gym B ends with cable crunch 3 × 12 @ 27 + ab-wheel rollout from the
  knees 3 × 8 (dead bug stays). About 6 extra minutes each. On Garmin: the ab wheel has
  no catalogue entry, so the step is "Plank" with a note. Told him honestly: visible
  abs depend mostly on body fat, not on ab exercises.
- **Week 5 written** (`plans/2026-10-19_week5.md`) after his answers: brick 15 Oct
  never happened; Sat 17 run club was near-max (4 km at 5:48–6:51/km, HR to 177) in a
  heavy cotton shirt; no sea swim, no FTP test (waiting for cycling insoles). Long run
  repeats 8 × 5/1 on Fri; first sea swim Sat; first brick Sun.
- **Do not create gym placeholder events in intervals.icu.** They push to Garmin as
  empty one-step "Gym A/B" workouts that duplicate the real ones. Deleted both
  placeholders (intervals 146450613/14) and their Garmin copies (1736076920/26).
- **Hack squat → pendulum squat (his new gym has one, 20 Oct).** Same quad job,
  comparable knee demand — not proven safer. Kept the 90° depth cap and 3-0-3 tempo.
  Garmin has no pendulum squat entry; the step stays "Hack squat" with a PENDULUM note
  and no weight (machine leverage unknown — set 1 finds it). Log his weight for next time.

## 2026-10-26 Mon — first brick moved to today (his call)
Week 5 reality: Gym A 20 Oct ✔, swims 20/22 Oct ✔, ride 40 km 22 Oct ✔, Fri long
run ✘ (no run since 17 Oct), **first sea swim 25 Oct ✔ (220 m)** + 1.2 km pool,
Gym B (first hinge session) 25 Oct 16:45 ✔. Sunday brick not done → today.
He asked 5 km or 10 km off the bike. **Answer: 5 km run-walk (5 × 5/1), hard cap
6 km.** Reasons: no run in 9 days; longest run ever 7.2 km incl. walks; Gym B hinge
~20 h earlier (soreness rising); 5.2–5.5 h sleep on the last recorded nights.
Garmin brick workouts rescheduled to 26 Oct (schedule PUT). Monday rest moves:
take Tuesday easy if legs are sore.
- **Changed again (his call):** no brick today. He runs instead and wants to reach
  **10 km for the first time**, as run-walk intervals with a gel. Coach view: a big
  jump (longest 7.2 km, no run in 9 days, Gym B yesterday, short sleep), but it is
  run-walk at easy pace and the race is 19 days out, so made as safe as possible:
  Garmin workout 1742381047 "Run — 10 km run-walk attempt", today: 6 min walk →
  12 × (6 min @ 8:00–8:30/km, HR ≤ 155 / 1 min walk) → 5 min walk. Gel after round 4.
  **Exit rules:** knee > 3/10, calf/hamstring tightness, or HR > 160 on an easy step →
  walk home. Brick workouts unscheduled from today; the brick moves to week 6.
- **No pace targets on runs (his preference, 26 Oct).** Today's run rebuilt as
  13 × (5 min run / 1 min walk), no target, gel after round 5, stop at 10 km. Rule
  saved in `profile.md`. Future runs: structure + time only; guidance in notes.
- **Run warm-up split into its own workout (his request, 26 Oct).** Reusable Garmin
  workout 1742384487 "Run Warm-up — 12 min walk". Run workouts now contain only the
  run/walk repeats (no warm-up, no cool-down steps). Rule saved in `profile.md`.
- **26 Oct run result (his report):** finished; "legs cooked" from about 8 km. The
  warm-up (0.93 km, 12 min) synced; **the run itself has not reached Garmin or
  intervals.icu** as of 27 Oct — asked him to sync or send distance, time, HR.
  Fatigue from 8 km fits: first run past 7.2 km, no run for 9 days, first Gym B
  hinge session ~25 h earlier, short sleep.
- **26 Oct run synced (Garmin 24864433355): FIRST 10 KM EVER.** 10.02 km in 83.1 min
  (8:18/km incl. walks), avg HR 140, max 167. 13 × 5/1, no pace target.
  - Rounds 1–6 (to 4.4 km): 7:30–8:09/km, HR 106 → 139. Controlled.
  - **Round 7 (4.4–5.1 km): surged to 6:58/km, HR 167.** HR never came back down
    (145–156 for the rest).
  - **Ran through 2 walk breaks** (walk 5 and walk 13: 8:10 and 8:35/km, cadence 160+).
  - **Fade at 8.1–8.6 km:** round 12 at 8:59/km, cadence 164 → 147 — matches his
    "cooked at 8 km".
  - Lessons for race day: no surges in the first half; every walk break is walked.
    Race run plan can be built on ~8:15–8:30/km run-walk. Knee report pending.
- Deep dive of the first 10 km written: `reviews/2026-10-26_first-10k-deep-dive.md`
  (HR drift 16.5 % in 32 °C / dew point 24 °C; surge at run 7; cadence collapse at
  8.1 km; race-day rules). Knee: "feels great" on 27 Oct — green.
- **29 Oct: Gym A today (his call).** Loads set on Garmin from his 20 Oct numbers:
  pendulum 46.5 (→50 if 2+ reps left), incline DB 14, shoulder press 10, leg curl 15
  (→17.5), triceps 16, Bulgarian 9 kg, Pallof 14, tibialis 8. Core block included.
  Gym B planned Mon 2 – Tue 3 Nov = last heavy leg session before the 14 Nov race.
- **Supersets with compound lifts, on his request (29 Oct)** — a change to his earlier
  rule (compounds straight): Gym A is now **pendulum squat + incline DB press** (4 sets,
  120 s rest) and **Bulgarian split squat + triceps extension** (3 sets, 90 s rest).
  Lower + upper, so the muscles differ. On Garmin as two repeat groups. Backup before:
  `metrics/garmin_backups/2026-10-29_gymA_before_supersets.json`. Caveat given: if the
  two stations are far apart, do straight sets instead.
- **Spanish squat removed for good (his report, 29 Oct):** "destroying my knee". Replaced
  in Block 0 on both Garmin workouts with his two banded moves: banded knee lift (band
  at knees, lift one knee diagonally to 90°) and banded leg raise (band at feet). I named
  the Garmin steps by best guess and put his description in each step note. Updated
  `strength.md`, `garmin-exercise-map.md`, `injuries.md` (amber until swelling ruled out).
- **29 Oct: PT summary written** (he starts with a gym PT): a private Claude doc,
  https://claude.ai/artifact/9JAn7siJphntW4PYAeG7cK — snapshot, knee history, gym lifts
  by session, runs/rides/swims, readiness, flags and questions, unknowns. Built only from
  Garmin/intervals.icu records and his reports. Gym A on 29 Oct was recorded in part (old
  watch version still loaded), so that column is marked partial.

## 2026-10-31 Sat — run rehearsal (14 days to race)
Recovery green: HRV 33.6, RHR 48, sleep 7.3 h, readiness 82. Last run 26 Oct (10 km).
Plan given: 8 × (5 min run / 1 min walk), no pace target, HR ≤ 150, gel after round 4,
technical shirt, early or late. Garmin: "Run Warm-up — 12 min walk" (1742384487) + new
"Run — 8 x 5/1 (race rehearsal)". Taper starts 2 Nov. Knee after the wall sit (29 Oct) not
yet reported — told him to skip if swelling.

## 2026-11-15 Sun — race happened (14 Nov); knee flare; training on hold
**Race (Garmin multisport 25076060888, 276.5 min total):** swim 1.58 km 39.6 min (2:30/100 m, HR 137);
T1 8.3 min; bike 40.5 km 93.8 min (25.9 km/h, HR 134, **no power recorded**); T2 0.9 min; run:
first 9.92 km in 92.9 min (9:21/km incl. walks, HR 144, cadence fell from 163 to ~129 around run-km
3-8 while HR fell 154 to 132), then the next 1 km took 34.7 min (37 steps/min) and the next ~1 km
6:03 with almost no steps (vehicle or standing — to ask).
**His report:** extreme left-knee pain in the race, could barely bear weight, swollen; next morning
pain and swelling reduced; lower-back pain by the end of the bike; left-foot cramp (midsole) at the
start of the run.
**Coach view:** treat as a flare of the degenerated meniscus until examined (RED). Likely contributors
(hypotheses, not a diagnosis): first brick ever, 94 min in the bike position then a cold-knee start to
the run, heat, bike fit never checked. Told him the red flags (locking, giving way, cannot straighten,
returning swelling, calf pain or swelling, hot red knee, fever) and to see the PT/doctor this week.
**Plan:** no run, no heavy leg work, no deep knee bends, no wall sit. Easy walking if pain 3/10 or less.
No training plan written until the PT has examined him. Race era (8-week block) is over.
- **16 Nov:** knee better. He asked if he can recover (told: likely yes, exercise-based rehab is the
  evidence-based route for degenerative meniscus; no promise before an exam) and how to balance low
  arches and a left foot that over-pronates more. Answer: foot/calf/hip strength, left-right tests,
  footwear and insole decision with a professional. Plan stays paused until the PT visit.

## 2026-11-18 Wed — knee-unloaded gym plan proposed (4 days/week); Garmin reset
He asked for a gym routine with "absolutely no meniscus or knee loading", strengthening the
muscles around the knee, 4 x weekly, now the race is over. PT exam status still unknown.
**Proposed (not yet on the watch — waiting for his OK and the PT's view):**
- Rules: no squat, lunge, split squat, leg press, pendulum, step-up, jump, KB swing, sled; no
  kneeling; no deep or loaded knee bend; no twist on a planted foot. Leg work lying, seated or
  straight-knee. Told him honestly that zero meniscus load is impossible (walking loads it).
- Knee block every session: quad set, straight-leg raise, side-lying hip abduction, glute bridge,
  tibialis raise.
- Day 1 upper push + core. Day 2 hips/hamstrings (hip thrust, back extension, half-range light
  leg curl), calves, adduction. Day 3 upper pull + core. Day 4 hips, open-chain quad hold
  (PT to agree), hip abduction/adduction machines, calves, feet.
- Warm-up: easy walk, not the bike, for now.
**Garmin:** he wants to factory-reset the Forerunner 970. Gave the manual path (hold middle-left
button > Watch Settings > System > Restore & Reset > Reset) and told him to sync first; workouts
live in Garmin Connect and sync back.
- **Plan audited and restructured (same day, his request to see the reasoning):** weekly sets per
  muscle counted. Found and fixed: (1) upper body was trained once a week per muscle → now Upper A /
  Upper B, each muscle twice a week; (2) pull volume was below push (13 vs 16 sets) → added a second
  row, now 17 pull vs 16 push; (3) no side-core work → side plank added; (4) adductors only 3 sets →
  6; (5) hamstrings 6 → 9 sets; (6) arch work once a week → daily short-foot at home.
  Known, deliberate gap: no heavy quad loading until the PT clears it (quad sets, straight-leg
  raises and the open-chain hold only). Rule: single-leg work starts on the LEFT, right matches it.
  Split: D1 Upper A, D2 Hips A, D3 Upper B, D4 Hips B, knee block at the start of all four.
- **Knee-safe plan loaded on Garmin (his go-ahead, 18 Nov; PT exam still not confirmed):** workouts
  1766385249 / 1766385262 / 1766385269 / 1766385278. Scheduled Thu 19 (D1), Fri 20 (D2), Mon 23 (D3),
  Tue 24 (D4), Thu 26 (D1), Fri 27 (D2) — a Mon/Tue/Thu/Fri rhythm. Leg-extension hold carries an
  "only if the PT agrees" note. Old Gym A/B renamed "OLD ... (do not use)". Plan saved in `strength.md`.
- He starts today: schedule moved to Wed 18 (D1), Thu 19 (D2); Mon 23 (D3), Tue 24 (D4), Thu 26, Fri 27 unchanged.
- **Rule from him (18 Nov): delete old workouts always.** Deleted from Garmin: OLD Gym A, OLD Gym B,
  "Run — 8 x 5/1 (race rehearsal)", "Run — 10 km run-walk attempt". JSON backups in
  `metrics/garmin_backups/2026-11-18_deleted_*.json`. Kept: 4 knee-safe workouts, "25m.50x20",
  "Run Warm-up — 12 min walk". Rule saved in `profile.md`.

## 2026-11-20 Fri — Hips A shortened by him (one-off)
His call: no warm-up walk, no knee block (he warms up on the machines), no hip thrust this time.
Keeps back extension, leg curl, hip abduction, seated calf raise; **adds the leg-extension machine**
(dynamic, two legs). PT exam still not confirmed, so: light (about 15 kg), slow, stop above 2/10, and
watch for swelling tonight and tomorrow morning. One-off Garmin workout "Hips A — short (20 Nov)" —
delete it after the session (old-workout rule). Estimated 35-40 min.

## 2026-11-24 Tue — week 1 review, plan v2
His answers: leg extension hurt a little (did not push, thinks it will ease); T-bar row 60 kg = total
plates (30 a side); seated cable row skipped because leg bracing aggravates the knee; PT has examined
the knee — "not to worry, slowly get back to strength". Days: Hips B today (Tue 24), Upper A Thu 26,
Hips A Fri 27, then Mon/Tue/Thu/Fri from 30 Nov.
**v2 changes (Garmin workouts edited in place, backups 2026-11-24_kneesafe_v1_*):**
- Knee block removed as a separate block: straight-leg raise and side-lying lift are supersetted with
  the first two upper-body lifts; tibialis raise paired with lateral raise / cable fly. Core moved into
  supersets (hanging knee raise with face pull, side plank with triceps, dead bug with DB row, Pallof
  with curl, plank with back extension). Nothing important left at the end of a session.
- Seated cable row → chest-supported DB row 3 x 10 @ 12 kg.
- Loads: pulldown 45 (set 1 at 36), leg curl 16, hip abduction 41, T-bar 60 total, face pull 18,
  triceps 16 until 3 x 12, curl 6 → try 8. Leg extension 9 kg, hold until pain-free.
- Hips A starts with glute bridge (warm-up) then hip thrust 4 x 8 @ 40.
- One-off "Hips A — short (20 Nov)" deleted. Each session target under 60 min.
- Schedule fixed so the rotation continues: Tue 24 Hips B, Thu 26 Upper A, Fri 27 Hips A,
  Mon 30 Upper B, Tue 1 Dec Hips B, Thu 3 Dec Upper A, Fri 4 Dec Hips A.
- **Dead bug kept (his call, 24 Nov)** after I explained its purpose (trunk control for the bike
  and late-run form; knee-safe). Made harder: 3 s out, 3 s back; light dumbbell once easy. Note
  updated on Upper B (1766385269).
- **Weights for every loaded exercise (his complaint, 24 Nov: "why didn't you specify the weights").**
  Replaced "light" with numbers on Garmin: seated calf raise 20 kg (+5 when 3 x 15), standing calf
  raise 10 kg DB, hip adduction machine 30 kg, hip abduction 41 kg, back extension 5 kg plate.
  Rule: every loaded exercise gets a starting weight and a progression rule; "none" only for
  true bodyweight moves.
- **Standing calf raise removed (his report, 24 Nov): it presses on the knee** (straight leg, body
  weight + load through the joint). Replaced on Hips B with a banded ankle push (sitting, leg straight
  and unloaded, band around the ball of the foot), 3 x 20 per leg. Seated calf raise stays at 20 kg
  with a note: pad above the knee; any knee pressure -> switch to the banded push. Asked whether the
  seated version bothers it too.
- **One calf variant only (his question, 24 Nov):** seated calf raise "is great" — no knee pressure.
  Banded ankle push removed from Hips B (too light to build strength; one variant is simpler). Calf
  work = seated raise on both hip days, 6 sets/week. Known gap: the upper calf (gastrocnemius) is only
  trained with a straight knee; bring a straight-knee calf raise back when the knee tolerates standing load.
- **Hips B now has 22 sets (his OK, 24 Nov):** added back extension 3 x 12 @ 5 kg plate and hip
  abduction machine 3 x 15 @ 41 kg. Order: SL bridge, leg extension, leg curl, back extension,
  adduction, abduction, seated calf.
- **Balance audit v2 (weekly sets):** push 16 / pull 17; chest 7; back 11 + face pull 3; shoulders 6;
  biceps 3, triceps 3; glutes 13 loaded; hamstrings 12; side hip 13; inner thigh 6; seated calf 6;
  shin 6; core 12 + back extension 6. **Gaps:** quads (4 loaded sets vs 12 hamstring sets); upper calf
  (no straight-knee work); arms low (3 sets each). Next: load the leg extension once pain-free, then
  ask the PT about short-range leg press.
- **Hips A and B reordered (27 Nov, his request):** glute bridges must not start a session, because
  they load a cold knee. **Rule: start every Hips session with hip-only work (abduction, adduction,
  back extension). Put bridges, hip thrust, leg curl and leg extension later, when the knee is warm.**
  - Hips A: abduction 41 → inner-thigh lift → back extension + plank → glute bridge → hip thrust 40 →
    leg curl 16 → seated calf 20.
  - Hips B: abduction 41 → adduction 30 → back extension 5 → SL glute bridge → leg curl 16 →
    leg extension 9 → seated calf 20.
  - Backups: garmin_backups/2026-11-27_hips{A,B}_before_reorder.json.
- **30 Nov: strength + hypertrophy phase for the legs (his request — pain has settled).**
  - **Progression rule (STANDING — apply it WITHOUT asking him):** double progression. Each exercise
    has a rep range. When ALL sets reach the top of the range at a weight, the next session adds
    weight and drops to the bottom of the range. If not, add reps at the same weight. Steps:
    DB +2 kg; hip thrust / T-bar +5 kg; abduction/adduction +4-5 kg; leg curl +2-2.5 kg;
    leg extension +2 kg; back extension +2.5 kg; seated calf +5 kg.
  - **Knee rule:** knee pain above 2/10 in a set -> no increase on that exercise; leg extension goes back to 9 kg.
  - **Every Garmin step note shows LAST / TODAY / NEXT** (e.g. "LAST 3x15 @45. TODAY 3x18 @45. At 3x20 -> 50 kg").
    After each logged session, update the next session's notes and weights on Garmin.
  - **Hips A and B start with a superset: hip abduction + hip adduction MACHINE** (warms the hips, no knee load).
    Hips A side-lying inner-thigh lift replaced by the adduction machine.
  - **Hips A = push day:** leg curl 4 x 10 @ 23 (4th set added); leg extension 3 x 12 @ 11 added near the end;
    plank 40 s. Hips B: leg curl 3 x 12 @ 20, leg extension 4 x 12 @ 11.
  - Upper A/B targets set from the 18-27 Nov logs. Backups: garmin_backups/2026-11-30_before_progression_*.json.
- **30 Nov CORRECTION (his words: "you should be loading more weight", not more reps):** the
  progression rule is now LOAD progression, not double progression. **Reps stay FIXED. All sets done at
  the target reps -> next session adds weight. Any set missed -> same weight next time.** Never raise
  reps as the progression. Steps: DB +2 kg; hip thrust / T-bar / pulldown / abduction / adduction /
  seated calf +5 kg; leg curl / back extension / face pull +2.5 kg; leg extension +2 kg. Knee rule unchanged.
  Targets now on Garmin: Hips B abd 3x15 @50, add 3x15 @36, back ext 3x12 @7.5, SL bridge 3x10 + 5 kg DB,
  curl 3x12 @20, leg ext 4x12 @11, calf 3x15 @20. Hips A: same abd/add/back ext, hip thrust 4x8 @40,
  curl 4x12 @23, leg ext 3x12 @11. Upper A: incline 4x8 @16, T-bar 4x8 @65, lateral 3x15 @8,
  face pull 3x15 @20.5, triceps 3x12 @18. Upper B: pulldown 4x12 @45, shoulder press 3x10 @12,
  DB row 3x10 @12, fly 3x12 @9, curl 3x10 @8.
- **2 Dec: progression applied after Upper B (30 Nov) and Hips B (2 Dec).** Next Hips B: abd 55, add 41,
  back ext 7.5 (repeat), SL bridge 7.5 DB, leg curl 3x12 @15 (repeat), leg ext 4x12 @16, calf 20 (repeat).
  Hips A (4 Dec): abd 55, add 41, back ext 7.5, leg ext 3x12 @14; rest unchanged. Next Upper B: pulldown 50,
  shoulder press 12, row 3x10 @30 (confirm), fly 11, tibialis 8, curl 8 (repeat). Upper A tibialis 10 -> 8.
- **6 Dec: RDL added to Hips B (his request: second glute lift on the day without hip thrusts).**
  RDL REPLACES back extension in Hips B (both load the lower back; back extension stays in Hips A).
  Position: right after the abd/add superset. 3 x 10, rest 90 s. **Start on the gym's LEVER (chain) RDL machine**
  (fixed path, easier to learn the hinge); 20 kg plates to start, find a weight with 2-3 reps in reserve, log it.
  Move to barbell RDL in about 3-4 weeks when the hinge is solid (barbell kg are not comparable to the machine).
  Other changes: Hips B leg curl 3 x 12 @ 23 (same machine as Hips A); leg extension 18 kg both days
  (knee rule now: pain > 2/10 -> back to 14 kg); lateral raise 8 kg failed -> 7 kg; tibialis 6 kg.
  Next: abd 59, add 46, hip thrust 4 x 8 @ 50, Hips A curl 4 x 12 @ 25, back ext 10.
  Scheduled on Garmin: 7, 8, 10, 11, 14, 15, 17, 18 Dec (Upper B, Hips B, Upper A, Hips A).
  Cycling returns soon: easy rides only at first; no hard ride the day before a Hips day.
- **6 Dec (later): his answers + changes.**
  - Lower back is fine to load; his only worry is the knee. Knee load is the same on lever and barbell RDL,
    so Hips B RDL = **barbell RDL 3 x 10 @ 40** (set 1 can be 30).
  - **Two different leg curls (he wants variety):** Hips A = **CABLE LEG CURL** (Garmin key LEG_CURL),
    4 x 12 @ 25. Hips B = **ISO-LATERAL KNEELING LEG CURL, each leg** (Garmin key WEIGHTED_LEG_CURL), 3 x 12 @ 15.
    Their kg are NOT comparable — progress each on its own.
  - Upper B "chest-supported DB row" is a ROW MACHINE: 30 kg is correct.
  - Upper A stopped early on 3 Dec = an off day (low motivation), not pain.
  - **Compound path (knee-safe ladder), agreed in principle:** now RDL -> then leg press short range (0-60 deg)
    -> box squat / goblet squat to a box above parallel -> trap-bar deadlift (high handles) -> low step-ups.
    Rule: no loaded deep knee bend (past 90 deg) and no twisting under load. Gate for each step: 3-4 weeks with
    knee pain <= 1/10, no swelling the next day. Ask the PT before the leg press step.
- **8 Dec:** (1) Hips B iso-lateral kneeling leg curl cut to **2 sets** (his call: RDL + 3 curl sets is too much
  hamstring on one day). Hips A cable leg curl stays 4 x 12. (2) Seated calf raise replaced on BOTH Hips days by
  **single-leg wall calf raise with KB, 2 x 12 each leg @ 12** (knee did not like the seated machine).
  (3) Progressed: abd 64, add 50, RDL 45, SL bridge 10, leg ext 20 (both days), shoulder press 14, row machine 40,
  DB curl 10. Pulldown and cable fly repeat (missed).
- **14 Dec: missed Upper A (10 Dec) and Hips A (11 Dec)** — he was away (Liwa, Dubai), no gym 9-13 Dec.
  Decision: **shift, do not skip.** The last sessions were B, so A is due (Hips A = hip thrust, back extension,
  cable leg curl — not done since 5 Dec). New weekly order: **Mon Upper A, Tue Hips A, Thu Upper B, Fri Hips B.**
  No extra catch-up sessions. Loads unchanged after 6 days off; first set can be lighter.
  Garmin: 14/15/17/18 Dec and 21/22/24/25 Dec scheduled in that order; stale 10/11 Dec entries removed.
- **14 Dec (his preference, STANDING): Hips first, Upper second.** Weekly order: **Mon Hips A, Tue Upper A,
  Thu Hips B, Fri Upper B.** Garmin rescheduled for 14/15/17/18 and 21/22/24/25 Dec.
- **21 Dec: progression applied from 14-17 Dec.** Hips A today: abd 69, add 55, back ext 3 x 12 @ 10 (repeat),
  hip thrust 4 x 8 @ 50 (repeat), cable curl 4 x 12 @ 25 (repeat), leg ext 3 x 12 @ 22, SL calf 2 x 12 @ 14.
  Hips B (24 Dec): abd 69, add 55, RDL 3 x 10 @ 45 (repeat), SL bridge 12.5, kneeling curl 2 x 12 @ 15 (repeat),
  leg ext 4 x 12 @ 22, calf 14. Knee rule for leg ext now: pain > 2/10 -> back to 18 kg.
  Upper A last done 3 Dec (missed 15 Dec; he did Upper B that day). Stale 15/18 Dec calendar entries removed.
- **21 Dec (his answers):** (1) Hip abduction: he now uses the OTHER abduction machine (better). The 50 kg on 17 Dec
  was that machine; kg are not comparable with the old one. Both Hips days: new machine, 3 x 15 @ 55.
  (2) **Plank removed from Hips A** — he does not do it. Back extension now a straight set (3 x 12 @ 10).
  (3) He says he did NOT do Upper B on 15 Dec, but Garmin has an activity named "Knee-safe 3 — Upper B"
  (25402907751) with real-looking sets (shoulder press 10 @ 12, 10 @ 14, 8 @ 14; row 3 x 8 @ 35; fly 12, 12, 10 @ 10;
  curl 10 @ 8, 10 @ 10, 7 @ 10). Asked him; Upper B targets NOT progressed from it until he confirms.
- **Shared progression rule (confirmed 21 Dec):** an exercise on the SAME machine in Hips A and Hips B shares one
  progression — the latest session on either day sets the next weight for both. Shared: hip abduction (new machine),
  hip adduction, leg extension, SL KB calf raise. Separate: cable leg curl (A) vs iso-lateral kneeling leg curl (B);
  hip thrust, back extension, glute bridge (A only); RDL, SL glute bridge (B only).
