# Simple Script for Exporting iMessage History into Telegram

Two Python scripts that export an iMessage 1:1 conversation from macOS and import it into a Telegram 1:1 chat (preserving message text and timestamps, and optionally uploading attachments).

This exists because some long-running iMessage threads are worth keeping as you move ongoing conversation to Telegram.

## What this does

- Reads your local iMessage database on macOS
- Exports a single conversation to a `.zip` bundle (messages + optional attachments)
- Imports that `.zip` into Telegram using the Telegram API (Telethon)
- Messages appear in chronological order and are marked as imported in Telegram

## What this does not do

- Group chats or channels (Telegram restrictions vary and imports often fail)
- Magic recovery of permanently deleted iMessage attachments
- iOS-only workflows (Telegram’s iOS import UI is unreliable for third-party zip bundles)

## Requirements

- A Mac with Messages enabled and iMessage history present locally
- Python 3 (check with `python3 --version`)
- Telegram account (desktop app or mobile is fine)
- This repo’s files saved somewhere convenient (examples assume `~/Desktop`):
  - `imessage_to_telegram.py`
  - `telegram_import.py`

## Security and privacy notes

- You will grant Terminal Full Disk Access so the export script can read your Messages database.
- `telegram_import.py` requires a Telegram `api_id` and `api_hash`. Treat these like credentials.
- Telethon will create a local session file (for example `telegram_session.session`). Do not commit it.

---

# One-time setup

## A) Grant Terminal Full Disk Access (macOS)

Terminal needs permission to read the iMessage database.

1. Open **System Settings**
2. Go to **Privacy & Security** → **Full Disk Access**
3. Click **+** and add **Terminal**
4. Ensure the toggle is ON
5. Quit Terminal completely (right-click Dock icon → Quit), then reopen it

## B) Install dependencies

```bash
pip3 install telethon
