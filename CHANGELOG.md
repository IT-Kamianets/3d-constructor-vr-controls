# Changelog

All notable changes to this package are documented in this file. Since 0.1.0 the entries are written by
[Changesets](https://github.com/changesets/changesets) when the release pull request is merged; do not edit
the new sections by hand. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and
the package adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 0.1.0

### Added

- Initial Unity package structure (`Runtime`, `Editor`, `Tests` assemblies).
- `VRControls`: XR controllers → `CharacterCommand` (head-relative walking, room-scale following, jump, sprint and crouch toggles, real crouching).
- `HandAim`: the dominant hand's aim ray as an `IAimSource`.
