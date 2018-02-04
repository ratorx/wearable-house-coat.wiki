Documentation on the Java Code

# Package Structure

## com.clquebec.framework

Contains 'pure' classes and interfaces, (mostly) unladen from actual implementation details. Everything in this package should be highly reusable, as it may end up being transported somewhere else (e.g, to a shared library for a phone app).

*This is the API*

## com.clquebec.implementations

Contains implementations of framework items, for example lights and location providers. This is probably where a lot of the non-UI work will go, once the API in framework has settled

## com.clquebec.wearablehousecoat

The main Android Wear application.

### com.clquebec.wearablehousecoat.components

Re-usable UI components that are specific to our app. Currently there's a Button that has knowledge of which device it's attached to, but custom `GridLayout`s (or `RecyclerView`s) that can take Rooms / collections of devices is advisable and should be put here.