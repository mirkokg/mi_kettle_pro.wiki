# Getting the token and MAC

> **Since 0.8.0** you usually don't need this page any more. Setup can sign in to your Xiaomi account and fill in token and MAC, or bind the kettle over Bluetooth without an account. See [Setup options](Setup). The extractor below still works for **Enter token and MAC manually**.

The kettle only accepts a Bluetooth login from a client that knows its **token**. The token is created when the kettle is paired in the Xiaomi Home app, and is stored in the Xiaomi cloud.

## Get them with Xiaomi Cloud Tokens Extractor
1. Download and run [Xiaomi-cloud-tokens-extractor](https://github.com/PiotrMachowski/Xiaomi-cloud-tokens-extractor) by Piotr Machowski. Follow its own instructions.
2. Log in with the same Xiaomi account you use in the Xiaomi Home app.
3. Choose the **server region** your app uses, or let it check all regions.
4. Find the kettle in the list. Its model is `yunmi.kettle.v…`. Write down:
   - **TOKEN**: 24 hexadecimal characters, for example `0123456789abcdef01234567`.
   - **MAC**: six pairs separated by colons, for example `A4:C1:38:12:34:56`.
   - **MODEL**: check that it is `yunmi.kettle.v9`, `v10`, `v11` or `v12` (with the 0.9.0 beta also `v1`–`v3`, `v5`, `v7` or `v13`–`v16`). See [Supported models](Home#supported-models).

The values above are examples. Keep your real token private: anyone with it and Bluetooth range can control your kettle.

## Format rules
| Value | Rule |
|---|---|
| Token | Exactly 24 characters, only `0-9` and `a-f`. Upper or lower case both work. |
| MAC | **Uppercase, with colons:** `A4:C1:38:12:34:56`. |

> **Important:** enter the MAC address exactly as uppercase with colons. The setup form also accepts it without colons or in lowercase, but Home Assistant then never finds the kettle, and the integration keeps waiting for it to appear. If that happened, delete the entry and add it again.

## When the token changes
The token changes when the kettle is **removed from Xiaomi Home and paired again**, or reset. Then:
1. Get the new token with the extractor.
2. Update it in the integration's options. See [Configuration](Configuration#changing-the-token).

A replacement control board is a new device with its own MAC and token. Add it as a new entry.
