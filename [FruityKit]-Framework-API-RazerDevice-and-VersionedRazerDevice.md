# Device

Protocol that both `RazerDevice` and `VersionedRazerDevice` conform to.

Allows you to query the device for its name and type.

# RazerDevice

Same as `Device`, but includes a Driver, which can be unwrapped to a [Synapse2Handle](https://github.com/FruityRazer/FruityRazer/wiki/%5BFruityKit%5D-Framework-API-SynapseHandle) or [Synapse3Handle](https://github.com/FruityRazer/FruityRazer/wiki/%5BFruityKit%5D-Framework-API-SynapseHandle) instance.

# VersionedRazerDevice

Same as `RazerDevice`, but instead of including a Driver, is an enum that allows you to unwrap the device into one or two `RazerDevice` instances, depending on if the device supports Synapse 2, Synapse 3 or both.

