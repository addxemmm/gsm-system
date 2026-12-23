[English](VOICE-DIAGNOSTICS.md) | [简体中文](VOICE-DIAGNOSTICS.zh-CN.md)

# Local voice diagnostics

| Number | Function | Limit |
|---|---|---|
| 2600 | Echo: hear your own voice; press # to exit | 60 seconds |
| 2602 | Digital milliwatt test tone | 30 seconds |

These are built-in Asterisk services, not subscribers. No number binding,
external SIP trunk, prompt package or second handset is required. The call
must still reach Asterisk through a working GSM signaling and voice channel.

Both numbers have exact routes in the `phones` and `default` contexts, so
the generic subscriber lookup cannot route them toward an absent PSTN trunk.
The old broad demo file remains excluded: it includes shell commands, host
information and recording helpers unrelated to these two diagnostics.

The number-binding API reserves these numbers and returns HTTP 422. Existing
bindings must be checked for conflicts before deploying restored service routes;
do not silently reassign a subscriber's number.

`test_callerid_image.sh` originates synthetic Local calls through `phones`,
`default`, and `from-openBTS`, verifies answered Echo/Milliwatt execution, and
cleans up the test container. This proves routing/modules, not RF audio quality.

Live acceptance: start the cell, attach a test SIM, dial 2600 and then 2602.
Confirm echo/tone before testing a second handset. If both built-in calls fail,
inspect OpenBTS channel allocation, radio continuity and SIP response codes
before changing peer-number routing. The radio timeout patch is documented in
[UHD-RX-RECOVERY.md](UHD-RX-RECOVERY.md).

## Outstanding live acceptance

The pre-update production log also showed TCH reassignment targeting a channel
still in RequestRelease/ReassignTarget, L2 ERROR, a late paging response without
an MM record, and peer-call SIP 502/cause 27. Those are different from the missing
test-number route (cause 3). The bounded RX timeout patch is not evidence that
every radio allocation or paging fault has been repaired.

The pinned smqueue delivery state machine waits 15 seconds for confirmation,
then 60 seconds before a failed attempt is retried; an address-lookup error can
wait 300 seconds. These explain how a missed delivery can become a long delay,
but current NOTICE logs do not attribute a particular handset SMS to that path.
The read-but-unused `SIP.Timeout.MessageResend` setting does not override this
state table. This release does not silently tune these timers.

For acceptance, use distinct test texts and note send/receive times for each
direction and API-to-handset delivery. Correlate the transaction's paging,
TCH assignment, SIP result and ACK before choosing a timer or radio adjustment.
A fast local 101 service response does not establish another handset's MT
paging health. Keep existing bindings and GPRS settings during comparison.
