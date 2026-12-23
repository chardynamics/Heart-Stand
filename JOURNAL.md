---
title: "Heart Lamp"
github: "https://github.com/chardynamics/Heart-Stand"
description: "A small beating (555 clock) heart lamp for my girlfriend"
created_at: "2026-12-16"
total_time: "7h 42m"
---

# December 17, 2026: Researching components and making schematic

I've never built a 555 timer circuit before but I've heard it's simple and seems to basically be all this needs to be.

I've only used Altium and EasyEDA so I had to search up how to import components lol.

Based on my research I will need all of these components, obviously with specific values and connected right but one of the more complicated pieces is the USB C receptable, which I think I have to connect resistors to make sure smart USB C controllers know what to do
![](https://fabricate.hackclub-assets.com/ac5081c8f72f661273f2819281f717fdd43b89f426659ba8a2b517c4a5c1613d/image-png/Screenshot%202026-12-17%20at%202.13.45%E2%80%AFPM.png)

And that's the schematic done!

![](https://fabricate.hackclub-assets.com/accc39d08ac3aa91e8ad1d33e5f5a9b08fd3c25ca6232cf41f5f971790965285/image-png/Screenshot%202026-12-17%20at%203.12.10%E2%80%AFPM.png)


![](https://fabricate.hackclub-assets.com/d959a35a0b5dc49fb5669387497674c7fd69c90fdf5b4b21cc80fc27851efa66/image-png/image.png)
Wired up the USB C receptable! I had to look up what to connect the shield and the CC1, but I'm assuming it's the easiest part anyways.

![](https://fabricate.hackclub-assets.com/54dffbb8e86d9080d0a627fa5a1e158579a49966cf974e08dd9aa9694353208c/image-png/Screenshot%202026-12-17%20at%202.24.48%E2%80%AFPM.png)
I did some extra wiring for the 5v VCC with the decoupling capacitor to smooth out voltage on large pulls.

![](https://fabricate.hackclub-assets.com/7c28f73b8e3a1cf8c814ed9e7cca56ec6836316fc3b3e75dc742aae3908f0fea/image-png/Screenshot%202026-12-17%20at%202.40.58%E2%80%AFPM.png)
Here's my progress so far, I learned the difference between electrolytic and ceramic capacitors (each have their own uses), also the more I wire up the more I'm learning about this 555 IC like the reset and the control voltage, also the importance of capacitors to stable out voltages.

![](https://fabricate.hackclub-assets.com/8df20016dc200f2e6fb74f0b01632e3bbfdce866670a22077ed706e9a54a1c80/image-png/Screenshot%202026-12-17%20at%203.12.21%E2%80%AFPM.png)
Here is the 555 IC routed up! I learned about how current flows in the two cases (LED on and off), how the threshold and trigger measure voltage comparing it with the internal VCC resistors, how the resistors help limit current to not short out the IC, and how C2 is the timer that's voltage determines the blinking.

![](https://fabricate.hackclub-assets.com/232ac1249e7a11ce4b186642e142cb37f1b0a6c3d1bc59cade059a16a5018013/image-png/Screenshot%202026-12-17%20at%203.26.52%E2%80%AFPM.png)

I learned about how transistors work (they need a little amperage to power the base, but not to fry with high amp), once powered the collector and emitter are shorted, but if the base isn't powered then they are an open switch. Since each LED is connected to 5v, when the collector is connected to ground there's a circuit from 5v to ground for each circuit, but if not connected the 5v on the LED has no where to go (also a resistor to not blow the LED). A transistor is perfect because pin 3 alone couldn't handle the amperage, and it acts as a switch that doesn't have to worry about the amperage.

**Total time spent: 1h 36m**

# December 17, 2026: PCB board design, placement, and routing time!

With the schematic done I just have to work on the PCB now. 

![](https://fabricate.hackclub-assets.com/7df7e4b4e5642765d98af79799e4081aee4c00f55cd1bbfb34f0b5c157fbab1f/image-png/Screenshot%202026-12-17%20at%203.36.59%E2%80%AFPM.png)
Oops, I have to assign footprints since I used generic parts.

I noticed an error where I shorted pin 4 to pin 5 instead of through pin 8 for +5V, so I also have to fix that. I probably did that when dragging around the 555 IC.

![](https://fabricate.hackclub-assets.com/3a4c6bb0bf52132db629f4db4e6326d4835a27fff484b2e6d01d3ab777acc4ef/image-png/Screenshot%202026-12-17%20at%203.44.40%E2%80%AFPM.png)
I have to find the footprint and then manually replace it by going to tools-> bulk edit symbol fields. I might have to start sourcing parts now to ensure that the footprint is accurate.

![](https://fabricate.hackclub-assets.com/1d720afb4518f8b4adfff86062c748ef258195834eb79e32d5a9fa12a9314bf1/image-png/Screenshot%202026-12-17%20at%204.11.03%E2%80%AFPM.png)
After lots of searching I found this, I had to research what's the easiest USB C port to solder with my experience, and what footprint to use. I also have to find one for the switch

![](https://fabricate.hackclub-assets.com/55c29cef4348af241b6c84c5b1db8b81abe1702901fee1be9c30db02d9d5223c/image-png/Screenshot%202026-12-17%20at%204.18.53%E2%80%AFPM.png)
They didn't have a footprint for this but I landed on this, so I just used a generic pinheader one since I know the pitch is 2.54mm already
![](https://fabricate.hackclub-assets.com/5a4e80280b4cec9c130e785727cf6caa4c10a9ffd571adb9016b57548e403a30/image-png/Screenshot%202026-12-17%20at%204.19.36%E2%80%AFPM.png)

![](https://fabricate.hackclub-assets.com/6555f1d02f1399c2d772d92ca4b5dcb8b7ad66ec5afc3e4e4a909518192379fb/image-png/image.png)


finally I got the parts in after an hour of work!!

![](https://fabricate.hackclub-assets.com/f17e3a4b49c0025003768c0bfb38f39c8ae5ebc47bf167debb18c103752bf58b/image-png/Screenshot%202026-12-17%20at%204.37.14%E2%80%AFPM.png)

With some help from gemini for precise coordinates, I got a perfect 100mmx100mm heart!! I learned how to use the tools for Edge.Cuts as well.

![](https://fabricate.hackclub-assets.com/45112d35d82836017e134b18095db42a9419496f1a40f5969253937800a18d66/image-png/Screenshot%202026-12-17%20at%204.42.03%E2%80%AFPM.png)
LEDs mostly centered

I have to do something else so I'm going to leave it like that for now.

**Total time spent: 1h 12m**

# December 17, 2026: PCB placement, and (actual) routing!

![](https://fabricate.hackclub-assets.com/8b828e0a7944b7e0a51118a430ca7ca8f3191eec53c3103cb8894d18faf991e4/image-png/Screenshot%202026-12-17%20at%207.01.50%E2%80%AFPM.png)

I think I'm going to put the USB C on the backside, I'm not sure whether I want the resistors on the front or back side

![](https://fabricate.hackclub-assets.com/f2cf817c1ad1800071f7455431017b2a516203d8f6f013f493526a96bf689a96/image-png/Screenshot%202026-12-17%20at%207.06.23%E2%80%AFPM.png)
I think I'm going to put all of the components on the left side and the resistors on the back just for aesthetic, for the right side to have something

![](https://fabricate.hackclub-assets.com/f383d852d4c9f26d3884f109e63445de223de94048f5305c9c751ca46e6d7aaa/image-png/Screenshot%202026-12-17%20at%207.18.00%E2%80%AFPM.png)
I put down all of the resistors! Time to put down the rest of the peices

![](https://fabricate.hackclub-assets.com/97c6d682a49d67201013b987a2887a752947ab742113183db625e2494a238e00/image-png/Screenshot%202026-12-17%20at%207.26.25%E2%80%AFPM.png)
First try! I haven't routed yet so idk if I have to change position but here it is so far

![](https://fabricate.hackclub-assets.com/b225868cd3a2d140efdf7a5a5f4d98a022d437b7bc83717275a2a8bf3bf525b0/image-png/Screenshot%202026-12-17%20at%207.30.23%E2%80%AFPM.png)
I made some subtle changes (making sure no resistor is blocking the USB C port), time to start routing!!

Oops I realized it's important to have the LED_GND on the outside because all of the resistors are on the inside and they need to be attached to the LEDs, and I feel like vias are excess here.

![](https://fabricate.hackclub-assets.com/d8b98c4d349175c7cc9d229bfb3fb72ce8d9a6e8ceb2abf6d935565b7a2cb6ea/image-png/Screenshot%202026-12-17%20at%207.36.14%E2%80%AFPM.png)

I had gotten through half of the LEDs being connected (and all LED_GNDs being connected) before I realized.

Okay I got all of the resistors and LEDS hooked up to each other, now to continue ofc.

![](https://fabricate.hackclub-assets.com/738b99535860e6d6f64bd507d459e189d3e51f553211f0d85076a685bb4bbb9e/image-png/Screenshot%202026-12-17%20at%207.47.55%E2%80%AFPM.png)

I think everything's routed? Time to check DRC though

![](https://fabricate.hackclub-assets.com/9d0bc30d16b7d284b8396815947d5edcd2d22aaec7ab0c11a0625085b019463c/image-png/Screenshot%202026-12-17%20at%207.51.41%E2%80%AFPM.png)

I cleared DRC errors (just silkscreen warnings, plus two USB C pads not connected)

![](https://fabricate.hackclub-assets.com/14a26a671eeb8d04033e93b46fed2376c54d883523ca97514f6f107c78ead25e/image-png/Screenshot%202026-12-17%20at%208.30.13%E2%80%AFPM.png)

I just realized the USB C module I chose has to be on the edge so I think I'm just going to attach a USB C breakout board with resistors on it and then I can just attach it via pins 

![](https://fabricate.hackclub-assets.com/455577c896937562c9b52c9e61d1679c7c39c453ee54c1e7d3a8418d41f76258/image-png/Screenshot%202026-12-17%20at%208.32.51%E2%80%AFPM.png)

Here it is in the schematic view

![](https://fabricate.hackclub-assets.com/fcc9419ef3e230a5bc293dc6ac093d67c3901d92d4dca402919b428f4efb63c9/image-png/Screenshot%202026-12-17%20at%208.40.34%E2%80%AFPM.png)

This is the new piece btw

![](https://fabricate.hackclub-assets.com/0ddd8c743e0f4a7f8836c7416d6da3f6895b943f5b1afe88fbcb5d4226ab2c21/image-png/Screenshot%202026-12-17%20at%208.49.03%E2%80%AFPM.png)


I took an SVG from wikipedia of a perfect heart and I used image converter, here is what I'm satisfied with

![](https://fabricate.hackclub-assets.com/ebc7c62312640e03da8f012018ce80d78095546742f3d7f3e7f73330e4c1d831/image-png/Screenshot%202026-12-17%20at%208.56.30%E2%80%AFPM.png)
I'm going to add a M3 mounting hole for a stand

![](https://fabricate.hackclub-assets.com/f7b38b28c6b1e0b29ebe47f4839153e279463c7aea4892d45b46bfc1b1843c39/image-png/Screenshot%202026-12-17%20at%209.25.55%E2%80%AFPM.png)
I exported it to JLCPCB, time to cook up the BOM and stuff

![](https://fabricate.hackclub-assets.com/2f8208a75dbc968804790217ad472bcc6688f172063ba1cb9a0978c8b29b82a6/image-png/Screenshot%202026-12-17%20at%209.43.45%E2%80%AFPM.png)
I assembled the cart and all

![](https://fabricate.hackclub-assets.com/aed1c84fe6617a7d9cba8aa5447d12dc621023dcd8fee4534aa9da0c0c639906/image-png/Screenshot%202026-12-17%20at%2010.11.14%E2%80%AFPM.png)

Readme done! I think I'm going to try the CAD stuff another day.

**Total time spent: 3h 12m**

# December 22, 2026: Stand design

Okay today I'm going to use fusion360 to CAD up a 3d printed stand for it.

I've lowkey burned 20 minutes trying to merge the .step file into one component and moving it towards the center point, and relearning the camera

![](https://fabricate.hackclub-assets.com/a7deb72935d69c0a120e66720528cb81a4963eb5ad891c64f5120ac5be4a65e1/image-png/Screenshot%202026-12-22%20at%205.22.46%E2%80%AFPM.png)

![](https://fabricate.hackclub-assets.com/7d8bf5cd83612d3c9ffe360c7af9b8f1e9402071058df87747e45566c10db38c/image-png/Screenshot%202026-12-22%20at%205.26.58%E2%80%AFPM.png)

Okay I got it rotated
Actually I'm going to translate it first then rotate it because the translation axis changes when it gets rotated

![](https://fabricate.hackclub-assets.com/3c14c08a80831be02509b107e69e8f2af77e4f9ba679c0f0b7fb7e34168fa834/image-png/Screenshot%202026-12-22%20at%205.42.20%E2%80%AFPM.png)
it's translated and rotated where I want it relative to origin but I had to learn about how to use the origin of the piece

![](https://fabricate.hackclub-assets.com/d1f8a7103cdf49c05aebc4fa4df8bdc450b005cc4cf96d90cbf699bb7453a525/image-png/Screenshot%202026-12-22%20at%205.54.54%E2%80%AFPM.png)
I want a trileg so I made this sketch (a line from origin 40mm out), then I use center to center slot which makes a nice rounded rectangle

![](https://fabricate.hackclub-assets.com/d696429f96322c1cbe59070e6c1486da2fed35b9b1e8c91e98c93c70132c3dd5/image-png/Screenshot%202026-12-22%20at%205.55.41%E2%80%AFPM.png)
Then I use extrude roughly 4mm up, then I use circular pattern to replicate it 3 times, very useful

![](https://fabricate.hackclub-assets.com/0b3dd87804b123646c50d4f975f1562feccf80a333183a75b3f43b09d03be1ae/image-png/Screenshot%202026-12-22%20at%205.56.45%E2%80%AFPM.png)

I originally had the board much higher but I translated it back down, now to make the vertical stand

I'm learning about the project feature to use the hole in the 3d design.

![](https://fabricate.hackclub-assets.com/93bb60f824e89ca401160315f83c6ba128b9bc1e0f239d51256879376e4de0e5/image-png/Screenshot%202026-12-22%20at%206.09.11%E2%80%AFPM.png)

I have a stand but it's lowkey not perfect

![](https://fabricate.hackclub-assets.com/8cc4215e763333eb9471d62b35ca03a1c985d563eb5b6b11f79e4f4aae8746c6/image-png/Screenshot%202026-12-22%20at%206.18.43%E2%80%AFPM.png)

I went back and changed it using sweep

I have to go back bc I accidentally made the M3 mount join with the PCB .step, now they're seperate bodies so I'm going to join the back stand and legs together

![](https://fabricate.hackclub-assets.com/050a01d45634ec8e043da470f8592df82286b70cbe407bbfb89f22641e33c262/image-png/Screenshot%202026-12-22%20at%206.27.35%E2%80%AFPM.png)

Here it is!! You can see I filleted where the PCB to the back stand, in case it covers any of the pads of the resistors

![](https://fabricate.hackclub-assets.com/f4929eaaf1b78ae9c73a4263dbea0a790db7805351c8b3f826c350d95604b17d/image-png/Screenshot%202026-12-22%20at%206.37.12%E2%80%AFPM.png)
Testing out how slicing it would look, I exported all of the files

**Total time spent: 1h 42m**
