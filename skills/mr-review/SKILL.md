---
name: mr-review
description: "Reviews the GitLab MR of the currently checked-out branch and posts user-approved findings back as line-anchored diff notes. Works for the user's own MR or a teammate's. GitLab-only (requires `glab`). Refuses if the MR's source branch isn't checked out. Supports `--dry-run`, and `--headless --mr-json <file> --out <dir>` for unattended callers: no `glab`, no questions, no posting; writes `review.md` + `findings.json`. `--since <sha> --prior <file>` narrows a headless run to the commits after `<sha>`."
disable-model-invocation: true
---

# /mr-review

Review the open MR on the current branch end to end: gather intent (ticket + MR description), run `requesting-code-review`, verify every finding against the real code, let the user curate, post the approved findings as line-anchored diff notes.

## When to use

Works on any MR whose source branch is checked out — the user's own (pre-flight self-review) or a teammate's (`glab mr checkout <iid>`). Authorship only changes tone: notes on a teammate's MR go to the author, so be precise and neutral.

Not for:
- An MR whose branch is **not checked out**. Verification needs a working tree; `git show` can't grep neighbours. Tell the user to `glab mr checkout <iid>` first.
- Ad-hoc comments — use `glab mr note` directly.
- GitHub PRs. GitLab-only; for GitHub run `requesting-code-review` by itself.

## Config

Optional `AI_SKILLS_*` env vars; recommended setup is one line in `~/.zshenv`:

```sh
[ -f ~/.config/ai-skills/config.env ] && source ~/.config/ai-skills/config.env
```

| Variable | Default | Purpose |
|---|---|---|
| `AI_SKILLS_MR_TOOL` | _(auto-detect)_ | Must resolve to `glab`. Unset → detect from `git remote get-url origin` (contains "gitlab" → `glab`). Anything else stops the skill with a "GitLab-only" message. |
| `AI_SKILLS_TICKET_PREFIX` | _(empty)_ | Ticket prefix (e.g. `PROJ`). Empty → match any `FOO-123`-shaped slug. |

Ticket lookup also needs a tracker MCP in the session (Step 2); without one the skill skips intent-from-ticket.

## Hard rules

