[English](SIM.md) | [简体中文](SIM.zh-CN.md)

# SIM and subscribers

Release 2.1 has no SIM-writer endpoint. SIMs are provisioned externally; the API
exposes only non-secret identity/number state. Ki and other authentication
material are never returned.

## State model

| Resource | Source | Meaning |
|---|---|---|
| `GET /api/v1/connections` | volatile `/var/run/TMSITable.db` plus live CLI observations | current observed attach data; not a durable online/offline assertion |
| `GET /api/v1/subscribers` | persistent Asterisk `sqlite3.db` | provisioned identities and authoritative number bindings |
| `GET /api/v1/subscribers/{imsi}` | persistent Asterisk `sqlite3.db` | one subscriber; `number` may be `null` |

The persistent database lives at `/data/state/asterisk/sqlite3.db` and is exposed
to Asterisk at its native path. The TMSI database is volatile and may not contain
a disconnected subscriber.

### Interpret registration evidence

TMSI/SGSN rows are observations of native registration activity, not an
admitted or online-device list. The additive `auth` and `reject_code` connection
fields are optional during a rolling 2.1 upgrade and are nullable integers when
present. They preserve native recorded values rather than calculating a new
status: `0=unauthorized`, `1=registrar-authorized`, `2=open-registration`, and
`3=fail-open`. None is a real-time online guarantee. `reject_code:4` has multiple
possible registration-failure causes and does not alone prove a Ki mismatch.

A synthetic, redacted diagnostic pattern may look like this:

```text
GPRS.Enable=0
SGSN.IPs=
connections: 3 synthetic source rows; each has native TMSI absent, number=null, ip=null, auth=0, reject_code=4
SIP_BUDDIES rows=0; DIALDATA rows=0
sipauthserve: repeated IMSI unknown
network: rule_present=true; ipv4_forwarding=true
```

This pattern shows an observed, rejected registration attempt with no persistent
subscriber rows; it does not show three admitted handsets. `ip:null` is also
compatible with healthy NAT: a handset packet-data address appears only after
GPRS is enabled and PDP/SGSN setup succeeds. SMS uses GSM signalling and does
not require that handset data IP. The parser takes `number` from the fixed
native number column and packet-data IPs from `SGSN.IPs=`; a scheduling token
such as `WELCOME_SENT 1` must not become phone number `1`.

