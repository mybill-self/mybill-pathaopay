# Pathao Pay integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `pathaopay`
- Class: `Modules\PaymentGateways\Pathaopay\PathaopayGateway`
- Installed path: `modules/payment-gateways/pathaopay/PathaopayGateway.php`

## Settings

- `api_key` (text), required — Application Key
- `secret_key` (password), required — Application Secret

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
