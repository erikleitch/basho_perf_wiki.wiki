## Build Instructions

Two simple erlang modules are provided.  If erlang (`erlc`) is on your system, you should just be able to type `make`.

## Implementation Details

The idea was to implement each elevator as an independent state
machine, with four possible states:

* IDLE:

  Sitting around waiting for requests

* MOVING_ACCEPT:

  Moving to a requested floor, and accepting additional
  requests for same-direction travel along the way,
                since the requestor requested a direction in the
                direction that we have to travel to get there.

* MOVING_IGNORE:

   Moving to a requested floor, and ignoring requests
   until we get there, because the requestor requested a
                direction in the opposite direction that we have to
                travel to get there.

* PAUSED:

   Arrived at the last target position, and waiting for
   an interval before choosing the next target position.
                This is to simulate someone getting on the elevator while the doors remain open for a while, and possibly issuing a new move request from inside the elevator.

## Running Instructions

* `erlfsm` provides a state machine representing a single elevator.  You shouldn't have to use this directly.
* `erlserv` provides a trivial server that provides a simple interface to control of mulitple elevators.
  * `erlserv:startElevators(1)`  For example, would fire off a single elevator process
  * `erlserv:request(El, Floor, Dir)` 