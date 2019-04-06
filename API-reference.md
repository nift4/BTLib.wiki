Welcome to the API reference.
This page only documents API methods/classes, not internal methods/classes.

# BluetoothService
> public static class

This class does all the work to setup and manage Bluetooth connections.
## NONE_REASON_CONN_LOST
> public static int

Used with [getNoneReason()](#getNoneReason) to indicate that the connection was lost.

## NONE_REASON_NOT_STARTED
> public static int

Used with [getNoneReason()](#getNoneReason) to indicate that the Bluetooth Service never started.

## NONE_REASON_STOP
> public static int

Used with [getNoneReason()](#getNoneReason) to indicate that the Bluetooth Service was [stopped](#stop)

## NONE_REASON_CONN_FAIL
> public static int

Used with [getNoneReason()](#getNoneReason) to indicate that the Connection is failed.

## Callback
> public static interface

Used for some callback methods.
### callback
> public void callback();
## enableBluetooth
> public void enableBluetooth([Callback](#Callback) x);

Enable Bluetooth. IMPORTANT: Needs a properly configured [getDeviceSelectorResult()](#getDeviceSelectorResult)

## showDeviceSelector
> public void showDeviceSelector()

Shows the Device Selector
IMPORTANT: Needs a properly configured [getDeviceSelectorResult()](#getDeviceSelectorResult)

## getDeviceSelectorResult
> public android.bluetooth.BluetoothDevice getDeviceSelectorResult(int requestCode, int resultCode, android.content.Intent data)

Returns the selected BluetoothDevice from the dialog or returns `null` if the result wasn't from device selector.