# Tiers and Alerts

## Tiers

Every match that isn't ruled out lands in one tier:

| Tier | What puts it there |
|---|---|
| **Act now** | Exploited in the wild (CISA KEV, or CISA SSVC "active"), a Metasploit exploit module, or a Nuclei template for a CVSS 7+ bug |
| **Watch** | Public exploit code (Exploit-DB, a GitHub PoC, your own archive), a Metasploit auxiliary module, a Nuclei template, SSVC "poc", or EPSS at or above `tiers.epss_watch_pct` (default top 10%) |
| **Info** | It matches, but nothing suggests anyone is using it |

The page shows act now and watch by default, and the "include info" box adds the rest.

A **check** on a distro or vendor build (a Proxmox kernel, the FreeBSD base, a package no tracker
answered) means "upstream says affected, the vendor may have patched it". Those only show up when
they reach **act now**, meaning real exploitation. A PoC or a high EPSS alone isn't enough.

EPSS and KEV describe the internet at large, not your network. A KEV entry for something only
reachable on your LAN is still worth patching, just maybe not tonight.

## The Changes feed

After the first sync, cvescope records events for the CVEs that touch your inventory:

- added to CISA KEV;
- a new Metasploit module, Nuclei template, Exploit-DB entry, GitHub PoC, or archive file;
- EPSS jumped by `tiers.epss_jump` or crossed into the watch percentile;
- CISA SSVC raised its exploitation rating;
- a new match (a new CVE, or a new item), or a match that went away after an upgrade;
- a fix shipped: a finding went from no fix yet (or no update planned) to fix available;
- an item entered the 90-day window before its release line's end of life, or passed it.

The **Changes** tab and `cvescope events` show them. **Out in the wild** shows recent KEV additions
and newly weaponized CVEs whether you run the product or not.

## Alerts

```toml
[notify]
min_tier = "act"          # act | watch | info
fixes_min_tier = "info"   # optional: "a fix is out now" alerts down to this tier (default: min_tier)
keyword_matches = false   # also alert on keyword-only matches
end_of_life = true        # "an item reached end of life (or will in 90 days)" alerts

[[notify.ntfy]]
url = "https://ntfy.sh/pick-a-long-random-topic"
# token_env = "NTFY_TOKEN"

[[notify.homeassistant]]
url = "http://homeassistant.local:8123"
token_env = "HASS_TOKEN"
service = "notify.mobile_app_your_phone"

[[notify.webhook]]
url = "https://hooks.example.org/cvescope"   # receives {"title": ..., "message": ...}
```

Each `sync` sends one message per channel covering the changes at or above `min_tier`, with the
CVE, the item, the tier and what changed. "A fix is out now" changes use `fixes_min_tier` when
it's set, so `fixes_min_tier = "info"` tells you about every update that clears a finding while
`min_tier` keeps the rest quiet. End-of-life changes aren't about a CVE, so no tier applies:
they get an "End of life:" line whatever `min_tier` says, unless `end_of_life = false`. Every
pending change is marked as handled after a run,
sent or not, so nothing piles up.

- `cvescope notify --test` sends one test message to every channel.
- `cvescope sync --dry-run` prints what it would send and leaves the changes pending.
- With no channels configured, alerts print to the console.

## Reports

`cvescope report --format html|md|csv|json` writes everything in one document: counts,
findings with their reasons, fixes and fix state, every host, the changes of the last `--days`,
acknowledgements with notes, and blind spots. `--host` keeps one host, `--tier info` lists info
too, and `--out ~/reports/cvescope-%Y-%m-%d.html` takes date codes for a scheduled weekly copy.
The page's **report** links (next to the filters) produce the same for the host and tiers on
screen. The HTML report has no scripts and prints to PDF; CSV cells can't start a formula.

## Acknowledging what you've handled

Some act-now entries are things you've already dealt with: a fix Microsoft made opt-in that
you've turned on, a service you've firewalled off, an upgrade that's booked. Acknowledge them
and they leave act now, watch, the counts and the alerts:

```
cvescope ack CVE-2013-3900 --item pc1 -m "applied the opt-in fix"
cvescope ack CVE-2024-23897 -m "CLI disabled, upgrading Saturday" --days 7
cvescope acks              # what's acknowledged, and whether it still holds
cvescope unack CVE-2024-23897
```

Or open the CVE on the page and use **Acknowledge** under "Your inventory". Without `--item`,
`ack` covers every item the CVE shows up on, and it takes several CVE IDs at once.

To acknowledge many at once on the page, tick the boxes next to the matches (or "select all
shown" after narrowing the list with the host picker or the text filter), add one note and an
optional end date, and press **Acknowledge**. "Remove acknowledgement" does the reverse for the
ticked ones that are acknowledged, and the confirmation has an **undo**. Only the rows on
screen can be ticked, so a filter change never acknowledges something you can't see.

An acknowledgement comes back by itself when its end date passes (the end date is optional), or
when the evidence gets worse than it was when you acknowledged it: a higher tier, a new kind of
exploitation evidence (added to KEV, a first Metasploit module, SSVC raised), or a **check**
that turns out **affected**. The page and `cvescope report` then show it again with the reason.
More of the same evidence (another GitHub PoC, EPSS moving within its tier) and a new version
of the item, such as a monthly Windows build, don't bring it back. Each acknowledgement and
removal is kept in the CVE's history. "Show acknowledged" on the page lists the hidden ones.
