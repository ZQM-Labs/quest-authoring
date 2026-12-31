<!-- markdownlint-disable MD033 MD012 -->

# Quest Authoring — specification and tools for ZQM Labs quest-pack content

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Labs — Z's Quests & Mischief</strong><br>
  <a href="https://zqmlabs.com">zqmlabs.com</a> •
  <a href="https://github.com/ZQM-Labs">GitHub</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

## Purpose and scope

The format authority for ZQM Labs quest-pack JSON, authoring guidance, strict preflight validation, and printable-preview generation. A valid authoring artifact still requires target-player compatibility and field testing.

The **ZQM Labs quest-pack specification and authoring tools** define how to build content for location-based scavenger-hunt games. This repository contains the pack schema, authoring guide, Python validator, and pack generator used to prepare edition files. It is the format authority for content tooling; a pack passing the Python validator still needs compatibility checks against the player runtime and playtesting before release.

## Status

**Status:** Active, public. Format authority for ZQM Labs quest packs.

**What this repository is:** The quest-pack JSON specification (`SPEC.md`), the authoring guide, and the Python tooling — `validator/validate_pack.py` and `validator/gen_quest_pack.py` — for building new location-game editions.

**What it contributes:** Every pack in quest-packs, and every community-submitted pack, is written against this spec and checked with this validator; quest-packs' own documentation points authors here for the generator. The player's runtime `validatePack` rules are a separate enforcement point (see the compatibility contract below), so this repo defines the format but does not by itself prove a pack will run.

## Write your first six-stop quest

Follow the [answer-first practical walkthrough](guide/write-your-first-quest.md) to inspect the public sample, build a six-stop JSON edition, validate it against SPEC v1, prepare appropriate QR signage and record the actual venue/player tests. The tutorial distinguishes the immediate browser **demo** from the editable sample and any separately authorized hosted event; it does not promise a one-click paid or locally bookable experience.

## Contents

| Path | What it is |
|---|---|
| [`SPEC.md`](SPEC.md) | The quest-pack JSON format, documented fields, and authoring constraints. Runtime enforcement must also be checked against the target player version. |
| [`guide/authoring-guide.md`](guide/authoring-guide.md) | How to write good stops: puzzles, hint ladders, and all four Dial levels. |
| [`validator/validate_pack.py`](validator/validate_pack.py) | The validator. Run it on your pack before you ship it — the player rejects invalid packs wholesale. |
| [`validator/gen_quest_pack.py`](validator/gen_quest_pack.py) | The generator. Feed it a YAML config, get a printable HTML preview + a summary manifest. The manifest is **not** a SPEC pack — its `stops` is a count, not the stop array — so it is not loadable by the player and will not pass the validator. Playable packs are authored as JSON per `SPEC.md`. |

## Short-form daily challenges

A [daily geography puzzle is a separate experimental game format](docs/daily-challenge-boundary.md), **not** a six-stop quest pack. This repository's SPEC v1 validator and generator remain unchanged. The Labs site owns the isolated prototype; do not pass its questions to the quest-pack validator.

## Quickstart

```bash
# Generate a printable preview from YAML (not a playable pack — see the
# generator note in Contents above)
python validator/gen_quest_pack.py my-quest.yaml

# Validate a SPEC pack JSON before publishing
python validator/validate_pack.py path/to/pack.json
```

### Installation

Clone the repo and work from its root. The validator uses only the Python standard library. The YAML-to-HTML generator requires PyYAML; install the repository requirements before using the generator:

```bash
git clone https://github.com/ZQM-Labs/quest-authoring.git
cd quest-authoring
python -m pip install -r requirements.txt
```

### Usage

