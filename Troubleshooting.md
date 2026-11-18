# Troubleshooting

Start with `cvescope status` (feed health) and `cvescope inventory -v` (each collector, with a
traceback when one fails). `cvescope sync -v` does the same for the feeds.

### `set pin_sha256 or verify_tls = true`

The collector talks HTTPS to a device and you haven't said how to trust its certificate. Run
`cvescope pin host:port`, compare the fingerprint with the one in the device's UI, and add
`pin_sha256`. See [[Configuration]].

### `certificate pin mismatch for <host>`

The device's certificate changed, usually a renewal. Re-run `cvescope pin`, check the new
fingerprint against the device, and update the config. If you didn't renew anything, find out
why before you trust the new one.

### `put token in token_file or token_env, not inline in the config`

Secrets can't live in the config file. Move the value to a file (one line) or an environment
variable and point at it.

### A collector shows "collector failed: last known version"

The device was unreachable or refused the credentials, so cvescope kept the versions from the
last good run. `cvescope inventory -v` shows the error.

- **Pi-hole:** `Pi-hole login failed` means the password file is wrong. An app password works.
- **Home Assistant:** the OS, Supervisor and add-on versions come from update entities. If they're
  missing, check that the token's user can see the `update.*` entities. On Proxmox, the guest
  agent reports Home Assistant OS anyway.
- **Proxmox guests without an OS:** the QEMU guest agent isn't installed or running in that VM.
  Containers never report a version; add a `dpkg` collector for them.

### `osqueryi not found`

Install osquery, or set `osqueryi = "/path/to/osqueryi"` in the block. cvescope looks on PATH
and in `C:\Program Files\osquery`, `/usr/local/bin` and `/opt/osquery/bin`.

### Lots of "check" on a Debian or Ubuntu host

The `dpkg` command needs the os-release part, so cvescope knows the release and can ask the
distro's tracker. Use the full command from [[Collectors]], then run `cvescope sync` (the tracker
for that release downloads on the next sync).

### A Docker container is listed but never matches

Its tag floats (`latest`, `stable`) and the image has no version label. Pin a version tag.

### `no matches (no CVE records yet: run cvescope sync with cvelist enabled)`

The CVE List hasn't been imported. Run `cvescope sync` and let the first download finish.

### `no delta for <date>; run cvescope sync --rebaseline`

cvescope was off long enough that the daily CVE List deltas it needs are gone. `--rebaseline`
downloads the full snapshot again.

### The page shows a red "last sync" banner

The last full sync is older than `serve.stale_after_hours`, or none has run since you upgraded.
Check the scheduled task (`Get-ScheduledTaskInfo cvescope-sync` on Windows, the cron log
elsewhere) and the end of the sync log. An amber banner means the last sync ran but a feed or
collector failed; it names which one, and `cvescope inventory -v` or `cvescope sync -v` shows why.

### `another sync is running; not starting a second one`

Another `cvescope sync` holds the lock: the schedule, a terminal, or the page's **sync now**
button. Let it finish. The lock belongs to the running process and goes away when it ends,
even if it crashes, so there's no lock file to delete. If no sync is running and you still see
this, check for a hung `cvescope` process (Task Manager, or `ps aux | grep cvescope`).

### "sync now" shows `sync failed`

The strip under the header shows the exit code and the last line the sync printed; hover it
for more. The full output is in `sync-web.log` in the data directory. A run that fails before
the log opens (a broken config, say) leaves its message in `sync-web.err` next to it.

### The page says `bad host`

You opened it under a name it doesn't serve: it only answers on 127.0.0.1 and localhost by
default. If you deliberately bound it wider, add the name to `serve.allowed_hosts`, and put
authentication in front of it.

### The first sync sent no alerts

That's by design: every feed's first load counts as history. Alerts start with the next change.

### A CVE matched wrongly or was missed

Run `cvescope show CVE-YYYY-NNNNN` to see the record's affected entries and the reason cvescope
gave, then [open a wrong-match issue](https://github.com/magikh0e/cvescope/issues/new?template=1-wrong-match.yml).
Product, version and CVE ID are enough: leave out hostnames and IPs.
