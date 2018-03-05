**EDIT: We have gone with FIND as the main architecture.**

Requirements:
- Needs to be reliable, even when running solely on watch hardware
- Should not drain watch battery - it would probably need an 'active' and an 'inactive' mode
- Should only require extra hardware if necessary
  - Some watches don't have WiFi - a Bluetooth fallback may be necessary
  - Should work even when watch is disconnected from phone

*NB: when I say accurately in the document, I probably mean precisely. The minimum precision required is per-room, and anything above that is just showing off.*

# (Some) Possible Solutions
## WiFi Positioning
According to Wikipedia, and anecdotal knowledge, this is already commonly used in industry to do indoor location tracking with a smartphone. While not all Android Wear devices include wifi, most new models do and so this is a viable solution _which would not require the setup of additional hardware_. However, even on watches with WiFi, keeping it enabled and scanning all the time drains battery.

### How it works
- MAC addresses and physical locations for a set of wireless access points are collected. This would need to be inputted manually by someone using the system, and therefore we would have to create a UI for it.
- The watch scans for access points and collects their signal strengths. Note, it is not necessary for the user to know the passkey for the access point - meaning this can work in residential areas, for example, by inputting approximate locations for neighbour's access points.
- Using the collected signal strengths, the watch generates a 'best guess' for its position - note that RSSI signal strength is subject to a number of factors and so this can't be simply triangulated as would be expected for GPS, and would need to be calibrated over time (perhaps prompting the user "was this right?" in uncertain cases)

This will work great in demo situations, like the CL, where there are a large number of access point 'anchors' available.

Android has a good API for WiFi scanning and collecting signal strengths.

## Bluetooth LE Beacons
This works much the same as WiFi, but has some definite pros and cons:

| Pros | Cons |
|------|------|
| Since the app would not be constantly polling wifi, and instead using a protocol designed for low energy, there should be less battery drain | The user would have to purchase and set-up BLE beacons in addition to any hardware they already have |
| Since BLE beacons can be easily repositioned, it's possible to configure them to have good range over an area (e.g a house) and provide strong location accuracy. | The user would have to also provide us with the location of the beacons, just like with WiFi - so why not use WiFi? |

The Android API for bluetooth exists, but does not seem nearly as neat (mostly due to the underlying bluetooth protocol's call-response)

## Suggestions
In either system, we need a way for the user to map out the space they will be using this in, position their 'anchors' (be they bluetooth or wifi), and calibrate / train the application so that it accurately determines their location. *Therefore, discussion of how this will work should be a priority.*

Beyond this, I'd like to suggest a hybrid system, allowing the user to place _both_ WiFi and BLE beacons (drag and drop?), as they see fit. This could then be extended later to allow placement of any other devices which can detect range - such as a microphone or a depth camera.

## Things that already exist
- [FIND](https://github.com/schollz/find) is an app-server system that tries to fingerprint a specific room/location based on a short training period. We would need to set up our own server, but the implementation as it is is open source so at the very least we can learn from looking at it.
- [WiFiPS](https://github.com/ajnas/WiFiPS) is another similar system, which seems less polished but also easier to adapt to our own uses (for example, it uses PHP for the server which can be run on the SRCF for free)
- [IndoorAtlas](http://www.indooratlas.com/) works by fingerprinting magnetic fields instead of WiFi or other - but it seems to be focused on enterprise, where the location that the app is used is known in advance. It's worth looking into whether a section of the API allows users to input their own location - if not, this is not for us.


