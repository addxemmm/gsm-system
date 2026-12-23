[English](GPRS-RECOVERY.md) | [简体中文](GPRS-RECOVERY.zh-CN.md)

# GPRS identity exchange and NAT recovery

## Observed failure

The September 9 inspection found working circuit-switched calls/SMS but no
observed handset packet IP. GPRS was enabled and container forwarding was on,
yet the GSM MASQUERADE rule was absent after restart. Native logs repeatedly
reported `Attempt to send TBF assignment on CCCH to MS without an IMSI?`, followed
by failed downlink TBFs. The SGSN snapshot contained a deregistered context with
no PDP IP. These are two different failure points; repairing NAT alone does not
complete GPRS attachment. Container HTTP and an independent HTTPS probe worked,
which establishes container egress, not handset egress.

## Pre-IMSI assignment

A handset can begin packet registration with a temporary identity. The SGSN
then needs to send an Identity Request before it knows the IMSI. In the pinned
public OpenBTS source, `sendAssignmentCcch` returned immediately on an empty
IMSI, blocking the very downlink needed to obtain it.

Patch `0007-gprs-pre-imsi-ccch-assignment.patch` removes that early return only
for the existing GPRS Immediate Assignment path. The public-release paging queue
sends its prebuilt assignment addressed by TLLI, not an IMSI-based GSM page.
It does not invent an IMSI, copy circuit-switched registration identities, grant
subscriber admission, change authentication or merge foreign/local TLLIs by guess.

This reasoning is specific to the pinned public pager. If upstream adds IMSI
paging groups, revalidate this patch and its queue/constructor assumptions before
changing the source revision. Normal circuit-switched paging remains unchanged.

## Network gate

All explicit cell-start forms now call the same idempotent GSM NAT helper after
input/interface/hardware checks and before native service launch. The rule is
limited to source `192.168.99.0/24`, the selected container uplink and MASQUERADE.
It is added only when absent; command failure returns HTTP 503 without launching
native services. The API `PUT /network` shares that helper and retains its stopped
precondition. No sysctl or global firewall policy is changed.

`persisted:false` remains accurate: rules live in the network namespace, not a
saved firewall service. A later explicit start restores a missing rule; there is
no automatic container or RF restart. `restart: "no"` remains the Compose policy.

## Verification boundaries

### PDP present but browsing fails

On September 9 the follow-up handset test reached `GmmRegisteredNormal` with
PDP addresses. Bounded TUN header inspection showed DNS requests and upstream
responses separated by about 3–5 ms; it did not prove the responses were delivered
over the air. Repeated downlink assignment/ACK failures remained. A `G` icon,
an IP in the connections API, or a DNS reply at TUN is not end-to-end acceptance.

The current installation is testing this conservative profile (native CLI commands,
not new HTTP routes). Values are written to its OpenBTS database; they are not
global image defaults and do not require an image rebuild:

```text
devconfig GPRS.Codecs.Downlink 1
devconfig GPRS.Codecs.Uplink 1
config GPRS.Multislot.Max.Downlink 1
config GPRS.Multislot.Max.Uplink 1
```

First, only coding was changed from `1,4` to `1`: the same MS accumulated
additional bidirectional payload, and recent decoder/ACK statistics improved.
Later, idle-state downlink assignment failures still occurred; the per-MS slot
limits were reduced from downlink `3` / uplink `2` to `1` / `1` as the next trial.
Reconnect the handset before judging the new slot limits, and verify actual
assigned TN lists. Existing allocations are not immediately rewritten by config.

Do not equate the CLI PDCH FER with handset downlink FER: it is the BTS receive
decoder statistic. The pinned automatic CS1/CS4 selector uses received burst RSSI
for both directions, not a downlink ACK-quality adaptation loop. Current evidence
supports this installation's CS1 trial, not a universal claim that CS4 is broken.
Keep frequency, transmit power, PDCH pool and other variables unchanged. Original
values above allow reversal if the trial does not help. RX gain remains the earlier
temporary runtime setting, separate from these persistent GPRS keys.

Handset checks: disable Wi-Fi for this test, allow mobile data and test-SIM data
roaming, leave APN proxy/port blank, and temporarily disable strict Private DNS
to isolate encrypted-DNS setup failures. Test a small explicit HTTP page before
large HTTPS pages. These are diagnostic steps, not proof the network is fixed.

- Native regression must cover unknown/known IMSI, preserve TLLI targeting,
  exercise relevant production queue/constructor methods and demonstrate the
  original-source failure.
- Go regression checks NAT creation/idempotence/failure and startup ordering.
  The isolated SMS image suite uses an inert firewall fixture, not real RF or
  production firewall rules.
- Live acceptance needs handset reattachment, registered SGSN/PDP state, a
  packet IP, bidirectional TUN/NAT traffic, DNS resolution and a small web page.
  Phone call/SMS success alone is insufficient.

See [SIM setup](SIM.md), [operations](OPERATIONS.md), and the dated
[release record](RELEASE-2.1.md) for actual validation results.
