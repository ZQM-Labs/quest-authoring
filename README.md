<!-- markdownlint-disable MD033 MD012 -->

# Quest Authoring — ZQM Labs

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Labs — Z's Quests & Mischief</strong><br>
  <a href="https://zqmlabs.com">zqmlabs.com</a> •
  <a href="https://github.com/ZQM-Labs">GitHub</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

The **ZQM Labs quest-pack specification and authoring tools** define how to build content for location-based scavenger-hunt games. This repository contains the pack schema, authoring guide, Python validator, and pack generator used to prepare edition files. It is the format authority for content tooling; a pack passing the Python validator still needs compatibility checks against the player runtime and playtesting before release.

## Repository role and status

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

## Installation

Clone the repo and work from its root. The validator uses only the Python standard library. The YAML-to-HTML generator requires PyYAML; install the repository requirements before using the generator:

```bash
git clone https://github.com/ZQM-Labs/quest-authoring.git
cd quest-authoring
python -m pip install -r requirements.txt
```

## Quick Start

```bash
# Generate a printable preview from YAML (not a playable pack — see the
# generator note in Contents above)
python validator/gen_quest_pack.py my-quest.yaml

# Validate a SPEC pack JSON before publishing
python validator/validate_pack.py path/to/pack.json
```

## Usage

Write your quest pack as JSON following [the spec](SPEC.md), then run the validator before publishing. **A successful Python validation means the pack passes the authoring validator; it does not guarantee that every player version accepts or correctly runs it.** Confirm compatibility by loading the exact JSON artifact in the target player build and completing the release checks below. The [Quick Start](#quick-start) shows the two local commands.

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

## License

MIT — see [LICENSE](LICENSE).

## Validation

This repository uses GitHub Actions for continuous integration. See [CI workflow](.github/workflows/ci.yml) for details.

To validate locally:

```bash
# Run documentation checks
python scripts/check_docs.py
```

---

*Games, gear & a little mischief. Play more. Plan less.*
