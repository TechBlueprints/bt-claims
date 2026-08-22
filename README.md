# bt-claims — superseded, archived

> **This repository is closed.** The convention and its reference
> implementation now live in one place:
> **[bleak-connection-manager](https://github.com/TechBlueprints/bleak-connection-manager)**,
> as `src/bleak_connection_manager/claims.py`.
>
> Nothing is lost by the move. That file is still one stdlib-only module
> with no imports from the rest of that package, and its docstring is
> still the complete specification — a service wanting adapter
> coordination *without* the bleak catcher copies that one file, exactly
> as it copied this one. Maintaining byte-identical copies in two
> repositories was manual work that every convention bump had to
> remember; the final bump here (0.4.0, MAC-keyed adapter identity) was
> the third.
>
> This repository is left at convention 0.4.0 for reference. New work,
> including any further convention versions, happens in
> bleak-connection-manager.


Informal cross-service Bluetooth adapter coordination through heartbeat claim
files in `/run/bt-claims`.

Several BLE services on one host (a Victron GX device, a Home Assistant box, a
Raspberry Pi) share a handful of Bluetooth adapters, and none of them can see
what the others are doing. bt-claims is a file convention any service can
follow **without linking a library or coordinating a rollout** - a shell
script participates with `touch`, `ls` and `noclobber`. `bt_claims.py` is a
reference implementation, deliberately a single stdlib-only file so projects
can vendor it verbatim.

## The convention

**Directory:** `/run/bt-claims/`. tmpfs: a reboot clears every claim, which is
also what makes `hciN`-keyed names safe against USB renumbering - claims are
statements about the *current* numbering by *live* processes, and both die
with the boot.

**Three claim kinds, visible in the filename:**

```
hci4.scan            hard claim: one well-known name per adapter.
                     "I am actively scanning here; use another card."
                     Created with O_EXCL, so racing claimants cannot both win.

hci3.use.<owner>     soft claim: one file per claimant.
                     "I am using this card, but I can share if you cannot
                     find another." Never blocks, only ranks.

hci2.link.<k>        link slot: one numbered exclusive claim per established
                     connection, on adapters with a known LE link capacity.
                     Created with O_EXCL like a hard claim. All of
                     k = 0 .. capacity-1 held live means "this card is full;
                     go elsewhere or back off."
```

**File content** is one line: `<pid> <service> <since-epoch>`.

**Heartbeat:** the writer touches its file every 10 seconds; the mtime is the
heartbeat.

**Liveness:** a claim is live when the pid in it is alive (`kill -0`, or
`test -d /proc/<pid>` from shell) **and** the mtime is within 30 seconds.
The pid check makes a crash visible immediately; the TTL bounds how long a
wedged-but-alive process can monopolize a card.

**Cleanup needs no owner:** anyone who sees a file failing *both* checks
unlinks it. Unlink races are harmless (the loser gets ENOENT), and a live
writer whose file was wrongly reaped recreates it on its next heartbeat. A
hard claimant recreates with O_EXCL and concedes if another process took the
name meanwhile, so a card never ping-pongs between owners.

**Placement**, for a service choosing among its allowed adapters:

1. Drop adapters with a live hard claim held by someone else.
2. Sort the rest by live occupancy (soft claims, plus link slots where
   implemented), then by your own preference order.
3. Take the first. Write your claim.
4. If every allowed adapter is hard-claimed, use your preferred one anyway
   and log it. A scanner's claim must never keep a critical service off the
   air. **Coordination is an optimization, not a gate** - the same rule
   covers an unusable claim directory.

Soft claims are shareable by design, so two services placing at the same
moment may briefly co-locate. Distinct preference orders make that rare, and
it is legal when it happens.

## When to hard-claim

Hard claims are about *activity*, not identity. There is no such thing as "a
scanner service" - every service is a scanner whenever it scans, including a
ten-second discovery fallback when a device is missing from the BlueZ cache.
Hold the hard claim for the duration of any active scan, however brief, and
release it when the scan ends. A continuous scanner degenerates to a
permanent claim; a cache-miss fallback holds it for seconds. If the claim is
already held by someone else, scan anyway - the convention never gates - but
your placement should already have steered you off that card.

The one non-scan use of the hard claim is adapter maintenance (a reset or
power-cycle in progress): it means the same thing, "this card is unavailable
to you right now."

## Link slots

Cheap USB dongles have hard LE link limits (a CSR8510 tops out at a handful of
concurrent connections), and a connect attempted past the limit fails in
confusing ways. Link slots meter established connections on such adapters: a
service takes one `hciN.link.<k>` file per connection it holds, chosen by
trying `k = 0, 1, ...` with O_EXCL up to the adapter's capacity, and releases
it when the connection ends - including unexpected drops, via the client's
disconnected callback. Heartbeat, liveness, and anyone-may-reap work exactly
as for every other claim file.

Capacity is deployment configuration, not recorded on disk - dongle limits
are not discoverable, so an operator states them and participating services
should agree. A capacity disagreement degrades gracefully: exclusivity per
filename always holds, only the metering becomes as loose as the loosest
config.

Slots are the one place the convention gates: an adapter whose slots are all
held live is *full*, and the right move is to try another card or fail fast
so the caller's retry logic backs off (raising an error whose message
contains "connection slot" gets bleak-retry-connector's dedicated 4-second
backoff). That is not a break with "coordination is an optimization": a link
cap is a statement of physics by the operator, not a courtesy between
services - the connect past it was going to fail anyway. Adapters with no
configured capacity have no slot files and no gating.

