# System Architecture — Detailed Design

> Reference document for TelemetryCore as a home electrical device control node,
> with remote access over MQTT, a wireless gateway, and human supervision
> (human-in-the-loop, zero-trust).

---

## 1. Fundamental principles

The system adopts a **trust separation across three layers**. Each layer has an
exclusive role and no layer may take over the functions of another:

| Layer | Role | Device |
|---|---|---|
| **DECIDE** | Policy, authentication, approvals, audit | AI Agent / App + human operator |
| **TRANSPORT** | Physical link between the network and the control node | ESP32 (wireless gateway) |
| **EXECUTE** | Real control, validation, physical blocking | STM32G431RB |

Non-negotiable principles from which everything else derives:

1. **The microcontroller knows nothing about the internet.** The STM32
   implements no MQTT, no TLS, and no network protocol whatsoever: it only sees
   a UART with a command/response protocol. The attack surface on the field
   node is minimal.
2. **The serial link is treated as untrusted.** Every received frame is
   authenticated, validated, and rejected on any doubt. The CRC protects
   against bit corruption; the HMAC protects against unauthorized senders.
3. **Physical safety is enforced locally.** Safety limits (maximum
   temperatures, maximum duty, interlocks) are compiled into the firmware and
   cannot be exceeded by any remote command.
4. **Published state is always the real state.** Every command produces a
   confirmation read back from the hardware, never an assumed acknowledgement.

---

## 2. Overview

```mermaid
flowchart TB
    subgraph L1["INTERNET — TRUSTED ZONE"]
        A["AI Agent / Control App<br/>zero-trust policy · human-in-the-loop<br/>audit log"]
        H["Human operator<br/>ACCEPT / REJECT<br/>significant actions"]
        B["MQTT Broker<br/>TLS :8883 · certificates · per-topic ACL"]
    end

    subgraph L2["GATEWAY"]
        E["ESP32<br/>MQTT client ⇄ serial bridge<br/>no control logic"]
    end

    subgraph L3["CONTROL NODE"]
        S["STM32G431RB<br/>whitelist · HMAC · physical limits<br/>fail-safe · watchdog · FreeRTOS"]
    end

    subgraph L4["FIELD"]
        SEN["I²C sensors<br/>temperature / power"]
        REL["Relays + optocouplers<br/>230 V loads · hardware interlocks"]
    end

    A <-- "MQTT (TLS)" --> B
    H --> A
    B <-- "subscriptions / publications" --> E
    E <-- "UART 3.3 V<br/>framing + CRC + HMAC" --> S
    S <-- "I²C" --> SEN
    S -- "isolated GPIO" --> REL
```

The trust boundary line crosses the WiFi/TLS link: everything above it (broker,
agent, approvals) belongs to the domain where software complexity lives;
everything below it receives potentially hostile input and validates every
element.

---

## 3. Serial protocol STM32 ⇄ ESP32

### 3.1 Frame

The protocol is symmetric: both commands and responses use the same binary
format, with a fixed-length header.

```
┌──────┬─────────┬──────┬─────────────────┬─────────┐
│ SYNC │ SEQ     │ LEN  │ PAYLOAD         │ HMAC    │
│ 0xA5 │ uint16  │ uint8│ ≤ 64 bytes      │ 4 bytes*│
└──────┴─────────┴──────┴─────────────────┴─────────┘
```

- **SYNC** (1 byte): `0xA5`, frame synchronization.
- **SEQ** (2 bytes): anti-replay counter, continuously increasing, never
  rewound during operation. A frame with `SEQ ≤` last accepted → discarded.
- **LEN** (1 byte): payload length (0–64).
- **PAYLOAD**: command or response in structured text format (§3.2).
- **HMAC** (4 bytes): truncated HMAC-SHA256 over `SEQ + LEN + PAYLOAD`, using a
  shared key provisioned at installation time (§7). A frame without a valid
  HMAC is silently discarded and the error counter incremented.

