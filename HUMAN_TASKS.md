# Human tasks

Things only you can do: accounts, your machines, judgment calls. **🚧 BLOCKER** items block
the listed work. Do them roughly in order.

| # | Task | Status |
|---|---|---|
| H1 | Publish agent-kit first (its HUMAN_TASKS H1/H2) | Done |
| H2 | Create the agentfiles repo and lock `mine` | Done |
| H3 | Install on your laptop and remove duplicate copies | Done |
| H4 | Verify Codex and Cursor pick up the skills | Partially done — Cursor install path fixed (see below); still confirm Codex and Cursor on your machines. OpenCode and pi were dropped 2026-12-10 |
| H5 | Review the plugins that run code before trusting them | To do |
| H6 | Merge the MCP snippets into Codex / Cursor / OpenCode | **Skipped** (2026-12-10): dropped, ROADMAP R1 automates it |
| H7 | Keep employer content in its own repo | Done |
| H8 | Merge agent-kit's bstack, then re-lock `mine` | Done |
| H9 | Sync builder and check each tool loads beau-mode | Partially done — Cursor `/beau-mode` path fixed; still paste User Rule + confirm in each tool |
| H10 | Confirm the model names in `roles:` | **Skipped** (2026-12-10): dropped, a rejected name falls back to the current model |
| H11 | Review the pending pstack changes | **Done** (2026-12-10): adopt the distillation through agent-kit R14, skip `/ketchup` |
| H12 | Merge agent-kit's verification and planning branch, then re-lock `mine` | **Done** |
| H13 | Decide whether the cfo plugin belongs in a profile | **Done** (the `cfo` add-on) |
| H14 | Decide the always-on kb rule after agent-kit R42 | **Done** (dropped, option A) |

---

