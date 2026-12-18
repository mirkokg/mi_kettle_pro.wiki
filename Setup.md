# Setup options

> **New in 0.8.0.** Signing in with a Xiaomi account and binding over Bluetooth were tested with a test account and a simulated kettle, not yet with every real account and kettle. If something doesn't work, please [open an issue](https://github.com/mirkokg/mi_kettle_pro/issues) with the [debug log](Troubleshooting#debug-logging).

The integration logs in to the kettle with a **token**, 24 hexadecimal characters that the kettle and the Xiaomi Home app share. Setup can get that token for you in three ways, or you type it in yourself.

```mermaid
flowchart TD
    D["Kettle on its base<br/>Home Assistant discovers it"] --> M
    A["Settings > Devices & services<br/>Add integration"] --> M{"How to get the token?"}
    M -->|"Sign in with Xiaomi account"| C["Email / phone and password<br/>(captcha, email or SMS code if asked)"]
    M -->|"Sign in with a QR code"| Q["Scan the code with<br/>the Xiaomi Home app"]
    M -->|"Set up without Xiaomi account"| B["Home Assistant binds the kettle<br/>over Bluetooth, new token"]
    M -->|"Enter token and MAC manually"| T["Type token and MAC"]
    C --> P["Choose the kettle"]
    Q --> P
    P --> E["Kettle added"]
    B --> E
    T --> E
```

