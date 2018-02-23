Documentation on the Java Code

# Package Structure

## com.clquebec.framework

Contains 'pure' classes and interfaces, (mostly) unladen from actual implementation details. Everything in this package should be highly reusable, as it may end up being transported somewhere else (e.g, to a shared library for a phone app).

*This is the API*

### com.clquebec.framework.controllable
A lot of classes and interfaces for various types of devices. Choose wisely!

### com.clquebec.framework.location
#### com.clquebec.framework.location.IndoorLocationProvider
An abstract location provider that does all the boring stuff, like calling onChangeListeners and the like. When you extend this, all you have to do is calll `super.changeLocation()` every time you have a new location for this to work.

When `setLocationListener()` is called, the callback provided is immediately invoked. This means one doesn't have to call `getCurrentLocation()` seperately from `setLocationListener()` and duplicate logic.

#### com.clquebec.framework.location.Place / com.clquebec.framework.location.Room
`Place` is an abstract location (e.g a building). It supports equality by UUID. It's also a `ControllableDeviceGroup`, so all of the devices in a place can be handled as a group as if they were a single device.

`Room` is an implementation of `Place` - it's currently filled with dummy content, but its implementation should be generic enough to fit in `framework`.

### com.clquebec.framework.people
Contains classes for working with People, in the multi-user sense. Every `Place` must implement a `getPeople()` method.

## com.clquebec.implementations

Contains implementations of framework items, for example lights and location providers. This is probably where a lot of the non-UI work will go, once the API in framework has settled

## com.clquebec.wearablehousecoat

The main Android Wear application.

### com.clquebec.wearablehousecoat.components

Re-usable UI components that are specific to our app. Currently there's a `Button` that has knowledge of which device it's attached to, and an `Adapter` that will automatically populate with buttons from the `ControllableDeviceGroup` (e.g a `Room`) it's been provided.

# How Do I...
## Add a device?
Implement something in `com.clquebec.wearablehousecoat.framework.controllable` - put the class you make in `com.clquebec.wearablehousecoat.implementations.controllable`.

You'll need to implement `getType()`, which basically defines which type of device you'd like your device to be recognised and displayed as - in case you implement multiple ControllableDevices (e.g, a speaker/lightbulb combo).

You'll also need to create a constructor with the signature `<init>(Context c, UUID id, JSONObject config)` to allow your device to be created by the app. If `getID()` doesn't return the ID passed in this constructor, then you are breaking a contract for this class. `config` encodes arbitrary extra data that your device expects.

## Add a location service?
Implement `com.clquebec.wearablehousecoat.framework.location.IndoorLocationProvider`. There are no methods you _need_ to implement, but you'll need to make a constructor and call `super.changeLocation()` every time you get a new location.

Once you've done that, you can import your location service and use `.setLocationChangeListener()` to start reacting to location information.
