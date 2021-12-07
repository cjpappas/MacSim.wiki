*MacSim* is a series of tools to support experimentation with the programming of autonomous aquatic vehicles.  The aims are:
  * lower the barrier to entry as far as possible, while
  * maintaining the highest level of sophistication in the simulated environment.

We achieve this by layering tools, each more accurate and more sophisticated, with only very small jumps in concepts required between them.

Pre-requisites:  We assume basic level of programming knowledge.  The tooling uses P5.js as a base and thus familiarity with that will make the first conceptual step as small as possible.  We expect this journey of becomming an autonomous boat programmer is accessable to anyone who has completed "Learning Processing" or "The Nature of Code" and both of those are accessible to new programmers.

# Layers

0. [[P5.js|Layer-0:-P5.js]]
1. [[P5-UAV|P5UAV]] - A P5.js simulation of a "skid-steering" boat.
2. MacSim - a web-hosted physics-based aquatic simulation to which P5-UAV code can easily be ported
3. Local MacSim - a locally hosted version of MacSim allowing more control and customisation
4. Mac VRX-Gazebo - The state--of-the-art simulation environment underpinning MacSim and Local MacSim with API access from a plethora of languages. 
5. Hardware - Skid-steer boats to which MacSim/Local MacSim/Mac VRX-Gazebo code can be easily ported.

The suggestion is that developers should trial their algorithms on the lower layers, and bring them up the layers one at a time.  Each jump will require learning new concepts and increases to the sophistication of the code, but each should be substantially simpler than beginning at VRX-Gazebo (for example).

## Table of Contents
- [[api|api]]
- [[demos|demos]]

## Acknowledgments

MacSim was built with funding from Macquarie University and CEE Hydrosystems.
