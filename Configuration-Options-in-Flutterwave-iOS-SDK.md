![Flutterwave Logo](https://camo.githubusercontent.com/fee47b21d0fcc959ecb86f2d13770f6303fd19f2380d31759274e87ac1e4a7b4/68747470733a2f2f666c7574746572776176652e636f6d2f696d616765732f6c6f676f2f66756c6c2e737667) 

# Configuration Options in Flutterwave iOS SDK

## Overview

This wiki page provides an overview of the configuration options and parameters available in the Flutterwave iOS SDK. Properly configuring these options is essential for integrating the SDK successfully into your iOS application. Below is a list of key configuration options:

- [`config.paymentOptionsToExclude`](#config-paymentoptionstoexclude)
- [`config.currencyCode`](#config-currencycode)
- [`config.country`](#config-country)
- [`config.email`](#config-email)
- [`config.isStaging`](#config-isstaging)
- [`config.phoneNumber`](#config-phonenumber)
- [`config.transcationRef`](#config-transcationref)
- [`config.firstName`](#config-firstname)
- [`config.lastName`](#config-lastname)
- [`config.meta`](#config-meta)
- [`config.narration`](#config-narration)
- [`config.publicKey`](#config-publickey)
- [`config.encryptionKey`](#config-encryptionkey)
- [`config.isPreAuth`](#config-ispreauth)

## Configuration Options

### `config.paymentOptionsToExclude`

- Summary: Customize displayed payment options based on currency and preferences.
- Usage Example: `config.paymentOptionsToExclude = [.barter, .bankAccount]`
- Description: This method allows you to exclude specific payment options for a given transaction, ensuring only desired payment methods are displayed to the user.
- [More Details](#config-paymentoptionstoexclude)

### `config.currencyCode`

- Summary: Set the currency code for the transaction.
- Usage Example: `config.currencyCode = "NGN"`
- Description: Use the `currencyCode` parameter to specify the currency in which the transaction will be charged.
- [More Details](#config-currencycode)

### `config.country`

- Summary: Set the country code for the transaction.
- Usage Example: `config.country = "NG"`
- Description: Specify the country code for the transaction. It helps define the location and currency for the transaction.
- [More Details](#config-country)

### `config.email`

- Summary: Set the customer's email address.
- Usage Example: `config.email = "sample@example.com"`
- Description: Configure the customer's email address for communication and transaction notifications.
- [More Details](#config-email)

### `config.isStaging`

- Summary: Toggle between staging and live environments.
- Usage Example: `config.isStaging = true`
- Description: Use this parameter to switch between staging and live environments for testing and production purposes.
- [More Details](#config-isstaging)

### `config.phoneNumber`

- Summary: Set the customer's phone number.
- Usage Example: `config.phoneNumber = "09054682679"`
- Description: Configure the customer's phone number for transaction-related communications.
- [More Details](#config-phonenumber)

### `config.transcationRef`

- Summary: Set a unique transaction reference.
- Usage Example: `config.transcationRef = "SampleTransaction"`
- Description: Define a unique transaction reference for tracking and identification purposes.
- [More Details](#config-transcationref)

### `config.firstName`

- Summary: Set the customer's first name.
- Usage Example: `config.firstName = "John"`
- Description: Configure the customer's first name for transaction-related purposes.
- [More Details](#config-firstname)

### `config.lastName`

- Summary: Set the customer's last name.
- Usage Example: `config.lastName = "Doe"`
- Description: Configure the customer's last name for transaction-related purposes.
- [More Details](#config-lastname)

### `config.meta`

- Summary: Set meta information for the transaction.
- Usage Example: `config.meta = [["metaname": "sdk", "metavalue": "ios"]]`
- Description: Use the `meta` parameter to provide additional metadata for the transaction.
- [More Details](#config-meta)

### `config.narration`

- Summary: Set a narration for the transaction.
- Usage Example: `config.narration = "Simplifying payments for endless possibilities"`
- Description: Configure a narration or description for the transaction.
- [More Details](#config-narration)

### `config.publicKey`

- Summary: Set the public key for authentication.
- Usage Example: `config.publicKey = "FLWPUBK_TEST-1c857c8f4ff1a2715b6b7c90e7ebc458-X"`
- Description: Configure the public key for authentication and transaction processing.
- [More Details](#config-publickey)

### `config.encryptionKey`

- Summary: Set the encryption key for secure communication.
- Usage Example: `config.encryptionKey = "FLWSECK_TESTe5861929badf"`
- Description: Configure the encryption key for secure data transmission.
- [More Details](#config-encryptionkey)

### `config.isPreAuth`

- Summary: Set whether it's a preauthorized card transaction.
- Usage Example: `config.isPreAuth = false`
- Description: Configure whether the transaction is a preauthorized card transaction.
- [More Details](#config-ispreauth)

## Detailed Documentation

For detailed documentation on each configuration option and its usage, please refer to the respective sections above.

