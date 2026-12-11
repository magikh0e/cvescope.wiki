# Matching and Statuses

Each CVE record lists the vendor, product and version ranges it affects. cvescope matches your
items against those names (and the CPEs CISA's Vulnrichment adds), then checks your version
against the ranges.

## The four statuses

| Status | Meaning |
|---|---|
| **affected** | Your version is inside an affected range. |
| **check** | The product matches but the record can't settle your version, or it's an appliance or distro package whose fixes may be backported and no tracker answered. Look it up with the vendor. |
| **not_affected** | Your version is outside every affected range. Kept for the record, counted as "ruled out" on the page. |
| **keyword** | An old CVE whose record names no product mentions your item in its text. Low confidence, hidden unless you ask (`report --keyword`, or the checkbox on the page). |

## Is there a fix?

Status says whether a finding applies; the **fix** state says what you can do about it. It
comes from the same vendor data, and the page filters and groups by it (reports list it too):

| Fix | Means | Read from |
|---|---|---|
| **available** | The vendor shipped a fixed build: update (or reboot, for a Proxmox kernel already installed) | Debian/Ubuntu fix newer than installed, VuXML or OSV "fixed in", every Proxmox PSA, and for apps nobody backports to, the release the CVE record names as fixed ("< 3.5.10"), once that release is out |
| **not yet** | No fix released, or the vendor hasn't decided | Debian/Ubuntu open, postponed, queued for a point release, not triaged; a fixed release a CVE record names that isn't out yet |
| **not planned** | The vendor plans no update for this release | "no security update planned", "won't fix it", out of security support |
| **not known** | No vendor patch data | Upstream ranges that name no fix, backported distro packages no tracker answered, keyword matches |

Often most "info" findings are **not yet**: Debian or Ubuntu knows about the bug and hasn't
shipped a fix. **available** is the list an update clears.

A CVE record can name its fix before the release ships: OpenSSL's records said "fixed in
3.5.10" while 3.5.9 was still the newest 3.5 release. cvescope checks the release a record (or
VuXML) names against [endoflife.date](https://endoflife.date/)'s newest release on that line.
Until it's out, the finding reads "fixed in 3.5.10 (not released yet per endoflife.date: the
newest 3.5 release is 3.5.9)" and counts as **not yet**; when it ships, it turns **available**
and that's a "fix available" change. This covers the products endoflife.date lists with a CPE
name (OpenSSL, OPNsense, the Linux kernel, nginx, PHP, ...); for the rest, a named fix counts
as out.

## End of life

A release line past end of life gets no more fixes, so a clean CVE list for it doesn't mean
much: the next bug stays open. The same endoflife.date data says when each line stops getting
fixes, and an item on one that has (or will within 90 days) says so under its name on the page,
linked to the product's endoflife.date page, and in a report's **End of life** section:

- "OpenSSL 3.0 reached end of life on 2026-09-07: no more fixes; Premium support is still offered"
- "OPNsense 26.1 reaches end of life on 2027-01-31 (in 74 days)"

Distro and vendor builds are left out (Debian's or Ubuntu's packages, a Proxmox kernel): the
distro keeps patching its build after upstream stops, so upstream's date doesn't apply to it.
Items whose version isn't on a line endoflife.date lists aren't judged, and "soon" is only said
when a newer line exists to move to: a product's newest line is always close to its end of life
when the cycles are short (Chrome ships every four weeks).

Reaching end of life is also a change: when an item enters the 90-day window and again when it
passes the date, **Changes** lists it ("OPNsense: OPNsense 26.1 reaches end of life on
2027-01-31 (in 74 days)"), and so do reports and alerts. The first sync after upgrading only
notes where things stand, so it doesn't list everything that's already past end of life.

## Debian and Ubuntu: the distro decides

Distros backport fixes without changing the upstream version, so `openssh 1:9.6p1-3ubuntu13.5`
can be patched against a CVE whose upstream range says 9.6p1 is affected. For Debian and Ubuntu,
cvescope asks the distro's own data instead:

- **Debian**: the Debian security tracker's own JSON (the data its web pages show).
- **Ubuntu**: Canonical's per-release package OVAL.

Both say, per source package and release, which build fixed each CVE. cvescope compares that with
the installed build using dpkg's own version ordering. A few rules:

- The fix is older than or equal to your build → **not_affected**.
- The fix is newer than your build → **affected**. The reason notes Ubuntu Pro/ESM when the fix
  ships only there.
- The distro lists it with no fix yet → **affected**. For Debian the reason says why there's no
  update when the tracker does: "no security update planned: Minor issue", "postponed by
  Debian", "a fix is queued for the next point release".
- Debian marks it not-affected for your release (the vulnerable code never shipped in it) →
  **not_affected**.
- Debian rates it "unimportant" (not patched by design) → **not_affected**.
- The distro hasn't decided yet (Debian "undetermined", Ubuntu "may need fixing") → **check**.
- The tracker doesn't list it for that package at all → **not_affected**, unless the CVE is under
  two weeks old and may not have been triaged yet. For Ubuntu, `sources.ubuntu_lookup = true`
  asks Ubuntu's CVE tracker about those fresh ones instead of waiting: not-affected settles it,
  untriaged stays **check** with "hasn't decided yet (not triaged)".

This applies to `dpkg` items with os-release, osquery `deb_packages`, and Debian/Ubuntu VMs found
through Proxmox. Only the releases your inventory runs are downloaded.

## FreeBSD and OPNsense: VuXML decides what it lists

OPNsense builds its packages from FreeBSD ports, and FreeBSD's VuXML (the database `pkg audit`
reads) lists the affected version ranges per package. cvescope compares the exact package build
(`openssl35 3.5.9`, `dnsmasq 2.93,1`) and the base release (`15.1-RELEASE-p6` as `15.1_6`) with
those ranges, using pkg's own version ordering (epoch, version, port revision):

