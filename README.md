# tiana-toon

V2Ray subscription file, refreshed automatically every 30 minutes.

## Credit

Configs come from [Namira](https://namira.network) - "The eternal flame".
Original public source: [NamiraNet/V2Configs](https://github.com/NamiraNet/V2Configs/blob/main/results.txt).

اعتباردهی: [نامیرا](https://namira.network) - شعله‌ای که خاموش نمی‌شود.

## Subscription

Raw subscription URL (use this in V2Ray / v2rayNG, not the GitHub page link):

https://raw.githubusercontent.com/mansotatiana272-create/tiana-toon/main/subscription.txt

Scan this QR code to add it:

[![V2Ray subscription QR code](qrcode.svg)](https://raw.githubusercontent.com/mansotatiana272-create/tiana-toon/main/subscription.txt)

## How it works

`.github/workflows/update-subscription.yml` runs every 30 minutes, fetches the source file,
base64-decodes it, writes `subscription.txt`, and commits only when the configs change.
