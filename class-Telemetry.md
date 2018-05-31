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