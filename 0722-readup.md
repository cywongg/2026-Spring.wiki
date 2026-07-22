~~~
# Troubleshooting Grafana/Mimir/Loki/Alloy Boot Issues — A Beginner's Walkthrough

## Part 1: Background — what's actually going on when a service "starts"

Before touching commands, it helps to know what systemd is doing under the hood.

**systemd** is the program on Linux that boots your machine. It doesn't just run one big script — it manages a pile of small definitions called **units**. Each of your programs (Grafana, Mimir, Loki, Alloy) has a unit file, usually a `.service` file, that tells systemd three things: how to start the program, what it should wait for before starting, and what to do if it crashes.

A unit file looks like this:

```
[Unit]
Description=Grafana instance
After=network.target

[Service]
ExecStart=/usr/sbin/grafana-server
Restart=no

[Install]
WantedBy=multi-user.target
```

Three sections matter:

`[Unit]` — ordering and dependency info. `After=X` means "don't even try to start me until X has been told to start." Important: this does **not** mean X is actually ready — just that systemd has issued the start command for X. This distinction is the root of most of your "sometimes it works" pain, explained below.

`[Service]` — how to actually run it, and crucially, what to do if it dies. If there's no `Restart=` line (or it says `Restart=no`, which is the default for many packaged units), a crash just leaves the service dead forever until someone manually restarts it.

`[Install]` — this is what `systemctl enable` reads to decide whether the service should be started automatically at boot. A service can be running right now but not "enabled," meaning it won't come back after a reboot.

Two commands you'll use constantly:

`systemctl start X` — start it right now.
`systemctl enable X` — make it start automatically on every future boot. These are independent — a service can be enabled but not currently running, or running but not enabled.

## Part 2: You actually have two separate problems

"Sometimes works, sometimes doesn't at boot" and "goes up, then dies later" are almost never the same root cause. Treat them separately.

**Problem A — flaky at boot (race condition).** This means: at boot, systemd starts things in an order, but "started" isn't "ready." Grafana's process might launch a fraction of a second before Mimir or Loki are actually accepting network connections, or before the network interface even has an IP address yet. Whether this fails depends on how fast each program happens to initialize on that particular boot — hence "sometimes." This is a timing problem, not a config typo.

**Problem B — runs fine, then dies after a while.** This is not a race condition (the race would already be over by then). It's almost always one of: the process crashed and nothing restarted it, or the Linux kernel killed it to free memory (called an "OOM kill," explained below).

## Part 3: Diagnosing Problem A (flaky boot)

Step 1. Reboot the machine (or wait for the next natural failure) and immediately after, run this to see everything that happened during that boot for these four services, in time order:

```
journalctl -b -u grafana-server -u alloy -u mimir -u loki --no-pager
```

`-b` means "since last boot." `-u` picks a specific unit's logs. Reading multiple `-u` flags together interleaves them by real timestamp, so you can literally watch the sequence of who started when and who failed to connect to whom.

Step 2. What you're looking for: any line mentioning "connection refused," "no such host," "dial tcp," or similar, especially in Grafana's or Alloy's log, pointing at Mimir's or Loki's address. That's the smoking gun — it means Grafana/Alloy tried to talk to a service that wasn't listening yet.

Step 3. Also check whether each service is actually set to auto-start at all, since intermittent behavior sometimes has a boring explanation — it was never reliably enabled:

```
systemctl is-enabled grafana-server alloy mimir loki
```

Each should print `enabled`. If any prints `disabled` or `static`, that one won't come back on its own after a reboot — someone (or some other script) has been starting it manually, inconsistently.

## Part 4: Diagnosing Problem B (dies later)

Step 1. Right after you notice Grafana is down, before restarting it, run:

```
systemctl status grafana-server
```

Look at the line near the top that says something like "Active: failed" or "Active: inactive (dead)," and below that a line like "Main PID: 1234 (code=killed, signal=KILL)" or "code=exited, status=1." That phrase tells you the difference between a crash (exited with an error code) and a kill (something external terminated it).

Step 2. If it says `code=killed`, check if the kernel's out-of-memory killer did it. In plain terms: when a Linux machine runs out of RAM, instead of letting everything freeze, the kernel picks a process and force-kills it to free memory immediately. Mimir and Loki are the most memory-hungry of the four and are common triggers, but the kernel's choice of victim isn't always the biggest offender — sometimes it's Grafana that gets killed even though Mimir was the one ballooning. Check for this with:

```
dmesg -T | grep -i "out of memory"
journalctl -k --no-pager | grep -i "killed process"
```

If you see a line naming grafana-server (or any of the four), that confirms OOM kill. The fix there is either more RAM, or memory limits/tuning on Mimir and Loki so they don't consume everything.

