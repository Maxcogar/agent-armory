# agent-armory — project memory

A workspace of agent tooling: MCP servers, Codex plugins, skills,
hooks, system prompts, and workflows.

## Active work threads

### Codebase RAG MCP rebuild
- **Branch**: `Codex/fix-rag-tool-setup-te1aE`
- **Where**: `mcp-servers/codebase-rag/`
- **Status**: round 2 of expert review applied (commit `5a959fc`); 12/12 e2e tests passing.
- **Round 3 handoff**: `/root/.Codex/plans/codebase-rag-mcp-round-3-handoff.md`
  Lists 12 remaining findings (3 Serious, 6 Moderate, 3 Minor) with concrete fixes.
- **Test command**:
  ```
  cd mcp-servers/codebase-rag/mcp-server-python && \
    rm -rf "$(python -c 'from utils.paths import cache_dir_for; print(cache_dir_for("/home/user/agent-armory/mcp-servers/codebase-rag/test-project"))')" && \
    python test_e2e.py
  ```
- **Out of scope** for this thread: `Codex-plugins/agentboard/`,
  `Codex-plugins/.Codex-plugin/marketplace.json`, `skills/codebase-rag-enforcer/`.

## Standing rules for this repo

- The user holds work to the Expert Standard skill. Evaluate against
  established engineering standards, not against existing patterns in the
  codebase. Matching a bad pattern is a finding, not an excuse.
- **How a review ends.** A review asks whether the next step can be done
  correctly from this work, and it is over when that is answered. A careful
  reader can always find one more thing in a long document, so a review with no
  end point runs for weeks, and every round leaves the document longer and less
  reliable.
  1. Before the review starts, list what the next step needs from the work.
     Someone other than the author checks the work against that list.
  2. A finding names what goes wrong if it is left: something gets built wrong,
     breaks, or becomes unsafe. Departing from a standard is a finding when you
     can say what it causes here. Fix every finding at its cause, whatever its
     size. A remark that names nothing going wrong gets one line in the review
     record, and the work stays as it is.
  3. The recheck covers each fix and everything that fix touches.
  4. When a fix breaks something, or a problem comes back, find the cause before
     editing again. Look upstream of the place being edited.
  5. When running the code can settle a question, run it.

  The review record shows each item on the list with its answer, each finding
  with what it would have caused and how it was fixed, and the one-line remarks,
  so anyone can check the call. In a review, this rule decides what counts as a
  finding and when to stop. It comes ahead of anything else in this repo,
  `.claude/rules/raise-flaws.md` included, that asks for zero findings, for a fix
  to every departure from a standard, or for a new reviewer every round.
- Never write template files (ARCHITECTURE.yml, docs/patterns/, etc.) into
  a project's tree from passive auto-bootstrap. The codebase-rag
  `setup_project` takes `generate_files=False` for this reason.
- Don't touch other plugins or marketplace configs unless explicitly
  scoped in.

## Plan / handoff files

`/root/.Codex/plans/` holds plan files and handoffs. Read the most
recently modified one before doing anything that overlaps an active
thread.
