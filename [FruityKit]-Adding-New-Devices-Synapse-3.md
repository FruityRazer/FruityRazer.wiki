# Adding New Devices (Synapse 3)

To add support for a new Synapse 3 device, you'll need to investigate how Synapse 3 connects with your device and replicate those USB messages.

A great tutorial on how to do setup your environment and doing just that is located [here](https://github.com/openrazer/openrazer/wiki/Reverse-Engineering-USB-Protocol).

After you have an idea on which messages to send, it's time to integrate those into FruityKit!

A good starting point is `FruityKit/Core/RazerSoftwareChroma.c` and the implementations for the Base Station Chroma / Huntsman Elite.

After you have all your C code done, create a `Synapse3Handle` under `FruityKit/Synapse/Specialized`. Again, the implementations for the Base Station Chroma and Huntsman Elite are a good starting point.

After all is done, make sure to write some tests under `FruityKitTests/Synapse3Tests.swift` and check that everything works!

If you need help, please raise an issue [here](https://github.com/FruityRazer/FruityKit/issues/new).