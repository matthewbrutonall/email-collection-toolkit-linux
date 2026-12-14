# Email Collection Toolkit – Linux App

**An unofficial Linux edition** of [Email Collection Toolkit](https://github.com/simsong/email-collection-toolkit)
by Simson L. Garfinkel. All credit for the toolkit itself goes to him. This fork only adds what is
needed to run it well on Linux, plus an agent skill. Upstream builds desktop apps for macOS and
Windows only.

Please report Linux-specific problems here, and everything else
[upstream](https://github.com/simsong/email-collection-toolkit/issues).

## What this fork adds

| Change | Where | Why |
|---|---|---|
| IMAP passwords in the Linux Secret Service (GNOME Keyring / KWallet) | `src/mailarchiver/imap_credentials.py` | Upstream refuses to store IMAP credentials on anything but macOS/Windows. Linux reads take turns and retry, because GNOME Keyring can return a bogus collection path when several requests arrive at once. |
| Transparent result-list table layer | `gui/style.css` | In dark mode under Qt WebEngine, the message list was white text on white. |
| Desktop launcher | `linux-app/ect-linux` | Runs the desktop app with the Qt backend and GPU drawing turned off (fixes a black window on AMD graphics). |
| Agent skill | `skill/email-collection-toolkit/SKILL.md` | Lets an AI agent (Claude Code, Codex, …) drive the `ect` command line safely for accessioning, searching and verifying email. |
| Web app | `web-app/` (planned) | A browser front end. |

The two code fixes are kept as small, separate commits so they can be offered upstream.

## Install (Ubuntu 24.04 tested)

```sh
git clone https://github.com/matthewbrutonall/email-collection-toolkit-linux.git
cd email-collection-toolkit-linux
uv venv -p 3.12 .venv
uv pip install -p .venv/bin/python -e . 'pywebview[qt]'
```

`-e` (editable) matters: the desktop app loads its HTML/JS from `gui/` in the checkout.

Optional extras:

```sh
cargo build --release -p mct-importer    # Outlook PST reader -> target/release/pst-importer
sudo apt install clamav                   # virus scanning; then: .venv/bin/ect update-definitions
```

For PST import, point the archive at the reader in the archive's `config.yaml`:

```yaml
plugins:
  pst:
    executable: /full/path/to/email-collection-toolkit-linux/target/release/pst-importer
```

## Use

```sh
.venv/bin/ect-create ~/mail.mailarchive --owner you@example.org
.venv/bin/ect-import --archive ~/mail.mailarchive --no-scan /path/to/Takeout/Mail   # local files
.venv/bin/ect import --archive ~/mail.mailarchive --imap --no-scan                 # IMAP (prompts once)
.venv/bin/ect verify ~/mail.mailarchive
linux-app/ect-linux ~/mail.mailarchive                                              # desktop app
```

Drop `--no-scan` once ClamAV is installed. Type the IMAP setup answers by hand. The password is
hidden and saved in your keyring, never in the archive.

## Tested on Linux (2026-12-14, Ubuntu 24.04, Python 3.12)

- MBOX import, search, `ect verify`, the standalone `verify_mail_archive.py`, `ect rebuild`: pass
- PST reader build and import (upstream's test PST): pass, with the expected "incomplete" result for its deliberately broken items
- IMAP: `tests/test_imap.py` 157/157 (downloads from a local test IMAP server)
- Desktop app with the Qt backend: search, message list and reading pane work

Not yet done on Linux: drag-and-drop into the app, native menus, packaging (AppImage/.deb), OST converter test.

## Keeping up with upstream

```sh
git fetch upstream
git merge upstream/main
```

## Licence

GPL-2.0-only, as upstream (`LICENSE`, `COPYRIGHT`, `THIRD_PARTY_NOTICES.md`). The OST converter in
`converters/pff` is GPL-3.0. Upstream copyright notices are kept unchanged. This fork's additions are
released under the same licence.
