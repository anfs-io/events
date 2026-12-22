# events

The ANFS event spec: one CloudEvents 1.0 profile for every layer built on ANFS. It is the contract, and nothing else: no implementation code lives here. A tag of this repository is a version of the spec, and its versions are anfs's releases: the spec is tagged with core and runtime at every release (`v0.51.0`).

```
SPEC.md                 the profile: the event, types and namespaces, space ids and sources, actors,
                        NATS subjects, the spool and direct publishing, delivery, derived ids,
                        extensions, versioning, conformance
REGISTRY.md             namespaces, extensions, and anfs's type catalog
schema/event.v1.json    JSON Schema (draft 2020-12) for one event
examples/valid/         one valid event per file
examples/invalid/       one invalid event per file, each breaking one rule
examples/index.json     the manifest: per file valid, rule, schema, subject, key
tools/check             checks the examples against the manifest, the line rules and the schema
tools/requirements.txt  check-jsonschema, pinned with hashes
CHANGELOG.md            what each version changed
```

## Using it

Implementations vendor a tag's `schema/` and `examples/` into their own tests, with a `VERSION` file naming the tag, and assert the manifest: every valid example passes their validator and every invalid one fails it, their NATS subject for each valid example is the manifest's `subject`, and their id derivation gives each example's id from its `key`. Updating is copying a newer tag's files. Any language validates the schema with its own library (Go `santhosh-tekuri/jsonschema`, Ruby `json_schemer`, Python `jsonschema`) and adds the line rules SPEC.md §12 lists.

The schema's `$id` is `https://raw.githubusercontent.com/anfs-io/events/v0.51.0/schema/event.v1.json` (an identifier, not where to fetch it: it changes only when the schema does, not with every release).

## Checking this repository

```bash
python3 -m venv .venv
.venv/bin/pip install --require-hashes --only-binary=:all: -r tools/requirements.txt
PATH="$PWD/.venv/bin:$PATH" tools/check     # manifest, line rules, subjects, derived ids, schema
tools/check --no-schema                     # without check-jsonschema: Python 3 alone
tools/check --derive-id 2026-10-24T09:40:17.000Z 'io.lgat.escrow.payment.settled|<signature>|2|0|finalized'
```

CI (`.github/workflows/ci.yml`) runs the same on every push and pull request.

### From Ruby

An implementation's own spec, with a tag's `schema/` and `examples/` vendored into `spec/fixtures/events` (gems: `json_schemer`, `rspec`). Valid examples must pass the schema and map to the manifest's subject; invalid ones the schema can express must fail it; the rest are for your own line-rule validator.

```ruby
# spec/events_conformance_spec.rb: a Ruby implementation checked against a vendored tag of
# anfs-io/events (spec/fixtures/events: schema/, examples/, VERSION).
require "json"
require "json_schemer"

EVENTS = File.expand_path("fixtures/events", __dir__)
SCHEMA = JSONSchemer.schema(Pathname("#{EVENTS}/schema/event.v1.json"))
MANIFEST = JSON.parse(File.read("#{EVENTS}/examples/index.json"))

# subject = "anfs.<scope>." + the type without "io."; scope = the space id in source, or machine
# (a source /<layer>/host, before 0.51.0, is the machine scope too)
def nats_subject(event)
  scope = event["source"][%r{\A/[a-z][a-z0-9-]*/(?:spaces/([a-z0-9]{10})|machine|host)(?:/|\z)}, 1] || "machine"
  "anfs.#{scope}.#{event["type"].delete_prefix("io.")}"
end

RSpec.describe "anfs-io/events #{MANIFEST["version"]}" do
  MANIFEST["examples"].each do |ex|
    line = File.read("#{EVENTS}/examples/#{ex["file"]}").chomp

    if ex["valid"]
      it "#{ex["file"]} is valid, on #{ex["subject"]}" do
        event = JSON.parse(line)
        expect(SCHEMA.valid?(event)).to be(true), SCHEMA.validate(event).map { _1["error"] }.join("; ")
        expect(nats_subject(event)).to eq(ex["subject"])
      end
    elsif ex["schema"]
      it "#{ex["file"]} fails the schema (#{ex["rule"]})" do
        event = JSON.parse(line) rescue skip("not JSON: the line rules' job")
        expect(SCHEMA.valid?(event)).to be(false)
      end
    else
      # A rule the schema cannot express (SPEC.md's conformance table): size, one line, time = the
      # id's milliseconds, ... Your own validator must refuse these; the schema alone accepts them.
      it "#{ex["file"]} is refused by the line rules (#{ex["rule"]})", skip: "wire your validator here"
    end
  end
end
```

## Versions

The spec's versions follow anfs's release: anfs is released in lockstep, core, runtime and this spec tagged together with one version (`v0.50.0`), this spec too when it did not change. The envelope's own version is `anfsv` (1 so far), independent of the tag: anything that makes a v1-valid event invalid is a new `anfsv`, said in SPEC.md §11 and CHANGELOG.md. Up to 1.4.0 the spec had numbers of its own; 1.1.0 to 1.4.0 are 0.50.0's history. anfs-io's maintainer drafts; the person approves and tags.
