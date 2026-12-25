# Comparing usage before and after a change

Use this to check whether a model, prompt or config change saved tokens without making the agents worse. Use aggregate counters only: no transcripts, credentials or customer data.

## 1. Save a baseline

Give each run its own folder, because `--save` overwrites a snapshot taken earlier the same day for the same machine and window:

```bash
mkdir -p ~/agent-usage
export AGENT_USAGE_DIR="$(mktemp -d ~/agent-usage/run.XXXXXXXX)"
scripts/agent-usage.sh 7 --ssh my-server --save
```

The script exits 0 if any machine returned data, so check that every machine has its own snapshot file. Record a missing machine or counter as unknown, never as zero. Write down the dates covered and what you are about to change.

## 2. Measure the same things again

Run the token totals and first-call queries in `queries.md` on each machine, before and after. Report each machine separately:

- active sessions and model calls;
- uncached input, cache read and cache write, kept apart;
- output and reasoning, kept apart;
- the share used by child sessions (subagents);
- median first-call input per agent, which shows how much context a session starts with. It includes the user's message and any inherited context, not just the system prompt.

Cache read share is `read / (input + read + write)`. A high share is not a saving in itself: a long session re-reading its history also scores high.

Count by message time, not session start time, so long-running sessions are included. Use windows of the same length, and leave out the time between editing the config and the server loading it.

## 3. Make the comparison fair

- Compare similar tasks on the same machine, model and effort, and change one thing at a time.
- Good first experiments: shorter briefs (goal, boundaries, evidence required) and narrower tool output that still keeps errors and source locations.
- Track accepted results, failures, retries, follow-up reads, review findings and elapsed time alongside the tokens.
- Tokens per accepted result = tokens from all attempts, including failed ones, divided by accepted results. Report it only when you can reliably link sessions to tasks and at least one result was accepted. Otherwise report volume only and don't call it an efficiency gain.

## 4. Decide

Reject a change that makes results less correct or weakens security checks, however much it saves. Lower usage in a quieter week is not evidence. If the comparison is unclear, say so and keep the current setting.

Check quota and billing with the provider: local counters are an estimate, not a bill.
