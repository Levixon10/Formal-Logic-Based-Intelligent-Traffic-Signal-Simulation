# Smart Traffic Intersection Model using UPPAAL

This project presents a **Smart Traffic Intersection Controller** model developed using **UPPAAL timed automata**. The system manages traffic lights, normal vehicles, pedestrians, and emergency vehicles at a multi-lane intersection while ensuring safe signal transitions, fair queue servicing, and emergency vehicle prioritization.

## Contributors

| Name | BITS ID |
|---|---|
| Ayush Kumar | 2024A7PS0560P |
| Harsh Singh | 2024A7PS0573P |

## Project Overview

The intersection consists of two main traffic directions:

- North–South
- East–West

Separate timed-automata templates are used for traffic lights, vehicles, pedestrians, emergency vehicles, and the central controller. These components communicate using synchronization channels.

The controller dynamically manages traffic-light phases according to queue lengths, timing constraints, pedestrian requests, and emergency vehicle arrivals.

## Key Features

- Separate traffic-light automata for North–South and East–West directions
- Independent FIFO queues for every vehicle and pedestrian lane
- Support for simultaneous vehicle and pedestrian arrivals
- Emergency vehicle priority handling
- Prevention of conflicting green signals
- Fixed yellow and all-red safety phases
- Maximum green-light duration of 60 seconds
- Three-second crossing time for vehicles and pedestrians
- Individual `go[id]` channels for releasing queued entities
- Urgent and committed locations for immediate controller decisions
- Safety and liveness verification using UPPAAL queries

## Model Components

### Traffic-Light Templates

The traffic-light templates control the signal phases for the two directions:

- `TrafficLight_NS`
- `TrafficLight_EW`

Each traffic light moves through the following phases:

```text
Red → Green → Yellow → All-Red → Red
```

The central controller sends synchronization signals to control these transitions.

### Vehicle Templates

The normal vehicle templates are:

- `VNSL` – North–South Left
- `VNSR` – North–South Right
- `VEWB` – East–West Bottom
- `VEWT` – East–West Top

Each vehicle:

1. Joins its lane-specific queue.
2. Waits for permission from the controller.
3. Receives a `go[id]?` synchronization signal.
4. Crosses the intersection.
5. Finishes crossing after three seconds.

### Pedestrian Templates

The pedestrian templates are:

- `PNSL`
- `PNSR`
- `PEWB`
- `PEWT`

Pedestrians follow the same enqueue–wait–cross sequence as vehicles. They join an independent pedestrian queue and wait until the controller permits them to cross.

### Emergency Vehicle Templates

The emergency vehicle templates are:

- `EVNSL`
- `EVNSR`
- `EVEWB`
- `EVEWT`

When an emergency vehicle arrives while facing a red signal:

1. It sends an emergency-arrival synchronization signal.
2. The controller interrupts the normal traffic cycle.
3. The currently active direction moves through the required yellow and all-red phases.
4. The emergency direction receives a green signal.
5. Normal traffic operation resumes after the emergency vehicle crosses.

### Central Controller

The `LightControllerz` template acts as the central controller of the model.

It is responsible for:

- Managing green, yellow, red, and all-red phases
- Monitoring vehicle and pedestrian queue lengths
- Releasing vehicles and pedestrians using `go[id]!`
- Switching between North–South and East–West directions
- Preventing conflicting traffic movements
- Enforcing maximum green-light durations
- Handling emergency vehicle priority
- Ensuring safe direction switching

## Queue Management

Each vehicle and pedestrian lane maintains an independent FIFO queue.

The following helper functions are used:

- `enqueue(id)` – Adds an entity to the end of a queue
- `dequeue()` – Removes the entity at the front of a queue
- `front()` – Returns the ID of the entity at the front

Each lane queue can hold a maximum of six entities.

## Signal Operation

Initially:

- The North–South traffic light is green.
- The East–West traffic light is red.

A normal direction change follows this sequence:

```text
NS Green
   ↓
NS Yellow
   ↓
All Red
   ↓
EW Green
   ↓
EW Yellow
   ↓
All Red
   ↓
NS Green
```

The yellow phase and all-red phase each last three seconds. These phases ensure that the intersection is cleared before another direction receives a green signal.

The green phase continues until either:

- The corresponding queue becomes empty, or
- The maximum green duration of 60 seconds is reached.

