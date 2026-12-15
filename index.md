---
title: No Surprise Tabs — Privacy Policy
---

# Privacy Policy — No Surprise Tabs

_Last updated: 2026-12-15 · applies to version 0.1.0 and later until this page says otherwise._

No Surprise Tabs is a Chrome extension that stops pages from opening windows or tabs you did not ask for (pop-ups, pop-unders), from swapping the tab you were on for another site (tab-unders), and from catching your click with an invisible layer. It is designed to collect nothing.

## What we collect
**Nothing leaves your browser.** The extension has no server, no analytics, no telemetry and no remote configuration. Its code contains no network requests (fetch, XMLHttpRequest, WebSocket, sendBeacon…), and a check in our build pipeline fails if one is ever added. A few items, listed below, are kept inside your browser only so the extension can work; this includes brief web-history data (addresses of blocked windows and of the page you were on).

## What stays on your device

| Data | Where | Why | How long |
|---|---|---|---|
| Your settings (on/off switches, allowed sites, theme, language) | `chrome.storage.sync` | So your choices follow your Chrome profile | Until you change them or remove the extension |
| Number of blocked items (a single total) | `chrome.storage.local` | The count shown in the popup | Until you remove the extension |
| A copy of your settings in the form the page scripts read (includes your allowed sites) | `chrome.storage.local` | Lets protection start before a page's own scripts run | Replaced whenever settings change; removed with the extension |
| The last 20 blocked items across your open tabs (address of the blocked window, reason, time, tab number) and a count per open tab | `chrome.storage.session` | The "recently blocked" list, "open once" button and the toolbar number | A tab's entries are removed when you close it; everything is cleared when you close the browser |
| For a few seconds after a link opens a new tab: the address of the page you were on | `chrome.storage.session` | So a hijacked tab can be sent back to that page (tab-under protection) | Used for about 10 seconds, then discarded at the next tab event; cleared when you close the browser |

`chrome.storage.sync` is synchronised by Google Chrome between your own signed-in browsers under Google's terms; we never receive it.

## Permissions
- **Read and change data on all websites** — pop-ups, tab-unders and click-stealing layers can come from any site, so the blocker runs on every page. It watches how windows are opened and, where the pointer is over a video or an embedded frame, checks the layer on top (its size, transparency and whether it has text). When that layer is an invisible click-stealer, it makes the layer let clicks through. Nothing it sees is stored or sent.
- **storage** — keep your settings and the counters above.
- **scripting** — register the blocker on pages and skip the sites you allowed.
- **webNavigation** — notice a tab being sent to another site the moment a new tab opens (tab-under protection).

## Sharing and sale
We do not sell, share, or transfer any data, because we have none. The use of information received from Google APIs adheres to the Chrome Web Store User Data Policy, including the Limited Use requirements.

## Changes
If a future version changes what is described here, this page is updated first and the date above changes.

## Contact
Open an issue at https://github.com/zeptillionairplex/no-surprise-tabs/issues.
