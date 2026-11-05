# Interior

> This page details my work on the interior of the car, including the seats, electronics, carpets and headliner.

## Seats

> 9/19/26

<details>
<summary>
Before / after
</summary>

<img src="images/seats/before-after.png" />

</details>

Seats! This was a big one. The seats in the XJ right off the bat were *not* in great condition:

![](images/seats/IMG_5339.jpg)

![](images/seats/IMG_5413.jpg)

Yyyyyeaah, nah. Missing foam on the drivers seat, the bracket (somehow) broken? This was a big step ONE for me. And the seats were *gross* -- some unidentified sticky substance was on them and yep. No thanks. 

I spent some days looking at alternatives -- and found out something rather interesting: for 1996+ models of the XJ, the Jeep Grand Cherokee (WJ) seats are bolt in! (ish). The WJ is the "luxury" model of the XJ, and featured things like *leather power seats*. Yes, *please*. Thus began my search ... 

... except, turns out, 26 years is a *long* time for seats to suffer entropy. Finding good-condition leather seats turned out to be awfully difficult, with many, many options in many a junkyard suffering tears, cracking, fading and just poor maintenance. 

After searching the net (car-part.com in nearly 6 surrounding states) and three junkyards, I was about ready to give up on my plan and hunt for alternatives, until, *lo*:

![](images/seats/IMG_5275.jpg)

Some *really* nice leather seats in a Grand Cherokee in a junkyard in Colorado Springs! This WJ had *just* been delivered to the yard the day before, and by the looks of the missing bolts up front, someone had already tried to claim the seats unsuccessfully.

Why unsuccessfully, I wondered? Doesn't matter. I got all my tools out, prepared to remove the seats ... and learned: I couldn't get them out. 

Not without a battery. The seats, powered as they were, would *not* move up on the tracks without a power source. There was no battery in the car. So ... suddenly, my options were limited. I sat wallowing in despairing research for moments ... until I found a single little forums post online: my DeWalt drill battery could *act as a power source*.

Hardly daring to hope, I pulled the carpet up, cut the seat wires, spliced them into my battery, and ...

![](images/seats/IMG_5279.mov)

Joy! I got the two seats out in short order, and brought them home (only \$45 each!)

![](images/seats/IMG_5314.jpg)

![](images/seats/IMG_5317.jpg)

They're dry -- in need of conditioning & cleaning -- but otherwise, in better condition than I could have hoped. The drivers' seat lower cover had a bit of a hole in it -- so I bought a synthetic leather lower cover online for ~\$130. 

After cleaning the seats up and installing the new drivers' lower cover, we bolted them onto the factory XJ manual rails, installed, and ...

![](images/seats/IMG_5530.jpg)

Boom. 

The factory rails mean we can't use the power seats forward-backward functionality, but we still fortunately have lumbar and tilt support (or will, when we finally get some 12V power to the seats), so I'll call it a win. Most importantly, they're *super* comfortable. 

## Clockspring

> 10/4/26

The airbag light on the dash is on. So, I'd have to assume it doesn't work -- not immediately dangerous, but given the airbag is designed to, well, save lives, I figured I'd fix it. Some other clues to this case:

1. The airbag light is on, and presumably doesn't work.
2. Nor does the cruise control.
3. Nor does the horn.

I.e., electronics on the steering wheel don't work. Not great -- but, after some research, traceable back to a single device: the clockspring.

When you turn the steering wheel, somehow the electronics need to stay in contact with the ECU. This can be (and is) done a few different ways, but on this XJ, it's done with a ribbon cable that sits behind the steering wheel in a little plastic enclosure -- called the *clockspring*. 

This ribbon cable is designed to have a lot of flex within it to rotate *with* the steering wheel, such that the electronics always remain in contact with their dashboard-based wiring. But, as with any moving part, this can wear out and fail over time. And 300,000 miles is a *lot* of time for something like this to wear out in.

My first step, was to look around. I found a local parts XJ a few miles away and, after some negotiating, grabbed his steering wheel and clockspring. Ran back, pulled my wheel and installed the "new" clockspring ... only for it not to work! Further investigation revealed the cause:

![](images/IMG_5543.jpg)

Yeah, not great. This ribbon cable is *totally* separated. Yikes. So I went to eBay this time and ordered a $30 clockspring with (presumably) power steering. 
 ![](images/clockspring_new.jpg)

## Adding a fuse block

> **Design**: 9/28/26

External fuse blocks are pretty useful for installing third party accessories -- like amplifiers, or these powered seats. My priorities for this are:

1. 12V terminal block, 8-12 terminals
2. At least 70A power capability
	- This is for the seats, a possible amplifier or sub, and any other accessories we might want.
3. Hidden / out of sight
4. Should be *only enabled on accessory power*

Point 4 means a relay of some sort. So here's what I'm thinking: 
![](interior/images/electrical-diagram.svg)


I'll run some heavy-duty wire from the battery through the firewall into the drivers-side area -- enough for all the current requirements of whatever we connect to it. I'm going to say 70 A for planning now; this would accomodate for an amp (if we assume a 500W total draw amplifier, ~41A at 12V, leaving 30A for an inverter, power seats, etc). 

> 6 AWG should be sufficient for this: for 10 ft (from battery to drivers side), if we reference [this wire size vs current rating sheet](https://www.hpacademy.com/assets/Course-Content/Wiring-Fundamentals/1dbddd6411/WireGauge-CurrentRating_CheatSheet.pdf), a 6 AWG cable should be able to cover up to ~90 amps, plenty for us!

There's an area beneath the steering column I bet I could snug a fuse box into, where I can distribute power from there. So, shopping list:

1. 10ft 6 AWG cable, black and red.
	- Some wire loom conduit, maybe, to keep the wire off the hot engine. 3/4 in should be wide enough to fit both cables side-by-side.
2. High-amperage relay, which is normally open (off, when ignition is off to prevent idle current draw).
3. A fuse box
4. Some circular wire terminals for the fuse box and battery (6 AWG and 16 AWG both)
5. Some heat shrink tubing with wire crimps within, just in case we need to splice

Total cost: \$83.04 for all of this. Alright, not bad. 