# Converting the Claude-Specific Setup Back to Generic (Multi-Tool)

This repo was collapsed from a portable multi-tool architecture (`/skills/*.md` +
`AGENTS.md` router, with `.claude/skills/*/SKILL.md` as *generated* output) into a
Claude-Code-only one (`.claude/skills/*/SKILL.md` hand-maintained directly, no
`skills/`, no `AGENTS.md`, no generator script) — see `project-plan-skill-files.md`
round 7 for the full rationale.

This file is the reverse procedure: how to reconstruct the generic architecture
*from* whatever the Claude-specific setup has grown into by the time you do this,
without losing anything learned or fixed along the way. It's meant to be followed
once, in full, when you're ready — not run incrementally.

**Read this first:** the round trip is safe and close to mechanical *because* it's
a one-time conversion, not an ongoing sync. Don't try to keep `skills/` and
`.claude/skills/` both alive at once — that reintroduces the exact drift problem
the original generator existed to prevent.

---

## Step 0 — Snapshot before you start

```bash
git add -A && git commit -m "checkpoint before reverting to generic multi-tool setup"
# or, if you don't want a real commit yet:
git stash push -u -m "pre-generic-conversion snapshot"
```

You want a clean point to diff the final result against (Step 8) and to recover
from if a step below goes wrong.

## Step 1 — Classify every skill: topic vs. artifact

In the generic architecture, five files lived in `skills/artifacts/` instead of
`skills/` directly — they're templates/references the agent *produces or consults*,
not rules it follows. As of the collapse, those five are:

```
pr-test-checklist
security-review-checklist
test-boilerplate-snippets
definition-of-done
ci-quality-gates
```

**If you added new artifact-style skills since the collapse, add their names to
this list before continuing.** There's no structural marker distinguishing them
from topic skills in the current flat `.claude/skills/` layout — this list is the
only source of truth for that distinction unless you've been tagging new artifact
skills with `metadata: {kind: artifact}` in their frontmatter as you create them
(worth doing going forward regardless of when you convert — it turns this step
from "remember" into "grep").

## Step 2 — Copy content into `skills/`

```bash
mkdir -p skills/artifacts

ARTIFACT_NAMES="pr-test-checklist security-review-checklist test-boilerplate-snippets definition-of-done ci-quality-gates"
# extend the line above first if Step 1 found more

for d in .claude/skills/*/; do
  name="$(basename "$d")"
  is_artifact=false
  for a in $ARTIFACT_NAMES; do
    [[ "$name" == "$a" ]] && is_artifact=true
  done
  if $is_artifact; then
    cp "$d/SKILL.md" "skills/artifacts/$name.md"
  else
    cp "$d/SKILL.md" "skills/$name.md"
  fi
done
```

This copies frontmatter (`name`/`description`) unchanged — that part of the format
never diverged from the original convention.

## Step 3 — Reverse the cross-reference paths

Every skill body currently references its siblings as `/.claude/skills/<name>/SKILL.md`.
Rewrite those back to the original `/skills/<name>.md` form, then re-target the
subset that point at artifacts specifically into `/skills/artifacts/<name>.md`:

```bash
# Pass 1: general reversal, all skills
perl -pi -e 's#/\.claude/skills/([a-z0-9-]+)/SKILL\.md#/skills/$1.md#g' skills/*.md skills/artifacts/*.md

# Pass 2: fix up references that point at an artifact specifically
for a in $ARTIFACT_NAMES; do
  perl -pi -e "s#/skills/${a}\\.md#/skills/artifacts/${a}.md#g" skills/*.md skills/artifacts/*.md
done
```

This is the exact mirror of the forward transform used during the collapse
(`/skills/<name>.md` → `/.claude/skills/<name>/SKILL.md`), which was tested on a
scratch copy and verified byte-for-byte before being applied — same discipline
applies in reverse. **Diff a couple of files by hand afterward** to confirm the
rewrite landed cleanly before moving on.

