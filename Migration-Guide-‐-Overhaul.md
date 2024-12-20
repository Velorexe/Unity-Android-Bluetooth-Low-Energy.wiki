## Introduction
Welcome to the migration guide for the BLE library.
As all packages and open-source developers, we strive to provide a good library with an API that makes sense to use. I feel like we did a decent job at that with the first version of our library, providing a full set of tools to handle basic interactions with your BLE device.

However, the queue-based concept of our first version in the end became problematic. While it had it's good sides, in the end, it made it confusing and not future proof, as having to add a new queue item every time a new interaction with BLE would be added would become confusing. Hence an overhaul was needed. The overhaul introduces a few new classes, which helps seperate logic into an object oriented manner.

## BleDevice
Instead of queueing BLE commands to the `BleManager.Instance.QueueCommand` method, all interaction that requires a BLE device, it'll go through the `BleDevice` method. Searching still goes through the `BleManager`, but it'll return newly found devices in the form of a `BleDevice`. 

```cs Example of connecting and writing via the queue-based method
// Searching
DiscoverDevices search = new DiscoverDevices(
   (name, device) => Debug.Log(name + " - " + device),
   10000);
BleManager.Instance.QueueCommand(search);

// Connecting
ConnectToDevice connect = new ConnectToDevice(
   MAC_ADDRESS,
   (_) => Debug.Log("Connected"),
   (_) => Debug.Log("Disconnected"));
BleManager.Instance.QueueCommand(connect);

// Write to characteristic
WriteToCharacteristic write = new WriteToCharacteristic(
   MAC_ADDRESS,
   SERVICE_UUID,
   CHAR_UUID);
BleManager.Instance.QueueCommand(write);
```
And compare that to the new method.

```cs Example of connecting and writing with the overhauled version
// Class decleration omitted
public void OnConnected(BleDevice device) => Debug.Log($"Connected with {device.Name}");

public void OnDisconnected(BleDevice device) => Debug.Log($"Disconnected from {device.Name}");

public void OnDeviceFound(BleDevice device) => device.Connect(OnConnected, OnDisconnected);

BleManager.Instance.SearchForDevicesWithFilter(10000, OnDeviceFound)
```