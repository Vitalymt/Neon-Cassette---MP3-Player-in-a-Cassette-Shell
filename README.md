# 🎵 Neon Cassette — MP3 Player in a Cassette Shell

> A portable MP3 player hidden inside a real 1980s audio cassette.
> Retro on the outside, digital on the inside.

![Neon Cassette](assets/hero-cassette.png)

---

## The Idea

Take a dead cassette from the 80s. Gut it. Fill it with modern electronics. Make it play digital music through headphones.

The result: a device that looks like it time-traveled from an alternate 1985 — where cassettes had MP3 inside, but nobody told the designers.

No microcontroller. No code. Pure analog meets digital.

## What's Inside

| Component | Purpose |
|-----------|---------|
| **DFPlayer Mini** | MP3 decoder — reads MicroSD card, handles all audio |
| **Li-Po 3.7V 350mAh** | Flat cell, fits perfectly inside the cassette shell |
| **TP4056 (MicroUSB)** | Charging with overdischarge protection |
| **3.5mm audio jack** | Panel-mounted headphone output |
| **Tumbler switch** | Power on/off |
| **2× tactile buttons** | Volume up / volume down |
| **Blue LED stick** | Glows with the music volume |
| **BC547 transistor** | Drives the LED from audio signal |
| **1N4148 diode + 10μF cap** | Rectifies and smooths the audio signal |
| **Cassette shell** | Authentic BKB Normal E0-120US housing |

**Total cost: ~820₽ (~$9 USD)**

## How It Works

The DFPlayer Mini does all the heavy lifting — it reads MP3 files from the MicroSD card and outputs audio through the 3.5mm jack. No programming, no microcontroller, no firmware flashing.

The LED circuit is a simple transistor amplifier driven by the audio signal:

```
Audio Signal → 1N4148 → 10μF cap → 10kΩ resistor → BC547 base
BC547 collector → Blue LED → 100Ω resistor → +3.7V
BC547 emitter → GND
```

Flip the switch, plug in headphones, press play. The LED pulses with the music.

## Pin Wiring (DFPlayer Mini)

```
VCC (+)  → TP4056 OUT+ (red wire)
GND (−)  → TP4056 OUT− (black wire)
SPK_1    → Left channel → switch → headphones
SPK_2    → Right channel → switch → headphones
IO_1     → "Previous track" button → GND
IO_2     → "Next track" button → GND
```

## Build Notes

1. **Gut the cassette** — remove the tape reels and mechanism, keep the shell halves
2. **Dremel out** internal plastic ribs to fit the components
3. **Mount** DFPlayer and TP4056 on opposite sides of the shell
4. **Route** audio jack and tumbler to the cassette's original holes (top edge)
5. **Tuck** the flat Li-Po cell under the DFPlayer
6. **Solder** the LED circuit on a tiny piece of perfboard
7. **Test** everything before closing the shell
8. **Close** with original screws or small drops of superglue

## Music

Pre-loaded on the MicroSD card: curated 80s tracks. The label design matches the era — bold geometric shapes, neon colors, "480s music" branding.

## Gallery

| Photo | Description |
|-------|-------------|
| ![Hero](assets/hero-cassette.png) | AI-generated hero image — neon retro aesthetic |
| ![Build](5271624631729199381.jpg) | Build process — original cassette vs modified internals |

## Tools & Skills

- Hand soldering (through-hole)
- Basic circuit design (transistor amplifiers, power management)
- Component sourcing (AliExpress, local electronics shops)
- Dremel work for shell modification

---

**Vitaly Mitrofanov** — [@Vitalymt](https://github.com/Vitalymt)

*Every project starts with: "Can I build this?"*
