# Overnight Reels — Meta Skill

Find the short videos breaking out in a niche, take them apart shot by shot, and
have original new ones waiting for approval in the morning.

## When to Use

- "Find what's working in my niche and make me new ones"
- "Run this every night" / "have videos ready when I wake up"
- `/overnight-reels <series> [scout|produce]`

One specific reference URL -> use `video-reference-analyst.md` instead.

## Two Modes

| Mode | Does | Spends on | Stops at |
|------|------|-----------|----------|
| `scout` (default) | Find, break down, write scripts | Research only | Scripts for the user to pick from |
| `produce` | `scout`, then voice, visuals, sound, render | Research + generation, up to the cap | Finished files for the user to approve |

`produce` needs a **standing approval** (below). Without one, run `scout` and say so.

**Neither mode publishes.** Publishing or scheduling needs the user's yes to that
specific finished video, given after they have seen it. A schedule, a series file,
or an earlier yes is not that approval.

## Series File

One tracked file per series, `series/<slug>.yaml`. Create it with the user; ask for
what is missing instead of guessing. `projects/` is gitignored, so do not keep it there.

```yaml
slug: ocean-facts
niche: "deep sea creatures explained"      # used as the search query
audience: "Culture/Region: US; Global: true; Demographics: adults 18-34, science-curious;"
channel: "@handle"                          # exactly one destination channel
format: short                               # one format per series
language: en
per_run:
  references: 2        # videos to break down
  scripts: 3           # scripts to write
  renders: 1           # videos to finish in produce mode
  max_research_credits: 25
  max_generation_usd: 0
used_references: []    # URLs already broken down; append after every run
standing_approval: null
```

A standing approval is written only after the user has made at least one video of this
series through the normal pipeline, approved it, and said that repeats may run
unattended:

```yaml
standing_approval:
  approved_on: 2026-01-31
  user_words: "<what they said>"
  reference_project: <projects/ id of the approved video>
  pipeline: animation
  render_runtime: hyperframes
  providers: {tts: "...", image: "...", video: "...", music: "..."}
  gates: [proposal, script, scene_plan, assets]   # may pass unattended; never `publish`
```

Anything outside it (other provider, runtime, or format, or a higher cost) stops the
run at that point and waits. Never edit this block without the user asking.

## Protocol

### 1. Check the budget first

Read the series file. Check the balance of every paid service the run will use, and
price the run before the first paid call. If it does not fit the caps or the balance,
do fewer references; if not even one fits, stop and report the numbers.

### 2. Find breakouts

Use an outlier search: views compared with *that creator's own median*, not raw views.
With vidIQ connected, `vidiq_instagram_tiktok_outlier_search` covers Reels and TikTok,
and `vidiq_outliers` with `contentType: short` covers YouTube Shorts. Without a
connected source, ask the user for links. Do not substitute guesses.

Skip `used_references`. Prefer candidates where:
- the same hook or format shows up in **two or more** breakouts (one is luck),
- the result came from the format, not from a celebrity or a news event,
- this repo's available tools can make that kind of picture.

### 3. Break each one down

Follow `video-reference-analyst.md` Step 1, including the 5-aspect output. If the file
cannot be downloaded, use a connected watch tool (`vidiq_watch_shortform_content`) and
label the result "described by a tool, not measured". Then fill in:

| Field | Record |
|-------|--------|
| Proof | URL, views, creator median, multiple, date checked |
| Hook | Exact first line, first frame, on-screen text, seconds until the promise is clear |
| Rhythm | Shot count, average shot length, where the pace changes |
| Structure | Beats with timestamps: hook, setup, turns, payoff, loop or call to action |
| Sound | Voice, music, effects on cuts |
| Keep / leave | What transfers to our niche, and what belongs to that creator |

Write "not available" for anything not observed. Never estimate a number.

### 4. Write new scripts

Take the hook type, rhythm and structure. Do **not** take sentences, footage, music,
characters, a person's likeness or voice, or branding. Each script needs its own topic,
facts and wording, and a one-line note: "keeps X from <url>, changes Y".

- Check every factual claim against a source and list the sources with the script.
- Follow `skills/creative/short-form.md` for length, captions and safe zones.
- Read the script against the reference transcript. A shared sentence means a rewrite.

`scout` ends here: save the output (step 6) and report.

### 5. Produce (standing approval only)

Run the approved pipeline stage by stage as `AGENT_GUIDE.md` requires; the standing
approval replaces waiting at its listed `gates` and nothing else. For those gates, pass
`human_approved=True` and record `approval: "standing, series/<slug>.yaml"` in the
checkpoint metadata. Any gate not listed is written `awaiting_human`, and the run stops
there. Finish with the reviewer skill and watch the render before offering it.

### 6. Morning report

Save breakdowns and scripts to `projects/<slug>-<YYYY-MM-DD>/artifacts/overnight.md`,
append the reference URLs to `used_references`, and send:

1. Finished videos (or scripts), best first, each with its reference and the reason for it
2. What it cost, and what is left
3. Anything skipped, failed or unverified
4. One question: which ones to approve

After a yes, publish or schedule only those, to the series channel. Keep a "no" and its
reason in the series file as a comment so the next run learns from it.

## Running It Nightly

Do one `scout` run with the user first. Then, if they ask for a schedule, create it with
the scheduler of the environment they use, in their time zone, with the prompt
`/overnight-reels <slug> <mode>`. Before saying it is set, check that:

- the series file is pushed to the branch the scheduled session starts from,
- the scheduled session has the connectors and network access the run needs,
- nightly cost x 30 fits the monthly balance.

In a cloud session, files under `projects/` disappear with the container, so send
finished files to the user or upload them before the run ends.

## Common Failures

| Failure | Response |
|---------|----------|
| Credits run out mid-run | Finish with what is already paid for; report what was dropped |
| Only one breakout found | Write from it, marked "single example, weak evidence" |
| Reference depends on a face or a trend sound | Skip it; that part cannot be reused |
| Two formats wanted for one new channel | Make two series and ask which goes to the channel |