## Assumptions

The model uses the following assumptions:

1. After a vehicle is released, the next vehicle begins crossing after a delay of one second.
2. The queue for a signal is cleared before switching to the next signal.
3. The total time required to clear a queue does not exceed 60 seconds.
4. The yellow phase is always displayed.
5. Yellow, All-Red-1, and All-Red-2 phases have a fixed duration of three seconds.
6. Each lane queue can hold a maximum of six entities.
7. Every vehicle and pedestrian takes three seconds to cross.
8. Immediate transitions are used for controller decisions.
9. Emergency vehicles receive priority over normal vehicles.
10. North–South and East–West emergency vehicles do not arrive simultaneously.

## Emergency Vehicle Handling

Emergency vehicles behave like normal vehicles until they encounter a red signal.

Emergency requests are communicated using dedicated channels such as:

```text
EVarriveNS
EVarriveEW
```

When an emergency request is received, the controller safely terminates the current traffic phase before giving priority to the emergency direction.

The controller ensures that emergency priority never causes conflicting green signals.

## Verification

The model was verified using UPPAAL safety and liveness properties.

### Safety Properties

The safety properties ensure that unsafe or conflicting situations never occur.

Example queries include:

```text
A[] (vnsL1.crossing imply NS_Red == false)

A[] (pnsL1.crossing imply NS_Red == false)

A[] (evnsL1.crossing imply NS_Red == false)

A[] not (not NS_Red and not EW_Red)

A[] not deadlock
```

These properties verify that:

- Vehicles do not cross while their direction is red.
- Pedestrians cross only when permitted.
- Emergency vehicles cross only after receiving a green signal.
- North–South and East–West directions are never green simultaneously.
- The model does not enter unsafe traffic-light states.

### Liveness Properties

The liveness properties verify that every waiting entity eventually receives an opportunity to cross.

Example queries include:

```text
vnsL1.wait --> vnsL1.crossing

pnsL1.wait --> pnsL1.crossing

evnsL1.wait --> evnsL1.crossing

A<> Controllerz.NSG_EWR
```

These properties verify that:

- Waiting vehicles eventually cross.
- Waiting pedestrians eventually cross.
- Emergency vehicles eventually receive priority.
- The traffic-light cycle continues operating.

## Challenges Faced

Some of the major challenges faced while developing the model were:

- Combining multiple conditions correctly in transition guards
- Restricting location invariants to valid clock expressions
- Managing synchronization channels across multiple templates
- Preventing conflicting or unused synchronization channels
- Tracking individual vehicles and pedestrians using unique IDs
- Handling unequal queue lengths
- Explicitly declaring template instances in the system declaration
- Avoiding naming conflicts between states and channels
- Managing the large number of controller states and transitions
- Limiting state-space explosion during verification

## Limitations

- The yellow-light duration is fixed and cannot be skipped.
- Each lane queue has a maximum capacity of six entities.
- Simultaneous emergency arrivals from both directions are not supported.
- The controller contains some repeated transitions and synchronization logic.
- A large number of vehicle and pedestrian instances can cause state-space explosion.
- Exhaustive verification becomes expensive as the number of entities increases.

## Future Improvements

Possible future improvements include:

- Dynamically adjusting green and yellow durations
- Supporting simultaneous emergency requests
- Reducing redundant controller states
- Improving pedestrian-request handling
- Increasing queue capacities
- Using traffic density to determine signal duration
- Optimizing the model for faster exhaustive verification
- Simplifying repeated synchronization logic

## Tools and Concepts Used

- UPPAAL
- Timed Automata
- Temporal Logic
- FIFO Queues
- Synchronization Channels
- Safety Verification
- Liveness Verification

## Conclusion

The Smart Traffic Intersection model provides a safe and functional timed-automata representation of a multi-lane traffic system.

By using separate templates for traffic lights, vehicles, pedestrians, emergency vehicles, and the central controller, the model ensures correct signal sequencing, safe crossing behavior, queue-based servicing, and emergency vehicle priority.

The verified safety properties prevent conflicting traffic movements, while the liveness properties ensure that waiting entities eventually receive permission to cross. Although the model can be further optimized to reduce state-space complexity, it provides a reliable foundation for studying smart traffic-signal coordination using UPPAAL.
