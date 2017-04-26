## Build Instructions

Two simple erlang modules are provided.  If erlang (`erlc`) is on your system, you should just be able to type `make`.

## Implementation Details

The idea was to implement each elevator as an independent state
machine, with four possible states:

* IDLE:

  Sitting around waiting for requests

* MOVING_ACCEPT:

  Moving to a requested floor, and accepting additional requests for
  same-direction travel along the way, since the requestor requested a
  direction in the direction that we have to travel to get there.

  At each step of the simulation, while in MOVING_ACCEPT state, the
  elevator can reevaluate the next target.
  
  This allows stops along the way to preempt the original request, as
  long as everybody along the way wants to travel in the same
  direction.  Requests for travel in the opposite direction are queued
  until the elevator turns around, which is allowed after a PAUSE
  state (see below) if no further serviceable requests in the current
  direction of travel exist.

  It also allows for folks on the elevator to issue terminus requests
  while in motion.  If those termini are ahead in the current
  direction of travel, they will be serviced, else they will be
  serviced once the elevator turns around.

* MOVING_IGNORE:

  Moving to a requested floor, and ignoring requests until we get
  there, because the requestor requested a direction in the opposite
  direction that we have to travel to get there.

  This was meant to simulate a first-pass at how I think elevators
  should work -- we shouldn't pick up passengers wanting to go up if
  we are on our way to pick somone up who wanted to go down in the
  first place, because their terminus requests might cause us to go
  above the original requestor.

  In retrospect, we could optimize this part of the system to allow
  travel beyond the original requestor's floor, if someone on a higher
  floor, say, also wants to go down, but I didn't think of this case
  in the time I had...

* PAUSED:

  Arrived at the last target position, and waiting for an interval
  before choosing the next target position.  This is to simulate
  someone getting on the elevator while the doors remain open for a
  while, and possibly issuing a new move request from inside the
  elevator.

  After we pause for an interval, the simulation is meant to either
  continue in the current direction if more requests are present, or
  turn around if no more requests in the current direction exist and
  there are requests in the opposite direction, or terminus requests
  below us.

  Alternately, if there are no requests after a PAUSE, the elevator
  stays put and transitions to IDLE.

The state machine is driven by time, or equivalently steps, deciding
at each step what to do next based on requests in the queue and the
current target and direction of motion.

It allows motion requests or status requests to come in at any time,
but just passively puts requests on a queue, only inspecting them as
appropriate as the simulation is stepped.

## Running Instructions

* `elfsm` provides a state machine representing a single elevator.  You shouldn't have to use this directly.
* `elserv` provides a trivial server that provides a simple interface to control of mulitple elevators.

  * `elserv:startElevators(Nel)`

    Fire off `Nel` elevator processes
    
  * `elserv:request(El, Floor, Dir)`

    Request a move to floor `Floor` (integer) in direction `Dir` (1 =
    up, 0 = terminus, -1 = down).  Direction 0 is meant to be a way of
    simulating someone pressing a button from inside the elevator, in
    addition to external people pressing buttons summoning the
    elevator in the first place.

  * `elserv:step()`

    Steps the simulation by a single step.  I envisioned these as time steps