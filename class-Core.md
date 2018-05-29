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

Connect the system

### CreateDiscoverObservable() <a id="create-discover-observable"></a>

Search for all devices

### createTimeoutObservable() <a id="create-timeout-observable"></a>

...

### createRunningPluginsObservable() <a id="create-running-plugins-observable"></a>

...