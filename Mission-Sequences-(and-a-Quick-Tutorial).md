# A note on order
Metis executes events in a conventional top-down fashion, with all events parsed and loaded at simulation intialisation. Any unknown or unrecognised tags will cause that line to be skipped (in theory) and the simulation will just ignore it. Furthermore, if an event fails to trigger (i.e. it's trigger conditions are not met) all subsequent events _will not_ be checked or executed. This is important to note when troubleshooting a mission profile, and Metis will always print a report of all _executed_ events, so it is advised you check the list of executed events against the list of events passed in the `spacecraft.cfg` file.

# Adding Events to a Sequence - Lunar transfer Walkthrough
In the what ever file you define your spacecraft (we shall call this `spacecraft.cfg`), after you have defined the intial parameters (see [Defining Bodies](https://github.com/captain-depran/Metis/wiki/Simulated-Bodies-in-Metis#defining-a-body)), you can start adding events on a one-per-line basis. The events 'block' does not need any sort of opening or closing tag, and you can jump straight in. Here is an example:

<img width="952" height="455" alt="image" src="https://github.com/user-attachments/assets/aa4588f2-9d03-4bbb-ab9e-d69b59a1d779" />

The intial `body` style definition can be see along the top, followed by a series of comments, each denoted with a `#`. Under this we see 3 events defined in sequence:

<img width="515" height="89" alt="image" src="https://github.com/user-attachments/assets/1ea9d954-2321-4170-b44f-f6a7bf6e26c7" />

This simple 3 step sequence actually acomplishes something remarkable: Transfer from a stable low-earth orbit to a stable Lunar orbit! Lets building this sequence bit by bit, starting with the intial manouver.

## Getting away from Earth

`MNV:PHASE TRANSFER:3070:0:0:PHASE:MOON:115:EARTH`
> Manouver labelled 'Phase Transfer', accelerating by 3070 m/s prograde when the Moon is 115 degrees ahead of the spacecraft, with the Earth as the central shared body

This is our big TLI (Trans-Lunar Injection) burn, requiring a whopping 3.07 km/s of dV to get up and out of the Earth's gravity well. It is executed when the spacecraft and the Moon have a phase angle difference of 115 degrees, and lobs the craft on a very elliptical orbit with an apoapsis just shy of the Moon's orbit. This is extremely similar to the sorts the Apollo missions used, and they require alot of fuel. On the bright side, you'll arrive at your destination is about 4 days.\
Lets plot our trajectory:

<img width="1032" height="292" alt="image" src="https://github.com/user-attachments/assets/e267f19e-30b6-4512-bd09-9f4b198dfe93" />

Now here we have the Earth as the blue dot, the Moon's path in red, and the spacecraft's path in a asethetic turquoise. What we can also see is our spacecraft approaches the Moon's orbit, clearly gets pulled by it, before departing off into the void of a heliocentric orbit. Lets look closely at what happens when we swing by the Moon by changing our `CORE BODY` ID parameter in the `SIM_CONFIG.cfg` file to the Moon's, to place it at the middle of our plot.

<img width="666" height="373" alt="image" src="https://github.com/user-attachments/assets/10500cc7-2dfd-4ab1-af87-f6d37d411b83" />

(The Moon is now the blue dot)

We can very visibly see a nice hyperbolic trajectory zipping past the moon and off into the vast nothingness of interplantary space. Case and point, The Metis end-sim report says that the spacecraft sees the Sun as its dominant body by the end of our simulation:
<img width="669" height="245" alt="image" src="https://github.com/user-attachments/assets/98ef3760-e552-4902-981e-fccfd53b0d15" />

Lets fix that.

## Putting the brakes on
As we approach the moon, we are going to want to close our hyperbolic trajectory into a nice elliptical orbit. If we can get it near circular, even better. Currently we have far too much energy, and the best way for us to enter orbit around the Moon is to simply fire our engine in the opposite direction to the way we are moving.\
The best time to do this is just as your velocity vector is parallel to the surface of the body, which in this case means at the moment of closest approach, or periapsis. We have a couple of ways we can execute this manouver, but for now we will use the `CLA` trigger tag (aka the 'close approach' tag). This will detect when the distance between the spacecraft and the gravitationally dominant body begins to increase, and we will set the threshold to a very large 1e8 just to make sure it gets triggered:

`MNV:MOON CAPTURE:-600:0:0:CLA:1e8`
> A Manouver called Moon Capture, accelerating 600 m/s _backwards_ (retrograde), triggered by a close aproach within 100,000,000 m

Our sequence now looks like this:\
<img width="534" height="72" alt="image" src="https://github.com/user-attachments/assets/43e346e0-99c4-479c-b914-97e1f17a67e3" />

Now we run Metis from the Earth's POV, and await our spectacular eliptical lunar orbit...\
<img width="789" height="210" alt="image" src="https://github.com/user-attachments/assets/e3e55575-c7d1-40c3-a72a-3a101b9796bc" />\
Ah. Sub-optimal. We seem to still be orbit around the Earth. Lets have a look at the report to see what manouvers were executed and when:\
<img width="649" height="280" alt="image" src="https://github.com/user-attachments/assets/d6d47a02-19a0-452f-a0b2-2f59372530c7" />\
As you can see, our close approach was triggered 13 seconds after our departure burn. Now I don't know about you, but that's not long enough to get to the Moon, and therefore some re-evaluation is in order.

## Debugging our Sequence

What is happening here is the spacecraft is clearly performing the 'Moon Capture' manouver when it is in Earth orbit, meaning one can deduce that the spacecraft is detecting it's close approach to _Earth_. This is simply because the `CLA` tag works by detecting the closest point to whatever the current gravitationally dominant body is at that moment, and that is still the Earth. There are a couple of different ways to solve this, however for this tutorial we will take the simple but reliable approach.\
As we saw in the previous section, if we don't touch the spacecraft after it does the first manouver, we swing close enough to the Moon that the trajectory clearly curves. This is enough to deduce that at somepoint, the Moon becomes gravitationally dominant, and this is something we can detect.\
To do this, we want to wait until the Moon becomes dominant, and this will require a `COAST` event, with the `BDYSWP` trigger:\

`COAST:MOON ENCOUNTER:BDYSWP`
> Coast until the gravitationally dominant body changes.

Now this may seem fairly primative, given we could miss the moon entirely and the sun becomes dominant, however for our scenario we have already validated the state the spacecraft will be after certain stages, and as such can act on this information. When creating a sequence, I highly advise running Metis for every event you add, until you have your final state, as it makes debugging significantly simpler.\
Lets add in this `COAST` and remove the capture burn for now, to see when it triggers:\

<img width="704" height="81" alt="image" src="https://github.com/user-attachments/assets/d8b4c36c-cf5f-4e6f-9cec-983591302012" />\
The Moon becomes the dominant body quite quickly, but not so quickly that it is concerning. We are now ready to move on to the third and final stage.

## Slowing down in the correct location
We now know two things for certain about the spacecraft's state:
1. The Moon is currently the gravitationally dominant body
2. We are inbound on a fly-by

With this infomation, we can re-add our close approach capture manouver with the peace of mind that the next detected close approach will be that with the Moon. _Perfect_.

<img width="515" height="89" alt="image" src="https://github.com/user-attachments/assets/1ea9d954-2321-4170-b44f-f6a7bf6e26c7" />\
We have the sequence I showed at the beginning! When ran, we should see three events triggered in sequence at sensible times:\
<img width="670" height="215" alt="image" src="https://github.com/user-attachments/assets/ea595fca-f37c-4f18-9b2b-365ee115a074" />\
Results! Our three events trigger in order, at times that are expected _and_ our final orbital parameters show us in orbit around the Moon with an almost circular orbit. A quick visual check from the Moon's POV should help confirm this.\
<img width="516" height="413" alt="image" src="https://github.com/user-attachments/assets/95c76f96-e7e5-4780-b931-bcb2958956b1" />\
While the Moon is not to scale, we can see a fairly sensible orbit has been achieved! We can further validate this by looking at it from the _Earth's_ POV.\
<img width="1046" height="474" alt="image" src="https://github.com/user-attachments/assets/dec4d046-f95f-44d2-8861-1eeca12b23c6" />\
The path taken will look quite strange as in reality orbits are not perfect ellipses, especially when multiple bodies are involved. We can see the intial outbound trajectory from earlier has now been modified; shortly after the rapid directional change towards the moon, there is a second _sharper_ change. This is the moment the spacecraft executes the second manouver to enter orbit around the Moon, resulting in this strange bouncing path (when viewed from the Earth) as the spacecraft loops back and forth on it's new orbit.

### To Conclude
The above tutorial and walkthough was meant to serve as an intial introduction to Metis and the command structure, and I highly encourage you to play around with different trigger and event combinations. There are more than one way to do most things, with some being computationally faster and others being logically simpler, so find what works for you and your problem. 

When updating Metis, I will always try to keep it such that any changes to triggers or events do not break your spacecraft files or mission plans, but I cannot promise this will always be the case (especially before v1.0.0). If any update is going to majorly change a tag, trigger or format, I will post advanced notice and attempt to provide backwards compatability where possible.