- Inside a range → **affected**, with the fixed build in the reason.
- Listed but outside every range → **not_affected**.
- Not listed → the upstream answer stands. VuXML doesn't cover every CVE, so silence isn't proof.

OPNsense's `openssl35` is checked against VuXML's `openssl` entries (FreeBSD ports' OpenSSL 3.5).
FreeBSD VMs found through Proxmox get the base-release check as well.

## Home Assistant Core: its own advisories decide

Home Assistant's GitHub security advisories reach OSV.dev under PyPI `homeassistant`, each listing
every release it affects. For each CVE an advisory names:

- Your release is listed → **affected**, with the advisory, the fixed release, and "update
  available" when Home Assistant offers one.
- It isn't → **not_affected**. This also settles keyword-only matches the advisories cover.

CVEs no advisory names keep the upstream answer.

## SBOM packages: their ecosystem's advisories decide

Language packages from an SBOM (PyPI, npm, Maven, Go, crates.io, RubyGems, NuGet, Packagist,
Hex, Pub) work the same way, with their ecosystem's advisories on OSV.dev. Many advisories have
one affected range per release line; the installed version is checked against all of them, and
the reason names the fix for its own line ("fixed in 2.15.0, installed 2.14.1"). Debian and
Ubuntu packages in an SBOM go to the distro tracker, and components with a CPE are matched
against the CVE List like any other item.

## Proxmox VE: its own advisories decide

Proxmox's security advisories (PSAs, posted in its forum) name the fixed package builds, often
one per release line ("pve-manager >= 8.2.7" for PVE 8, "7.4-19" for PVE 7). For every CVE a
PSA names, compared with the host's own package builds:

- Older than the fix for the host's release line → **affected**.
- Not older, or the host runs a newer release than every line the PSA fixes → **not_affected**.
  Fixes tagged for other lines are set aside, because a package's version scheme can change
  between releases.
- Kernels compare per series (7.0, 6.17, ...) against the **running** kernel. A fixed kernel that's
  installed but not booted still counts as affected, and the reason says to reboot.

PSAs that name no CVE (most of them) are findings of their own, under their PSA ID.

## Findings without a CVE ID

Advisories that never got a CVE are kept under their own ID: Proxmox PSAs (`PSA-2026-00100`),
GitHub advisories (`GHSA-xxxx-xxxx-xxxx`) and other OSV.dev entries (`PYSEC-`, `GO-`, `RUSTSEC-`,
`MAL-` for malicious package releases). They're matched, ranked, acknowledged and alerted on
like CVEs; the page links each to its source, and search finds them by ID. With no KEV,
Metasploit or EPSS data behind them they rank as info. An advisory that has a CVE is always shown
under the CVE, and a PYSEC or GO copy of a GitHub advisory files under the GHSA.

## Records with no versions: NVD

Some records name your product but give no usable versions. If you turn on the optional NVD
lookup ([Data Sources](Data-Sources#optional-nvd-lookup)), cvescope uses NVD's CPE ranges for
those before guessing from the description. Your version inside a range → **affected** (still
**check** for a backported build), outside every range → **not_affected**, and the reason says
the answer came from NVD.

## Version formats it copes with

CVE records spell versions every which way. cvescope handles:

- ranges with `lessThan` / `lessThanOrEqual`, including wildcards like `6.1.*`;
- free text: "before 2.4.60", "1.0 - 1.5", "2.1 and earlier", "Linux Kernel <= 3.1";
- OpenSSL's "Fixed in OpenSSL 1.1.1g (Affected 1.1.1d-1.1.1f)";
- product-prefixed versions like `openssl-1.1.0a`;
- FreeBSD patch levels (`14.3-RELEASE` before `p7`);
- CISA's ADP data, which splits one product into many single-range entries (they're merged
  before evaluation);
- CNAs that set `defaultStatus: affected` next to a single "below the fix" range (read as
  "older than the fix", not "every other version").

Apps that update themselves (Chrome, Edge, Firefox, Thunderbird, VS Code, Signal, Telegram,
Bitwarden) get one more rule: a record with no version data that's more than a year old counts as
**not_affected**, since any build that's still updating is long past it.

When a record has no version data at all, cvescope reads the description. If every version named
next to the product is older than yours ("OpenSSL 1.0.1 before 1.0.1g"), the CVE is ruled out.
Open-ended wording ("and later", "since") stays **check**.

## Aliases: how names line up

Match quality depends mostly on aliases: how CVE records spell your product. An alias is
`vendor:product`, normalized (lowercase, punctuation becomes spaces):

- `apache software foundation:apache http server`
- `*:redis` matches any vendor;
- `ubiquiti:unifi network*` is a prefix match.

The built-in aliases live in
[`cvescope/collectors/packages.py`](https://github.com/magikh0e/cvescope/blob/main/cvescope/collectors/packages.py).
Add your own per item:

```toml
[[inventory]]
type = "static"
name = "Gitea"
version = "1.21.4"
aliases = ["gitea:gitea"]
```

`cvescope show CVE-YYYY-NNNNN` prints the record's affected entries next to the matches, which
is the quickest way to see why something did or didn't line up. If an alias is wrong or missing,
[open a wrong-match issue](https://github.com/magikh0e/cvescope/issues/new?template=1-wrong-match.yml).
