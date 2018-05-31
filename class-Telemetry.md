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

 [homePositionObservable: RxSwift.Observable<Dronecode_SDK_Swift.Position>

***
### InAirObservable <a id="inair-observable"></a>
* [inAirObservable: RxSwift.Observable<Bool>

***
### ArmedObservable <a id="armed-observable"></a>
* [armedObservable: RxSwift.Observable<Bool>

***
### AttitudeQuaternionObservable <a id="attitude-quaternion-observable"></a>
* [attitudeQuaternionObservable: RxSwift.Observable<Dronecode_SDK_Swift.Quaternion>

***
### AttitudeEulerObservable <a id="attitude-euler-observable"></a>
* [attitudeEulerObservable: RxSwift.Observable<Dronecode_SDK_Swift.EulerAngle>

***
### CameraAttitudeQuaternionObservable <a id="cam-attitude-quaternion-observable"></a>
* [cameraAttitudeQuaternionObservable: RxSwift.Observable<Dronecode_SDK_Swift.Quaternion>

***
### CameraAttitudeEulerObservable <a id="cam-attitude-euler-observable"></a>
* [cameraAttitudeEulerObservable: RxSwift.Observable<Dronecode_SDK_Swift.EulerAngle>

***
### GPSInfoObservable <a id="gpsinfo-observable"></a>
* [GPSInfoObservable: RxSwift.Observable<Dronecode_SDK_Swift.GPSInfo>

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