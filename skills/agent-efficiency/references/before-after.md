# Comparing usage before and after a change

Use this to check whether a model, prompt or config change saved tokens without making the agents worse. Use aggregate counters only: no transcripts, credentials or customer data.

## 1. Save a baseline

Do this before you apply the change. The queries always cover the last 7 days, so you can't recreate the "before" numbers later.

Save the token totals query from `queries.md` as `totals.sql` and the first-call query as `first-call.sql`. Then give each run its own folder, because `--save` overwrites a snapshot taken earlier the same day for the same machine and window:

```bash
mkdir -p ~/agent-usage
export AGENT_USAGE_DIR="$(mktemp -d ~/agent-usage/run.XXXXXXXX)"
scripts/agent-usage.sh 7 --ssh my-server --save
DB="${OPENCODE_DB:-$HOME/.local/share/opencode/opencode.db}"
for q in totals first-call; do
  sqlite3 -readonly -header -separator $'\t' "$DB" < "$q.sql" > "$AGENT_USAGE_DIR/local-$q.tsv"
  ssh my-server 'sqlite3 -readonly -header -separator "	" ~/.local/share/opencode/opencode.db' < "$q.sql" > "$AGENT_USAGE_DIR/my-server-$q.tsv"
done
```

Leave out `--ssh my-server` and the `ssh` line if you only use one machine.

The script exits 0 if any machine returned data and 1 only if none did, so check that every machine has all three files and that none is empty. Record a missing machine or counter as unknown, never as zero. Write down the dates covered and what you are about to change.

## 2. Measure the same things again

Wait at least 7 full days after the OpenCode server restarts with the new config, so the window contains no calls from before the change. Then repeat step 1 in a new folder and compare the two folders by hand. Report each machine separately:

- active sessions and model calls;
- uncached input, cache read and cache write, kept apart;
- output and reasoning, kept apart;
- the share used by child sessions (subagents);
- median first-call input per agent, which shows how much context a session starts with. It includes the user's message and any inherited context, not just the system prompt.

Cache read share is `read / (input + read + write)`. A high share is not a saving in itself: a long session re-reading its history also scores high.

The totals query counts by message time, so long-running sessions are included. The first-call query is the exception: it covers only sessions created in the window. Neither query splits by model, so check the model mix in the `agent-usage.sh` snapshot before crediting a saving to anything else.

## 3. Make the comparison fair

- Keep the machine, model, effort and type of task the same, except for the one thing you are testing.
- Good first experiments: shorter briefs (goal, boundaries, evidence required) and narrower tool output that still keeps errors and source locations.
- Track accepted results, failures, retries, follow-up reads, review findings and elapsed time alongside the tokens.
- Tokens per accepted result = tokens from all attempts, including failed ones, divided by accepted results. Report it only when you can reliably link sessions to tasks and at least one result was accepted. Otherwise report volume only and don't call it an efficiency gain.

## 4. Decide

Reject a change that makes results less correct or weakens security checks, however much it saves. Lower usage in a quieter week is not evidence. If the comparison is unclear, say so and keep the current setting.

Check quota and billing with the provider: local counters are an estimate, not a bill.
