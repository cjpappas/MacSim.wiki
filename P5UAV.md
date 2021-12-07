# Concepts

We will learn the following new concepts:

  * Skid-steering
  * Polar co-ordinates
  * Station-keeping
  * Fluid-forces

By the end of this page you will know how to program an aquatic simulation in P5.js and how to use it to demonstrate a simple station-keeping algorithm.

# Skid-Steering.

Typical steering is done by a rudder which adjusts which direction a vehicle moves when thrust is added.   When two independent propellers are available, we can use skid-steering instead and can omit the rudder.

To turn left, we put positive thrust on the right propeller and negative thrust on the left propeller.  It is like rowing a canoe from both sides at once.

Thus, boats with skid-steering can, theoretically, rotate on the spot to face any direction they need to.

For station-keeping, [skid-steering is a big advantage](https://www.youtube.com/watch?v=rpiNZSJoHKw).  [The WAM-V](https://www.wam-v.com/wam-v-16-asv) is capable of skid-steering.

# Polar Co-ordinates

If you have followed [The Nature of Code](https://natureofcode.com/), you will have learned that positions and forces can be represented with an `x`,`y` pair.  Drawing a line from the origin to the `x`,`y` co-ordinates is the force and the co-ordinates themselves work naturally as position.

However, there is a fly in the ointment which becomes critical in aquatic vehicles.  If you are representing forces by cartesian co-ordinates, a 0 strength force has no direction!  I.e. a boat at rest, with no `x` motion and no `y` motion is represented by `(0,0)` and the information about what direction that boat is actually facing is gone!

Instead, we need to use [polar co-ordinates which represent a location or a force as an angle and magnitude](https://www.youtube.com/watch?v=_aRxzwnlCRU).
