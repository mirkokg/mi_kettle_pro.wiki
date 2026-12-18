# Bluetooth setup

The integration talks to the kettle through Home Assistant's own **Bluetooth** integration. Anything that integration can use works here: a local adapter, or an ESPHome Bluetooth proxy.

```mermaid
flowchart LR
    K["Mi Smart Kettle Pro<br/>(on its base)"] -- "Bluetooth LE" --> A["Bluetooth adapter<br/>in the HA machine"]
    K -- "Bluetooth LE" --> P["ESPHome<br/>Bluetooth proxy"]
    P -- "Wi-Fi / Ethernet" --> HA
    A --> HA["Home Assistant<br/>Bluetooth integration"]
    HA --> I["Mi Smart Kettle Pro<br/>integration"]
    I --> E["Entities, events<br/>and dashboard card"]
```

Home Assistant picks the route with the best signal, and switches if a proxy goes offline.

## Option 1: a local adapter
- Built-in Bluetooth (for example on a Raspberry Pi) or a USB adapter supported by Home Assistant. Check the [list of supported adapters](https://www.home-assistant.io/integrations/bluetooth/#known-working-high-performance-adapters).
- It must support **Bluetooth Low Energy 4.2 or newer**.
- Set it up under **Settings > Devices & services > Bluetooth**.
- On Linux, BlueZ 5.63 or newer is recommended.

## Option 2: an ESPHome Bluetooth proxy
An ESP32 placed near the kitchen often works better than an adapter far away.

The proxy must allow **active connections**:
```yaml
esp32_ble_tracker:

bluetooth_proxy:
  active: true
```
- Each proxy has a limited number of connection slots (usually 3). The kettle keeps one slot busy the whole time it's connected.
- Ready-made proxy firmware: [esphome.github.io/bluetooth-proxies](https://esphome.github.io/bluetooth-proxies/).

## Range and placement
- Bluetooth Low Energy has limited range, and a metal kettle and kitchen appliances make it shorter.
- If the connection keeps dropping, move the adapter or proxy closer, or use a USB extension cable to move an adapter away from the computer.
- Enable the **Signal strength** entity to check the signal (it's off by default). Above about -80 dBm usually works.

## The kettle only accepts one connection
- While Home Assistant is connected, the **Xiaomi Home app can't reach the kettle**, and the other way round.
- To use the app: disable the device in Home Assistant (**Settings > Devices & services > Mi Smart Kettle Pro**, three-dot menu of the device > **Disable device**), use the app, then enable it again.

  ![Disable device](images/bluetooth-disable-device.png)
- Other integrations or scripts that connect to the kettle also block it.

## Discovery
> **New in 0.8.0 (in testing, [PR #6](https://github.com/mirkokg/mi_kettle_pro/pull/6)):** Home Assistant discovers the kettle when it hears its advert (name `MiKetv12`, or another `MiKet…` model) and shows it under **Settings > Devices & services > Discovered**. This needs an adapter or proxy within range, and the kettle on its base. See [Setup options](Setup#the-kettle-is-discovered).

## Binding without Xiaomi account
> **New in 0.8.0 (in testing, [PR #6](https://github.com/mirkokg/mi_kettle_pro/pull/6)):** Home Assistant can bind the kettle over Bluetooth and create its own token, so no Xiaomi account is needed. **The Xiaomi Home app then can't control the kettle** until it's added there again. See [Setup options](Setup#set-up-without-xiaomi-account).

## Power and connection
The kettle's electronics get power **from the base**:
- **Kettle on the base:** powered, advertising, and Home Assistant connects within a few seconds.
- **Kettle lifted:** no power, the connection drops, and all entities except events and **Connected** become unavailable. This is normal.

```mermaid
sequenceDiagram
    participant K as Kettle
    participant HA as Home Assistant
    Note over K: Placed on base, powers up
    K-->>HA: Advertises
    HA->>K: Connect
    HA->>K: Subscribe to notifications
    HA->>K: Log in with the token
    K-->>HA: Login OK
    HA->>K: Read device info and presets
    loop While on the base
        K-->>HA: Status notification (temperature, state)
    end
    Note over K: Lifted from the base
    K--xHA: Connection lost
    Note over HA: Entities unavailable,<br/>waits 5-30 s, or until<br/>the kettle advertises again
```
