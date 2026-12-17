# FAQ

**Can Home Assistant start boiling the water?**
No. The stock kettle firmware has no Bluetooth command to start or stop heating. Use the button on the kettle; Home Assistant shows what happens and fires [events](Events-and-automations).

**Does it need the Xiaomi cloud or internet?**
Only once, to get the token. After that everything is local over Bluetooth.

**Can I still use the Xiaomi Home app?**
Yes, but not at the same time: the kettle accepts one connection. Disable the device in Home Assistant while you use the app.

**Why does everything go unavailable when I pick up the kettle?**
The control board in the handle is powered by the base. Off the base it has no power. Home Assistant reconnects within seconds when you put it back.

**Can I mute the beeps?**
No, the firmware has no such setting. You can use the events to send a quiet phone notification instead.

**Which kettles are supported?**
Mi Smart Kettle Pro, models `yunmi.kettle.v9` to `v16`. Tested on `v12`. The model is shown by the token extractor.

**Does it work with an ESPHome Bluetooth proxy?**
Yes, with `active: true`. See [Bluetooth setup](Bluetooth-setup).

**Can I connect two kettles?**
Yes, add the integration once per kettle with different device names.

**Why are temperatures limited to 40–90 °C?**
That's the range of the Xiaomi Home app. The kettle itself doesn't check the value, so the integration limits it.

**What do the heating temperature, keep warm temperature and poll interval fields in setup do?**
Nothing. They're left over from an older version. See [Configuration](Configuration).

**Is my token sent anywhere?**
No. It's stored in Home Assistant and only used to compute the Bluetooth login. It's never written to the log.

**Where is the changelog?**
[CHANGELOG.md](https://github.com/mirkokg/mi_kettle_pro/blob/main/CHANGELOG.md) and the [releases page](https://github.com/mirkokg/mi_kettle_pro/releases).
