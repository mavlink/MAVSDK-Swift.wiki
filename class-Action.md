The Action class enables simple actions for a drone such as arming, taking off, and landing.

****PREREQUISITES****

The remainder of this documentation assumes that you have already imported the API and started the core system as in the following example: [Include precise info about what starting the core system does]

```
import Dronecode_SDK_Swift 
let core = Core()
core.connect()
 ```
****METHODS****

* [arm()](#arm)
* [disarm()](#disarm)
* takeoff()
* kill()
* returnToLaunch()
* transitionToFixedWing()
* transitionToMulticopter()
* getTakeoffAltitude()
* setTakeoffAltitude()
* getMaximumSpeed()
* setMaximumSpeed()


***
### Arm() <a id="arm"></a>

Arms the vehicle on the specified address and port.
This method is a Completable (an object that either emits a completion event or an error).

To subscribe to the arm() action.
 ```
 let action = Action(address: "localhost", port: 50051)
 sleep(5) // this is a hack for this prototype
 action.arm().subscribe()
 ```

Users can alternatively supply callbacks for completion and/or error events as shown:
  ```
 let action = Action(address: "localhost", port: 50051)
 let myRoutine = action.arm()
    .do(onError: { error in print("Arming failed") },
     onCompleted: { print("Arming succeeded") })
 _ = myRoutine.subscribe()
 ```

The default error is a string: "Cannot arm: actionResult.result"

***
### Disarm() <a id="disarm"></a>

Disarm the vehicle on the specified address and port.
This method is a Completable (an object that either emits a completion event or an error).

To subscribe to the disarm() action.
 ```
 let action = Action(address: "localhost", port: 50051)
 sleep(5) // this is a hack for this prototype
 action.disarm().subscribe()
 ```

Users can alternatively supply callbacks for completion and/or error events as shown:
  ```
 let action = Action(address: "localhost", port: 50051)
 let myRoutine = action.disarm()
    .do(onError: { error in print("Disarming failed") },
     onCompleted: { print("Disarming succeeded") })
 _ = myRoutine.subscribe()
 ```

The default error is a string: "Cannot disarm: actionResult.result"