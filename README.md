# Unraid Community Applications templates

Docker templates for [Unraid](https://unraid.net) Community Applications, maintained
alongside the apps themselves.

| App | Description | Source |
| --- | --- | --- |
| [Nexview](templates/nexview.xml) | Self-hosted media discovery and request dashboard for Radarr and Sonarr, with accounts, approvals, quotas and an age restriction. | [DerKezorm/nexview](https://github.com/DerKezorm/nexview) |
| [nexmail](templates/nexmail.xml) | Self-hosted email client in the browser: several IMAP mailboxes in one window, calendar over CalDAV, address books over CardDAV, one container and one SQLite file. | [DerKezorm/nexmail](https://github.com/DerKezorm/nexmail) |
| [nexdeck](templates/nexdeck.xml) | Live dashboard for the homelab: cards for Unraid, Docker, Proxmox, the media and download stack and many more services, with actions, kiosk displays and notifications. | [DerKezorm/nexdeck](https://github.com/DerKezorm/nexdeck) |
| [nexpulse](templates/nexpulse.xml) | Speed test tracker for the homelab: live gauge, schedules with random times, history, alerts and an API, measuring with Cloudflare, LibreSpeed and optionally Ookla. | [DerKezorm/nexpulse](https://github.com/DerKezorm/nexpulse) |
| [nexbeat](templates/nexbeat.xml) | Find music and request it from Lidarr: recommendations from your library, genres, MusicBrainz search, accounts with quotas and approvals. | [DerKezorm/nexbeat](https://github.com/DerKezorm/nexbeat) |
| [nextrmnl](templates/nextrmnl.xml) | SSH and SFTP in the browser: terminal with tabs and jump hosts, file transfer, a vault per account for keys and passwords, host key checks, accounts by invitation or OpenID Connect, a second factor. | [DerKezorm/nextrmnl](https://github.com/DerKezorm/nextrmnl) |
| [nexcrate](templates/nexcrate.xml) | Movies, shows and music in one self-hosted app in place of Radarr, Sonarr and Lidarr: several versions per title such as Full HD and 4K, profiles from everyday questions with the TRaSH Guides inside, and a page to discover what is missing. | [DerKezorm/nexcrate](https://github.com/DerKezorm/nexcrate) |
| [nexsift](templates/nexsift.xml) | The filter for your homelab's notifications: one inbox for every service, answers like Gotify, ntfy, Discord, SMTP and syslog, bundles the noise and pushes only what matters. | [DerKezorm/nexsift](https://github.com/DerKezorm/nexsift) |
| [nexcanvas](templates/nexcanvas.xml) | A whiteboard for your own server like Apple Freeform: notes, shapes, drawings and photos, edited live together, with frames, a shape library, templates and JSON Canvas. | [DerKezorm/nexcanvas](https://github.com/DerKezorm/nexcanvas) |
| [nexlore](templates/nexlore.xml) | Notes for your own server, in the browser: Markdown files on your disk, a WYSIWYG editor, wiki links and a map of all notes to zoom into, shared spaces with rights. | [DerKezorm/nexlore](https://github.com/DerKezorm/nexlore) |
| [nexbrand](templates/nexbrand.xml) | Your clients' corporate design in one place: colours, fonts, logos, rules and every version, with contrast checks by WCAG 2.2, client reviews, export as code, an API and MCP. | [DerKezorm/nexbrand](https://github.com/DerKezorm/nexbrand) |
| [nexdiary](templates/nexdiary.xml) | A diary for the family on your own server: notes during the day, a page in the evening, encrypted per person, with a second factor, sharing of single days and an optional AI that only orders. | [DerKezorm/nexdiary](https://github.com/DerKezorm/nexdiary) |
| [nexpaper](templates/nexpaper.xml) | Paperless-ngx for the home, the simple version: papers of a household or a small firm on your own server, with an inbox, text recognition and search, vaults per person, a phone upload with camera and an import from Paperless-ngx. | [DerKezorm/nexpaper](https://github.com/DerKezorm/nexpaper) |
| [nexbooks](templates/nexbooks.xml) | Your e-books and audiobooks on your own server: read and listen in the browser, one book with all its editions, a shelf for each genre, pages for authors and fetching through your own indexers. | [DerKezorm/nexbooks](https://github.com/DerKezorm/nexbooks) |
| [nextasks](templates/nextasks.xml) | Tasks for families and small groups on your own server: spaces with members, lists, due dates and repeats, tasks assigned to several people, reports by mail and notifications to the browser and the iPhone app. | [DerKezorm/nextasks](https://github.com/DerKezorm/nextasks) |
| [nextime](templates/nextime.xml) | A calendar for families and small groups on your own server: own and shared calendars, iCloud, Google and CalDAV in one place, and a CalDAV server for iPhone and Android. | [DerKezorm/nextime](https://github.com/DerKezorm/nextime) |
| [nexfolk](templates/nexfolk.xml) | Contacts for families and small groups on your own server: several address books per person, shared to read or to change, birthdays in view, and a CardDAV server for iPhone and Android. | [DerKezorm/nexfolk](https://github.com/DerKezorm/nexfolk) |
| [nexdesign](templates/nexdesign.xml) | Design graphics on your own server from a thousand templates: posts, flyers, cards, slides and moving pictures, shared with others and downloaded as an image, PDF, PowerPoint or video. | [DerKezorm/nexdesign](https://github.com/DerKezorm/nexdesign) |
| [nextrans](templates/nextrans.xml) | Hand over files for a while on your own server: drawers that expire by themselves, shared with accounts or through a link for guests, with a mailbox for people without an account and an app for iPhone and iPad. | [DerKezorm/nextrans](https://github.com/DerKezorm/nextrans) |
| [nexmark](templates/nexmark.xml) | Collect links in lists and know when a page, a price or a word on it changes, or when the page is gone; with a browser extension. | [DerKezorm/nexmark](https://github.com/DerKezorm/nexmark) |

## Installing from Community Applications

Open the **Apps** tab on your Unraid server, search for the app by name and click
**Install**. Nothing here needs to be downloaded by hand.

## Installing a template directly

If an app is not in Community Applications yet, you can add this repository under
**Apps → Settings → Template Repositories**:

```
https://github.com/DerKezorm/unraid-templates
```

## Reporting a problem

Template problems belong here in the [issue tracker](https://github.com/DerKezorm/unraid-templates/issues).
Problems with an app itself belong in that app's own repository: for Nexview that is
[DerKezorm/nexview/issues](https://github.com/DerKezorm/nexview/issues), for nexmail
[DerKezorm/nexmail/issues](https://github.com/DerKezorm/nexmail/issues), for nexdeck
[DerKezorm/nexdeck/issues](https://github.com/DerKezorm/nexdeck/issues), for nexpulse
[DerKezorm/nexpulse/issues](https://github.com/DerKezorm/nexpulse/issues), for nexbeat
[DerKezorm/nexbeat/issues](https://github.com/DerKezorm/nexbeat/issues), for nextrmnl
[DerKezorm/nextrmnl/issues](https://github.com/DerKezorm/nextrmnl/issues), for nexcrate
[DerKezorm/nexcrate/issues](https://github.com/DerKezorm/nexcrate/issues), for nexsift
[DerKezorm/nexsift/issues](https://github.com/DerKezorm/nexsift/issues), for nexcanvas
[DerKezorm/nexcanvas/issues](https://github.com/DerKezorm/nexcanvas/issues), for nexlore
[DerKezorm/nexlore/issues](https://github.com/DerKezorm/nexlore/issues), for nexbrand
[DerKezorm/nexbrand/issues](https://github.com/DerKezorm/nexbrand/issues), for nexdiary
[DerKezorm/nexdiary/issues](https://github.com/DerKezorm/nexdiary/issues), for nexpaper
[DerKezorm/nexpaper/issues](https://github.com/DerKezorm/nexpaper/issues), for nexbooks
[DerKezorm/nexbooks/issues](https://github.com/DerKezorm/nexbooks/issues), for nextasks
[DerKezorm/nextasks/issues](https://github.com/DerKezorm/nextasks/issues), for nextime
[DerKezorm/nextime/issues](https://github.com/DerKezorm/nextime/issues), for nexfolk
[DerKezorm/nexfolk/issues](https://github.com/DerKezorm/nexfolk/issues), for nexdesign
[DerKezorm/nexdesign/issues](https://github.com/DerKezorm/nexdesign/issues), for nextrans
[DerKezorm/nextrans/issues](https://github.com/DerKezorm/nextrans/issues), for nexmark
[DerKezorm/nexmark/issues](https://github.com/DerKezorm/nexmark/issues).

## Licence

MIT — see [LICENSE](LICENSE).