Write your quest pack as JSON following [the spec](SPEC.md), then run the validator before publishing. **A successful Python validation means the pack passes the authoring validator; it does not guarantee that every player version accepts or correctly runs it.** Confirm compatibility by loading the exact JSON artifact in the target player build and completing the release checks below. The [Quick Start](#quickstart) shows the two local commands.

## Strict JSON preflight (authoring CLI)

`python validator/validate_pack.py path/to/pack.json` rejects **duplicate JSON keys even inside nested objects**, non-JSON `NaN`/`Infinity` literals, malformed UTF-8, and files larger than 4 MiB **before** applying the six-stop SPEC v1 rules. Ambiguous or unreadable input exits with status `2`, while a well-formed JSON object with schema violations exits `1`. A valid pack exits `0`. Parser errors do not repeat puzzle-answer or access-code values, and duplicate-answer diagnostics omit solution strings.

This is stricter than some generic JSON decoders, including the player's ordinary `JSON.parse` handling of duplicate keys. It protects source-review consistency; **it does not change the deployed player**, prove that a pack is safe to host, or replace runtime/field acceptance tests.

## Compatibility and release contract

The specification, Python validator, and player parser are separate enforcement points. A pack is not release-ready just because one of them accepts it.

For each release candidate:

1. Run the validator against the exact JSON artifact that will ship.
2. Load that same artifact in the target player version; record both commit/version identifiers.
3. Include negative fixtures for malformed JSON, missing required fields, invalid field types, unsupported values, and unexpected structures.
4. Confirm that validation failures are actionable and do not crash the player.
5. Playtest the pack on the intended route, including QR/manual entry, GPS failure, hint progression, offline resume, and observation-answer fallback.
6. Record any intentional differences between authoring validation and runtime validation as explicit compatibility notes.

The player currently enforces its own `validatePack` rules. Keep the [player repository](https://github.com/ZQM-Labs/quest-player) and [playtest protocol](https://github.com/ZQM-Labs/playtests) in the release review; this repository's validator is not a substitute for runtime testing.

## Tests and documentation checks

The validator has unit tests for the SPEC rules and strict JSON input
preflight, including duplicate keys at nested levels, non-finite JSON
constants, malformed UTF-8, the 4 MiB source limit, and diagnostics that
avoid printing puzzle answers.

```bash
python -m pip install -r requirements.txt
python -m pip install pytest
python -m pytest -q
python scripts/check_docs.py
```

The validator itself does not require PyYAML; the dependency is needed by
`validator/gen_quest_pack.py`. A passing validator test suite establishes
the behavior covered by these tests, not compatibility with every deployed
player build or field safety of a route.

## Validation

This repository uses GitHub Actions for continuous integration. See [CI workflow](.github/workflows/ci.yml) for details.

To validate locally:

```bash
# Run documentation checks
python scripts/check_docs.py
```

---

*Games, gear & a little mischief. Play more. Plan less.*

## Coordinate reference systems and spatial semantics

Quest-pack content can describe real-world checkpoint locations, but the authoring validator does not establish that a coordinate is a lawful, safe, accessible, or field-verified stop. Preserve the specification's coordinate field semantics and validate latitude/longitude ranges and ordering. Record the coordinate source and any transformation separately; a syntactically valid pack is not a route survey or venue approval. Use synthetic coordinates in public fixtures unless real locations are explicitly approved for publication.

## Data provenance and licensing

The public sample and generated artifacts must remain distinct from private paid-edition answer keys and print sets. The YAML generator produces a printable HTML preview and summary manifest; the manifest is not a SPEC pack and is not loadable by the player. The daily geography puzzle is a separate experimental format, not a six-stop quest pack. Record source/license/attribution for story assets, images, and location data. Repository code is MIT-licensed; third-party assets and data retain their own terms.

## Performance and operational limits

The validator rejects malformed or oversized source inputs before applying the six-stop SPEC v1 rules; the documented maximum JSON input is 4 MiB. This is a format/preflight boundary, not a performance benchmark or guarantee that a pack is safe to host. The generator's printable preview and summary manifest are not player-compatible pack artifacts. Large media, browser memory, and player runtime performance are not established by the Python validator.

## Security

The strict preflight rejects duplicate JSON keys, non-standard NaN/Infinity literals, malformed UTF-8, and files larger than 4 MiB; parser diagnostics avoid repeating answer/access-code values. Preserve those privacy safeguards. Keep answer keys, active access codes, paid-edition content, participant records, and real credentials out of public commits. Validate the exact JSON artifact that will ship, then load it in the target player version and complete route/device/playtest checks; authoring validation alone does not prove safe hosting or player compatibility.

## Relationships

- **Pack catalog and releases:** [quest-packs](https://github.com/ZQM-Labs/quest-packs) stores the public sample and versioned editions; its CI pins an immutable authoring-validator revision and may not exercise newer preflight behavior.
- **Player runtime:** [quest-player](https://github.com/ZQM-Labs/quest-player) enforces its own runtime pack validation; the Python validator and player parser are separate enforcement points.
- **Organizer workflow:** [organizer-toolkit](https://github.com/ZQM-Labs/organizer-toolkit) covers QR/sign preparation and private kit preflight.
- **Release evidence:** [playtests](https://github.com/ZQM-Labs/playtests) records exact player/pack version field tests.

## Maintenance

Maintained independently by ZQM Labs as the format authority for SPEC v1 and its Python validator/generator. The validator uses the Python standard library; the YAML-to-HTML generator requires PyYAML from `requirements.txt`. CI uses Python 3.12, Node.js 22 where a Node package is present, and the repository documentation checker. Recheck the specification, validator, generator, and player runtime compatibility contract together before changing the format.

## License

MIT — see [LICENSE](LICENSE).


## ZQM maintainer workflow

ZQM maintainers and authorized agents must complete an institutional-governance pre-flight before every work unit and a post-flight after every outcome, including research, planning, audits, implementation, no-change, blocked, and deferred work. If required context is unavailable, affected work is blocked. The private institutional source is intentionally not linked from this public repository. Preserve the published contribution guidance; material changes use branches and pull requests. This notice does not authorize merges or deployments.
