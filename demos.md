This page contains a collection of demos to provide inspiration on how you might utilise the [[api|api]]. These example assume that you have a basic understanding of how and what the api gives you. If you haven't yet, we recommend reading the Overview section on the api page on the wiki to get a general idea of what is going on.

## Basics (Browser)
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

## Naive Station Keeping (Browser)
This demo illustrates a naive approach to station keeping. If the craft is further than a certain distance from the goal, then turn the boat until it's heading points toward the goal and move forwards until it's within a certain distance.
```js
const getDistance = () => 
  return Math.abs(Math.sqrt(Math.pow(craft.getPosition().lat - craft.getGoalPosition().lat, 2) + Math.pow(craft.getPosition().lng - craft.getGoalPosition().lng, 2)))

var interval = setInterval(() => {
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
  if(craft.getTaskInfo().state === "finished"){
    clearInterval(interval);
  }
}, 2000);
```