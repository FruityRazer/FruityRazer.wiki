# Adding New Devices (Synapse 2)

FruityKit's code to support Synapse 2 devices is heavilly based on two other open-source projects, [openrazer](https://github.com/openrazer/openrazer) and [osx-razer-blade](https://github.com/kprinssu/osx-razer-blade).

Mostly, what you need to do is check the files under `FruityKit/core/openrazer`, which are macOS-capable versions of the files on the `openrazer` driver, and either update them so they support the new devices or add new support altogether if it's a kind of device FruityKit doesn't already support.

Apart from that, you just need to edit `FruityKit/core/DeviceQuery.c` and add support for the new devices on the `__DQ_DEVICES` array.

If you need help, please raise an issue [here](https://github.com/FruityRazer/FruityKit/issues/new).