The Action class enables simple actions for a drone such as arming, taking off, and landing.

****PREREQUISITES****

The remainder of this documentation assumes that you have already imported the API and started the core system as in the following example: [Include precise info about what starting the core system does]

`import Dronecode_SDK_Swift`
`let core = Core()`
`core.connect()`

****METHODS****

* arm()
* disarm()
* takeoff()
* kill()
* returnToLaunch()
* transitionToFixedWing()
* transitionToMulticopter()
* getTakeoffAltitude()
* setTakeoffAltitude()
* getMaximumSpeed()
* setMaximumSpeed()