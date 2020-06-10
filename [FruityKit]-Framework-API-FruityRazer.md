# FruityRazer

FruityKit's main, public functions are located in [FruityRazer.swift](https://github.com/FruityRazer/FruityKit/blob/master/FruityKit/FruityRazer.swift).

 * `.devices` / `.connectedDevices` ➜ [[RazerDevice](https://github.com/FruityRazer/FruityRazer/wiki/%5BFruityKit%5D-Framework-API-RazerDevice-and-VersionedRazerDevice)]

Returns a list of devices, either all devices supported by FruityRazer or only the devices currently connected to the system. Returns an array of [RazerDevice](https://github.com/FruityRazer/FruityRazer/wiki/%5BFruityKit%5D-Framework-API-RazerDevice-and-VersionedRazerDevice) instances. Multiple devices may be returned for a single hardware device, in the event the hardware device is supported by both Synapse 2 and Synapse 3.

 * `.groupedDevices` / `.groupedConnectedDevices` ➜ [[VersionedRazerDevice](https://github.com/FruityRazer/FruityRazer/wiki/%5BFruityKit%5D-Framework-API-RazerDevice-and-VersionedRazerDevice)]

Just like the previous function, returns a list of devices, either all devices supported by FruityRazer or only the devices currently connected to the system. Unlike  the previous function, returns an array of [VersionedRazerDevice](https://github.com/FruityRazer/FruityRazer/wiki/%5BFruityKit%5D-Framework-API-RazerDevice-and-VersionedRazerDevice) instances. Only a single instance is returned for a single hardware device, even if it is supported by both Synapse 2 and Synapse 3.