| Option | Needs | Xiaomi Home app keeps working? |
|---|---|---|
| [Sign in with Xiaomi account](#sign-in-with-xiaomi-account) | The Xiaomi account the kettle is paired with | Yes (but not at the same time, see below) |
| [Sign in with a QR code](#sign-in-with-a-qr-code) | The Xiaomi Home app on your phone, signed in | Yes |
| [Set up without Xiaomi account](#set-up-without-xiaomi-account) | Home Assistant Bluetooth within range of the kettle | **No**, until you add the kettle there again |
| [Enter token and MAC manually](#enter-token-and-mac-manually) | A token you already have | Yes |

Whichever you choose: the kettle accepts only one Bluetooth connection, so the Xiaomi Home app and Home Assistant can't be connected at the same time. See [Bluetooth setup](Bluetooth-setup#the-kettle-only-accepts-one-connection).

## Starting the setup

### The kettle is discovered
Put the kettle on its base. Home Assistant hears its Bluetooth advert (the kettle calls itself `MiKetv9` to `MiKetv12`, depending on the model; with the 0.9.0 beta all supported models are recognised from their product ID) and shows it under **Settings > Devices & services**, section **Discovered**. Click **Add**.

![Discovered kettle](images/setup-discovered.png)

Discovery needs Bluetooth in Home Assistant within range of the kettle: a local adapter or an ESPHome Bluetooth proxy. If the kettle isn't discovered, start the setup yourself.

### Start it yourself
**Settings > Devices & services > Add integration**, search for **Mi Smart Kettle Pro**.

### The menu
Setup asks how to get the token. When the kettle was discovered, its MAC address is shown at the top and used in the next steps.

![Setup menu](images/setup-discovered-menu.png)

## Sign in with Xiaomi account
Home Assistant signs in to the Xiaomi account, reads the list of your devices, and takes the token and MAC address of the kettle you choose. This is the same list the Xiaomi Home app uses.

1. Enter the **email, phone number or Xiaomi ID** and the **password** of the account the kettle is paired with in Xiaomi Home.

   ![Sign in](images/setup-cloud-login.png)

2. Xiaomi may ask for more before it lets you in. Setup shows the step Xiaomi asks for:
   - **Captcha**: type the characters from the picture and click **Submit**.

     ![Captcha](images/setup-cloud-captcha.png)

   - **Two-step verification (2FA)**: Xiaomi sends a 6-digit code to the email address or phone number of the account and shows where it went (masked). Enter the code and click **Submit**.

     ![Code sent by email](images/setup-cloud-code.png)

     ![Code sent by SMS](images/setup-cloud-code-sms.png)

   Xiaomi decides when to ask, usually the first time it sees a new device or location. Sometimes it asks for a captcha and then a code.

3. Choose the kettle. Only supported models are listed (`yunmi.kettle.v9` to `v12`; with the 0.9.0 beta also `v1`–`v3`, `v5`, `v7` and `v13`–`v16`; see [Supported models](Home#supported-models)). All server regions are searched, so you don't need to know your region. Each kettle shows its model and MAC address, and:
   - **in range**: Home Assistant hears it right now;
   - **already added**: it's set up in Home Assistant already.

   Keep or change the **device name**; all entity IDs are built from it. With the default name they start with `mi_kettle_pro`.

   ![Choose the kettle](images/setup-cloud-pick.png)

4. Click **Submit**. The kettle is added.

### Supported login methods
| Method | Supported |
|---|---|
| Email, phone number or Xiaomi ID with password | Yes |
| Captcha | Yes |
| Two-step verification by **email** code | Yes |
| Two-step verification by **SMS** code | Yes |
| QR code scanned with the Xiaomi Home app | Yes, see [below](#sign-in-with-a-qr-code) |
| Other verification methods (for example approval on a trusted device) | No: setup shows *unsupported verification method*. Use the QR code instead. |
| Sign in with Google, Facebook, Apple and similar | No: these accounts have no Xiaomi password. Use the QR code, or set a password for the account in the Xiaomi account settings. |
| Phone number with SMS code instead of a password | No. Use the QR code. |

Phone numbers: enter them the way you sign in to the Xiaomi Home app. If the phone number is refused, use the account's email address or Xiaomi ID (a number shown in the app under **Profile**).

What's stored: only the MAC address, the token and the device name. **The password and the Xiaomi session are not stored**; they're only kept in memory until setup finishes.

If sign-in fails, the dialog shows **Sign-in failed** and the reason above it:

![Wrong code](images/setup-cloud-wrong-code.png)

| Reason | What to do |
|---|---|
| Wrong account or password | Check both. Use the account the kettle is paired with. |
| wrong code | The code was mistyped or has expired. Type it again; if it expired, close the dialog and start again to get a new code. |
| unsupported verification method | Xiaomi asked for a check other than an email or SMS code. Use the QR code. |
| Can't reach the Xiaomi servers | Check Home Assistant's internet connection, or use another option. |
| The account only has kettles this integration can't control: … | The kettles on the account are other models, for example the 2022 Mi Smart Kettle Pro (`yunmi.kettle.v13` to `v16`). See [Supported models](Home#supported-models). |
| No Mi Smart Kettle on this account | The kettle is paired with a different account, or not paired at all. Use [Set up without Xiaomi account](#set-up-without-xiaomi-account). |
| The account has no token or MAC address for this kettle | Enter them manually. |

## Sign in with a QR code
The same as signing in with the password, but you confirm the login on your phone.

1. In the Xiaomi Home app, tap **+**, then **Scan**, and scan the code.
2. Confirm the login in the app.
3. Click **Submit** in Home Assistant. If the login isn't confirmed yet, you get a message; confirm in the app and click **Submit** again. The code is valid for 5 minutes.
4. Choose the kettle as above.

![QR code](images/setup-qr.png)

## Set up without Xiaomi account
Home Assistant pairs ("binds") the kettle itself over Bluetooth, the way the Xiaomi Home app does when you add a kettle for the first time. Both sides agree on a new token. No Xiaomi account and no internet are needed.

> **The Xiaomi Home app loses the kettle.** Binding creates a new token and the old one stops working. To use the kettle in Xiaomi Home again, add it there again, which in turn creates another token, and Home Assistant then stops working until you set it up again.

1. Put the kettle on its base and close the Xiaomi Home app.
2. Choose **Set up without Xiaomi account (Bluetooth)**.
3. If you started from **Add integration**, pick the kettle from the list of kettles Home Assistant hears, with their signal strength. A discovered kettle is already chosen.

   ![Choose a nearby kettle](images/setup-ble-pick.png)

4. Keep or change the device name and click **Submit**.

   ![Set up a discovered kettle](images/setup-ble-confirm.png)

5. Binding takes a few seconds. Home Assistant then logs in once with the new token to check it, and adds the kettle.

If binding fails, the reason and the step are shown, and **Submit** tries again. Check that the kettle is on its base, close to the adapter or proxy, and that the Xiaomi Home app isn't connected.

How it works: see [BLE protocol](BLE-protocol#binding-without-the-xiaomi-cloud).

> **Mi Smart Kettle and Viomi kettles (v1–v7, 0.9.0 beta):** these kettles have no separate binding step; they keep the first token they're given. Binding therefore only works on a kettle that was never added to Xiaomi Home or was reset. Note the token before removing such a kettle from Home Assistant (it's in `config/.storage/core.config_entries`, entry `mi_kettle_pro`, field `device_token`): to set it up again, use **Enter token and MAC manually** with that token. Binding again fails with "the kettle did not accept the token".

## Enter token and MAC manually
For a token you already have, for example from [Xiaomi-cloud-tokens-extractor](Getting-the-token-and-MAC).

- **MAC address**: any format works (`A4:C1:38:12:34:56`, `a4c138123456`, `a4-c1-38-12-34-56`); it's saved as uppercase with colons. When the kettle was discovered, it's filled in.
- **Device token**: 24 hexadecimal characters.
- **Device name**: all entity IDs are built from it.

If a value is wrong, the error is shown under the field and what you typed is kept.

![Manual entry with an error](images/setup-manual-error.png)

## After setup
The kettle appears under **Settings > Devices & services > Mi Smart Kettle Pro**. Continue with [Entities](Entities) and the [Dashboard card](Dashboard-card).
