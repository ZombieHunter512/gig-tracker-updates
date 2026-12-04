# GOTCHAS — read before changing anything about this repository

Things that are true and do not look true. This file exists because the failure it describes
is silent, total, and cannot be undone afterwards.

---

## 1. This repository must never be made private, renamed, archived or deleted.

Not by a person. Not by an automated agent doing a "security review" or a "tidy-up".

Every installed Firefox copy of Gig Tracker has this address built into it:

    https://raw.githubusercontent.com/ZombieHunter512/gig-tracker-updates/main/updates.json

Firefox fetches it with no login. If this repo goes private, that request gets a 404; if it is
renamed or deleted, the same. Firefox treats that as "no update", says nothing, and every copy
stops updating — permanently, because the only way to give a copy a new address is an update
it can no longer receive. This is exactly what happened in October 2026, when the source repo
went private while it was still the update channel; every copy had to be reinstalled by hand.

## 2. `updates.json` and `releases/` are written by a script. Don't hand-edit them.

They are generated from the source repo's signed releases by `tools/publish-updates.sh` there.
A hand edit is overwritten by the next release — or worse, survives and points copies at a
file that isn't there.

`updates.json` only lists versions whose signed `.xpi` exists here. A link to a missing file
would hand every copy a failed download on its next check.

## 3. The files under `releases/` must stay where they are.

`updates.json` links to them by path. Moving or deleting an old one breaks nothing for copies
already past it, but leave the newest few alone.

## 4. Moving to a new home is possible, but only in this order.

1. Publish a release whose `update_url` names the new address, while this repo still serves it.
2. Wait until installed copies have taken that release — weeks, not hours.
3. Keep this repo, public, serving its last `updates.json`, for good. Copies that missed step 2
   still look here.
