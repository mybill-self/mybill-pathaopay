# Pathao Pay for MyBill

Pathao Pay merchant payments through the Pathao Pay API. The payment is captured and confirmed before the invoice is marked paid.

This is the official Pathao Pay payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Pathao Pay website: https://pathaopay.com
- Pathao Pay API documentation: https://pathaopay.com

## Supported currencies

BDT

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Pathao Pay** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Pathao Pay credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Application Key | text | Yes |
| Application Secret | password | Yes |

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-pathaopay/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