\* Truncation to 32 bits: sufficient for a point-to-point link with replay
protection, while keeping computational cost minimal on the Cortex-M4.

### 3.2 Commands (hard-coded whitelist)

The firmware accepts **exclusively** the commands in the table below. Any
payload outside the table produces `NACK UNKNOWN_CMD`.

| Command | Request payload | Response payload | Validated range |
|---|---|---|---|
| `GET <channel>` | `GET TEMP` | `ACK TEMP <value>` | existing channel |
| `SET <out> <val>` | `SET LIVING1 ON` | `ACK LIVING1 ON` + read-back | existing output, value in range |
| `GET ALL` | `GET ALL` | `ACK ALL <full state>` | — |
| `SET LIMIT <ch> <v>` | `SET LIMIT HEATER 55` | `ACK LIMIT HEATER 55` | never beyond the compiled physical limit |
| `HB` | `HB <gateway seq>` | `HB ACK` | — |
| `VERSION` | `VERSION` | `ACK VERSION <sw> <hw>` | — |

Validation rules applied **in order**, before execution:

1. Valid HMAC — otherwise silent discard.
2. Fresh `SEQ` — otherwise discard + log.
3. Command in whitelist — otherwise `NACK`.
4. Parameters within physical range — otherwise `NACK OUT_OF_RANGE`.
5. Sufficient authority (§4) — otherwise `NACK DENIED`.

### 3.3 Heartbeat and fail-safe

- The ESP32 sends `HB` every **2 s**; the STM32 replies.
- The STM32 declares **link down** after **6 s** without valid frames (not
  heartbeats only: any valid traffic proves the link alive).
- On link down, every channel moves to its **compile-time-defined safe state**
  (`SAFE_OFF` for thermal/motor loads, `KEEP` for lights, with a hold timeout),
  and publishes the reason `LINK_LOST` on `home/state/#`.
- The link re-synchronizes by itself when valid frames return: no manual
  intervention required.

---

## 4. Authority hierarchy

Concurrent commands are resolved with an **explicit, fixed priority**,
checked by the firmware before every execution:

| Priority | Source | Example | Can be overridden by |
|---|---|---|---|
| 1 | **Physical safety** | temperature limit exceeded, interlock open | nothing — absolute veto |
| 2 | **Local manual** | physical input / panel button | priority 1 only |
| 3 | **Fail-safe** | link down → safe state | priorities 1 and 2 |
| 4 | **Remote agent** | MQTT command → UART | priorities 1, 2, 3 |

Design consequences:

- An agent command on a channel under manual override receives
  `NACK DENIED MANUAL_OVERRIDE`, and the agent reports it to the operator
  instead of retrying.
- The safety veto (priority 1) never produces a `NACK`: it produces a **forced
  event** on `home/state/#` with the `SAFETY_VETO` flag, because the operator
  must know about it regardless of who requested the action.

---

## 5. MQTT mapping

| Topic | Direction | Content |
|---|---|---|
| `home/{room}/{device}/set` | agent → gateway → STM32 | command (forwarded only after any required approval) |
| `home/{room}/{device}/state` | STM32 → gateway → agent | **real** state read from hardware |
| `home/{room}/{device}/event` | STM32 → gateway → agent | events: `SAFETY_VETO`, `LINK_LOST`, `LINK_RESTORED` |
| `home/system/link` | gateway → agent | gateway's own health (LWT) |

- The **Last Will and Testament** of the gateway on `home/system/link` declares
  the bridge offline to all subscribers.
- The **independent alarm channel** (§6) covers the case where both the gateway
  and the LWT topic are unreachable.

---

## 6. Offline detection and alarm channel

The system distinguishes three degradation levels, each with a dedicated
notification:

1. **STM32 offline** — the gateway receives no replies: it publishes
   `NODE_UNREACHABLE` on `home/system/link` and attempts serial recovery.
2. **Gateway offline** — the broker's LWT warns subscribers.
3. **Entire channel offline** (broker or network down) — the agent runs an
   *external watchdog*: if it receives no fresh state within the expected
   window, it notifies the operator on a channel outside the system
   (email/push), which does not depend on the broker itself.

