# Neon Cassette — MP3 Player in a Cassette Shell

A portable MP3 player hidden inside a real 1980s audio cassette. Retro on the outside, digital on the inside.

Take a dead cassette from the 80s. Gut it. Fill it with modern electronics. Make it play digital music through headphones. The result: a device that looks like it time-traveled from an alternate 1985 — where cassettes had MP3 inside, but nobody told the designers.

No microcontroller. No code. Pure analog meets digital.

![Neon Cassette](assets/hero-cassette.png)

---

## What's Inside

| Component | Purpose |
|-----------|---------|
| **DFPlayer Mini** | MP3 decoder — reads MicroSD card, handles all audio |
| **Li-Po 3.7V 350mAh** | Flat cell, fits perfectly inside the cassette shell |
| **TP4056 (MicroUSB)** | Charging with overdischarge protection |
| **3.5mm audio jack** | Panel-mounted headphone output |
| **Tumbler switch** | Power on/off |
| **2x tactile buttons** | Volume up / volume down |
| **Cassette shell** | Authentic BKB Normal E0-120US housing |

**Total cost: ~820 RUB (~$9 USD)**

## How It Works

The DFPlayer Mini does all the heavy lifting — it reads MP3 files from the MicroSD card and outputs audio through the 3.5mm jack. No programming, no microcontroller, no firmware flashing.

Flip the switch, plug in headphones, press play.

## Pin Wiring (DFPlayer Mini)

```
VCC (+)  → TP4056 OUT+ (red wire)
GND (-)  → TP4056 OUT- (black wire)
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
6. **Test** everything before closing the shell
7. **Close** with original screws or small drops of superglue

## Music

Pre-loaded on the MicroSD card: curated 80s tracks. The label design matches the era — bold geometric shapes, neon colors, "80s music" branding.

## Gallery

![Internals](photos/neon-cassette-internals.jpg)

*Internal components visible through the transparent shell — DFPlayer Mini, LiPo battery, TP4056 charging module*

![Modified cassette](photos/neon-cassette-modified.jpg)

*Modified cassette with red PCB board, ready to close*

![Label design](photos/neon-cassette-label.jpg)

*"80s music?" — label design with lightning bolt sticker*

![Build](5271624631729199381.jpg)

*Build process — original cassette vs modified internals*

## Tools & Skills

- Hand soldering (through-hole)
- Component sourcing (AliExpress, local electronics shops)
- Dremel work for shell modification

## Contact

- Telegram: [@hitdata](https://t.me/hitdata)

## License

Proprietary. All rights reserved.
