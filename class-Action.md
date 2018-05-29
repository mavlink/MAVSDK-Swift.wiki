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
* [takeoff()](#takeoff)
* [land()](#land)
* [kill()](#kill)
* [returnToLaunch()](#return-to-launch)
* [transitionToFixedWing()](#transition-to-fixed-wing)
* [transitionToMulticopter()](#transition-to-multicopter)
* [getTakeoffAltitude()](#get-takeoff-altitude)
* [setTakeoffAltitude()](#set-takeoff-altitude)
* [getMaximumSpeed()](#get-maximum-speed)
* [setMaximumSpeed()](#set-maximum-speed)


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

***
### Takeoff() <a id="takeoff"></a>

Takeoff the vehicle on the specified address and port.
This method is a Completable (an object that either emits a completion event or an error).

To subscribe to the takeoff() action.
 ```
 let action = Action(address: "localhost", port: 50051)
 sleep(5) // this is a hack for this prototype
 action.disarm().subscribe()
 ```

Users can alternatively supply callbacks for completion and/or error events as shown:
  ```
 let action = Action(address: "localhost", port: 50051)
 let myRoutine = action.takeoff()
    .do(onError: { error in print("Takeoff failed") },
     onCompleted: { print("Takeoff succeeded") })
 _ = myRoutine.subscribe()
 ```

The default error is a string: "Cannot takeoff: actionResult.result"

***
### Land() <a id="land"></a>

Land the vehicle on the specified address and port.
This method is a Completable (an object that either emits a completion event or an error).

To subscribe to the land() action.
 ```
 let action = Action(address: "localhost", port: 50051)
 sleep(5) // this is a hack for this prototype
 action.land().subscribe()
 ```

Users can alternatively supply callbacks for completion and/or error events as shown:
  ```
 let action = Action(address: "localhost", port: 50051)
 let myRoutine = action.land()
    .do(onError: { error in print("Land failed") },
     onCompleted: { print("Land succeeded") })
 _ = myRoutine.subscribe()
 ```

The default error is a string: "Cannot land: actionResult.result"

***
### Kill() <a id="kill"></a>

Kill the vehicle on the specified address and port.
This method is a Completable (an object that either emits a completion event or an error).

To subscribe to the kill() action.
 ```
 let action = Action(address: "localhost", port: 50051)
 sleep(5) // this is a hack for this prototype
 action.kill().subscribe()
 ```

Users can alternatively supply callbacks for completion and/or error events as shown:
  ```
 let action = Action(address: "localhost", port: 50051)
 let myRoutine = action.kill()
    .do(onError: { error in print("Kill failed") },
     onCompleted: { print("Kill succeeded") })
 _ = myRoutine.subscribe()
 ```

The default error is a string: "Cannot kill: actionResult.result"

***
### ReturnToLaunch() <a id="return-to-launch"></a>

ReturnToLaunch the vehicle on the specified address and port.
This method is a Completable (an object that either emits a completion event or an error).

To subscribe to the returnToLaunch() action.
 ```
 let action = Action(address: "localhost", port: 50051)
 sleep(5) // this is a hack for this prototype
 action.returnToLaunch().subscribe()
 ```

Users can alternatively supply callbacks for completion and/or error events as shown:
  ```
 let action = Action(address: "localhost", port: 50051)
 let myRoutine = action.returnToLaunch()
    .do(onError: { error in print("Return to launch failed") },
     onCompleted: { print("Return to launch succeeded") })
 _ = myRoutine.subscribe()
 ```

The default error is a string: "Cannot return to launch: actionResult.result"

***
### TransitionToFixedWing() <a id="transition-to-fixed-wing"></a>

TransitionToFixedWing the vehicle on the specified address and port.
This method is a Completable (an object that either emits a completion event or an error).

To subscribe to the transitionToFixedWing() action.
 ```
 let action = Action(address: "localhost", port: 50051)
 sleep(5) // this is a hack for this prototype
 action.transitionToFixedWing().subscribe()
 ```

Users can alternatively supply callbacks for completion and/or error events as shown:
  ```
 let action = Action(address: "localhost", port: 50051)
 let myRoutine = action.transitionToFixedWing()
    .do(onError: { error in print("TransitionToFixedWing failed") },
     onCompleted: { print("TransitionToFixedWing succeeded") })
 _ = myRoutine.subscribe()
 ```

The default error is a string: "Cannot TransitionToFixedWing: actionResult.result"

***
### TransitionToMulticopter() <a id="transition-to-multicopter"></a>

TransitionToMulticopter the vehicle on the specified address and port.
This method is a Completable (an object that either emits a completion event or an error).

To subscribe to the transitionToMulticopter() action.
 ```
 let action = Action(address: "localhost", port: 50051)
 sleep(5) // this is a hack for this prototype
 action.transitionToMulticopter().subscribe()
 ```

Users can alternatively supply callbacks for completion and/or error events as shown:
  ```
 let action = Action(address: "localhost", port: 50051)
 let myRoutine = action.transitionToMulticopter()
    .do(onError: { error in print("TransitionToMulticopter failed") },
     onCompleted: { print("TransitionToMulticopter succeeded") })
 _ = myRoutine.subscribe()
 ```

The default error is a string: "Cannot TransitionToMulticopter: actionResult.result"

***
### GetTakeoffAltitude() <a id="get-takeoff-altitude"></a>

GetTakeoffAltitude the vehicle on the specified address and port.
This method is a Single (an object that either emits exactly one element or an error).

`returned value: getTakeoffAltitudeResponse.altitudeM`

To subscribe to the getTakeoffAltitude() action.
 ```
 let action = Action(address: "localhost", port: 50051)
 sleep(5) // this is a hack for this prototype
 action.getTakeoffAltitude().subscribe()
 ```

Users can alternatively supply callbacks for completion and/or error events as shown:
  ```
 let action = Action(address: "localhost", port: 50051)
 let myRoutine = action.getTakeoffAltitude()
    .do(onError: { error in print("GetTakeoffAltitude failed") },
     onCompleted: { print("GetTakeoffAltitude succeeded") })
 _ = myRoutine.subscribe()
 ```

The default error is a string: "Cannot GetTakeoffAltitude: actionResult.result"

***
### SetTakeoffAltitude() <a id="set-takeoff-altitude"></a>

SetTakeoffAltitude the vehicle on the specified address and port.
This method is a Completable (an object that either emits a completion event or an error).

`param altitude: Float`

To subscribe to the setTakeoffAltitude() action.
 ```
 let action = Action(address: "localhost", port: 50051)
 sleep(5) // this is a hack for this prototype
 action.setTakeoffAltitude(20.0).subscribe()
 ```

Users can alternatively supply callbacks for completion and/or error events as shown:
  ```
 let action = Action(address: "localhost", port: 50051)
 let myRoutine = action.setTakeoffAltitude(20.0)
    .do(onError: { error in print("SetTakeoffAltitude failed") },
     onCompleted: { print("SetTakeoffAltitude succeeded") })
 _ = myRoutine.subscribe()
 ```

The default error is a string: "Cannot SetTakeoffAltitude: actionResult.result"

***
### GetMaximumSpeed() <a id="get-maximum-speed"></a>

GetMaximumSpeed the vehicle on the specified address and port.
This method is a Single (an object that either emits exactly one element or an error).

`returned value: getMaximumSpeedResponse.speedMS`

To subscribe to the getMaximumSpeed() action.
 ```
 let action = Action(address: "localhost", port: 50051)
 sleep(5) // this is a hack for this prototype
 action.getMaximumSpeed().subscribe()
 ```

Users can alternatively supply callbacks for completion and/or error events as shown:
  ```
 let action = Action(address: "localhost", port: 50051)
 let myRoutine = action.getMaximumSpeed()
    .do(onError: { error in print("GetMaximumSpeed failed") },
     onCompleted: { print("GetMaximumSpeed succeeded") })
 _ = myRoutine.subscribe()
 ```

The default error is a string: "Cannot GetMaximumSpeed: actionResult.result"

***
### SetMaximumSpeed() <a id="set-maximum-speed"></a>

SetMaximumSpeed the vehicle on the specified address and port.
This method is a Completable (an object that either emits a completion event or an error).

`param speed: Float`

To subscribe to the setMaximumSpeed() action.
 ```
 let action = Action(address: "localhost", port: 50051)
 sleep(5) // this is a hack for this prototype
 action.setMaximumSpeed(20.0).subscribe()
 ```

Users can alternatively supply callbacks for completion and/or error events as shown:
  ```
 let action = Action(address: "localhost", port: 50051)
 let myRoutine = action.setMaximumSpeed(20.0)
    .do(onError: { error in print("SetMaximumSpeed failed") },
     onCompleted: { print("SetMaximumSpeed succeeded") })
 _ = myRoutine.subscribe()
 ```

The default error is a string: "Cannot SetMaximumSpeed: actionResult.result"