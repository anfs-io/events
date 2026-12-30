# Registry

What makes names unique across layers: the type namespaces, the extensions, and anfs's own type catalog. A layer adds or changes its entry by a pull request to this file; that is a minor version of the spec (SPEC.md §10, §11). Validators check the grammar, not this file, so a new entry needs no validator release.

## Namespaces

A type is `io.<namespace>.…` (SPEC.md §2). Only the owner defines types in its namespace and documents them.

| Namespace | Owner | Shape | Catalog |
| --- | --- | --- | --- |
| `io.anfs` | anfs-io (the anfs-dev space) | `<noun>.<verb>` | below |
| `io.cnfs` | cnfs (the cnfs space) | `<engine>.<noun>.<verb>`, e.g. `io.cnfs.partitia.report.filed` | in cnfs's events gem; linked here when it is published |
| `io.lgat` | lgat (the lgat space) | `<program>.<event>`, e.g. `io.lgat.escrow.payment.settled` | in lgat's indexer; linked here when it is published |
| `io.rws` | RWS | reserved | |
| `io.roteoh` | Roteoh | reserved | |

- A namespace is `[a-z][a-z0-9-]*`. A tool that is not a layer (a tracker, Jev) registers one the same way when it publishes types of its own.
- No `io.anfs` type's first segment may be a registered namespace (`cnfs`, `lgat`, `rws`, `roteoh`), so the short type stays unambiguous (SPEC.md §2).
- A layer's catalog lists, per type: the scope it is written in, `subject`, `actor`, the `data` keys with their JSON types, and for a re-derived type its source key (SPEC.md §9).

## Extensions

