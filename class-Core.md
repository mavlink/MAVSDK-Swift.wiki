The Core class is the main class of DroneCore-Swift.
It is used to discover vehicles and manage active connections.
An instance of this class must be created (first) in order to use the library. The instance must be destroyed after use in order to break connections and release all resources.

```
import Dronecode_SDK_Swift 
let core = Core()
core.connect()
 ```
****METHODS****

* [connect()](#connect)
* [createDiscoverObservable()](#create-discover-observable)
* [createTimeoutObservable()](#create-timeout-observable)
* [createRunningPluginsObservable()](#create-running-plugins-observable)


***
### Connect() <a id="connect"></a>

Connect the system.
This method is a Completable (an object that either emits a completion event or an error).

To subscribe to connect().

```
let core = Core() 
core.connect().toBlocking().materialize()
```
### DiscoverObservable() <a id="create-discover-observable"></a>

Search for devices. It returns an UUID for the device connected.
This method is an Observable<Uint64>.

To subscribe to discoverObservable().

```
let coreStatus: Observable<UInt64> = core.discoverObservable
  _ = coreStatus.subscribe(onNext: { uuid in
    print("Uuid: \(uuid)")
  }, onError: { error in
    print("Error Discover \(error)")
 })
```

### TimeoutObservable() <a id="create-timeout-observable"></a>

Listen if the system is timeout. 
This method is an Observable<Void>.

To subscribe to timeoutObservable().

```
let coreTimeout: Observable<Void> = core.timeoutObservable
  _ = coreTimeout.subscribe({Void in print("Timeout of the system")})
```

### RunningPluginsObservable() <a id="create-running-plugins-observable"></a>

Returns a list of plugins available (like Action, Telemetry, Camera, Gimbal).
This method is an Observable<Dronecode_SDK_Swift.PluginInfo>

To subscribe to runningPluginsObservable().

```
let plugins = try core.runningPluginsObservable.toBlocking().toArray()
for plugin in plugins {
    if (plugin.name == name) {
        return
    }
}
```