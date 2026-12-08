# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.4] - 2026-12-08

### Changed

- Cover: the official logo of eQ-3 (with its trademark notice)

## [0.1.3] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.2] - 2026-10-26

### Changed

- Integration SDK 0.16 (no change for the devices).

## [0.1.1] - 2026-10-26

### Added

- First version, never tested with a real Cube: the eQ-3 MAX! Cube through
  its local TCP port 62910 (one connection, kept open or opened per read),
  ported from the Bouni/max-cube-protocol description and python-maxcube-api.
- Radiator thermostats: temperature (when the Cube gives one), setpoint,
  mode (auto / heating / off), MAX! mode as text, heating state, valve
  opening, battery low, radio link error. Wall thermostats: temperature,
  setpoint, modes, battery, link. Window contacts: open / closed, battery,
  link. The Cube: radio duty cycle and free command slots.
- Commands, to the room as the MAX! software does: the setpoint (5-30 °C by
  half degrees within the bounds of the room) behind `allow_setpoint`, auto
  and heating behind `allow_mode` (both off by default), decided on valid
  live values asked to the Cube just before, 3.5 s budget, answer at 4.3 s at
  most; refused on a radio budget of 90 % or more.
- Off (manual 4.5 °C) without any option: ahead of the other commands,
  tried again on a new connection within its budget (one client slot on the
  Cube), kept and sent by the next read when the budget is not enough, sent
  again up to 3 times when the thermostat does not apply it.
- Commands checked on the reads 5 s, 30 s, 1 min and 2 min after them; only
  valid values shown; one unreadable message of a device leaves the others
  read.
- The Cube read every minute, never sooner (a restart included: the time of
  the last read kept in `/data`); pushes of the Cube published at once;
  retries 1 to 10 min; bounded lines, greeting and metadata; a
  configuration Gladys cannot give asked again without end.
- Button "Test the connection".

[Unreleased]: https://github.com/LM1LC3N7/gladys-maxcube/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/LM1LC3N7/gladys-maxcube/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-maxcube/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-maxcube/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-maxcube/releases/tag/v0.1.1
