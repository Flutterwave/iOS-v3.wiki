![Flutterwave Logo](https://camo.githubusercontent.com/fee47b21d0fcc959ecb86f2d13770f6303fd19f2380d31759274e87ac1e4a7b4/68747470733a2f2f666c7574746572776176652e636f6d2f696d616765732f6c6f676f2f66756c6c2e737667) 

# Handling Transactions

The SDK provides a way to handle transactions using two delegates for callback methods. These delegates allow you to respond to different transaction outcomes within your application code.

## Transaction Handling Methods

```swift
// MARK: - Transaction Handling

// This method is called when a transaction is successful
func transactionSuccessful(flwRef: String?, responseData: FlutterwaveDataResponse?) {
    print("DATA Returned \(responseData?.flwRef ?? "Failed to return data")")
    // You can add additional logic here to handle a successful transaction
}

// This method is called when a transaction fails
func transactionFailed(flwRef: String?, responseData: FlutterwaveDataResponse?) {
    print("Failed to return data with FlwRef \(flwRef.orEmpty())")
    // You can add additional logic here to handle a failed transaction
}