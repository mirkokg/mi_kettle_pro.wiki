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
1. Put the kettle on its base. If Home Assistant has Bluetooth in range, the kettle appears under **Settings > Devices & services > Discovered**: click **Add**.

   ![Discovered kettle](images/setup-discovered.png)

   Otherwise go to **Settings > Devices & services > Add integration** and search for **Mi Smart Kettle Pro**.

   ![Search for the integration](images/setup-1-add-integration.png)

2. Choose how setup gets the kettle's token:

   ![Setup menu](images/setup-discovered-menu.png)

   - **Sign in with Xiaomi account**: the easiest if the kettle is in the Xiaomi Home app. Supports captcha and two-step verification codes.
   - **Sign in with a QR code**: scan with the Xiaomi Home app instead of typing the password.
   - **Set up without Xiaomi account (Bluetooth)**: no account needed, but the Xiaomi Home app loses the kettle.
   - **Enter token and MAC manually**: for a token you already have.

   Each option is explained step by step, with screenshots, on [Setup options](Setup).

3. Choose an area for the kettle, if you like, and click **Finish**.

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
