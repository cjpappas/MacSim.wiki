This page contains a collection of demos to provide inspiration on how you might utilise the [[api|api]]. These example assume that you have a basic understanding of how and what the api gives you. If you haven't yet, we recommend reading the Overview section on the api page on the wiki to get a general idea of what is going on.

## Browser-Based
These examples assume you are using the browser ide provided to you. These examples can be accessed directly from the landing page of the application.

### Basics (Browser)
This demo illustrates the basic interactions you can have with the craft.
```js
// Methods are provided on a global craft object
craft.moveForward(1)

// They return promises and can be chained together
craft.moveForward(1)
  .then(() => craft.rotateAnticlockwise(1))
  .catch((err) => console.log("Something went wrong: " + err));

// We also provide "immediate" modes of controlling the boat and provide finer-grained control over the craft.
craft.setLeftThrusterPower(10);
craft.setRightThrusterPower(10);

// Various bits of information about the simulation can be found by calling any of the "getters" in the api
console.log(craft.getPosition());

/* 
  You can use the setInterval function to run an "execution loop" to provide continuous control over the simulation
  This is similar to the draw loop in processing - it's also a good idea to stop this when the simulation stops.
  This example shows you how you can combine various api calls into an algorithm that runs every 2 seconds.
*/
var interval = setInterval(() => {
  if(craft.getPosition().lat < craft.getGoalPosition().lat){
    craft.moveForward(1)
      .then(() => {
        if(craft.getPosition().heading < craft.getGoalPosition().heading){
          craft.rotateAnticlockwise(1);
        } else {
          craft.stop();
        });
      .catch((err) => console.log("Something went wrong: " + err));
  }
  if(craft.getTaskInfo().state === "finished"){
    clearInterval(interval);
  }
}), 2000);
```

### Using the Act Method (Browser)
This demo demonstrates taking advanced of the `craft.act()` function. The function runs once a sim has started and by default does nothing. By assigning your own function to `craft.act` as shown below the function will be executed approximately once per second. There is no limitation on resetting this function and it will automatically be terminated once the simulation is either finished or stopped.
```js
const getDistance = () => 
  return Math.abs(Math.sqrt(Math.pow(craft.getPosition().lat - craft.getGoalPosition().lat, 2) + Math.pow(craft.getPosition().lng - craft.getGoalPosition().lng, 2)))

craft.act = () => {
  if(getDistance() < 0.0001){
    craft.stop();
  } else {
    const r = Math.atan2(craft.getPosition().lng - craft.getGoalPosition().lng, craft.getPosition().lat - craft.getGoalPosition().lat);
    if(r - craft.getPosition().heading < 3){
      craft.moveForward();
    } else {
      craft.rotateAnticlockwise();
    }
  }
};
```

## Writing Node Programs
To write [node](https://nodejs.dev) programs you need to have the following [npm](https://www.npmjs.com) packages installed:

- [axios](https://www.npmjs.com/package/axios) to send requests to the server to start and stop simulations.
- [three](https://www.npmjs.com/package/three) for data conversion.
- [roslib](https://www.npmjs.com/package/roslib) for communication with the [rosbridge](http://wiki.ros.org/rosbridge_suite) server.

Once you have node project setup and the correct packages installed, you can obtain a copy of the api from here or from the `api.js` button on the web interface.

The following example shows how you can connect to the server, start a simulation and provide an algorithm to control the boat and finally stop the simulation after some amount of time.
```js
const { init, startSim, stopSim } = require("./api");

// Run once after the websockets have connected to the server and subscribed to topics
const setup = () => console.log("*** Important setup ***");

// Called in a 1 second loop once the simulation is started
const act = () => {
    console.log("I'm spinnin'!!!!");
    craft.rotateAnticlockwise(1);
}

// We can call the init function with setup and act methods
const craft = init("ws://localhost:9090", setup, act);

// Don't forget to start the simulation!
startSim("station_keeping", craft)
    .then(() => {
        console.log("Simualtion started!"); // Head over to the browser to checkout the simulation!
        // We can then stop the simulation later - in this case after 20 seconds.
        setTimeout(() => stopSim().then(() => {
            console.log("Simulation stopped!");
            process.exit(0);
        }), 20000);
    });
```