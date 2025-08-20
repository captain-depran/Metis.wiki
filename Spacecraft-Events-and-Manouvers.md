## Introduction

At this program's core, and the way you really make Metis do anything other than make funny circles, is a single line command/scripting system that is (theoretically) fairly intuitive. A single line of tags and numbers defines an event (such as a manouver) in its entirity, encapsulating any parameters, variables or labels needed, each seperated by `:`. An example would be: 
`MNV:MOON CAPTURE:-600:0:0:CLA:10e7`. 

Lets break this down:

- `MNV` -> Command type (tag), specifying that this is a manouver (AKA a change in velocity)
- `MOON CAPTURE` -> Label for this event to be refered to in diagnostic reports and printouts. Saves you having to remember a load of ID numbers.
- `-600:0:0` -> The delta-v (dV) change for this manouver, relative to the current velocity vector/orbital plane. See my page on manouver axis and reference frames (And if I haven't written it yet, apologies). It is structured `PROGRADE:RADIAL:NORMAL`. In this case, the `-600` is saying a changing of 600 m/s retrograde (backwards).
- `CLA` -> Trigger type/tag, in this instance `CLA` refers to 'Close approach', or the moment the spacecraft passes the gravitationally dominant body.
- `10e7` -> 100,000,000m, for the `CLA` tag, a parameter is passed to the 'Close approach' check function to make sure that the craft is within a threshold of a close approach being significant, and not actually really far away

Lets continue on and look at the different command and trigger tags.

## Command Tags

### `MNV`
This is a manouver, or instanteanous impulse. It is simply the change in velocity along 3 axis, defined currently using the craft's orbital motion frame. The command is executed when the trigger conditions are met (see below), and always has a minimum of 6 components in the scripting line:

- Command type
- Label
- Prograde dV
- Radial dV
- Normal dV
- Trigger and Trigger parameters

### `COAST`
Coasting, or waiting, is simply a way of progressing through the simulation or flight past certain milestones without responding or doing anything. While on the face of it this may seem redundant, trigger activated coasting allows you to get the spacecraft into a position or situation more favorable to specifiying a another command, such as a manouver.

For example, we may want to perform a transfer to lunar orbit, from earth orbit. If we are already on intercept with the moon, and we have just left earth, coasting till the moon becomes the gravitationally dominant and _then_ queuing up a close-approach manouver will guarantee the craft executes its prescribed capture burn at Perilune (Lunar Periapsis, _or_ if you are fancy, Periselene). Organising our missions with commands like this helps you control presentation, and also avoids manouvers in incorrect places if the craft ends up in unintended situations due to an earlier mishap. 

Furthermore, when mission optimisation/calculation is added, coast events will help break up the events being optimised.

A coast command has, at minimum, 3 components:

- Command type
- Label
- Trigger and trigger parameters

Example: `COAST:DRIFT A:TIME:600` -> Coast event 'Drift A', wait 600 seconds after the last event is executed before moving on in the command list.

## Trigger Types
This section will detail all the different trigger types coded into Metis currently, and the bonus parameters they require.

### `TIME`
_Time Since_

PARAMETERS:

> X Seconds

Trigger event X seconds after the last event\
EXAMPLE: `:TIME:500` -> 500 second timer trigger

### `ANOM`
_True Anomaly_

PARAMETERS:

> X degrees

Trigger event when the true anomaly (angle past periapsis) is equal to X degrees\
EXAMPLE: `:ANOM:180` -> Trigger when true anomaly is 180 degrees (aka at Apoapsis)

### `CLA`
_Close Approach_

PARAMETERS:

> X meters

When a spacecraft is within X distance of its gravitationally dominant body, trigger when the spacecraft passes the next local close approach (or the moment the craft's distance begins to increase)\
EXAMPLE: `:CLA:1e7` -> Trigger at moment of close approach, if close approach is under 10,000,000m from the center of the dominant body.

### `TNBK`
_Turn Back_

PARAMETERS:

>None

Triggers at the moment a spacecraft stops travelling away from the dominant body, and starts travelling back towards it (i.e. local apoapsis).\
EXAMPLE: `TNBK` -> Trigger at the next turnback/ local distance maxima

