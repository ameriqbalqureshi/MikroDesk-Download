# MikroDesk

A small desktop assistant for Windows and Mac: calculator, notes, tasks, diary, contacts, favorites, calendar and workspaces, one keyboard shortcut away.

### [Download MikroDesk](https://github.com/ameriqbalqureshi/MikroDesk-Download/releases/latest)

Free to use, at home and at work. Please share the link to this page, not the files.

<img src="screenshot.png" width="330" alt="The MikroDesk window with a command box and a list of its tools">

## Which file do I need?

| Your computer | File |
|---|---|
| Windows 10 (version 1809 or newer) or 11, 64-bit | `MikroDesk-Setup-…exe` |
| Mac with an M chip | `MikroDesk-…-AppleSilicon.dmg` |
| Mac with an Intel processor | `MikroDesk-…-Intel.dmg` |

On a Mac, **Apple menu > About This Mac** shows which one you have. macOS 15 or newer is recommended. Nothing else needs to be installed.

## Install on Windows

1. Run the downloaded file. It does not need administrator rights.
2. Windows may warn about an unknown publisher, because MikroDesk is not signed yet. Choose **More info**, then **Run anyway**.

Press **Ctrl+Alt+Space** to open and hide MikroDesk, or click its icon near the clock.

## Install on a Mac

1. Open the `.dmg` file and drag MikroDesk to **Applications**.
2. Open MikroDesk from Applications. macOS blocks it the first time, because it is not registered with Apple yet.
3. Open **System Settings > Privacy & Security**, scroll down, click **Open Anyway** next to MikroDesk, and confirm. This is needed only once.

Press **Option+Space** to open and hide MikroDesk, or use its icon in the menu bar. It has no icon in the Dock.

The Mac version is new and has had little use so far. Please report what does not work.

## Your data

- Notes, tasks and everything else you enter stay on your computer. MikroDesk needs no account and sends no usage data.
- It goes online only when you ask for it: to download exchange rates (from [Exchange Rate API](https://www.exchangerate-api.com)), or to show your unread
  Gmail if you connect an account.
- The diary and your other entries are not encrypted; only the password of a connected Gmail account is. Anyone who can use your computer account can read them.

## Update

There are no automatic updates. Download the newer version from this page and install it over the old one; your data is kept. On a Mac, quit MikroDesk first.

## Uninstall

- **Windows:** Settings > Apps. Your data stays in `%LOCALAPPDATA%\MikroDesk`; delete that folder to remove it.
- **Mac:** disconnect Gmail and turn off starting at sign-in in MikroDesk's settings, quit it, and move it to the Trash. Your data stays in `~/Library/Application Support/MikroDesk`.

## Questions and problems

Open an [issue](https://github.com/ameriqbalqureshi/MikroDesk-Download/issues) and say which computer and which MikroDesk version you have. Issues are public, so leave out private information.

MikroDesk includes software by others; see [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
