# Reframe: clawgs

_Source description_ (quoted from the repo's own words):

> "`clawgs` normalizes Claude Code and Codex session logs into a small, stable JSON contract, including deterministic `action_cues` for transcript-backed attention facts, and it exposes the live thought-emission protocol over NDJSON."
> — `README.md`, "The Solution"

> "Make the live state of Claude Code and Codex sessions machine-readable through stable contracts, so downstream tools never have to parse raw JSONL themselves."
> "A small, correct bridge that turns private session logs and live tmux panes into a contract other tools can depend on without coupling to the log format of any single agent."
> — `docs/VISION.md`, "Mission" and "Vision"

**What the code actually does.** It is a Rust CLI and library (about 14k lines in `src/`). There are two parts:

- **Extract.** Two parsers (`src/parsers/`) turn Claude and Codex JSONL into a `clawgs.v2` snapshot.
- **Live emitter.** A long-running daemon (`src/emit/engine.rs`, 4.6k lines, the biggest file) takes repeated `sync` requests or tmux pane scans. On each one it re-parses the full transcript of every live agent session. Then it decides what to tell the consumer: status lines, session deltas, rest states and fenced action cues.

**Where the description and the code disagree:**

- The crate metadata and the README headline say "extract snapshots." Most of the code, and most of the recent work in the 0.3.0 changelog, is the live emitter.
- The "thought" is a status line written by an outside LLM, through OpenRouter or the Grok CLI (`src/emit/model_client.rs`). In terminal-only mode the prompt contains the last 800 characters of raw pane text, with ANSI codes stripped and nothing redacted (`build_terminal_prompt`, `trim_terminal_context`).
- `VISION.md` lists a Claude Code hook integration as a future bet. `claude-hook-notify` already ships. It only wakes the daemon: it squeezes the hook's `session_id` and `transcript_path` into a short tag string, and the daemon ignores that tag.
- The README presents `action_cues` as general. The commit-related cues are Codex-only, because the Claude parser always sets `commit_signal: None`. `references/schema-v2.md` says this; the README does not.

## Which problem is this?

The description could name three different problems:

1. **Log normalization into a canonical schema.** Term: *anti-corruption layer*. The sign: consumers call `extract` now and then, and the main risk is a vendor changing its JSONL format.
2. **Keeping a remote view of live state correct.** Term: *reconciliation*. The sign: the hard bugs are about stale, early or out-of-order status. Examples: "waiting" shows before the agent has seen the input; a cue sticks after newer activity; two panes share one transcript.
3. **LLM narration of agent activity.** Term: *summarization*. The sign: the deliverable is the quality and cost of the one-line "thought."

**My pick is #2.** The emitter is the largest part of the code and carries 56 unit tests in `engine.rs`. Many 0.3.0 changelog entries are synchronization fixes; the rest are mostly the backend swap and toolchain pin:

- the `last_input_started_at` causality fence
- re-emitting cues after newer activity
- `session_deltas`
- `transcript_ambiguous`
- hook wake-ups

`Cargo.toml` tunes the release profile for "the long-lived `clawgs emit --stdio` daemon … spawned once, then sync every 2s." VISION names "multi-session reconciliation" as the next frontier. Problem #1 is the base the emitter stands on. Problem #3 is one output channel of #2.

## Expert terms

Ranked by how much each would change what gets built.

1. **Correlation ID / join key**: one stable identifier carried across systems, so records about the same thing join exactly instead of by guesswork.
   - *Names:* "without coupling to the log format of any single agent." In code, the pane-to-transcript match by `(tool, cwd)` plus mtime, and the `transcript_ambiguous` flag when two panes share a cwd.
   - *Real use:* Claude Code hook input carries `session_id` ("Current session identifier") and `transcript_path` ("Path to conversation JSON") on stdin. ([Claude Code hooks](https://code.claude.com/docs/en/hooks)) clawgs already receives both and reduces them to a wake tag.
   - *Caveat:* the same page warns that the transcript "may lag the in-memory conversation."
   - *Where it bends:* Codex has no equivalent hook here, so the cwd heuristic stays as its fallback.
   - *Ask an agent for:* "Have `claude-hook-notify` send `session_id`, `transcript_path` and the pane id. Have the daemon store that as a hard claim, so cwd matching becomes the fallback, not the rule."

2. **observedGeneration (status freshness against a monotonic counter)**: a status record carries the version number of the request it was computed from, so a reader can tell whether the status has caught up with the latest request.
   - *Names:* "the live state … machine-readable." In code, the rule `last_user_turn_at >= last_input_started_at`, which gates waiting, sleep, action and commit cues.
   - *Real use:* Kubernetes API conventions: "observedGeneration represents the .metadata.generation that the condition was set based upon." The same page says it "can be used … to ensure that the reported status reflects the most recent desired status." ([api-conventions.md](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md))
   - *Where it bends:* the agent writes the transcript, so clawgs cannot stamp a counter into it. Today it compares two wall-clock timestamps from different writers.
   - *What it buys:* a counter in the protocol moves that clock comparison into one place inside the emitter. Consumers then compare integers. It removes clock risk only if coverage is proven another way, for example by matching a hash of the delivered input text against the latest user turn.
   - *Ask an agent for:* "Have consumers number their inputs. Add `observed_input_seq` to each update: the highest input number the transcript provably covers. Prove coverage by content match where possible and by timestamp only as a fallback."

3. **Read-your-writes**: after a client writes, its later reads must show that write.
   - *Names:* the input-causality rules in `emit-protocol-v2.md`. The consumer types into a pane (a write). It must not then get a "waiting for you" cue computed from before that input (a stale read).
   - *Real use:* Jepsen defines it: "if a process performs a write w, and that same process performs a subsequent read r … then r must observe w's effects." ([jepsen.io](https://jepsen.io/consistency/models/read-your-writes))
   - *Where it bends:* the guarantee holds only when the consumer sends the optional `last_input_started_at`. It covers cues, not the LLM thought text.
   - *Ask an agent for:* "Write property tests that run input delivery, transcript appends and syncs in random order. Assert that no cue ever predates the last delivered input."

4. **Level-triggered reconciliation (vs edge-triggered)**: decide from the current observed state every time, and treat events only as hints to look again, because transitions can be missed.
   - *Names:* "keep `tmux-emit` running as a daemon, let tmux hooks send immediate notify events, and keep the built-in interval as a slower reconciliation scan" (`SKILL.md`). The code already drains and coalesces notify datagrams, then rescans.
   - *Real use:* Kubernetes controller guide: "Level driven, not edge driven … you can't count on having seen it turn from `false` to `true`, only that you now observe it being `true`." It also says "Watches, etc, are all merely optimizations of this logic." ([controllers.md](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-api-machinery/controllers.md))
   - *Ask an agent for:* "Audit the engine for any decision that depends on having seen a transition (wake, sleep, objective change) rather than on current state. Make each one recomputable from a single scan."

5. **Query-based (polling) change data capture**: finding changes by comparing repeated snapshots, as opposed to reading an ordered change log.
   - *Names:* `session_deltas` (started / changed / exited / removed). These come from diffing one sync request against the previous one.
   - *Real use:* Debezium's write-up: "with a polling-based approach you might miss intermediary data changes that happen between two runs of the poll loop," and "polling will not allow you to identify any records that have been deleted since the last poll." ([debezium.io](https://debezium.io/blog/2018/07/19/advantages-of-log-based-change-data-capture/))
   - *Ask an agent for:* "Document which transitions a polled delta can miss, such as a session that starts and exits between scans. Decide whether the transcript JSONL itself, which is a log, should drive some deltas."

6. **Checkpointed tailing (offset tracking)**: remember how far into an append-only file you have read, and parse only new bytes next time.
   - *Names:* "turns private session logs … into a contract." In code, every sync calls `extract()` on the whole claimed transcript for each live agent session.
   - *Real use:* Fluent Bit's tail input keeps a DB that "stores `inode=offset`," so "it can continue consuming files from it last checkpoint position (offset)." ([Fluent Bit tail](https://docs.fluentbit.io/manual/pipeline/inputs/tail))
   - *Where it bends:* clawgs's derived facts ("validation after the latest edit") need saved parser state, not just a byte offset.
   - *Ask an agent for:* "Make the Codex and Claude parsers resumable: save the accumulator plus `(inode, offset)` per claimed transcript, and fall back to a full parse on truncation or rotation."

7. **Statechart (hierarchical state machine)**: a state machine whose states can contain their own sub-machines, written down as one declared structure.
   - *Names:* the live session state. In code, `RestState` (active / drowsy / sleeping / deep_sleep), `ThoughtState` (active / holding / sleeping) and `ThoughtSource`, plus booleans like `sleeping_emitted`. These change across `handle_sleeping_session`, `wake_from_sleep_if_needed`, `prepare_session_context` and others. "Sleeping" exists in two enums, which suggests one parent state with sub-states.
   - *Real use:* statecharts.dev: "A statechart is a state machine where each state in the state machine may define its own subordinate state machines." ([statecharts.dev](https://statecharts.dev/what-is-a-statechart.html))
   - *Ask an agent for:* "Extract the session lifecycle into one transition table with nested states. Generate a diagram from it, and test every (state, event) pair, including the illegal ones."

8. **Backward / forward compatibility (schema evolution modes)**: rules for which side, producer or consumer, may upgrade first without breaking the other.
   - *Names:* "contract stability over feature breadth" (VISION). Also the protocol's own warning: "Deploy the companion emitter update before a consumer starts sending this field. Older emitters reject unknown session fields."
   - *Real use:* Confluent Schema Registry defines BACKWARD ("consumers using the new schema can read data produced with the last schema"), FORWARD and FULL. Each mode comes with a required upgrade order. ([Confluent docs](https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html))
   - *Ask an agent for:* "Label each direction of each contract (extract output, sync request, sync result) with a compatibility mode. Add a CI check that diffs the JSON Schemas against the last release and fails on a mode violation."

9. **Tolerant Reader**: a consumer reads only the fields it needs and ignores the rest, so the producer can add fields safely.
   - *Names:* "a contract other tools can depend on." In code, the opposite choice: `#[serde(deny_unknown_fields)]` on the inbound `SessionSnapshot`, `SyncRequestWire` and its config. That choice is what forces the emitter-first upgrade order above.
   - *Real use:* Fowler: "be as tolerant as possible when reading data from a service … only take the elements you need, ignore anything you don't." ([martinfowler.com](https://martinfowler.com/bliki/TolerantReader.html))
   - *Ask an agent for:* "Decide per field whether strict rejection is a safety feature or a deploy-order trap. Where it is a trap, accept and ignore unknown fields, and log them."

10. **Epoch + sequence number (fencing stale producers)**: an instance id that changes on every restart, plus a per-message counter, so receivers can drop duplicates and updates from a dead older instance.
    - *Names:* "the live thought-emission protocol." In code, `stream_instance_id` (built from start time and pid on each engine start) and the per-session `emission_seq`.
    - *Real use:* Kafka KIP-98: the coordinator "Bumps up the epoch … so that the any previous zombie instance of the producer is fenced off." A request with a lower sequence number than expected results "in a duplicate error." ([KIP-98](https://cwiki.apache.org/confluence/display/KAFKA/KIP-98+-+Exactly+Once+Delivery+and+Transactional+Messaging))
    - *Where it bends:* no broker enforces it here; the consumer must.
    - *Ask an agent for:* "Specify the consumer rule in the protocol doc: drop any update whose `(stream_instance_id, emission_seq)` is not newer than the last accepted one. Add a contract test for a daemon restart mid-stream."

11. **Consumer-driven contracts**: the provider's contract is the union of what its real consumers expect, and those expectations run as tests in the provider's build.
    - *Names:* "a contract other tools can depend on." In code, `tests/downstream_swimmers_contract.rs` and the golden files.
    - *Real use:* Fowler and Robinson: "provider contracts emerge to meet consumer expectations … we call such provider contracts consumer-driven contracts." The expectations become "unit tests that assert each expectation." ([martinfowler.com](https://martinfowler.com/articles/consumerDrivenContracts.html))
    - *Where it bends:* today the provider wrote those tests. They are provider-side contract tests, not consumer-owned ones.
    - *Ask an agent for:* "Move the downstream expectations into a file the consumer repo owns, and run it in both repos' CI."

12. **Anti-corruption layer**: a translation layer that keeps a foreign system's model from leaking into yours.
    - *Names:* "normalizes Claude Code and Codex session logs into a small, stable JSON contract." In code, `src/parsers/`.
    - *Real use:* Azure Architecture Center: "Implement a facade or adapter layer between different subsystems that don't share the same semantics. This layer translates requests that one subsystem makes to the other subsystem." ([Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/patterns/anti-corruption-layer))
    - *Ranked last:* this term mostly relabels what is already built well. Its use is a boundary rule: vendor field names never appear outside `src/parsers/`.
    - *Ask an agent for:* "Check that no vendor-specific JSON field name is referenced outside the parsers. Add a parser template for a new agent that targets only the `Snapshot` model."

## Neighboring fields

**1. Kubernetes controllers (control loops).**
- *Carries over:* level-triggered resync, watches as hints, and status that names the version it reflects (`observedGeneration`). A tmux scan is like an informer resync; a hook notify is like a watch event. ([controllers.md](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-api-machinery/controllers.md))
- *Where it breaks:* a controller acts to move actual state toward desired state. clawgs never acts; it only reports. It owns no "spec" object, and the agent writes the transcript, so clawgs cannot stamp a generation into it.
- *Terms that come back:* level-triggered reconciliation, observedGeneration, resync period.

**2. Database replication and change data capture.**
- *Carries over:* snapshot-then-changes, ordered change logs, and consistency guarantees for a reader of a replica. The consumer UI is a read replica of session state. The transcript JSONL is the source's log.
- *Where it breaks:* the "database" is a vendor's undocumented, changing JSONL format plus scraped terminal text. There are no transactions, no stable row keys, and no offsets the source commits to.
- *Terms that come back:* read-your-writes, polling vs log-based CDC, epoch + sequence fencing.

**3. Log shipping and event normalization (observability pipelines).**
- *Carries over:* parsing many vendor formats into one common field set, and tailing files with checkpointed offsets. Elastic Common Schema exists "to enable and encourage users of Elasticsearch to normalize their event data," from "an Elastic product, a third-party product, or a custom application." ([ECS reference](https://www.elastic.co/guide/en/ecs/current/ecs-reference.html)) Fluent Bit tail resumes "from the last committed checkpoint." ([Fluent Bit tail](https://docs.fluentbit.io/manual/pipeline/inputs/tail))
- *Where it breaks:* those pipelines ship every event, at high volume, to storage. clawgs reduces a whole session to one current snapshot plus derived facts. Its value is in the reduction ("validated after the latest edit"), which a field mapping alone cannot express.
- *Terms that come back:* common schema / anti-corruption layer, checkpointed tailing, schema compatibility modes.

## What you didn't mention but should care about

- **Data egress to the model backend.** Terminal-only prompts send the last 800 characters of a pane to OpenRouter or the Grok CLI, with nothing redacted. Pane text often holds tokens, env dumps and private code. The parsers truncate `user_task` and `awaiting_user_text`, but truncating is not redacting. OWASP LLM02 names this risk and says "pattern matching can detect and redact confidential content before processing." ([OWASP GenAI](https://genai.owasp.org/llmrisk/llm022025-sensitive-information-disclosure/)) Consider a redaction pass and a "never send pane text" mode.
- **Clock source in the input fence.** The consumer stamps `last_input_started_at`; the agent's own clock stamps `last_user_turn_at`. On one host this works. If the clocks are on different machines or drift in a container, or a vendor writes coarse timestamps, the fence can hold cues forever or release them early. Proving coverage by content match (term 2) avoids this.
- **Upstream format drift.** Claude and Codex JSONL are undocumented internal formats. Today drift shows up as `malformed_lines_skipped`, a missing `user_task`, or a failing golden for the checked-in `codex-current.jsonl` fixture. A canary that runs the newest agent build's real output through the parsers, and alerts on new unknown event types, would catch breakage before users do.
- **Re-parse cost grows with session length.** The largest perf fixture is about 1.2 MB (Claude) and 1.5 MB (Codex), parsed together in 53 ms p50 (`tests/artifacts/perf/profile-large-corpus-2026-06-01/REPORT.md`). Long sessions grow past that, and every sync re-reads the whole file for each live session. Total work over a session grows with the square of its length.
- **A trajectory interchange standard now exists.** Harbor's ATIF is "a standardized, JSON-based specification for logging the complete interaction history of autonomous LLM agents." Its root fields include `schema_version`, `session_id` and `steps`. ([ATIF RFC](https://github.com/harbor-framework/harbor/blob/main/rfcs/0001-trajectory-format.md)) `clawgs.v2` is a lossy current-state snapshot, not a trajectory, so the two do not compete. But "export ATIF from Claude and Codex JSONL" is the same parser work for a bigger audience, and it fits the "contract layer other tools compose with" bet.
- **Cue lifecycle.** Every `action_cues` entry has `status: "active"`, and no consumer ever acknowledges one. A cue that stays active and keeps re-firing until the transcript changes will teach users to ignore it. Decide whether consumers need acknowledge or snooze semantics before each consumer invents its own.

## Rewritten description

> `clawgs` is an anti-corruption layer for Claude Code and Codex session logs. Its parsers translate vendor JSONL into one versioned snapshot schema (`clawgs.v2`) with deterministic, evidence-labeled action cues. Its daemon keeps a downstream view of live sessions in sync over NDJSON (`clawgs.emit.v2`). It runs a level-triggered reconciliation loop in which tmux and hook events are only wake-up hints. Each update carries an epoch and sequence number plus polled session deltas. When the consumer reports when it delivered input, a read-your-writes fence holds back waiting, sleep, action and commit cues until the transcript covers that input. Downstream tools consume this contract instead of parsing raw JSONL or scraping panes themselves.
