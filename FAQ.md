# FAQ

**Can Home Assistant start boiling the water?**
No. The stock kettle firmware has no Bluetooth command to start or stop heating. Use the button on the kettle; Home Assistant shows what happens and fires [events](Events-and-automations).

**Does it need the Xiaomi cloud or internet?**
Only once, to get the token. After that everything is local over Bluetooth. Setup can also bind the kettle over Bluetooth instead, with no Xiaomi account or internet at all; see [Setup options](Setup#set-up-without-xiaomi-account).

**Do I need a Xiaomi account?**
No. Use **Set up without Xiaomi account**. Signing in with the account is still the easiest way if you want to keep using the Xiaomi Home app as well.

**Does sign-in support two-step verification?**
Yes: codes by email or SMS, and captchas. Other verification methods aren't supported; use the QR code. See [Supported login methods](Setup#supported-login-methods).

**Can I still use the Xiaomi Home app?**
Yes, but not at the same time: the kettle accepts one connection. Disable the device in Home Assistant while you use the app.

**Why does everything go unavailable when I pick up the kettle?**
The kettle's electronics are powered by the base. Off the base it has no power. Home Assistant reconnects within seconds when you put it back.

**Can I mute the beeps?**
No, the firmware has no such setting. You can use the events to send a quiet phone notification instead.

**Which kettles are supported?**
Stable release: Mi Smart Kettle Pro `yunmi.kettle.v9`, `v10`, `v11` and `v12` (tested on `v12`). The [0.9.0-beta.1 pre-release](https://github.com/mirkokg/mi_kettle_pro/releases/tag/v0.9.0-beta.1) adds the 2022 Mi Smart Kettle Pro (`v13` to `v16`) and the Mi Smart Kettle / Viomi Smart Kettle (`v1`, `v2`, `v3`, `v5`, `v7`), not yet tested on real kettles. See [Supported models](Home#supported-models) for how to tell them apart.

**Does it work with an ESPHome Bluetooth proxy?**
Yes, with `active: true`. See [Bluetooth setup](Bluetooth-setup).

**Can I connect two kettles?**
Yes, add the integration once per kettle with different device names.

**Why are temperatures limited to 40–90 °C?**
That's the range of the Xiaomi Home app. The kettle itself doesn't check the value, so the integration limits it.

**What do the heating temperature, keep warm temperature and poll interval fields in setup do?**
Nothing. They're left over from an older version and are removed in 0.8.0. See [Configuration](Configuration).

**Is my token sent anywhere?**
No. It's stored in Home Assistant and only used to compute the Bluetooth login. It's never written to the log.

**Is my Xiaomi password stored?**
No. It's only used to sign in during setup. Only MAC, token and device name are saved.

**Where is the changelog?**
[CHANGELOG.md](https://github.com/mirkokg/mi_kettle_pro/blob/main/CHANGELOG.md) and the [releases page](https://github.com/mirkokg/mi_kettle_pro/releases).
