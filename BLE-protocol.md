# BLE protocol

Technical reference for developers: how the integration talks to the kettle. Users don't need this page.

## Services and characteristics
| Service | UUID |
|---|---|
| Xiaomi login (mible) | `0000fe95-0000-1000-8000-00805f9b34fb` |
| Kettle data | `01344736-0000-1000-8000-262837236156` |

| Char. | Access | Length | Purpose |
|---|---|---|---|
| `0010` | write, notify | | Login control |
| `0019` | write, notify | | Login data |
| `AA01` | write with response | 2 | `[active preset 0–4, after-boil keep-warm]` |
| `AA02` | notify | 11 | Status |
| `AA03` | read, notify | 10 | Preset table |
| `AA04` | write with response | 10 | Preset table |
| `AA05` | write with response | 2 | `[remember after lifting, re-boil]` |
| `2A28` | read | | Software version, e.g. `4.1.0_0003` |

Full 128-bit form: `0000xxxx-0000-1000-8000-00805f9b34fb`.

> Settings writes (`AA01`, `AA04`, `AA05`) **must use write with response**. The firmware silently drops write-without-response.

## AA02: status (11 bytes)
| Byte | Field | Values |
|---|---|---|
| 0 | Status | 0 idle, 1 heating, 2 boiling, 3 keeping warm, 4 cooling down, 5 sensor fault |
| 1 | | unknown |
| 2 | Cycle complete | 0 / 1 |
| 3 | Fault | 0 none, 1 heating, 2 sensor, 4 dry boil |
| 4 | Active preset | 0–4 |
| 5 | Temperature | °C |
| 6 | After-boil keep-warm | 0 off, 1 on (the firmware stores any value) |
| 7–8 | Keep-warm elapsed | minutes, little-endian |
| 9 | Re-boil | 0 / 1 |
| 10 | Remember after lifting | 0 / 1 |

Example: `03 00 00 00 02 46 01 1e 00 00 01` = keeping warm, no fault, preset 3, 70 °C, after-boil on, 30 minutes, remember on.

## AA03 / AA04: preset table (10 bytes)
Five pairs of `[temperature °C, duration in half hours]`:

| Bytes | Preset |
|---|---|
| 0–1 | 1 |
| 2–3 | 2 |
| 4–5 | 3 |
| 6–7 | 4 |
| 8–9 | 5 |

Duration `24` = 12 h, `17` = 8.5 h, `48` = 24 h. The integration reads the whole table, changes one pair and writes it all back, so the other presets are kept. The firmware doesn't validate values: it stores the table as it is and keeps warm for duration × 30 minutes, with no 12 h limit (checked in the v9–v12 firmware). The integration limits them to 40–90 °C and 1–24 h (1–12 h before 0.10.1; the Xiaomi Home app stops at 12 h).

## Login
The kettle uses Xiaomi's standard **mible** login. Both sides prove they know the 12-byte token without sending it.

```mermaid
sequenceDiagram
    participant HA as Home Assistant
    participant K as Kettle
    HA->>K: 0010: a4, then 24000000
    alt already logged in
        K-->>HA: 0010: e2000000
    end
    HA->>K: 0019: 0000000b0100 (app random follows)
    K-->>HA: 0019: 00000101 (ready)
    HA->>K: 0019: 0100 + 16 random bytes
    K-->>HA: 0019: 00000100 (received)
    K-->>HA: 0019: 0000000d0100 (device random follows)
    HA->>K: 0019: 00000101
    K-->>HA: 0019: 0100 + 16 random bytes
    HA->>K: 0019: 00000100
    Note over HA: Derive keys with HKDF-SHA256<br/>(token, randoms, "mible-login-info")
    K-->>HA: 0019: 0000000c0200 (device signature follows)
    HA->>K: 0019: 00000101
    K-->>HA: 0019: signature in 2 frames
    Note over HA: Check the kettle's HMAC
    HA->>K: 0019: 00000100
    HA->>K: 0019: 0000000a0200 (app signature follows)
    K-->>HA: 0019: 00000101
    HA->>K: 0019: signature in 2 frames
    K-->>HA: 0019: 00000100
    K-->>HA: 0010: 21000000 (logged in)
```

Key derivation:
- `HKDF-SHA256(key = token, salt = app_random + device_random, info = "mible-login-info", length 64)`
- bytes 0–15 device key, 16–31 app key, 32–35 device IV, 36–39 app IV
- device signature = `HMAC-SHA256(device key, device_random + app_random)`
- app signature = `HMAC-SHA256(app key, app_random + device_random)`

The settings and status characteristics are not encrypted; the login only unlocks them.

## Binding without the Xiaomi cloud
Since version 0.8.0 the integration can bind ("register") the kettle like the Xiaomi Home app does, without the cloud. It's Xiaomi's *Standard Auth* registration in its older form: the v12 firmware contains the P-256 curve, the HKDF label `mible-setup-info`, and stores a 20-byte device ID in a 24-byte encrypted block. The sequence was cross-checked with Tasmota's MI32 bind key tool.

Messages use the same two characteristics as the login: commands on `0010`, data on `0019` in parcels (announce, `RDY 00000101`, frames with a 2-byte index and 18 bytes of data, `OK 00000100`).

| Step | App | Kettle |
|---|---|---|
| 1 | `a2000000` on `0010` | sends its device info parcel (type 0); bytes 4.. are its device ID, if it has one |
| 2 | `15000000` on `0010`, then its public key parcel (type 3): 64 bytes, X and Y of a new P-256 key | |
| 3 | | its public key parcel (type 3) |
| 4 | ECDH shared secret → HKDF-SHA256 (no salt, info `mible-setup-info`, 64 bytes): **token** = bytes 0–11, bind key = 12–27, A = 28–43 | same |
| 5 | device ID encrypted with AES-CCM (key A, nonce `10 11 … 1b`, AAD `devID`, 4-byte tag), sent as parcel type 0 | stores it |
| 6 | `13000000` on `0010` | `11000000` bound, `12000000` failed |

A kettle that has no device ID gets a new one (`blt.3.` and 13 random characters). After binding the integration logs in with the new token (see [Login](#login)) before it saves the entry.

The new token replaces the one the Xiaomi cloud knows, so the Xiaomi Home app can't log in to the kettle any more until it's added there again.

## Connection handling
- Notifications are enabled on `0019`, `0010`, `AA02` and `AA03` before login.
- After a lost connection the old Bluetooth client is always closed with `disconnect()`. Since bleak 3, skipping that leaves the old subscription alive, and every notification then arrives twice.
- Identical login frames within 200 ms are treated as one duplicate delivery and dropped.
- Reconnect waits 5, 10, 20, then 30 s, or until the kettle advertises again.

## Not available over Bluetooth
- Start or stop heating
- Buzzer or sound settings
- Water type or hardness
