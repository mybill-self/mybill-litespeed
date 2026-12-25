# LiteSpeed Licenses for MyBill

Sell LiteSpeed Web Server and LiteSpeed Load Balancer licenses through your LiteSpeed store reseller account. Orders, suspends, upgrades, releases and cancels licenses, paid from your store credit.

This is the official LiteSpeed Licenses server module for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

## What it does

- Create accounts
- Suspend accounts
- Unsuspend accounts
- Terminate accounts
- Change packages
- Report disk and bandwidth usage

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **LiteSpeed Licenses** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the LiteSpeed Licenses credentials below.

### Per-product settings

| Setting | Type | Required |
| --- | --- | --- |
| Product | select | Yes |
| License type | select | No |
| LiteSpeed billing period | select | No |
| Pay LiteSpeed with | select | No |
| LiteSpeed promo code | text | No |

- **License type** — Web Server only. Load Balancer licenses ignore it.
- **LiteSpeed billing period** — How LiteSpeed bills you for the license.
- **LiteSpeed promo code** — Optional code assigned to your reseller account.

## Requirements

- MyBill 1.0.61 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-litespeed/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
