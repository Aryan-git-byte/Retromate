---
title: "RetroMate"
author: "TheMudGuy"
description: "A handheld retro gaming console based on Raspberry Pi Zero 2W — play NES, SNES, GB, GBA games plus side apps like pomodoro, calculator, and more"
created_at: "2026-02-07"
---

# February 7th: Project idea & initial planning

hi guys
so i have came up with a idea of handheld console on which we can do things like playing nes, snes, gb, gba games etc, do file operatiosn, musics, read books etc, and maybe some side quests too (who knows)😉

as of now i have came up with all the materials i'll be using that are:
- raspberry pi zero 2 w 
- a 3.5" TFT (spi based) display
- buttons
- a LiPo
- a tp4056
- MAX98357A board for audio
- speaker
- audio jack

and i m thinking to hand solder all the components, plan is simple, lay buttons on zero board, solder em, connect them with the board and connect tft and all , and fit them in 3d case. and then while writing the firmwares, along with the game we will add side quest apps such as pomodoro timers, alarms, calculators, and many mores.

open for suggestions btw

![RetroMate sketch](https://blueprint.hackclub.com/user-attachments/blobs/proxy/eyJfcmFpbHMiOnsiZGF0YSI6OTk2MTIsInB1ciI6ImJsb2JfaWQifX0=--d2550fc8b11cbd5c9af498b2250cba41a18cc33b/RetroMate.png)

**Total time spent: 1 hour**

# February 7th: Schematic done!

Here's the schematic i have completely connected all the pins, so this is the rough idea of the connection, and since this project doesnt requires a pcb , so our this side of work is complete next we will design the 3d case

![Schematic](https://blueprint.hackclub.com/user-attachments/blobs/proxy/eyJfcmFpbHMiOnsiZGF0YSI6OTk2MjUsInB1ciI6ImJsb2JfaWQifX0=--e387718eb81020fddc087e03744a8649fdabe31b/Schematic_RetroMate_2026-02-07.png)

**Total time spent: 4 hour**

# February 17th: Started the 3D case

so i started working on the case and this is how it looks as of now, the button allignment were kinda hard, so next i'll focus on ergonomics, module fittings, speakers etc

![case wip](https://blueprint.hackclub.com/user-attachments/blobs/proxy/eyJfcmFpbHMiOnsiZGF0YSI6MTA1OTQ5LCJwdXIiOiJibG9iX2lkIn19--de993c5c01207a09b9b5a25ce2279b9094ad8613/image.png)

**Total time spent: 1 hour**

# February 17th: Type-C cutout sketch — took a whole hour

the heck, dude this sketech took me 1 hr bruh, had to watch tutorial on how to add type c holes 🥲
i guess next is raspberry pi placement and yh pretty much thats it

![type c sketch 1](https://blueprint.hackclub.com/user-attachments/blobs/proxy/eyJfcmFpbHMiOnsiZGF0YSI6MTA1OTgyLCJwdXIiOiJibG9iX2lkIn19--0ed828440d3386293a936441ff6f5e72367b1295/image.png)
![type c sketch 2](https://blueprint.hackclub.com/user-attachments/blobs/proxy/eyJfcmFpbHMiOnsiZGF0YSI6MTA1OTgzLCJwdXIiOiJibG9iX2lkIn19--7a2013e5f3f9a3f50d3a2e81c728f4402934fb94/image.png)

**Total time spent: 1 hour**

# February 17th: Polishing — fillets, ergonomics & screw mounts

did some polishing and fillets, and place to fit screws
and also decreased the thickness, and added fillet, now this is ergonomically good and like a portable console

![polished case](https://blueprint.hackclub.com/user-attachments/blobs/proxy/eyJfcmFpbHMiOnsiZGF0YSI6MTA1OTk4LCJwdXIiOiJibG9iX2lkIn19--20e9c5da1cfd378095b99d1b54ccb9ab3a3bd484/image.png)

**Total time spent: 2 hour**

# February 18th: Button models done & everything fits!

Button models done:

![button model 1](https://blueprint.hackclub.com/user-attachments/blobs/proxy/eyJfcmFpbHMiOnsiZGF0YSI6MTA2NTg2LCJwdXIiOiJibG9iX2lkIn19--65c7864d45c7703f90447e0b304e0e35ed5ca9e6/image.png)
![button model 2](https://blueprint.hackclub.com/user-attachments/blobs/proxy/eyJfcmFpbHMiOnsiZGF0YSI6MTA2NTkzLCJwdXIiOiJibG9iX2lkIn19--f459a02f8456be1c5dd4a94ede45d9790da1b8e1/image.png)
![button model 3](https://blueprint.hackclub.com/user-attachments/blobs/proxy/eyJfcmFpbHMiOnsiZGF0YSI6MTA2NTk0LCJwdXIiOiJibG9iX2lkIn19--0348d2638cb6484ae2384b94b979b09696e09268/image.png)
![button model 4](https://blueprint.hackclub.com/user-attachments/blobs/proxy/eyJfcmFpbHMiOnsiZGF0YSI6MTA2NTk2LCJwdXIiOiJibG9iX2lkIn19--885e295f22b46d3b32028704f0e091c8435854e7/image.png)

and it fits perfectly too:

![fit check 1](https://blueprint.hackclub.com/user-attachments/blobs/proxy/eyJfcmFpbHMiOnsiZGF0YSI6MTA2NTY3LCJwdXIiOiJibG9iX2lkIn19--841d30babfa3bb3bdfbc1c1becbe30d6f24548fb/image.png)
![fit check 2](https://blueprint.hackclub.com/user-attachments/blobs/proxy/eyJfcmFpbHMiOnsiZGF0YSI6MTA2NTg1LCJwdXIiOiJibG9iX2lkIn19--1d1dcade200c401b87f827a97b3c50de9f4c669d/image.png)
![fit check 3](https://blueprint.hackclub.com/user-attachments/blobs/proxy/eyJfcmFpbHMiOnsiZGF0YSI6MTA2NjAwLCJwdXIiOiJibG9iX2lkIn19--d2ba02642abc77a03cade4b76b77b3d8c4786c1a/image.png)

So with this the whole design is completed and the schematic is already done, so the next i m going to push these to github and then submit for review

**Total time spent: 1 hours**

# February 18th: BOM done & added power switch

so while preparing BOM, i got to know that there is no main power switch so i added it and made the BOM:

![bom](https://blueprint.hackclub.com/user-attachments/blobs/proxy/eyJfcmFpbHMiOnsiZGF0YSI6MTA2NjQyLCJwdXIiOiJibG9iX2lkIn19--2cb19bcb42426a55ea75959f92ce0aebb465290c/image.png)

| Qty | Component | Link | Cost |
|-|-|-|-|
| 1 | Raspberry Pi Zero 2W | https://rees52.com/products/raspberry-pi-zero-2w-with-broadcom-bcm2710a1-processor-wi-fi-bluetooth | rs 2499 |
| 1 | 3.5" SPI TFT display | https://robu.in/product/3-5-touch-screen-lcd-raspberry-pi/ | rs 937 |
| 1 | MicroSD Card | https://robu.in/product/sandisk-micro-sd-sdhc-32gb-class-10-memory-card-with-adapter/ | rs 899 |
| 1 | MAX98357A I2S Amplifier Module | https://robu.in/product/smartelex-i2s-audio-breakout-max98357a/ | rs 171 |
| 1 | 8Ω Speaker | https://robu.in/product/0-5w-8ohm-trumpet-diameter-36mm/ | rs 28 |
| 1 | 3.7V LiPo Battery 2000mAh | sourced locally | approx rs 200-300 |
| 1 | TP4056 Charging Module | https://robu.in/product/tp4056-1a-li-ion-lithium-battery-charging-module-with-current-protection-type-c/ | rs 14 |
| 1 | MT3608 Boost Converter | https://robu.in/product/mt3608-2a-max-dc-dc-step-up-power-module-booster-power-module/ | rs 36 |
| 1 | SPST On/Off Power Switch | https://robu.in/product/spst-rocker-switch-pack-of-3/ | rs 14 |
| 1 | 6×6mm Tactile Push Button Switch | https://robu.in/product/6x6x5-tactile-push-button-switch/ | pack of 10 - rs 14 |

**Total time spent: 1 hour 30 min**

# May 2nd: Back at it — finalizing parts & updating 3D model

After a very long time, im back working on this project.
first of all i checked out the raspberry pi zero 2 w price online and searched for displays, finalizing this vendor for raspberry pi and the display:

![vendor rpi](https://fallout.hackclub.com/user-attachments/blobs/redirect/eyJfcmFpbHMiOnsiZGF0YSI6MTAzNjIsInB1ciI6ImJsb2JfaWQifX0=--8e1b79ff83ceb0a2cefb7ee3d9b76d8c1f93f75b/image.png)
![vendor display](https://fallout.hackclub.com/user-attachments/blobs/redirect/eyJfcmFpbHMiOnsiZGF0YSI6MTAzNjMsInB1ciI6ImJsb2JfaWQifX0=--c077457c6c74fa8bc8e09ba53f804ed93661723d/image.png)

and some peripherals for the 2W such as heat sink, a SD card, a micro usb cable and a micro hdmi to hdmi cable:

![peripherals 1](https://fallout.hackclub.com/user-attachments/blobs/redirect/eyJfcmFpbHMiOnsiZGF0YSI6MTAzNjQsInB1ciI6ImJsb2JfaWQifX0=--ceeb190ee6eedf96f5419ab95dabfcb1694fdb68/image.png)
![peripherals 2](https://fallout.hackclub.com/user-attachments/blobs/redirect/eyJfcmFpbHMiOnsiZGF0YSI6MTAzNjUsInB1ciI6ImJsb2JfaWQifX0=--5049b29b2c79a88902b9ab20e0c11b6fe32772f3/image.png)
![peripherals 3](https://fallout.hackclub.com/user-attachments/blobs/redirect/eyJfcmFpbHMiOnsiZGF0YSI6MTAzNjYsInB1ciI6ImJsb2JfaWQifX0=--3c61becd210f96baad0602007282572379897bc5/image.png)
![peripherals 4](https://fallout.hackclub.com/user-attachments/blobs/redirect/eyJfcmFpbHMiOnsiZGF0YSI6MTAzNjgsInB1ciI6ImJsb2JfaWQifX0=--49de8bc2d1ff7257572b941915263d6fa374962c/image.png)

which totals to 3381 inr which is approx 35 usd.

next i started by importing the display 3d cad and adding it in my 3d design:

![display in cad](https://fallout.hackclub.com/user-attachments/blobs/redirect/eyJfcmFpbHMiOnsiZGF0YSI6MTAzNzEsInB1ciI6ImJsb2JfaWQifX0=--676c19c282d4d915107ccbee082ecd4bc4ad7ef1/image.png)
![display in cad 2](https://fallout.hackclub.com/user-attachments/blobs/redirect/eyJfcmFpbHMiOnsiZGF0YSI6MTAzNzIsInB1ciI6ImJsb2JfaWQifX0=--3e300cd0f658f2669e2aea4d577a716b3d17e7a7/image.png)

along with the 2W. then after doing this i started by importing the model of the switch and adding buttons on top of it then placing them in position, after that i thought of using zeroboard to secure the buttons in the 3d model but then i chose 3d printed support for buttons too which looks like this:

![button support](https://fallout.hackclub.com/user-attachments/blobs/redirect/eyJfcmFpbHMiOnsiZGF0YSI6MTAzNzMsInB1ciI6ImJsb2JfaWQifX0=--c40313fe9c8ce9800d4a72e073b7e804064ec10e/image.png)

Timelapse: https://public.lapse-hackclub.link/timelapses/iGcd2RtZ-f-I/timelapse-iGcd2RtZ-f-I.mp4

**Total time spent: 1 hours 19 min**
