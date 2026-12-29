# Changelog

All notable changes to EasyDecoy are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.5] — 2026-12-29

### Changed

- The packages give <https://easydecoy.easysys.io> as their homepage, rather
  than the GitHub repository.
- The sign-in and first-run pages no longer put the cursor in a field by
  themselves, which can make a screen reader skip the top of the page.

### Fixed

- The dashboard's three "Top" tables have column headers for screen readers.
- The GUI's own certificate files are read without blocking other work.

### Security

- The release workflow pins every action to a full commit, and only the job
  that publishes the release can write to the repository.

## [0.2.4] — 2026-12-26

### Security

- Updated `p521` to 0.14.1 (RUSTSEC-2026-0662) and `ecdsa` to 0.17.1; the
  versions they replace were both yanked. The flaw can leak a P-521 private
  key used to sign; the SSH decoy signs only with its Ed25519 host key, and P-521 keys
  offered by clients are fingerprinted and refused, never used to sign. No key
  needs replacing.
- Updated `russh`, the SSH decoy's protocol library, to 0.67, which no longer
  depends on `chrono` (unmaintained, RUSTSEC-2026-0543). `cargo audit` reports
  nothing. The decoy keeps its host key and records the same events; it no
  longer offers the Diffie-Hellman groups 15 to 18, which are costly to
  compute for a client that hasn't logged in.

## [0.2.3] — 2026-12-09

### Security

- Updated `serde_json` to 1.0.157 (RUSTSEC-2026-0649, RUSTSEC-2026-0650,
  RUSTSEC-2026-0659). EasyDecoy only parses JSON it wrote itself, where a
  client's input is never more than an escaped string value, and never uses
  `RawValue` or maps with `bool` keys. Also updated `serde` to 1.0.230 and
  `pin-project-lite` to 0.2.19, whose earlier versions were yanked.

## [0.2.2] — 2026-12-01

### Security

- Updated `cookie` to 0.18.3 (RUSTSEC-2026-0594), `curve25519-dalek` to 5.1.0
  (RUSTSEC-2026-0620) and `url` to 2.5.9 (RUSTSEC-2026-0592). EasyDecoy
  doesn't use the affected `cookie` and `url` functions, and its packages
  aren't built with the affected AVX-512 code.

## [0.2.1] — 2026-11-18

### Added

- SSH decoy: an OpenSSH-style server, with a real key exchange and an Ed25519
  host key of its own, that refuses every password and every public key and
  disconnects after six tries. Each password is recorded with the username
  and its length, each key with its type and SHA-256 fingerprint, and the
  client's version line as a `handshake` event. The version it announces is
  set in the GUI. The packaged service sets it up on port 22 but leaves it
  off, since 22 is normally the host's own sshd; the docs say how to move
  sshd first.

### Changed

- The packaged service starts after sshd, so sshd always gets port 22 first
  at boot.
- The Decoys page shows its four cards two to a row.
- The install instructions use the signed EasySYS package repository
  (`repo.easysys.io/easydecoy`), so upgrades come through apt, dnf or zypper.
  A package from the GitHub release can still be installed by hand.

### Fixed

- An upgrade from 0.1.0 under the packaged service set the new FTP decoy up
  on 2121, the port for running from source, rather than 21. It now gets 21,
  still off.

### Upgrading from 0.2.0

On its first start under the packaged service, 0.2.1 sets the SSH decoy up on
port 22, off; nothing else changes. Move the host's sshd before turning it on.

## [0.2.0] — 2026-11-18

### Added

- FTP decoy: a vsftpd-style server that refuses every login, anonymous
  included, and closes after three. Login attempts are recorded with the
  username and password length; other commands sent without a login (`SITE`,
  `RETR`, `PORT`, ...) are recorded as `command` events. On port 21 under the
  packaged service; an upgrade from 0.1.0 leaves it off.
- Management GUI over HTTPS: a dashboard (events, login attempts, sources, a
  timeline, the top sources, usernames and paths), a filterable event list
  with JSON-lines export, and pages for the decoys, limits, retention, syslog
  and the account. It listens on `127.0.0.1:9443` by default, to be reached
  through an SSH tunnel.
- A SQLite database for settings, events, accounts and the audit trail.
  Events are kept for 90 days by default.
- Settings take effect as they are saved: a decoy restarts alone when its
  settings change, and syslog and the events file switch over without a
  restart.
- A decoy that can't bind its port is shown as not running, with the reason,
  and retried every 30 seconds, instead of stopping EasyDecoy.
- First-run setup of the administrator, bcrypt passwords, 12-hour sessions,
  CSRF tokens, a lockout after 5 failed sign-ins, and an audit log of every
  sign-in and change.
- A self-signed certificate for the GUI, made on the first start, or your own
  through `gui_cert` and `gui_key`.
- A warning on every page while the GUI listens on all addresses or on a
  decoy's address, and no decoy may take the GUI's port.

### Changed

- The config file now holds only `log_level`, `db_path`, `gui_bind`,
  `gui_cert` and `gui_key`. Everything else is set in the GUI.
- Events go to the database. The events file is optional, and an empty path
  now means no file; `-` means stdout.
- Event times are always written to the microsecond.
- `chrono` (unmaintained, RUSTSEC-2026-0543) is replaced by `time`, and the
  database layer is sqlx 0.9 with SQLite from libsqlite3-sys 0.40
  (RUSTSEC-2026-0459). `cargo audit` reports nothing.

### Upgrading from 0.1.0

The package keeps `/etc/easydecoy/easydecoy.toml`. On the first start of
0.2.0, its decoy, limit, syslog and events-file settings are imported into the
database, so the decoys keep their ports and names and events still reach
`/var/log/easydecoy/events.jsonl`. After that they are changed in the GUI; the
old keys in the file are ignored, and the log says so until they are removed.

## [0.1.0] — 2026-11-07

### Added

- Telnet decoy: an Ubuntu-style login prompt that refuses every login.
- HTTP decoy: a web admin sign-in page that refuses every sign-in, with a 404
  for any other path.
- Every connection, request and login attempt recorded as a JSON line, to
  stdout or an events file. Login attempts keep the username and the
  password's length, never the password.
- Events sent to a syslog collector (such as EasyLog) as well, over UDP or
  TCP, in RFC 5424 or RFC 3164. Login attempts go at severity warning.
- Limits on concurrent sessions, idle time and session length.
- `.deb` and `.rpm` packages for x86_64 and arm64, with a hardened systemd unit
  that runs EasyDecoy as its own unprivileged account.
- Documentation site at [easydecoy.easysys.io](https://easydecoy.easysys.io).
