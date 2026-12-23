# FAQ

Frequently asked questions about the AuraLinc dashboard and EcoCONNECT.
For anything not covered here, contact your sales representative or ask in the [Community plaza](/en/community/).

## Account and login

### How do I create an account?

AuraLinc accounts are issued by the operator. You cannot sign up from the dashboard. Please contact your sales representative.

### I want to change my password

After logging in, go to **Profile (プロフィール)** → **Change password (パスワード変更)**.

### I forgot my password

Contact your sales representative. The operator will reset your password.

### Where can I check my subscription period?

Your subscription end date is shown on **Profile (プロフィール)**.

## Registering devices

### "DevEUIは16桁の英数字で入力してください。" is shown

This means "Enter the DevEUI as 16 alphanumeric characters." A DevEUI is 16 characters (0–9, A–F). Check for spaces, hyphens, or extra characters.

### "このDevEUIは他の利用者に登録済みです。" is shown

This means "This DevEUI is already registered to another user." The device is already registered to a different account. Check for typos; if the problem persists, contact your sales representative.

### I want to register many devices at once

Use **Import from file (ファイルから一括入力)** on the area screen to load a CSV file in the `名前,DevEUI` (name, DevEUI) format. See [Using the dashboard](./dashboard#bulk-import) for details.

## No data arriving

### My device shows as "Offline (オフライン)"

Check the following.

- The power switch is on and the batteries are not drained
- The device is within range of a gateway (inside metal boxes, underground, or deep inside buildings, radio reception is poor)
- You waited 2–3 minutes after first powering on (joining the network takes time the first time)

### How often is data updated?

By default, EcoCONNECT sends data every 2 hours. The dashboard display refreshes at the interval set in **Settings (設定) → Auto refresh (データの自動更新)**.

### Only some values are missing

Values from a sensor that failed to read are not sent. Check that the sensor board cable is connected.
Also, the current EcoCONNECT cannot send temperatures below 0 °C, so temperature is not shown when it is below freezing.

## Batteries

### How long do the batteries last?

It depends on the installation environment and radio conditions. Prepare replacements when the dashboard battery status shows **Caution (注意)**, and replace them soon when it shows **Low (低下)**.

### Which batteries can I use?

Use 3 AA alkaline batteries. Replace all 3 with new batteries of the same type.

## Display and settings

### Soil moisture and EC are not shown

Turn on **Settings (設定) → Advanced settings (アドバンス設定) → Soil sensor (土壌センサー)**. Values appear for areas where a soil sensor (optional) is installed.

### "My plants" and "Reports" are missing from the menu

The display mode is set to Explore (探索). Switch to Plant growth (植物育成) in **Settings (設定) → Basic settings (基本設定) → Display mode (表示モード)**.

### There is no icon for the plant I grow

Register a custom type in **My plants (マイ植物)** and pick a similar icon. New icon submissions are also welcome ([Create plant icons](./plant-icons)).

## Modifying EcoCONNECT

### Can I still use a modified EcoCONNECT with AuraLinc?

If you change the control code or firmware, AuraLinc may no longer display the data correctly. Be especially careful when changing the payload format or transmission interval.
To use a modified device in your own environment, see [Maker's Space](../hack/).

### Where are the circuits and design files?

See the [Repo map](../repo-map) and [Technical information](../tech/). The main board and STEAM sensor board are open hardware (the soil sensor is not public).