| Name | Owner | Type | Values | On |
| --- | --- | --- | --- | --- |
| `actor` | anfs-io | String | `<kind>[:<name>]`, at most 128 bytes; required | every event |
| `actorclaimed` | anfs-io | String | `<actor>[ as <space id>]`: the claim an attesting publisher replaced | every namespace |
| `actorspace` | anfs-io | String | the space id the actor acted for | every namespace |
| `actorrole` | anfs-io | retired (0.52.0) | never written; reserved, readers ignore it | none |
| `actorrun` | anfs-io | String | the run's id, a UUIDv7, set by the publisher that started the run | every namespace |
| `spacepath` | anfs-io | String | the space's path when written; informational | every namespace |
| `host` | anfs-io | String | the host the event was written on: a lower-case DNS label (`mbp2`); since 0.50.0 | every namespace |
| `severity` | anfs-io | String | `debug`, `info`, `warn` or `error` (OpenTelemetry's names); absent: derived from the type's last segment (`failed`, `refused`, `denied`: `error`, else `info`); since 0.50.0 | every namespace |
| `traceparent` | CloudEvents (distributed tracing) | String | W3C Trace Context `traceparent` | every namespace |
| `tracestate` | CloudEvents (distributed tracing) | String | W3C Trace Context `tracestate`, at most 512 characters; only with `traceparent` | every namespace |
| `anfsv` | anfs-io | Integer | `1`; required | every event |
| `commitment` | lgat | String | `confirmed` or `finalized` (Solana's commitment levels; `processed` is not published) | `io.lgat.*` only |

To register an extension: its name (`^[a-z0-9]{1,20}$`, not a name CloudEvents' documented extensions define), owner, CloudEvents type (String, Integer or Boolean), values, and the namespaces that carry it; add it to `schema/event.v1.json` (`properties`) when its values can be checked, with a valid and an invalid example.

## anfs's catalog (`io.anfs`)

Every `io.anfs` type's data is a flat object of string values (SPEC.md §1.2); a key is left out when it has no value. The scope is the space id of the space the event concerns, or `machine`. The types are core's `ANFS_EVENT_TYPES` (`lib/anfs/events.sh`).

### Sources (core: `anfs source`, `anfs organization`)

| Type | Scope | Subject | Actor | Data |
| --- | --- | --- | --- | --- |
| `source.pulled` | `machine` | the source's id (`anfs/kernel`) | who ran the pull (`anfs source pull`), or `anfsd` and `agm` when a merge they performed moved the source | `from`, `to` (the HEAD commit before and after) |
| `organization.created`, `organization.removed` | `machine` | the organisation's label | who ran the command that saw it | `origin`, `resolve`, `priority`, `ui`, `layer`, and `rank` (created only: its place in the order) |
| `organization.updated` | `machine` | the organisation's label | who ran the command that saw it | `changed` (the keys, comma-separated), each changed key its new value and `<key>_was` its old one |
| `source.created`, `source.removed` | `machine` | the source's id | who ran the command that saw it | `origin`, `url`, `ref`, `clone`, `layer`, and `rank` (created only) |
| `source.updated` | `machine` | the source's id | who ran the command that saw it | as `organization.updated` |

The `organization.*` and `source.*` other than `source.pulled` tell a change of the merged view of the organisations and sources (an edit by a command or by hand, a layer's file pulled), seen at the next `anfs source list`, `anfs organization list` or `anfs source pull`.

### The bus (core: `anfs bus`)

| Type | Scope | Subject | Actor | Data |
| --- | --- | --- | --- | --- |
| `bus.tested` | `machine` | the test's id | who ran `anfs bus test` | none: anfsd's notify sink delivers it at once, whatever the rules |

### Runs (anfsd: the supervisor)

A run is one agent started by a dispatch rule. Scope: the rule's space. Subject: the run id (a UUIDv7). Actor: `anfsd`. `spacepath` is set. The states are A2A's task states.

| Type | Data |
| --- | --- |
| `run.submitted` | `rule`, `harness`, `event` (the id of the event that matched), `job` (when the rule makes one) |
| `run.rejected` | `rule`, `reason` (`stale`, `rate`, `queue`, `loop`), `event` |
| `run.working` | `rule`, `harness`, `attempt`, `job` and `branch` (when the rule makes a job); after the harness ended, `step` (`verify`, `merge`, `install`, `push`: the landing step under way) |
| `run.auth-required` | `rule`, `job`, `step` (the landing step waiting), `approval` (the approval id): the run waits on the person (A2A's `auth-required`); not written when the approval is answered `auto` |
| `run.completed` | `rule`, `job`, `commits` (`<repo>:<count>` per repo, space-separated; `?` when unknown), `summary`, `landed` and `skipped` (the landing steps done and skipped, comma-separated), and the run usage below |
| `run.failed` | `rule`, `job`, `reason` (`exit`, `timeout`, `spawn`, `orphaned`, a preparation failure, or a landing step's: `verify`, `merge`, `install`, `push`, `expired`), `exit` (the exit status, when there is one), `detail`, `attempt`, `retry` (`<n> of <m>` when it will be retried), and the run usage when known |
| `run.canceled` | `rule`, `job`, `by`, `reason` (`refused`: its approval was refused) |

**Run usage** on `run.completed`, and on `run.failed` when known; each key is left out when the harness does not report it:

| Key | Meaning | OpenTelemetry generative-AI convention |
| --- | --- | --- |
| `model` | the model the harness reports it used, else the rule's | `gen_ai.response.model` |
| `input_tokens` | every prompt token the model processed, cached or not (decimal) | `gen_ai.usage.input_tokens` |
| `output_tokens` | output tokens (decimal) | `gen_ai.usage.output_tokens` |
| `cost_usd` | the harness's own cost figure in US dollars, an estimate (decimal, `1.8423`) | |

### Messages between sessions (agm)

Messages between sessions (`agm session send`, anfs-1msga): written by agm in the recipient's space; actor the sender's session (a run's, or the person's shell). Subject: the last part of the recipient's friendly name (its number, or for a space's coordinator the space's name).

| Type | When | Data, besides the above |
| --- | --- | --- |
| `session.input` | `agm session send` recorded a message to a session | `id` (agm's), `from` (the sender's friendly name, or `shell:<user>`), `to` (the recipient's friendly name), `text`, `delivered` (`true`: it went in, the recipient was idle; `false`: it waits in the recipient's outbox) |
| `message.delivered` | a waiting message went in, at the recipient's idle (`agm session watch`) | `id` (the `session.input`'s), `to` |

### Approvals (anfsd: the lander)

An approval is a step of landing a run's work (or a job worked by hand) that waits on who answers it. Scope: the run's space, `machine` for a request with no run. Subject: the approval id (a UUIDv7). Actor: `anfsd`, or the answerer for `approval.given` and `approval.refused`. Every type has `step` (`merge`, `install`, `push`, `policy`), and `run`, `rule`, `job` when it comes from a run.

| Type | Data, besides the above |
| --- | --- |
| `approval.requested` | `to` (`person`), `policy`, `trigger` (the id of the event that started the run); per step: `repos`, `bases`, `heads`, `commits`, `files` (merge: `<repo>=<value>`, comma-separated), `packages` (install), `repos`, `remote` (push), `was`, `now` (policy) |
| `approval.given` | `via` (`cli`, `ui`, `auto`), `through` (`install` or `push`: the later steps given with it), `from` (the approval it was given through) |
| `approval.refused` | `via`, `reason` |
| `approval.expired` | `reason` (`moved`, `diverged`, `gone`, `canceled`, `superseded`), `detail` |
| `approval.done` | `result` |
| `approval.failed` | `reason` (the step, `interrupted`, or `invalid`: an ask anfsd could not record, its subject the ask's id), `detail` |

### Unhandled work (anfsd)

Work nobody handled (an event a rule matched that no run took, or a run's outcome left to the person) is a message the person answers with `agm message answer <id> redispatch|dismiss`. The type keeps its name.

| Type | Scope | Subject | Actor | Data |
| --- | --- | --- | --- | --- |
| `inbox.dismissed` | the rule's space | the run id | the answerer | `run`, `rule`, `trigger`, `reason`, `via` |

### Messages (agm: `agm message`)

A note or a report sent to a space's coordinator (anfs-iwpr3: `agm message send --to <space>`), kept in agm's state, and its answer. Scope: the recipient space. Subject: the message id (a UUIDv7). Actor: the sender's session for `message.sent` (a run's, else the person's shell), the answerer for `message.answered`. Not `session.input` (`agm session send`, to a session): a message is for a space, read by its coordinator. Approvals and unhandled work are messages too, logged as `approval.*` and `inbox.dismissed` above; their answers and asks are these events too (anfs-1e99h: the bus is the inbox's transport): anfsd's consumer `anfsd-inbox` acts on a `message.answered` of kind `approval` or `unhandled`, and a `message.sent` of kind `approval`, only when the line is its host's, no run wrote it (no `actorrun`) and its actor is no claim (no `actorclaimed`). Scope: the approval's space (an ask: the space it was asked from, else `machine`); subject: the approval's id, the run's (unhandled), or the ask's (a new approval's, agm's).

| Type | When | Data |
| --- | --- | --- |
| `message.sent` | a note or a report was sent to the space's coordinator (in the coordinator's default wake set); or an approval asked for a job worked in by hand (`agm message send --to person --ask`) | `kind` (`note`, `report`, `approval`), `from` (the sender: the actor), `summary` (the text's first line, at most 200 characters; the text is agm's); an approval's: `step` (`merge`, `install`, `push`), `job`, `job_dir` (the job's directory, absolute, its last element the job's name: anfsd reads the job there and asks agm nothing; anfs-1e99h Q9), `repos` (space-separated: those asked, else every repo of the job) |
| `message.answered` | the coordinator (or the person) answered it, once; an approval or unhandled work answered by the person (`agm message answer`), which anfsd then acts on (`approval.given`, `.refused`, `inbox.dismissed`) | `kind` (`note`, `report`, `approval`, `unhandled`), `verb` (`done`; `approve`, `refuse`; `dismiss`), `reason` (when given); an approval's and unhandled work's: `via` (`cli`, `ui`), `through` (`install`, `push`: a run's later steps given with its merge), `terminal` (`true`: given at a terminal, the id typed back) |

### Leases (agm: `agm session take`)

A space's lease is its coordinator, held by one session at a time. Scope: the lease's space. Subject: `coordinator`. Actor: the claimant, as its emitter detects it (`claude:<session8>` in a Claude Code session): on `lease.claimed` the session holds the space's coordinator from then, on `lease.released` it did until then. A renewal is not an event.

| Type | When | Data |
| --- | --- | --- |
| `lease.claimed` | a claim took a free, released, expired or dead lease (not a claim again by the same holder) | `claim` (the claim id, a UUIDv7: the lease's fencing token), `kind` (`claude`, `herdr`, `firstmate`, `shell`), `session` (the holder's own session id, opaque), `pid` (decimal), `from` (`free`, `released`, `expired`, `dead`), `previous` (the previous holder's actor, when there was one) |
| `lease.released` | the holder gave it up | `claim`, `reason` (`explicit`, `session-end`, `clear`) |
| `lease.expired` | written by the taker just before its `lease.claimed`, when it takes an expired or dead lease | `claim` (the old claim), `holder` (the old holder's actor), `why` (`ttl`, `dead`, `reused`: the pid runs another process), `renewed` (the last renewal, UTC) |

### Spaces (core: `wsm`)

A space completed on entering it (anfs-7lsa5: `wsm exec [SPACE] [-- CMD...]`, which `wsm cd` and an agent session's start run): what `wsm ls` called incomplete or stale, done as the space's `wsm.on_enter` setting says. Scope: the space. Subject: the space's path (`rws`). Actor: who entered it (`claude:<session8>` at a Claude Code session's start, the person at a shell).

| Type | When | Data |
| --- | --- | --- |
| `space.completed` | entering the space did something (a run that did nothing writes none) | `on_enter` (`auto`, `ask`), `did` (what it did, `, `-separated: `linked 1 file, cloned infra`), `left` (what it left for `wsm install`, when any: with `ask` and no terminal, or declined: `clone infra`) |

### Contexts (core: `cxm`)

A space's context (anfs-rcld0): what `cxm gather` read of the space, recorded in its docs store when it changed. Scope: the space. Subject: the space's path (`anfs/marketing`). Actor: who ran it (anfsd for the schedule's run).

| Type | When | Data |
| --- | --- | --- |
| `context.gathered` | every run of `cxm gather` (not `-n`), changed or not: the audit of when it ran | `changed` (`true` when a record was written), `record` (the store's `context/<YYYY-MM-DD>THHMM-<space>.md`: the one written, else the latest), `digest` (`sha256:<hex>`, of the facts) |
| `context.rendered` | CONTEXT.md was written (it differed from the file there) | `record` (the record it was rendered from), `file` (`CONTEXT.md`) |

### The guard (core: `agm`)

A space's guard (anfs-1cmao: the before-edit hook's, `agm help guard`) let past by the person for a while. Scope: the space. Subject: the space's path (`anfs`). Actor: the person who ran it (`agm skip`, at a terminal: never an agent).

| Type | When | Data |
| --- | --- | --- |
| `guard.skipped` | `agm skip` let changes on the space's default branches through (the space and the spaces below it that inherit its level) | `space`, `until` (UTC), `reason`, `by` |

### Schedules (anfsd: a package's scheduled command)

A package declares a command anfsd runs on its clock (anfs-qn379: package.yml's `meta.schedule`, `{name, every, run, timeout}`; cxm's `cxm gather --due -a --commit`, rsm's `rsm run --due -a --commit`). A run that passes is no event (the command's own are its record: `context.gathered`); one that fails is. Scope: `machine`. Subject: `<org>/<package>/<name>` (`anfs/cxm/context`). Actor: `anfsd`.

| Type | When | Data |
| --- | --- | --- |
| `schedule.failed` | the command exited non-zero, could not start, or ran past its timeout (stopped: SIGTERM, then SIGKILL) | `package`, `name`, `exit` (its exit code, `-1` when it did not start or was killed), `reason` (`exit`, `start`, `timeout`, or `anfsd stopped` when anfsd stopped during the run); its output is `~/.local/state/anfsd/schedule/<org>/<package>/<name>/out.log` |

### Sites (rws: `cim`, rws/cloud-infrastructure-manager, in rws-io/anfs-extensions)

A site is a directory cim manages in layers (`hosts`, `cluster`, `network`, `services`), each a list of entries applied with OpenTofu or Ansible. Scope: the space the site's directory is in, else `machine`. Subject: `<site>/<layer>/<entry>`, or `<site>/<layer>` for a layer. Actor: who ran cim. Data: `site`, `layer`, `entry` (left out for a layer), `version` (cim's), and per type:

| Type | When | Data |
| --- | --- | --- |
| `site.applied` | an entry's apply passed | `fingerprint` (16 hex characters: what the entry was applied from) |
| `site.failed` | an entry's apply failed | `step` (`apply`) |
| `site.blocked` | the gate refused to apply a layer: the layer below it is not all ok; no `entry` | `below` (the layer below), `blocked_by` (its entries that are not ok, `, `-separated) |

### Containers and pods (anfsd: the podman follower)

Scope: `machine`. Actor: `podman`. Subject: the container's or pod's name.

| Type | Data |
| --- | --- |
| `container.created`, `container.started`, `container.stopped`, `container.removed`, `container.paused`, `container.unpaused` | `id` (12 hex characters), `image`, `pod` (the pod's id, 12 hex characters, when in one), `pcm` (the pcm service, from the `io.pcm.name` label) |
| `container.died` | as above, and `exit` (the exit status) |
| `container.health` | as above, and `health` (`healthy`, `unhealthy`, `starting`); written only when the container's health changes |
| `pod.created`, `pod.started`, `pod.stopped`, `pod.removed` | `id` (12 hex characters) |
| `podman.connected` | none (`{}`); no subject |
| `podman.disconnected` | `error`; no subject |

### Errors and alerts (anfsd: the webhook receiver)

This machine's own services posting to anfsd's receiver (`ANFSD_HOOKS_PORT`, loopback only, a token in the path). A doorbell, not the record: each says what identifies the problem and where to read it; the service (GlitchTip, Grafana) holds the rest. Scope: `machine`. Actor: the service that posted (`glitchtip`, `grafana`). Subject: the fingerprint, the key two posts of the same problem share; the same fingerprint is written again only when its `status` changed, or a day later. Data values are cut to 240 bytes.

| Type | When | Data |
| --- | --- | --- |
| `error.created` | GlitchTip's project alert fired: a new issue (subject `glitchtip:<org>/issues/<id>`) | `source` (`glitchtip`), `fingerprint` (the subject), `issue` (the issue's page), `title`, `culprit`, `service` (the project), `environment`, `release`, `trace_id` (when the error was raised in a trace) |
| `telemetry.alert` | a Grafana alert rule fired or resolved (subject `grafana:<the alert's fingerprint>`) | `source` (`grafana`), `fingerprint` (the subject), `status` (`firing`, `resolved`), `alert` (the rule), `service`, `route`, `status_code` (when the rule is by code), `summary`, `value`, `link` (the rule's page), `since` |

## Keys of the KV buckets

The current state on the bus (SPEC.md §13): each key's owner (the bucket it is written in), its value, and who writes and reads it. A key of what is one host's carries the host (`<host>`, the `host` extension's value).

| Key | Owner | Value | Written by | Read by |
| --- | --- | --- | --- | --- |
| `dispatch.pause` | `agm`, `anfsd` | `{"paused", "since", "by", "reason"}`: the newest by `since` holds, a pause winning a tie; none anywhere is paused (fail closed) | `agm dispatch pause\|resume`; anfsd's breaker | anfsd, `agm dispatch show` |
| `handler.<org>.<package>` | `ppm` | `{"package", "schedule"}`: the package's `meta.schedule` | anfs/anfsd's install, at every `ppm install` and `remove` | anfsd's clock |
| `spaces.<host>` | `wsm` | `{"host", "published", "spaces": [{"space", "id"}]}`: the list of the spaces installed on the host, published after their keys (anfs-1e99h Q6) | `wsm projection apply` (on a change: `wsm install`, `wsm remove`; anfsd's clock; `anfs bus up\|restart\|reload`; on request) | anfsd's dispatcher, its notify sink, its lander; missing: no space loads |
| `space.<host>.<space id>` | `wsm` | `{"space", "id", "host", "published", "dir", "status", "file", "sections", "policies"}`: a projection of the space as `wsm ls --json` has it (every block but wsm's as `sections`: each read only by its package) with its rows of `wsm policy ls --json` | as `spaces.<host>` | anfsd (its own block, the policies); missing: nothing of the space loads |
| `routes.<host>.<space id>` | `agm` | `{"space", "id", "host", "published", "agm": {"coordinator", "routes"}}` (`agm` null when the space has neither): a projection of the space's `agm.coordinator` and `agm.routes` | `agm route apply` (on a change: `wsm install`, `wsm remove`, `agm job merge`, anfsd's clock; `anfs bus up\|restart\|reload`; on request) | anfsd's dispatcher (`anfsd routes`, `agm route list`); missing: the space dispatches nothing |
| `summary.<host>` | `anfsd` | `{"v":1,"total","spaces":{"<space id>":{"space","approvals","unhandled","oldest","items"}}}`, its keys in that order (a reader without a JSON parser reads it): what waits on the person per space (anfs-1e99h Q7) | anfsd, half a second after a record changes | agm's watch, which keeps a copy for `agm message count --json` (the prompt hook) |
| `unhandled.<host>` | `anfsd` | `{"runs": [{"id", "dismissed"}]}`: the unhandled dispatch work, a rule's newest run of an event, oldest first | as `summary.<host>` | agm (`agm message ls`), from its watch's copy |
| `run.<host>.<run id>` | `anfsd` | a headless session's record (anfsd's `run.json`) with `dir`, `has_log`, `pending` (bytes not yet in the log), `trigger` (the event), `dismissed`, `verify_tail` (the last 20 lines); while it is open and 30 days after; 60 KiB at most (`cut`: true when parts were left out) | as `summary.<host>` | agm (`agm session ls\|show`, `agm message show`), from its watch's copy |
| `approval.<host>.<id>` | `anfsd` | an approval's record (`approval.json`) with `dir`, `commits`, `diffstat`, `verify_tail`; while requested and 30 days after it was asked | as `summary.<host>` | agm (`agm message ls\|show`, `answer --wait`), from its watch's copy |
| `anfsd.<host>` | `anfsd` | `{"pid", "started", "version", "host"}` while anfsd runs; removed at its stop | anfsd | agm (is it running; did the upgrade restart it) |
| `session.create.<host>.<uuid7>` | `agm` (the request), `anfsd` (its answer) | the request `{"event", "route", "by", "again", "note"}` (`agm session create --event`, `agm message answer <id> redispatch`); anfsd's answer, the same key in its bucket, `{"at", "said": [...], "runs": [...]}` | agm; anfsd answers each once (at its start when it was down) | anfsd; agm removes its key once the answer is there, anfsd its answer then |
| `session.remove.<host>.<run id>` | `agm` (the request), `anfsd` (its answer) | the request `{"by"}` (`agm session remove`): anfsd cancels the run (SIGTERM, SIGKILL 30 s later; a landing one's approval expires); its answer `{"at", "said"}` | as `session.create` | as `session.create` |
