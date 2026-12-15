# Help — Gig Tracker won't install, won't update, or shows nothing

Plain answers to the things that actually go wrong. Work down the list.

**[Download the latest version →](https://github.com/ZombieHunter512/gig-tracker-updates/releases/latest)**

---

## Which file do I download?

| Your browser | Download this |
|---|---|
| Firefox, LibreWolf, Waterfox, Floorp, Zen | `gig-tracker-x.x.x-firefox.xpi` |
| Chrome, Edge, Brave, Opera, Vivaldi, Arc | `gig-tracker-x.x.x-chrome.zip` |
| Safari, or any phone | Not available — use Firefox or Chrome on a computer |

## Firefox

**Clicking the `.xpi` saved it instead of installing it.** Some browsers download it rather
than offer to install it. Open `about:addons` in Firefox, click the gear icon, choose
**Install Add-on From File…**, and pick the downloaded file.

**"…could not be installed because it is not compatible with Firefox …"** Gig Tracker needs
Firefox 142 or newer. Update Firefox (menu → Help → About Firefox) and try again.

**"This add-on could not be installed because it appears to be corrupt."** The download was
cut short. Download it again.

**It isn't updating.** Firefox checks about once a day. To check now: `about:addons` → gear
icon → **Check for Updates**. If that finds nothing and the dashboard's corner shows an old
version, your copy is from before October 2026 and checks an address that no longer works —
install the newest `.xpi` by hand once, and it updates itself from then on.

## Chrome, Edge and the rest

**There's no "Load unpacked" button.** Turn on **Developer mode** first — a switch on the
extensions page, usually top right. In Edge it is in the left-hand menu.

**"Manifest file is missing or unreadable."** You picked the zip, or the folder one level
above the right one. Unzip first, then pick the folder that has `manifest.json` directly
inside it.

**Chrome warns about developer-mode extensions on startup.** That's normal for anything not
installed from the Chrome Web Store. Click **Keep** (or close the warning) — Gig Tracker
carries on working.

**Gig Tracker vanished.** The folder it was loaded from was moved or deleted. Unzip it again
somewhere permanent and **Load unpacked** again.

## The home page (gig.lostpixelmedia.com)

**It says "Gig Tracker isn't answering in this browser".** The page needs Gig Tracker 2.10 or
newer, in the same browser you opened the page in.

- **Firefox:** Firefox asks before an extension may work with a page. Type `about:addons` in
  the address bar, click **Gig Tracker**, open the **Permissions and data** tab, and switch on
  **gig.lostpixelmedia.com**. Then reload the page. If there is no such switch, your copy is
  older than 2.10 — click the gear on that `about:addons` page and choose **Check for Updates**.
- **Chrome, Edge and the rest:** download the newest `-chrome.zip`, unzip it over the same
  folder, and click the reload arrow on Gig Tracker's card on the extensions page. Then reload
  the home page.

**Clicking the toolbar icon opens a menu instead of the dashboard.** Use the home page instead:
it shows the same report and its **Go** button starts a check.

## Inside the dashboard

**A board says "signed out".** Run the check again; when it stops on that board's login page,
sign in there and it carries on by itself.

**An "Allow access" note appears.** Click it. The browser asks before letting Gig Tracker
read a site, and a new version can need a new site.

**A board shows nothing new, but the site itself has jobs.** Open **Run details** under the
headline. It says what happened on each board — signed out, couldn't be read, or read with
nothing new. The note above a board's table explains an empty result.

**Jobs from another state show up, or Texas jobs are missing.** Check **Settings → Filters →
Home states**. Only jobs that name one of those states are shown; a job that doesn't say where
it is stays, since there's no telling it's elsewhere.

## Still stuck

Email **info@lostpixelmedia.com** with a screenshot of the dashboard and **Run details**
open, and say which browser you use.
