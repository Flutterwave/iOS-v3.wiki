![Flutterwave Logo](https://camo.githubusercontent.com/fee47b21d0fcc959ecb86f2d13770f6303fd19f2380d31759274e87ac1e4a7b4/68747470733a2f2f666c7574746572776176652e636f6d2f696d616765732f6c6f676f2f66756c6c2e737667) 



# Getting Started with the Flutterwave iOS SDK



## Prerequisites

Before you start using the Flutterwave iOS SDK, ensure you have the following prerequisites in place:

- iOS version 11.0 or later
- Swift version 5.3 or later
- Dependency management using CocoaPods or Carthage

## Installation

### Using CocoaPods

1. Add the following line to your `Podfile`:
   ```shell
   pod 'FlutterwaveSDK'
   ```
2. Run the following command in your terminal:
```
pod install
```
### Using Carthage
1. Add the following line to your Cartfile:
   ```
    github "Flutterwave/iOS-v3"
    ````
2. Run the following command in your terminal:
   ```
    carthage update
    ```
### Initialization
Before you can start using the SDK, you need to initialize it with your API keys. Here's how you can do it in your Swift code:
```swift
import FlutterwaveSDK

let config = FlutterwaveConfig()
config.publicKey = "[YOUR_PUBLIC_KEY]"
config.encryptionKey = "[YOUR_ENCRYPTION_KEY]"
```
You can access your public key and encryption key on the Flutterwave Dashboard [here](https://app.flutterwave.com/login).

### Further Documentation
If you require more detailed instructions or information, please refer to the relevant sections in our [comprehensive documentation](https://developer.flutterwave.com/docs/quickstart).

### Examples
The SDK also includes an 'Examples' folder that you can explore to help you get up to speed.    