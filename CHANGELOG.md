# Changelog

## Unreleased

- **Event renames** (anfs-gptfs, the REST grammar's past tenses; no aliases): `notify.test` is `bus.tested` (`anfs bus test`), `agent.message` is `session.input` (`agm session send`), `agent.delivered` is `message.delivered`, `source.updated` (a source's HEAD moved: `anfs source pull`, a merge anfsd or `agm job merge` landed) is `source.pulled`; the merged view's `organization.added`, `organization.changed`, `source.added`, `source.changed` are `organization.created`, `organization.updated`, `source.created`, `source.updated` (`.removed` unchanged), now registered in REGISTRY.md with `bus.tested`. So `source.updated` now means a source's settings changed, never a pull. Lines already written keep their old types (the log is the record); writers write only the new ones, and anfsd dispatches its post-merge suite and reloads its routes on `source.pulled`. The examples keep their bytes: they show the envelope, not the type.
- SPEC.md §13 and REGISTRY.md: anfsd's state on the bus (anfs-1e99h Q7): `summary.<host>`, `unhandled.<host>`, `run.<host>.<id>`, `approval.<host>.<id>` and `anfsd.<host>` in anfsd's bucket, which agm reads (from its watch's copy) instead of anfsd's files; a request is a key, `<noun>.<verb>.<host>.<id>` in the asker's bucket, answered once with the same key in the service's: `session.create` (agm session create --event) and `session.remove` (agm session remove). No event changes.

- REGISTRY.md and SPEC.md §13: wsm's bucket and keys, `spaces.<host>` (the list of a host's installed spaces) and `space.<host>.<space id>` (each one, its blocks and policies: anfs-1e99h Q6); anfsd reads them instead of calling wsm.
- REGISTRY.md: `message.sent` of kind `approval` carries `job_dir`, the job's directory (anfs-1e99h Q9: anfsd reads the job there and asks agm nothing), and `repos` names every repo of the job when none was asked.
- SPEC.md §13 and REGISTRY.md: the current state on the bus, the KV buckets' keys (anfs-1e99h): one bucket per owner, a key state or a **projection** of a file that stays the truth (published in full by its owner; missing: fail closed; Q5, Q13), keys built host-ready (`<kind>.<host>.…` for what is one host's; Q14). The keys: `dispatch.pause` (agm, anfsd), `handler.<org>.<package>` (ppm), and `routes.<host>.<space id>` (agm: its projection of a space's `agm.coordinator` and `agm.routes`, anfs-gptfs Q25 with Q33 b, which anfsd dispatches from). No event changes; `anfsv` stays 1.
- REGISTRY.md: the inbox's answers and asks are `message.*` (anfs-1e99h: the bus is their transport; `anfsd inbox` and its `answer.json` are gone): `message.answered` of kind `approval` (`verb` `approve`, `refuse`) or `unhandled` (`dismiss`), with `via`, `through`, `terminal`; `message.sent` of kind `approval` (`agm message send --ask`: `step`, `job`, `repos`), its subject the new approval's id; anfsd acts on them only from its host's lines that no run wrote and whose actor is no claim. `approval.failed`'s `reason` may be `invalid` (an ask anfsd could not record).
- **`actorrole` is retired** (anfs-5biq8: roles are gone; the actor is the session, `actor`, and its space, `actorspace`). SPEC.md §1, §4, §6's order, §10, §12; REGISTRY.md; the schema (its `$id` names `v0.52.0`). Writers no longer write it; it stays reserved, and readers ignore it as an extension they do not know, so every line already written stays valid (`anfsv` stays 1). `actorspace` stands alone (`dependentRequired` dropped; rule `actorspace.role` retired, its code not reused). `actorclaimed` is `<actor>[ as <space id>]`; the older `<actor> as [<space id>]/<role>` stays valid. `tools/check`'s `actorclaimed.same` compares with ` as <actorspace>` (the older form when the line has `actorrole`).
- Examples: `invalid/actorspace-no-role` removed (valid now); added `valid/actorspace-alone`, `valid/actorclaimed-space`, `invalid/actorclaimed-same-space`. The released examples with `actorrole` keep their bytes; their manifest notes say it is ignored.
- REGISTRY.md: `run.submitted` has no `role`; the long-running agents' `agent.*` types are gone (nothing emits them since anfs-5biq8 removed `agm up`); `agent.message` is `agm session send`'s, its subject the recipient's friendly name's last part; leases are agm's (`agm session take`), with no `actorspace`/`actorrole`; `approval.*`, `message.*` name no role; `message.sent`'s `from` is the actor.
- REGISTRY.md: `io.anfs.message.sent` and `message.answered`, agm's (a note or a report to a space's coordinator, `agm message`; anfs-iwpr3). `inbox.dismissed` is unchanged, under "Unhandled work"; SPEC.md §4 names `agm message answer` where it said anfs's inbox.
- REGISTRY.md: `io.anfs.report.created` and `report.closed` are gone, and `approval.requested`'s `report`: nothing emits them since `anfs bug` and anfsd's report sink went (anfs-tu6kr). The examples that use them stay: they show the envelope, not the type.
- REGISTRY.md: `io.anfs.space.completed`, wsm's (a space completed on entering it, as its `wsm.on_enter` says; anfs-7lsa5).
- REGISTRY.md: `io.anfs.report.created` carries `item`, the docs store's item id, when the report is one (anfs-6o1zb: the coordinator it wakes reads the item).
- REGISTRY.md: `io.anfs.agent.started`, `agent.restarted`, `agent.adopted`, `agent.stopped`, `agent.budget-exceeded`, `agent.failed` and `agent.waiting`, anfsd's long-running agents (agm; anfs-1msga).
- REGISTRY.md: `io.anfs.error.created` and `io.anfs.telemetry.alert`, anfsd's webhook receiver's (GlitchTip's new issues, Grafana's alerts; anfs-mszto).

