# Installation

## Before you start
1. The kettle works in the **Xiaomi Home** app.
2. You have the kettle's **token** and **MAC address**. See [Getting the token and MAC](Getting-the-token-and-MAC).
3. Home Assistant has working Bluetooth near the kettle. See [Bluetooth setup](Bluetooth-setup).

## Option 1: HACS (recommended)
1. Click the button to open the repository in HACS:

   [![Open in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=mirkokg&repository=mi_kettle_pro&category=integration)

   Or in HACS, open the three-dot menu, choose **Custom repositories**, and add `https://github.com/mirkokg/mi_kettle_pro` with type **Integration**.
2. Search for **Mi Smart Kettle Pro** and click **Download**.
3. **Restart Home Assistant.**

## Option 2: Install script
On the machine that holds your Home Assistant configuration:
```bash
cd /tmp
git clone https://github.com/mirkokg/mi_kettle_pro.git
cd mi_kettle_pro
./install.sh /path/to/your/config
```
The path must be the folder that contains `configuration.yaml`. The script replaces any old copy (moving it to `/tmp/mi_kettle_pro`). Restart Home Assistant afterwards.

## Option 3: Manual copy
1. Download the latest release from the [releases page](https://github.com/mirkokg/mi_kettle_pro/releases).
2. Copy the folder `custom_components/mi_kettle_pro` into `<config>/custom_components/`, so that you end up with `<config>/custom_components/mi_kettle_pro/manifest.json`.
3. Restart Home Assistant.

## Add the kettle
> **New in 0.8.0 (in testing, [PR #6](https://github.com/mirkokg/mi_kettle_pro/pull/6)):** setup can get the token from your Xiaomi account, create one over Bluetooth, and discovers the kettle by itself. See [Setup options](Setup). The steps below are for 0.7.0.

1. Go to **Settings > Devices & services > Add integration** and search for **Mi Smart Kettle Pro**.

   ![Search for the integration](images/setup-1-add-integration.png)

2. The setup form opens. See [Configuration](Configuration) for each field.

   ![Empty setup form](images/setup-2-form-empty.png)

3. Enter the MAC address (uppercase, with colons) and the token, keep or change the device name, and click **Next**.

   ![Filled-in setup form](images/setup-4-form-filled.png)

   If a value is wrong, the form shows an error. **The form is then cleared**, so enter the MAC and token again.

   ![Token format error](images/setup-3-token-error.png)

4. Choose an area for the kettle, if you like, and click **Finish**.

   ![Device created](images/setup-5-created.png)

The integration starts connecting in the background. Put the kettle on its base: it only has power, and Bluetooth, while it sits on the base. After a few seconds the entities should show values.

The kettle now appears under **Settings > Devices & services > Mi Smart Kettle Pro**, with one device and its entities:

![Device page](images/device-page.png)

The dashboard card is installed along with the integration. See [Dashboard card](Dashboard-card).

## Update
- **HACS:** open HACS, update **Mi Smart Kettle Pro**, then restart Home Assistant.
- **Script or manual:** repeat the install, then restart.

After an update, hard-refresh the browser (Ctrl+Shift+R, or Cmd+Shift+R on Mac) if the card still looks old.

## Remove
1. **Settings > Devices & services > Mi Smart Kettle Pro**, open the three-dot menu of the entry (**Kettle #1**) and choose **Delete**. This also disconnects from the kettle.
2. In HACS, remove the integration, or delete `<config>/custom_components/mi_kettle_pro`.
3. Restart Home Assistant.
