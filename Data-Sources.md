# Data Sources

cvescope downloads public feeds at run time and keeps them in its local database. It doesn't
redistribute any of their data; each feed keeps its own terms.

| Feed | What it adds | Size / cadence |
|---|---|---|
| [CVE List](https://github.com/CVEProject/cvelistV5) | Every CVE record, including CISA Vulnrichment (SSVC, CPEs, CVSS) | ~660 MB once, then hourly or end-of-day delta zips |
| [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) | Confirmed exploitation in the wild | ~2 MB, fetched only when it changes |
| [FIRST EPSS](https://www.first.org/epss/) | Daily probability of exploitation in the next 30 days | ~3 MB a day |
| [Metasploit](https://github.com/rapid7/metasploit-framework) module metadata | Weaponized exploits and scanners | ~11 MB, only when it changes |
| [Nuclei templates](https://github.com/projectdiscovery/nuclei-templates) `cves.json` | Mass-scannable checks | ~2 MB |
| [Exploit-DB](https://gitlab.com/exploit-database/exploitdb) index | Published exploit code | ~10 MB |
| [PoC-in-GitHub](https://github.com/nomi-sec/PoC-in-GitHub) | GitHub repos claiming a PoC (metadata only) | ~85 MB shallow clone, needs git |
| Your own folders | Any file that mentions a CVE ID | Local; only new files after the first scan |
| [Debian security tracker](https://security-tracker.debian.org/) JSON | Fixed package version per CVE per Debian release | ~15 MB, only if you run Debian |
| [Ubuntu OVAL](https://security-metadata.canonical.com/oval/) | Fixed package version per CVE per Ubuntu release | ~2 MB per release you run |
| [Ubuntu CVE tracker](https://ubuntu.com/security/cves) (optional) | Ubuntu's answer for fresh CVEs its OVAL doesn't list yet | One small cached request per fresh CVE; off unless `sources.ubuntu_lookup = true` |
| [FreeBSD VuXML](https://vuxml.freebsd.org/) | Affected package builds and base-system patch levels (what `pkg audit` reads) | ~1.4 MB, only if you run OPNsense or FreeBSD |
| [OSV.dev](https://osv.dev/) | Advisories for Home Assistant Core and every SBOM language package (PyPI, npm, Maven, Go, ...), with the affected releases | One batch query per sync plus new or changed advisories, only if you have those |
| [Proxmox VE advisories](https://forum.proxmox.com/threads/proxmox-virtual-environment-security-advisories.149331/) | Fixed package builds per Proxmox security advisory (PSA) | The forum thread once (~6 pages), then its last page, only if you run Proxmox VE |
| [endoflife.date](https://endoflife.date/) | The newest release and end-of-life date of each release line: a fix a CVE record names before it ships reads as not out yet, and items on a line past end of life say so | ~320 KB gzipped, only when it changes |

The page's **Data sources** list links each feed, and the CVE detail and every report say which
sources the data came from.

## Optional: NVD lookup

The NVD isn't a feed here. Its analysis backlog means it often lags the CVE List itself. It does
help with one thing: some CVE records carry no usable version data (old MITRE-era records, vendors
that list only their own rebuilds), while NVD's analysts add CPE ranges with exact fixed versions.

With `[nvd] enabled = true`, cvescope asks NVD about those records after each match, but only for
matches that are still **check** and showing up in act now or watch, then matches again with the
ranges. It's off by default because each lookup tells NIST a CVE ID you care about.

This product uses the NVD API but is not endorsed or certified by the NVD. (With the lookup on,
the page's data sources list and every report carry this notice, as NVD's terms ask.)

- Without an API key NVD allows 5 requests per 30 seconds, so 40 lookups take about 4 minutes.
  A key (`api_key_env` or `api_key_file`) raises that tenfold. A rejected key falls back to
  keyless for that run.
- `max_per_run` (default 40) caps lookups per sync.
- Answers are cached. One with no ranges yet is asked again after 7 days, the rest after 60.

## GitHub PoCs are never fetched

Fake proof-of-concept repos that drop malware on whoever runs them are a long-running trick.
cvescope lists PoC repos from the index's metadata and flags the usual tells: no stars or forks,
no description, a pitch to download a release or make contact, created within two days of
disclosure. It never clones or opens them. Read the code first, and run it only in a throwaway VM.

## Keeping current

`cvescope sync` applies whatever changed since the last run: CVE List deltas, a new KEV catalog,
today's EPSS scores, and so on. `cvescope status` shows when each feed last succeeded and any
error. `cvescope sync --only kev,epss` refreshes just those feeds, and `--rebaseline` re-imports
the full CVE List.
