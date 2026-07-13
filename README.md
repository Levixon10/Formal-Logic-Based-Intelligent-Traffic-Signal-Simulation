# Smart Traffic Intersection Model using UPPAAL

A timed-automata model of a smart traffic intersection developed using **UPPAAL**. The system coordinates vehicles, pedestrians, emergency vehicles, and traffic lights while ensuring safe signal transitions, fair queue servicing, and emergency prioritisation.

## Overview

The model represents a multi-lane intersection with two primary traffic directions:

- North–South
- East–West

Separate timed automata are used for traffic lights, normal vehicles, pedestrians, emergency vehicles, and the central controller. These components communicate through UPPAAL synchronization channels.

The controller dynamically manages signal phases according to queue lengths, timing constraints, pedestrian movement, and emergency vehicle arrivals.

## Key Features

- Separate traffic-light automata for North–South and East–West directions
- Independent FIFO queues for each vehicle and pedestrian lane
- Support for multiple vehicles and pedestrians
- Emergency vehicle priority handling
- Mutually exclusive traffic directions to prevent conflicting green signals
- Fixed yellow and all-red safety phases
- Maximum green-light duration of 60 seconds
- Individual synchronization channels for releasing queued entities
- Safety and liveness verification using UPPAAL queries
- Urgent and committed states for immediate controller decisions

## Model Components

### Traffic Light Templates

The traffic-light templates manage the following phases:

```text
Red → Green → Yellow → All-Red → Red
