# Plans: Mobile App Update

> **Canonical source:** [`mobile-app-update-backend-guide.md`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/plans/mobile-app-update-backend-guide.md)

Add a **remote app-update policy** so the mobile app can prompt or block users on outdated versions, driven from the backend.

## What it adds

- **Force-block** on versions below a hard minimum.
- **Optional prompts** with a cooldown so users aren't nagged every launch.
- **Per-platform** control (independent iOS / Android minimums and messaging).

It extends the **existing mobile-config endpoint** and is **backward-compatible** — older clients that don't understand the new fields keep working.

## Related

- [Mobile Overview](Mobile-Overview) · [Mobile: Build - iOS and Android](Mobile-Build-iOS-and-Android)
