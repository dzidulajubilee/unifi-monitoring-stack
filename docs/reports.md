# Reports and the portal

The `reporter` service makes PDF reports about the network and serves a small web portal at
`https://<server>:8088`. Sign in with a Grafana account; Grafana admins also see **Settings**.

## What a report contains

Every report is made in two versions from the same data:

- **Full report**: every section ticked for it under Settings → What to include.
- **Summary**: the sections ticked for the summary (by default the first page: summary, needs attention,
  headline numbers, throughput chart).

*Needs attention* in each version warns only about the sections ticked for that version, and names what to
act on: the device, access point, internet line or address. The summary sentences cover everything ticked for
either version.

| Section | What it shows |
|---|---|
| Summary | Plain-language sentences and *Needs attention* |
| Headline numbers | Data downloaded, peak devices, blocks, threats, with the change from the previous period |
| Internet throughput | Download and upload over the period |
| Trends | Six key figures for this period and the 7 weeks, 5 months or 3 quarters before it |
| Internet and gateway | Data used, latency, gateway CPU, memory, temperature |
| Internet lines and quality | Per line: active or backup, availability, outages, ISP latency and packet-loss events, speed tests |
| Devices | Devices online, the ten that used the most data, and devices by network (peak, average and different devices, with the change from last time) |
| Access points | Traffic, clients, Wi-Fi experience, channel use per access point |
| Applications | Share of traffic per application and category (needs DPI) |
| Wi-Fi experience and stability | Satisfaction, weak-signal devices, band split, disconnections, roaming, channel changes |
| Firewall and security | Blocks, top rules and sources, threats, admin logins |
| Threats blocked | Each intrusion-prevention event |
| DNS filtering | Per Pi-hole or Technitium server: queries per day, share blocked, cache use, failed lookups, top domains, blocked domains and devices (optional, see below) |
| Maintenance | Access point and switch firmware, console storage, address pools, fibre modules |
| Changes and events | Firewall changes by admins |

When a Grafana address is set (Settings → What to include → *Link to Grafana*), section headings, devices and
access points in the PDF link to the matching dashboard, set to the report's dates.

**Report look** (Settings) sets the colour of charts and links: Blue (the default), Teal, Green, Indigo, Amber
or Graphite. Paper, text and greys stay the same in all of them. An optional logo (PNG, JPEG or SVG up to 1 MB)
goes at the top right of the first page, scaled to fit 45 × 14 mm; a wide logo on a transparent background works
best. A new colour or logo applies to reports made after the change.

## DNS filtering (optional)

Add a Pi-hole (version 6) or Technitium DNS Server under Settings → **DNS servers** and the reports get a *DNS
filtering* section for each server, which you can then tick for either version under What to include. The figures
are read from the server when a report is made, from the history it keeps itself, so nothing else needs to run.

| Server | Address | Password |
|---|---|---|
| Pi-hole v6 | Its web interface, e.g. `http://10.0.0.53` | An app password, made as below |
| Technitium | With its port, e.g. `http://10.0.0.53:5380` (if it redirects to HTTPS on 53443, tick the certificate option) | An API token: Administration → Sessions → Create Token, for a user that can view the dashboard. If it can also view settings, the report can tell blocked answers apart from names that don't exist |

**Making a Pi-hole app password.** The reports sign in with an app password, not the password you use to log in.
Pi-hole creates and saves it like this:

1. Log in to Pi-hole's web interface and open **Settings → Web interface / API**.
2. Switch the toggle at the top right of the page from **Basic** to **Expert**, so the button below appears.
3. Click **Configure app password**. Pi-hole shows a new random password, and under it the password's hash.
4. Copy the **password**. The hash is what Pi-hole keeps for itself; the reports can't sign in with it.
5. Click **Enable new app password**. This is the step that saves it: closing the window instead throws it away,
   and the reports then fail to sign in. Pi-hole may log you out of its web interface; log back in as usual.
6. In the reports' Settings → **DNS servers**, paste the password into *App password or API token*, click
   **Test**, then **Save settings**.

Pi-hole shows the password only once. If it's lost, repeat these steps; the new password replaces the old one,
so update it in the reports' Settings too. Making a new one doesn't change the password you log in with.

Use **Add DNS server** for each one; **Test** checks a server without saving anything, and Save settings
keeps the changes. The switch next to the heading turns the whole section off without forgetting the servers.
Tick *Don't check the HTTPS certificate* for a server with a self-signed certificate. Passwords and tokens are
kept in `settings.json` and never shown again.

- **Device names.** Both servers only know addresses, and leases move addresses between devices, so a device is
  named from UniFi only when it alone used that address during the period; otherwise the list says *More than one
  device*. With UniFi data for less than 95% of the period, the list shows addresses only. If one device asks for
  everything, that's usually the gateway forwarding DNS for the network; point DHCP at the DNS server instead.
- **The servers' own queries** (from 127.0.0.1, e.g. a health check) are left out of every figure; the section
  note says how many.
- **History.** Pi-hole keeps 91 days by default (`database.maxDBdays`), enough for weekly and monthly reports.
  Quarterly reports need 185 days to compare with the whole previous quarter; the report notes when a server holds
  less than the period.
- **Needs attention** warns when a server can't be read, when the share blocked rises by more than 10 points on the
  previous period, when more than 2% of lookups fail (Technitium) and when Pi-hole's blocklists are over 14 days old.

## When reports are made

Weekly reports cover Monday to Sunday, monthly a calendar month, quarterly a calendar quarter, all in the time zone
set in Settings. The scheduler makes each one at the send hour (07:00 by default) after its period closes and
emails each version to its own recipient list. It never back-fills periods that ended before it first started.

Anyone signed in can also make a report for the last or previous week, month or quarter, or for any dates.
Grafana admins can email it too, to any address; other users only save and download it, since a report holds the
network's client names, addresses and logs. The email server's certificate is checked unless *Check the mail
server's certificate* is unticked in Settings (for an internal server with a self-signed one). Reports are kept in `reporter/out/`.

There's one copy per period: making a report for a period that already has one replaces it, and the list of
saved reports shows who remade it ("remade by Ama"). A report made by hand doesn't affect the schedule: the
scheduled email still goes out at the send hour, and deleting a report never sends it again.

## Command line

```bash
docker compose exec reporter python report.py run weekly                 # last complete week, emailed per Settings
docker compose exec reporter python report.py run monthly --end 2026-10-31 --no-email
docker compose exec reporter python report.py run custom --start 2026-11-01 --end 2026-11-07
```

## Where things are kept

`reporter/out/` holds the reports and the portal's state: `settings.json` (including the SMTP password, readable
by the container only), the logo if one is uploaded (`logo.png`, `logo.jpg` or `logo.svg`), notifications,
`scheduled.json` (the periods the schedule has sent), `made.json` (who made each report) and the portal's
session key. Back it up with the rest of the stack.

For how each figure, comparison and warning is worked out, see [how the reporter works](how-reports-work.md).

## Things UniFi doesn't tell UnPoller

On UniFi OS consoles UnPoller can't read automatic-backup status, UniFi OS / Network update availability or the
console's own firmware state, so the report leaves them out; check them in UniFi. See
[data notes](data-notes.md) for the other quirks the report works around.
