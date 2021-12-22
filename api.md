This page contains information about interacting with the simulation through the provided api. There are two ways you can interact with the simulation:
* Through the browser
* Using [node](https://nodejs.org/en/)

## Getting the api

Currently to access the simulation through the browser, you need to run the docker image on your local machine. From there you should be able to open `hud.html` in your browser, which will establish a connection to the simulator. In future we intended to have a version of the simulation running remotely to avoid needing to run it on your local machine.

To use the api in a node-based application, you can either download the file from the browser (outline in the section above) or copy the api directly from this repository (or your local version of it).

## Overview

The api directly exposes four functions. The `init(url)` function takes a url (of the simulation) and is responsible for setting up a connection to the server and subscribing to the various topics. The function will return an object, which contains functions for interacting with the server. **Note** these function will return default values until a simulation is running, so please ensure that you have started a simulation before trying to initialise a connection with `init(url)`. The other two functions `start_sim(type)` and `stop_sim()` allow you to programatically control the simulation. The `start_sim(type)` takes a given type of simulation to start. If starting and stopping the simulation from a node program, we recommend waiting roughly 5 seconds after calling these functions to ensure that the simulation has had an adequate amount of time to start up or shutdown. The last function is `getUrls` which returns an object containing urls for the server, websocket and camera stream.

The functions provided by `init(url)` allow you to retrieve information about the current state of the simulation (via getters) and provide control over the craft at both a high and low level. High level control functions return a [promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) which can be chained together (see example below), while low level control functions return immediately. A full list of functions can be found below.

For example, we can send a message to the simulation to control the craft, making it move forward, rotate right and finally stop every 3 seconds.

In the browser:
```html
<script>
  const craft = init(<url_to_sim>);

  setInterval(() => {
    craft.moveForward(100)
      .then(() => craft.rotateClockwise(90))
      .then(() => craft.stop())
      .catch((error) => console.log("Something went wrong controlling the craft: " + error));
  }, 3000);
</script>
```
In node:
```js
const { init } = require("<path_to_api>");

const craft = init(<url_to_sim>);
setInterval(() => {
  craft.moveForward(100)
    .then(() => craft.rotateClockwise(90))
    .then(() => craft.stop())
    .catch((error) => console.log("Something went wrong controlling the craft: " + error));
}, 3000);
```

The api allows you to optionally provide a `setup` and an `act` method to the `init` function.

- The `setup` method is run once after the connection to the server is established and the ROS topics have been subscribed to.
- The `act` method is a loop that is run every second after the `startSim` function has been called. This function can be reassigned through the built-in code editor whilst the simulation is running.

## Data specification

This section outlines how data is received, stored and exposed to the user via the api. Data in the general section exist for all simulations, whereas data in specified sections **only** exist for said simulations. If you try to access this from a different type of simulation, it will be `undefined`.

**NOTE** The browser-based version of the api will not subscribe to the camera topics published by ROS. Instead the browser streams the camera data from a web server on `localhost:8080`.

### General

| Data | Description | Topic | Incoming Type | Stored Location | Stored Type |
| ---- | ----------- | ------ | ------------- | --------------- | ----------- |
| Distance | Current distance of the craft from reference point. Reference point will be the starting position of the craft in the sim or the position of the craft when the simulation is connect to if its already running. | `/wamv/sensors/gps/gps/fix` | `float` representing latitude, longitude and heading | `getPosition().r` | `float` |
| Angle | Current angle of the craft from reference point. Reference point will be the starting position of the craft in the sim or the position of the craft when the simulation is connect to if its already running. | `/wamv/sensors/gps/gps/fix` | `float` representing latitude, longitude and heading | `getPosition().theta` | `float` |
| Bearing | Current bearing of the craft, stored as radians from east, anticlockwise | `/wamv/sensors/imu/imu/data` | `float` representing a [quaternion](https://en.wikipedia.org/wiki/Quaternion) | `getVelocity().r` | `float` representing radians anticlockwise from east |
| Name | Name of the current task being run by the sim | `/vrx/task/info` | `string` | `getTaskInfo().name` | `string` |
| State | State of the current task - one of "initial", "ready", "running", "finished" | `/vrx/task/info` | `string` | `getTaskInfo().state` | `string` |
| Ready time | Sim time when task will be in "ready" state in seconds | `/vrx/task/info` | `int` | `getTaskInfo().ready_time` | `int` representing seconds |
| Running time | Sim time when task will be in "running" state in seconds | `/vrx/task/info` | `int` | `getTaskInfo().running_time` | `int` representing seconds |
| Elapsed time | Time since simulation started in seconds (sim time - start time) | `/vrx/task/info` | `int` | `getTaskInfo().elapsed_time` | `int` representing seconds |
| Remaining time | Remaining time until task times out in seconds | `/vrx/task/info` | `int` | `getTaskInfo().remaining_time` | `int` representing seconds |
| Timed out | Whether the task has timed out | `/vrx/task/info` | `boolean` | `getTaskInfo().timed_out` | `boolean` |
| Score | Current score | `/vrx/task/info` | `float` | `getTaskInfo().score` | `float` |
| Wind heading | The current heading of the wind | `/vrx/debug/wind/direction` | `float` representing a quaternion | `getWindInfo().heading` | `float` representing degrees clockwise from north |
| Wind speed | The current speed of the wind | `/vrx/debug/wind/speed` | `float` estimated to represent metres per second | `getTaskInfo().score` | `float` (in future will be knots) |

### Station-keeping
| Data | Description | Topic | Incoming Type | Stored Location | Stored Type |
| ---- | ----------- | ------ | ------------- | --------------- | ----------- |
| Goal latitude | Latitude of the goal position | `/vrx/station_keeping/goal` | `float` | `getGoalPosition().lat` | `float` |
| Goal longitude | Longitude of the goal position | `/vrx/station_keeping/goal` | `float` | `getGoalPosition().lng` | `float` |
| Goal heading | Heading of the goal position stored as radians from east, anticlockwise | `/vrx/station_keeping/goal` | `float` representing a quaternion | `getGoalPosition().heading` | `float` representing radians anticlockwise from east |


## Api specification
This section contains information on the actual methods exposed by the api. The first method, `init(url)` is the only exposed method on the api - the other methods are available through the object returned form `init(url)`. Methods in the general section exist for all simulations, whereas methods in specified sections **only** exist for said simulations. If you call these methods from a different type of simulation, they will return `undefined`.

### General
- `init(url : string) : Object` - Create and initialise a connection to the simulation, running at `url`, and subscribe to the simulation's topics. Returns an object which contains a set of functions to both query information about the simulation and control it. Functions pre-fixed with `get` return information about the simulation, functions pre-fixed with `set` (under `imm`) form the "immediate" part of the api, while the other functions form the high-level part of the api, which return promises. The returned object has the following form:
```js
{
  getPosition,
  getVelocity,
  getGoalPosition,        // <-- ONLY FOR STATION KEEPING (TASK 1)
  getGoalVelocity,        // <-- ONLY FOR STATION KEEPING (TASK 1)
  getWayfindingPositions, // <-- ONLY FOR WAYFINDING (TASK 2)
  getAnimalPositions,     // <-- ONLY FOR WILDLIFE (TASK 4)
  getBlackboxPing,        // <-- ONLY FOR GYMKHANA (TASK 5)
  getImages,
  getTaskInfo,
  getWindInfo,
  imm: {
    setLeftThrusterAngle,
    setRightThrusterAngle,
    setLateralThrusterAngle,
    setLeftThrusterPower,
    setRightThrusterPower,
    setLateralThrusterPower,
    sendPerceptionGuess,  // <-- ONLY FOR PERCEPTION (TASK 3)
    fireBallShooter       // <-- ONLY FOR SCAN, DOCK, DELIVER (TASK 6)
  },
  moveForward,
  moveBackwards,
  rotateAnticlockwise,
  rotateClockwise,
  stop,
  act,
  log
}
```
- `startSim(type : String, craft: Object) : void` - Sends a request to the server to start a given type of simulation. Currently, type can only be "station_keeping". This function also calls the act method contained in the craft object, in a loop that will run until the simulation is finished.
- `stopSim() : Promise` - Sends a request to the server to stop the currently running simulation. This function also resets the internal state of the data within the api.
- `getPosition() : Object` - Returns information (latitude, longitude and heading) about the current position of the craft in the simulation. The returned object has the following form:
```js
{ heading : float, lat : float, lng : float }
```
- `getGPSVelocity() : Object` - Returns the estimated speed in both a north (x) and west (y) direction of the craft in the simulation. The returned object has the following form:
```js
{ x : float, y : float }
```
- `getImages() : Array` - Returns an array of object containing image data from each of the cameras on the craft. Each images object has the form:
```js
{ height: int, width: int, encoding: string, step: int, data: Array }
```
- `getTaskInfo() : Object ` - Returns various pieces of information about the current task running in the simulation. The returned object has the following form:
```js
{ task : string, state : string, ready_time : int, running_time : int, elapsed_time : int, remaining_time : int, timed_out : boolean, score : float }
```
- `getWindInfo() : Object` - Returns heading and speed information about the wind in the simulation. The returned object has the following form:
```js
{ heading : float, speed : float }
```
- `imm.setLeftThrusterAngle(degrees : float) : void` - Sets the angle of the left thruster of the craft in the simulation. This function makes no guarantees about the success of the request and returns immediately.
- `imm.setRightThrusterAngle(degrees : float) : void` - Sets the angle of the right thruster of the craft in the simulation. This function makes no guarantees about the success of the request and returns immediately.
- `imm.setLateralThrusterAngle(degrees : float) : void` - Sets the angle of the lateral thruster of the craft in the simulation. This function makes no guarantees about the success of the request and returns immediately.
- `imm.setLeftThrusterPower(strength : float) : void` - Sets the power of the left thruster of the craft in the simulation. This function makes no guarantees about the success of the request and returns immediately.
- `imm.setLeftThrusterPower(strength : float) : void` - Sets the power of the left thruster of the craft in the simulation. This function makes no guarantees about the success of the request and returns immediately.
- `imm.setLeftThrusterPower(strength : float) : void` - Sets the power of the left thruster of the craft in the simulation. This function makes no guarantees about the success of the request and returns immediately.
- `moveForward(strength = 1.0 : float) : Promise` - Makes a request for the craft to move forward, setting all thrusters to the given strength value. If no strength is provided, the default value is `1.0`. The function returns a `Promise` to ensure the request either succeeds or returns an error.
- `moveBackwards(strength = 1.0 : float) : Promise` - Makes a request for the craft to move backwards, setting all thrusters to (negative) the given strength value. If no strength is provided, the default value is `1.0`. The function returns a `Promise` to ensure the request either succeeds or returns an error.
- `rotateAnticlockwise(strength = 1.0 : float) : Promise` - Makes a request for the craft to rotate left, setting all thrusters to the given strength value. If no strength is provided, the default value is `1.0`. The function returns a `Promise` to ensure the request either succeeds or returns an error.
- `rotateClockwise(strength = 1.0 : float) : Promise` - Makes a request for the craft to rotate right, setting all thrusters to the given strength value. If no strength is provided, the default value is `1.0`. The function returns a `Promise` to ensure the request either succeeds or returns an error.
- `stop() : Promise` - Makes a request for the craft to stop, setting all thruster powers to 0 and resetting all thruster angles to 0. The function returns a `Promise` to ensure the request either succeeds or returns an error.

### Station-keeping
- `getGoalPosition() : Object` - Returns information (latitude, longitude and heading) about the current position of the goal in the simulation. The returned object has the following form:
```js
{ lat : float, lng : float, heading : float }
```