You'll also need to manually reintroduce the two files that had *hand-written*
`AGENTS.md`-specific prose rather than a mechanical path (`feature-development-workflow`
and `security-audit-workflow` — they currently reference `CLAUDE.md` and describe
native auto-discovery instead of a Skill Index). Reword those back to reference
`AGENTS.md`'s Skill Index and Protocols & Integration section once that file exists
again (Step 5).

## Step 4 — Restore the generator script

`scripts/build-claude-skills.sh` was never committed to git and isn't recoverable
any other way — the exact, already-debugged version is reproduced in full below.
Restore it verbatim rather than rewriting it from scratch.

```bash
mkdir -p scripts
cat > scripts/build-claude-skills.sh << 'SCRIPT_EOF'
#!/usr/bin/env bash
#
# Generates .claude/skills/<name>/SKILL.md from the canonical content in skills/.
#
# WHY THIS IS GENERATED RATHER THAN HAND-WRITTEN
# ----------------------------------------------
# This repo's architecture principle is one canonical content file per skill
# (see project-plan-skill-files.md). Hand-maintaining a second copy under
# .claude/skills/ would create exactly the drift that principle exists to prevent.
#
# A thin "pointer" SKILL.md (frontmatter + "see skills/x.md") was the original
# plan, but pointers only resolve when this repo is checked out inside the project
# being worked on. Skills installed to ~/.claude/skills/ or shipped as a plugin
# have no such file to point at, so the pointer silently resolves to nothing.
#
# Generating self-contained skills keeps skills/ as the single source of truth
# while producing output that works wherever it is installed. Never edit anything
# under .claude/skills/ by hand — edit skills/ and re-run this script.
#
# Every file under skills/ (including skills/artifacts/) carries its own
# name/description frontmatter — that is the only source of truth for a skill's
# description. This script must never hardcode one: a description that lived only
# in this script, disconnected from the file it described, previously let two
# artifact descriptions drift silently (advertising Vue 2 and Trivy content
# neither file actually had), because neither a normal build nor --check ever
# reads the file itself to catch it — both just re-emit the same wrong string.
#
# Usage:  ./scripts/build-claude-skills.sh
#         ./scripts/build-claude-skills.sh --check    # verify output is current (CI)

set -euo pipefail

REPO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
SRC_DIR="$REPO_ROOT/skills"
OUT_DIR="$REPO_ROOT/.claude/skills"
CHECK_MODE=false

case "${1:-}" in
  "") ;;
  --check) CHECK_MODE=true ;;
  *)
    echo "ERROR: unknown argument '$1'" >&2
    echo "Usage: $0 [--check]" >&2
    exit 1
    ;;
esac

if [[ "$CHECK_MODE" == true ]]; then
  COMMITTED_DIR="$OUT_DIR"
  OUT_DIR="$(mktemp -d)"
  trap 'rm -rf "$OUT_DIR"' EXIT
fi

# Extract the value of a single-line frontmatter key.
frontmatter_value() {
  awk -v key="$2" '
    NR == 1 && $0 == "---" { inside = 1; next }
    inside && $0 == "---"  { exit }
    inside && index($0, key ": ") == 1 { print substr($0, length(key) + 3); exit }
  ' "$1"
}

# Print the file body (everything after the closing frontmatter delimiter).
# Files without frontmatter are emitted whole.
body_after_frontmatter() {
  awk '
    NR == 1 && $0 == "---" { inside = 1; next }
    inside && $0 == "---"  { inside = 0; started = 1; next }
    !inside && (started || NR == 1) { print }
    !inside && !started && NR > 1 { print }
  ' "$1"
}

emit_skill() {
  local src="$1" name="$2" description="$3" canonical="$4"
  local dest_dir="$OUT_DIR/$name"
  mkdir -p "$dest_dir"
  {
    echo "---"
    echo "name: $name"
    echo "description: $description"
    echo "---"
    echo
    echo "<!-- GENERATED FILE — DO NOT EDIT."
    echo "     Source: $canonical"
    echo "     Regenerate: ./scripts/build-claude-skills.sh"
    echo
    echo "     Cross-references below of the form \`/skills/<name>.md\` refer to the"
    echo "     sibling skill of that same name, installed alongside this one. -->"
    # Body is emitted verbatim — a generator must never transform the content it
    # copies, or the output stops being a faithful reflection of the source.
    body_after_frontmatter "$src"
  } > "$dest_dir/SKILL.md"
}

if [[ ! -d "$SRC_DIR" ]] || ! compgen -G "$SRC_DIR"/*.md > /dev/null; then
  echo "ERROR: $SRC_DIR has no .md files — refusing to wipe $OUT_DIR." >&2
  echo "Nothing to generate from; confirm skills/ exists and is populated before running this." >&2
  exit 1
fi

# Snapshot what's there before wiping, so a rename/removal in skills/ can be
# reported explicitly instead of just silently vanishing from .claude/skills/.
old_names=()
if [[ -d "$OUT_DIR" ]]; then
  for d in "$OUT_DIR"/*/; do
    [[ -d "$d" ]] || continue
    old_names+=("$(basename "$d")")
  done
fi

rm -rf "$OUT_DIR"
mkdir -p "$OUT_DIR"

count=0
generated_names=()

for src in "$SRC_DIR"/*.md "$SRC_DIR"/artifacts/*.md; do
  name="$(basename "$src" .md)"
  description="$(frontmatter_value "$src" description)"
  if [[ -z "$description" ]]; then
    echo "ERROR: $src has no frontmatter description — cannot generate a skill." >&2
    exit 1
  fi
  canonical="${src#"$REPO_ROOT"/}"
  emit_skill "$src" "$name" "$description" "$canonical"
  generated_names+=("$name")
  count=$((count + 1))
done

if [[ "$CHECK_MODE" == true ]]; then
  # Compare a fresh build against what is committed. `git diff` alone is not
  # sufficient here — it reports clean for files that were never added.
  if diff -rq "$COMMITTED_DIR" "$OUT_DIR" >/dev/null 2>&1; then
    echo "OK: .claude/skills/ is up to date with skills/ ($count skills)."
  else
    echo "ERROR: .claude/skills/ is out of date with skills/." >&2
    diff -rq "$COMMITTED_DIR" "$OUT_DIR" 2>&1 | sed 's/^/  /' >&2 || true
    echo "Run ./scripts/build-claude-skills.sh and commit the result." >&2
    exit 1
  fi
else
  removed_names=()
  for old in "${old_names[@]}"; do
    is_current=false
    for cur in "${generated_names[@]}"; do
      [[ "$old" == "$cur" ]] && { is_current=true; break; }
    done
    [[ "$is_current" == false ]] && removed_names+=("$old")
  done

  if [[ ${#removed_names[@]} -gt 0 ]]; then
    echo "Removed ${#removed_names[@]} old skill(s) no longer in skills/: ${removed_names[*]}"
  fi
  echo "Generated $count skills into .claude/skills/"
fi
SCRIPT_EOF
chmod +x scripts/build-claude-skills.sh
```

