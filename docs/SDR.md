[English](SDR.md) | [简体中文](SDR.zh-CN.md)

# SDR and RF

## Supported line

- Hardware: USRP B210-compatible USB3 device; Compose passes `/dev/bus/usb`
  with required privileges and uses an isolated Docker bridge.
- Runtime: Ubuntu 22.04, UHD 4.1, native OpenBTS 5.0 and Asterisk.
- The project-owned management plane is Go. OpenBTS/UHD remain C/C++, and
  upstream UHD uses Python/Mako in the Docker builder stage only.
- Release 2.1 has one production `deploy/docker/Dockerfile` and one
  `deploy/docker/docker-compose.yml`; the former `.uhd4` definitions are retired.

## Radio constraints

| Field | Release 2.1 rule |
|---|---|
| `arfcns` | exactly `1` |
| GSM 900 `c0` | `0..124` or `975..1023` |
| DCS 1800 `c0` | `512..885` |
| `lac` | `1..65279` software-compatible range |
| `ci` | `0..65535` |

Before any `POST /api/v1/cell`, verify local spectrum permission, the correct
antenna and band, a physical RF kill path, and safe separation. Never leave a
transmitting cell unattended.

## Health and ownership

`GET /api/v1/health` is an HTTP/control-plane health report.
`GET /api/v1/cell` reports managed process state:

- `state`: `stopped|transitioning|degraded|running`;
- `ready`: all five managed processes are alive;
- `sms_ready`: OpenBTS and smqueue are alive;
- `voice_ready`: OpenBTS and Asterisk are alive.

These flags do not claim RF lock, successful transmit, handset attach, SMS
delivery, or voice quality. Only run an exclusive `uhd_usrp_probe` when the cell
and transceiver are stopped; a busy probe while the transceiver owns the B210 is
not evidence that the device disappeared.

## Network path

```http
GET /api/v1/network?iface=eth0
PUT /api/v1/network
Content-Type: application/json

{"iface":"eth0"}
```

`PUT` validates the interface and applies the managed MASQUERADE rule
idempotently while the cell is stopped. `eth0` is the container's bridge
uplink, not a host NIC. OpenBTS assigns handset data from `192.168.99.0/24`;
the rule translates that source to the GSM container address, after which
Docker's bridge performs normal outbound translation on the host. Container
IPv4 forwarding is enabled explicitly by Compose.

`persisted:false` means the managed rule is runtime state in the **container
network namespace** and must be reapplied after container recreation. The Go
process neither edits the host's global Docker firewall nor accepts an
arbitrary shell fragment: the validated interface is one argv value.

Only the Go management API is published as host TCP 8082. The native
loopback/intra-container paths remain private: Asterisk SIP 5060, OpenBTS SIP
5062 and RTP 16484–16581, smqueue 5063, sipauthserve 5064, OpenBTS CLI 49300,
TRX 5700, and Asterisk RTP 20000–22000. External trunks, handover peers, or
remote RTP require a separate reviewed deployment profile; they are not part
of the default single-container contract.

## Board-specific historical note

The lab previously verified an Artix-7 B210-compatible board with a matching
clone FPGA image. A stock Spartan-6 image can load but be rejected by FX3. Keep
the board-matched image pair and never infer compatibility from upload progress
alone. Specific serials, host interfaces, and live-stack names are deliberately
omitted from the 2.1 contract.

If a USB device wedges or vanishes, stop the cell and recover at the physical or
hypervisor USB layer. Do not unbind a live device while its FPGA/transceiver is
active.

## Evidence to retain

For an SDR-host release acceptance, retain image ID/tag, Compose status,
`GET /health`, cell lifecycle responses, process/native logs, attach evidence,
SMS submission plus independent receipt evidence, completed-call CDR, and final
stop/persistence checks. Do not mark 2.1 verified from local Go tests alone.
