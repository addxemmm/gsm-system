[English](UHD-RX-RECOVERY.md) | [简体中文](UHD-RX-RECOVERY.zh-CN.md)

# UHD receive timeout recovery

## Observed failure

The pinned OpenBTS UHD adapter treated one empty `recv(..., 0.1, true)` timeout
as unrecoverable and immediately exited the transceiver. The observed next
failure was OpenBTS's TRX clock watchdog about nine seconds later. The remaining
SIP/SMS/voice helper processes made the cell status `degraded`, not `stopped`.
This chain was observed more than once; it is not evidence that Docker networking
caused the radio failure.

UHD defines `ERROR_CODE_TIMEOUT` as no packet received before the implementation
timeout, not proof that the device is permanently disconnected. See the
[official RX metadata reference](https://files.ettus.com/manual/structuhd_1_1rx__metadata__t.html)
and [receive API](https://files.ettus.com/manual/classuhd_1_1rx__streamer.html).

## Bounded recovery

- Retry empty timeout results in the same receive loop, with a limit of ten
  timeouts and a 1,000 ms steady-clock budget. The original 100 ms receive-call
  timeout remains. Scheduling or driver blocking can exceed nominal wall time;
  this is not a real-time deadline guarantee.
- Require the first recovered packet to continue exactly from the previous
  accepted packet's end tick. Otherwise the legacy sample ring could expose
  stale/uninitialized I/Q across a timestamp gap. A gap, overlap or missing
  timestamp remains fatal; no synthetic samples are inserted.
- Log the initial wait, successful recovery or exhausted budget. Do not restart
  RF, reset the device clock, or automatically restart a failed container.

This fixes premature process exit for a transient timeout followed by contiguous
samples. It does not fix a persistent USB/FPGA failure, actual sample loss, a
transmit timeout, or unrelated RF faults. Sustained failure must remain visible.

## Validation

The native image build applies `0005-uhd-rx-timeout-retry.patch` and compiles
the actual patched receive methods with scripted input fixtures through
`compat/tests/test-uhd-rx-timeout.sh`. Test cases inject transient/permanent
timeouts and invalid/continuous timestamps without accessing SDR hardware.

After deployment the operator starts the cell through its existing preset or
custom start API. Inspect native logs for `Receive recovered after`,
`Receive timeout persisted` or `Discontinuous receive after timeout`. Save the
corresponding USB/kernel evidence if failure persists. A healthy management
container alone is not proof of sustained RF stability or handset service.