None of these cases changes loads beyond the fail-safe already described: the
alarm informs, it does not act.

---

## 7. Secret lifecycle

| Secret | Lives in | Generation | Rotation |
|---|---|---|---|
| Serial link HMAC key | STM32 firmware + gateway | generated at installation, never on the network | rotated at every signed firmware update |
| Gateway client certificate | ESP32 (secure element or encrypted flash) | system internal CA | 12 months or immediate revocation on compromise |
| Broker credentials | broker (ACL) | administrator | on event |

Rules:

- No secret is ever transmitted over the serial link or on topics.
- **Revoking** a gateway certificate immediately invalidates all subscriptions
  and publications of the revoked device.
- The HMAC key is written into a dedicated STM32 flash page during
  provisioning, never readable via debug afterwards (RDP protection).

---

## 8. Firmware update (OTA for the STM32)

The STM32 receives updates **through the same gateway**, never exposing itself
to the network:

1. The firmware image is **signed** (Ed25519) by the build process; the
   verification key lives in the immutable part of the bootloader.
2. The gateway receives the file via MQTT/HTTPS and splits it into `DFU_DATA`
   frames authenticated with HMAC (same serial protocol).
3. The STM32 writes the image into **bank B** of the flash while bank A keeps
   running the active firmware (read-while-write).
4. On reboot, the bootloader verifies the signature of bank B: if valid, it is
   promoted active; if corrupt, it stays on (or falls back to) bank A.
5. Automatic rollback if the new firmware does not declare itself "healthy"
   within the first watchdog window.

> On STM32G431RB (128 KB) the two banks are 64 KB each: sufficient for the
> expected footprint (~25–45 KB). On larger variants (G474RE, 512 KB) the same
> logic scales without changes.

---

## 9. Hardware interlocks (230 V level)

Load protection never relies on firmware alone. The power panel integrates, as
part of the architecture:

- **Certified modular relays** rated for the load current, with an
  optocoupler between GPIO and coil.
- **Dedicated circuit breaker per channel** (or group): a short on one load
  does not involve the others.
- **Manual Override switch per channel**: a physical position that disconnects
  the relay from the firmware (priority 2 of §4, implemented in copper).
- **Passive interlocks**: e.g. a thermal contact in series with the heater
  relay coil — it opens the load even with the STM32 locked up.

Where possible, the firmware reads the state of these devices (feedback
inputs) and publishes it, but their action is autonomous.

---

## 10. Expected footprint on STM32G431RB

| Component | Flash | RAM |
|---|---|---|
| FreeRTOS + HAL | ~25 KB | ~6 KB |
| Network stack (none) | 0 | 0 |
| Serial protocol + HMAC + whitelist | ~5 KB | ~1 KB |
| Task pipeline and queues (already in TelemetryCore) | ~5 KB | ~3 KB |
| Dual-bank bootloader + signature verification | ~8 KB | <1 KB |
| **Estimated total** | **~43 KB / 128 KB (34%)** | **~10 KB / 32 KB (31%)** |

Remaining margin is sufficient for the planned evolution (more channels,
logging, additional sensors) without a hardware change.

---

## 11. Responsibility summary

```
AGENT (decides)        GATEWAY (transports)        STM32 (executes and blocks)
├─ zero-trust policy   ├─ MQTT ⇄ serial            ├─ command whitelist
├─ human-in-the-loop   ├─ LWT and link health      ├─ HMAC + anti-replay
├─ audit log           ├─ HMAC frames              ├─ physical limits
├─ out-of-system       ├─ retry and re-sync        ├─ fail-safe on link down
│  notifications                                   ├─ signed bootloader
└─ external watchdog   └─ no decision-making       └─ watchdog + safety veto
```

No component can do what belongs to another: this is the constraint that makes
the system verifiable piece by piece and updatable without re-opening the rest
of the design.
