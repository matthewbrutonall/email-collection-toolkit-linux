<!-- Copyright (C) 2026 Simson L. Garfinkel. All Rights Reserved. -->

![Email from old computers, drives, floppy disks and mail servers flowing into one verified archive](linux-app/assets/hero.png)

# Email Collection Toolkit – Linux App

> **This is the unofficial Linux edition** of Simson L. Garfinkel's
> [Email Collection Toolkit](https://github.com/simsong/email-collection-toolkit).
> All credit for the toolkit goes to him. This fork adds what is needed to run it on
> Linux: keyring support for IMAP downloads, a Linux desktop launcher and display fixes,
> plus an agent skill. Details of each change are in **[LINUX.md](LINUX.md)**.

## Set it up with your AI agent

Copy and paste this into an agent that can work on your computer:

```text
Install the Linux edition of Email Collection Toolkit from https://github.com/matthewbrutonall/email-collection-toolkit-linux on my computer, following its LINUX.md. Check that uv and Python 3.12 or later are available, clone the repository, create a .venv and install it editable with the Qt extra (uv pip install -e . 'pywebview[qt]'), and verify that .venv/bin/ect --version works. Tell me how to create an archive, import mail and open the desktop app with linux-app/ect-linux. Do not import, download or open any of my email yet.
```

Email Collection Toolkit gathers email from old computers, backup drives, and
mail accounts into one archive that you can search today and still read decades
from now. It never changes the mail it reads. Messages are kept in standard MBOX
files inside a [BagIt](https://www.rfc-editor.org/rfc/rfc8493) /
[Mailbag](https://archives.albany.edu/mailbag/spec/) package, with SHA-256
checksums to detect damage and a record of where every message was found.

**Status: alpha.** It is safe to test with your email, and the archive format is
stable. Usability and performance are still being improved, so it is not yet
ready for production use. The Linux edition is newer and less tested than the
macOS and Windows apps it is based on. Feedback is welcome.

## What it reads

- MBOX files, including Google Takeout exports
- Maildir folders and `.eml` files
- Apple Mail messages (copied from a Mac)
- Outlook `.pst` and `.ost` files
- Emacs RMAIL (Babyl) files
- IMAP accounts, including Gmail, read-only

## Desktop application

On Linux the desktop app runs from a checkout of this repository. The
`linux-app/ect-linux` launcher opens it in a Qt window. There is no installer
yet. Updates come with `git pull`, and virus scanning uses your system's ClamAV.

The toolkit imports email from local files and downloads email from IMAP servers
without changing the source mail. Messages are stored in MBOX files, typically
two per year: one for messages sent by the archive owner and one for messages
received. Large collections roll over into additional numbered files.

## Goals

Email Collection Toolkit is preservation infrastructure for personal and research email
collections, not a mail client or a compliance appliance. Its goals are to:

* collect email from backup drives and active mail accounts into one long-term,
  deduplicated Mailbag archive whose standard MBOX and checksum files can be
  inspected with ordinary tools;
* provide one local search interface across decades of mail, regardless of the
  programs and providers that originally stored it;
* support creating redacted copies for confidentiality, donor, privacy, and
  public-release needs without modifying the original archived messages;
* maintain structured, rebuildable metadata for reproducible research reports
  about correspondents, timelines, threads, attachments, and where each message
  came from; and
* import mail from several programs, backup formats, or accounts into the same
  archive: Outlook `.pst`/`.ost`, Eudora, working IMAP client caches, MBOX, EML,
  Maildir, Apple Mail, Gmail exports, and read-only IMAP accounts.

“Plain-text archive” describes the standard, inspectable RFC 5322/MBOX
container. Binary attachments remain MIME-encoded so their original bytes are
preserved. Redaction and analysis outputs are derived products: they must be
recreatable and must never silently replace or rewrite canonical mail.

## Current status

Available now:

- Local import from MBOX, Emacs RMAIL Babyl, EML, Maildir, and complete Apple Mail
  `.emlx` messages.
- Outlook PST import through the Rust reader, which you build once with `cargo`.
  OST import through the separate converter has not been tested on Linux yet.
  These readers report partial extraction and reconstruction limits; see
  [PST/OST reader limits](doc/PST_IMPORTER.md).
- Read-only IMAP downloads through the command line, with the password kept in
  your desktop keyring (GNOME Keyring or KWallet), including Gmail accounts that
  support password-based IMAP access.
- Local search and message viewing, duplicate detection, source provenance,
  integrity verification, and interrupted-import recovery.
- Antivirus scanning with your system's ClamAV, and online virus-definition updates.

Still unfinished or planned:

- Eudora-specific and general working IMAP-cache adapters, direct Gmail API/OAuth
  acquisition, and Microsoft 365 OAuth acquisition.
- A desktop account-setup interface and scheduled IMAP downloads.
- On Linux: dragging files into the window, native menus, and an installable
  package (AppImage or `.deb`).
- PDF/Office attachment text extraction, redacted derivatives, richer research
  reports, and archive sorting/repacking.

You do not need to read a manual to get started — see [Quick start](#quick-start)
below. For detailed format notes, troubleshooting, and archive care, see the
[user manual](doc/USER_MANUAL.md) and the [documentation guide](doc/README.md).
Name-matching experiments live in [`research/name-matcher`](research/name-matcher),
with their [research notebook](doc/research/name-matcher/README.md).

## Quick start

Install it as described under [Install](#install), then:

```sh
.venv/bin/ect-create ~/mail.mailarchive --owner you@example.org
.venv/bin/ect-import --archive ~/mail.mailarchive /path/to/exported-mail
.venv/bin/ect-search --archive ~/mail.mailarchive budget
.venv/bin/ect verify ~/mail.mailarchive
linux-app/ect-linux ~/mail.mailarchive        # open the desktop app
```

To download from an IMAP account instead, run
`.venv/bin/ect import --archive ~/mail.mailarchive --imap` and answer the
questions. The password is saved in your keyring, never in the archive.
Your original files and mailboxes are never modified.

Text search inside PDF and Office attachments, Gmail and Microsoft 365 sign-in
without an app password, and redacted copies are planned.

## Install

Tested on Ubuntu 24.04. You need [uv](https://docs.astral.sh/uv/getting-started/installation/)
and Python 3.12 or later.

```sh
git clone https://github.com/matthewbrutonall/email-collection-toolkit-linux.git
cd email-collection-toolkit-linux
uv venv -p 3.12 .venv
uv pip install -p .venv/bin/python -e . 'pywebview[qt]'
.venv/bin/ect --version
```

Install it editable (`-e`): the desktop app loads its screens from the
checkout's `gui/` folder.

Optional:

- **Virus scanning:** `sudo apt install clamav`, then run
  `.venv/bin/ect update-definitions` once. Until then, add `--no-scan` to imports.
- **Outlook PST files:** build the reader with `cargo build --release -p mct-importer`
  and point the archive at it; see [LINUX.md](LINUX.md#install-ubuntu-2404-tested).

## Documentation

- [LINUX.md](LINUX.md): what this edition changes, Linux setup and test results.
- [User Manual](https://simsong.github.io/email-collection-toolkit/manual/):
  importing, searching, archive care, the command line, and troubleshooting.
  It is written for the macOS and Windows apps, but the archive, the
  command line and most of the desktop app work the same way on Linux.
- [Command-line reference](doc/CLI_REFERENCE.md): every command and option.
- [Release notes](doc/RELEASE_NOTES.md): what changed in each version.
- [Developing](doc/DEVELOPING.md) and [Releasing](doc/RELEASING.md): building,
  testing, and publishing. The [documentation index](doc/README.md) covers how
  the archive works inside.

## Community

- **[ect-announce](https://groups.google.com/g/ect-announce)**: low-traffic
  announcements of new releases and changes that need an archive rebuild. Please join.
- **[ect-discuss](https://groups.google.com/g/ect-discuss)**: questions and
  discussion among users. Don't paste real email contents into posts.

No Google account? Email `ect-announce+subscribe@googlegroups.com` or
`ect-discuss+subscribe@googlegroups.com` and reply to the confirmation.

Report problems that only happen on Linux in
[this fork's issue tracker](https://github.com/matthewbrutonall/email-collection-toolkit-linux/issues).
Report everything else in the
[upstream issue tracker](https://github.com/simsong/email-collection-toolkit/issues), not on
the lists, and suggest features in the upstream
[Community Forum](https://github.com/simsong/email-collection-toolkit/discussions).

## Copyright and licenses

Email Collection Toolkit is distributed under the [GNU GPL version 2 only](LICENSE).
Additional licenses are available from the copyright holder, Simson L. Garfinkel.
The Linux additions in this fork are by Matthew Bruton-All and are released under
the same licence.

Original project material is covered by [COPYRIGHT](COPYRIGHT). Vendored and
separately licensed components are identified in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). [doc/LICENSING.md](doc/LICENSING.md)
explains the licensing choices, lists every bundled component, and gives the
license of each shipped package.
