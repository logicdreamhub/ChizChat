# ChizChat — User Guide

**Version 3.5.0** · Android · Windows · Linux

---

## Contents

1. [What ChizChat is](#1-what-chizchat-is)
2. [Getting started](#2-getting-started)
3. [Finding your way around](#3-finding-your-way-around)
4. [Settings and your profile](#4-settings-and-your-profile)
5. [Friends — chatting over the internet](#5-friends--chatting-over-the-internet)
6. [Sending messages](#6-sending-messages)
7. [Read receipts — what the ticks mean](#7-read-receipts--what-the-ticks-mean)
8. [Photos, files and folders](#8-photos-files-and-folders)
9. [Voice and video calls](#9-voice-and-video-calls)
10. [Screen sharing](#10-screen-sharing)
11. [Nearby — offline, no network needed](#11-nearby--offline-no-network-needed)
12. [Rooms — group chat](#12-rooms--group-chat)
13. [Workspace — workmates and teams on the office LAN](#13-workspace--workmates-and-teams-on-the-office-lan)
14. [When someone is offline](#14-when-someone-is-offline)
15. [Notifications](#15-notifications)
16. [Permissions ChizChat asks for](#16-permissions-chizchat-asks-for)
17. [Troubleshooting](#17-troubleshooting)
18. [Privacy and how your data travels](#18-privacy-and-how-your-data-travels)
19. [Known limitations](#19-known-limitations)

---

## 1. What ChizChat is

ChizChat is a **peer-to-peer messenger**. Your messages and files travel **directly from your
device to the other person's device** whenever they can. Your conversations are not kept on a
ChizChat server.

That one fact explains almost everything about how the app behaves:

- **Your chat history lives on your device and theirs**, not on a server.
- **A message to someone who is offline waits for them sealed**, so only they can open it, on
  their offline-delivery server (ChizChat's own, unless they changed it). If they've turned that
  off, it stays on your phone until they're reachable. See [When someone is offline](#14-when-someone-is-offline).
- **Deleting the app deletes your history.** There is no account to log back into — only a
  [backup](#backup--restore) you made yourself brings it back.

ChizChat gives you four ways to reach people, and you can use all of them at once:

| Mode | Needs internet? | Best for |
|---|---|---|
| **Friends** | Yes | Everyday chat with people anywhere |
| **Nearby** | **No** — two Android phones need no network at all; a laptop needs shared Wi-Fi | Chat and fast, large file transfers between people in the same place |
| **Rooms** | Yes | Quick, throwaway group chat — anyone with the room name can join |
| **Workspace** | **No** — office LAN | Colleagues and teams on the same office network |

---

## 2. Getting started

### Installing

- **Android** — install from [Google Play](https://play.google.com/store/apps/details?id=com.sagitta.chizchat),
  or download the APK from the [latest release](https://github.com/logicdreamhub/ChizChat/releases/latest)
  and sideload it.
- **Windows** — run the installer (`.exe`).
- **Linux** — run the `AppImage`, or install the `.deb` package.

### First run

On first launch **CC**, the ChizChat mascot, says hello on the **setup screen**:

1. Under **What should friends call you?**, type a name. This is what other people see — it is
   not a username, there is no password, and no phone number.
2. Tap **Get started**.

That's it. ChizChat generates a **Peer ID** for your device (something like
`chizchat-a3f19c02d8b41e77`). This ID is your address on the network. You can see and copy it any
time under **Settings → About**.

Under your name at the top you'll see whether you're **Online**, **Connecting…** or **Offline**.
While you're offline, messages you write wait and go out when you're back.

> **Keep in mind:** your identity lives on this device. Installing ChizChat on a second device
> creates a *different* identity — your friends there will need to add you again.

---

## 3. Finding your way around

### Personal and Work

At the very top of the sidebar there are two pills: **Personal** and **Work**. These are two
separate spaces with their own contacts, their own profile, and their own chats. Tap to switch.

### The Personal tabs

Below your profile there are three tabs:

- **Friends** — people you chat with over the internet.
- **Nearby** — people you've paired with in person, plus the radar.
- **Rooms** — group chats that anyone with the room name can join.

### The Work list

One list, in two sections you can collapse: **Teams** on top, **Direct messages** with workmates
below. Each section is sorted with the most recent conversation first.

### The connection bar

While everything is connected there is no bar. A thin strip appears along the bottom of the app
only when something needs your attention:

| Bar | Meaning |
|---|---|
| **Connecting… / Reconnecting…** (yellow) | Establishing the connection |
| **Can't connect — check your internet connection** (red) | No connection right now |

### On a phone

ChizChat opens on your **chat list**. A bar along the bottom switches between:

| Tab | What it shows |
|---|---|
| **Chats** | Friends you chat with over the internet |
| **Nearby** | People paired in person, and the radar |
| **Groups** | Your threads, and rooms: join or create one — and the room you're in, to go back to it |
| **Work** | Workmates and teams |
| **Me** | Settings (Work settings while you're in Work) |

Chats and Nearby show how many unread messages are waiting.

Tap a conversation to open it full-screen. To come back to the list, tap **‹**, press your
phone's **back** button, or swipe right from the left edge of the screen. Back closes anything that's open first — a menu, a photo, Settings
— and on the list itself it puts ChizChat in the background (like the Home button) rather than
quitting, so you stay connected.

The tabs and Personal/Work pills described above are how it looks on a **computer**, where the
list stays on the left beside the conversation.

---

## 4. Settings and your profile

Tap **Me** in the bottom bar (phone), or your avatar or the **⚙ gear icon** at the top of the
sidebar, to open **Settings**. It's a short list, and each row shows its current state:

| Row | Shows | Opens |
|---|---|---|
| **Your name and avatar** (the card at the top) | Your display name | **Edit profile** |
| **Appearance** | Dark, Light or System | The theme picker, how much of CC to show, and switches for emoji, link previews and typing |
| **Privacy** | | Whether friends may share your contact |
| **Backup & restore** | When you last backed up, or **Never** in amber | Back up and restore |
| **Offline delivery** | Off, or **On** with how many friends can reach you | [Offline delivery](#offline-delivery-through-quiver-on-by-default) |
| **About** | The app version | What ChizChat does, plus version and build |

On a phone, tap a row to open it, and press **back** (or **‹**) to return to the list. On a
computer, the list stays on the left and the open page is on the right.

Changes apply straight away, except on **Edit profile**, which has its own **Save profile** button.

- **Edit profile**
  - **Display name**: change it any time; your contacts see the new name.
  - **Avatar**, set three ways:
    - **PRESETS**: pick from the built-in set.
    - **CUSTOMIZE**: choose a background colour and a face style to generate your own.
    - **UPLOAD**: use any JPG, PNG or WebP from your device. It's automatically shrunk to a
      small thumbnail before being shared, so it costs almost nothing to send.
- **Appearance**: **Dark** (the default), **Light**, or **System**, which follows your phone's
  light/dark setting and switches with it. It applies to Personal and Work alike. **Turn text
  faces into emoji** (on by default) converts :D, <3 and similar when you send. **Link previews**,
  **Show when I'm typing** and **Typing sound** are here too, all on by default. See
  [Link previews](#link-previews) and [Typing indicator](#typing-indicator).
- **About**: the version and build, for example *3.0.7 · build 494*. Quote them when reporting a
  problem.

Your **Work profile** (name and avatar) is separate. Edit it from **Work settings**, the gear icon
inside the WORK space. Use it for something like `John Doe (Frontend)` while your personal name
stays casual.

### Copying your Peer ID

**Settings → About** shows your ChizChat ID with a **Copy** button. (Until 3.0.8 it sat under your
name in the sidebar; that spot now shows your connection status.)

### Backup & restore

ChizChat has no account, so **you are your device**. Lose the phone or reinstall the app without
a backup, and every friend has to add you again. A backup prevents that.

**To back up:** tap **Me** (or the ⚙ gear) → **Backup & restore** → **Back up**.
1. Choose whether to **include chat history** — the text of your messages and small previews of
   photos. Full photos, videos and files are not included.
2. Choose a **password** and type it twice.
3. Tap **Create backup**. It is saved to **Documents/ChizChat/Backups** on a phone, or to your
   Downloads folder on a computer.

Then **copy that file somewhere off the phone** — your computer, Google Drive, email to yourself.

> **Keep the password safe, and keep the file private.** Anyone with both can use ChizChat as
> you. Without the password the file can't be opened — not even by us.

**To restore** on a new phone or after reinstalling: on the welcome screen tap **Restore from a
backup** (or **Me → Backup & restore → Restore** later), choose the file, enter its password, and confirm. ChizChat
restarts as you, with your contacts — and your chats, if you included them.

Restoring adds what's missing and keeps anything already on the device. Once restored, **stop
using the old device as that person** — two devices with one identity confuse your friends' apps.

If you have contacts and haven't backed up for 30 days, a reminder appears at the top of your
chat list. **Later** hides it for another 30 days.

> **Make a new backup after updating to 3.5.0.** Older backups don't include your security key, so
> after restoring one, your friends are asked to confirm it's really you.

### Business account

For people who sell or serve customers on ChizChat. Open **Settings → Business** and turn on
**This is a business account**. Nothing changes until you tap **Save**, and turning it off makes
it a personal account again.

- **Business profile**: business name, category, a short description, address (with an optional
  map link), phone and website. Your contacts see these in your contact info with a 🏪 next to
  your name in their chat list, a **maps** button and **tap to call**. Changes reach each contact
  the next time you're both online.
- **Opening hours**: tick the days you're open and set the times. A closing time earlier than the
  opening time means you're open past midnight. Customers see **Open now · closes 6:00 PM** or
  **Closed · opens Mon 9:00 AM**, worked out in your time zone even if they're somewhere else.
- **Away message**: an automatic reply when someone messages you **outside opening hours**, or
  **always** while you set yourself away. Each person gets it at most once every 12 hours, and it
  isn't sent while you have their chat open.
- **Greeting**: an automatic reply the first time someone who has never messaged you before
  writes. It's sent once per person.
- In both messages, **{name}** becomes their name and **{myname}** your business name.
  Automatic replies show **Automatic reply** under them, and ChizChat never answers another
  automatic reply, so two businesses can't get stuck replying to each other.
- Automatic replies are sent **from your device** when the message reaches it, because there is
  no server to send them. If your phone is off or ChizChat has been closed by the system, they go
  out when the messages reach you.
- **Catalog**: **Settings → Catalog** (shown once you're a business) holds your products, each with
  a photo, price, short description and whether it's in stock. In a chat, tap **📎 → Product** to
  send one as a card. A customer sees the photo, the price and an **I'd like to order this**
  button, which puts an order message in *their* message box for them to send. Customers only see
  the products you send them, and the photo travels inside the message (about 30 KB), so it
  shows even when they're offline later.
- **Payment details**: add GCash, Maya, bank or other accounts. In a chat, tap **📎 → Payment**
  and pick one to send it as a card with **copy** buttons. Payment details are **not** shown on
  your profile; they go only to the chats you send them to. Someone on an older ChizChat sees
  the same details as plain text.
- Your business settings are included in your backup.

---

## 5. Friends — chatting over the internet

### Adding a friend

Tap **Add Friend** in the Friends tab. One of you shows a code, the other scans it:

**If you're showing your code:**
1. Tap **Show my code**.
2. A QR code appears, with its six digits underneath (e.g. `482-913`).
3. Wait — the screen says *"Waiting for friend to connect…"*.

**If you're scanning their code:**
1. Tap **Scan a code** and point your camera at their screen. It connects as soon as the code is
   read. No camera? **Upload a picture of the code** reads a screenshot instead.
   Invite codes work here too, such as the QR code of a business.
2. Not together? Ask them to send you the six digits, type them into the box, and tap **→**.

**Not in the same place? Send an invite.** In Add Friend, tap **Share an invite** and send it
on WhatsApp, SMS, email — anything. An invite **doesn't expire**, and nobody becomes your friend
until you say so:

1. Your friend taps the link in the invite (or copies the whole message and pastes it into
   **Add Friend → Got an invite? Paste it here**), then taps **Send a friend request**.
2. You get **"… wants to add you"** with **Accept** and **Decline**.
3. Accept, and you're friends on both phones. Two CCs celebrate with a high-five. Tap **Send “Hi!”** to open the chat
   with a waving sticker, or **Not now**.

You don't need to be online at the same moment. If you're offline when they send it, the request
waits on *their* phone and arrives the next time you're both online. Requests you've sent and that
are still waiting show under **Requests you sent** at the top of your friends list, where you can
cancel them. If you decline someone, a repeat request from them is declined automatically.

> The invite is plain text with a `chizchat://` link — not a web address — because ChizChat has
> no server of its own. Some apps don't make that link tappable; copying the message works
> everywhere. On a computer, clicking the link opens the ChizChat desktop app (installed
> version) the same way; if ChizChat is already open, the invite appears in the open window.

**Know someone they should meet? Share a contact.** Open the friend's **Contact info**, tap **Share
contact** and choose who gets it. They receive a card and can add that person with one tap. Your
friend still has to accept, and sees who shared their contact. Contact cards work between friends,
not in rooms or teams. If you don't want friends to share *your* contact, turn it off under
**Settings → Privacy**.

Once it connects, you both appear in each other's friends list. Codes are one-time and
short-lived; generate a fresh one for each person.

> **If it hangs for more than ~25 seconds,** a *"Still not connecting?"* note appears with a
> **Reconnect and try again** button. This renews your device's connection identity and restarts
> the app in place. Nothing is lost — you just start the code over.

### Reading the friends list

Each friend has a small dot on their avatar:

| Dot | Meaning |
|---|---|
| **Solid green** (glowing) | Connected right now — your message sends *instantly* |
| **Hollow green ring** | Online, but no direct channel yet — the first message spends a few seconds connecting |
| **Grey** | Offline — see [When someone is offline](#14-when-someone-is-offline) |

The list is sorted by **most recent conversation first**. Under each name you'll see the last
message — prefixed with **You:** and its tick (see [Read receipts](#7-read-receipts--what-the-ticks-mean))
if you sent it — and its time on the right. Friends you've never messaged show `Online` or
`Last seen 12m ago` instead.

A **badge** on the right shows how many messages are unread.

### Other things you can do here

- **Search** — the box at the top finds contacts by name, nickname or ID, **and searches the text
  of your messages**: matches appear under **Messages**, with the words highlighted. Tap one to
  open that chat.
- **Filters** — the chips under the search box: **All**, **Unread** (only chats with unread
  messages), **Needs reply** and **Online**, followed by one chip per label. On the Nearby tab
  **Online** is called **Connected**. Swipe the row sideways to see them all. ChizChat remembers
  the chip you picked last.
- **Needs reply** — chats where the other person sent the last message and you haven't
  answered, **even if you've already read it**. The chip shows how many are waiting. Muted and
  blocked chats are left out.
- **Labels** — colored tags such as *Customer*, *Supplier* or *Pending payment* to sort your
  chats. To label a chat, open its contact info and tap the labels you want under **Labels**
  (tap again to remove one). A chat can have several labels. They show as colored dots after
  its name, and each label is a filter chip. Tap the **+** chip at the end of the row to add,
  rename, recolor, reorder or delete labels. Five starter labels are there from the start, and
  you can change or delete them. **Labels are private**: they stay on your device and in your
  backup, and the person you labeled never sees them.
- **Order status** — *New order*, *Pending payment*, *Paid* and *Delivered* are **order
  stages**. A chat is in one stage at a time: tapping **Paid** in their contact info replaces
  *Pending payment*. They're shown as a row of steps above your other labels, and each stage is
  still a filter chip, so you can list everyone who hasn't paid yet. Any label can be made an
  order stage when you create or edit it.
- **Message everyone with a label** — tap a label chip, then **Message everyone in …** above the
  list. Write once; each person gets it as **their own normal message** from you and can't see
  who else got it. **{name}** becomes each person's name, and you can untick anyone before
  sending. Replies arrive in each person's own chat. **History** shows past broadcasts and, for
  each person, whether it was delivered or read.
- **Pin** — in a contact's info, turn on **Pin to top** to keep them first in the list (📌).
- **Archive** — in a contact's info, turn on **Archive** to tidy someone away without deleting
  them. Archived chats sit under **Archived** at the bottom of the list, and come back on their own
  when that person messages you — unless they're also muted, then they stay archived.
- **Refresh** (⟳ next to *Add Friend*) — re-checks who's online.
- **Contact info** — **press and hold** a contact (on a computer, right-click it), or tap their
  name or picture at the top of a chat. You'll see:
  - their name, and a **nickname** only you see (tap the ✎) — it replaces their name in your
    list, chats and notifications;
  - when you added them, when they were last online, and their ChizChat ID;
  - **Labels** — tap to add or remove them for this chat, or make a new one;
  - **Remind me to follow up** — pick a time and, if you like, what it's about (*"Ask if the
    payment went through"*). At that time you get a notification, even if ChizChat is closed.
    Tapping it opens the chat. The chat also moves to the **top of your list** with an amber 🔔, and
    a **Follow up** chip appears among the filters. **Opening the chat** clears it, or tap
    **Done**; **Change** picks a new time. A reminder that isn't due yet shows a grey 🔔;
  - **Note** — a private note about this person, e.g. *"Cash on delivery only. Owes ₱1,200."*
    It saves by itself when you leave the box, and only you see it. Its first line also shows under their name at the
    top of the chat, and **searching** the chat list also finds text in your notes;
  - **Photos & files** you've shared;
  - **Mute notifications** — their messages still arrive and show as unread, but silently;
  - **Block** — they can no longer message, call or send you files or friend requests. They
    aren't told: to them you simply never come online, and their messages wait as unsent on
    their phone. Blocked contacts show a ⛔ in your list; inside the chat, **Unblock** replaces the
    message box;
  - **Clear chat history** and **Delete contact** (deleting also removes your chat history with
    them). All of these ask you to confirm.
- **Two contacts with the same name** get a short tag after the name (e.g. `DustinTab · 3f9a`).
  They are different ChizChat IDs — usually someone who reinstalled. Their contact info lists the
  others with the same name and when each was last seen, so you can delete the old one.

### Business bots

A business can run its own ChizChat bot: a contact that answers by itself. Add it with its invite or
QR code, like a friend. Its messages may be saved and read by the business's staff, and it tells you
so.

If you own a bot, send it the `/owner …` code from its server. A **Bot chats** bar then appears in
your chat with it. There you can read every conversation, see who **Needs an answer**, and tap **Take
over** to reply yourself.

---

## 6. Sending messages

Open a chat by tapping a friend. The message box is at the bottom.

### Text

- Type, then tap **➤** to send (on a computer, **Enter** also sends).
- **New line:** on a phone, the keyboard's **Enter** key starts a new line, and you send with
  **➤**. On a computer, **Enter** sends and **Shift+Enter** starts a new line.
- The box grows as you type, up to about five lines, then scrolls.

### Link previews

When you send a link in a friend chat, a thread or a room, it gets a card with the page's picture,
title and description. Your device opens the website to make the card and sends it with the message,
so the site can see *your* internet address, but never the address of the people you send it to.

- If the site is slow, your message goes out at once and the card follows.
- Sign-in and password-reset links, and addresses on your local network, get no card.
- Workspace chats, and forwarded or scheduled messages, don't get cards yet.
- To turn cards off: **Settings → Appearance → Link previews**.

### Typing indicator

In friend chats, threads and rooms you see **"typing…"** in the header and a bubble with moving dots
where the next message will appear. Threads and rooms show who it is. You may also hear a soft sound
in the chat you have open; it stays silent in muted chats, during calls and while you record.

Under **Settings → Appearance**, **Show when I'm typing** stops telling others (you still see
theirs), and **Typing sound** turns the sound off. Workspace and Nearby-only chats don't show typing
yet.

### Quick replies

Saved answers for things you send often: prices, opening hours, payment details.

- **Use one:** type **/** in the message box. A list of your quick replies opens; keep typing to
  narrow it (`/pr` finds `/price`), then tap one. On a computer you can also use **↑ ↓** and
  **Enter** or **Tab**. You can also tap **📎 → Quick reply** to pick from the full list.
- The reply is put **into the message box, not sent**, so you can change it first.
- **Placeholders** are filled in for you: **{name}** becomes the name of the person you're
  chatting with (your nickname for them, if you set one), **{myname}** becomes your name, and **{date}** becomes today's date. In a team chat,
  **{name}** is left as it is so you can type the right name.
- **Manage them** from **Manage quick replies** at the bottom of the list: add, edit or delete.
  A shortcut is one word of lowercase letters, digits, `-` or `_`. Three examples come with the app (`/hello`,
  `/hours`, `/thanks`). Change them to suit you.
- A **/** followed by something that matches no shortcut is just text, so links and paths
  type as normal.
- Quick replies stay on your device and in your backup.

### Send later

Write a message now and have it sent at a set time, for a payment reminder or an early-morning
"your order ships today".

- Type the message, then **press and hold ➤** (on a computer, **right-click** it), or tap
  **📎 → Send later**. Pick a time (**In 1 hour**, **This evening**, **Tomorrow, 9 AM** and so on)
  or choose any date and time.
- A bar above the message box shows **N scheduled messages**. Open it to **send now**, **edit**
  (the text goes back into the box) or **delete** each one.
- **It's sent from your device**, because there's no server to send it for you. While ChizChat is
  running, it goes out on time. If ChizChat is closed then, you get a notification, **"Scheduled
  message to … is ready"**. Open the app and it's sent straight away.
- A message that fell due **more than a day ago** while ChizChat was closed isn't sent by itself.
  It stays in the bar marked **Not sent** for you to send or delete.
- On Android 12 and later the notification can come a few minutes late, because the phone
  groups alarms to save battery.

### Formatting

ChizChat understands **Markdown**. If your message contains headings, lists, quotes, tables,
links, or fenced code blocks, it is rendered as formatted text rather than raw characters.

It also **auto-detects pasted code**. Paste a function, a SQL query, some JSON or an HTML
fragment, and ChizChat wraps it in a code block for you.

**Pasting from a web page or a document** converts the formatting (bold, lists, tables, links)
into Markdown automatically, rather than dumping plain text.

### The ChizChat thumb 👍

The thumb at the right-hand end of the message box sends a **thumbs up** — ChizChat's own chunky neon hand, drawn
for the app rather than borrowed from your device's font. Send it on its own and it appears
sticker-sized in the conversation.

### CC stickers

CC, the ChizChat mascot, comes as **12 stickers**, each with or without words. Tap the **CC** button in the message box,
next to the thumb, then tap a sticker to send it. The button hides while you're typing.

- A sticker plays a short animation when it arrives. **Tap it** to play it again.
- Someone on an older ChizChat sees the words instead, such as "Love you! 💜".
- **Settings → Appearance → Show CC**: **Full**, **No movement**, or **Off**, which hides CC everywhere and shows
  stickers as words. Animations also stop when your device's reduce-motion setting is on.
- Workspace chats have no stickers.

### Voice messages

The round button to the right of the message box is a **🎤 microphone** while the box is empty,
and turns into **➤ send** as soon as you type.

1. Tap **🎤** to start recording. A red timer appears.
2. Tap **➤** to send, or the **🗑 bin** to throw the recording away.

Received voice messages play inline with a scrubber.

### What you can do with a message

**Long-press** (or right-click on desktop) any message to open its menu:

- **React** — the chat dims and a reaction bar appears above the message: ❤️ love, 😂 laugh,
  😮 wow, 😢 sad, 🙏 thanks, 👍 like. Tap **+** for more emoji. Tap the reaction you already
  picked to take it back. You can also **double-tap** a message to send ❤️.
- **Copy Message** — copies the text to your clipboard.
- **Select Text** — opens the message in a view where you can select and copy just part of it.
- **Reply** — quotes the message above your reply box. Tap **✕** to cancel.
- **Forward** — opens a sheet with one search over friends, groups, Rooms and Workspace teams,
  and your recent chats along the top. Pick up to 10, add an optional note, and tap **Send**.
  You stay in the chat; the people you forwarded to see a *Forwarded* label.
- **Delete Message** — removes it from your device.

### Reactions

Reactions show under the message, with the same emoji grouped and counted. Yours is tinted. Tap
a reaction to see who reacted; from there you can remove yours.

### Text faces and big emoji

Type a text face such as **:D**, **<3**, **XD** or **(y)** and it turns into an emoji when you
send. A suggestion chip appears as you type; tap it to swap now, and press **Backspace** (or
**Undo**) to get the text back. Faces inside links, words or code are left alone. Turn it off in
**Settings → Appearance → Turn text faces into emoji**. A message of one to three emoji alone
shows large, without a bubble.

### Clearing a conversation

Tap **⋮** in the chat header, then **Clear history**. You'll be asked to confirm.

### Scrolling back

Chats load the most recent messages first. **Scroll up** and older messages load automatically —
you'll see *"Loading previous chats…"*, and *"Beginning of chat history"* when you reach the top.

---

## 7. Read receipts — what the ticks mean

Under each message you send there is a small status icon:

| Icon | State | Meaning |
|---|---|---|
| 🕐 Clock (yellow) | **Pending** | Still on your device — the other person isn't reachable |
| ✓ Single tick (grey) | **Sent** | It left your device |
| ✓✓ Double tick (green) | **Delivered** | It reached their device and their device confirmed it |
| ✓✓ Double tick (blue) | **Read** | They actually opened the chat and saw it |
| ✕ (red) | **Failed / rejected** | It didn't go through, or a file offer was declined |

Messages sent close together are grouped, and the time and tick appear under the last one in
the group. A message that is still **waiting to send**, **not sent** or **declined** always says
so in words next to its icon, wherever it sits. A date chip (*Today*, *Yesterday*, …) separates
each day.

The blue tick means what it says: it only turns blue when the *other person* opens the
conversation. Opening your own chat never marks your own messages read.

Receipts work on **every** transport:

| | Delivered | Read |
|---|---|---|
| Friends (internet) | ✔ | ✔ |
| Nearby | ✔ | ✔ |
| Workspace workmate | ✔ | ✔ |
| Rooms and Workspace teams | — | **"Seen by N"** |

### "Seen by N" in groups

Group rooms and teams don't have a fixed membership — people come and go — so instead of a tick,
your own messages show **"Seen by 3"**. **Tap it** to expand the list of names, in the order they
read it. The count only ever goes up; someone leaving can't un-see what they already saw.

> **Talking to someone on an older version?** They simply see no ticks. Nothing breaks and no
> stray messages appear in their chat.

---

## 8. Photos, files and folders

### Sending

Tap **📎** to the left of the message box. A small menu opens:

- **Photos & videos** — opens your phone's gallery (on a computer, a file picker).
- **Camera** — *phone only.* Take a photo and it sends straight away.
- **File** — opens the general file picker. You can select **multiple files**.

On desktop you can also **drag files onto the chat window** — a *"Drop files here"* overlay
appears.

Multiple files sent together arrive as a **folder card** showing the item count and total size,
with up to four thumbnails.

### Receiving

A file is **never** downloaded without your say-so. When someone sends you something you'll see
the offer with **Accept All** and **Decline** buttons.

While a transfer runs you get:

- A **live progress bar** with percentage, transfer speed and total size.
- **⏸ PAUSE** / **▶ RESUME** — suspend and continue a transfer.
- **✖ CANCEL** — abandon it.

> Very large transfers over local Wi-Fi use a faster "pull" method that can't be paused — the
> pause button simply isn't offered for those.

The sender sees *"Waiting for recipient to accept…"*, or *"Recipient declined the file transfer."*

### Where received files go

On Android and desktop, accepted files are saved into a **ChizChat** folder inside your
**Documents** directory. If a file with the same name already exists, a numbered copy is made
rather than overwriting anything.

### Viewing what you've received

- **Tap an image** to open the full-page viewer. From there you can also **forward** it.
- **Tap a folder card** to open the gallery, where each file has its own **⬇ download** button.

---

## 9. Voice and video calls

Tap the **📞 phone icon** in a chat header to call.

**On the receiving end** the phone rings with ChizChat's ringtone and shows **Accept** /
**Decline**.

During a call you have:

- **📹 Camera** — turn your camera on or off. Turning it on makes it a **video call**; the screen
  header changes from *VOICE CALL* to *VIDEO CALL*. Your own preview appears in the corner.
- **🎙 Mute / Unmute** your microphone.
- **🔊 Speaker / Earpiece** — switch the audio route.
- **📞 End Call** (red).
- **Minimize** (the small arrow at the top) — shrink the call so you can keep typing while it continues.
  Drag the small window out of the way, tap it to open the call again, or mute and hang up from it.
  It says **Camera on** while the other person can still see you.

A **call timer** runs at the top. If the connection drops mid-call it shows *RECONNECTING…*
rather than hanging up on you.

On Android the call keeps running when you leave the app or the screen turns off — an ongoing
**"ChizChat Call — Call in progress…"** notification is shown for the whole call, and disappears
the moment it ends.

> **Note:** calls need a working path between the two devices. Both being on the same local
> network is the most reliable case — see [Known limitations](#19-known-limitations).

---

## 10. Screen sharing

On **desktop**, a **🖥 Share Screen** button appears in the chat header (and in a room).

1. Tap it. The other person gets a **Screen Share Request** with Accept / Decline.
2. While you wait you'll see *"Waiting for … to accept screen share…"*.
3. Once accepted, they see your screen live. A banner shows sharing is active so you can't forget
   it's on.

Screen sharing starts **view-only** — the other person can see, not touch.

### Letting a friend control your screen (desktop, direct chats)

While you share your screen, a small **floating bar** stays on top of every app: *"Sharing your
screen with …"* with **Stop sharing**. Drag it anywhere.

Your friend can tap **Ask to control**. ChizChat comes to the front with the request (or shows a
notification if it is hidden); tap **Allow control** or **Not now**.

- Once allowed, the bar reads *"… is controlling your screen"*. **Take back control** ends their
  control but keeps sharing; **Stop sharing** ends both.
- **Ctrl+Alt+S** on your keyboard takes control back at once, even while they move the mouse.
- Control also ends by itself when the share stops or the connection drops; they have to ask again.
- Only in direct chats with friends. Rooms are view-only, because anyone with a room's name can join.
- On Linux it needs an X11 (Xorg) session; a Wayland desktop can share but cannot be controlled.

### Controlling a friend's screen from your phone

Turn the phone sideways: their screen fills it, with one control bar at the bottom.

- **Ask to control**, then wait for them to allow it (**Cancel** if you change your mind).
- **Tap** to click, **drag** to select or move, **hold** for a right-click, **two fingers** to
  scroll, **pinch** to zoom (**Fit** zooms back out).
- **Keyboard** opens your phone's keyboard; the row above it adds Esc, Tab, Ctrl, Alt, the arrow
  keys and Del. Ctrl and Alt apply to the next key you press.
- While you are in control the bar hides after a few seconds — tap the small **⌃** to bring it
  back. **Leave** ends the session.

---

## 11. Nearby — offline, no network needed

**Nearby is for chatting and moving large files fast between people in the same place, with no
internet at all.**

### How devices find each other

| Devices | What you need |
|---|---|
| **Android ↔ Android** | **Nothing but the two phones.** Bluetooth finds the other phone, then the link switches to Wi-Fi Direct for fast transfers. No Wi-Fi network, hotspot or mobile data. |
| **Android ↔ Windows/Linux**, **laptop ↔ laptop** | Both devices on the **same Wi-Fi network** (a phone hotspot works, with no internet on it). |
| **Android without Google Play**, or Bluetooth permission refused | Same as laptops: one shared Wi-Fi network. |

The radar tells you which mode it is in: the line under **NEARBY** reads
*"bluetooth · no network needed"*, or shows your network name and IP when it is using Wi-Fi.

ChizChat is discoverable as soon as it is open. The other person does not have to be on the radar
screen, only to have the app open with discoverability on.

### Opening the radar

Go to the **NEARBY** tab and tap **Nearby radar**.

You'll see a sweeping radar with yourself in the middle and everyone around you. Below, a row of
chips lists everyone by name, and a counter says *"2 devices nearby"* or *"Looking for people
nearby…"*. Only people who are actually around are shown. Friends who are away stay in your
**NEARBY** list but not on the radar.

The first time you open it on Android, ChizChat asks for **Nearby devices** and **location**
permissions. Android requires both for a Bluetooth scan. ChizChat never reads your location.

Radar controls (top right):

- **👁 Eye**: toggle **discoverable**. When hidden, others can't find you on the radar; friends
  you've already paired with can still reach you.
- **⟳ Refresh**: scan again.
- **▣ QR**: add someone by code instead (see below).
- **✕**: close the radar. Your existing links stay up.

### Bluetooth mode

If something is stopping the scan, one line at the top says what it is and how to fix it:

- **Allow "Nearby devices" and precise location**: tap **Allow**.
- **Turn on Bluetooth.**
- **Turn on Location**: some Android versions need it switched on to scan.
- **Turn on Wi-Fi for fast file transfers**: this one is optional. Finding people works without
  it, but files then crawl over Bluetooth. Wi-Fi only needs to be **on**, not connected to a
  network.

Bluetooth links are one at a time. ChizChat opens one when you open a chat or send something, and
closes it after two minutes of quiet. That is why a friend can show **In range** rather than a
green dot. It is normal, and the link comes up by itself when you message them.

### Wi-Fi mode

When the radar is using Wi-Fi, a panel at the top tells you what network you're on:

- **Pink**: you're on a network, name and IP shown.
- **Amber**: you're not on a network yet.

Tap it to expand a short explanation. On Android the **network name needs location permission**
to display; if it's missing, the panel says so and points you at the IP instead. Compare the
first three blocks (e.g. `192.168.1.x`) on both devices.

No Wi-Fi around? Tap **"No Wi-Fi network around? Use a phone hotspot"**:

1. On one phone, turn on **Personal Hotspot**.
2. On the other device, join that hotspot from Wi-Fi settings.
3. Open Nearby on both. You'll now see each other on the radar.

The hotspot only creates a local network between the devices. **Mobile data is never used**, so
this works with no signal and costs nothing.

### Adding a nearby friend

1. **Tap someone** on the radar (or their chip).
2. A card slides up with their name and how you're linked: **Bluetooth link**, **Wi-Fi Direct
   link**, **Wi-Fi link**, or **In range** when no link is open yet.
3. Tap **Add Friend**.
4. They get a prompt: *"[Your name] wants to connect with you"* with **Accept** / **Decline**.
   Nothing happens until they accept — discovery never auto-connects.
5. Once accepted you both appear in each other's **NEARBY** list.

The card shows the state as it changes: **Request sent** (with a clock), **Request declined**, or
a **Chat** button once you're paired. If they don't answer within a minute you'll see *"[Name] did
not respond"*, but their Accept still counts if they tap it later. If the request can't reach them
at all, a message says so; check they still have ChizChat open and are close by.

Only someone you sent a request to can accept it. A device in range can't add itself to your
list without your Accept or your request.

### Adding by QR code

If someone doesn't show up on the radar but you're both on the same Wi-Fi network, tap the
**▣ QR** icon:

- **My Code** — shows your QR code for them to scan.
- **Scan** — opens the camera to scan theirs. No camera? **Upload Image QR** reads a screenshot
  or photo of the code instead.

Scanning grants no special trust: it just seeds the identity and address, then the normal friend
request runs and the other side still sees the Accept prompt.

### Nearby contacts and chats

Nearby friends live in the **NEARBY** tab with their own status:

- **Green dot + BLUETOOTH / WI-FI DIRECT / WI-FI**: linked now, and how.
- **IN RANGE**: they're nearby but no link is open. One opens when you message them.
- **NOT CONNECTED**: not seen nearby recently.
- **GLOBAL FRIEND** badge — this person is also in your internet friends list.

Inbound requests appear above the list under **WANTS TO CONNECT** so you can't miss them.

Nearby chats work exactly like normal chats — text, voice messages, reactions, replies, files,
read receipts. The difference is the route: everything travels straight between the two devices,
over Bluetooth / Wi-Fi Direct or the shared Wi-Fi network. Messages sent while they're away wait
and go out by themselves when you're next in range.

**Friends you have both ways.** If someone is your internet friend *and* you've paired with them
nearby, they're one person, not two: one row in **Chats** (a pink 📶 shows when they're nearby
right now), and one conversation with everything you've sent each other either way, in order.
New messages go **nearby** while you're linked — no internet needed — and **over the internet**
otherwise. Their row on the Nearby tab opens the same conversation.

**Deleting a nearby contact** (press and hold their row → **Delete contact**) also wipes your nearby chat history with them, and
asks first. It does **not** remove them from your internet friends list.

> **Desktop works too.** The Windows and Linux apps take part in Nearby over a shared Wi-Fi
> network (or a phone hotspot), so phone → laptop transfers work the same way.

---

## 12. Rooms — group chat

Rooms are throwaway group chats. **Anyone who knows the room name can join** — there is no owner,
no invite list and no membership.

### Joining or creating

1. Go to the **Groups** tab and tap **Join or create a room**.
2. The name box already holds a fresh, hard-to-guess name such as `sunny-otter-4821` — keep it for
   a new private room (tap 🔀 for another), or type the name someone gave you.
3. Tap **JOIN ROOM**.

Creating and joining are the same action: if the room exists you join it, and if it doesn't, it
now does. Names are case-sensitive: `Family` and `family` are different rooms.

To invite people, open **⋮ → Copy room name** and paste it to them.

Rooms you have joined are listed under **Rooms** (and as chips on the join screen) — tap one to
rejoin, or **✕** to take it off the list. Its history stays on your device either way.

### Inside a room

- Everyone's messages are labelled with their name.
- Text, voice messages, files, reactions and replies all work as in a direct chat.
- Your own messages show **"Seen by N"** — tap to see who.
- A **peers panel** lists everyone currently in the room, with a **Search peers…** box.
- **🖥 Share Screen** is in the header; **Leave room** and **Clear history** are under **⋮**.
  Leaving disconnects you and stops the room's notifications; your copy of its history stays,
  and it is there again when you rejoin with the same name.

If the room shows **"No other peers connected."** but you know people are there, use the
**reconnect** button on that notice — it renews your connection identity, which fixes the case
where your device's registration has gone stale. The app restarts and puts you back in the room.

### Messages you missed in a room

If you were away, messages from people you have already met in the room still reach you:

- **When you are both back**, each member's device resends its own messages that you lack, from the
  last 7 days and up to 200 messages.
- **Through Quiver**, when [offline delivery](#offline-delivery-through-quiver-on-by-default) is on:
  messages wait for you, sealed, on your server, even if the sender has gone by then. Large photos
  and files still need you both online.

Copies go only to people the sender met in the room within the last 7 days, 20 at most. **Leave
room** ends it for you. Everyone needs version 3.4.0 or newer.

> Someone **new** to a room doesn't see what was said before they joined, and no server keeps the
> room alive. Pick a room name only your group knows.

---

## 13. Workspace — workmates and teams on the office LAN

Workspace is the work counterpart to Nearby: **colleagues on the same office network, no internet
required.** Switch to it with the **WORK** pill at the top of the sidebar.

### Your work identity

The WORK sidebar shows your **work name**, your **work avatar** and your **status**. The gear icon
opens **Work settings**: the same layout as Settings, in blue, with rows for your work profile,
**Status**, **Network** (this device's address, with a Copy button), **Appearance** and **About**.
Your work name and avatar are separate from your personal ones.

### Your status

Tap your status under your name (or on the Work home screen) to set it:

| Status | Dot |
|---|---|
| Available | green |
| Busy | red |
| In a meeting | purple |
| Away | amber |

You can add a short note, like `Reviewing the Q3 deck`. Workmates see your status as the colour of
your dot and the note under your name, within a few seconds of you changing it. Offline is always
grey, whatever you last set.

### The Work home screen

On a computer, with no chat open, Work shows a home screen: a greeting and your status, **Catch up**
(conversations with unread messages), **Online now** (tap someone to message them) and **Your
teams**.

**Exit Workspace** (the ⎋ icon) takes you back to the personal side.

### Adding a workmate

Tap **+** next to the search box, then **Add workmate**. There are three ways in:

- **Network** (the default): colleagues on the same office network who also have **Add workmate**
  open show up in a list. Tap **Add** and they get a connection request to accept. You're only
  visible to colleagues while this screen is open, and as your work name. This is separate from
  being discoverable in Nearby.
- **QR code**: one of you shows their code, the other taps **Scan a colleague's code**. You're
  connected straight away with no request to accept. The code only works while it's on screen,
  and a new one is made each time.
- **IP address**: the fallback when neither works, for example on a network that blocks devices
  from seeing each other. Each of you can find your own IP under **Add workmate → IP address**. Type it in and tap **Send
  request**.

Workmates show a dot for presence, coloured by their status (grey when offline). The **Direct messages** header shows how many are
online, and its **⟳** button refreshes that.
A workmate who goes offline stays in your list. If the office network gives either of you a new IP
address, ChizChat looks for them on the network and reconnects on its own. You don't need to
add them again.

Each row shows the last message, its time, and an unread count. **Press and hold** a row (on a
computer, right-click it or hover and click **⋯**) for its options:

- **Add to a team** — put the workmate in one of the teams you created.
- **Delete workmate** — remove them and their chat history, confirmed first.

Use the search box to filter teams and people by name. Unread Work messages are also counted on
the **Work** tab, and on the **Work** switch while you're on the Personal side.

### Teams

Teams group workmates for a project.

1. Tap **+** then **New team** (or the **+** on the Teams header).
2. Give it a name (e.g. `Engineering`, `Design Sync`) and a short description.
3. Add workmates with **Add to a team** on their row, or from **Edit team** in the team's
   options.

Team chats behave like rooms: everyone in the team receives messages, files and replies, and your
own messages show **"Seen by N"**. Members don't need to have added each other as workmates. If
you're both in a team, you can talk there.

**Team messages only reach members who are online.** Workspace has no server to hold a message
for someone who's away, so a team message reaches only the members who are on the network when
you send it. ChizChat tells you who that leaves out:

- Above the message box: *"Ana and Ben are offline and won't get what you send now."*
- Under your message, once it's sent: **Not delivered to Ana and Ben**. With more than two people
  it says how many; tap it for their names. It disappears once everyone has it.

If someone missed something important, send it again when they're back, or message them
directly: a message to one workmate waits on your device and you're offered to send it when they
come online.

Teams stay in step automatically. Someone who was away when a team was created, changed or
deleted catches up the next time they're on the network at the same time as the team's creator
or an admin.

### Mentions and team notifications

In a team chat, type **@** to pick a member from a list, or **@team** to mention everyone. Someone
you mention sees **Mentioned you** above your message. The team gets an **@** badge in their list,
and their notification says you mentioned them.

Each team has its own notification setting (press and hold the team):

- **Notify for all messages**: the default.
- **Notify for @mentions only**: messages still arrive and count as unread, but you're only
  notified when someone mentions you or the team.
- **Mute notifications**: no notifications at all.

Teams with reduced notifications show a 🔕 next to their name.

### Shared files

Open **⋮ → Shared files** in any chat to see every file and photo shared in it, newest first. You
can filter to **Photos & videos** or **Documents**, view pictures, and save any file you have on
this device. Files that were offered but never downloaded are listed as **Not downloaded**.

**Who can do what** (press and hold a team for its options):

| | Creator | Admin | Member |
|---|---|---|---|
| Rename, edit the description, add or remove members | ✔ | ✔ | — |
| Make or remove admins | ✔ | — | — |
| Delete the team | ✔ | — | — |
| Leave the team | — | ✔ | ✔ |

To make someone an admin, open **Edit team** and tap **Make admin** next to their name. An admin
can't remove the creator or another admin.

If you leave a team while its creator and admins are all offline, it disappears from your list
straight away, and they're told the next time one of them is on the network.

### Work chats and file transfer

Workmate and team chats support the same messaging, voice messages, reactions, replies and file
transfer as everywhere else — all over the LAN, with no internet. This is the fastest path for
large files between an Android phone and a desktop.

A few things work differently from friend chats:

- **Reactions** reach workmates on this version of ChizChat or newer. Someone on an older version
  doesn't see yours.
- **Edit** isn't offered, and **pins** stay on your own device.
- **Screen sharing** isn't available in Work chats yet.

A **file shared in a team** stays open for everyone in it. Each member taps Accept when it suits
them, and declining or cancelling only affects their own copy. Your bubble shows it as sent as
soon as the first member has it. Keep ChizChat open until everyone who wants the file has it:
it's sent from your device, for up to about a working day.

On Android, an ongoing **"Workspace LAN — Listening for LAN connections"** notification is shown
while the app is available to receive; it stops when you sign out or close the app.

---

## 14. When someone is offline

This is the part of ChizChat that behaves differently from a normal messenger, so it's worth
understanding.

Most of the time a message to an offline friend goes to their offline-delivery server (see
[Offline delivery](#offline-delivery-through-quiver-on-by-default) below). This section is about
the other case: a friend who has turned offline delivery off, or is on an older ChizChat. Then the
message **stays on your device**, with no server holding it for them. The message box even changes its hint to *"Type a message (will send when
online)…"*, and the message shows the yellow **🕐 pending** clock.

**The first time this happens**, ChizChat explains it with a *"Saved on your phone"* card. You can
tick **Don't show this again** once you've got the idea.

**When they come back online** and you open that chat, ChizChat asks:

> **3 unsent messages** — [Name] was offline when you wrote these, so they never left your device.
> **[Name] is online now.** Send them?

- **Send now** — delivers them.
- **Not now** — keeps them queued for later. This is the safe default.
- **Delete these messages instead** — the small link at the bottom; this is the only irreversible
  option, which is why it's the quietest one on the card.

Nothing is ever delivered silently hours later without you deciding to send it.

### Offline delivery through Quiver (on by default)

Since 3.0.8, ChizChat connects to its own Quiver server, `https://quiver.conewer.com`, the first
time it starts, so offline delivery works without setting anything up. You can switch to another
server, or turn it off with **Disconnect**. After a disconnect ChizChat never reconnects on its own.

Everything above describes what happens when your friend has **no** Quiver server. If they have
one, a message you send while they're offline doesn't wait on your phone. ChizChat seals
it so only they can open it and leaves it on their server. They get it the next time they open
ChizChat, even if you've gone offline by then. It shows as **sent** right away, and turns
**delivered** once they've collected it.

To use a different server: **Settings → Offline delivery**, **Disconnect**, then enter the server's
address (and an access code if it asks for one) and tap **Connect server**. **Use ChizChat's server**
puts the default back. Each friend learns about
your server the next time you're both online. The count under **Friends who can reach you**
goes up as they do.

- **Anyone can run a Quiver server**: your company, a provider, or you. ChizChat works with any
  of them. See [Host Quiver on a VPS](https://github.com/logicdreamhub/quiver/blob/main/docs/deploy-vps.md).
- **The server can't read your messages** or see who sent them. It sees only that something
  arrived for you, when, and how big it was.
- **Photos and files still need you both online.** Text and voice notes go through the server.
  Photos and files are sent as offers, and an offer can't, because the files stay on the sender's
  device until you accept.
- **Disconnect** collects anything still waiting, deletes your account on the server, and
  puts you back to the phone-only behaviour described above.
- Blocking or removing a friend also cuts off their access to your server.

### Connection status inside a chat

While a direct channel is being established, a banner names each step so the wait is explained
rather than just endured:

- *"Checking your connection…"*
- *"Reconnecting…"*
- *"Connected directly — messages send instantly"* (green)
- *"[Name] isn't reachable right now. Anything you send is saved on this device and goes out
  when they're back."* (amber)

**⋮ → Refresh connection** in the chat header retries on demand.

---

## 15. Notifications

ChizChat notifies you about:

- **New messages** — in any mode.
- **Nearby friend requests** — *"[Name] wants to connect with you"*, with **Accept** and
  **Decline** buttons right on the notification.
- **Accepted requests** — *"[Name] accepted your request"*.
- **Incoming calls**.

Unread counts appear as red badges next to each contact in the sidebar.

On Android, ChizChat also shows **ongoing notifications** while a background feature is genuinely
running — a call in progress, or the LAN listener during file transfers. These are how Android
lets those features keep working with the screen off; they disappear as soon as the feature stops.

---

## 16. Permissions ChizChat asks for

ChizChat only asks for a permission when you first use the feature that needs it.

| Permission | Why it's needed |
|---|---|
| **Notifications** | Message, call and transfer alerts |
| **Microphone** | Voice calls and voice messages |
| **Camera** | Photos in chat, video calls, and scanning QR codes |
| **Photos / Media / Files** | Attaching files, and saving received ones |
| **Location** | Android requires it for a **Bluetooth scan** and to read the **Wi-Fi network name**. ChizChat never collects, stores or transmits your location. If you decline, Nearby falls back to Wi-Fi mode, where both devices need one shared network. |
| **Nearby devices** / **Nearby Wi-Fi devices** | Finding other ChizChat phones over Bluetooth and Wi-Fi Direct, and on your local network |

---

## 17. Troubleshooting

### "I can't see anyone on the Nearby radar"

The radar itself tells you most of this after 20 seconds, but in order of likelihood:

**Two Android phones (Bluetooth mode):**

1. **A permission or radio is off.** Read the line at the top of the radar: allow *Nearby
   devices* and location, and turn on Bluetooth (and Location on older Android).
2. **The other person isn't discoverable.** Check the 👁 eye icon on their radar.
3. **The other phone doesn't have ChizChat open.**
4. **The other phone has no Google Play services.** It falls back to Wi-Fi mode, so put both phones
   on one Wi-Fi network or hotspot.

**Wi-Fi mode (laptops, or a phone without Bluetooth mode):**

1. **Different networks.** Compare the **IP** on both devices; the first three blocks should
   match (`192.168.1.**x**`). This is by far the most common cause.
2. **The other person isn't discoverable**, or doesn't have ChizChat open.
3. **A guest or public Wi-Fi network is blocking devices from reaching each other.** Many hotel,
   café and corporate guest networks do this deliberately, and so does a VPN. **Use a phone
   hotspot instead.** It sidesteps the problem entirely and uses no mobile data.

### "A pairing code never connects"

Wait 25 seconds and the **Reconnect and try again** button appears. Tap it — this renews your
device's connection identity, which is the fix when a registration has gone stale. The app
restarts in place and puts you back where you were; then generate a fresh code.

### "My friend is online but my message says pending"

The first message to someone with no open channel spends a few seconds connecting — that's the
difference between the **hollow** and **solid** green dot. Watch the banner in the chat header; if
it ends on *"Couldn't reach…"*, they were reachable a moment ago but aren't now, and your message
is saved for when they're back.

### "A room says no other peers connected"

Use the **reconnect** button on that notice. The room may also just be empty — a room with a
typo'd name is a different room.

### "Adding a workmate fails"

- Check the IP is current — IP addresses change when a device rejoins the network.
- Check you're both on the **same** office network (not one on Wi-Fi guest, one on the main LAN).
- Make sure they have ChizChat open and are in the **WORK** space.

### "I restarted the app and my sent photos look different"

Previews of media *you sent* survive a restart as thumbnails, but the full-resolution original
can't always be recovered — see [Known limitations](#19-known-limitations). Files you *received*
and accepted are on disk in `Documents/ChizChat` and are unaffected.

### "Nothing works and the connection bar is red"

You have no network. For **Friends** and **Rooms** you need internet. **Nearby** between two
Android phones needs no network at all. For Nearby with a laptop, and for **Workspace**, you only
need to be on the same local network as the other person; a hotspot is enough.

---

## 18. Privacy and how your data travels

- **Messages and files go device-to-device** whenever the two devices can reach each other, and
  they are encrypted in transit either way.
- **Friends prove who they are.** Each ChizChat has its own security key. Before a chat connects, both
  sides prove theirs, so nobody can pretend to be your friend by using their ChizChat ID. This needs
  version 3.5.0 or newer on both sides. If you see **"… security key changed"**, ask your friend in
  person or by phone before you tap **Accept new key**. It normally means they restored an older
  backup on a new phone.
- **When a direct link isn't possible** (often on mobile data), the connection goes through a
  **relay** run by ChizChat at `turn.conewer.com`. The relay passes encrypted traffic along; it
  can't read your messages, calls or files and doesn't store them. It sees the two devices'
  network addresses and how much data flows.
- **A signalling service is used to introduce two devices to each other** for internet chats:
  ChizChat's own relay at `quiver.conewer.com`. It carries connection metadata so two devices can
  find each other — not your messages or files.
- **Nearby and Workspace use no internet at all.** Traffic stays on your local network.
- **Offline delivery uses a Quiver server**: ChizChat's own `quiver.conewer.com` by default, or
  one you choose, and none if you disconnect. Messages left there are end-to-end encrypted to your key and signed by the sender inside the encryption.
  The operator sees when something arrives for your account and its size, not its content or who
  sent it. Unread messages are deleted after the server's retention period (usually 30 days).
- **Link previews are made by the sender.** When you send a link, your device opens that website, so
  the site sees your internet address. Receiving a link never contacts the site. Turn this off under
  **Settings → Appearance**.
- **"Typing…" is never stored.** It goes only to people connected at that moment, and you can turn it
  off.
- **Your history is local.** Uninstalling removes it. There is no account recovery — only a backup
  you made yourself brings it back.
- **Business accounts** share their business profile (not their payment details) with their
  contacts. Labels, notes and quick replies never leave your device except in your own backup.
- **Nothing is auto-accepted unless you turn it on.** Friend requests, calls and screen shares
  always require you to say yes; file transfers do too, unless you enable auto-accept for a
  contact in their Contact Details.
- **Location is never collected**, despite the permission — Android only requires it to expose the
  Wi-Fi network name.

---

## 19. Known limitations

Being honest about the edges:

- **Full-resolution originals of media *you sent*** can't always be recovered after an app
  restart; the stored thumbnail stands in. Keeping every sent file would double your storage use,
  which defeats the point of a large-file feature.
- **Voice calls are smoothest when both devices are on the same local network.** Over the
  internet they can go through ChizChat's relay when a direct link isn't possible, which adds a
  little delay.
- **Nearby is Android and desktop only**, over local Wi-Fi.
- **Rooms have no history for newcomers**, and no moderation — anyone with the name can join. Members
  who were away get missed messages from the last 7 days, not older ones.
- **The signalling database has no authentication.** It cannot be enumerated (a caller must know
  an exact key), but this is a known gap on the roadmap.
- **Read receipts require both sides on a recent version.** Older builds simply show no ticks —
  nothing breaks.

---

*ChizChat 3.5.0 — built by Sagitta Technologies.*
*Report an issue: https://github.com/logicdreamhub/ChizChat*
