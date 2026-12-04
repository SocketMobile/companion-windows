# Changelog

This file tracks released versions of Companion on Windows.

## Version 4.3.54

### New

  * New UI design to match iOS and Android Companion app. The old design is still available on both GitHub and Socket Mobile's website. See **Installation** in the `README.md` and look for version `2.1.58.360`



### Improvements

  * N/A


### Bug fixes

  * N/A


## Version 2.1.58.360

### New

  * Added SM Link support

  * Added Power State event subscription to connected Bluetooth LE scanners. Event triggers when the power source changes (on battery, on AC)

  * Added Get Power State Capture property support for Bluetooth LE scanners

  * Added "SM Link" / "Magic Dock" tab in Companion. Shows upon connection

  * Added a service connection status indicator in Companion app (bottom left)



### Improvements

  * Updated Companion services lifecycles through S0, S3, and S4 sleep states
  
  * Removed legacy x86 (32-bit) Companion version



### Bug fixes

  * Fixed S370 double device removal when calling the Capture property kRemoveDevice

  * Fixed "Pair Bluetooth Device" button in Companion that was not showing Windows' Bluetooth Device Picker

  * Fixed scanner/reader firmware version encoding



## Version 2.0.44.634

### New

  * Added the kAddDevice property support to start a discovery that retrieves available devices

  * Added the possibility to connect multiple Bluetooth LE devices

  * Added kConnectDiscoveredDevice and kRemoveDevice properties support to initialize automatic connection when the device is available. For both properties, the device's Uuid is required
  
  * Added the kDisconnectDiscoveredDevice property support to disconnect a device providing its uuid



### Improvements

  * Deprecated the kStartDiscovery property support. See kAddDevice property addition

  * Deprecated kFavorite property support. Now use kConnectDiscoveredDevice and kRemoveDevice properties

  * Updated **Setup** tab for better scanner/reader connection guidance



### Bug fixes

  * N/A