Step 3. If it wasn't OOM (nothing in those logs), look at Grafana's own log around the time it died:

```
journalctl -u grafana-server --no-pager -n 200
```

`-n 200` shows the last 200 lines. Look for a stack trace, a panic, or a repeated error right before it stops logging entirely.

## Part 5: Fixing Problem A — make boot ordering actually reliable

The fix for a race condition is to make dependent services wait for real readiness, not just "started." Two levels of fix, in increasing order of effort:

**Cheap fix — wait for the network to be actually online**, not just the interface existing. Edit each unit (see "how to edit a unit file safely" below) so `[Unit]` has:

```
After=network-online.target
Wants=network-online.target
```

`network-online.target` is a special systemd target that doesn't complete until the network is genuinely usable (DNS resolves, interface has an address), unlike plain `network.target` which fires the moment the network stack begins initializing. This alone fixes a lot of "sometimes on boot" flakiness, because a lot of it is the network simply not being up yet.

**Real fix — make Grafana/Alloy actually wait for Mimir/Loki to accept connections**, not just for their unit to have been started. systemd's `After=` cannot express "wait until the HTTP port responds," only "wait until the other unit was told to start." For genuine readiness-waiting you need one of:

- A small wrapper script in `ExecStartPre=` that loops calling `curl` against Mimir/Loki's health endpoint until it gets a 200, then exits, letting the real `ExecStart=` proceed. This is the standard systemd pattern for this exact problem.
- Or simpler in practice: give the dependent service a generous `Restart=on-failure` with `RestartSec=5` (see Part 6) and accept that it may fail once at boot but self-heal within seconds. For a monitoring stack (not something serving live user traffic), this is usually good enough and much less work than writing readiness scripts.

## Part 6: Fixing "no auto-restart on crash"

For every one of the four services, you want a restart policy so a crash doesn't mean permanent downtime. In `[Service]`, add:

```
Restart=on-failure
RestartSec=5
```

`Restart=on-failure` means systemd will automatically restart the process if it exits with an error or gets killed (including OOM kills) — but won't endlessly restart-loop if you manually stop it on purpose. `RestartSec=5` waits 5 seconds between attempts so it isn't restarting in a tight, resource-thrashing loop if something is persistently broken.

## Part 7: How to safely edit a unit file

Don't hand-edit files under `/lib/systemd/system/` or `/usr/lib/systemd/system/` directly — package updates can overwrite your changes. Instead use:

```
sudo systemctl edit grafana-server
```

This opens a blank override file where you only need to write the lines you want to change or add, for example:

```
[Unit]
After=network-online.target
Wants=network-online.target

[Service]
Restart=on-failure
RestartSec=5
```

Save and exit, then run:

```
sudo systemctl daemon-reload
sudo systemctl restart grafana-server
```

`daemon-reload` tells systemd to re-read unit files (it caches them, so edits are invisible until you do this). Repeat `systemctl edit` for alloy, mimir, and loki as needed.

## Part 8: Verifying the fix

After making changes to all four, do a real reboot test rather than trusting a manual restart (manual restarts don't reproduce the boot race). After reboot:

```
systemctl status grafana-server alloy mimir loki
```

All four should say `active (running)`. Then re-run the `journalctl -b -u ...` command from Part 3 and confirm there are no more connection-refused errors. Leave the stack running for the length of time it previously took to crash, then re-check `systemctl status` for all four to confirm nothing silently died.

## Part 9: The fastest shortcut — diff a working server against yours

If you have even one server where the whole stack behaves correctly, you have a huge advantage: instead of guessing at causes in the abstract, you can compare it directly against your broken one and let the differences point at the answer. This turns "why is this happening" into "what is literally not identical between these two machines" — usually much faster.

Background: what does "diffing" mean? `diff` is a small Linux program that takes two text files and prints only the lines that differ between them, rather than making you eyeball two whole files side by side. In its output, a line starting with `<` came from the first file only, and a line starting with `>` came from the second file only. If `diff` prints nothing at all, the two files are identical. This is the tool you'll lean on for every comparison below.

**9.1 Compare the actual resolved service configuration.**

Don't just compare the raw `.service` files on disk — systemd lets you layer an "override" file on top of the original (that's what `systemctl edit` creates, see Part 7), so the file you'd find by browsing the filesystem might not be the config that's actually in effect. `systemctl cat` prints the base file *plus* any override merged in, i.e. what systemd is really using:

```
systemctl cat grafana-server alloy mimir loki > units-good.txt   # run on the working box
systemctl cat grafana-server alloy mimir loki > units-bad.txt    # run on yours
```

Get both text files onto one machine so you can diff them. If both boxes can reach each other, `scp` (secure copy — think of it as "copy a file to/from another computer over an encrypted connection") does this in one line:

