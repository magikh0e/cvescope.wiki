<p align="center"><img src="https://raw.githubusercontent.com/magikh0e/cvescope/main/assets/logo-512.png" width="180" height="180" alt="cvescope logo: a mint targeting reticle over a grid of dim dots"></p>

# cvescope

The CVEs that hit the gear you actually run, ranked by whether anyone is exploiting them.

cvescope reads the versions of your firewall, hypervisors, DNS boxes, containers, desktops and
apps, matches them against the full CVE List, and ranks what's left by real-world evidence:
CISA KEV, EPSS, Metasploit, Nuclei, Exploit-DB and public PoCs. It runs on your own machine,
needs no account or API key, and never scans anything.

This wiki is the reference. The [README](https://github.com/magikh0e/cvescope#readme) is the
short tour, and the [write-up](https://magikh0e.pl/pubCode/cvescope.html) is the why.

## Pages

| Page | What's there |
|---|---|
| [[Installation]] | Installing, the first sync, the demo network, disk use |
| [[Configuration]] | Where the config lives, secrets, certificate pinning, scheduling |
| [[Collectors]] | Every inventory source with a working example |
| [[Matching and Statuses]] | How a version becomes affected, check, not_affected or keyword |
| [[Tiers and Alerts]] | Act now, watch, info, the Changes feed, ntfy / Home Assistant / webhooks |
| [[Data Sources]] | The feeds cvescope downloads, their sizes and cadence |
| [[Troubleshooting]] | The errors people actually hit, and the fixes |
| [[Contributing]] | Adding aliases, collectors and version-format fixes |

## Help and feedback

- Questions: [Discussions → Q&A](https://github.com/magikh0e/cvescope/discussions/categories/q-a)
- A CVE matched wrongly or was missed: [open a wrong-match issue](https://github.com/magikh0e/cvescope/issues/new?template=1-wrong-match.yml)
- A security problem in cvescope itself: [report it privately](https://github.com/magikh0e/cvescope/security/advisories/new)

Please keep hostnames, IPs and tokens out of anything you post. A product, a version and a CVE
ID are all anyone needs.
