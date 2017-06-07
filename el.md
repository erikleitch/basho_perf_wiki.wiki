## Index

* <a href=#build>Build Instructions</a>
* <a href=#arch>Architectural Details</a>
* <a href=#instr>Running Instructions</a>

<a name=build></a>
## Build Instructions

Two simple erlang modules are provided.  If erlang (i.e., `erlc`) is
on your system, you should just be able to type `make`.

<a name=arch></a>
## Architectural Details

The idea was to implement each elevator as an independent state
machine, with four possible states:

* IDLE:

  Sitting around waiting for requests.  In this state, we transition
  to one of the following when a new request is detected:

* MOVING_ACCEPT:

  Moving to a requested floor, and accepting additional requests for
  same-direction travel along the way, since the requestor requested
  an onward direction in the direction that we have to travel to get
  there anyway.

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
  we are on our way to pick someone up who wanted to go down in the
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

The codebase provides a server (`elserv`, see below) that spawns
multiple elevators (as many as you like).  I ran out of time before I
could make the multiple instances do anything interesting -- for
example, I provide a per-elevator request interface below, but could
easily have the server check all elevators to automatically decide
which to send a given request to, either via some simple algorithm
(like request queue length), or something more sophisticated (like
having each elevator estimate it's time-to-service for the next
request).

<a name=instr></a>
## Running Instructions

* `elfsm` provides a state machine representing a single elevator.  You shouldn't have to use this directly.
* `elserv` provides a trivial server that provides a simple interface to control of multiple elevators.

  * `elserv:startElevators(Nel)`

    Fire off `Nel` elevator processes
    
  * `elserv:request(El, Floor, Dir)`

    Request a move to floor `Floor` (integer) in direction `Dir` (1 =
    up, 0 = terminus, -1 = down).  Direction 0 is meant to be a way of
    simulating someone pressing a button from inside the elevator, in
    addition to external people pressing buttons summoning the
    elevator in the first place.

  * `elserv:step()`

    Steps the simulation by a single step.  I envisioned these as time
    steps, where in my example, if moving, the elevator transitions
    one floor per step, unless in PAUSE state, where it sits for 3
    steps before transitioning again.

  * `elserv:status(El)`

    Returns a blob representing the state of the requested elevator.

    For example `{el0,{2,1,4,moving_accept,{4,1}}}` means that
    elevator 0 is currently on floor 2, moving up (1), headed for
    floor 4.  The elevator is in `moving_accept` state, per the
    description above, and is moving in response to the latest target
    it chose, which was a request from floor 4 to move up (`{4,1}`).

  * `elserv:allStatus()`

    Same as above, but returns status for all elevators currently running.

For example to run a trivial single-elevator request by hand:

```
elserv:startElevators(1).
elserv:request(0, 4, 1).
elserv:step(), elserv:status(0).
elserv:step(), elserv:status(0).
elserv:step(), elserv:status(0)...
```

Apologies in advance to the tester! I spent most of my post-debugging
time verifying behavior by hand, then ran out of time -- so I've
included some trivial and not very well-conceived unit tests in
`elserv:unitTest1()` and elserv:unitTest2()`.  (They can't even be run
back-to-back in the same erl session, since I didn't get the restart
of the FSMs sorted out in time... oh well).