```
scp youruser@good-server:units-good.txt .
```

Then compare:

```
diff units-good.txt units-bad.txt
```

Anything printed here — an extra `After=`, a missing `Restart=`, a different `ExecStart=` path — is a candidate cause. This single check catches the majority of "one box works, one doesn't" situations, because it directly surfaces config drift between the two machines.

**9.2 Compare whether each service is actually enabled.**

```
systemctl is-enabled grafana-server alloy mimir loki
```

Run on both boxes, compare by eye (only 4 lines each, no need for `diff`). If the working box says `enabled` for all four and yours says `disabled` or `static` for one, that service on your box was probably being started by some manual habit or leftover script — which would explain why it's inconsistent rather than reliably present after every reboot.

**9.3 Compare installed versions.**

Background: on Linux, programs are installed and tracked by a "package manager" (Debian/Ubuntu uses `dpkg`, Red Hat/Fedora uses `rpm`) which keeps a record of exactly which version of each program is installed. Different versions of the same program can behave differently — a bug that was fixed in a newer release, or a behavior change in an older one, is a very common and very invisible cause of "it works over there but not here."

```
dpkg -l | grep -iE 'grafana|alloy|mimir|loki'    # Debian/Ubuntu
# or
rpm -qa | grep -iE 'grafana|alloy|mimir|loki'    # RHEL/Fedora/CentOS
```

Run on both, diff the two outputs the same way as above. A version mismatch on any one of the four is worth investigating on its own, independent of everything else in this guide.

**9.4 Compare the boot timeline.**

Run the same command from Part 3 on both machines after a reboot:

```
journalctl -b -u grafana-server -u alloy -u mimir -u loki --no-pager
```

You're not diffing these two outputs line-by-line (timestamps will never match), you're comparing the *shape* of the timeline: on the working box, how many seconds after boot does Mimir/Loki start accepting connections, versus when Grafana/Alloy try to reach them? If the working box's Mimir happens to start faster (or the working box's network comes up slower, giving everything more buffer before Grafana/Alloy try to connect), that timing accident is exactly the kind of thing that makes one identical-looking setup "just work" while another doesn't. This is often the real explanation when 9.1–9.3 come back with no differences at all — it means the configs are the same, but a race is being won on one box and lost on the other purely by chance.

**9.5 Compare hostname/DNS resolution.**

Background: when a config file says "connect to mimir-host" instead of a raw IP address like `10.0.0.5`, the machine has to translate that name to an address first. That translation happens either via DNS (a lookup service on the network, which itself takes a moment to become available after boot) or via a local file called `/etc/hosts` (a plain text list of name-to-IP mappings stored right on the machine, which is available instantly, before any network service has started). If your box relies on DNS for this translation and the working box has entries in `/etc/hosts` instead (or vice versa), that difference alone can explain why one box has a boot-time race and the other doesn't — `/etc/hosts` is available at the very first moment the machine boots, DNS is not.

```
diff <(ssh youruser@good-server cat /etc/hosts) /etc/hosts
diff <(ssh youruser@good-server cat /etc/resolv.conf) /etc/resolv.conf
```

(`ssh` runs a command on a remote machine over an encrypted connection and prints its output back to you, which is what lets you diff a remote file against a local one without manually copying it first.)

**9.6 Compare available memory.**

Only relevant if your broken box is also the one that dies *after* running a while (Problem B). `free -h` prints how much RAM the machine has and how much is currently in use, in human-readable units (`-h`) like "GB" instead of raw byte counts.

```
free -h
```

Run on both. If your box has noticeably less total RAM or less free RAM under the same load, that directly supports the OOM-kill theory from Part 4 — less headroom means the kernel's out-of-memory killer trips sooner on your machine even though both are running the identical stack.

Once you've gathered `diff` output from 9.1 through 9.5 (and `free -h` from 9.6 if relevant), that's the evidence to bring to whoever validates this setup with you — it's much more concrete than describing the symptom.

## Quick reference — commands used in this guide

| Command | What it tells you |
|---|---|
| `systemctl is-enabled <service>` | Will it auto-start on boot? |
| `systemctl status <service>` | Is it running now, and how did it last stop? |
| `journalctl -b -u <service>` | Full log for this service since last boot |
| `journalctl -u <service> -n 200` | Last 200 log lines, any time |
| `dmesg -T \| grep -i "out of memory"` | Did the kernel OOM-kill something? |
| `sudo systemctl edit <service>` | Safely add config without touching the original file |
| `sudo systemctl daemon-reload` | Make systemd notice unit file changes |
| `systemctl cat <service>` | Print the fully-resolved config (base file + overrides) |
| `diff fileA fileB` | Print only the lines that differ between two files |
| `dpkg -l \| grep <name>` / `rpm -qa \| grep <name>` | Which version of a program is installed |
| `scp user@host:file .` | Copy a file from a remote machine to this one |
| `ssh user@host <command>` | Run a command on a remote machine and see its output |
| `free -h` | How much RAM is used/free, in readable units |