### H1. Publish agent-kit first — Done
**Why:** Every profile pulls `mine:@essentials` and `mine:@research-tools` from
`https://github.com/lyddonb/agent-kit`. Until it exists, `sync` fails for every profile unless
you point `mine` at a local checkout in `local.yaml` (that's how the scaffold was tested).
**Steps:** Follow agent-kit's HUMAN_TASKS H1 (create + push) and H2 (license).
**Unblocks:** H2 and CI's `lock --frozen` step.

### H2. Create the agentfiles repo and lock `mine` — Done
**Why:** Needs your GitHub account. This repo is public and personal. Employer-specific
sources and profiles belong in a separate repo.
**Steps:**
```bash
cd agentfiles
git init -b main && git add -A && git commit -m "feat: initial agentfiles"
git remote add origin git@github.com:lyddonb/agentfiles.git && git push -u origin main
bin/agentfiles lock            # adds `mine` (agent-kit) to agentfiles.lock
git commit -am "chore: lock agent-kit" && git push
```
`agentfiles.lock` already pins the six third-party sources at the commits that were tested.

### H3. Install on your laptop and remove duplicate copies — Done
**Steps:**
1. `pip install --user pyyaml` and `ln -s ~/src/agentfiles/bin/agentfiles ~/.local/bin/agentfiles`.
2. `cp examples/local.yaml local.yaml` and edit `targets:` to the tools you actually have.
3. **Before syncing,** remove copies you installed by hand so nothing shows twice:
   - Claude Code: `claude plugin list`, then `claude plugin uninstall <id>` for anything agentfiles
     will now manage (e.g. `superpowers@claude-plugins-official`, `document-skills@anthropic-agent-skills`).
   - Skills folders: check `~/.claude/skills` and `~/.agents/skills` for copies of the same skills.
     `agentfiles doctor` flags overlaps.
4. `agentfiles plan`, read it, then `agentfiles sync`. Restart running agents.

### H4. Verify the other tools — Partially done (Cursor channel + copies)
**Narrowed (2026-12-10):** Codex and Cursor only. Beau accepted dropping OpenCode and pi in the
queue review of that day: neither is installed on the first Mac. They stay in `targets:` and
stay unverified. Verify one when he starts using it.
**Why:** Only Claude Code was available where this was built. Field check on a Mac showed
global sync wrote skills only to `~/.agents/skills`, while Cursor needs
`~/.cursor/skills` (Customize + Cloud Agents Sync Skills). Symlinks in that root block
Sync Skills; agentfiles now installs **real copies**.
**Done in agentfiles:** Cursor is a first-class channel. `agentfiles sync` with `cursor` in
`targets:` copies skills into `~/.cursor/skills` (project: `.cursor/skills`), not into the
shared dir for Cursor. See [docs/TARGETS.md](docs/TARGETS.md).
**Still on you:** After pulling and re-syncing, confirm
`~/.cursor/skills/<skill>/SKILL.md` is a real file (not a symlink), run Cursor **Sync Skills**
if you use Cloud, and check Customize → Skills. **Do not expect** local Agents Window `/` to
list personal skills yet — that remains a Cursor product gap even with copies. Also verify
Codex/OpenCode/pi still pick up `~/.agents/skills` (ROADMAP R0).

### H5. Review the plugins that run code
**The list today (2026-12-10):** five entries carry `allow:`. `mine:@bstack` (`hooks`, in
`personas/builder.yaml`; agent-kit's H14 reviewed these), `security-guidance` (`hooks`, in
`personas/builder.yaml`), `superpowers` (`hooks`, now only in `addons/superpowers.yaml`),
`fast-jev-compaction` (`hooks`, in `beau.yaml`) and `mine:@research-tools` (`mcp`, in
`base.yaml`). The notes below were written when there were three.

**Why:** Your judgment call on trust and cost. Three profile entries carried `allow:`:
- `superpowers` (`hooks`): a SessionStart hook that injects the `using-superpowers` skill, which
  aggressively pushes the agent to use skills. Read `hooks/` in obra/superpowers.
- `security-guidance` (`hooks`): Python hooks that call a model at turn end and on commit
  (extra cost), and install the Agent SDK at session start.
- `research-tools` (`mcp`): your own plugin; connects to Context7's hosted MCP server.
  Without an API key Context7 may rate-limit; check its current terms and add a key if needed.
Remove an `allow:` (or the entry) if you're not comfortable; you'll still get its skills.

### H6. Merge MCP snippets — Skipped
**Dropped (2026-12-10):** Beau accepted dropping it in the queue review of that day. ROADMAP R1 will
merge the snippets without a copy-paste. Until then a tool gets a server only where its own
config already names it.

**Why:** Automatic merging is ROADMAP R1; until then it's a copy-paste.
**Steps:** After `sync`, merge `~/.local/share/agentfiles/mcp/codex.toml`, `cursor.json` and
`opencode.json` into each tool's config (paths in [docs/TARGETS.md](docs/TARGETS.md)).

### H7. Keep employer content in its own repo — Done
**Why:** This repo is public. Profiles and docs here stay personal and generic.
**Decision:** No employer name, sources, or profiles in this repo. Company-specific skills,
profiles, and project setup live in a separate repo. That repo can depend on these public
repos and add its own private sources.

### H8. Merge agent-kit's bstack, then re-lock `mine` — Done

### H9. Sync builder and check each tool loads beau-mode — Partially done
**Cursor install path:** Fixed in agentfiles — skills are **copied** into `~/.cursor/skills`
(Sync Skills / Cloud). No manual `ln -s` workaround. Re-sync after merge replaces any old
symlinks with copies.
**Local Agents `/`:** Still broken for personal skills (Customize may show `beau-mode`; Agents
Window `/` may not). That is not fixed by copies — product feedback, not agentfiles.
**Steps (re-verify after pulling the copies fix):**
1. Update your agentfiles checkout, then `agentfiles plan beau` and `agentfiles sync beau`
   (or `agentfiles sync` with your default `beau` profile). Confirm
   `test -f ~/.cursor/skills/beau-mode/SKILL.md && ! test -L ~/.cursor/skills/beau-mode`
   (real directory, not a symlink).
2. In Cursor, run **Sync Skills** if you use Cloud Agents; confirm the skill is available on a
   Cloud run. Locally, check Customize → Skills lists `beau-mode`.
3. Paste `~/.local/share/agentfiles/instructions/cursor-user-rule.md` into Cursor Settings > Rules >
   User Rules (still required; auto-write is ROADMAP R12).
4. In Claude Code, try `/beau-mode` on a small real task. In Cursor Agents, `/beau-mode` may still
   be missing locally — that is expected until Cursor fixes Agents slash discovery.
5. If you previously installed Superpowers yourself, uninstall that copy
   (`claude plugin uninstall superpowers@<marketplace>`); `builder` no longer includes it.
This is ROADMAP R11.

### H10. Confirm the model names in `roles:` — Skipped
**Dropped (2026-12-10):** Beau accepted dropping it in the queue review of that day. Nothing waits
on it, and bstack's roles rule already covers a wrong id: when a tool rejects a model name, the
subagent reruns on the current model and the reply says so. Fix `roles:` when a reply reports that.

**Why:** Model availability depends on your subscriptions. The Cursor ids in
`profiles/personas/builder.yaml` (`claude-opus-5-5-xhigh`, `grok-4.7-xhigh-fast`) are pstack's
defaults from October 2026, not read from your account.
**Steps:** In Cursor, check the model ids you can pick for subagents and fix `roles:` in
`builder.yaml`, or override per machine in `local.yaml`. Claude Code's `opus` and `sonnet` are aliases
and should not need changes.

### H11. Review the pending pstack changes — Done
**Answer (2026-12-10):** Beau accepted the recommendation below in the queue review of that day,
with no separate review by him: agent-kit R14 adopts the distillation when its own trigger is met,
and `/ketchup` is skipped. The lock moves to the new pstack commit after R14's pull request lands.

**Lock moved (2026-12-23):** to `246bc50`, the last upstream commit agent-kit's `docs/UPSTREAM.md`
records as reviewed, not to upstream's head. R14 merged as agent-kit pull request 228, and its pull
request 229 records the review of the four other files the distillation touched. `agentfiles update
pstack` now lists the ten later commits under `pstack/`, which nobody has reviewed as a whole.

**Why:** agentfiles pins pstack at the commit bstack was first adapted from (`ccb5507`). Two upstream
commits have landed since (head `11713c6`): one distills many skill prompts (including several
principles, `reflect` and `unslop`) and one adds a `/ketchup` skill. agent-kit's verification and
planning branch ported its new skills from `11713c6`, so they already include the distillation;
the older files don't (agent-kit ROADMAP R14). Recommendation: adopt the distillation for the
principles, `reflect` and `unslop` in one agent-kit PR, and skip `/ketchup` unless you want it.
**Steps:** `agentfiles update pstack --diff`, then for each change decide adopt, adapt or skip per
agent-kit `docs/UPSTREAM.md`. Accept the new pstack commit into the lock after the agent-kit PR that
acts on it lands.

### H12. Merge agent-kit's verification and planning branch, then re-lock `mine` — Done
agent-kit merged the branch on 2026-10-11 (its pull requests 4 and 5), and the lock has pinned
`mine` past it since. On 2026-11-21 the lock holds `mine` at `983d865` (bstack 0.20.0), which is
46 commits behind agent-kit's main (bstack 0.28.0): `agentfiles update mine` picks up the rest.

### H13. Decide whether the cfo plugin belongs in a profile — Done
**Answer (2026-11-21):** Part of it does. Beau's words: "I'd also like a CFO skill to call on
demand. It does not need to be as robust as the ever running skill. And it should be able to be
installed independently of other skills, etc if we don't want it." Asked how to package it, he
chose an add-on of the existing skills. So `profiles/addons/cfo.yaml` installs `spend-snapshot`,
`estimate-run` and `cfo-books` as three `skill:` items, and `beau` includes it. The weekly
routine, `cfo-brief`, stays outside every profile on purpose: a scheduled task and the Mac's
launchd job run it straight from agent-kit.
**What follows:** agent-kit R38 books a use of the three with their lock item and commit, and a
use of `cfo-brief`, if one ever shows up, with the plugin name and an empty version. R16's
`doctor` needs no exception for the three. If `cfo-brief` reaches a tool some other way, R16
should report it: nothing installs it.

### H14. Decide the always-on kb rule after agent-kit R42 — Done
**Answer (2026-11-26):** Beau's words: "drop the kb rule (option A)". Both kb paragraphs are gone
from `profiles/beau.yaml`; the kb MCP server stays. ROADMAP R20 has the evidence and its limits.
