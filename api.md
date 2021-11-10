This page contains information about interacting with the simulation through the provided api. There are two ways you can interact with the simulation:
* Through the browser
* Using [node](https://nodejs.org/en/)

## Getting the api
Currently to access the simulation through the browser, you need to run the docker image on your local machine. From there you should be able to open `hud.html` in your browser, which will establish a connection to the simulator. In future we intended to have a version of the simulation running remotely to avoid needing to run it on your local machine.

To use the api in a node-based application, you can either download the file from the browser (outline in the section above) or copy the api directly from this repository (or your local version of it).

## Overview
The api exposes a single function called `init(url)`. This function takes a url (of the simulation) and is responsible for setting up a connection to the server and subscribing to the various topics. The function will return an object, which contains functions for interacting with the server. 

These functions allow you to retrieve information about the current state of the simulation (via getters) and provide control over the craft at both a high and low level. High level control functions return a [promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) which can be chained together (see example below), while low level control functions return immediately. A full list of functions can be found below.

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

## Data specification
| Data | Description | Topic | Incoming Type | Stored Location | Stored Type |
| ---- | ----------- | ------ | ------------- | --------------- | ----------- |
| Latitude | Current latitude of the craft | `/wamv/sensors/gps/gps/fix` | `Float` | `getPosition().lat` | `Float` |
| Longitude | Current longitude of the craft | `/wamv/sensors/gps/gps/fix` | `Float` | `getPosition().lng` | `Float` |
| Heading | Current heading of the craft, stored as degrees from north, clockwise | `/wamv/sensors/imu/imu/data` | `Float` representing a [quaternion](https://en.wikipedia.org/wiki/Quaternion) | `getPosition().heading` | `Float` representing degrees clockwise from north |
| X velocity | The current estimated velocity of the craft in the west direction | `/wamv/sensors/gps/gps/fix_velocity` | `Float` estimated to represent metres per second | `getGPSVelocity().x` | `Float` (in future will be knots) |
| Y velocity | The current estimated velocity of the craft in the north direction | `/wamv/sensors/gps/gps/fix_velocity` | `Float` estimated to represent metres per second | `getGPSVelocity().y` | `Float` (in future will be knots) |


## Api specification