- **GitLab only.** Resolve the tool early (`AI_SKILLS_MR_TOOL`, else origin URL). Not `glab` → stop; for GitHub suggest `requesting-code-review` directly.
- **Branch must match** the MR's `source_branch` (`glab mr view --output json`). Mismatch → stop; switching branches is the user's call.
- **Never post without confirmation.** Posting is irreversible — notifications fire, threads persist. The write-up goes through curation every time.
- **Never use `AskUserQuestion`.** Every question — clarifications, post confirmation, curation — is plain text with numbered options, then wait. The tool's countdown assumes a default on expiry; "which findings get posted to a shared MR" must not be answered by a timer.
- **Curation is two terminal prompts after a turn break** (Step 7c). Print the whole write-up, **end the turn**, then ask two sequential numbered prompts in a later turn: Recommended first, wait, then Optional. Never one combined list.
- **Write-ups go to a file and to the terminal**, whatever the count: meta block, counts, discrepancy report, overview table, every finding block. The user reads it in the terminal; the file is the record.
- **`Content-Type` header is mandatory** on `glab api ... --input -`; without it GitLab returns HTTP 415. Position-payload rules and a worked example: [references/glab-diff-notes.md](references/glab-diff-notes.md). Don't re-derive them.
- **Steps 5 and 6 always run**, however small the diff, whatever you already saw in it, and when the review will find nothing. Reading the diff yourself is not the review: Step 5 dispatches the reviewer, Step 6 verifies its findings with sub-agents. Skipping them because it looks quicker is the failure this rule is for.
- **Verification sub-agents read the actual files** at the MR tip, not summaries — that is the only way to catch hallucinated or stale findings.
- **Honor `--dry-run`** (`/mr-review --dry-run`, or "dry run" in the message): build the payloads, print them as the receipt, POST nothing.
- **Honor `--headless`** (`/mr-review --headless --mr-json <path> --out <dir> [--since <sha> --prior <file>]`): an unattended caller that gates and posts itself. No `glab`, no questions, no gate, no posting; two files written, then stop. Where it conflicts with a rule above, [Headless mode](#headless-mode---headless) wins.

## Workflow

### 1. Detect the MR and load the diff

**`--headless`:** no tool gate, no `glab mr view`, no `git fetch` — the MR comes from `--mr-json` and the guard compares `HEAD` with its `head_sha`; see [Headless mode](#headless-mode---headless).

Gate on the tool:

```bash
TOOL="${AI_SKILLS_MR_TOOL:-}"
[ -z "$TOOL" ] && git remote get-url origin 2>/dev/null | grep -qi gitlab && TOOL=glab
if [ "$TOOL" != "glab" ]; then
  echo "STOP: /mr-review is GitLab-only. Set AI_SKILLS_MR_TOOL=glab or use a GitLab remote."
  exit 1
fi
```

Fetch the MR:

```bash
glab mr view --output json
```

Capture `iid`, `source_branch`, `target_branch`, `title`, `description`, `web_url`, `diff_refs` (`base_sha`, `head_sha`, `start_sha`). The SHAs anchor the diff notes later.

**"merge request ID number required" + multiple matches** means several MRs share the branch (one open, others closed/merged). Call `glab mr view <iid> --output json` on each iid from the error; **auto-pick the single `state == "opened"`**. Two open → ask which. Zero open → stop, nothing to review.

Confirm the current branch equals `source_branch`; otherwise stop and surface the mismatch.

Get the unified diff from the captured JSON — don't re-invoke bare `glab mr view` (it errors again in the multi-MR case):

```bash
git fetch origin "$TARGET_BRANCH" --quiet   # target_branch from the captured JSON

# Guard: the local tip must be exactly the MR's head. Unpushed local commits (or
# an unpulled remote) make line math and verification diverge from what GitLab shows.
[ "$(git rev-parse HEAD)" = "$DIFF_HEAD_SHA" ] || {
  echo "STOP: local HEAD != diff_refs.head_sha — push or pull so the working tree matches the MR tip."
  exit 1
}

BASE_SHA="$DIFF_BASE_SHA"    # diff_refs.base_sha from the captured JSON
HEAD_SHA="$DIFF_HEAD_SHA"    # diff_refs.head_sha
git diff --unified=0 "$BASE_SHA".."$HEAD_SHA"
```

Review range, line math and position payloads all use the `diff_refs` SHAs. Once the guard passes, `HEAD` is the MR tip and the working tree is safe for verification.

### 2. Find the ticket (optional)

Runs only if a tracker MCP is in the session — ClickUp (`mcp__*clickup*`), Jira (`mcp__*jira*`), or Linear (`mcp__*linear*`). None → skip to Step 4 with "ticket unavailable" noted for the discrepancy report.

```bash
PATTERN="${AI_SKILLS_TICKET_PREFIX:-[A-Z]+}-[0-9]+"
```

Sources in order, stop at the first hit:

1. **Branch name** — regex anywhere (`feat/PROJ-456-add-thing`, `andrew/PROJ-789-fix`).
2. **MR title** — same regex, plus `[PROJ-123]` / `(PROJ-123)`.
3. **MR description** — same regex, plus any tracker URL the MCP understands (`app.clickup.com/t/<id>`, `<org>.atlassian.net/browse/<id>`, `linear.app/<org>/issue/<id>`). The URL's id segment is a raw task id — pass it straight to the get-task tool.
4. **Ask once**: "I couldn't find a ticket reference. Want to provide one, or proceed without?" `--headless`: don't ask; proceed with "ticket unavailable".

ClickUp fetch:

```
1. mcp__<clickup-server>__clickup_get_task(taskId="<TICKET>")
   # Many ClickUp setups accept custom ids directly here.

2. If that errors / returns nothing:
   mcp__<clickup-server>__clickup_search(query="<TICKET>")
   # Then take the first result whose custom_id matches exactly.
```

Jira / Linear: the analogous `get_issue` / `search` tools.

### 3. Score ticket confidence

Judge three dimensions — goal clarity, acceptance criteria, match to the diff:

| Level | Heuristic | What to do |
|---|---|---|
| High | Clear goal + criteria + diff matches | Primary source of truth for intent. |
| Medium | Clear goal, vague criteria | Use the goal; don't lean on missing criteria. |
| Low | Empty body, title-only, or unrelated to diff | **Ignore the ticket**; say so in the discrepancy report. |

A misread ticket produces worse findings than none. Don't invent criteria.

### 4. Build an intent summary

In a scratch note (this conversation, not a file):

- **Goal** (ticket, if confidence ≥ Medium) — one sentence.
- **MR description summary** — 2–3 bullets of what it claims.
- **What the diff actually does** — 2–3 bullets from reading the diff.

Flag: claims the diff doesn't deliver (a ticket acceptance criterion, or a claim in the description); substantial work the description omits; ticket and description disagreeing (when the ticket is trusted); the diff touching something the ticket scopes out; an unticked test plan, or a manual check the description promises but doesn't record. These are the **discrepancy report**. Each flag also becomes a `D` finding in Step 5, so it can be curated and posted; the report keeps the verdict.

**Verdict:** any flag → `⚠ needs attention`; none → `✓ matches`. Ticket unavailable (Step 2) or ignored (Step 3 Low) → append `(ticket unavailable)` / `(ticket ignored)`; the description-vs-diff comparison still runs and still sets the verdict.

### 5. Run the code review

```
Skill: requesting-code-review
```

Use the `requesting-code-review` that ships with this skill: from the same plugin when this one runs from a plugin (`reviewstation:mr-review` → `reviewstation:requesting-code-review`), not another plugin's skill of that name, such as `superpowers:requesting-code-review`.

Pass `BASE_SHA`/`HEAD_SHA` from Step 1. Reviewer template: `DESCRIPTION` = the intent summary; `PLAN_OR_REQUIREMENTS` = the ticket goal when confidence ≥ Medium, otherwise state that none were available.

The reviewer returns prose. Convert its `Issues` into the list below, mapping severity: `Critical` → `critical` (or `high` when no data-loss/security impact); `Important` → `medium` (or `high` when it breaks a user-visible path); `Minor` → `low`; style → `nit`. Ignore `Strengths`, `Recommendations`, `Assessment` — the merge verdict is never posted.

```
[
  {
    "id": "F1",
    "severity": "critical|high|medium|low|nit",
    "file": "path/to/file.py",
    "line_start": 42,
    "line_end": 42,
    "title": "short headline",
    "issue": "what the reviewer says is wrong",
    "recommendation": "what the reviewer suggests"
  },
  ...
]
```

No line numbers given → leave null and treat as file-level. Never invent them; guessed anchors produce wrong diff notes.

**Discrepancy findings.** Append one finding per Step 4 flag, ids `D1`, `D2`, … after the reviewer's `F` findings, with `file`, `line_start` and `line_end` null. `title` is the flag as a short headline; `issue` is the flag; `recommendation` is what would close it (change the code, or correct the description). Severity, and the label it gets in the [note body](#note-body):

| Flag | Severity | Label |
|---|---|---|
| A ticket acceptance criterion the diff doesn't deliver | `medium` | `issue (blocking)` |
| Something the description claims that the diff doesn't deliver, work it omits, ticket and description that disagree, a change the ticket scopes out | `low` | `issue (non-blocking)` |
| An unticked test plan, a missing manual check | `low` | `question (non-blocking)` |

A `✓ matches` verdict has no flags and adds no `D` finding.

### 6. Fan out to verify findings

**Group findings by file; one sub-agent per file**, in parallel (single message, many tool calls), `general-purpose` type, `model: sonnet` — a bounded read-and-judge task; the review pass stays on the session model for recall.

Per file, not per finding: it collapses redundant reads, and — more important — **a recommendation is often only wrong next to another finding on the same file.** One false positive can be exactly what makes a second finding's cheap remedy wrong. A per-finding agent can't see that; task 3 asks for it.

Findings with no `file` get one brief of their own. A `D` finding's brief gives the MR description and, when trusted, the ticket goal and criteria instead of a file: the sub-agent checks the claim against them and the diff (`issue_real: no` when the code or the description already covers it). The brief also lists every `F` finding (id, title and anchor), and the sub-agent names in `notes` any that makes the same point. Cap a wave at ~8 sub-agents; more files → consecutive waves.

```
Verify these code-review findings against the actual code on the current branch.

File: <file>

Findings:
  [<id>] Lines: <line_start>-<line_end>  (or "file-level")
         Issue: <issue text>
         Recommendation: <recommendation text>
  [<id>] ... (repeat per finding on this file)

Tasks:
  1. Read the file and the surrounding context for every cited location before judging
     any of them. If the lines have shifted, find the equivalent location.
  2. For each finding: confirm whether the described issue is actually present at the
     cited location on the current branch, and independently judge whether the
     recommendation, if applied, would resolve it without introducing a new problem.
  3. Check the findings against each other. Say so explicitly if one being wrong, or
     one being applied, changes whether another is real or makes another's
     recommendation wrong — that interaction is invisible to anyone reading a single
     finding in isolation.

Report per finding id, as briefly as the verdict allows:
  - issue_real: yes / no / partial — with one-sentence reason
  - fix_sound:  yes / no / risky   — with one-sentence reason
  - corrected_lines: <if the line numbers were wrong, give the right ones>
  - notes: anything else worth knowing, including any interaction found in task 3

Report what the code shows; don't restate the finding.
```

Aggregate into one table keyed by finding id.

### 7. Present findings, then curate

**`--headless`:** classify (7b) and build the 7a write-up as usual, but write it to `<out>/review.md`; no `$GITDIR` file, no hand-over, no 7c. See [Headless mode](#headless-mode---headless).

**7a. Presentation.**

**Classify first** (7b): the bucket sets each block's heading tag and the table's Bucket column.

**Location.** Always a file. `GITDIR="$(git rev-parse --absolute-git-dir)"`, `SLUG="$(git rev-parse --abbrev-ref HEAD | tr '/' '-')"`, write to `$GITDIR/mr-review-$SLUG.md` — never committed, invisible to `git status`, isolated per worktree, no `.gitignore` edit.

The file stands alone. In order:

1. **Meta block** — MR title and number, commit range, file/line counts, ticket + confidence.
2. **One-line count by severity**, then `excluded, and why` lines for every **Excluded** finding — not selectable, listed so nothing is silently dropped.
3. **Discrepancy report** (Step 4) — the verdict on the MR as a whole; it calibrates trust in the table, so it precedes it. **Heading: `## Discrepancy report — <verdict>`**, the verdict from Step 4 — `## Discrepancy report — ⚠ needs attention`, `## Discrepancy report — ✓ matches (ticket unavailable)`. The heading is what a reader scanning the file sees; a mismatch buried in prose under a neutral heading gets skipped. Flags as bullets under it, each ending `→ D<n>`, the finding it became; `✓ matches` gets one line naming what was compared. A flag whose `D` finding Step 6 refuted (Excluded) is dropped from the report, and the verdict follows the flags left: none left → `✓ matches`.
4. **Overview table** — the scan layer and index. `ID` links to the finding's anchor. `Headline` repeats the heading's headline verbatim, so a row is readable without opening the block.

   ```
   | ID | Headline | Sev | Anchor | Real? | Fix sound? | Bucket |
   |----|----------|-----|--------|-------|------------|--------|
   | [F1](#f1rec---every-dropdown-click-rewrites-user_roles) | every dropdown click rewrites user_roles | medium | service.py:62 | ✓ yes | ⚠ risky | Recommended |
   | [F2](#f2rec---route-test-asserts-nothing) | route test asserts nothing | medium | test_routes.py:107 | ✓ yes | ✓ yes | Recommended |
   | [F3](#f3skip---loop-could-be-a-comprehension) | loop could be a comprehension | nit | utils.py:40 | ✓ yes | ✓ yes | Optional |
   ```

   Anchors assume GitHub-style slugs (lowercase, brackets dropped, the ` - ` separator collapsing to three hyphens, spaces → hyphens). If your Markdown viewer slugifies differently the links just don't jump; they are navigation only.

5. **Cluster sections and finding blocks** — see [Finding write-up format](#finding-write-up-format).

**7b. Buckets** — exactly one per finding:

| Bucket | Rule | Heading tag (prompt) |
|---|---|---|
| **Recommended** | `issue_real ∈ {yes, partial}` AND `fix_sound != no` AND (severity ∈ {`critical`, `high`, `medium`} OR `**My read.**` is take at `low`/`nit` — e.g. the corrected diagnosis is materially useful) | `[Rec]` (Prompt 1, "Confirm to post") |
| **Optional** | every shown finding not Recommended — `low`/`nit` with a `skip` read, `fix_sound == risky`, or `fix_sound == no` on a real finding | `[Skip]` (Prompt 2, "Optional additions") |
| **Excluded** | `issue_real == no` (verified false positive), OR the sub-agent recommends declining | Not selectable. Listed in the `excluded, and why` lines. |

> **Precedence:** `medium`+ with `fix_sound == risky` → **Optional**. A real issue with a caveated fix is not posted on the skill's recommendation; the user opts in with the caveat visible in `Fix sound?`.

> **A comment or docstring that contradicts the code → Recommended,** at `low` or above, with a `Take:` read. The next agent to read it trusts it over the code, so it is a wrong instruction, not polish. Wording, a missing comment, or one that restates the code stays `nit` and Optional.

> **`partial` stays Recommended.** It usually means the bug is real but the reviewer's trigger diagnosis was wrong; the corrected diagnosis is what gets posted. Down-rating it would waste the verification.

> **A `D` finding an `F` finding already covers → Optional,** whatever its severity, with the read `Skip: F<n> covers this`. The user can still take it.

> **An unticked test plan or a missing manual check → Optional,** with the read `Skip: the author's own check; nothing for the reviewer to act on`. An open box such as "manual click-through" is the author's to tick; the user can still take it.

Recommended → heading tag `[Rec]`; Optional → heading tag `[Skip]`; Excluded → no block and no tag, not part of the decision surface.

**7c. Curate.**

1. Print the absolute path, then the whole write-up as your message text (not with `cat`: tool output is not reliably shown to the user). **Then END YOUR TURN** — a message that asks nothing. "Before" is a turn boundary, not text order.
2. In a *later* turn, two sequential numbered plain-text prompts. Prompt 1: Recommended only, default all, reply with numbers to drop; **wait**. Prompt 2: Optional only, default none unless named; skip when empty.
3. One line per finding: `[F3 medium] auth/repositories.py:128 — every dropdown click rewrites user_roles` plus a verification flag in parentheses where one applies. A `D` finding: `[D1 low] MR description — description says stacked branches are handled`.

```markdown
**Recommended — 4 findings.** Default is all of them. Reply with numbers to drop, or "go".

1. [F1 high] repositories.py:128 — dropdown click rewrites user_roles  (✓ verified)
2. [F3 medium] services.py:120 — duplicate 'Afdeling' enum  (⚠ lines shifted to 125–128)
3. [F4 medium] floorplan-editor.js:1543 — derefs state nulled mid-POST  (✓ verified)
4. [F6 medium] handlers.py:2455 — as_of not threaded  (✓ verified)
```

Order by severity. Never mix buckets. No reply → stop; don't post.

**Print a posted/skipped receipt** naming every finding before posting — the last thing the user sees before notifications fire.

### 8. Post the selected findings

**`--headless`:** never reached — write the two output files and end; see [Headless mode](#headless-mode---headless).

**Post through the `posting-mr-notes` skill** when it is installed: batch JSON, dry run, then **end the turn** on `Reply "post" to send N notes to MR !<iid>.` and post only after that reply. The curation replies choose the notes; the post still waits for that explicit "post".

**`--dry-run`**: skip the POSTs; print each payload as the receipt so the user can check anchors and body text, prefixed `[DRY-RUN] Would post 8 notes to MR !<iid>`.

Otherwise POST one discussion per finding — GitLab has no batch endpoint. Prefer one Python helper that loops and captures `discussion_id` + `note_id` per response over many parallel `Bash` calls; sequential is easier to debug when a payload is rejected, and the latency is negligible.

Payload skeleton (full rules in [references/glab-diff-notes.md](references/glab-diff-notes.md) — read it first; a wrong position silently anchors to the wrong file or 415s):

```python
{
  "body": "<the finding's note body>",
  "position": {
    "position_type": "text",
    "base_sha":  "<diff_refs.base_sha>",
    "head_sha":  "<diff_refs.head_sha>",
    "start_sha": "<diff_refs.start_sha>",
    "new_path":  "<file>",
    "old_path":  "<file>",            # same unless rename
    "new_line":  <int or null>,
    "old_line":  <int or null>,
    # multiline only:
    "line_range": {
      "start": {"new_line": <s>, "old_line": <s_old_or_null>, "type": "new|old|expanded"},
      "end":   {"new_line": <e>, "old_line": <e_old_or_null>, "type": "new|old|expanded"}
    }
  }
}
```

`line_start == line_end` → omit `line_range`. Ranges → both endpoints.

**File-level findings**, every `D` finding among them, post as a general MR note:

```bash
glab mr note create <iid> --message "<body>"
```

It prints the note URL; capture it for the receipt.

**Diff-note URLs**: the `POST .../discussions` response carries `id` (discussion) and `notes[0].id` (note). Build `{mr_web_url}#note_{notes[0].id}` — that anchors the browser to the note.

### 9. Print the receipt

```
Posted N diff notes + M general notes to MR !<iid>. (<mr_web_url>)

| ID | Severity | Anchor | URL |
|----|----------|--------|-----|
| F1 | critical | doors_table.html:43 | <mr_web_url>#note_<note_id> |
...
```

Dry-run: "[DRY-RUN] Would post", URL column `(dry-run — not sent)`.

Restate the **Excluded** findings with their one-line reasons. Every finding ends as Posted, Optional-not-picked, or Excluded-with-reason.

## Finding write-up format

The per-finding blocks in the write-up file (Step 7a). A block holds the reviewer's read and, quoted, the exact note that would be posted ([Note body](#note-body)).

```markdown
### F1[Rec] - Refused offerte accept still commits the vastgesteld ijkpunt
`medium` · `offerte_versie_repository.py:275` · verification **verified as claimed**

**My read.** Take: the MR claims every route rolls back; this one doesn't. Flag is off in prod.

> **issue (blocking):** A refused offerte accept still commits the vastgesteld ijkpunt.
>
> `service.accept` saves the ijkpunt (`offerte_versie_service.py:247`) before the versie
> save, which this MR makes refuse a closed-only versie. `offerte_versie_accept` catches
> that refusal inside `get_request_uow` (`handlers.py:508`) and returns a 303, so the UoW
> commits the ijkpunt anyway. Every refused accept (second tab, back-button resubmit)
> leaves an extra price point that verantwoording can pick.
>
> **Fix:** move the `try/except BusinessRuleViolationError` outside
> `async with get_request_uow(request)`. Reordering the service alone is not enough.

---
```

**Rules:**

- **Heading: `### <id>[Rec|Skip] - <headline>`.** ID, recommendation tag, headline — nothing else. The tag is the bucket from 7b: `[Rec]` for Recommended, `[Skip]` for Optional, so the call is readable from the outline without opening the block. The heading is also the table's link target; a 120-character headline fails both jobs.
- **One metadata line under the heading**, `·`-separated, in order: severity, anchor(s) as code spans, verification delta flag.
  - Bucket does not repeat here — the heading tag carries it.
  - Anchors are code spans (`` `services.py:120` ``); chain with `→` when the fix spans two places. No line → `(file-level)` or the path it concerns; a `D` finding → `(MR description)`. Match the table's Anchor column.
  - Delta flag: 2–4 words as `verification **<flag>**` — label plain, flag bold. Typical: verified as claimed, corrected the remedy, inverted the diagnosis, widened the line range, downgraded to partial; coin one when none fits.
- **`**My read.**` is for the user only — never posted.** `Take:` or `Skip:`, then one sentence why. A second sentence only when verification corrected the reviewer ("Verification inverted the diagnosis: …") or the fix lies outside the diff's hunks or wider than this branch.
- **The note, quoted**: the finding's [note body](#note-body) verbatim, `> ` on every line and `>` on blank ones. The reader sees exactly what gets posted.
- **Heading tag and `**My read.**` agree** — `[Rec]` ⇔ `Take:` ⇔ Recommended, `[Skip]` ⇔ `Skip:` ⇔ Optional. A `Take:` read at `low`/`nit` is the Recommended criterion for that severity (7b), so bucket it Recommended and tag it `[Rec]`. A `Take:` read on a `risky` fix is the read being wrong — precedence keeps the bucket Optional, so the read becomes `Skip:` with the caveat named. When they disagree at write time, one of them is wrong; fix it before the next block.
- **`---` between every finding**, including within a cluster.
- **Cluster when findings share a mechanism**: `## Cluster A — <the mechanism>` plus one line on how they interact ("F1's write-back closes F6"). Every finding inside keeps its full block, metadata line and `---`.
- **Overview table first** — after the counts and excluded lines, before the clusters; it covers every finding.

## Note body

The text posted to GitLab, and the only description of a finding: the write-up quotes it, `findings.json` carries it as `note_body`, reviewstation shows and posts it. Written for the author reading in the diff view.

```markdown
**<label>:** <the headline as one full sentence>

<one paragraph, ~4 sentences: the trigger, what happens, and last the consequence the
author or a user would see. `file:line` as code spans.>

**Fix:** <one or two sentences; a bullet per edit when more than one>
```

Labels follow [Conventional Comments](https://conventionalcomments.org/), set by the severity:

| When | Label |
|---|---|
| Something is wrong now, `critical` / `high` / `medium` | `issue (blocking)` |
| Something is wrong now, `low` | `issue (non-blocking)` |
| Works but could be better (missing test, doc wording) | `suggestion (blocking)` at `medium` and up, `suggestion (non-blocking)` at `low` |
| `nit` | `nitpick` |
| A question only the author can answer | `question (non-blocking)` |

Rules:

- **The lead line states the defect.** Label, then the headline as a sentence. A reader who stops there knows what is wrong and whether it blocks.
- **One paragraph, no step lists.** Consequence last. When verification corrected the reviewer, state the corrected mechanism only; the correction itself goes in `**My read.**`. No runtime consequence → name who is misled and when. Never invent a failure mode.
- **`**Fix:**` is actionable** — real code line, real helper, real fixture. Say when it's a pure test addition. When verification found no sound fix, keep the line and say what a fix has to achieve ("lock on the scope key before the scope read") — never drop it.
- **A `nitpick` may skip the paragraph**: lead line and `**Fix:**` only.
- **Nothing reviewer-only**: no severity word, no verification metadata, no Take/Skip, no finding ids (`F3`, `D1`) — the author can't see them.

## Headless mode (--headless)

```
/mr-review --headless --mr-json <path/to/mr.json> --out <dir> [--since <sha> --prior <file>]
```

For an unattended caller: a local daemon running `claude -p --permission-mode dontAsk` in a detached worktree checked out at the MR head. It wants the review, the verification and the buckets; it gates and posts itself, from the files this mode writes. There is no `glab` and nobody to answer.

**Never ask anything.** No `AskUserQuestion`, no plain-text question that waits for a reply. Where a step would ask, take the path below.

| Step | Headless |
|---|---|
| 1 | Skip the tool gate, `glab mr view` and `git fetch` (the caller already fetched). The MR is `--mr-json`: the raw `glab api projects/<id>/merge_requests/<iid>` object, carrying every field Step 1 captures. The guard becomes `git rev-parse HEAD` == `diff_refs.head_sha` (detached HEAD is fine); mismatch → write nothing, end with the line `QUESTION: HEAD <x> != head_sha <y>`. The `git diff` runs as usual. |
| 2 | Branch name is the JSON's `source_branch` (HEAD is detached). No ticket → don't ask; continue, "ticket unavailable". ClickUp lookup (`clickup_get_task` / `clickup_search`) still runs. |
| 3 | Unchanged. |
| 4 | Build the intent summary (the reviewer needs it); skip the discrepancy flags and `D` findings. The caller runs its own description check. |
| 5–6 | Unchanged, and never skipped: run the reviewer and the verification sub-agents however small the diff (see Hard rules). |
| 7 | Classify (7b) and build the 7a write-up as usual, without the discrepancy report, written to `<out>/review.md`. No `$GITDIR` file, no terminal hand-over, no 7c. |
| 8–9 | Don't run. Nothing is posted. |

**Output** — exactly two files in `--out`, nothing written anywhere else:

1. **`review.md`** — the 7a write-up: meta block, counts, `excluded, and why` lines, overview table, finding blocks.
2. **`findings.json`** — written **last**, after `review.md`, and only once complete: the caller reads it when the turn ends and sends back once what it refuses. Every key present; `null` where one doesn't apply. The caller's contract: `internal/app/prompts/findings-format.md` in reviewstation.

```json
{
  "spec": 2,
  "summary": "Two or three sentences: what the MR gets right and what blocks it.",
  "findings": [{
    "severity": "critical|high|medium|low|nit",
    "title": "short headline",
    "file": "path/from/repo/root.py",
    "side": "new",
    "line_start": 62,
    "line_end": 62,
    "note_body": "…",
    "ai": {
      "real": "yes|no|partial",
      "sound": "yes|no|risky",
      "suggest": "blocking|non-blocking|follow-up|skip|null",
      "why": "the My read reason",
      "evidence": "verified as claimed. …"
    }
  }]
}
```

- `spec` — always `2`.
- `summary` — two or three sentences: what the MR gets right and what blocks it. Shown on reviewstation's Overview, never posted.
- `findings` — every `F` finding, Excluded included, in id order and without ids: reviewstation numbers them `F1`, `F2`, … in that order (after the `--prior` ones with `--since`), so `review.md`'s ids match. `title` is the heading's headline.
- `line_start` / `line_end` — the verified lines (`corrected_lines` when Step 6 gave them). File-level → both `null`.
- `side` — `new` when the lines are added or unchanged (numbers of the new file), `old` when they are removed (numbers of the old file). Reviewstation builds the GitLab position from `file`, `side` and the lines; lines outside the diff post as a general comment.
- `note_body` — the [note body](#note-body), exactly as the write-up quotes it. Excluded findings have no block and are never posted: `null`.
- `ai` — what you make of the finding. Reviewstation shows it apart from the note, as the AI's, and never posts it.
  - `real` and `sound` — Step 6's bare `issue_real` and `fix_sound` verdicts.
  - `suggest` — your pick, in the reviewer's words. The reviewer posts a note with a weight, and the weight sets its label's decoration. A Recommended finding is `blocking` or `non-blocking`, as its label says (a `nitpick` is non-blocking), or `follow-up` when its fix belongs in another MR (outside the diff's hunks, or wider than this branch): the note then asks the author for a ticket. Optional and Excluded are `skip`. `null` for a finding that isn't Excluded and whose Step 6 verdict is `issue_real: partial` or `fix_sound: risky`: those are the reviewer's call, so reviewstation leaves them undecided. `review.md` keeps its 7b tag and `**My read.**`.
  - `why` — the `**My read.**` text without its label and without `Take:` or `Skip:`; for an Excluded finding, its `excluded, and why` reason.
  - `evidence` — the metadata line's delta flag, then Step 6's reasons and any interaction it found.

Write both files with the Write tool, not a shell heredoc — the bodies are full of quotes and backticks. In `findings.json`, JSON-escape the markdown strings (`\n`, `\"`, `\\`). Then check it parses:

```bash
python3 -c 'import json,sys; json.load(open(sys.argv[1]))' "<out>/findings.json"
```

`dontAsk` denies anything not pre-allowed; if this is denied, re-read the file and check the escaping by eye. On any error, fix and rewrite.

**End the turn** with one line of counts per bucket — `MR !<iid>: 2 recommended, 1 optional, 1 excluded → <out>`. Zero findings is valid: `findings.json` has `"findings": []`.

### Only the new commits (`--since <sha> --prior <file>`)

The caller already reviewed this MR up to `<sha>`; the author has since added commits on top. Review only those commits. The caller merges the result into the findings it already has.

- **Both flags or neither.** One without the other → write nothing, end with `QUESTION: --since and --prior go together`.
- **Step 1:** the guard and the full diff as usual. Also `git merge-base --is-ancestor <sha> HEAD`; on failure write nothing and end with `QUESTION: <sha> is not an ancestor of HEAD`.
- **Step 4:** build the intent summary (the reviewer needs it); skip the discrepancy flags. No `D` findings.
- **Step 5:** pass `BASE_SHA=<sha>` (not `diff_refs.base_sha`) and `HEAD_SHA=diff_refs.head_sha`. Add to `DESCRIPTION`: "Follow-up review: only the commits in `<sha>..HEAD`. The whole MR is `<diff_refs.base_sha>..HEAD`; read it for context, but report only issues on lines these commits added or changed. Already raised, don't repeat:" followed by one line per `--prior` finding: `<id> <title> (<file>:<line_start>)`.
- **After Step 5:** drop a finding whose lines are outside the `<sha>..HEAD` diff, and one that raises the same issue as a `--prior` finding (same file and problem; its lines may have shifted). Number the rest `F<n+1>`, `F<n+2>`, … after the highest `F<n>` in `--prior`.
- **Steps 6–7:** unchanged.
- **`position`:** built from the full MR diff (`diff_refs.base_sha..head_sha`), as always: GitLab anchors notes against the whole MR, not the range.
- **Output:** the same two files in `--out`; `summary` covers only the new commits, and the `review.md` meta block names the range `<sha7>..<head7>`.

`--prior` holds every finding the caller has, lines as of an earlier head (they may have shifted):

```json
{"findings": [{"id": "F3", "title": "…", "file": "a.go", "line_start": 12, "line_end": 14}]}
```

## Failure modes

- **Tool doesn't resolve to `glab`** — stop, point at Config. Never attempt with `gh`; the diff-note API differs entirely.
- **`glab mr view` returns nothing** — no MR. Suggest `glab mr create --draft` (omit `--reviewer` unless `$AI_SKILLS_REVIEWERS` is set) and stop.
- **Local tip ≠ `diff_refs.head_sha`** — pull or push until they match; anchors and verification would otherwise target code the MR doesn't have. The Step 1 guard enforces this.
- **Reviewer returns no findings** — valid. With `✓ matches` there is nothing to curate: write the report, post nothing. Otherwise the `D` findings go through curation.
- **Tracker MCP unavailable** — proceed; note "ticket unavailable" in the discrepancy report.
- **Invented line numbers** — `issue_real: no` because the cited line doesn't contain the cited problem is a hallucination, not a finding.

## Why this shape

**Verification fan-out.** LLM reviewers pattern-match on diff text and over-trigger; verification catches that before the user filters 30 items by hand. **Discrepancy report.** Finding-level review misses "is this MR doing what it claims?" — often where the biggest issue is. The verdict lives in the heading because a report without one reads as background prose and gets skipped even when it flags a mismatch. Each flag also becomes a `D` finding: a mismatch you can only read about never reaches the author.

**Turn break before curation.** A report and its first prompt in one turn ask the user to curate findings they never read. Ending the turn on the report puts the reading before the question.

**Two prompts, not one list.** Recommended and Optional have opposite defaults (all out unless subtracted vs none out unless named); one flat list can't express that. Two sequential prompts can, one default each.

**Text, never `AskUserQuestion`.** Its countdown assumes a default on expiry, and the decision here is "post to a shared MR". Its labels also truncate; numbered text has no 4-option ceiling.

**`--dry-run`.** First run on a real MR, you don't know the anchor math is right for this layout. Eight notes on wrong lines are irreversible; a dry run costs one round trip.

**Open-MR resolution.** Branches accumulate one open MR plus closed/merged ones. Auto-picking the single open one matches intent nearly always; stop only at two opens or zero.
