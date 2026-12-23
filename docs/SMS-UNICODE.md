[English](SMS-UNICODE.md) | [简体中文](SMS-UNICODE.zh-CN.md)

# Native Chinese SMS decoding

## Cause and change

Pinned smqueue revision `e168a262db311231c51cf7295f9bd1f440567485`,
`SMS/SMSMessages.cpp:TLUserData::decode`, only handled DCS `0` and `244..247`.
DCS `0x08` threw `SMSReadError`; `smqueue.h:get_text` caught this and returned
no decoded text. Therefore the keyed `GSM_SMS_V1` observation could contain no
Chinese text even when the Go parser correctly accepted valid UTF-8 hex.

Patch `0006-smqueue-ucs2-decode.patch` adds strict BMP UCS-2 decoding for
`0x08` and class-bearing `0x18..0x1b`. It combines big-endian code units after
reading bit-reversed octets, emits UTF-8, checks TP-UDL against available bytes
and 140-octet maximum, bounds any UDH skip and rejects odd text lengths or
surrogate code units. Unsupported DCS remain unsupported; no replacement
characters or raw-byte encoding guesses are introduced. UDH is skipped, not
reassembled or interpreted as a delivery receipt.

Encoding definitions: [3GPP TS 23.038, section 4 and 6.2.3, via ETSI](https://www.etsi.org/deliver/etsi_ts/123000_123099/123038/18.00.00_60/ts_123038v180000p.pdf).

## Forwarding boundary

The existing native TPDU path does **not** re-encode decoded UTF-8 as GSM7:
`smsc.cpp:recode_tpdu(SUBMIT)` passes `submit->UD()` to `create_sms_delivery`;
`TLDeliver` copies this `TLUserData`; `TLDeliver::writeBody` writes its DCS,
UDHI and user data. `TLUserData::write` preserves the original packed bytes.
The patch only changes `decode() const`, not these forwarding methods.

## Deterministic checks

After applying 0006 to the pinned source on the SDR build host:

```sh
sh compat/tests/test-sms-ucs2.sh third_party/smqueue/SMS/SMSMessages.cpp
go test ./internal/parser ./internal/api ./internal/contract
```

The native harness extracts the **production** `decode`, `parse` and `write`
methods, compiles with C++11 warnings as errors, and uses a bounds-checking
BitVector test double. It tests Chinese, mixed BMP, GSM7 regression, class DCS,
8/16-bit concatenation headers, empty/maximum payloads, malformed lengths,
unsupported DCS and surrogates, plus unchanged on-wire payload after decoding.
It reverse-applies the patch and verifies the original rejects DCS `0x08`.
Go tests check lossless UTF-8 hex → parser → API JSON and documentation limits.

Native full compilation and two-handset acceptance are separate gates.
The 2026-09-08 release at revision `8466188416a7` passed native image compilation,
the extracted-method regression/negative control, Go race/vet and four isolated
image suites. Two-handset radio acceptance remains pending.
Test short Chinese text in both directions and compare handset content with
the keyed observation; inspect metadata/error counts without publishing real
SMS contents or subscriber identities. Delivery delay, paging, voice setup and
UHD recovery are separate issues; this decoder change is not evidence that
those paths are healthy.
