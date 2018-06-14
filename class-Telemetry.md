This class allows users to get vehicle telemetry and state information (e.g. battery, GPS, RC connection, flight mode etc.) and set telemetry update rates.

An instance of the Core class must be created (first) in order to use the library. The instance must be destroyed after use in order to break connections and release all resources.

```
import Dronecode_SDK_Swift 
let core = Core()
core.connect()
 ```
****PROPERTIES****

* [healthObservable](#health-observable)
* [positionObservable](#position-observable)
* [homePositionObservable](#home-position-observable)
* [inAirObservable](#inair-observable)
* [armedObservable](#armed-observable)
* [attitudeQuaternionObservable](#attitude-quaternion-observable)
* [attitudeEulerObservable](#attitude-euler-observable)
* [cameraAttitudeQuaternionObservable](#cam-attitude-quaternion-observable)
* [cameraAttitudeEulerObservable](#cam-attitude-euler-observable)
* [GPSInfoObservable](#gpsinfo-observable)
* [batteryObservable](#battery-observable)
* [flightModeObservable](#flightmode-observable)
* [groundSpeedNEDObservable](#groundspeed-ned-observable)
* [rcStatusObservable](#rc-status-observable)


***
### HealthObservable <a id="health-observable"></a>

Various health flags.
This method is an Observable<Dronecode_SDK_Swift.Health>

To subscribe to healthObservable.

```
let telemetry = Telemetry(address: "localhost", port: 50051)
let health: Observable<Health> = telemetry.healthObservable
_ = health.subscribe(onNext: { health in
            print ("Next health \(health)")
}, onError: { error in
            print("Error Health")
})
```
***
### PositionObservable <a id="position-observable"></a>

This method is an Observable<Dronecode_SDK_Swift.Position>

To subscribe to positionObservable.

```
let telemetry = Telemetry(address: "localhost", port: 50051)
let position: Observable<Position> = telemetry.positionObservable
        _ = position.subscribe(onNext: { position in
          print("position lat:\(position.latitudeDeg) lng :\(position.longitudeDeg)")
        }, onError: { error in
            print("Error position")
        })
```

***
### HomePositionObservable <a id="home-position-observable"></a>

This method is an Observable<Dronecode_SDK_Swift.Position>

To subscribe to homePositionObservable.

```
let telemetry = Telemetry(address: "localhost", port: 50051)
let position: Observable<Position> = telemetry.homePositionObservable
        _ = position.subscribe(onNext: { position in
          print("home position lat:\(position.latitudeDeg) lng :\(position.longitudeDeg)")
        }, onError: { error in
            print("Error position")
        })
```

***
### InAirObservable <a id="inair-observable"></a>

This method is an Observable<Bool>

To subscribe to inAirObservable.

```
let telemetry = Telemetry(address: "localhost", port: 50051)
let inAir: Observable<Bool> = telemetry.inAirObservable
        _ = inAir.subscribe(onNext: { isInAir in
          print("Is in air: \(isInAir)")
        }, onError: { error in
            print("Error inAirObservable method")
        })
```

***
### ArmedObservable <a id="armed-observable"></a>

This method is an Observable<Bool>

To subscribe to ArmedObservable.

```
let telemetry = Telemetry(address: "localhost", port: 50051)
let isArmed: Observable<Bool> = telemetry.ArmedObservable
        _ = isArmed.subscribe(onNext: { armed in
          print("Is armed \(armed)")
        }, onError: { error in
            print("Error isArmed method")
        })
```

***
### AttitudeQuaternionObservable <a id="attitude-quaternion-observable"></a>

This method is an Observable<Dronecode_SDK_Swift.Quaternion>

To subscribe to attitudeQuaternionObservable.

```
let telemetry = Telemetry(address: "localhost", port: 50051)
let attitudeQuaternion: Observable<Bool> = telemetry.attitudeQuaternionObservable
        _ = attitudeQuaternion.subscribe(onNext: { attitude in
          print("Attitude w:\(attitude.w),x:\(attitude.x),y:\(attitude.y),z:\(attitude.z)")
        }, onError: { error in
            print("Error attitudeQuaternionObservable method")
        })
```

***
### AttitudeEulerObservable <a id="attitude-euler-observable"></a>

This method is an Observable<Dronecode_SDK_Swift.EulerAngle>

To subscribe to attitudeEulerObservable.

```
let telemetry = Telemetry(address: "localhost", port: 50051)
let attitudeEuler: Observable<Bool> = telemetry.attitudeEulerObservable
        _ = attitudeEuler.subscribe(onNext: { attitude in
            print("Attitude rollDeg:\(attitude.rollDeg),pitchDeg:\(attitude.pitchDeg),yawDeg:\(attitude.yawDeg)")
        }, onError: { error in
            print("Error attitudeEulerObservable method")
        })
```

***
### CameraAttitudeQuaternionObservable <a id="cam-attitude-quaternion-observable"></a>

This method is an Observable<Dronecode_SDK_Swift.Quaternion>

To subscribe to cameraAttitudeQuaternionObservable.

```
let telemetry = Telemetry(address: "localhost", port: 50051)
let cameraAttitudeQuaternion: Observable<Bool> = telemetry.cameraAttitudeQuaternionObservable
        _ = cameraAttitudeQuaternion.subscribe(onNext: { attitude in
          print("Attitude camera w:\(attitude.w),x:\(attitude.x),y:\(attitude.y),z:\(attitude.z)")
        }, onError: { error in
            print("Error cameraAttitudeQuaternion method")
        })
```

***
### CameraAttitudeEulerObservable <a id="cam-attitude-euler-observable"></a>

This method is an Observable<Dronecode_SDK_Swift.EulerAngle>

To subscribe to cameraAttitudeEulerObservable.

```
let telemetry = Telemetry(address: "localhost", port: 50051)
let cameraAttitudeEuler: Observable<Bool> = telemetry.cameraAttitudeEulerObservable
        _ = cameraAttitudeEuler.subscribe(onNext: { attitude in
            print("Attitude camera rollDeg:\(attitude.rollDeg),pitchDeg:\(attitude.pitchDeg),yawDeg:\(attitude.yawDeg)")
        }, onError: { error in
            print("Error cameraAttitudeEulerObservable method")
        })
```

***
### GPSInfoObservable <a id="gpsinfo-observable"></a>

This method is an Observable<Dronecode_SDK_Swift.GPSInfo>

To subscribe to GPSInfoObservable.

```
let telemetry = Telemetry(address: "localhost", port: 50051)
let gpsInfoRequest: Observable<Bool> = telemetry.GPSInfoObservable
        _ = gpsInfoRequest.subscribe(onNext: { gpsInfo in
            print("GPSInfo numSatellites:\(gpsInfo.numSatellites),fixType:\(gpsInfo.fixType)")
        }, onError: { error in
            print("Error GPSInfoObservable method")
        })
```

***
### BatteryObservable <a id="battery-observable"></a>
* [batteryObservable: RxSwift.Observable<Dronecode_SDK_Swift.Battery>

***
### FlightModeObservable <a id="flightmode-observable"></a>
* [flightModeObservable: RxSwift.Observable<Dronecode_SDK_Swift.eDroneCoreFlightMode>

***
### GroundSpeedNEDObservable <a id="groundspeed-ned-observable"></a>
* [groundSpeedNEDObservable: RxSwift.Observable<Dronecode_SDK_Swift.GroundSpeedNED>

***
### RCStatusObservable <a id="rc-status-observable"></a>
* [rcStatusObservable: RxSwift.Observable<Dronecode_SDK_Swift.RCStatus>