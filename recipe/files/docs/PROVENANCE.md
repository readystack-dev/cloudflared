# Provenance — cloudflared (`2026.12.0-CE-ubuntu24.04-r1`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/cloudflare/cloudflared
- Revision built: `2026.12.0` (commit `735442ba3f83806cb7e9c350d94b1b3904de1638`)
- Source tree: `030696982e368080b4b68bcefec56e6c018660bce707b098536478a3ad0fec99` over 495 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796311379` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/cloudflared:2026.12.0-CE-ubuntu24.04-r1` — index digest `sha256:68c5538a723898b6dc9710896515c3eabea304b8d636b02572b6362dc649f302` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:3e79f489ee874cd67f1223c89954e6d70775ffec0eb1ebb4e8b8efb2d8e46a83` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/cloudflared:2026.12.0-CE-ubuntu24.04-r1`

## Pinned inputs, and why

- 26 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 4, pins in the kit's dockerfiles 8, readystack's build engine 5, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-cloudflared-2026.12.0-CE-ubuntu24.04-r1.trail.json`, published beside this archive and signed with the release key (`ReadyStack-cloudflared-2026.12.0-CE-ubuntu24.04-r1.trail.json.sigstore`), and readable at https://readystack.dev/products/cloudflared/trail/2026.12.0-CE-ubuntu24.04-r1.

