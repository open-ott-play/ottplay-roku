# Changelog

All notable changes to the OTTPlay Roku client are recorded here. This file is the
release body: the release pipeline publishes the section for the released base
version, so a version's section must be written before its first candidate.

## [0.2.3] - Unreleased

### Changed

- No commit has merged since `v0.2.2` was published.

### Upgrade

TODO(release-owner)

### Security

TODO(release-owner)

## [0.2.2] - 2026-12-20

### Changed

- Releases are cut through the estate's channel pipeline (`beta` → `rc` →
  `stable`) instead of a hand-pushed tag. `package.json` and `app/manifest` are
  version fields the pipeline owns: `version`, `rokuBuild`, `major_version`,
  `minor_version` and `build_version`. `rokuBuild` is the candidate's allocated
  build number, so it increases for every published candidate rather than only
  within one major/minor series.
- The divergent release rules are gone with the tag-triggered workflow: a tag no
  longer has to equal the committed version, and no committed counter has to
  increase within a series. A candidate's identity comes from a frozen plan that
  is applied before packaging and recorded in the release manifest.

### Upgrade

Nothing to do for an installed app. The sideload ZIP keeps its name, contents and
layout; `versionCode` is not a Roku concept, and `app/manifest` still carries three
integers. Install the ZIP from the release exactly as before. A stable release
promotes the tested release-candidate bytes, so the `stable` asset set is the same
bytes as its `rc` tag.

### Security

The pipeline publishes only an asset set staged by the repository's own
`stage_release_assets.py`, from a checkout whose declared version fields match the
frozen plan, and only after the compiled, tested and checksum-verified package has
been rebuilt for that attempt. The sideload ZIP is still unsigned BrightScript and
SceneGraph for developer installation: it is not a signed `.pkg`, and playback on
physical hardware remains a separate device check. Roku's package signing and
Developer Dashboard publication stay explicit operator steps.