flowchart TB
    subgraph target["MONITORING TARGET (the server being watched)"]
        Alloy["Alloy\n(collects local metrics + logs,\nships them out — stores nothing)"]
    end

    subgraph backend["MONITORING BACKEND (the central hub)"]
        HAProxy["HAProxy\n(front door: TLS encryption + auth,\nthen forwards internally)"]
        Mimir["Mimir\n(stores + serves METRICS,\nlong-term Prometheus-style DB)"]
        Loki["Loki\n(stores + serves LOGS,\nindexes only labels, cheap storage)"]
        Grafana["Grafana\n(dashboard UI — has NO storage,\njust queries Mimir + Loki and draws graphs)"]
    end

    You["You (browser)"]

    Alloy -- "remote_write (metrics)\npush API (logs), over TLS" --> HAProxy
    HAProxy -- "metrics" --> Mimir
    HAProxy -- "logs" --> Loki
    You -- "HTTPS" --> HAProxy
    HAProxy -- "forwards" --> Grafana
    Grafana -- "queries" --> Mimir
    Grafana -- "queries" --> Loki


M3 steps — and yes, your class instinct is right

"A new class putting the config" is exactly step 1, with one refinement: two pydantic classes (config-with-validation), living in a new engine.py:

Step 0 (2 min): uv add fastapi uvicorn — pydantic arrives with FastAPI.

Step 1 — engine.py (~90 min, the heart):

python
"""Composable screening engine: screens are data, this interprets them."""
import operator
from functools import reduce
from typing import Literal
from pydantic import BaseModel

OPS = {">": operator.gt, ">=": operator.ge,
       "<": operator.lt, "<=": operator.le, "==": operator.eq}

class Filter(BaseModel):
    metric: str
    op: Literal[">", ">=", "<", "<=", "=="]
    value: float

class Screen(BaseModel):
    name: str = "unnamed"
    logic: Literal["ALL", "ANY"] = "ALL"
    filters: list[Filter]

def apply_screen(latest, screen: Screen):
    masks = [OPS[f.op](latest[f.metric], f.value) for f in screen.filters]
    combiner = operator.and_ if screen.logic == "ALL" else operator.or_
    return latest[reduce(combiner, masks)]

That's the whole engine. Read apply_screen until you can narrate it: build one mask per filter, fold them with AND or OR, index.

Step 2 — derived metrics + proof of equivalence (~45 min). Your engine compares metric-vs-number, but "close > sma_50" is column-vs-column — so add ratio metrics in signals.py:

python
df["close_vs_sma_10"] = df.close / df.sma_10 - 1     # > 0 ⟺ close above SMA
df["close_vs_sma_50"] = df.close / df.sma_50 - 1

Then the correctness proof, in a scratch file — the engine must reproduce your hardcoded screen exactly:

python
s = Screen(logic="ALL", filters=[
    Filter(metric="close_vs_sma_10", op=">", value=0),
    Filter(metric="close_vs_sma_50", op=">", value=0),
    Filter(metric="rs_rating", op=">=", value=70)])
assert set(apply_screen(latest, s).ticker) == set(hardcoded_hits.ticker)

That assert passing is the moment the engine is real. Don't proceed past a failing assert.

Step 3 — the screen as a file (~20 min): screens/trend_template_lite.json containing that same definition as JSON; load with Screen.model_validate_json(path.read_text()). Config-not-code, proven.

Step 4 — api.py (~60 min): three endpoints (POST /screen taking a Screen, GET /signals/{ticker}, GET /screens listing the folder). Run uv run uvicorn api:app --reload, open http://127.0.0.1:8000/docs, and run your screen from the browser — the Flask-user's jaw-drop moment.

Step 5 — cache (~30 min): the version-keyed dict from the M3 lesson — fingerprint = newest date=* folder name, recompute only on mismatch. Hit /screen twice; second response should be instant.

Then the checkpoint, with me: "add volume_zscore — what changes?" Acceptable answer: one function in signals.py (+ its registration). If your honest answer is more than that, we refactor together.

Punchline: fix the write-to-tmp bug first — then 40 lines of engine make every future screen a JSON file instead of a code change.

Milestone 4 — Tests + CI (4 hrs)

Build: pytest with fixtures + parametrize (signal math against hand-computed values, API tests via TestClient), GitHub Actions: lint (ruff) + tests on push.

Learn: testing numerical code (tolerances, golden values), CI beyond Jenkins.

Explain-it checkpoint:

How do you test a rolling volatility function is correct, not just running?
~~~