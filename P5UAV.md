# Concepts

We will learn the following new concepts:

  * Skid-steering
  * Polar co-ordinates
  * Station-keeping
  * Fluid-forces

By the end of this page you will know how to program an aquatic simulation in P5.js and how to use it to demonstrate a simple station-keeping algorithm.

# Skid-Steering.

Typical steering is done by a rudder which adjusts which direction a vehicle moves when thrust is added.   When two independent propellers are available, we can use skid-steering instead and can omit the rudder.

To turn left, we put positive thrust on the right propeller and negative thrust on the right propeller.  It is like rowing a canoe from both sides at once.

Thus, boats with skid-steering can, theoretically, rotate on the spot to face any direction they need to.

For station-keeping, [skid-steering is a big advantage](https://www.youtube.com/watch?v=rpiNZSJoHKw).  [The WAM-V](https://www.wam-v.com/wam-v-16-asv) is capable of skid-steering.

