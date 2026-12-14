---
name: email-collection-toolkit
description: Collect, preserve, search and verify email collections with the Email Collection Toolkit (`ect` CLI). Use when an archivist or records manager needs to accession a mailbox or email backup (MBOX, Google Takeout, Maildir, EML, Apple Mail, Emacs RMAIL, Outlook PST/OST, or a read-only IMAP account) into a verifiable BagIt/Mailbag archive, search an existing `.mailarchive`, check its fixity, or report on correspondents and date ranges.
---

# Email Collection Toolkit

`ect` builds a **preservation archive** from email. It never modifies the source.
Messages are kept byte-for-byte in MBOX files (`data/mbox/{YEAR}-Sent1.mbox` and
`{YEAR}-Archive1.mbox`) inside a BagIt 1.0 bag that follows the Mailbag 1.0 profile.
Each message has SHA-256 fixity at three levels (h1 per MBOX file, h2 per exact message,
h3 per "semantic" message), and every place a message was found is recorded. The
SQLite databases (search, catalogue, identities) can always be rebuilt from the MBOX files.

## Ground rules

1. **Read-only on sources.** Never open, move, rename or "clean up" source files or mailboxes.
   Never edit anything under `data/`, `integrity/`, the manifests or `mailbag.csv` by hand.
2. **One writer at a time.** `ect` locks the archive while writing. If it reports
   "archive is busy", wait; never delete `status/archive-write.lock`.
3. **Keep archives on local disks**, not network shares: file locking there is unreliable.
4. **Passwords:** never put an IMAP password in a command, environment variable or file.
   Setup prompts for it and saves it in the system keyring. A human must type it.
5. **Private content:** do not paste message contents into chat, issues or web services
   unless the user asks for that specific message.
6. After every import, run `ect verify` and report the result exactly.

## Commands

The command is `ect`, or `.venv/bin/ect` inside a checkout of this repository.

| Task | Command |
|---|---|
| New archive | `ect-create PATH.mailarchive --owner me@example.org` (repeat `--owner` for each of the owner's addresses) |
| Import files/folders | `ect-import --archive A PATH…` (searches subfolders; rerun to resume; duplicates are skipped) |
| Import without ClamAV | add `--no-scan` (the archive records that the mail was not scanned) |
| Process content later | add `--defer-content`, later `ect process --archive A --phase content` |
| IMAP first setup | `ect import --archive A --imap` (interactive: server, port, TLS, user, hidden password) |
| IMAP later runs | `ect import --archive A --imap [--source ID]` |
| Check IMAP password | `ect imap --archive A --check-credentials` |
| Search | `ect-search --archive A 'to:alice@example.org subject:"budget" after:2020-01-01'` |
| Show message N | `ect-search --archive A N` · `--headers N` · `--mime N` |
| Count / list everything | `ect-search --archive A --limit 0` |
| Verify fixity | `ect verify A` (or `python3 A/verify_mail_archive.py`, which needs only Python) |
| Report | `ect report --archive A --year 2024 --top 10` |
| People / organisations | `ect identities --archive A addresses` · `organizations` · `ect human-contacts --archive A --format tsv` |
| Rebuild databases | `ect rebuild --archive A` (keeps the previous databases as `.old`) |
| Desktop app | `ect gui --archive A` |

Exit codes for IMAP: `130` = user stopped it (progress saved); `75` = connection lost or rate limited
(rerun later).

## PST / OST

- PST uses the Rust `pst-importer`. On Linux build it once (`cargo build --release -p mct-importer`
  at the repository root), then set it in the archive's `config.yaml`:
  ```yaml
  plugins:
    pst:
      executable: /full/path/to/repo/target/release/pst-importer
  ```
- Message bodies rebuilt from a PST are **reconstructed** MIME, not the original wire bytes.
  Say so when reporting.
- "PST extraction incomplete (exit 1)" means some items could not be read. The readable
  messages are still archived, and the failures are logged. Report the counts; do not
  describe the import as complete.
- OST support is best effort, through the separate GPL-3.0 converter in `converters/pff`.

## Workflow for an accession

1. Record what was received (media, file names, sizes) before touching anything. Hash the
   source files if no checksum manifest exists.
2. `ect-create` with every address the creator used as `--owner`, so sent and received mail are filed correctly.
3. `ect-import` each source. Note the counts reported for each source.
4. `ect verify`. Then `ect report` for date range and top correspondents.
5. Write an accession note: sources, counts, duplicates skipped, failures, scan status,
   verify result, and the ECT version (`ect --version`).

## Known limits (version 1.0.0a124)

- No Gmail or Microsoft 365 OAuth: use an app password, Google Takeout or a PST export.
- No text search inside PDF or Office attachments yet.
- No redaction or public-access copies: use ePADD for appraisal, restrictions and access.
- IMAP converts CRLF to LF before hashing and records the original wire hash separately.
