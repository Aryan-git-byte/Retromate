# RetroMate 🎮

heyy! this is **RetroMate**, my custom raspberry pi zero 2 w based handheld retro console.

---

## what it does

* runs retro games (nes / snes / gb / gba etc.)
* 3.5" SPI display (480x320)
* physical D-pad + ABXY + start/select
* I2S digital audio
* fully custom 3d printed enclosure

portable. clean. 

---

## development journey

### 🧠 idea phase


listed components:

* pi zero 2 w
* spi display
* lipo + tp4056
* max98357a audio amp
* tactile switches

goal: hand solder everything and make it fit inside a clean 3d printed shell.

---

### 🔌 schematic


buttons go directly to GPIO (internal pullups).
I2S for audio.
boost converter to feed 5V to the pi.


schematic done first.

---

### 🧱 enclosure design (fusion360)

this part took the most effort.

* designed main body
* aligned 10 buttons
* created speaker cutouts
* added screw posts
* reduced wall thickness to 3.6mm
* added fillets for ergonomics
* spent 1 hour just making the type-c hole correct 😭

button modals were tricky but they fit perfectly now.

length: **175mm**
thickness: around **30mm**

feels like a real handheld now.

---

## hardware architecture

### power flow

```
LiPo (3.7V)
   ↓
TP4056 (charging + protection)
   ↓
MT3608 boost → 5V
   ↓
Pi Zero 2 W
```

### audio

```
Pi I2S → MAX98357A → 8Ω speaker
```

### buttons

```
GPIO → tactile switch → GND
```

simple wiring. no overcomplication.

---

## BOM (v1.0)

### 🧠 core

* 1x Raspberry Pi Zero 2 W
* 1x 3.5" SPI TFT display
* 1x 32GB microSD

### 🔊 audio

* 1x MAX98357A I2S amp
* 1x 8Ω speaker

### 🔋 power

* 1x 3.7V 2000mAh LiPo
* 1x TP4056 (type-c)
* 1x MT3608 boost converter
* 1x SPST rocker switch

### 🎮 controls

* 10x 6×6mm tactile switches

total cost ≈ ₹5.5k–6k depending on GST + shipping.

---

## next steps


* assemble hardware
* configure retropie
* add side apps:

  * pomodoro timer
  * calculator
  * file manager
  * maybe mini utilities

---

this project is basically my attempt at building my own  console.

still more to improve, but design phase is complete.

next: bring it to life.

GG 🎮