## 0.51.0

The machine scope is `machine` on the wire, and anfs's `report.filed` is `report.created` (anfs-io/system's anfs-2l8z9: one word per thing). `anfsv` stays 1, and every event valid under 0.50.0 stays valid.

- The machine scope (SPEC.md §1, §3, §5, §6; REGISTRY.md): writers write `source` `/<layer>/machine`, the spool directory `events/machine/`, the subject `anfs.machine.<type without io.>`. `host` was its name: a source `/<layer>/host` stays valid and readers read it as the machine scope (directory and subject token `machine`), so lines already written are never rewritten. `machine` joins `host` as reserved, never a space id. The schema's `source` pattern accepts both; the schema's `$id` names `v0.51.0`. A new source form under `anfsv` 1 (§11 says why): readers first.
- The `host` extension, which says where an event was written, is unchanged.
- REGISTRY.md: `io.anfs.report.created` (was `report.filed`; its data unchanged), and the scopes written `machine`.
- Examples added (the released ones keep their bytes; the manifest's subjects for the `/…/host` ones are now `anfs.machine.…`): `report-created`, `source-updated-machine`, `cnfs-machine`. `tools/check` maps both forms to `machine`.

## 0.50.0

anfs's first lockstep release (anfs-io/system's anfs-lje1i): the spec's versions now follow anfs's release, tagged with core and runtime as one (`v0.50.0`), this spec too when it did not change. The profile is the one 1.4.0 described: no rule, type, schema rule or example changed, and every event valid under 1.4.0 is valid under 0.50.0 (`anfsv` stays 1).

- 1.1.0 to 1.4.0 below are 0.50.0's history: their entries stay, their tags (`v1.1.0` to `v1.4.0`) are deleted with the release. 1.0.0 was never tagged.
- SPEC.md §11 (and README.md, AGENTS.md): the version is anfs's release; `anfsv` is the envelope's, independent of the tag; a REGISTRY.md change ships with anfs's next release instead of a minor version here. "since 1.3.0" and "since 1.4.0" read "since 0.50.0".
- The manifest's `version` is `0.50.0`; the schema's `$id` names the `v0.50.0` tag (a name: v1.0.0 was never tagged).