Note what this script does *not* do: it never hardcodes a per-artifact description
(that bug — two artifact descriptions silently drifted because they lived only in
the script, disconnected from the files they described — was found and fixed
before the collapse; don't reintroduce a hardcoded table if re-deriving this
script from a different memory of it).

## Step 5 — Reconstruct `AGENTS.md`

`CLAUDE.md` already holds the two sections that matter most and were never really
about routing — copy them back in unchanged:

- **Non-Negotiable Rules**
- **Trusted Sources / Authority Order**
- The stack description line

What's missing is the **Skill Index table** — one row per topic skill mapping a
short task description to its file path — and the **Artifacts table**. Derive
both directly from each skill's frontmatter `description`:

```bash
for f in skills/*.md; do
  name="$(basename "$f" .md)"
  desc="$(awk '/^description: /{sub(/^description: /,""); print; exit}' "$f")"
  echo "| $desc | \`/skills/$name.md\` |"
done
```

The raw `description` text is usually more verbose than the original hand-tuned
"Task" column phrasing was — treat the script's output as a first draft and
tighten each row afterward, not as the final table. Same approach for the
Artifacts table using `skills/artifacts/*.md`.

Also restore:
- The intro line naming the supported tools (Claude Code, Codex, Cursor, Cline,
  Windsurf, OpenHands, or whichever set is still accurate by then)
