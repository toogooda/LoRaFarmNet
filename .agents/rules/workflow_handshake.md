# Workspace Ordered Workflow & Repo Scope Isolation (Tier 1)

## Repo Scope Isolation (CRITICAL)
- **Nested repos (`Gateway/*`, `Libraries/*`, `Nodes/*`) stay strictly locked read-only** by default — never load their rules/profiles and never modify them unless explicitly selected in Step 2.
- **Shared libraries (`Libraries/LoRaNetLibrary`, `Libraries/nano64DeepSleep`)** MUST NEVER be modified without explicit separate permission from Andrew.
- **Root `LoRaFarmNet` non-code housekeeping (direct to `master`, no PR needed):** Saving finalized `specs/<###>/spec.md`, editing `.agents/` rules/profiles, or updating `LoRaFarmNet.code-workspace` is automatically eligible without unlocking nested repos and may be committed/pushed directly to `LoRaFarmNet` `master` (still only with Andrew's explicit approval — no feature branch or PR overhead). **`templates/` is NOT housekeeping** — it stays opt-in and strictly under Rule #1 (feature branch + PR) because `.typ` / `manifest.json` changes affect Gateway onboarding.

## Mandatory Ordered Workflow
1. **Common First:** Start with only Tier 0 (Global) and Tier 1 (Workspace) loaded.
2. **Pick & Lock Repo Scope:** Identify/confirm target nested repo(s). All other nested repos — **and explicitly `Libraries/LoRaNetLibrary` and `Libraries/nano64DeepSleep`** — stay **read-only / out-of-scope** unless explicitly added by Andrew. (Root `LoRaFarmNet` housekeeping for `specs/`, `LoRaFarmNet.code-workspace`, and the Repo Index is automatically eligible when needed.)
3. **Load Selected Repo Rules & Matching MCU Profile (+ Tight Summary):** Read only the selected repo's `<Repo>/.agent/rules/RepoRules.md` + matching `LoRaFarmNet/.agents/profiles/<profile>.md` (+ any secondary workflow file it references). Never load rules or profiles for unselected repos. Print a **tight summary of the loaded MCU Profile and Repo items** (Tier 2 & Tier 3 only — not Tier 0/1) so Andrew can immediately spot anything stale.
4. **Check Local Repo State & Unmerged PRs (Read-Only):** Check branch, uncommitted changes, and any open/unmerged PRs for each selected repo. If clean on the default branch (`main`/`master`) with no open PRs, skip silently; otherwise report the current state to Andrew so he can decide what to do before proceeding.
5. **GitHub Issue Check:** Ask Andrew if a GitHub issue number is being used; if so, retrieve its details (read-only) from **`toogooda/LoRaFarmNet`** (all GitHub issues live in the public top-level `toogooda/LoRaFarmNet` repo so customers can raise and track them — never inside private nested repos).
6. **High-Level Scope:** Start from Andrew's high-level scope prompt (or retrieved GitHub issue).
7. **Interactive High-Level Questions:** Discuss high-level scope/options in plain text (concise, ≤ 3 sentences per point).
8. **Codebase Investigation:** Perform read-only investigation in the relevant code/files.
9. **Draft Spec with Remaining Questions:** Write the draft spec as an Antigravity Artifact (with any remaining open questions) for Andrew's review; copy into the repo's `specs/` folder only once approved.
10. **Work Through Questions One at a Time & Sync GitHub Issue on Approval:** Resolve remaining questions and spec revisions one by one until Andrew explicitly gives final approval of the spec. Once approved, update the linked GitHub issue on **`toogooda/LoRaFarmNet`** with the approved spec (or create a new issue on `toogooda/LoRaFarmNet` if one does not yet exist).
11. **Feature Branch & Implementation:** Once Andrew approves the spec, start a new feature branch (named to match the spec) and apply the approved changes.
12. **Agent Self-Test:** Run self-testing per the loaded Tier 2 Profile / Tier 3 `RepoRules.md` (`## Self-Test` / `## Build / Upload` sections) before Andrew's manual testing.
13. **Manual Testing Gate by Andrew:** Pause for Andrew's manual testing and provide a concise **bullet-point reminder of what changed**. Do not commit, push, or open a PR yet.
14. **Approval → Issue Update & Close → Commit / Push / PR:** Once Andrew approves after testing, update and close the linked GitHub issue on **`toogooda/LoRaFarmNet`**; then ask Andrew for permission to commit, push, and open the PR (human always reviews and merges).
15. **Post-Merge Choice:** Once Andrew tells you the PR is merged, offer him the choice to clean up the branch (switch to default branch, pull, delete local & remote feature branches) or continue with more work.