The cell PLMN (for example `001/01`) is the broadcast MCC/MNC, not an IMSI-prefix
allowlist. A SIM with a different home PLMN placeholder such as `001/11` may try
manual selection, but it must still satisfy the active admission policy. In the
strict registrar mode that means matching provisioning and authentication;
explicit open-registration rules are a different policy, and an empty matching
rule does not enable them. Automatic selection is not restricted to an exact
IMSI-prefix match and may select a permitted roaming network. See 3GPP/ETSI TS
23.122, automatic and manual network selection, clauses
[4.4.3.1.1 and 4.4.3.1.2](https://www.etsi.org/deliver/etsi_ts/123100_123199/123122/18.11.00_60/ts_123122v181100p.pdf).

An empty configured welcome message causes no normal welcome SMS submission.
`WELCOME_SENT` is only a native scheduling marker, not delivery evidence. An API
HTTP `202` likewise means submitted, not delivered; verify handset receipt
separately.

At container startup, the image migrates only the two known legacy normal/open
registration welcome defaults (the old addx IMSI prefix and the upstream test-
network IMSI prefix) to the short `101`/`411` onboarding instruction. Operator-
written text and an intentionally empty value remain unchanged. This does not
clear an existing `WELCOME_SENT` marker or prove handset receipt.

This LUR welcome is separate from the `SC.Register.Msg.WelcomeA/B` reply sent
after a successful `101` number registration; those values live in the smqueue
database and are not managed by `GET/PATCH /api/v1/config`.

## Reattach after an open-registration deployment

For the temporary-identity attachment deadlock and automatic NAT repair on
explicit start, see [GPRS-RECOVERY.md](GPRS-RECOVERY.md).

On this pinned OpenBTS build, the built-in SGSN/GGSN parses but does not select
or reject a route by APN, and allocates IPv4 addresses. Configure the handset as
follows:

| Setting | Value |
|---|---|
| APN | `internet` (a conventional label, not an admission whitelist) |
| APN type | `default` |
| APN protocol and roaming protocol | IPv4 |
| Username/password | empty |
| Authentication | None |
| MCC/MNC in the handset APN | keep the SIM-derived values |
| Mobile data, data roaming | enabled for this test SIM |

This implementation processes IPCP DNS options, not PAP/CHAP credentials. Verify
`GGSN.DNS` points to a handset-reachable upstream DNS server, not the Docker
resolver `127.0.0.11` or host loopback stub. The address must also pass the native
GGSN firewall policy.
Implementation references: pinned `SGSNGGSN/GPRSL3Messages.cpp`,
`SGSNGGSN/Ggsn.cpp`, `SGSNGGSN/miniggsn.cpp`.

### Fresh-volume packet-data defaults

Only when creating a new OpenBTS database, startup sets `GPRS.Enable=1`,
`GPRS.Channels.Min.C0=2`, `GPRS.Channels.Min.CN=0`, and initializes `GGSN.DNS`
from `GSM_GPRS_DNS` (default `1.1.1.1`). Set that environment value to a reachable
upstream IPv4 DNS server before the first initialization. Loopback and non-unicast
values are rejected. Existing volumes retain their entire GPRS/DNS configuration,
including an intentional `GPRS.Enable=0`; changing the environment later does not
overwrite that database. Enabling these defaults does not prove successful PDP,
DNS or Internet traffic; container forwarding/NAT and handset acceptance are
separate checks.

### Modern GMM attach compatibility

The image applies `0004-gmm-optional-tv-ies.patch` to the pinned
`SGSNGGSN/GPRSL3Messages.cpp`. The optional-IE parser now consumes the one-octet
`C-`, `D-`, `E-`, and `F-` TV fields without reading a nonexistent TLV length;
it also stops MBMS context status from falling through into classmark parsing.
Truncated TLVs remain errors, with diagnostic metadata instead of a complete
identity-bearing frame. These field formats are specified in
[TS 24.008, table 9.4.1](https://www.etsi.org/deliver/etsi_ts/124000_124099/124008/19.05.00_60/ts_124008v190500p.pdf)
and the compatibility issue was reported in
[upstream PR 9](https://github.com/RangeNetworks/openbts/pull/9).

The 2026-09-08 read-only inspection found repeated `Premature end of GPRS GMM
message type 1 AttachRequest` errors while GPRS, the TUN route, forwarding and
NAT were already enabled. This source defect matches that failure mode, but the
specific handset IE was not captured; it is not a confirmed explanation for
every observed failure. The builder compiles and runs the actual optional-IE
method in isolation with a checked frame adapter. That regression is not a full
GMM attach or handset Internet test. After deployment, verify a fresh packet
attach, PDP-assigned IP, bidirectional TUN/NAT counters, DNS and handset HTTP.

1. With the cell stopped, verify the persisted registration/GPRS settings and
   apply `PUT /api/v1/network` with `{"iface":"eth0"}` after container recreation.
2. Start using either the preset request or complete custom parameters, then
   enable 2G on the test phone and manually select the test PLMN if needed.
3. Reattach by toggling airplane mode. A newly accepted open-registration
   observation normally has `auth:2`; this is not a continuing online guarantee.
   `ip` remains null until packet attach and PDP activation succeed.
4. Verify the welcome SMS on the handset, then send one manual test:

   ```http
   POST /api/v1/sms
   Content-Type: application/json

   {"imsi":"IMSI","sender":"101","text":"hello"}
   ```

   Replace `IMSI` with the owned test SIM's 15-digit identity. Receipt, not `202`,
   is acceptance evidence. Direct IMSI-addressed MT SMS does not require a bound
   receiving number or data IP.
5. An empty TMSI seed after container recreation allows a fresh welcome attempt;
   changing the message alone does not clear `WELCOME_SENT`. Open-registration
   admission does not create persistent subscribers or number routes.

If OpenBTS/transceiver exits with `UHD: Receive timed out`, stop the cell and
inspect USB passthrough/UHD logs. A healthy management container does not resolve
that radio failure.

On 2026-09-08 the operator confirmed handset registration and SMS transmit/receive.
Caller-number display and packet-data/DNS/Internet traffic remain separate live
acceptance items. Management, database, parser and container-health checks alone
do not close them.

## Bind a number

### From the handset

Reply to shortcode **101** with a **7–10 digit** number, for example `10000001`.
This native smqueue onboarding path creates the persistent subscriber/routing
rows. Repeat the same number to request its confirmation again; a different
number on an already-bound SIM does not silently replace the binding. Send a
short ASCII message such as `info` to **411** to query system/number information.
To change a number, use the API below.

The native shortcode's length policy differs from the API's 2–15 digit update
policy. Number-taken and invalid-input responses are native SMS replies, not HTTP
responses. Wait for handset receipt, and inspect `/api/v1/subscribers` to verify
the authoritative binding. `connections.number_source` identifies whether a
displayed number came from that registry or the volatile TMSI fallback.

For the single-container deployment, Asterisk must accept OpenBTS contacts at
`127.0.0.1`. The image ships a deny-by-default contact ACL with only this IPv4
loopback address allowed; external contacts and guest calling remain restricted.
An Asterisk `603`/contact-ACL failure after `101` may occur **after** number rows
were inserted; do not delete or recreate them just because confirmation was
missing.

Welcome SMS content is limited to a short ASCII instruction in this native
build. The configured message is followed by the native IMSI suffix; avoid
duplicating “Your IMSI is IMSI”. Historical welcome messages do not change when
the configuration changes, and `WELCOME_SENT` is not a delivery receipt.

```http
PUT /api/v1/subscribers/IMSI/number
Content-Type: application/json

{"number":"NUMBER"}
```

- `IMSI` is exactly 15 decimal digits; the subscriber must already exist in both
  required Asterisk registry rows.
- `NUMBER` is 2–15 decimal digits and must be unique across both native tables.
- `111` is reserved for the local voicemail application; `112` and `911` are
  reserved emergency codes and cannot be bound as subscriber numbers.
- Both Asterisk records update in one SQLite transaction. A conflicting number
  returns HTTP `409`; a missing registration returns `404`.
- The response includes `binding_consistent` and `tmsi_projection`. TMSI update
  is a best-effort projection: `updated|not_present|unavailable|failed`.

This lab dialplan provides no PSTN interconnection and makes no real emergency
calling guarantee. Reserved-code handling only prevents accidental subscriber
assignment.

## Caller-number display

Both the realtime `phones` entry and `from-openBTS` initialize caller identity
from the configured peer resolved by `chan_sip`, then look up its bound number
through ODBC. Caller-controlled `P-IMSI`/display-name headers are not registry
lookup keys. Only a valid 2–15 digit mapping replaces caller ID and CDR identity;
unknown peers or invalid/empty mappings preserve the original values. The
outbound handset path no longer overwrites caller ID with an empty CDR field.

`scripts/tests/test_callerid_image.sh` exercises the resolver with isolated
Asterisk Local channels and synthetic registry data, without RF or the live
database. This does not replace handset-to-handset incoming-number acceptance.

## Unbind a number

```http
DELETE /api/v1/subscribers/IMSI/number
```

Unbinding clears the number/routing fields transactionally. It does not delete
the subscriber, rewrite the SIM, or imply that a currently attached device has
detached.

## Safe workflow

1. Back up `/data/state/asterisk/sqlite3.db` with SQLite `.backup`.
2. Use a dedicated placeholder/test IMSI and a number absent from the registry.
3. Compare `GET /subscribers/{imsi}` before and after `PUT`.
4. Treat `GET /connections` as observation only.
5. Exercise voice/SMS and verify delivery separately.
6. Use `DELETE .../number` to remove the test binding when complete.

Postman binding/unbinding requests execute directly when Send is pressed; no
additional client enable switch is required. Use GET requests for read-only
inspection, and send each write individually rather than running the entire
collection.
