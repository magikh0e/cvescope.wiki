# Configuration

One TOML file. Everything has a default except the inventory. The annotated example ships with
the package: `cvescope init` copies it, or read
[`cvescope/config.example.toml`](https://github.com/magikh0e/cvescope/blob/main/cvescope/config.example.toml).

## Secrets never go in the file

Every credential is read from a file holding just the secret, or from an environment variable:

```toml
token_file = "~/.secrets/pve-token"   # or token_env = "PVE_TOKEN"
password_file = "~/.secrets/pihole"   # or password_env
apikey_file = "~/.secrets/unifi-key"
key_file = "~/.secrets/opn-key"       # with secret_file
```

Putting `token = "..."` inline is refused on purpose. cvescope never prints secrets, never stores
them in its database, and never shows them on the page.

## Certificate pinning for self-signed gear

Appliances like Proxmox, OPNsense, UniFi and Pi-hole usually have self-signed certificates.
Pin each one once:

```bash
cvescope pin 192.168.1.10:8006
# pin_sha256 = "8a1f..."   compare this with the fingerprint in the device's own UI
```

```toml
pin_sha256 = "8a1f..."
```

The pin is checked before any credential is sent. A device with a proper certificate can use
`verify_tls = true` instead. With neither, cvescope refuses to connect. `allow_insecure = true`
exists, but don't use it with credentials.

When a device renews its certificate, the pin stops matching and that collector reports
`certificate pin mismatch`. Re-run `cvescope pin`, check the new fingerprint, update the config.

## Sections

```toml
data_dir = ""                 # default: user data dir (see Installation)

[tiers]
epss_watch_pct = 0.90         # EPSS percentile that lifts a match into "watch"
epss_jump = 0.25              # alert when a matched CVE's EPSS percentile rises this much

[sources]                     # all on by default
cvelist = true
kev = true
epss = true
metasploit = true
nuclei = true
exploitdb = true
github_poc = true             # needs git
distro = true                 # Debian/Ubuntu trackers, only for releases you run
distro_releases = []          # e.g. ["debian:12"] to fetch one no host reports

[[sources.local_archive]]     # optional: your own exploit / advisory folders
name = "my archive"
path = "~/exploits"
base_url = "https://example.org/exploits/"   # optional, makes the links clickable

[notify]                      # see Tiers and Alerts
min_tier = "act"

[serve]
host = "127.0.0.1"
port = 8096
allowed_hosts = []            # extra Host names if you bind wider (put auth in front!)

[[inventory]]                 # one block per collector, see Collectors
type = "static"
name = "Nextcloud"
vendor = "nextcloud"
product = "nextcloud server"
version = "30.0.4"
```

Keys every `[[inventory]]` block accepts: `name`, `aliases = ["vendor:product", ...]`,
`keywords = [...]` (used only for old CVEs whose records name no product), and `enabled = false`.

## Scheduling

Run `cvescope sync` every few hours.

Linux / macOS, cron:

```
0 */3 * * * cvescope sync >> ~/.local/share/cvescope/sync.log 2>&1
```

Windows, Task Scheduler:

```
schtasks /Create /SC HOURLY /MO 3 /TN cvescope-sync /TR "cvescope sync" /F
```

If you run from a checkout instead of `pip install`, set the task's "Start in" folder to the
repo and use `python -m cvescope sync`.

## Keeping the page private

`cvescope serve` binds to 127.0.0.1 and rejects requests whose Host header isn't the address it
serves on, which blocks DNS-rebinding tricks from other websites. The page is a list of what's
vulnerable in your network: if you bind it wider, add the names to `allowed_hosts` and put real
authentication in front of it.