## 1.4.0

A minor version: an extension added. Every v1.3.0-valid event stays valid.

- The `severity` extension (SPEC.md §1, §6's order, §10; REGISTRY.md): `debug`, `info`, `warn` or `error`, OpenTelemetry's log severity names, lower-case; rule `severity.value`. A reader that meets none derives it from the type's last segment (`failed`, `refused`, `denied`: `error`; any other: `info`), so events written before 1.4.0 have one when read. Examples: `site-failed-severity` (valid), `severity-bad` (invalid, schema).

## 1.3.0

A minor version: an extension and data keys added. Every v1.2.0-valid event stays valid.

- The `host` extension (SPEC.md §1, §6's order, §10): the host an event was written on, a lower-case DNS label; rule `host.form`. Named without a prefix, as §10 asks (the plan's `anfshost` was refused for that). Examples: `report-filed-host` (valid), `host-bad` (invalid, schema).
- Several hosts on one bus (SPEC.md §5): a stream `ANFS` per host in a JetStream domain named after its host, a hub's sourcing the others' over leaf node connections; subjects unchanged.
- `report.filed` data: `summary` and `summary_cut` (REGISTRY.md), so a report filed on one host can be read on another.

## 1.2.0

A minor version: types added to anfs's catalog (REGISTRY.md), with examples. Every v1.1.0-valid event stays valid; the schema is unchanged.

- Sites (stack's `cim` 0.5.0): `site.applied`, `site.failed`, `site.blocked`. Examples: `site-applied`, `site-failed`, `site-blocked`.

## 1.1.0

A minor version: types added to anfs's catalog (REGISTRY.md), with examples. Every v1.0.0-valid event stays valid; the schema is unchanged.

- Landing (agents/04a): `run.auth-required`; the approvals `approval.requested`, `.given`, `.refused`, `.expired`, `.done`, `.failed`; `inbox.dismissed`. New data keys on runs: `run.working` `step`, `run.completed` `landed` and `skipped`, `run.canceled` `reason`, and `run.failed`'s landing reasons. `source.updated` may have actor `anfsd`. Examples: `run-auth-required`, `approval-requested`, `approval-given`.
- Leases (agents/06a, core's `wsm lease`): `lease.claimed`, `lease.released`, `lease.expired`. Examples: `lease-claimed`, `lease-expired`, `lease-released`.

## 1.0.0

The first version of the spec, `anfsv` 1, moved out of anfs (anfs-io/docs `units/agents/01-events/plan.md`, "The envelope") and opened to every layer. Every event anfs has written so far stays valid.

Tightened from 01's profile:
- `time`, `datacontenttype` and `data` are required (anfs always wrote them); `time` has exactly milliseconds and equals the id's timestamp.
- No `null` for any attribute; no control characters in attribute strings; unique member names; `subject` not empty.
- `actor` has a pattern (`<kind>[:<name>]`, at most 128 bytes); `actorspace` only with `actorrole`.
- Extension names and values follow CloudEvents' rules as MUSTs.

Opened:
- Types in any registered namespace: `io.anfs`, `io.cnfs`, `io.lgat` (`REGISTRY.md`).
- Sources per layer: `/<layer>/spaces/<id>[/…]` and `/<layer>/host[/…]`; the space-id rule written down.
- `data` is any JSON object within 4096 bytes; flat strings stay the convention for `io.anfs` (`anfs.data.flat`).
- Extensions `actorclaimed`, `actorrun`, `traceparent`, `tracestate`; lgat's `commitment`.

Added:
- NATS subjects `anfs.<scope>.<namespace>.<rest>` (the type without `io.`, one shape for every layer), structured mode, `Nats-Msg-Id`, one stream.
- Direct publishing as a second way in beside the spool, with the publish contract, the publisher user per layer and the recorder.
- Delivery semantics, derived ids, actor attestation, versioning rules.
- The JSON Schema, the conformance examples (runtime's `bash.jsonl` and lines from a development host's spool promoted) with their manifest, and `tools/check`.