Link slots are a later, purely additive extension. Implementations that
predate them ignore `link.*` names harmlessly: placement just doesn't count
them, and slot users reap their own stale files. `bt_claims.py` in this
repository implements the full 0.2 convention (`claim_slot`, qualified soft
claims, the `claims()` snapshot, `foreign_use`, heartbeat validity checks),
and is kept byte-identical with `bleak_connection_manager/claims.py`, the
same implementation embedded in `bleak-connection-manager`. Note for 0.1
vendorers upgrading: `Claim.hard` was renamed `Claim.exclusive` (scan claims
and link slots share the recreate-and-concede behavior).

## Participating from a shell script

```sh
# hard-claim hci4 for scanning (noclobber gives O_EXCL semantics)
set -o noclobber
if echo "$$ my-scanner $(date +%s)" > /run/bt-claims/hci4.scan 2>/dev/null; then
    while scanning; do touch /run/bt-claims/hci4.scan; sleep 10; done
    rm -f /run/bt-claims/hci4.scan
fi

# is a claim live?
pid=$(cut -d' ' -f1 /run/bt-claims/hci4.scan)
test -d "/proc/$pid" && test "$(( $(date +%s) - $(date -r /run/bt-claims/hci4.scan +%s) ))" -le 30
```

## Using the reference implementation

```python
from bt_claims import ClaimManager

claims = ClaimManager(owner="my-service.instance-0")

# a connecting service: place among allowed adapters and publish usage
adapter, claim = claims.choose(["hci1", "hci2", "hci3"])
# ... connect via adapter; the manager heartbeats the claim ...
claims.release(claim)  # when the connection ends

# a scanning service: exclusive claim
claim = claims.claim_hard("hci4")
if claim is None:
    ...  # someone live is already scanning there
```

Every method degrades rather than raises: an unusable claim directory behaves
as "no claims anywhere" and the caller proceeds uncoordinated.

## Vendoring

Copy `bt_claims.py` into your tree. It imports nothing outside the standard
library and starts at most one daemon thread (the heartbeat), lazily, on the
first claim actually held. The module docstring restates the full contract,
so the copy is self-documenting.

Known vendored copies: `venus-os_dbus-serialbattery` (`ext/bt_claims.py`,
behind `BLUETOOTH_ADAPTER_CLAIMS = soft`); `bleak-connection-manager`
(`ext/bt_claims.py`, kept in lockstep with this file, alongside the same
implementation embedded as `bleak_connection_manager/claims.py`).

## Non-goals

- **Scan serialization.** BlueZ >= 5.50 merges discovery sessions across
  processes; two processes scanning one adapter do not conflict. The hard
  claim is about radio *time*, not D-Bus legality.
- **Connection-attempt throttling.** Link slots meter *established*
  connections; serializing in-flight connect *attempts* (so a dongle is not
  asked to set up several links at once) remains out of scope. Historical
  note: `bleak_connection_manager` v1's flock scheme
  (`/run/bleak-cm-{adapter}-slot-{N}.lock`) filled both roles and is frozen
  on its `v1-main` branch; v2 uses `hciN.link.<k>` claims exclusively, so
  the two conventions are now unified rather than coexisting.
- **Enforcement.** Nothing stops a service ignoring the directory. That is
  what "informal" means: the convention rewards participants and never
  punishes bystanders.
