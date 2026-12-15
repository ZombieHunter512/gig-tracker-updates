<img src="docs/icon128.png" alt="Gig Tracker — a radar sweep finding a crescent wrench" width="96">

# Gig Tracker

**Checks your production-crew job boards and tells you what's new — in one dashboard.**

[**Download the latest version →**](https://github.com/ZombieHunter512/gig-tracker-updates/releases/latest)

Made by Lost Pixel · [**More Tools by Lost Pixel →**](https://lostpixelmedia.com/)

A browser extension for stagehands, techs and touring crew. It visits the job boards you
already use, with the logins you already have, and puts every listing in one table with a
gold **NEW** tag on anything that wasn't there last time.

![The Gig Tracker dashboard, showing new listings from several job boards](docs/screenshot.png)

> **This repository holds the finished extension and nothing else. No source lives here.**

---

## What it watches

| Board | What you get |
|---|---|
| **Roosted HR** | Named shows, dates, venue, roles and hourly rates |
| **Mertz Crew** | Role, dates, location, day rate and the job's notes |
| **Encompass / Lasso** | Per-role rates, and a direct link to each opportunity |
| **BobNet — Touring Pros** | Touring calls: dates, day rate, and where to send your resume |
| **BobNet — Young Guns** | The same, for the Young Guns board |
| **Workforce WS** | Venue, dates, roles and how many openings each has |

You need your own account on each board — Gig Tracker signs in as you, in your browser, and
nowhere else. You can switch boards off, and add others, under **Settings → Sites**.

Two filters, both under **Settings → Filters**: **home states** (only jobs in those states
are shown; one that doesn't say where it is stays) and **roles to drop** (driver roles, out
of the box).

---

## Install

Newest version: **[Releases](https://github.com/ZombieHunter512/gig-tracker-updates/releases/latest)**.

| Your browser | Download | Updates |
|---|---|---|
| **Firefox** 142 or newer | `gig-tracker-x.x.x-firefox.xpi` | **Automatic** |
| Firefox-based: LibreWolf, Waterfox, Floorp, Zen | `gig-tracker-x.x.x-firefox.xpi` | Automatic — should work the same; not tested |
| **Chrome** | `gig-tracker-x.x.x-chrome.zip` | By hand |
| Edge, Brave, Opera, Vivaldi, Arc | `gig-tracker-x.x.x-chrome.zip` | By hand |
| Safari | Not available | — |
| Phones and tablets | Not available | — |

Stuck? **[HELPME.md](HELPME.md)** walks through every install problem in plain language.

### Firefox (and Firefox-based browsers)

1. On the [latest release](https://github.com/ZombieHunter512/gig-tracker-updates/releases/latest),
   click **`gig-tracker-x.x.x-firefox.xpi`** while in Firefox.
2. Firefox asks whether to add Gig Tracker. Click **Add**.

That's all. From then on Firefox checks for new versions about once a day and installs them
itself. To check right now: `about:addons` → gear icon → **Check for Updates**.

The file is signed by Mozilla, which is what lets Firefox install it from outside its own
add-on store. It is not listed in that store — it lives only here. It needs Firefox 142 or
newer; an older Firefox (including some long-term-support versions) refuses it as
incompatible.

### Chrome, Edge, Brave, Opera, Vivaldi, Arc

These browsers only update extensions that come from their own stores, and Gig Tracker isn't
in them, so you install it by hand and repeat that for each new version.

1. Download **`gig-tracker-x.x.x-chrome.zip`** from the
   [latest release](https://github.com/ZombieHunter512/gig-tracker-updates/releases/latest)
   and unzip it somewhere you'll keep it — for example `Documents/Gig Tracker`.
2. Open the extensions page: `chrome://extensions` (Edge: `edge://extensions`, Brave:
   `brave://extensions`, Opera: `opera://extensions`, Vivaldi: `vivaldi://extensions`).
3. Turn on **Developer mode** (a switch, usually top right).
4. Click **Load unpacked** and pick the unzipped folder.

**To update:** unzip the new version over the same folder, then click the circular reload
arrow on Gig Tracker's card on that page. Your boards, filters and listings stay.

**Leave the folder where it is.** The browser runs the extension straight from it; delete or
move it and Gig Tracker stops loading.

### Safari, phones and tablets

Not available. Safari only runs extensions that are packaged as a Mac app through Apple, and
phone browsers only take extensions from their own stores.

---

## First run

Open **[gig.lostpixelmedia.com](https://gig.lostpixelmedia.com/)** and press **Go** — bookmark
it, and that page is all you need. (Or click the Gig Tracker icon in the toolbar to open the
same dashboard inside the extension, then **Run check**.) The home page needs version 2.10 or
newer.

Your tab walks through the boards one by one and comes back with the report. When a board
needs you to sign in, it stops on that board's login page — log in as you normally would and
it carries on by itself. After that it checks on its own about twice a day and notifies you
when something new turns up.

---

## Privacy

Everything Gig Tracker finds stays in your browser, and it sends nothing to anyone. Its home
page is handed your report inside your browser and is not allowed to send it on. It never sees
your passwords. Full details: **[PRIVACY.md](PRIVACY.md)**.

---

## Updates

Firefox checks this repository for a new version about once a day and installs it by itself.
That check is a plain request with no login, which is why the downloads live in a public
repository of their own. Chrome and the other browsers don't update it for you — download the
new zip and reload, as described under [Install](#install). If something goes wrong,
[HELPME.md](HELPME.md) covers it.

---

## Licence

**All rights reserved** — see [LICENSE](LICENSE). This is not open source.

You may download a release and run it for your own use. Copying it, changing it, passing it
on, or using it to make money all need written permission first. Ask —
info@lostpixelmedia.com — permission may well be given, and asking costs nothing.