- The "Protocol and Integration Scope" section (currently living in `CLAUDE.md`,
  copy it back — reference `/skills/<name>.md` paths again instead of bare skill
  names)
- A "Notes for specific tools" closing section — see `git show 0208f86:AGENTS.md`
  for the exact original wording as a starting point, but verify its claims
  against current reality before reusing them: that version described
  `.claude/skills/*/SKILL.md` auto-triggering as already working, which was true
  *then* only because Claude Code's native discovery was already live — the
  wording doesn't need correction, but re-verify it rather than assuming.

## Step 6 — Decide the fate of `CLAUDE.md`

`CLAUDE.md` didn't exist before the collapse — it was created specifically to hold
what `AGENTS.md` used to serve Claude Code as a fallback. Once `AGENTS.md` exists
again, delete `CLAUDE.md`: `rm CLAUDE.md`. Claude Code will fall back to `AGENTS.md`
same as it originally did, and same as every other tool already does.

## Step 7 — Rewrite `README.md`

Don't try to reconstruct the old wording verbatim from memory — `git show
0208f86:README.md` has the last fully-committed pre-collapse version as a
structural reference (Architecture section, Quick Start per tool table, "Start
here", "What's covered", "Security posture", "Extending this repo"). Use it as a
skeleton, but:

- Regenerate "What's covered" from whatever skills actually exist by then — it
  will very likely include content added during the Claude-only development
  period that this table doesn't know about.
- The historical version had a documented inaccuracy (claiming `.claude/skills/`
  auto-trigger was "not yet built" when reconstructing it, that's no longer true —
  say plainly that it works, since by definition it does once Step 8 passes).

## Step 8 — Regenerate and verify the round trip was lossless

```bash
./scripts/build-claude-skills.sh
```

This regenerates `.claude/skills/` from the new `skills/` tree — banners and all,
exactly like it worked before the collapse. To confirm nothing was lost or
corrupted in the round trip, diff the regenerated output against your Step 0
snapshot with the *forward* transform re-applied to the snapshot (the same
substitution used during the original collapse):

```bash
# From the Step 0 checkpoint, for one file at a time as a spot check:
git show <checkpoint-ref>:.claude/skills/backend-security-review/SKILL.md \
  | perl -pe 's#/skills/([a-z0-9-]+)\.md#/.claude/skills/$1/SKILL.md#g' \
  | diff - <(perl -pe 's#/skills/([a-z0-9-]+)\.md#/.claude/skills/$1/SKILL.md#g' .claude/skills/backend-security-review/SKILL.md | grep -v '^<!-- GENERATED\|^     Source:\|^     Regenerate:\|^     Cross-references\|^     sibling skill')
```

If that comes back empty for a representative sample of files, the conversion
preserved content exactly — the only differences should be the banner and the
path convention, both of which are expected and correct for generated output.

## Step 9 — Log it

Add a new round to `project-plan-skill-files.md`'s changelog, matching the
existing format: what prompted converting back, what changed, what (if anything)
was learned during the Claude-only period that's now reflected in the restored
generic content.

---

## Appendix — keeping this easy going forward

Two cheap habits, while developing in the current Claude-only setup, keep this
conversion mechanical instead of archaeological:

1. **Tag new artifact-style skills** with `metadata: {kind: artifact}` in their
   frontmatter as you create them, so Step 1 is a `grep` instead of a memory
   exercise.
2. **Keep this file's Step 1 artifact list current** whenever you add one, rather
   than relying on tag #1 alone — belt and suspenders, since the tag only helps
   if every future skill actually gets it.
