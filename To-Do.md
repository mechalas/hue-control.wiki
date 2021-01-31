There's a bunch of stuff that needs to be refactored or outright redesigned. Most of it comes from issues that arise during active development, but others are due to philosophical change on how the app should work, or outright bad or wrong decisions earlier in development.

# Things that need to be fixed

## Inconsistent function interfaces

This mostly plagues the HueColor and HueColorPoint child objects, and the color mode conversion functions. Some take arguments as a tuple, some take an argument list, and some try to take either. Really, the API just needs to pick one method and stick to it. This will simplify the code.

## Bridge handling

The API and huemgr were designed with multiple bridges in mind, but neither implementation is currently presenting multiple bridges in a seamless fashion. At the API level, rather than make the user application track each bridge, there should be a parent object (e.g. HueSystem) that stores multiple bridges and caches lights, sensors, etc. and presents those to the application layer. The application can then operate on the objects directly, and the underlying code would know which bridge to call to get it done.

## HueLight objects

Currently, every light device is a generic HueLight object, and the object keeps track of its own capabilities. HueLight is also responsible for parsing the incoming JSON structure or data dictionary. Instead of doing it like this, each light class should have its own object that inherits from HueLight. e.g.,

* HueOnOffLight (e.g. Hue Outlet)
* HueDimmableLight (e.g. Hue White Light)
* HueColorTemperatureLight (e.g. Hue White with Ambiance)
* HueColorLight (e.g. Hue White and Color Ambiance)

HueLight should have a static method to parse the incoming JSON (or dictionary), and create and return the appropriate child object.

# Future work

## Go by name, not just ID

huemgr currently operates on object ID's, but names would be better, and would more seamlessly allow for cross-bridge operations. If the same name existed on multiple bridges, it should raise an exception. In such a case, the user would need to supply the destination bridge.

## Object attributes

Use `__setattr__` to intercept attempts to change an object's attributes. Read-only ones should be rejected. Read/write ones should translate to API calls to actually modify the object on the bridge.

## Lightbulb replacement

It is not uncommon to want to replace a bulb, either because it fails or because you wish to upgrade an old bulb to one with additional capabilities. Currently, that is a heavily-manual task. It could be automated in huemgr by:

1. Get the serial number for the new bulb
1. Identify the ID of the old bulb
1. Query the bridge for the old light's memberships (in groups, scenes, sensors, schedules, and so on)
1. Find the new bulb by serial number and add it to the bridge
1. Apply the old bulb's assignments to the new bulb
1. Delete the old bulb from the bridge

## Luminaire Support

Right now there is no support for multi-light objects (Luminaires). A HueLuminaire object is probably needed, with each object holding one or more HueLight objects.

Because I don't own any of these devices, I am unable to experiment with them.