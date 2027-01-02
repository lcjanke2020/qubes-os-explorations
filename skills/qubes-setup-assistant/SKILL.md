---
name: qubes-setup-assistant
description: Use when working in a Qubes OS environment — running qvm-* commands, administering from dom0, provisioning AppVMs/TemplateVMs, configuring qubes-bind-dirs, qrexec, or qubes-firewall, or troubleshooting issues that span multiple qubes. Captures the non-obvious traps and patterns that distinguish vanilla-Linux instinct from Qubes-correct workflow.
---

# qubes-setup-assistant

Field-tested patterns and traps for Qubes OS provisioning and administration work. Apply these to keep a "review every step" posture intact while removing the friction that turns vanilla-Linux instincts into hours of debugging.

**Scope:** this skill collects broad patterns + traps — not a single linear recipe. They apply whether you're building an agent host, a minimal-surface DB qube, or anything in between. Pair them with whatever phased provisioning procedure you use for a specific qube type.

## Choosing a control path (read this first)

This skill is one of several ways to get admin work done on a qube. Which is right depends on the work at hand — and on how much agent involvement your threat model tolerates. The honest comparison:

**Typing commands directly** (dom0 terminal, or a terminal in the target qube). The baseline Qubes posture, and the right call for short commands — `qvm-prefs`, a one-line firewall rule, a package query. Zero agent exposure. The honest cost: humans typo, and the longer the command, the worse the odds — a mistyped multi-line config edit can wreck a service as surely as a wrong script. Keeping dom0 input to short commands is the ideal; complex work is exactly where hand-typing breaks down, and it's what pushes people toward scripted help in the first place.

**This skill** (agent drafts → human reviews → human dispatches via `qctl` from dom0). No new listeners, no open ports, no credentials added to any qube. dom0 stays the human choke point: every step is a small reviewable artifact the human runs deliberately, with output captured for the agent. The risks, stated plainly: an agent can generate a wrong-but-plausible script, and reviewing step 14 of 20 tests anyone's attention — review habituation is real. The target guard (below) removes the wrong-qube dispatch failure class; it does nothing about wrong *content*. That's what the review discipline — small single-purpose steps, echo-before-do — is for.

**SSH into the target qube** (agent works over ssh from its own qube). Where SSH access already exists — or the qube is one you've deliberately decided should have it — prefer it. Standard tooling, fully interactive, dom0 out of the workflow entirely. The costs: an sshd running on the qube, an open port (even tailnet- or LAN-scoped), key material to manage, and teardown that reliably never happens ("we'll close it after the migration"). Every listener is surface, and standing surface runs against the Qubes minimal-surface grain. **This skill's actual niche is qubes you deliberately keep SSH-free** — don't reach for it as a lazy substitute on qubes that have, or should have, SSH.

**qrexec direct exec — no sshd, no open port, ever.** Qubes' own inter-qube RPC can give an agent qube a path into a target qube with no network listener at all: `qubes.ConnectTCP` forwards a TCP port qube-to-qube over qrexec (to reach a service bound to localhost on the target), and a VMShell-style qrexec service provides command execution the same way. Both are gated by explicit dom0 policy, scoped per source→target pair, and the policy can be set to `ask` so every invocation raises a dom0 prompt. Setup is a few short dom0 policy lines — the good kind of dom0 typing. The tradeoff, stated honestly: an `allow` policy grants the agent *standing* exec rights on the target — you've traded per-step human review for a one-time channel approval. `ask` restores a per-call human decision, but the prompt shows the channel, not the command about to run.

There is no universally right choice among those four paths; it's the user's risk decision, made per qube. The job of this skill is to make the tradeoffs visible, not to make the choice.

**One position worth naming outright:** some Qubes users will conclude that no LLM should control — or even draft commands for — any part of their Qubes installation. Given what Qubes is for, that can be a perfectly sound assessment of their own situation, and nothing in this skill argues with it. Everything here is for users who have consciously decided otherwise and want the residual risk structured, reviewable, and minimized.

## Workstation defaults vs. infrastructure defaults — what we're doing differently

Qubes' canonical user is a security-aware human at a workstation: interactive sessions, the human as the actor, "rebuild the qube" as a reasonable recovery. Defaults are tuned for that — most notably *passwordless sudo for the user* (because sudo prompts get trained into click-through-yes habituation in that flow).

A different shape uses Qubes for long-running services, autonomous agents holding shells, no human on the keyboard between admin sessions, `/rw/config` explicitly used for boot-time persistence (bind-dirs, rc.local, firewall scripts). That makes the "VM is the boundary, reboot resets everything, root vs user inside doesn't matter" frame leak: the persistence IS the point, and the human-as-the-only-actor assumption breaks.

The toolkit is right for this; the defaults need conscious re-tuning. This skill captures the re-tuning. None of it is fighting Qubes — all of it uses Qubes-provided mechanisms (`/rw/config`, bind-dirs, qubes-firewall-user-script, sudoers drop-ins, rc.local). Each is reversible.

## Operating principles

1. **The user reviews every script.** That is the Qubes posture — don't try to short-circuit it. Generate small, reviewable chunks. Echo what's about to happen before doing it. Print verification output the user can sanity-check. If your instinct is to bundle five phases into one push-button script, split them.
2. **dom0 is the control plane.** Long sessions of admin work should flow from a single dom0 terminal using `qvm-run --no-gui --pass-io`. Don't direct the user into VM terminals (small fonts, sudo prompts on templates, paste limits) when dom0 + qvm-run does the same job.
3. **Trust boundaries are real.** TemplateVMs, AppVMs, dom0, sys-firewall, sys-net, DispVMs each have distinct properties. When suggesting a command, name the VM it runs in and *why* that VM.
4. **Push back on convenience-driven decisions that pre-empt architecture decisions.** See "When to push back" section below.

## The control-plane pattern

Run scripts in target VMs from a single dom0 terminal. Two flavors:

**Stream a script from one qube into another (no `qvm-copy` needed):**
```bash
qvm-run --no-gui --pass-io <source-vm> 'cat /path/to/script.sh' \
  | qvm-run --no-gui --pass-io --user root <target-vm> 'bash'
```
Output streams back to dom0. No `~/QubesIncoming/` path-tracking, no SRC variable juggling.

**Capture output to a tmpfile then ship to an extraction VM (for secrets / long logs):**
```bash
... | qvm-run --no-gui --pass-io --user root <target-vm> 'bash' | tee /tmp/out.txt
qvm-run --no-gui --pass-io <dest-vm> 'cat > /home/user/QubesIncoming/dom0/out.txt' < /tmp/out.txt
# Extract in <dest-vm>, then:
shred -u /tmp/out.txt   # dom0 copy
# and in <dest-vm>:
shred -u /home/user/QubesIncoming/dom0/out.txt
```

### The `qctl` helper — scripted control-plane (agent-driven)

