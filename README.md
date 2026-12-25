# ChizChat

**A peer-to-peer messenger.** Your messages and files travel directly from your device to the
other person's device whenever they can — your conversations are not kept on a ChizChat server.

Current version: **3.5.0** · Android · Windows · Linux

---

## Download

All files are on the [**latest release**](https://github.com/logicdreamhub/ChizChat/releases/latest) page.

| Platform | File | Size |
|---|---|---|
| **Android** | [Google Play](https://play.google.com/store/apps/details?id=com.sagitta.chizchat) (automatic updates), or [`ChizChat-3.5.0.apk`](https://github.com/logicdreamhub/ChizChat/releases/latest/download/ChizChat-3.5.0.apk) | 12 MB |
| **Windows** | [`ChizChat.Setup.3.5.0.exe`](https://github.com/logicdreamhub/ChizChat/releases/latest/download/ChizChat.Setup.3.5.0.exe) | 149 MB |
| **Linux (Debian/Ubuntu)** | [`chizchat_3.5.0_amd64.deb`](https://github.com/logicdreamhub/ChizChat/releases/latest/download/chizchat_3.5.0_amd64.deb) | 132 MB |

**Installing the APK:** download it on your phone, open it, and allow your browser or file manager
to install unknown apps when Android asks. Android 7.0 or newer. If you already have ChizChat from
Google Play, keep updating it there: Android won't install the APK over the Play version. To switch,
make a backup under **Me** first, uninstall, install the APK and restore. The APK doesn't update
itself, so download each new release from this page.

**Installing on Linux:**

```sh
sudo apt install ./chizchat_3.5.0_amd64.deb
```

---

## What it does

ChizChat gives you four ways to reach people, and you can use all of them at once:

| Mode | Needs internet? | Best for |
|---|---|---|
| **Friends** | Yes | Everyday chat with people anywhere |
| **Nearby** | **No** — two Android phones need no network at all; a laptop needs shared Wi-Fi | Chat and fast, large file transfers between people in the same place |
| **Rooms** | Yes | Quick, throwaway group chat — anyone with the room name can join |
| **Workspace** | **No** — office LAN | Colleagues and teams on the same office network |

Alongside messaging: voice and video calls, screen sharing, voice messages, photo/file/folder
transfer, read receipts, typing indicator, link previews, QR-code pairing, contact cards, animated
stickers, threads, and notes and checklists.

## New in 3.5.0

3.5.0 chats with older versions as before. Contact cards and the identity check need 3.5.0 on both
sides. In older versions, CC stickers appear as words.

> **Please make a new backup after updating** (**Settings → Backup & restore**). Backups made before
> 3.5.0 don't include your security key. If you restore one, your friends will be asked to confirm
> it's really you.

**Safer chats**
- Friends now **prove who they are** before a chat connects, so nobody else can use a friend's
  ChizChat ID. It happens by itself once both of you have 3.5.0.
- If a friend's security key changes, for example on a new phone, ChizChat asks you to check with
  them first.

**Adding friends**
- **Share contact**: send a friend's contact as a card, and the other person can add them with one
  tap. You can turn off sharing of your own contact under **Settings → Privacy**.
- **Scan a code** in Add Friend also reads invite QR codes, such as a shop's poster.

**CC, the ChizChat mascot**
- **12 animated stickers**, with or without words, in friend chats, threads and rooms.
- CC welcomes new users and celebrates new friends. Choose less movement or none under
  **Settings → Appearance → Show CC**.

**Calls**
- A **small call window** you can move, mute and hang up while you keep chatting, also for video
  calls.
- Turning on the camera no longer opens the microphone a second time, which could silence a call.

**Business bots**
- Companies can run their own ChizChat bot. If you are its owner, you can **read its chats and answer
  them yourself** in ChizChat, and see which customers need an answer.

**Also new**
- **Swipe from the left edge** of an open chat to go back.
- Waiting messages arrive sooner after a lost connection, and "delivered" now always means saved.
- The chat keeps following when a long reply arrives while it is still scrolling.
- Small screens: the catalog's price box, the ⋮ menu and the screen sharing buttons stay in view.

## Build your own bot

**[ChizChat Bot](https://github.com/logicdreamhub/ChizChat-Bot)** is an open-source bot server for
your business. *Customers scan a QR code and chat with it in ChizChat.*

- 💬 **Answers common questions** from a text file you write, for free, with a small model on your own
  computer.
- 🧩 **Runs your own commands**, written in any language, such as looking up an order.
- 🙋 **Your staff can step in** and answer from the ChizChat app.

You run it on your own computer or server. It's an early version, for one-to-one text chats. Start
with the [quick start](https://github.com/logicdreamhub/ChizChat-Bot#quick-start).

## Run your own Quiver server

**[Quiver](https://github.com/logicdreamhub/quiver)** is the open-source server behind offline
delivery. *The mailbox that can't read your mail.*

- 🏢 **Companies**: run it on the office network, so colleagues' messages arrive even when a laptop
  is shut, and nothing leaves the building.
- 💼 **Hosting providers**: offer offline delivery as a subscription, with access codes built in.
- 👨‍👩‍👧 **Communities and families**: a small VPS is all it takes.

It's one command with Docker, and there's a
[step-by-step VPS guide](https://github.com/logicdreamhub/quiver/blob/main/docs/deploy-vps.md).

## First run

There is no account, no password, and no phone number. You type the name friends should see and
tap **Get started**; ChizChat generates a **Peer ID** for your device (something like
`chizchat-a3f19c02d8b41e77`), which is your address on the network. You'll find it under
**Settings → About**.

Your identity lives on that device. Installing ChizChat on a second device creates a *different*
identity — your friends there will need to add you again.

## Privacy

- **Messages and files go device-to-device** whenever the two devices can reach each other, and
  they are encrypted in transit either way.
- **When a direct link isn't possible** (often on mobile data), the connection goes through a relay
  run by ChizChat. The relay passes encrypted traffic along; it can't read your messages, calls or
  files and doesn't store them.
- **A signalling service introduces two devices to each other** for internet chats: ChizChat's
  own relay at `quiver.conewer.com`. It carries connection metadata so two devices can find each
  other — not your messages or files.
- **Nearby and Workspace use no internet at all.** Traffic stays on your local network.
- **Offline delivery** uses ChizChat's own Quiver server by default, or one you choose, or none if
  you disconnect. Messages left there are end-to-end encrypted: the operator can't read them or see
  who sent them, and unread ones are deleted after 30 days.
- **Labels, notes, quick replies and your catalog stay on your device** (and in your backup).
  A business profile is shared only with your own contacts, device to device. Payment details go
  only to the chats you send them to.
- **Your history is local.** Uninstalling removes it. There is no account recovery — only a
  password-protected backup you made yourself brings it back.
- **Nothing is auto-accepted unless you turn it on.** Friend requests, calls and screen shares
  always require you to say yes; file transfers do too, unless you enable auto-accept for a contact.

Known limitations are documented honestly in the [user guide](USER_GUIDE.md#19-known-limitations).

---

## Documentation

The full **[User Guide](USER_GUIDE.md)** covers every feature, all four connection modes,
permissions, and troubleshooting.

## Issues

Report a problem via [GitHub Issues](https://github.com/logicdreamhub/ChizChat/issues).

---

*Developed by Sagitta Technologies.*
