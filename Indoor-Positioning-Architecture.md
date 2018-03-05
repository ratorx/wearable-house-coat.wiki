# Positioning Architecture

Positioning can be split into 3 sub-problems. These are all related, but can be run separately. The assumption to providing positioning is that a list of possible locations is available.

## Calibration

This involves setting up the system so it can recognise user locations. A location will have a name and a fingerprint. Assume that the names are unique in a given system. The fingerprints will depend on the actual system being used (e.g. Wi-Fi signal strengths, bluetooth beacons etc.). Calibration involves providing the system with (name, fingerprint) pairings.

### Design
Have a LocationCalibrator interface with a calibrate method and a reset method. The calibrate method adds to the existing information that the system knows and reset removes it in order to recalibrate

#### FIND
Find uses machine learning so an initial learn phase will be required for calibration. However, updates can also be perpetually sent to the server to maintain and possibly improve accuracy. learn == calibrate

#### Bluetooth
TODO

## Update
Update functionality is required for multi-user support. The idea is that each individual user device is responsible for updating it's location. Updating involves generating a (name, figerprint) pair and updating server state with this.

### Design
Have a LocationUpdater interface with an update method, which takes no arguments. The method notifies the server of the fingerprint (+ name) of a location.

#### FIND
The update method for find will involve getting the location fingerprint for the current location and sending it to the server. The server will map this to a name and store it as the current location.

#### Bluetooth
TODO

## Get
Get functionality is necessary for multiple device support. each device needs to be able to get the location of all devices in it's group.

### Design
Poll the server and have a subscriber interface. Any potential class subscribes to updates for a particular user/list of users. The server polls for all the users at once to potentially save battery and bandwidth. The subscribed object receives a location name string.

## Coupling

### FIND

* Can potentially combine the calibrator and updater interfaces into a class, as a lot of functionality is shared between them.

* The server get can potentially be avoided for the local device by allowing the provider to get the location at update time. This will increase accuracy (don't need 2 requests to the server, only 1). However, this would involve treating the current device in a special way.