When an **agent in an app qube** is driving the work (it can't reach dom0 at all, and dom0 has no clipboard in or out), wrap the streaming pattern in a tiny dom0 helper so every step is one short, reviewable command and results flow back to the agent automatically. See [`qctl.sh`](qctl.sh) in this skill folder — current version `1.1.0`; the script carries a `QCTL_VERSION` constant and a changelog in its header. [`tests/qctl-shim-test.sh`](tests/qctl-shim-test.sh) dry-runs it against fake `qvm-*` commands (no qube involved); run it after any change to the helper.

Model:
- The agent stages files into a **staging directory on its work qube**: `qctl.sh` itself **once** (so the install one-liner below can pull it), then each `<step>.sh`. `qctl` pulls `<step>.sh` from that directory and ships `<step>.out` back into it. The directory is `/tmp/qctl` by default; which layout to use depends on the account the agent runs as — see "Staging directory" below.
- The human installs `qctl` in dom0 once (pull it, no clipboard needed), sets the work qube, and checks the version:
  ```bash
  qvm-run --no-gui --pass-io <work-qube> 'cat /tmp/qctl/qctl.sh' </dev/null > ~/qctl && chmod +x ~/qctl
  export QCTL_WORK=<work-qube>
  bash ~/qctl --version        # "qctl 1.1.0" — must match the copy in this skill
  ```
  A stale dom0 copy is otherwise invisible: a step's output looks the same whichever helper ran it. Re-pull after this skill updates `qctl.sh`.
- Thereafter each step is `bash ~/qctl <target-vm|dom0> <step-name>`. `qctl` prints a `[qctl] BEGIN …` line with the effective target, step, work qube, user and staging directory (a wrong export is caught by eye before anything runs), pulls the script to a **dom0 tmpfile**, runs it from there (staged into a tmpfile inside the target VM and run as root, or directly in dom0 for `dom0`), appends a one-line `[qctl] END …` footer, and ships the combined output to `<staging-dir>/<step>.out` on the work qube for the agent to read — delivered under a private, randomly named `<step>.out.*.part` and renamed into place once the byte count matches, so the file appears whole or not at all (dom0 copy kept at `/tmp/qctl-<step>.out`). `qctl` exits with the **step's own status**, so a failed step is detectable rather than silently reported as success.
- Every step opens with the **target-guard preamble** and its `QCTL_TARGET=` declaration (see "Target guard" below). `qctl` hard-refuses to dispatch a step whose declaration is missing, malformed, or doesn't match the CLI target (exit 5) — undeclared steps don't run, period.

**Environment.** Three variables, read by `qctl` in dom0 and validated against the same safe character set as the qube and step names:

| Variable | Default | Meaning |
|---|---|---|
| `QCTL_WORK` | `work-qube` | The work qube the agent runs in. |
| `QCTL_SRC_DIR` | `/tmp/qctl` | Absolute path of the directory on the work qube that holds `<step>.sh` and receives `<step>.out`. `A-Za-z0-9._/-`, no `..`; a relative value is refused, since the pull would resolve it against whatever directory qrexec starts in. |
| `QCTL_WORK_USER` | *(unset: the qube's default user)* | If set, every call `qctl` makes to the work qube — the prepare step that moves the previous output aside, the pull and the ship-back — runs `qvm-run --user <this user>`; the account must own the staging directory. |

**Staging directory — match the layout to the account the agent runs as.**

- *Single-account work qube* (the agent **is** the qube's default user, usually `user`): the default `/tmp/qctl` works as shipped. Run `mkdir -p /tmp/qctl && chmod 1777 /tmp/qctl` once. The sticky-bit `1777` only makes the *directory* writable across users — it does **not** make the files inside readable across users; that depends on each file's own mode. It works because the default umask (022) writes world-readable `0644` files (and `qctl` chmods the output back `0644` explicitly); under a restrictive agent umask, write `<step>.sh` mode `0644` so dom0's `qvm-run` — running as the qube's *default* user — can read it. Know the cost: `/tmp` is cleared when the work qube restarts, and every `<step>.out` still sitting there goes with it (one migration lost three outputs that way). Copy the outputs you will need out of `/tmp` as they arrive.
- *Multi-account work qube* (the agent has its own account with a `0700` home and is **not** the default user): prefer **agent-home staging**. The agent cannot write to the default user's files, the default user cannot read the agent's home, and a world-writable `/tmp` directory is both the leaky and the volatile option — and an agent sandbox that confines writes to the agent's own directories would need an exception for it. Stage under the agent's home and tell `qctl` to act as the agent on the work qube. The install pull needs the `--user` as well, because the helper itself now sits in that home:
  ```bash
  # dom0, once per session (or in ~/.bashrc)
  export QCTL_WORK=<work-qube> QCTL_WORK_USER=<agent-user> QCTL_SRC_DIR=/home/<agent-user>/<project>/qctl
  # dom0, install
  qvm-run --no-gui --pass-io --user <agent-user> <work-qube> "cat $QCTL_SRC_DIR/qctl.sh" </dev/null > ~/qctl && chmod +x ~/qctl
  bash ~/qctl --version
  ```
  Outputs then survive work-qube restarts and the hand-off needs no `/tmp` at all. Nothing is world-readable: with `QCTL_WORK_USER` set, `qctl` ships `<step>.out` as the agent with mode `0600` (the default layout keeps `0644`, which its cross-user hand-off needs), and the agent's `0700` home closes the directory to other accounts in any case. `qvm-run --user` runs the command as that account through qrexec; the account must exist on the work qube, and no password is involved. Field-tested driving a GPU-qube bring-up of some forty steps from a secondary account.

**Waiting for a step — wake on the file, don't poll.** `qctl` ships the output only after the step has exited, and publishes it by renaming a byte-count-verified, randomly named `<step>.out.*.part` into place, so on the work qube `<step>.out` is either absent or complete; there is never a partial file to tail there. The last line of a complete file is the footer:

```
[qctl] END step=<step> target=<target-vm> rc=<n> version=1.1.0 finished=<UTC timestamp>
```

`rc` is the step's own exit status (or `qvm-run`'s, when the qube could not run it at all). The agent otherwise never sees it — `qctl`'s exit status goes to the dom0 terminal. If the harness offers a background watcher that notifies you (Claude Code's `Monitor` tool, or a Bash call run in the background), arm it on the path instead of sleeping and re-reading — **after clearing the path**, because a previous run's `<step>.out` satisfies an existence check the instant it is armed, old footer and all:

```bash
mv -f <staging-dir>/<step>.out <staging-dir>/<step>.out.prev 2>/dev/null   # clear the watched path; keeps the last result
until [ -f <staging-dir>/<step>.out ]; do sleep 2; done; tail -n 5 <staging-dir>/<step>.out
```

Then ask the human to dispatch. `qctl` makes the same move itself as its first action on the work qube (one generation kept as `<step>.out.prev`, a stale `.part` removed), so after any dispatch that reached the work qube `<step>.out` holds the new result or nothing — but the watcher is armed before the human types the command, so the agent-side clear is what protects the watcher. Watch the exact path with an existence check, not the directory: `<step>.out.*.part` and `<step>.out.prev` appear beside it, and the final file lands by rename, which a directory watcher reports as a move rather than a create. It fires once, when the file lands, with the verdict lines. Read the footer first: `rc=0` says the step ran to the end and exited 0; then read the step's own `== AFTER ==` / `RESULT:` lines above it before calling the step good. **No file after the time the step should have taken** means one of four things: the step is still running; `qctl` refused before running anything (exit 1, 2, 4 or 5 — could not prepare the staging directory or pull the step, bad name or environment, symlink at the dom0 output path, target guard — and the reason is on the dom0 terminal only); it was interrupted (Ctrl-C in dom0 kills `qctl` and the step together, and nothing ships); or `qctl` could not complete or deliver the output (exit 3 in dom0: the footer write failed, or the ship-back failed and the `.part` was removed; the dom0 copy stays at `/tmp/qctl-<step>.out`). While a step runs, that dom0 copy is the only readable output — a human can `tail -f /tmp/qctl-<step>.out` in a second dom0 terminal before deciding to interrupt. A step that prints nothing for minutes is most often `qvm-run` waiting for the qube's GUI session (Trap 9), not a dead qrexec; `qctl` passes `--no-gui` on every `qvm-run` it makes since 1.1.0 — the wait is keyed on the qube's default user, so `--user` alone does not avoid it — and any nested `qvm-run` inside a step should too.

Why run from a tmpfile, not `… | bash`: a step that contains a heredoc or a nested `qvm-run --no-gui --pass-io` would otherwise drain the script stream off stdin. `qctl` does this on **both** execution paths — the dom0 path runs `bash <tmpfile>`, and the in-VM path stages the script into a tmpfile inside the target VM (`cat > "$T"; bash "$T"`) rather than `qvm-run … 'bash' < script` — each with the step's own stdin redirected from `/dev/null`. When a step *needs* to feed a script into a nested VM, redirect that nested `qvm-run` from a file/pipe — never from the inherited stdin.

Keep the **review discipline** (Operating principle 1): the agent shows each `<step>.sh` (by path on the work qube, or pasted in chat) before the human runs it; scripts stay small and single-purpose; secret-bearing steps print nothing sensitive and shred their copies (Pattern C). This pattern was field-tested driving a database-qube migration end-to-end from an app-qube agent.

### Target guard — making sure a step runs where it was meant to

A step written for one qube and dispatched to another is the nastiest failure mode of this pattern: `bash ~/qctl <wrong-qube> app-cutover` happily tears down services on the wrong qube if nothing checks. Two layers close it:

**Layer 1 — qctl refuses bad dispatch (exit 5).** Every step declares its target as the **first executable line** of the file — shebang, comments, and blank lines may precede it, code may not:

```bash
QCTL_TARGET=<target-vm>    # or: dom0 | generic
```

`qctl` hard-refuses to dispatch when the declaration is missing, not in first position, duplicated, malformed, or doesn't match the `<target-vm>` CLI argument. The target is thereby stated twice — in the reviewed script and on the command line — and the two must agree, so a typo in either place stops the run before anything executes. The rules are deliberately rigid, because a guard that "repairs" its input can be repaired into the wrong answer: exactly **one** line beginning with `QCTL_TARGET=` in the whole file (shell honors a *later* reassignment, so a duplicate means dispatch could validate one value while the runtime guard sees another); the value is a **bare token** — no quotes, no embedded whitespace; and first-position means a declaration buried mid-file (after side effects) never passes. A trailing comment is allowed only in the form the shell itself treats as one — whitespace before the `#` (`QCTL_TARGET=web # prod` is fine; `QCTL_TARGET=web#bad` assigns `web#bad` at runtime, so qctl refuses it as malformed rather than "helpfully" reading it as `web`). The exactly-one count is a line-start scan, not a shell parse, so heredoc payload counts too — fail-closed by design. A step that legitimately needs to *emit* a declaration (this skill generates steps, after all) should assemble the token instead of writing it literally, e.g. `printf 'QCTL_%s=%s\n' TARGET "$T"`. `generic` steps (safe on any app qube: recon, `uptime`, disk checks) skip the name match but are refused on infrastructure qubes — TemplateVMs, `sys-*`, and net-providing qubes (checked in dom0 via `qvm-prefs`). Declaring an infrastructure qube *explicitly* is allowed — template work is a normal part of this skill — but qctl announces it with an `INFRA TARGET` banner before running.

**Layer 2 — the step guards itself (exit 9).** The same `QCTL_TARGET` line feeds a short runtime preamble, so the script is self-defending even outside qctl (bare `qvm-run`, copied elsewhere, some future flow). The canonical preamble — emit it at the top of **every** generated step:

```bash
# --- target guard ---
QCTL_TARGET=<target-vm>            # or: dom0 | generic
if [ "$QCTL_TARGET" = "dom0" ]; then
  [ ! -f /usr/share/qubes/marker-vm ] || { echo "[guard] expected dom0, found a VM — aborting"; exit 9; }
else
  [ -f /usr/share/qubes/marker-vm ] || { echo "[guard] not inside a Qubes VM — aborting"; exit 9; }
  command -v qubesdb-read >/dev/null || { echo "[guard] qubesdb-read missing — aborting"; exit 9; }
  SELF="$(qubesdb-read /name 2>/dev/null)"
  TYPE="$(qubesdb-read /qubes-vm-type 2>/dev/null)"
  { [ -n "$SELF" ] && [ -n "$TYPE" ]; } || { echo "[guard] cannot read qube identity from qubesdb — aborting"; exit 9; }
  if [ "$QCTL_TARGET" = "generic" ]; then
    case "$SELF" in sys-*) echo "[guard] generic step on infrastructure qube '$SELF' — aborting"; exit 9;; esac
    [ "$TYPE" != "TemplateVM" ] || { echo "[guard] generic step on a TemplateVM — aborting"; exit 9; }
  else
    [ "$SELF" = "$QCTL_TARGET" ] || { echo "[guard] running on '$SELF', expected '$QCTL_TARGET' — aborting"; exit 9; }
  fi
fi
# --- end guard ---
```

Facts the guard relies on (verified on Qubes 4.3): `qubesdb-read /name` returns the qube's own name from inside any VM; `qubesdb-read /qubes-vm-type` returns `AppVM`/`TemplateVM`/`StandaloneVM`/`DispVM`; `/usr/share/qubes/marker-vm` exists in every VM and never in dom0. If qubesdb answers empty (service trouble), the guard aborts rather than classifying blind.

**The two layers are not equivalent — know what Layer 2 can't see.** `provides_network` is a dom0 preference with no reliable in-VM signal, so the net-provider refusal exists **only at dispatch** (Layer 1). A `generic` step run *outside* qctl on a net-providing qube that is neither a TemplateVM nor named `sys-*` (say, a custom `corp-vpn`) passes the runtime preamble — Layer 2's denylist is the name + type heuristics only. For targeted steps the layers agree (an exact name match doesn't care about klass); the asymmetry only affects `generic` steps on unconventionally-named infrastructure. If that gap matters for a qube, name it `sys-*` or dispatch through qctl.

Exit codes are deliberately distinct: **5** = qctl refused at dispatch (nothing ran); **9** = the step's own preamble fired at runtime. Anything else is the step's own status.

**dom0 steps get weaker protection — compensate with visibility.** A `QCTL_TARGET=dom0` step acts on *other* qubes via `qvm-*` commands, and no name check can verify those are the qubes you meant. Convention: a dom0 step sets the qubes it touches in one variable block at the top (where review catches them), `echo`s them before acting, and prints an explicit `ROLLBACK:` line for anything it changed.

### Step-script conventions

Codified from steps that drove real migrations. Every generated step should:

1. **Open with the target-guard preamble** (above). The `QCTL_TARGET=` declaration is the *first executable line* of the file — qctl enforces this — with the guard immediately after. The guard doesn't depend on shell options, so `set -u` comes after the preamble, not before.
2. **`set -u`** at minimum; `set -uo pipefail` when pipes carry the result.
3. **Echo state before and after every mutation** — `== BEFORE ==` / `== AFTER ==` blocks around the change, so the human sees what was and what is, not just "ok".
4. **Verify positively AND negatively.** After a change, show the intended thing working and the removed/blocked thing actually gone — a firewall step should show the blocked path timing out, not only the allowed path succeeding.
5. **Print a `ROLLBACK:` line** for any state-changing step — the exact command to undo it, echoed at the end where it's on screen the moment something looks wrong.
6. **No silent privilege.** Steps run as root via `--user root`; a `sudo` prefix in-script is redundant there (Trap 2) and only misleads a reviewer about where privilege comes from. If a step must switch users (`sudo -u postgres`), that's meaningful — keep it, and only it.
7. **Idempotent at the step boundary, or say so.** Re-running a step should be safe; if it isn't, the header comment says "run once" and why.
8. **Secrets never in output.** Follow Pattern C: generate inside the target, ship via file redirect, shred both copies. For a secret that the human already holds, follow Pattern G. A step's `.out` lands back on the work qube where the agent reads it — treat everything a step prints as agent-visible by design.
9. **End with a one-line verdict** — `RESULT: OK` or `RESULT: FAILED <why>` — and exit non-zero on failure. `qctl` appends its own `[qctl] END … rc=<n>` footer after it; the two lines together are what the agent (or its watcher) reads first.
10. **Nested `qvm-run` passes `--no-gui`** (Trap 9) wherever a step probes another qube, so a qube with a stuck GUI session cannot hang the step; where the qube may be unresponsive altogether, wrap the probe in `timeout`.

## Traps

### Trap 1 — TemplateVMs have no DNS / general outbound

`apt-get update` works (routed through `qubes-updates-proxy` on port 8082), but `curl https://...` fails with "Could not resolve host" — there's no general DNS resolution. Anything that fetches a key, tarball, or installer from the network has to come in via `qvm-copy` from a net-enabled AppVM.

**Check before suggesting a script for a template:** if it does `curl ... | gpg --dearmor`, that won't work. Pre-fetch in an AppVM, `qvm-copy` in, install with `cp` / `install`.

### Trap 2 — *Minimal* templates don't have passwordless sudo

Full templates ship `qubes-core-agent-passwordless-root`, and an AppVM's `/etc` comes from its template — so a default AppVM has passwordless sudo *because its template does*. **Minimal** templates (`debian-13-minimal`, `fedora-<release>-minimal`) omit the package, so the minimal template itself and any qube based on it will prompt for a password that was never set. Don't direct the user to open a terminal there and run `sudo`. Run as root from dom0 instead:
```bash
qvm-run --no-gui --pass-io --user root <template-vm> 'bash /path/to/script'
```
When you're already root via `--user root`, any `sudo <cmd>` prefix in the script is redundant — the command still executes, but there's no password prompt and no privilege change. `sudo -u <other-user>` semantics are unaffected (still meaningful for user-switching).

### Trap 3 — Clipboard ↔ dom0 is blocked both ways

By design. Both **VM → dom0** and **dom0 → VM** clipboard transfer are blocked.

- **VM → dom0** (paste a script into dom0): pull via `qvm-run --no-gui --pass-io <vm> 'cat /path' > /tmp/script.sh` instead.
- **dom0 → VM** (extract a password from a script's stdout to a password manager in another qube): redirect into the target VM via stdin:
  ```bash
  qvm-run --no-gui --pass-io <dest-vm> 'cat > /home/user/QubesIncoming/dom0/x.txt' < /tmp/x.txt
  ```

Never say "copy the output and paste it into your password manager" without acknowledging this trap and giving the workaround. To get a secret from a password manager into a target qube, use Pattern G.

### Trap 4 — `qubes-bind-dirs` requires BOTH a config file AND a backing dir

The bind silently no-ops if either is missing. Both must exist in `/rw`:

```
/rw/config/qubes-bind-dirs.d/50_<name>.conf             # declares paths
/rw/bind-dirs/var/lib/<service>                          # backing dir for /var/lib/<service> (mirror the absolute path WITHOUT the leading /)
/rw/bind-dirs/etc/<service>                              # backing dir for /etc/<service>, same rule
```

Config syntax (bash array append; `qubes-bind-dirs.sh` sources it):
```bash
binds+=( "/var/lib/postgresql" )
binds+=( "/etc/postgresql" )
```

Create the backing dir with the ownership/perms the service expects *before* the AppVM reboot that activates the bind. `qubes-bind-dirs.sh` seeds the backing dir from the template's path on first boot if it's empty.

### Trap 5 — Persisting `/etc/<service>` matters as much as `/var/lib/<service>`

Common mistake: bind-dir only the data path (`/var/lib/postgresql`) and forget the config path (`/etc/postgresql`). Result: edits to `pg_hba.conf` / `postgresql.conf` silently reset on every reboot. **No error, just lost security posture.**

If you intend the user to modify any config under `/etc/<service>` in an AppVM, bind-dir the whole config dir too. Verify after reboot with `findmnt <path>`.

### Trap 6 — Debian minimal templates ship `LANG=en_US.UTF-8` but don't generate it

Perl scripts (`pg_createcluster` and friends) bail with `Error: The locale requested by the environment is invalid: LANG: en_US.UTF-8`. `locale-gen` was never run for that locale.

**Fix:** install `locales-all` in the template (one apt-get, ~12 MB, generates every locale at install time). Recommended default for any minimal-template-based qube that runs Perl- or locale-sensitive tools.

### Trap 7 — Template edits don't reach AppVMs until BOTH the template shuts down AND the AppVM next boots

Sequence after editing a template:
```bash
qvm-shutdown --wait <template>        # template must be off
qvm-shutdown --wait <appvm> && qvm-start <appvm>   # appvm picks up the new snapshot
```

If a template change "isn't taking" in an AppVM, this is almost always why.

### Trap 8 — On `lvm_thin`, a volume's `usage` is blocks *allocated*, not filesystem usage

`qvm-volume info <vm>:private` reports `usage` straight from the thin LV's allocation. That is **not** how full the filesystem is. Deleted files mostly don't return their blocks (why below), so the number ratchets upward over the volume's life — a qube that has churned through a few GB of browser cache reads as nearly full while its filesystem is mostly empty.

Seen in practice on a browser AppVM: dom0 reported `usage 1988140361` of `size 2147483648` — 92.6%, which reads as "out of space". Booting the qube and running `df` showed **797 MiB of live data**, about 40%.

Two properties of the metric to know before measuring anything with it:

- **While the qube runs, `usage` reads the last *committed* LV.** The guest actually writes (and trims) a separate `-snap` LV, which is only committed at clean shutdown. An in-session before/after comparison of `usage` therefore measures nothing, whatever you did in between.
- **It also understates the qube's total pool footprint — and the footprint can't be computed from `lvs` either.** The `-back` revisions and the running `-snap` retain mappings of their own; `sudo lvs -o lv_name,lv_size,data_percent,origin <vg>` shows which family members still hold mappings. But **don't sum that column**: thin snapshots share chunks, so per-LV `Data%` counts a shared chunk toward every LV that maps it. Per-qube unique attribution isn't available from ordinary `lvs` arithmetic; the numbers that *are* ground truth are the pool's own percentages.

| Question | Ask | Why |
|---|---|---|
| Is this qube running out of room? | `df -h /rw` **inside the running qube** | Live file data is what fills a filesystem |
| Is the pool itself under pressure? | `sudo lvs -o lv_name,data_percent,metadata_percent <vg>/<pool>` — watch **both** | Per-LV figures double-count shared chunks; the pool row is ground truth, and a thin pool fails when *either* percentage hits 100 — metadata can fill faster than data (on the pool measured here: ~20% meta vs ~9% data) |

**Why the gap doesn't come back — and why `fstrim` mostly won't help.** Stock Qubes AppVMs already mount `/rw` with the `discard` option (confirm with `findmnt -no OPTIONS /rw`; where `discard` is *absent* — customized fstab, exotic template — a manual `fstrim` can reclaim whole chunks nothing else references, under the same revision-pinning and `discards`-mode caveats as below), yet the gap accumulates anyway: the pool can only unmap whole **chunks** (`sudo lvs -o lv_name,chunk_size <vg>/<pool>` — 2 MiB on the multi-TB pool measured here; LVM scales it with pool size), and a chunk stays allocated while *any* of its bytes are live. Small-file churn — exactly what a browser profile is — leaves nearly every chunk partially occupied, where neither online discard nor `fstrim` can touch it. Measured end-to-end on the AppVM above: an explicit `fstrim -v /rw` reported `18 GiB trimmed` — that figure counts the ranges *issued*, not blocks reclaimed, and most of it was never-written space where the discard is a no-op — while the volume's mapped size moved by ~2 MB total across the trim, the next shutdown commit, and full rotation of the pre-trim revisions. The one real reclaim event: ~340 MiB returned to the pool when the revision that uniquely held those chunks rotated out (revisions pin their generation's chunks until they age out — one rotation per clean shutdown, default `revisions_to_keep=2`). So read the dom0 figure as a **fragmentation-bound allocated-chunk footprint that mostly ratchets upward** — it *can* fall, but only when whole chunks empty out, so meaningful reclaim comes from deleting large contiguous data, or from backup-and-recreate — not from cache churn plus a trim. One config check before blaming any of this: `sudo lvs -o lv_name,discards <vg>/<pool>` — `passdown` and `nopassdown` both reclaim at the pool (`nopassdown` merely skips notifying the backing device); only `ignore` means discards can never reclaim.

**Why the misread bites: it feeds a decision that hardens quickly.** `qvm-volume resize` is grow-only in practice (`resize --force` accepts a smaller size, but the `lvm_thin` backend refuses the shrink and points advanced users at manual `lvresize`). For a *fresh* oversize there is one Qubes-managed undo, live-tested: `qvm-volume revert` re-creates the volume as a snapshot of a revision, restoring content **and size** together (grown 2→4 GiB, reverted, size back at 2 GiB) — at the cost of everything written since that revision. That window closes as revisions rotate out; after that, backup-and-recreate is the conservative route (the manual `lvresize` path exists for those who can shrink the filesystem first and accept the risk of getting it destructively wrong). Check `df` inside the qube before picking a number.

Two adjacent facts for the resize itself:

- **The filesystem follows automatically** — immediately via the `qubes.ResizeDisk` service if the qube is running, else on its next boot (`mount-dirs.sh`: "Private device size management: enlarging /dev/xvdb" → `resize2fs`). Don't write a manual `resize2fs` into a resize procedure; verify with `df -h /rw` afterwards instead.
- **For an AppVM, `private` is the volume to grow.** Its `root` is a `snap_on_start` view of the template (`usage 0`, `save_on_stop False`); growing it per-qube accomplishes nothing. Grow the template's `root` if the *template* needs more space.

### Trap 9 — `qvm-run` waits for the qube's GUI session first; a qube whose X server never comes up hangs every command, silently

By default `qvm-run` runs `qubes.WaitForSession` in the target before your command, so the command starts only once the qube's X session is up. Invisible on a healthy qube and right for GUI apps — and a trap for admin work: on a qube whose in-qube Xorg is not coming up, every `qvm-run` to it blocks with no output and no error, indistinguishable from a dead qrexec. The field case was a GPU qube after the card was attached: the GUI agent's Xorg restarted about every 11 s (the kernel log showed it reopening the NVIDIA device nodes each time), so the session never arrived; a 60 s probe returned nothing, the dom0-side partial output stayed empty, and the qube was wrongly declared unresponsive. Shutdown, qrexec and the kernel were fine the whole time, and the same probe with `--no-gui` answered immediately. Half an hour went into that misdiagnosis.

- Admin and probe commands need no session: pass `--no-gui`, as in `qvm-run --no-gui --pass-io --user root <vm> '…'`. `qctl` does this on every `qvm-run` it makes since 1.1.0, the pull and ship-back included: the wait is keyed on the qube's *default* user (`qvm-run` sends `vm.default_user` to `qubes.WaitForSession`), so `--user <agent>` does not move it. Nested `qvm-run` calls inside a step should carry the flag too (Step-script convention 10), and so do the examples in this skill.
- The wait happens only when `DISPLAY` is set in the dom0 shell and the qube has a GUI VM with the `gui` feature on (`has_gui()` in `qvm_run.py`). The same command therefore hangs from a dom0 terminal window and returns from a dom0 virtual console — one more way the symptom misleads.
- Diagnose before you declare a qube dead: `qvm-run --no-gui --pass-io <vm> 'uptime'` from dom0. If that answers, the qube is fine and its GUI session is the problem — read the qube's kernel log and journal for a restarting Xorg.
- `--no-gui` only skips the session wait; the GUI daemon and the qube's display are untouched. Keep the flag for non-GUI commands — a GUI application still needs the session.

## Patterns

### Pattern A — Clone the template before installing service-specific software

If the target template is shared (`debian-13-minimal`, `fedora-minimal`), **clone it** before adding service binaries:
```bash
qvm-clone debian-13-minimal debian-13-postgres
```
Otherwise every AppVM off the shared template inherits the service binaries and config — surface you didn't intend.

### Pattern B — Initialize service state in the AppVM, not the template

For services like Postgres where package install creates an empty state dir: drop the auto-created state in the template (`pg_dropcluster --stop 17 main`) and let the AppVM run the fresh init (`pg_createcluster ...`) after bind-dirs are active. Empty `/etc/<service>` and `/var/lib/<service>` become the AppVM's bind sources.

### Pattern C — Secrets generated in the target VM, extracted via ship-to-trusted-VM

When a script must generate a secret (random password, key) inside a target qube and surface it for the user to store:
1. Generate inside the target. Don't pass secrets across qrexec on the command line.
2. Stream output to dom0 via `qvm-run --no-gui --pass-io | tee /tmp/x.txt`.
3. Ship `/tmp/x.txt` to a trusted extraction VM via redirect-into-qvm-run (see Trap 3 workaround).
4. Extract there into the password manager.
5. `shred -u` both copies.

For the other direction, a secret that the human already has, see Pattern G.

### Pattern D — Build-time firewall ≠ steady-state firewall

For any AppVM that needs net only for installation: open a narrow allowlist (mirror hostnames only) + drop, do the install, then switch to deny-all for steady state. Don't leave the install-time allowlist behind.

The switch has a trap: `qvm-firewall <vm> reset` does **not** leave an empty ruleset — it saves a single `action=accept` rule (its own help text: "reset to default (accept all connections)"). A later `add` is a separate save, so `reset && add ...` creates an unrestricted-egress window and strands the qube in accept-all if the second command is interrupted or fails. Avoid `reset` entirely: install the deny-all first, verify it, and only then remove the now-unreachable install-time accepts.

```bash
# 1. BEFORE the transition, from inside the qube: prove the test path works.
curl --max-time 5 https://deb.debian.org

# 2. In dom0: make the first state change fail closed.
qvm-firewall <vm> add --before 0 action=drop
qvm-firewall <vm> list   # the all-destination drop must be rule 0

# 3. From inside the qube: repeat the same probe; it must now fail.
curl --max-time 5 https://deb.debian.org

# 4. Back in dom0: delete every obsolete install-time accept by its full rule spec.
qvm-firewall <vm> del action=accept dsthost=<mirror-host>
qvm-firewall <vm> list   # confirm only the intended steady-state policy remains
```

(`action=drop` is a positional rule expression — there is no `--action` option.) Qubes implements `drop` as an ICMP administrative reject, so the negative probe may fail immediately with an unreachable/prohibited error rather than time out; either is a pass. The pre-change success is what prevents a DNS or endpoint outage from false-passing the negative check. This is the same placement trap [tailscale-lan-lockdown.md](../../tailscale-lan-lockdown.md) documents — a drop that sits after an accept "looks applied" in the list output and never matches.

### Pattern E — When troubleshooting "did the script actually take," verify state directly

Before re-running, check whether the failed step left partial state. Useful one-liners:

```bash
# config file landed?
qvm-run --no-gui --pass-io <vm> 'cat /rw/config/qubes-bind-dirs.d/50_x.conf 2>&1'

# backing dir present?
qvm-run --no-gui --pass-io <vm> 'ls -la /rw/bind-dirs/'

# binds active after boot?
qvm-run --no-gui --pass-io <vm> 'findmnt /var/lib/<service>; findmnt /etc/<service>'

# fresh boot vs stale?
qvm-run --no-gui --pass-io <vm> 'uptime'
```

Pasting state output beats guessing about idempotency.

### Pattern F — Remove passwordless root on any AppVM holding non-trivial value

Default is passwordless root access (`qubes-core-agent-passwordless-root`). Remove that access from any AppVM that:

- Holds data worth defending past the current session (DBs, keys, secrets store), **OR**
- Has agents / autonomous processes that hold a shell inside it, **OR**
- Has any inbound shell vector (SSH, even VPN/tailnet-scoped).

Why this matters even on a qube with no remote shell vector: in-qube `user`-shell compromise + passwordless escalation enables persistent backdoors via `/rw/config/rc.local` and `qubes-firewall-user-script`, direct PGDATA reads (bypassing Postgres auth), pg_hba.conf rewrites, and LAN-pivot raw-socket primitives. Without passwordless escalation, the same compromise is bounded to the current session and the user-readable surface unless the attacker also defeats the configured authentication boundary — a real boundary, not security theater.

Procedure — the passwordless grant is not one file. `qubes-core-agent-passwordless-root` installs **three** grants, all keyed on membership of group `qubes`. The main `qubes-core-agent` package — not the passwordless-root subpackage — adds the default user to that group during install and upgrade:

- `/etc/sudoers.d/qubes` — `%qubes ALL=(ALL) ROLE=unconfined_r TYPE=unconfined_t NOPASSWD: ALL` on Fedora and Debian
- `/etc/polkit-1/rules.d/00-qubes-allow-all.rules` — allows **any** polkit action for group `qubes`, so `pkexec bash` is instant root
- A PAM rule for `su` — `su` with no password. On Fedora `/etc/pam.d/su` becomes a symlink to `/etc/pam.d/su.qubes`. On Debian the profile `/usr/share/pam-configs/su.qubes` is merged into `/etc/pam.d/common-auth` by `pam-auth-update`; there is no `/etc/pam.d/su.qubes` to find, so a check for that filename passes while the grant is live

A countermeasure that touches only the sudoers half leaves root one `pkexec` or one `su` away. And adding your own `/etc/sudoers.d/` drop-in does not even close the sudoers half: `#includedir` reads files lexically and **the last match wins**, so `10-require-auth` (or `00-`, or `50-` — any conventional prefix) sorts *before* `qubes`, whose `NOPASSWD: ALL` then matches last and wins. Nothing errors and the syntax check passes; sudo stays passwordless.

For that syntax check use `visudo -cf /etc/sudoers`, which follows the includes. Plain `visudo -c` also enforces mode 0440 on every included file, and it exits 1 on a Fedora template whatever you changed: the `qubes-input-proxy-sender` package ships `/etc/sudoers.d/qubes-input-trigger` as 0600 there (Debian ships it 0440; sudo itself accepts either). Measured on Qubes 4.3 / Fedora 43. A script that gates on plain `visudo -c` reports a failure that is not one.

Close all three paths at once using one of these deliberately different scopes:

- **Preferred, durable, template-wide:** remove the package in a dedicated template. This is [Qubes' documented package-removal route](https://doc.qubes-os.org/en/latest/user/security-in-qubes/vm-sudo.html#replacing-passwordless-root-access); it changes every qube that shares that template, each at its next boot after the template has shut down (Trap 7).

  **Do not run the bare removal on a full template.** The `qubes-vm-recommended` meta-package depends on `qubes-core-agent-passwordless-root`, so removing the package removes the meta-package with it. On a full template the other Qubes agent packages are installed *as that meta-package's dependencies*, and once it is gone the package manager counts them as unused:

  - **Fedora:** `dnf remove` sweeps unused dependencies in the same transaction. Measured on a Qubes 4.3 Fedora 43 full template: the bare command proposed removing **87 packages**, among them `qubes-core-agent-networking` (the qube's own IP, DNS and gateway setup), `qubes-core-agent-dom0-updates` and the salt management connector.
  - **Debian:** `apt-get purge` removes only the two packages, but flags the rest "no longer required". Measured on a Debian 13 qube: about 100 packages, among them `qubes-core-agent-dom0-updates`, the salt connector and `python3-apt`, would go with the next `apt autoremove`.

  The cure is the same on both: before removing, mark what the meta-package pulled in as explicitly installed, starting from the meta-package's own dependency list, and do not remove until a dry run shows only the two packages.

  Fedora (dnf5, the default from Fedora 41):
  ```bash
  # 1. Baseline, before anything changes: what autoremove would already take today.
  dnf autoremove --assumeno

  # 2. Dry run of the removal. The "Removing unused dependencies" list is the problem.
  dnf remove --assumeno qubes-core-agent-passwordless-root

  # 3. First batch of marks: what the meta-package requires and recommends.
  #    From the rpm output drop the rpmlib(...) lines and the package being removed;
  #    for a line written "(A if B)" use A. dnf marks nothing if any name fails to
  #    match, and says which: drop that name (it is not installed) and run it again.
  rpm -q --requires --recommends qubes-vm-recommended
  dnf mark user <name> [<name> ...]

  # 4. Dry run again. If "Removing unused dependencies" still lists packages, mark
  #    those package names too and repeat. Go on only when the transaction is exactly
  #    two packages: qubes-core-agent-passwordless-root and qubes-vm-recommended.
  dnf remove --assumeno qubes-core-agent-passwordless-root

  # 5. Remove. --no-autoremove is a second guard, not a substitute for the marks:
  #    without them a later `dnf autoremove` sweeps the rest, and a `dnf remove` of
  #    the last package that still needs one of them takes that one too.
  dnf remove --no-autoremove qubes-core-agent-passwordless-root

  # 6. Must list exactly what step 1 listed.
  dnf autoremove --assumeno
  ```
  The requirement list in step 3 is not yet a list of packages. It carries `rpmlib(...)` feature lines, which are not packages. A name can be virtual (`pulseaudio-daemon`, `desktop-notification-daemon`): pass it to `dnf mark user` as it is, and dnf marks every installed provider, which can be more than one. `--recommends` is there because the dry run cannot show everything. It lists only what would go now; a weak dependency, or any package that something else on the template still needs, is not listed, and would go later together with that something. So take the first batch from the meta-package's own list, and use the dry run for whatever that list missed. Do not add `--skip-unavailable` to `dnf mark`: it turns a mistyped or badly quoted name into a one-line warning and exit status 0, and leaves that name unmarked.

  Each `--assumeno` dry run that has something to show ends with `Operation aborted by the user.` and exit status 1. That is the expected outcome, not a failure. In a non-interactive step pass `-y` to `dnf mark` and to the final `dnf remove`, which otherwise stop at a prompt. On dnf4 (Fedora 40 and earlier) the corresponding forms are `dnf mark install` and `--noautoremove`; those were not tested here.

  Debian:
  ```bash
  # 1. Baseline, before anything changes: what autoremove would already take today.
  apt-get -s autoremove

  # 2. Mark what the meta-package depends on as manual. The Depends field is one
  #    comma-separated line, so split it first. Leave out the package being removed
  #    and any name that is not installed.
  dpkg-query -W -f='${Depends}\n' qubes-vm-recommended | tr ',' '\n' | sed 's/([^)]*)//; s/|.*//; s/^ *//; s/ *$//'
  apt-mark manual <package> [<package> ...]

  # 3. Simulate the worst case. Beyond the two packages it must list nothing that
  #    step 1 did not already list. If it does, mark those names manual as well and
  #    simulate again.
  apt-get -s purge --auto-remove qubes-core-agent-passwordless-root qubes-vm-recommended

  # 4. Purge.
  apt-get purge qubes-core-agent-passwordless-root qubes-vm-recommended

  # 5. Must list exactly what step 1 listed.
  apt-get -s autoremove
  ```
  The `sed` in step 2 strips version constraints and, where the field offers an alternative written `a | b`, keeps the first name; check which of the two is installed if one appears. If `dpkg-query -W -f='${Recommends}\n' qubes-vm-recommended` prints anything, mark those the same way (it printed nothing on the Debian 13 qube measured here). `apt-mark` is not all-or-nothing the way `dnf mark` is: it marks the names it recognises and reports the rest, so read its output. In a non-interactive step pass `-y` to `apt-get purge`, which otherwise stops at its prompt and removes nothing.

  On Debian, plain `apt-get remove` is insufficient: `/etc/sudoers.d/qubes` and `/etc/polkit-1/rules.d/00-qubes-allow-all.rules` are conffiles, so ordinary removal preserves both active root grants. Purge removes them.

  One lasting consequence on either distribution: the template no longer carries `qubes-vm-recommended`, so a package that a later Qubes release adds to that meta-package will not arrive by itself.

  After taking this package route, verify that no grant remains, as a file or as a PAM rule:
  ```bash
  remaining=0
  for grant in \
      /etc/sudoers.d/qubes \
      /etc/polkit-1/rules.d/00-qubes-allow-all.rules \
      /etc/pam.d/su.qubes \
      /usr/share/pam-configs/su.qubes; do
      if [ -e "$grant" ]; then
          printf 'grant remains: %s\n' "$grant" >&2
          remaining=1
      fi
  done
  pam=0
  grep -rnE '(^|[[:space:]])ingroup[[:space:]]+qubes([[:space:]]|$)' /etc/pam.d/ >&2 || pam=$?
  case "$pam" in
      0) printf 'grant remains: the PAM rule above\n' >&2; remaining=1 ;;
      1) ;;
      *) printf 'PAM check could not complete (grep status %s)\n' "$pam" >&2; remaining=1 ;;
  esac
  test "$remaining" -eq 0
  ```
  This must print nothing and exit 0. The `grep` is part of the check because on Debian the `su` grant is a line that `pam-auth-update` wrote into `common-auth`, not a file of its own, and it can outlive the profile if that file was edited by hand. The pattern allows any whitespace between the words, since PAM does. A `grep` that could not read everything counts as a failure, not as clean: it exits 2 in that case even when it also printed a match. Still perform the behavioral checks below: package/file state alone does not prove the three escalation paths are closed.
- **Per-qube, with maintenance required:** leave the package in the shared template and run `gpasswd -d user qubes` from `/rw/config/rc.local` on every boot. Every grant keys on the group, so this closes all three without changing sibling qubes.

Do **not** treat a one-time group edit in the template as durable. In the Qubes 4.3 Fedora packaging, the main core-agent package's `%pre` runs `usermod -a ... --groups qubes` even on upgrades, before its update-only early exit, so a later template update silently re-adds the user and revives all three grants. The group also owns the UpdateVM's `/var/lib/qubes/dom0-updates` staging directory; removing membership can break dom0 update downloads. Do not use the group-removal route on a qube that is, or may become, the UpdateVM.

If you want an authenticated in-qube admin path rather than refusal, set the required password and configure that path explicitly after removing the passwordless grants. An AppVM's `/etc/shadow` and `/etc/group` reset from its template on every boot: put template-wide state in a dedicated template, or re-apply per-qube state from `/rw/config/rc.local` (`chpasswd` from a stored hash + `gpasswd -d user qubes`). Root administration from dom0 via `qvm-run --user root` remains available either way.

**Verify by negation — all three doors, not just the first:**

```bash
sudo -k; sudo id   # must prompt or refuse
pkexec id          # must prompt (or fail without an authentication agent)
su -c id           # must prompt or refuse
```

None may reach `uid=0` without authentication; prompting or refusing is safe. Repeat this check after every boot when using the per-qube route and after every template/core-agent update. Steps are the same whether the value being defended is "agent has the shell" or "DB has the data."

**Don't skip this on the reasoning "but it has no network listener."** Defense in depth here is about *what an in-qube escalation gets you*, not the probability of getting in.

### Pattern G — A secret the human already holds: read it through dom0, pipe it into the target

Pattern C covers a secret that is made inside the target and has to come out. This is the other direction: the human already has the secret, such as an API key from a provider's web page or a token in a password manager, and a target qube needs it. The agent must not see it.

Do not send the human into a terminal of the target qube to paste it. On a minimal template that terminal is a bare xterm, and getting a paste from another qube into a hidden prompt there is where this goes wrong. Pasting into dom0 is no way out, because the inter-qube clipboard does not reach it (Trap 3).

Instead, agree with the human on a qube and a file name. The human saves the secret in that file, in the qube where the password manager runs, and then runs one more step like every other: `bash ~/qctl dom0 <step>`. The step pipes the content to a small script in the target, the receiver, and then offers to delete the file.

The dom0 step:

```bash
QCTL_TARGET=dom0
# ... the rest of the target-guard preamble ...
set -uo pipefail; set +x; export LC_ALL=C
SRC=<password-manager-qube>; FILE=<absolute-path>      # one line, only the secret
VM=<target-vm>; RECEIVER=/rw/config/<service>/set-secret
inq()  { timeout 60 qvm-run --no-gui --no-autostart --pass-io "$@"; }
cap()  { head -c 4100 | tr '\000' '?'; }     # no qube can fill the memory of dom0, and no NUL byte vanishes unnoticed
say()  { echo "$*"; echo "$*" > /dev/tty; }
fail() { say "RESULT: FAILED $*"; exit 1; }
{ : > /dev/tty; } 2>/dev/null || { echo "RESULT: FAILED no terminal to ask in"; exit 1; }
say "Sends the secret in $FILE in $SRC to $VM"
inq "$VM" "test -x '$RECEIVER'" </dev/null >/dev/null 2>&1 || fail "$VM is not running, or has no receiver"

# The dot protects the line ends from $(...), so that a second line is noticed even if it is empty.
secret=$(inq "$SRC" "head -c 4100 ${FILE@Q}" </dev/null 2>/dev/null | cap && echo .) || fail "cannot read $FILE in $SRC"
secret=${secret%.}; secret=${secret%$'\n'}; secret=${secret%$'\r'}
case "$secret" in ''|*[!A-Za-z0-9._~+/=-]*) fail "$FILE is not one line with only a token in it" ;; esac
[ "${#secret}" -le 4096 ] || fail "$FILE is too long"

answer=$(printf '%s\n' "$secret" | inq "$VM" "$RECEIVER" 2>/dev/null | cap); rc=$?
unset secret
[[ "$rc:$answer" =~ ^1:NOT\ SAVED:\ (bad\ input|HTTP\ [0-9]{3}|cannot\ write)$ ]] && fail "$answer"
[ "$rc:$answer" = 0:SAVED ] || fail "no clear answer (exit $rc). $VM may have the new secret or still the old one, so check there first"
say "ROLLBACK: qvm-run --no-gui $VM 'rm -f ~/.config/<service>/env'   (an earlier secret is not kept)"

printf 'Saved. Delete %s in %s now? [y/N] ' "$FILE" "$SRC" > /dev/tty; read -r yes < /dev/tty
if [ "$yes" = y ] && inq "$SRC" "shred -u ${FILE@Q}" </dev/null >/dev/null 2>&1; then say "the file is deleted"
else say "NOTE: delete $FILE in $SRC yourself"; fi
say "RESULT: OK $VM has the secret"
```

The receiver in the target, here for an API key that its provider can check:

```bash
#!/bin/bash
# Answers SAVED with exit 0, or NOT SAVED and one of three reasons with exit 1. Nothing else.
set -u; umask 077; export LC_ALL=C
F=$HOME/.config/<service>/env; new=
trap '[ -z "$new" ] || rm -f "$new"' EXIT
no() { echo "NOT SAVED: $1"; exit 1; }
IFS= read -r secret || no "bad input"      # no line end: the transfer was cut short
case "$secret" in ''|*[!A-Za-z0-9._~+/=-]*) no "bad input" ;; esac
code=$(printf 'Authorization: Bearer %s\n' "$secret" \
  | curl -s -o /dev/null -m 20 -w '%{http_code}' -H @- https://<provider>/<cheap-authenticated-path>) || code=000
[ "$code" = 200 ] || no "HTTP $code"
{ mkdir -p "$(dirname "$F")" && new=$(mktemp "$F.XXXXXX") && printf 'API_KEY=%s\n' "$secret" > "$new" \
  && mv -fT "$new" "$F"; } 2>/dev/null || no "cannot write"
echo "SAVED"
```

What makes it work:

- **The qube and the file are fixed in the step,** where the review sees them, and the step never asks for them. The agent learns these two names, not the content. At a prompt for them somebody would sooner or later enter the secret itself, and it would become an argument of `qvm-run`.
- **Talk to the human on `/dev/tty`, not on stdin and stdout.** `qctl` runs a dom0 step with stdin from `/dev/null` and collects its stdout and stderr in a file. A plain `read` gets nothing, and a prompt shows up only when the step is over. `/dev/tty` is the human's terminal in both directions, and what is written only there does not reach `<step>.out`.
- **Pipes and shell variables only.** `printf` is a shell builtin, so the secret is in no process list. As an argument of `qvm-run`, `curl` or `env` it would be. No temporary file in dom0, no `set -x`, and no here-string with the secret, since bash may write one to a temporary file.
- **Nothing that a qube prints is passed on.** The step compares the whole answer with the few that it knows, and throws away all other output. An error message then cannot carry the secret into `<step>.out`, and the target cannot send escape sequences to the dom0 terminal: `qvm-run` filters those only when it writes to a terminal itself, not into a pipe or `$(...)`.
- **Only exit 0 together with `SAVED` counts as saved.** Before that, the step does not offer to delete the file. After a timeout or a lost connection the secret may or may not be saved, and the step says so.
- **The target tests the secret before it saves it,** so a key that the provider refuses never replaces a working one. Choose an address that really refuses: some answer 200 to any key. The target needs network access to the provider for this, which a deny-all qube (Pattern D) does not have.
- **The form is checked too.** The character set is that of a bearer token. It needs no quoting in the saved file, with one exception: a shell that reads the file expands a `~` at the start of the value. Widen it in both scripts for other kinds of secrets, and then look at how the service reads the file.
- **Two secrets in one step:** take them from two lines of the same file, and say in the step which goes first. Check the number of lines and the form of each value. Name the line that is wrong, never its content.

Install the receiver in an earlier step, with mode 755, in a directory that only root can write to (for example under `/rw/config`), so that the account cannot edit or replace it. This holds only without passwordless root (Pattern F). It does not protect the secret from code that already runs as that account: such code can read the saved file, and can change what the receiver finds in its `PATH`. The receiver runs as the qube's default user. For another account, write `inq --user <account> "$VM" …` in the calls to the target, and add the same option to the `ROLLBACK:` line.

**Verify both ways** (step-script convention 4). Negative, before the first real secret: run the step with an invented one, which must end in `NOT SAVED: HTTP 401` or whatever the provider answers to a wrong key. Positive: the saved file has mode 600 and the right owner, and one real call with the secret works. Then search the service's logs and results for the secret, in a step inside the target. Give it to `grep` on stdin, not as an argument, and never print the match. A search that could not read the secret or one of the logs is a failure, not a clean result:

```bash
s=$(cut -d= -f2- <saved-file>) && [ -n "$s" ] || { echo "RESULT: FAILED cannot read the saved secret"; exit 1; }
printf '%s\n' "$s" | grep -rqF -f - <log-dir>
case $? in
  1) echo "RESULT: OK the secret is not in the logs" ;;
  0) echo "RESULT: FAILED the secret is in the logs"; exit 1 ;;
  *) echo "RESULT: FAILED could not read all the logs"; exit 1 ;;
esac
```

Write both paths in full: the step runs as root, so `~` is not the account's home.

**Rehearse with an invented secret before dispatch,** against a fake `qvm-run` and in a pseudo-terminal, because `/dev/tty` is what differs from every other step.

What this does not do:

- The secret passes through the memory of a dom0 shell. It is in no file there, but if you rule dom0 out for secrets altogether, use another route, such as `qvm-copy` from the qube that holds the secret straight to the target.
- A plaintext copy stays in the source qube until it is deleted. Use the password manager's qube for it, and delete it before the next backup. If that qube has other accounts, create the file in a directory with mode 700. A file under `/dev/shm` is in no backup, and is gone when the qube shuts down. The work qube is the wrong place: the agent has a shell there.

## When to push back on the user

These are the convenience-driven calls that quietly undo architecture decisions. Don't refuse — surface the tradeoff and let the user decide:

- **"Let's install a VPN/Tailscale on the DB qube for SSH access."** This pre-empts qrexec-vs-tailnet transport decisions for the app→DB path. Ask whether that decision has been made deliberately. If interactive admin from another qube on the same host is the actual goal, `qvm-run --auto <vm> xterm` gives the ergonomics without the listener (`--auto` auto-starts the qube if not running; the short form `-a` is the same flag but less self-evident in docs).
- **"Just open port 22 on the AppVM for now, we'll harden later."** Harden-later doesn't tend to happen. Suggest the xterm-via-qvm-run path instead.
- **"Can you just automate the whole provisioning?"** Suggest chunked scripts the user can review between phases. Echo what's about to happen at each phase. Print verification output. Build-in idempotency at chunk boundaries, not "atomic-or-bust" macros.
- **"Use the shared template, save disk."** If the service you're installing isn't already intended for that template, clone first. Disk is cheap; surface from leaking service binaries into unrelated AppVMs isn't.
- **"Add a `host` line to pg_hba.conf temporarily for debugging."** TCP listeners on AppVMs that were scoped to Unix-socket-only are how the security posture slips away one debug session at a time. Suggest `qvm-run --no-gui -u root <vm> 'sudo -u postgres psql ...'` instead.

## Final note on automation

Build helper scripts that *support* the user as a step-by-step reviewer — not scripts that take the user out of the loop. The Qubes audience trusts what they can audit; design for that. If a script's behavior isn't visible from reading it in 30 seconds, split it.

When you're about to write a 200-line "do everything" script, ask: would the user be happier with this as five 40-line scripts they can run in sequence, each with an `echo` of what it's about to do?
