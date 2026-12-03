# Optical Fibre Cable (OFC): Concepts Guide

A slide-by-slide study companion for the presentation *"OFC: Fundamentals to Practice"*.

*Each slide now opens with a narration script, and every core topic has an explanation. Updated for the 18-slide version: the basic working principle is split into three slides (Transmitter, Fibre, Receiver) and fibre classification into three slides (By Modes, By Index Profile, By Material).*

**How to use this guide**
- **New abbreviations on this slide** is a table at the top of each slide. Each abbreviation is defined only once, on the first slide where it appears, with its full form and a plain-words meaning. Read it first. If a later slide uses an abbreviation you forget, check Appendix A (A to Z). In the explanations, the full form is also given in brackets the first time it appears.
- **Narration** is a spoken script for each slide: short sentences, one idea at a time, built to hold attention. Rehearse it aloud and put it in your own words.
- **Core topics (explained)** are the points that appear on the slide, each with an explanation so you understand the *why* behind it. Know these well.
- **Related topics** are the supporting ideas. Read these so you can answer follow-up questions.
- **Key numbers** are quick-reference values worth memorising (treat them as typical values; always check the datasheet or standard for exact figures).
- **Likely questions** help you rehearse short, confident answers.

> Tip: OFC is **Layer 1 (Physical layer)** of the OSI model. Many "network problems" at higher layers start here.

---

## Table of Contents

1. [Title](#slide-1-title)
2. [Why Fibre?](#slide-2-why-fibre)
3. [The Basic Working Principle (1/3): LED - Electrical to Light](#slide-3-the-basic-working-principle-13-led---electrical-to-light)
4. [The Basic Working Principle (2/3): Fibre - Total Internal Reflection](#slide-4-the-basic-working-principle-23-fibre---total-internal-reflection)
5. [The Basic Working Principle (3/3): Photodiode - Light to Electrical](#slide-5-the-basic-working-principle-33-photodiode---light-to-electrical)
6. [Fibre Classification (1/3): By Number of Modes](#slide-6-fibre-classification-13-by-number-of-modes)
7. [Fibre Classification (2/3): By Refractive-Index Profile](#slide-7-fibre-classification-23-by-refractive-index-profile)
8. [Fibre Classification (3/3): By Material](#slide-8-fibre-classification-33-by-material)
9. [Cable Construction and Types](#slide-9-cable-construction-and-types)
10. [Connectors, Splices and Passive Components](#slide-10-connectors-splices-and-passive-components)
11. [Transceivers and Optical Equipment](#slide-11-transceivers-and-optical-equipment)
12. [Optical Link Budget](#slide-12-optical-link-budget)
13. [WDM Basics](#slide-13-wdm-basics)
14. [Topologies and Redundancy](#slide-14-topologies-and-redundancy)
15. [Installation, Testing and Commissioning](#slide-15-installation-testing-and-commissioning)
16. [Monitoring and Troubleshooting](#slide-16-monitoring-and-troubleshooting)
17. [Planning a New Network and Procurement](#slide-17-planning-a-new-network-and-procurement)
18. [Future Trends and Key Takeaways](#slide-18-future-trends-and-key-takeaways)
19. [Appendix A: Glossary of Abbreviations and Terms](#appendix-a-glossary-of-abbreviations-and-terms)
20. [Appendix B: Standards Cheat Sheet](#appendix-b-standards-cheat-sheet)
21. [Appendix C: Suggested Learning Order](#appendix-c-suggested-learning-order)

---

## Slide 1: Title

### New abbreviations on this slide (read first)

| Abbreviation | Full form | In plain words |
|---|---|---|
| **OFC** | Optical Fibre Cable | Cable of thin glass strands that carries data as light |
| **WDM** | Wavelength Division Multiplexing | Many wavelengths (colours) on one fibre pair |
| **SDH** | Synchronous Digital Hierarchy | Telecom transport standard with built-in protection switching |
| **OTN** | Optical Transport Network | Standard way to carry data over wavelengths in transport networks |
| **FTTH** | Fibre To The Home | Fibre all the way to a customer's premises |

### Narration (what you say)
> Every message you have ever sent. Every video you have ever streamed. Every machine that has ever received a command over a network. At some point, all of it became light.
>
> Today, I want to follow the journey of one single bit. It starts as a tiny pulse of electricity. It becomes a flash of light. It races through a strand of glass thinner than a human hair. And then it becomes electricity again.
>
> That strand of glass is the optical fibre cable. It is the quiet foundation under almost every modern network. We rarely see it. But when it fails, everything above it fails too.
>
> I'm new to this team, so I did what I always do: I started at the foundation. Let me show you what I learned, from the physics to the practical, and why it matters when we design, buy and run networks.
>
> *Bridge to next slide:* So first, a simple question: why fibre at all?

### Core topics (explained)
- **What OFC (Optical Fibre Cable) is:** a cable containing thin strands of glass (or plastic) that carry data as pulses of light.
  - **Explanation:** each strand is about as thin as a human hair. Data (1s and 0s) is turned into flashes of light at one end and read back at the other. The "cable" is the protective package around one or many strands so they survive ducts, trenches, poles and racks.
  - **Think of it as:** a tiny glass pipe that carries light instead of water.
- **Scope of the talk:** fundamentals first, then practical design, installation, testing and procurement.
  - **Explanation:** the talk moves from *how it works* (light, glass, types), to *what it is made of* (cables, connectors, transceivers), to *how to use it* (link budget, WDM, topologies, installation, troubleshooting, buying).
  - **Why this order:** understanding the physics makes the practical rules (bend radius, cleaning, margins) make sense instead of feeling like a list to memorise.

### Related topics
- OFC's place in the network stack: physical medium beneath Ethernet, SDH/OTN (Synchronous Digital Hierarchy / Optical Transport Network) and other technologies.
- Where fibre is used: long-haul and metro networks, campus backbones, data centres, FTTH (Fibre To The Home), industrial and sensing networks.

### Likely questions
- *"What is your goal with this topic?"* To build clear fundamentals so I can contribute to design, procurement and operations.

---

## Slide 2: Why Fibre?

### New abbreviations on this slide (read first)

| Abbreviation | Full form | In plain words |
|---|---|---|
| **1G, 10G, 400G, 1.6T** | Gigabit / Terabit per second | Shorthand for link speed: 10G = 10 Gbps, 1.6T = 1.6 Tbps |
| **dB** | decibel | Relative power ratio; 3 dB is about half or double, 10 dB is 10x |
| **km** | kilometre | 1000 metres |
| **nm** | nanometre | One-billionth of a metre; used for wavelength |
| **EMI** | Electromagnetic Interference | Electrical noise from motors, power lines, radio, lightning |
| **DAC** | Direct Attach Copper | Short copper cable with plugs built in (a few metres) |
| **Cat6 / Cat6a** | Category 6 / 6a | Twisted-pair copper network cable (100 m limit) |
| **OTDR** | Optical Time-Domain Reflectometer | Instrument that sends pulses and reads echoes to map the fibre |
| **PoE** | Power over Ethernet | Power delivered over copper network cable (not possible over fibre) |

### Narration (what you say)
> For over a century, we sent signals as electricity through copper. And copper did a wonderful job. But ask copper for more speed, or more distance, and it starts to struggle.
>
> Signals fade. Noise creeps in. A motor starts up, a power cable runs past, lightning strikes nearby, and the data is corrupted.
>
> Fibre plays by different rules. It carries light. Light does not care about electrical noise. Light barely fades over kilometres. And one thin cable can carry more data than a bundle of copper as thick as your arm.
>
> Here's my favourite part. The glass you install today can carry 1 gigabit now, and 800 gigabit later. You don't replace the cable. You upgrade the ends. That is the best kind of investment.
>
> *Bridge to next slide:* But how can a glass thread carry light for kilometres? Let's follow one bit through three steps: the transmitter, the fibre, and the receiver.

### Core topics (explained)
- **Very high bandwidth:** capacity is limited by the equipment at the ends, not by the glass.
  - **Explanation:** the same cable can run 1G today and 100G or 400G tomorrow after swapping optics. Copper cables hit physical limits (signal loss and crosstalk) much sooner as speeds rise.
  - **Example:** a single fibre pair with WDM can carry several terabits per second.
- **Low signal loss over long distances:** about 0.2 dB/km at 1550 nm.
  - **Explanation:** 0.2 dB/km means that after 10 km the signal has lost only about 2 dB (roughly a third of its power gone). Copper Ethernet needs a repeater or switch every 100 m.
  - **Why it matters:** longer links with fewer active devices means less cost and fewer points of failure.
- **Immune to electromagnetic interference (EMI):** glass does not conduct electricity.
  - **Explanation:** motors, power cables, radio transmitters and lightning induce noise in copper, but cannot affect light inside glass. There are also no ground loops, and no electrical path between buildings.
  - **Why it matters:** fibre is the safe choice in electrically noisy environments and between buildings.
- **More secure and lighter than copper:**
  - **Explanation:** fibre does not radiate signal outward like copper, so tapping needs physical access and usually causes a measurable loss. A fibre cable is also far thinner and lighter than a copper cable of equal capacity, so ducts and trays hold more.
  - **Be balanced:** fibre is not "unhackable" (a skilled attacker with access can tap it), and for very short in-rack links, copper (DAC) is often cheaper.

### Related topics
- **Electrical isolation:** no ground loops, no lightning or high-voltage path between buildings.
- **Distance comparison:** copper Ethernet (Cat6/6a) is limited to **100 m**; fibre ranges from 100 m to 80+ km without amplification.
- **Trade-offs (be balanced):**
  - Optics and test tools cost more than copper equivalents.
  - Glass is fragile at tight bends; connectors need cleaning.
  - Needs specialised skills (splicing, OTDR testing).
  - Cannot carry power (PoE is not possible over fibre).

### Key numbers
| Property | Copper (Cat6a) | Fibre (single-mode) |
|---|---|---|
| Typical max distance | 100 m | 10 km to 80+ km (more with amplifiers) |
| Typical speeds | up to 10G | 10G to 800G+ |
| EMI affected | Yes | No |
| Carries power | Yes (PoE) | No |

### Likely questions
- *"Is fibre always better than copper?"* No. For short, low-cost links within a rack, copper (DAC or Cat6a) is often cheaper and simpler. Fibre wins on distance, speed and isolation.

---

## Slide 3: The Basic Working Principle (1/3): LED - Electrical to Light

> **Progress strip:** **Transmitter** → Fibre → Receiver

### New abbreviations on this slide (read first)

| Abbreviation | Full form | In plain words |
|---|---|---|
| **LED** | Light-Emitting Diode | Cheap, wide-beam light source for short, slow links |
| **Mbps** | megabits per second | Million bits per second |
| **VCSEL** | Vertical-Cavity Surface-Emitting Laser | Low-cost 850 nm laser for multimode links |
| **DFB** | Distributed Feedback laser | Laser with a built-in grating giving a very narrow, stable wavelength; used for single-mode |
| **EML** | Externally Modulated Laser | Steady laser plus a separate modulator for a cleaner high-speed signal |
| **PAM4** | 4-level Pulse Amplitude Modulation | Signalling with 4 light levels (2 bits per symbol) |
| **xGBASE-yy** | Ethernet naming code | Speed + BASE (baseband) + reach/medium, e.g. 10GBASE-LR = 10 Gbps, Long Reach; 100BASE-FX = 100 Mbps over fibre |
| **µm** | micrometre (micron) | One-millionth of a metre; used for fibre size |
| **NRZ** | Non-Return-to-Zero | Signalling with 2 levels (1 bit per symbol) |
| **FEC** | Forward Error Correction | Extra data that lets the receiver fix errors itself |
| **DWDM** | Dense Wavelength Division Multiplexing | Tightly packed channels (40-96+); long haul; higher cost |
| **TEC** | Thermoelectric Cooler | Small heater/cooler that keeps a laser at a stable temperature |
| **Tx** | Transmit | Sending side of a link |
| **dBm** | decibel-milliwatt | Absolute power; 0 dBm = 1 mW |
| **LR** | Long Reach | Optics for about 10 km on single-mode |

### Narration (what you say)
> Every journey starts with a spark. Inside the small module plugged into a switch is a tiny light source, and it has one job: turn on, turn off. On, off. Billions of times every second.
>
> Think of Morse code with a flashlight. Light is a one. Dark is a zero. Except no human could blink fast enough. On a 10-gigabit link, that light flickers ten billion times a second.
>
> There are two kinds of light source. The LED: simple, cheap, a wide soft beam, like a lamp. And the laser: a thin, focused, powerful beam, like a pointer. The LED is fine for short, slow links. For speed and distance, we need the laser.
>
> Same idea, different tools. The light source you choose decides how far and how fast your data can go.
>
> *Bridge to next slide:* Now the light is created. Where does it go? Into a strand of glass.

### Core topics (explained)
- **Electrical to optical to electrical:** the overall idea of every fibre link.
  - **Explanation:** servers, switches and routers work with electrical signals, but glass carries only light. So each end of a link has a converter. The data itself does not change; only its form does.
  - **Think of it as:** a translator at each end of a phone call. The conversation is the same; the language on the wire is different.
- **Electrical signal drives a light source (the transmitter's job):**
  - **Explanation:** a driver circuit takes the electrical bit stream and rapidly switches the light source on and off, or between brightness levels. This is called modulation.
  - **Example:** a 10G link switches the light about 10 billion times per second.
- **LED (Light-Emitting Diode): low cost, wide beam, suited to multimode:**
  - **Explanation:** an LED spreads light in a wide cone with a broad range of wavelengths. Only part of it enters a small core, and it switches relatively slowly. That is fine for short, slow, multimode links (e.g. legacy 100 Mbps fibre Ethernet) but not for modern speeds.
  - **Why it is cheap:** simple device, no precise beam control.
- **Laser (VCSEL / DFB): narrow beam, higher speed, longer reach:**
  - **Explanation:** a laser gives a narrow, focused beam of nearly one wavelength. It couples efficiently into a tiny core, switches extremely fast, and puts out more power. VCSELs (850 nm) are low-cost lasers for multimode; DFB/EML (Distributed-Feedback / Externally Modulated Laser) lasers (1310/1550 nm) are used for single-mode long reach.
  - **Why it matters:** a narrow wavelength also means less chromatic dispersion, so pulses stay sharper over distance.
- **Light switched on and off (modulated) to carry bits:**
  - **Explanation:** brighter light means 1 and dimmer or no light means 0 (on-off keying). Modern high-speed links use more levels (PAM4: 4 levels, 2 bits per symbol) to carry more data per flash.
  - **Think of it as:** a flashlight code, with extremely precise timing.

### Related topics
- **Comparison of light sources:**

| Source | Typical fibre | Wavelength | Spectral width | Typical speed | Cost | Typical use |
|---|---|---|---|---|---|---|
| LED | Multimode | 850 / 1300 nm | wide (30-100 nm) | up to about 100-200 Mbps | lowest | legacy and short links (e.g. 100BASE-FX) |
| VCSEL | Multimode | 850 nm | narrow (about 1 nm) | 10G to 100G+ (per lane 25G+) | low | data-centre short reach |
| DFB / EML laser | Single-mode | 1310 / 1550 nm | very narrow | 10G to 400G+ (per lane up to 100G) | higher | campus, metro, long-haul |

- **Why LEDs are not used with single-mode fibre:** a wide beam cannot be focused into a 9 µm core, so very little light would couple in.
- **Direct vs external modulation:**
  - *Direct:* the laser's drive current is switched (simple, cheap, some wavelength "chirp").
  - *External:* a steady laser plus a separate modulator (EML, Mach-Zehnder) gives a cleaner signal for higher speed and longer reach.
- **NRZ (Non-Return-to-Zero) vs PAM4 (4-level Pulse Amplitude Modulation):** NRZ uses 2 light levels (1 bit per symbol); PAM4 uses 4 levels (2 bits per symbol) and is common for 50G per lane and above. PAM4 is more sensitive to noise, so it relies on forward error correction (FEC).
- **Bias current and extinction ratio:** the laser is kept slightly above its threshold so it can switch quickly; the ratio between the "1" and "0" power levels is the extinction ratio.
- **Temperature control:** laser wavelength and output drift with temperature; DWDM (Dense Wavelength Division Multiplexing) lasers use thermoelectric coolers (TEC) to stay on their assigned wavelength.
- **Speed limit:** the source must switch faster than one bit period; this is one reason LEDs top out at low speeds.
- **Where it lives:** the transmitter sits inside the transceiver module (Slide 11), and its minimum Tx power is a key input to the link budget (Slide 12).
- **Light is invisible:** 850, 1310 and 1550 nm are all infrared. Never look into a live fibre or port; transceivers are usually Class 1 laser products, but treat all as hazardous.

### Key numbers
| Item | Typical value |
|---|---|
| Tx power, LED into multimode | about -20 dBm |
| Tx power, VCSEL | about -5 to +2 dBm |
| Tx power, 10GBASE-LR (DFB) | about -8 to +0.5 dBm |
| Wavelength windows | 850, 1310, 1550 nm |

### Likely questions
- *"Why use lasers instead of LEDs?"* Lasers switch faster, give a narrow clean beam and higher power, so they support higher speeds and longer distances.
- *"What is modulation?"* Changing the light (on/off or between levels) so that it represents data.
- *"Can I see the light?"* No. It is infrared, which is why safety practices matter.

---

## Slide 4: The Basic Working Principle (2/3): Fibre - Total Internal Reflection

> **Progress strip:** Transmitter → **Fibre** → Receiver

### New abbreviations on this slide (read first)

| Abbreviation | Full form | In plain words |
|---|---|---|
| **TIR** | Total Internal Reflection | Effect that keeps light bouncing inside the fibre core |
| **µs** | microsecond | One-millionth of a second |
| **NA** | Numerical Aperture | How wide a cone of light the fibre can accept |
| **G.652 etc.** | ITU-T G.652 / G.654 / G.655 / G.657 | ITU-T numbers for single-mode fibre types (G.657 A1/A2 = bend-insensitive grades) |
| **PMD** | Polarisation Mode Dispersion | Pulse spreading because two light polarisations travel at slightly different speeds |
| **OM1** | Optical Multimode grade 1 | Legacy 62.5 µm multimode fibre |
| **ps/(nm·km)** | picoseconds per nanometre per kilometre | Unit of chromatic dispersion |

### Narration (what you say)
> Now the light enters the glass. A strand about as thin as a hair. And here's the magic: the light never leaves.
>
> Why? Because the fibre has two layers of glass. The centre, called the core, and the layer around it, the cladding. They look almost identical. But the core is slightly denser to light than the cladding.
>
> That tiny difference creates a perfect mirror. Like looking up from under water at the surface of a pool: at a shallow angle, you see a mirror. Light hits the boundary and bounces back. Again and again. Millions of times, over many kilometres. We call it total internal reflection.
>
> And it's quick. Light covers one kilometre of glass in about five microseconds.
>
> *Bridge to next slide:* After all those bounces, the light arrives at the far end, weaker but intact. Let's see how the receiver catches it.

### Core topics (explained)
- **Total internal reflection (TIR) keeps light in the core:**
  - **Explanation:** when light travelling in a denser material meets a less dense material at a shallow angle, it does not pass through. It reflects completely, with almost no loss. A fibre uses this effect continuously along its length, so it needs no mirror coating.
  - **Analogy:** looking up at the surface of a swimming pool from underwater. At a shallow angle it acts like a mirror.
- **Core has a higher refractive index than cladding:**
  - **Explanation:** refractive index tells how much a material slows light compared with a vacuum. Core is about 1.468 and cladding about 1.462, a difference of less than 1%. That small difference is enough to create TIR (Total Internal Reflection).
  - **Side fact:** light in glass moves at roughly two-thirds of its vacuum speed (about 200,000 km/s), which is why fibre delay is about 5 µs per km.
- **Light beyond the critical angle reflects back into the core:**
  - **Explanation:** TIR only happens if the ray meets the boundary at an angle greater than the critical angle (about 85° from the normal for these indices). In practice this means only rays travelling within about 5° of the fibre axis are guided. Rays that enter at too steep an angle, or are pushed past it by a sharp bend, escape into the cladding.
  - **Why it matters:** this is exactly why tight bends cause loss and why bend radius rules exist.
- **Layers: core, cladding, coating:**
  - **Explanation:** the core carries the light (9 µm in single-mode, 50 µm in multimode). The cladding (125 µm) is also glass but with a slightly different composition, which confines the light. The coating (250 µm, a polymer) protects the glass from scratches and moisture; it plays no optical role.
  - **Scale:** a human hair is about 70-100 µm, so the 125 µm glass is close to hair thickness and the single-mode core is a fraction of that.

### Related topics
- **Refractive index:** how much a material slows light. Typical single-mode fibre: core about 1.468, cladding about 1.462. A difference of under 1% is enough.
- **Snell's law and critical angle:** the physics behind TIR. For these values the critical angle is about 85° from the boundary's normal, meaning only rays travelling within roughly 5° of the fibre axis are guided.
- **Numerical aperture (NA) and acceptance angle:** how wide a cone of light the fibre can capture at its input. Multimode fibre has larger NA than single-mode.
- **Step-index vs graded-index:** in step-index fibre, the index changes abruptly at the boundary; in graded-index fibre (typical multimode), the index falls smoothly from the centre, so different paths arrive closer together in time.
- **Modes:** each allowed light path is a "mode". Single-mode fibre (9 µm core) carries one; multimode (50 µm core) carries many (see Slides 6-7).
- **Why bending matters:** a sharp bend changes the angle of the light so it may exceed the critical angle and leak out (macrobend loss). Tiny pressure bumps cause microbends. This is why bend radius rules exist, and why bend-insensitive fibre (G.657) is used for tight patching.
- **Why signals weaken (attenuation):**
  - Absorption by impurities in the glass
  - Rayleigh scattering (dominant in modern fibre)
  - Bending losses
  - Connector and splice losses
- **Why pulses spread (dispersion):**
  - *Modal dispersion* (multimode only: different paths, different travel times)
  - *Chromatic dispersion* (different wavelengths travel at different speeds)
  - *Polarisation mode dispersion, PMD (Polarisation Mode Dispersion)* (two polarisations travel at slightly different speeds)
  - Dispersion limits the speed x distance product.
- **Low-loss windows:** 850 nm, 1310 nm (near-zero chromatic dispersion in standard fibre) and 1550 nm (lowest attenuation).
- **Glass, not plastic:** telecom and data-centre fibre is silica glass; plastic optical fibre exists but is for very short, low-speed links.

### Key numbers
| Layer | Single-mode | Multimode |
|---|---|---|
| Core | about 9 µm | 50 µm (62.5 µm in old OM1) |
| Cladding | 125 µm | 125 µm |
| Coating | 250 µm | 250 µm |

*For scale: a human hair is about 70-100 µm thick.*

| Item | Typical value |
|---|---|
| Attenuation at 1310 nm | about 0.35 dB/km |
| Attenuation at 1550 nm | about 0.2 dB/km |
| Chromatic dispersion at 1550 nm (G.652) | about 17 ps/(nm·km) |

### Likely questions
- *"Why doesn't the light leak out?"* Because of total internal reflection at the core-cladding boundary.
- *"Why does a tight bend cause loss?"* The light hits the boundary at an angle that no longer satisfies TIR, so part of it escapes into the cladding.
- *"What is dispersion?"* Light pulses spread out as they travel, eventually overlapping and causing errors.

---

## Slide 5: The Basic Working Principle (3/3): Photodiode - Light to Electrical

> **Progress strip:** Transmitter → Fibre → **Receiver**

### New abbreviations on this slide (read first)

| Abbreviation | Full form | In plain words |
|---|---|---|
| **PIN** | P-Intrinsic-N photodiode | Standard, low-noise photodiode named for its three layers |
| **APD** | Avalanche Photodiode | Photodiode with internal gain; more sensitive, needs higher voltage |
| **TIA (amplifier)** | Transimpedance Amplifier | Receiver amplifier that turns the tiny photodiode current into a voltage |
| **CDR** | Clock and Data Recovery | Circuit that rebuilds timing and decides 0 or 1 for each bit |
| **InGaAs** | Indium Gallium Arsenide | Semiconductor used for photodiodes at 1310/1550 nm |
| **BER** | Bit Error Rate | Fraction of received bits that are wrong |
| **DSP** | Digital Signal Processing | Chip-based maths that cleans up a received signal |
| **Rx** | Receive | Receiving side of a link |
| **ER** | Extended Reach | Optics for about 40 km |
| **ZR** | Z Reach | Longest standard class, about 80 km and beyond (the Z has no formal expansion) |
| **Si** | Silicon | Semiconductor used for photodiodes at 850 nm |

### Narration (what you say)
> At the far end, a whisper arrives. After kilometres of glass, the light is much fainter than when it left.
>
> A photodiode catches it. Every photon that lands knocks electrons loose, and that tiny current is a copy of the light pattern. Light becomes electricity again.
>
> The current is minuscule, so an amplifier boosts it, and the electronics rebuild clean ones and zeros.
>
> To the server at the other end, it's as if the signal never left home. All that travel through glass is invisible. That's elegant engineering.
>
> Remember one term: receiver sensitivity. It's the faintest light the receiver can still understand. It will matter a lot when we calculate link budgets.
>
> *Bridge to next slide:* So that's the full path: transmitter, fibre, receiver. Now let's look at the fibre itself, because not all fibres are the same. We can classify them three ways.

### Core topics (explained)
- **Photodiode converts incoming light into electrical current:**
  - **Explanation:** a photodiode is a semiconductor in which arriving photons free electrons, creating a current proportional to the light power. The pattern of bright and dim pulses becomes the same pattern in current.
  - **Think of it as:** a solar cell, but built to react extremely fast to very faint light.
- **PIN (P-Intrinsic-N photodiode) diode: simple, short to medium reach:**
  - **Explanation:** the standard receiver (named for its P-Intrinsic-N layers). It is low-noise, low-cost and needs low bias voltage, and is used on most short and medium links.
- **APD (Avalanche Photodiode): more sensitive, suited to longer reach:**
  - **Explanation:** an avalanche photodiode multiplies each freed electron into many through internal gain, so it can detect much fainter light. The trade-off is higher bias voltage, extra noise, temperature sensitivity and higher cost.
  - **When used:** long-reach optics where the received light is very weak.
- **Amplifier (TIA) restores a clean electrical signal:**
  - **Explanation:** the photocurrent is tiny (microamps or less). A transimpedance amplifier turns it into a usable voltage, followed by further amplification and clock-and-data recovery circuits that decide each bit is a 0 or a 1 and rebuild the timing.
- **Receiver sensitivity sets the minimum usable optical power:**
  - **Explanation:** sensitivity is the weakest light level at which the receiver still decodes data within an acceptable error rate. For example, a 10GBASE-LR receiver needs roughly -14 dBm. It is the second half of the link budget: the transmitter sets the maximum power, the receiver sets the minimum.
  - **Watch out for the opposite problem:** too much light overloads a receiver, so short links with long-reach optics may need an attenuator.

### Related topics
- **Receiver chain:** fibre → photodiode → TIA → limiting/linear amplifier → clock and data recovery (CDR) → decision circuit → electrical bits.
- **Clock and data recovery:** rebuilds the timing from the incoming signal and decides whether each bit is 0 or 1.
- **Materials:** silicon photodiodes work at 850 nm; InGaAs (or germanium) photodiodes are needed for 1310/1550 nm.
- **Responsivity:** how much current is produced per unit of optical power (amps per watt).
- **Noise and dark current:** unwanted current present even without light; limits how weak a signal can be detected.
- **Sensitivity vs overload:** too little power causes errors; too much power saturates the receiver. Both limits are in the datasheet, so short links with long-reach optics may need an attenuator.
- **BER (bit error rate) and FEC:** sensitivity is defined at a target BER (Bit Error Rate). Forward error correction lets a receiver tolerate a worse raw error rate.
- **Eye diagram:** an oscilloscope view of many bits overlaid; a wide-open "eye" means a clean signal, a closed eye means errors.
- **Coherent receivers:** used in long-haul DWDM; they detect phase and amplitude and use digital signal processing (DSP) to correct dispersion and noise.
- **Where it lives:** the receiver is inside the same transceiver module as the transmitter (Slide 11); its sensitivity defines the power budget used in Slide 12.
- **Putting the three slides together:**

```
Electrical bits ─► Driver ─► LED / Laser ─► Fibre (TIR) ─► Photodiode ─► TIA ─► Electrical bits
                 └──────── Transmitter ────────┘   Fibre   └────────── Receiver ──────────┘
```

### Key numbers
| Item | Typical value |
|---|---|
| Rx sensitivity, 10GBASE-LR | about -14 dBm |
| Rx overload, 10GBASE-LR | about +0.5 dBm |
| Rx sensitivity, long-reach (ER/ZR) with APD or coherent | about -20 dBm or better |
| Photodiode material | Si (850 nm), InGaAs (1310/1550 nm) |

### Likely questions
- *"PIN or APD?"* PIN for most short and medium links (simple and cheap). APD when you need the extra sensitivity for longer reach.
- *"What does receiver sensitivity mean?"* The weakest light level at which the receiver can still decode data within the allowed error rate.
- *"Why is there an amplifier after the photodiode?"* The photocurrent is extremely small, so it must be amplified before the electronics can read it.

---

## Slide 6: Fibre Classification (1/3): By Number of Modes

> **Progress strip:** **By Modes** → By Index Profile → By Material

### New abbreviations on this slide (read first)

| Abbreviation | Full form | In plain words |
|---|---|---|
| **OS1** | Optical Single-mode grade 1 | Single-mode fibre in indoor tight-buffered cable; higher loss (about 1 dB/km max) |
| **OS2** | Optical Single-mode grade 2 | Single-mode fibre in outdoor/long-distance cable; low loss (about 0.4 dB/km max) |
| **OM3** | Optical Multimode grade 3 | Laser-optimised 50 µm multimode; 10G to 300 m |
| **OM4** | Optical Multimode grade 4 | Higher-bandwidth 50 µm multimode; 10G to 400 m |
| **OM5** | Optical Multimode grade 5 | Wideband multimode that supports multi-wavelength (SWDM) use |
| **OM** | Optical Multimode | Prefix for multimode fibre grades (OM1 to OM5) |
| **SWDM** | Shortwave Wavelength Division Multiplexing | Multiple wavelengths around 850-953 nm on OM5 fibre |
| **MMF** | Multimode Fibre | Fibre with a 50 µm core and many light paths; used for short distances |
| **SMF** | Single-Mode Fibre | Fibre with a ~9 µm core and one light path; used for long distances |
| **MFD** | Mode Field Diameter | Effective width of the light beam inside single-mode fibre |
| **OM2** | Optical Multimode grade 2 | Legacy 50 µm multimode fibre |
| **ITU-T** | International Telecommunication Union, Telecommunication Standardization Sector | Defines fibre types such as G.652 |

### Narration (what you say)
> Here's the thing about fibre. It comes in two personalities.
>
> The first has a core so narrow, about nine microns, that light has exactly one road to travel. We call it single-mode. One road, no traffic, no jams. It goes the distance.
>
> The second has a wider core, 50 microns. Light can take hundreds of different routes. We call it multimode. It's easier and cheaper to work with, but the arrivals get jumbled, so it only works over shorter distances.
>
> Think of single-mode as a marathon on a single track. Multimode is a crowd leaving a stadium. Everyone gets out, but not at the same time.
>
> My rule of thumb: inside a room or building, multimode can work. Between buildings or sites, single-mode.
>
> *Bridge to next slide:* Can we make that crowd leave the stadium in an orderly way? Engineers found a clever trick. It's all in the refractive index profile.

### Core topics (explained)
- **Mode = a distinct path light can take in the core:**
  - **Explanation:** light travels as a wave, and only certain patterns of that wave can fit inside the core. Each allowed pattern is a mode. A simple way to picture it is as a separate path through the glass.
  - **Why it matters:** different paths take slightly different times, which blurs pulses.
- **Single-mode (OS1/OS2): 9 µm core, one path, long distance:**
  - **Explanation:** the core is so small that only one mode is supported, so there is no modal dispersion. Pulses stay sharp, allowing very high speeds over tens or hundreds of kilometres. The optics need precise lasers and connectors, which is why they cost more.
- **Multimode (OM3/OM4/OM5): 50 µm core, many paths, short reach:**
  - **Explanation:** the wider core supports hundreds of modes. It is easier to align and works with low-cost 850 nm VCSEL optics. But modal dispersion limits reach (for example 10G over 300-400 m on OM3/OM4).
  - **OM (Optical Multimode) generations:** OM3 (Optical Multimode grade 3) and OM4 (Optical Multimode grade 4) are standard for data halls; OM5 (Optical Multimode grade 5) adds support for multiple wavelengths (SWDM).
- **Wavelengths: 850 nm (MMF), 1310/1550 nm (SMF):**
  - **Explanation:** these are low-loss "windows" of glass. 850 nm suits cheap VCSELs for multimode; 1310 nm has near-zero chromatic dispersion in standard single-mode; 1550 nm has the lowest attenuation and suits long reach and WDM.
- **Inside a building: MMF (Multimode Fibre) possible; between buildings/sites: SMF (Single-Mode Fibre):**
  - **Explanation:** this is a practical rule of thumb. Short in-building runs can use cheaper multimode optics; anything long, between sites, or that must last through speed upgrades should be single-mode. Many new builds choose single-mode everywhere because the optics price gap has narrowed.
  - **Never mix:** do not connect single-mode to multimode in one link.

### Related topics
- **Why the core size matters:** a 9 µm core is so narrow that only one path fits at the operating wavelength; a 50 µm core is wide enough for hundreds of paths (modes).
- **Single-mode cut-off wavelength:** standard SMF is truly single-mode only above about 1260 nm. At 850 nm it carries more than one mode, which is why SMF and 850 nm optics must not be mixed.
- **Mode field diameter (MFD):** the effective width of the light beam in SMF, about 9 µm at 1310 nm and about 10 µm at 1550 nm. Matching MFD (Mode Field Diameter) between fibres keeps splice loss low.
- **Why MMF reach is limited:** different modes arrive at slightly different times (modal dispersion), so pulses spread. Higher speeds shorten reach (see Slide 7 for how graded-index fibre reduces this).
- **OM generations:**
  - OM1/OM2 (Optical Multimode, grades 1 and 2): legacy, rarely used in new builds.
  - OM3: laser-optimised, 10G to 300 m, 40/100G to 100 m.
  - OM4: 10G to 400 m, 40/100G to 150 m.
  - OM5: wideband multimode, supports SWDM (multiple wavelengths in the 850-953 nm range); backward compatible with OM3/OM4 (Optical Multimode, grades 3 and 4).
- **OS1 (Optical Single-mode grade 1) vs OS2 (Optical Single-mode grade 2):** OS1 is tight-buffered indoor cable (higher loss, about 1 dB/km max); OS2 is loose-tube outdoor or long-distance cable (about 0.4 dB/km max).
- **ITU-T (International Telecommunication Union, Telecommunication Standardization Sector) single-mode types:**
  - G.652.D: standard single-mode, most common.
  - G.657.A1/A2: bend-insensitive, good for patching and FTTH.
  - G.654.E: ultra-low-loss, large effective area, for long-haul.
  - G.655: non-zero dispersion-shifted (legacy long-haul).
- **Why modern data centres lean toward SMF:** optics cost has dropped, SMF has an effectively unlimited upgrade path, and MMF reach shrinks as speeds increase.
- **Never mix SMF and MMF** in one link: the 9 µm to 50 µm mismatch causes large loss in one direction and unreliable operation. Patch cord colours help prevent this.

### Key numbers
| Type | Jacket colour (typical) | Core | Wavelength |
|---|---|---|---|
| OS1/OS2 | Yellow | 9 µm | 1310 / 1550 nm |
| OM1/OM2 | Orange | 62.5 / 50 µm | 850 / 1300 nm |
| OM3 | Aqua | 50 µm | 850 nm |
| OM4 | Aqua (or violet) | 50 µm | 850 nm |
| OM5 | Lime green | 50 µm | 850-953 nm |

| Comparison | Single-mode | Multimode |
|---|---|---|
| Core | about 9 µm | 50 µm |
| Light paths | one | many |
| Typical reach | 10 km to 80+ km | 100 m to 550 m (speed-dependent) |
| Optics | lasers (DFB/EML), higher cost | VCSEL, lower cost |
| Dispersion | very low | modal dispersion limits reach |

### Likely questions
- *"What is a mode?"* One of the allowed paths (field patterns) light can follow inside the core.
- *"Why not use single-mode everywhere?"* We often can; the cost is mostly in optics, which has dropped. MMF still makes sense for short, cost-sensitive runs inside a data hall.
- *"Can I mix OM3 and OM4?"* Physically yes, but the link reach is limited by the weaker fibre.

---

## Slide 7: Fibre Classification (2/3): By Refractive-Index Profile

> **Progress strip:** By Modes → **By Index Profile** → By Material

### New abbreviations on this slide (read first)

| Abbreviation | Full form | In plain words |
|---|---|---|
| **MHz** | megahertz | Million cycles per second |
| **MHz·km** | MHz times km | Modal bandwidth: usable bandwidth over one km of multimode fibre |
| **EMB** | Effective Modal Bandwidth | Bandwidth of multimode fibre, in MHz·km |

### Narration (what you say)
> In multimode fibre there's a problem. Light that goes straight down the middle takes the shortest path. Light that zigzags takes the long way. The long way arrives late. So sharp pulses blur into each other.
>
> Engineers asked a beautiful question: what if the glass is slower in the centre and faster at the edge?
>
> Light moves faster in glass with a lower refractive index. So we make the index fall smoothly from the centre to the edge. Now the zigzag rays, taking the long route, travel through faster glass. They catch up.
>
> It's like a race where the runners on the outside lane get a head start. Everyone reaches the finish at nearly the same time. We call this graded-index fibre, and it's what makes OM3 and OM4 work at high speeds.
>
> Single-mode doesn't need the trick. With only one path, there's nothing to equalise.
>
> *Bridge to next slide:* We've classified fibre by modes and by profile. One more way: what is it made of?

### Core topics (explained)
- **Index profile = how refractive index varies across the core:**
  - **Explanation:** imagine a graph with the position across the core on one axis and the refractive index on the other. The shape of that graph decides how light bends and travels inside.
- **Step-index: abrupt change at the core-cladding boundary:**
  - **Explanation:** the core has a uniform index and it drops suddenly at the cladding. Rays travel in straight lines and reflect sharply at the boundary. In a wide core this means rays on different angles take very different path lengths and arrive at very different times, so pulses spread widely.
- **Graded-index: index falls smoothly from centre to edge:**
  - **Explanation:** the index is highest at the centre and decreases roughly in a parabolic curve toward the edge. Rays curve gently back toward the centre instead of reflecting sharply.
- **Graded-index equalises path times and reduces modal dispersion:**
  - **Explanation:** light moves faster where the index is lower. A ray taking a longer path near the edge moves through faster glass, so it nearly catches up with the central ray. The result is far less pulse spreading and higher bandwidth.
  - **Think of it as:** giving outside-lane runners a head start so everyone finishes together.
- **Modern multimode is graded-index; single-mode is step-index:**
  - **Explanation:** OM1-OM5 all use graded-index cores. Single-mode has only one path, so there is no modal dispersion to fix and a simple step profile is enough (though it still has chromatic dispersion and PMD).
  - **Three-way comparison:** step-index multimode spreads widely, graded-index multimode spreads slightly, and single-mode stays sharp.

### Related topics
- **How graded-index works:** light travels faster where the index is lower. Rays that wander toward the edge travel a longer path but move faster through the lower-index region, so they arrive at nearly the same time as the straight central ray. Rays also curve gently back toward the centre instead of reflecting sharply.
- **The profile shape:** graded-index fibre uses an almost parabolic profile (often described by a profile parameter α of about 2).
- **Three cases to compare:**

| Type | Index profile | Ray paths | Output pulse |
|---|---|---|---|
| Step-index multimode | Flat core, sharp drop at cladding | Many paths of different lengths, sharp reflections | Spreads widely |
| Graded-index multimode | Smooth parabolic curve | Many paths, curved and time-equalised | Spreads slightly |
| Single-mode step-index | Flat core, sharp drop (very small core) | One path | Stays sharp |

- **Modal dispersion:** pulse spreading caused by different modes taking different times. It exists only in multimode fibre; graded-index reduces it greatly but not entirely.
- **Bandwidth-distance product:** a fibre's modal bandwidth is expressed in MHz·km; for example 10 km of fibre with 100 MHz·km supports about 10 MHz. Higher is better.
- **Effective modal bandwidth (EMB) at 850 nm:** OM1 about 200, OM2 about 500, OM3 about 2000, OM4 about 4700 and OM5 about 4700 MHz·km. This is why each generation supports longer reach at high speed.
- **Why graded-index is tuned carefully:** the exact profile must be precise, which is why OM3/OM4 are "laser-optimised" and cost more than older MMF.
- **Step-index multimode today:** rare in networks; mostly seen in short industrial, medical or illumination uses and in some plastic fibre.
- **Single-mode is not immune to dispersion:** it has no modal dispersion, but still has chromatic dispersion and PMD (see Slide 4), which matter at high speeds and long distances.
- **Variations in single-mode profiles:** specialised single-mode fibres (bend-insensitive, dispersion-shifted) use more complex profiles, such as trenches or segmented cores, but the principle of guiding a single mode is the same.

### Key numbers
| Fibre | Profile | Core | Modal bandwidth (850 nm) |
|---|---|---|---|
| Step-index MMF (legacy) | Step | large (e.g. 100-200 µm) | very low (well under 100 MHz·km) |
| OM1 | Graded | 62.5 µm | about 200 MHz·km |
| OM2 | Graded | 50 µm | about 500 MHz·km |
| OM3 | Graded | 50 µm | about 2000 MHz·km |
| OM4 | Graded | 50 µm | about 4700 MHz·km |
| OM5 | Graded | 50 µm | about 4700 MHz·km (850 nm) |
| SMF (G.652) | Step | about 9 µm | no modal limit |

### Likely questions
- *"Why is graded-index better?"* Light on longer paths travels through lower-index glass where it moves faster, so all paths arrive at about the same time and pulses spread less.
- *"Does single-mode have an index profile too?"* Yes, usually step-index. Because there is only one path, there is no modal dispersion to fix.
- *"Why do OM3 and OM4 reach different distances?"* OM4 has a higher modal bandwidth, so pulses stay distinct for longer.

---

## Slide 8: Fibre Classification (3/3): By Material

> **Progress strip:** By Modes → By Index Profile → **By Material**

### New abbreviations on this slide (read first)

| Abbreviation | Full form | In plain words |
|---|---|---|
| **WAN** | Wide Area Network | Network linking distant sites |
| **OS** | Optical Single-mode | Prefix for single-mode fibre grades (OS1, OS2) |
| **POF** | Plastic Optical Fibre | Fibre with a plastic core of about 1 mm; very short reach |
| **PMMA** | Polymethyl methacrylate | Acrylic plastic used for the core of plastic optical fibre |
| **PCS** | Plastic-Clad Silica | Glass core with a plastic cladding; medium reach |
| **HCS** | Hard-Clad Silica | Another name for PCS (glass core with a hard polymer cladding) |
| **IEC** | International Electrotechnical Commission | Standards body for fibre, cable and test methods |
| **TIA (standards body)** | Telecommunications Industry Association | US standards body for cabling (TIA-568, TIA-606) |

### Narration (what you say)
> So far we've talked about glass. Is it always glass? No.
>
> There's plastic optical fibre. A big core, around a millimetre. You can cut it with scissors and crimp a connector in seconds. Great for cars, home audio, short runs. But the light fades quickly, so it only goes tens of metres.
>
> In between, there's plastic-clad silica: a glass core with a plastic skin. Good for tough, short industrial links.
>
> Think of transport. Glass is the high-speed train. Plastic is the bicycle. You wouldn't cross a continent on a bicycle, but for a short, easy ride it's perfect.
>
> For our networks, in data centres, campus and WAN, the answer is almost always glass.
>
> *Bridge to next slide:* Now we know what's inside the fibre. But a bare fibre is fragile. Let's see how we protect it.

### Core topics (explained)
- **Glass (silica): lowest loss, used for telecom, data centres and WAN (Wide Area Network):**
  - **Explanation:** made of ultra-pure silicon dioxide with small dopants to set the refractive index. It has by far the lowest attenuation and highest bandwidth, and all standard single-mode and multimode types (OS and OM) are glass.
- **Plastic optical fibre (POF): large core, very short reach, easy to terminate:**
  - **Explanation:** usually a plastic (PMMA) core of about 1 mm with visible red light and low-cost LEDs. It is tough and easy to install with simple tools, but attenuation is very high, so reach is tens of metres.
  - **Typical uses:** vehicles, consumer electronics, some short industrial links.
- **Plastic-clad silica (PCS): silica core, plastic cladding, medium reach:**
  - **Explanation:** a glass core (often about 200 µm) with a polymer cladding. Loss is higher than all-glass fibre but it is easier to terminate and robust. Reach is typically hundreds of metres to a couple of kilometres.
- **Choice depends on distance, cost and environment:**
  - **Explanation:** consider how far, how fast, how often it will be handled, and who will install it. Plastic trades performance for easy installation; glass trades ease for performance.
- **Network and data-centre links are almost always glass:**
  - **Explanation:** standards, optics and cabling for network gear are built around glass. Plastic fills small niches, and it is good to recognise it, but it will not be the choice for backbone or data-centre links.

### Related topics
- **Glass (silica) fibre:**
  - Made from ultra-pure silicon dioxide (SiO₂) with small amounts of dopant (e.g. germanium) to adjust the refractive index.
  - Covers all the SMF and MMF types on Slides 6-7.
  - Attenuation: about 0.2-0.35 dB/km (SMF), about 3 dB/km at 850 nm and about 1 dB/km at 1300 nm (MMF).
- **Plastic optical fibre (POF):**
  - Core usually PMMA (acrylic plastic), core diameter about 1 mm.
  - Typically uses visible red light (about 650 nm) with low-cost LEDs.
  - Very high attenuation (on the order of 0.2 dB per metre), so reach is typically tens of metres up to about 100 m.
  - Advantages: tough, flexible, cut and crimp connectors with simple tools, low-cost.
  - Typical uses: in-vehicle networks, consumer audio, home and short industrial links.
  - Graded-index and perfluorinated POF (Plastic Optical Fibre) versions exist with lower loss and higher bandwidth.
- **Plastic-clad silica (PCS), also called hard-clad silica (HCS):**
  - Silica core (often about 200 µm) with a hard polymer cladding.
  - Attenuation higher than all-glass fibre, reach typically hundreds of metres up to a couple of kilometres.
  - Easier to terminate than glass; used in industrial, medical and some harsh-environment short links.
- **Specialty materials (for awareness):**
  - Fluoride glass for mid-infrared uses
  - High-temperature or radiation-resistant glass fibres for harsh environments
  - Hollow-core and photonic-crystal fibres (emerging, see Slide 18)
- **Trade-offs:**
  - Glass: lowest loss and highest bandwidth, needs more skill and care to terminate.
  - POF: easiest and cheapest to install, but only for very short, lower-speed links.
  - PCS (Plastic-Clad Silica): in between.
- **Why glass wins for networks:** performance, standardised optics and cabling (ITU-T, IEC, TIA), and an unlimited upgrade path.
- **Putting the three classifications together:**

| Common fibre | By modes | By index profile | By material |
|---|---|---|---|
| OS2 (G.652.D) | Single-mode | Step-index | Glass |
| OM3 / OM4 / OM5 | Multimode | Graded-index | Glass |
| Legacy large-core fibre | Multimode | Step-index | Glass, PCS or plastic |
| POF | Multimode | Step-index (or graded) | Plastic |

### Key numbers
| Material | Typical core size | Typical reach | Relative loss | Typical use |
|---|---|---|---|---|
| Glass (silica) | 9 µm (SMF), 50 µm (MMF) | 100 m to 80+ km | Lowest | Telecom, data centres, WAN, campus |
| PCS / HCS | about 200 µm | up to about 1-2 km | Medium | Industrial, medical, short special links |
| POF | about 1 mm (980 µm core) | up to about 50-100 m | Highest | Automotive, consumer, short links |

*Values are approximate and vary by product; check datasheets.*

### Likely questions
- *"Why not use plastic fibre in the network?"* It has too much attenuation and too little bandwidth for backbone or data-centre links; it suits very short runs where easy termination matters.
- *"Is PCS the same as glass?"* Not quite. The core is glass, but the cladding is plastic, which raises loss and limits reach.
- *"Which one will I mostly deal with?"* Glass, single-mode for most links and graded-index multimode for short data-hall links.

---

## Slide 9: Cable Construction and Types

### New abbreviations on this slide (read first)

| Abbreviation | Full form | In plain words |
|---|---|---|
| **UV** | Ultraviolet | Sunlight radiation that can degrade cable jackets |
| **ADSS** | All-Dielectric Self-Supporting | Aerial cable with no metal parts, strung between poles |
| **OPGW** | Optical Ground Wire | Earth wire of a power line that contains fibres inside |
| **OFNR** | Optical Fibre Nonconductive Riser | Fire rating for cable running between floors |
| **OFNP** | Optical Fibre Nonconductive Plenum | Fire rating for cable in air-handling spaces (plenums) |
| **LSZH** | Low Smoke Zero Halogen | Jacket material that gives little smoke and no toxic halogen gas in a fire |
| **MPO** | Multi-fibre Push-On | Connector holding 12 or more fibres |

### Narration (what you say)
> A bare fibre is a glass hair. It's beautiful, and very fragile. You can't bury it, hang it on a pole, or pull it through a duct like that. So we dress it.
>
> Layer by layer: a coating against scratches, a buffer tube to cushion it, strength members to take the pulling force, and a tough outer jacket against water, sunlight and even rodents.
>
> Where it lives decides how it's built. Indoors: flexible and fire-safe. Outdoors: water-blocked and armoured. In a duct underground, buried in soil, or hanging from poles. Each choice trades off cost, protection and ease of repair.
>
> The cable is the bodyguard of light. Choose it based on where the glass has to survive.
>
> *Bridge to next slide:* Cables run between places. But eventually fibres must be joined. This is where most problems begin.

### Core topics (explained)
- **Fibre → buffer tube → strength member → outer jacket:**
  - **Explanation:** the fibre is coated at manufacture. A buffer tube (or a thick tight buffer) cushions it. Strength members (aramid yarn or fibreglass rods) carry the pulling load so the glass does not stretch. The jacket protects against abrasion, UV, water and chemicals. Outdoor cables add water-blocking gel or tape.
  - **Why it matters:** the glass itself should never carry any pulling load.
- **Loose-tube (outdoor) vs tight-buffered (indoor):**
  - **Explanation:** in loose-tube, fibres float inside gel-filled or dry tubes, which lets the cable expand and contract with temperature and keeps stress off the glass. Tight-buffered fibre has a 900 µm plastic layer directly on the fibre; it is flexible and easy to terminate, so it suits indoor and patching use.
- **Armoured vs non-armoured, rodent-protected:**
  - **Explanation:** corrugated steel tape or glass-yarn layers protect against crushing, digging tools and rodent bites. Armoured cable costs more and is stiffer, so it is used where the risk justifies it.
- **Installation types: underground duct, direct buried, aerial:**
  - **Duct:** easiest to repair and upgrade (new cable can be pulled or blown in), and well protected.
  - **Direct buried:** lower cost, but harder to repair and exposed to digging.
  - **Aerial:** quick and cheaper, but exposed to storms, wind, ice and accidents.

### Related topics
- **Fibre ribbon cables:** fibres bonded flat in groups (12 typical) for high density and mass fusion splicing.
- **Aerial cable types:** ADSS (all-dielectric self-supporting) and OPGW (optical ground wire inside power transmission lines); figure-8 cable.
- **Micro-duct and air-blown fibre:** small ducts with fibre blown in later; allows incremental growth.
- **Indoor fire ratings:** OFNR (riser), OFNP (plenum), **LSZH (Low Smoke Zero Halogen)** (low smoke zero halogen) for enclosed or occupied areas.
- **Fibre colour code:** 12-colour sequence (blue, orange, green, brown, slate, white, red, black, yellow, violet, rose, aqua) so individual fibres can be identified.
- **Pre-terminated cables / trunk cables:** factory-terminated with connectors (often MPO) for fast data-centre installation.
- **Cable ratings and limits:** maximum tensile load and minimum bend radius are in the datasheet.
- **Fibre count:** common sizes are 2, 4, 6, 12, 24, 48, 96, 144 and higher.

### Likely questions
- *"Why is gel used in outdoor cable?"* To block water ingress, which can freeze and damage fibre. (Dry water-blocking tapes are an alternative.)
- *"Which installation method is most reliable?"* Duct is generally safest and easiest to maintain. Aerial is cheaper but more exposed to storms and accidents.

---

## Slide 10: Connectors, Splices and Passive Components

### New abbreviations on this slide (read first)

| Abbreviation | Full form | In plain words |
|---|---|---|
| **LC** | Lucent Connector | Small connector (1.25 mm ferrule); standard on modern transceivers |
| **SC** | Subscriber Connector | Push-pull connector (2.5 mm ferrule), common in telecom |
| **UPC** | Ultra Physical Contact | Standard polish, usually blue; return loss about 50 dB or better |
| **APC** | Angled Physical Contact | 8° angled polish, usually green; reflects light away; return loss about 60 dB or better |
| **ST** | Straight Tip | Twist-lock connector, mostly legacy |
| **MTP** | MTP (brand of MPO) | High-performance MPO connector variant from US Conec, built on the MT (Mechanical Transfer) ferrule |
| **PON** | Passive Optical Network | One fibre shared by many users through passive splitters |
| **ODF** | Optical Distribution Frame | Rack or panel where cables are terminated and patched |

### Narration (what you say)
> Here's a challenge. The core is nine microns wide. Now join two of them, end to end, perfectly aligned. It's like threading a needle, in the dark, a thousand times a day.
>
> And there's an enemy. A single speck of dust can block the core. The number one cause of fibre problems isn't some exotic failure. It's dirt.
>
> So we have rules. Choose the right connector: LC for small, SC for classic, MPO when you need twelve fibres in one. Know your polish: blue is UPC, green is APC, and never mix them. For permanent joints, we melt two fibres together with a fusion splicer and lose almost nothing.
>
> The secret skill of a good fibre engineer is not fancy tools. It's cleanliness and discipline.
>
> *Bridge to next slide:* Now we know how fibre is joined. Next, the small device that creates and receives the light: the transceiver.

### Core topics (explained)
- **Common connectors: LC, SC, ST, MPO/MTP (Multi-fibre Push-On / its high-performance MTP variant):**
  - **Explanation:** each connector holds the fibre in a tiny ceramic ferrule so two ends meet precisely. LC (small, 1.25 mm ferrule) is the modern standard on transceivers; SC (2.5 mm, push-pull) is common in telecom; ST (twist-lock) is legacy; MPO/MTP holds 12 or more fibres in one connector for high-density parallel links.
- **UPC (blue) vs APC (green): never mix them:**
  - **Explanation:** UPC (Ultra Physical Contact) end faces are slightly domed and flat to the fibre axis. APC (Angled Physical Contact) faces are polished at 8°, so reflected light goes into the cladding instead of back toward the laser. Different geometry means the two do not mate properly: you get high loss and can damage the end faces.
  - **Where used:** APC in PON/FTTH (Passive Optical Network / Fibre To The Home) and reflection-sensitive links; UPC in most data and enterprise links.
- **Fusion splice (about 0.1 dB loss) vs mechanical splice:**
  - **Explanation:** a fusion splicer aligns two fibres and melts them together with an electric arc, giving a permanent joint with very low loss and reflection. A mechanical splice holds aligned fibres in a sleeve with index-matching gel; it is quicker but has higher loss and is typically a temporary or emergency fix.
- **Patch panels, ODF (Optical Distribution Frame), pigtails, patch cords:**
  - **Explanation:** the ODF (optical distribution frame) is where incoming cables are terminated and spliced to pigtails (fibre with one connector). Patch cords (connectors on both ends) then connect panel ports to equipment. This keeps the permanent cable undisturbed and lets changes happen at the patch panel.
  - **Typical path:** cable → splice → pigtail → ODF → patch cord → switch.

### Related topics
- **Insertion loss vs return loss:** insertion loss is light lost passing through; return loss is light reflected back toward the source (higher dB = better).
- **Pigtail vs patch cord:** a pigtail has a connector on one end only and is fusion-spliced to a cable; a patch cord has connectors on both ends.
- **Simplex vs duplex:** one fibre vs a pair (Tx on one, Rx on the other).
- **MPO polarity (Types A, B, C):** ensures the transmit fibre at one end lands on the receive position at the other. A very common cause of "link down" in new parallel-optic cabling.
- **MPO gender:** male has guide pins, female does not; a mated pair needs one of each.
- **Contamination:** dust, oil and scratches on the end face are the **number one cause of optical faults**.
- **Other passives:** optical splitters (PON, 1:2 to 1:64), attenuators (reduce power for short links), couplers, mux/demux, optical switches.
- **Fibre handling safety:** never look into a live fibre or connector; use dust caps; bare glass shards are a hazard (dispose of in a marked container).

### Likely questions
- *"Why is APC angled?"* So reflected light goes into the cladding instead of back down the core, protecting lasers and improving signal quality.
- *"What loss do I assume per connector?"* About 0.3-0.5 dB per mated pair for planning (better in practice, but be conservative).

---

## Slide 11: Transceivers and Optical Equipment

### New abbreviations on this slide (read first)

| Abbreviation | Full form | In plain words |
|---|---|---|
| **SFP** | Small Form-factor Pluggable | Small module for 1G ports |
| **SFP+** | Enhanced Small Form-factor Pluggable | Same size as SFP; 10G |
| **QSFP** | Quad Small Form-factor Pluggable | Module with 4 lanes (40G/100G) |
| **QSFP-DD** | Quad SFP Double Density | 8-lane module for 400G and beyond |
| **SFP28** | SFP, 28 Gbps lane | Same size as SFP; 25G |
| **QSFP+** | Quad SFP, enhanced | 40G version of QSFP |
| **QSFP28** | Quad SFP, 28 Gbps lanes | 100G version of QSFP |
| **OSFP** | Octal Small Form-factor Pluggable | 8-lane module for 400G/800G |
| **BiDi** | Bidirectional | Optic that sends and receives on different wavelengths over a single fibre |
| **SR** | Short Reach | Optics for about 100 m on multimode |
| **Gbps** | gigabits per second | Billion bits per second |
| **IEEE** | Institute of Electrical and Electronics Engineers | Standards body behind Ethernet (IEEE 802.3) |
| **LR4** | 10 km reach, 4 wavelengths | 100G/400G optic using 4 wavelengths over one fibre pair |
| **DR4** | 500 m reach, 4 lanes | 400G optic using 4 parallel single-mode fibre pairs |
| **ER4** | 40 km reach, 4 wavelengths | 100G optic for 40 km using 4 wavelengths |
| **FR4** | 2 km reach, 4 wavelengths | 400G optic sending 4 wavelengths over one fibre pair |
| **AOC** | Active Optical Cable | Fibre cable with optics built into each end (up to about 100 m) |
| **DOM** | Digital Optical Monitoring | Transceiver readout of power, temperature and voltage |
| **DDM** | Digital Diagnostic Monitoring | Another name for DOM |
| **MSA** | Multi-Source Agreement | Industry agreement that standardises module shapes and specs |

### Narration (what you say)
> Here's a device I find fascinating. A module smaller than your finger. You plug it into a switch. And suddenly the same port can talk to a neighbour a hundred metres away, or a city eighty kilometres away. The difference? Just the module you choose.
>
> Inside it are the laser, the photodiode and the electronics we talked about. Everything from the first few slides, packed into a tiny box.
>
> SFP for 1 gigabit. SFP+ for 10. QSFP for 40 and 100. QSFP-DD for 400 and beyond. Same idea: more lanes, more speed.
>
> But there's one rule: both ends must match. Same speed, same wavelength, same fibre type. Like a lock and key. If they don't match, they don't speak.
>
> *Bridge to next slide:* We have the fibre, the connectors, the optics. The critical question is: will it work? For that, we need a budget.

### Core topics (explained)
- **Transceiver form factors: SFP (Small Form-factor Pluggable), SFP+ (Enhanced Small Form-factor Pluggable), QSFP (Quad Small Form-factor Pluggable), QSFP-DD (Quad SFP Double Density):**
  - **Explanation:** a transceiver is a hot-swappable module containing a transmitter and receiver. The name tells the generation and speed: SFP (1G), SFP+ (10G), SFP28 (25G), QSFP+ (40G), QSFP28 (100G), QSFP-DD/OSFP (400G and 800G). Higher speeds use more electrical and optical lanes in a bigger module.
  - **Why it matters:** the module must physically fit the port, and the port's speed must match the module.
- **Matching optics at both ends (same wavelength and type):**
  - **Explanation:** the transmitter at one end and the receiver at the other must be designed for the same speed, wavelength and fibre type (single-mode or multimode). A mismatch means no link or an unreliable one.
  - **Exception:** BiDi (Bidirectional) optics work in pairs that deliberately use different wavelengths for each direction on one fibre.
- **Reach classes: SR (Short Reach), LR, ER, ZR:**
  - **Explanation:** SR (short reach) is about 100 m over multimode; LR (long reach) is 10 km; ER (extended reach) is 40 km; ZR is 80 km and beyond. Longer reach uses stronger lasers and more sensitive receivers, so costs and power use rise.
  - **Reading a part name:** for example 10GBASE-LR means 10 Gbps, long reach, over single-mode fibre.
- **Media converters, and switches with optical ports:**
  - **Explanation:** media converters change copper Ethernet to fibre (and back) where a device has no optical port. Switches and routers with SFP/QSFP cages let you choose optics per link, which is why transceiver choice is a design decision.

### Related topics
- **Naming convention (IEEE 802.3):** e.g. `10GBASE-SR`, `100GBASE-LR4`, `400GBASE-DR4`. Speed, signalling, reach, and number of lanes/wavelengths.
- **Common reach examples:**
  - 10GBASE-SR: 300 m (OM3) / 400 m (OM4)
  - 10GBASE-LR: 10 km (1310 nm SMF)
  - 10GBASE-ER: 40 km (1550 nm)
  - 100GBASE-LR4: 10 km; 100GBASE-ER4: 40 km
  - 400GBASE-DR4: 500 m; FR4 (2 km reach, 4 wavelengths): 2 km; LR4 (10 km reach, 4 wavelengths): 10 km
- **BiDi (bidirectional) optics:** send and receive on different wavelengths over a single fibre.
- **DAC and AOC (Active Optical Cable) cables:** direct-attach copper (about 1-5 m) and active optical cables (up to about 100 m) for short links; cheaper than separate optics plus patch cords.
- **Digital Optical Monitoring (DOM/DDM):** transceiver reports temperature, voltage, Tx power, Rx power and bias current.
- **Key datasheet specs:** Tx power (min/max), Rx sensitivity, Rx overload, wavelength, reach, connector type, operating temperature.
- **Rx overload:** a long-reach optic on a very short link can be too strong. Use an attenuator.
- **Compatibility and coding:** MSA (multi-source agreement) defines standard modules, but some switches check vendor coding. Third-party optics are cheaper but need compatibility testing and support clarity.
- **Power and heat:** high-speed optics consume more power (several watts to 15+ W for 400G/800G), which matters for cooling and port density.
- **Laser safety:** most transceivers are Class 1, but never look into a live port.

### Likely questions
- *"Can I use a 10G LR on one side and SR on the other?"* No. Wavelength and fibre type must match; they will not link or will perform very poorly.
- *"Are third-party optics OK?"* Often yes, but check switch support, warranty and compatibility.

---

## Slide 12: Optical Link Budget

### New abbreviations on this slide (read first)

| Abbreviation | Full form | In plain words |
|---|---|---|
| **mW** | milliwatt | One-thousandth of a watt |
| **OSNR** | Optical Signal-to-Noise Ratio | How strong the signal is compared with noise in amplified links |

### Narration (what you say)
> Here's where fibre stops being theory and becomes engineering. Before you build anything, ask one question: will the light arrive strong enough to be understood?
>
> Think of it as a bank account. The transmitter makes a deposit of power. Every kilometre of fibre, every connector, every splice makes a withdrawal. As long as the receiver still gets enough, the link works.
>
> We do the maths in decibels. Fibre loses about 0.35 dB per kilometre at 1310 nanometres. Each connector, about half a dB. Each splice, about a tenth. Add them up.
>
> Then the golden rule: keep a reserve. About 3 dB. Because in the real world, connectors get dirty, cables get repaired, and components age.
>
> Here's an example: five kilometres comes to about three dB of loss, plus a three dB reserve. That fits within a 10G long-reach optic's budget.
>
> *Bridge to next slide:* What if the fibre we have isn't enough capacity? We don't dig a new trench. We use colour.

### Core topics (explained)
- **Loss sources: fibre attenuation, connectors, splices:**
  - **Explanation:** every element between transmitter and receiver removes some light. Fibre loss grows with distance; each connector pair and each splice adds a fixed loss. Patch panels, splitters and attenuators add more.
- **Typical values: about 0.35 dB/km at 1310 nm, 0.2 dB/km at 1550 nm; about 0.5 dB per connector pair; about 0.1 dB per splice:**
  - **Explanation:** these are planning (conservative) values. Real installations often measure better, but designing with these keeps a safe estimate.
  - **Decibels in one line:** every 3 dB is a halving of power, and 10 dB is a factor of 10.
- **Always add a safety margin (about 3 dB):**
  - **Explanation:** margin covers connector ageing and dirt, future repair splices, temperature effects and measurement error. A link with zero margin works on day one and fails the first time someone disturbs it.
- **Compare the total against the optic's datasheet budget:**
  - **Explanation:** the power budget is the transmitter's minimum output minus the receiver's sensitivity. If loss plus margin is below the budget, the link works; if not, change the design (fewer connectors, better optics, or an amplifier).
  - **Worked example (5 km, 10G LR):** fibre 1.75 dB + connectors 1.0 dB + splices 0.2 dB = 2.95 dB, plus 3 dB margin is about 6 dB. A 10GBASE-LR link allows about 6.2 dB, so it works with little to spare.

### Related topics
- **Decibels (dB):** a logarithmic unit of ratio. Every 3 dB is roughly a halving of power; 10 dB is 10x.
- **dBm:** absolute power relative to 1 mW. 0 dBm = 1 mW; -10 dBm = 0.1 mW; -20 dBm = 0.01 mW.
- **Power budget formula:**

```
Power budget (dB)  = Tx power (min) - Rx sensitivity
Total link loss    = fibre loss + connector loss + splice loss
Link margin        = Power budget - Total link loss
```

- **Worked example (5 km, 10G LR over SMF at 1310 nm):**

| Item | Calculation | Loss |
|---|---|---|
| Fibre | 5 km x 0.35 dB/km | 1.75 dB |
| Connectors | 2 pairs x 0.5 dB | 1.00 dB |
| Splices | 2 x 0.1 dB | 0.20 dB |
| **Total link loss** | | **2.95 dB** |
| Safety margin | | 3.00 dB |
| **Required budget** | | **about 6 dB** |

  A 10GBASE-LR optic is specified for a channel insertion loss of about 6.2 dB, so this link works with little to spare. A longer run or more connectors would call for ER optics.
- **Minimum loss (Rx overload) check:** also confirm the link is not *too short* for strong optics.
- **Two budgets, not one:** a link also needs a **dispersion budget** (chromatic and PMD), which matters at long distance and high speed.
- **Pre-FEC BER and OSNR (Optical Signal-to-Noise Ratio):** quality indicators used in high-speed and coherent systems.
- **Using measured values:** after installation, compare measured loss with the calculated budget.

### Likely questions
- *"Why 3 dB of margin?"* Links degrade over time (dirty connectors, repair splices, ageing), and it also covers measurement and temperature variation.
- *"What if my loss is higher than the budget?"* Clean connectors, reduce the number of connection points, use higher-power optics, or add an amplifier or regenerator.

---

## Slide 13: WDM Basics

### New abbreviations on this slide (read first)

| Abbreviation | Full form | In plain words |
|---|---|---|
| **CWDM** | Coarse Wavelength Division Multiplexing | 20 nm channel spacing; up to 18 channels; lower cost |
| **GHz** | gigahertz | Billion cycles per second |
| **C-band** | Conventional band | Wavelengths of about 1530-1565 nm; the main DWDM window |
| **Tbps** | terabits per second | Trillion bits per second |
| **EDFA** | Erbium-Doped Fibre Amplifier | Optical amplifier that boosts all DWDM channels at once |
| **OADM** | Optical Add-Drop Multiplexer | Adds or removes individual wavelengths along a route |
| **ROADM** | Reconfigurable Optical Add-Drop Multiplexer | OADM that can be reconfigured remotely |
| **L-band** | Long-wavelength band | Wavelengths of about 1565-1625 nm; added to expand capacity |
| **QPSK** | Quadrature Phase-Shift Keying | Coherent modulation that encodes data in the phase of the light |

### Narration (what you say)
> What if you can't dig another trench? It's expensive, slow, sometimes impossible.
>
> Remember the prism? White light goes in and splits into rainbow colours. Wavelength division multiplexing does the opposite. It takes many colours, each carrying its own data, and merges them into a single fibre.
>
> One fibre pair. Up to ninety-six colours. Each at 100 gigabit. That's nearly ten terabits through one strand of glass.
>
> It's like turning a one-lane road into a ninety-six-lane highway without laying any new asphalt.
>
> Coarse WDM is the economy version: fewer colours, simpler gear. Dense WDM is the premium version: many colours, amplifiers, long distance.
>
> *Bridge to next slide:* We now have capacity. But what happens when the fibre is cut? Let's talk about designing for failure.

### Core topics (explained)
- **WDM sends multiple wavelengths over one fibre pair:**
  - **Explanation:** each wavelength (colour) carries an independent signal. A multiplexer combines them at one end and a demultiplexer separates them at the other. The signals do not interfere because they sit on different wavelengths.
  - **Think of it as:** radio stations sharing the air on different frequencies.
- **CWDM (Coarse Wavelength Division Multiplexing): up to 18 channels, lower cost:**
  - **Explanation:** channels are spaced 20 nm apart across 1270-1610 nm (8 channels are common). The wide spacing allows low-cost, uncooled lasers and simple filters. Reach is limited (up to about 80 km) and amplifiers cannot cover the whole band.
- **DWDM: 40-96+ channels, long haul, higher cost:**
  - **Explanation:** channels are packed tightly (100 GHz or 50 GHz spacing) in the C-band (Conventional band), needing precisely cooled lasers and fine filters. It supports very high capacity: for example 96 channels at 100G is about 9.6 Tbps on one pair.
- **Amplifiers (EDFA) extend distance:**
  - **Explanation:** an erbium-doped fibre amplifier boosts all DWDM channels together, entirely in the optical domain, so there is no need to convert to electrical at each stage. Amplifiers placed every few tens of kilometres let signals travel hundreds or thousands of kilometres.
- **Use when new fibre is expensive or unavailable:**
  - **Explanation:** compare the cost of new trench, permits and time against the cost of WDM equipment. For leased fibre or where fibre is exhausted, WDM adds capacity without any new cable.

### Related topics
- **Mux/demux:** passive filters that combine and separate wavelengths at the ends.
- **OADM (Optical Add-Drop Multiplexer) / ROADM (Reconfigurable Optical Add-Drop Multiplexer):** add or drop individual wavelengths along a route; ROADMs do this remotely and flexibly.
- **Transponder and muxponder:** convert client signals (e.g. 10G/100G Ethernet) to a specific DWDM wavelength; a muxponder combines several lower-speed clients into one wavelength.
- **Passive vs active WDM:** passive (no power, just filters) is simple and cheap; active systems include amplifiers and management.
- **C-band and L-band (Long-wavelength band):** C-band (about 1530-1565 nm) is the main DWDM window; L-band (about 1565-1625 nm) is added to expand capacity.
- **Coherent optics:** advanced modulation (QPSK, 16QAM) with digital signal processing; allows 100G-800G per wavelength over long distances.
- **OSNR (optical signal-to-noise ratio):** key quality metric in amplified systems.
- **Dispersion compensation:** compensates for pulse spreading on long links (digital in coherent systems).
- **Capacity example:** 96 channels x 100G = 9.6 Tbps on one fibre pair.
- **Cost trade-off:** WDM equipment vs the cost of laying or leasing extra fibre.

### Likely questions
- *"CWDM or DWDM?"* CWDM for short, cost-sensitive links with few channels; DWDM for high capacity and long distance.
- *"Does WDM make the fibre faster?"* No. It makes the fibre carry more parallel channels; each channel keeps its own speed.

---

## Slide 14: Topologies and Redundancy

### New abbreviations on this slide (read first)

| Abbreviation | Full form | In plain words |
|---|---|---|
| **SRLG** | Shared Risk Link Group | Links that fail together because they share a duct, bridge or building |
| **IP** | Internet Protocol | Layer-3 protocol that addresses and routes traffic |
| **ms** | millisecond | One-thousandth of a second |
| **LAG** | Link Aggregation Group | Several links bundled into one; survives a member failing |
| **RSTP** | Rapid Spanning Tree Protocol | Prevents Ethernet loops and re-converges after failures |
| **ERPS** | Ethernet Ring Protection Switching | Fast ring protection for Ethernet (ITU-T G.8032) |
| **G.8032** | ITU-T G.8032 | Standard for Ethernet ring protection (ERPS) |
| **MPLS** | Multiprotocol Label Switching | Technique for forwarding traffic along pre-set paths |
| **FRR** | Fast Reroute | Pre-computed backup path that takes over in milliseconds |
| **BFD** | Bidirectional Forwarding Detection | Protocol that detects link failure very quickly |
| **ROW** | Right of Way | Legal permission to run cable along a route |

### Narration (what you say)
> Here's a truth we must accept. Fibre will get cut. Not if. When. An excavator, a storm, a rodent, a vandal.
>
> The question isn't how to prevent every cut. It's what happens next. Does the network notice? Does the traffic reroute in the blink of an eye?
>
> That's why we build rings and meshes, where traffic has a second way around. When one path breaks, the other takes over, often in around fifty milliseconds.
>
> But here's the trap I want you to remember. Two cables in the same trench are not two paths. They're one. One shovel, two failures.
>
> Real redundancy means physical diversity: different routes, different ducts, different entry points.
>
> *Bridge to next slide:* We've designed the network. Now let's install it properly, and prove that it works.

### Core topics (explained)
- **Point-to-point, ring, mesh, star:**
  - **Point-to-point:** one link between two sites; simplest, but a single failure cuts the connection.
  - **Star:** sites connect to a central hub; easy to manage, but the hub is a single point of failure.
  - **Ring:** each site connects to two neighbours, so traffic can travel either direction; one cut does not isolate anyone.
  - **Mesh:** many interconnections; the most resilient and the most costly.
- **Redundant paths should be physically diverse (different ducts and routes):**
  - **Explanation:** redundancy only works if both paths do not fail for the same reason. Diversity means different routes, different ducts, different building entrances, and where possible different providers.
- **"Two cables in the same trench" is still a single point of failure:**
  - **Explanation:** an excavator, a flooded duct or a collapsed bridge hits both cables at once. Engineers describe this as a shared risk link group (SRLG): links that share a common fate.
  - **Practical check:** ask for route maps and as-built records, and verify that "diverse" paths truly differ.
- **Protection switching and fast failover:**
  - **Explanation:** when a link fails, equipment detects loss of signal and moves traffic to the backup path. Optical and transport layers can switch in tens of milliseconds, and IP/Ethernet networks use mechanisms such as link aggregation, ring protocols and fast reroute.
  - **Why it matters:** fast failover keeps a fibre cut from becoming a service outage.

### Related topics
- **SRLG (Shared Risk Link Group):** a set of links that share a common failure risk (same duct, bridge, building entrance, power source).
- **Protection vs restoration:** protection uses a pre-allocated backup (fast, usually under 50 ms); restoration finds a new path after failure (slower, more flexible).
- **Protection schemes:** 1+1 (traffic sent on both paths, receiver picks best) and 1:1 (backup used only when needed).
- **Failover mechanisms at higher layers:** link aggregation (LAG), ring protocols (RSTP, ERPS/G.8032), routing protocols with fast reroute (e.g. MPLS FRR, BFD for fast detection), SDH/OTN protection.
- **Availability maths:** availability = uptime ÷ total time; e.g. 99.99% = about 52 minutes downtime per year. Redundancy raises availability multiplicatively.
- **Diverse building entry and cable routes:** separate entry points into a building; avoid shared risers and trays.
- **Network layers:** a "redundant" IP link may sit on the same physical fibre, so physical-layer diversity must be verified.
- **Core, distribution, access hierarchy** and **spine-leaf** (data centre) as logical design patterns that rely on the physical fibre plant.
- **Trade-offs:** more diversity = more cost, more fibre and more complexity.

### Likely questions
- *"Is a ring always better than point-to-point?"* A ring gives automatic alternate routing, but only if both directions are physically diverse and capacity is sized to carry rerouted traffic.
- *"How do you verify true diversity?"* Route maps and as-built records, duct and ROW (Right of Way) documentation, and for leased fibre, written confirmation from the provider.

---

## Slide 15: Installation, Testing and Commissioning

### New abbreviations on this slide (read first)

| Abbreviation | Full form | In plain words |
|---|---|---|
| **OLTS** | Optical Loss Test Set | Light source plus power meter that measures end-to-end loss |
| **TIA-568** | Telecommunications Industry Association standard 568 | Structured cabling standard, includes fibre test tiers |
| **VFL** | Visual Fault Locator | Red laser pen that shows breaks and bends in short fibres |
| **TIA-606** | Telecommunications Industry Association standard 606 | Labelling and administration standard |
| **OD** | Outer Diameter | Overall thickness of a cable |

### Narration (what you say)
> A perfect design can be ruined in a single afternoon by a poor installation. Fibre is forgiving, if you respect it.
>
> Five habits. Bend it gently. Pull it gently. Label everything. Clean every connector, every time. And test before you hand over.
>
> Two tools to know. The power meter tells you how much light was lost, end to end. The OTDR is the detective. It sends a pulse of light down the fibre and reads the echoes. It shows every connector, every splice, every break, and exactly where.
>
> And whatever you measure, save it. Today's test result is tomorrow's baseline. It's the notebook you open when something goes wrong in three years.
>
> *Bridge to next slide:* And when something does go wrong, here's how to find it.

### Core topics (explained)
- **Good practice: bend radius, pulling tension, labelling, slack loops:**
  - **Bend radius:** keep bends gentle (typically about 10x the cable diameter at rest and 20x while pulling). Tight bends leak light and can cause long-term damage.
  - **Pulling tension:** never exceed the cable's rated tension; use proper pulling grips and lubricant.
  - **Labelling:** label both ends and along the route so any fibre can be identified later.
  - **Slack loops:** leave spare length at joints and ends so repairs do not need a new cable.
- **Cleaning and inspection before every connection:**
  - **Explanation:** follow *Inspect → Clean → Inspect → Connect*. Check the end face with a fibre scope, clean it, and check again. Dirt on a 9 µm core can block a large share of the light, and connecting a dirty connector can also scratch the end face of a clean one.
- **OLTS/power meter: measures end-to-end loss:**
  - **Explanation:** a light source at one end and a power meter at the other measure how much light is lost in total. Compare the result with the calculated link budget to accept or reject the link.
- **OTDR: shows fibre length, events, splices and breaks:**
  - **Explanation:** an OTDR sends short pulses and measures the tiny reflections (backscatter) that come back. The trace shows distance on one axis and power on the other, with steps for splices, spikes for connectors, and an end-of-fibre marker. It tells you *where* a problem is.
- **Record results and trace files as baseline documentation:**
  - **Explanation:** keep each fibre's loss values and trace files. When a fault appears later, comparing against the baseline quickly shows what changed and where.

### Related topics
- **Test tiers (TIA-568):** Tier 1 = loss and length (OLTS); Tier 2 = adds OTDR trace.
- **Bidirectional testing:** test from both ends and average, since splice loss can read differently each way.
- **Test wavelengths:** 850 and 1300 nm for multimode; 1310 and 1550 nm for single-mode.
- **Launch and receive cables:** a long reference fibre (100-1000 m) at each end so the OTDR can measure the first and last connectors.
- **OTDR concepts:** dead zones (blind areas after a strong reflection), pulse width trade-off (short = detail, long = distance), reflective vs non-reflective events, ghost reflections, and gainers (apparent gain at a splice).
- **Other tools:**
  - *Visual Fault Locator (VFL):* red laser to find breaks and bends visually in short runs.
  - *Fibre inspection scope:* views the connector end face.
  - *Cleaning tools:* click-cleaners, lint-free wipes, isopropyl alcohol (as per the standard procedure).
- **End-face inspection standard:** IEC 61300-3-35 defines pass/fail zones (core, cladding, adhesive, contact).
- **Labelling and records standard:** TIA-606 (Telecommunications Industry Association standard 606).
- **Reference method:** test cord reference setting (one-cord, two-cord, three-cord); follow the standard chosen by the project.
- **Acceptance criteria:** measured loss must be below the calculated link budget (set before testing).
- **Safety:** laser safety, eye protection awareness, glass shard handling, trench and aerial safety.

### Key numbers
| Item | Typical value |
|---|---|
| Fusion splice loss (acceptance) | at most 0.1 dB (often under 0.05 dB) |
| Connector loss (acceptance) | at most 0.3-0.75 dB depending on standard |
| Min bend radius, outdoor cable | about 10x OD (20x under tension) |
| Min bend radius, G.652 bare fibre | about 30 mm |
| Min bend radius, G.657.A2 | about 7.5 mm |

### Likely questions
- *"OTDR or power meter?"* Both. The power meter gives the true end-to-end loss; the OTDR shows *where* the loss occurs and documents the fibre.
- *"What happens if a connector is dirty?"* Higher loss, high reflections, intermittent errors, and potentially permanent damage to the end face.

---

## Slide 16: Monitoring and Troubleshooting

### New abbreviations on this slide (read first)

| Abbreviation | Full form | In plain words |
|---|---|---|
| **LOS** | Loss of Signal | Alarm: no light detected at the receiver |
| **LOF** | Loss of Frame | Alarm: light arrives but data framing is not recognised |
| **CRC** | Cyclic Redundancy Check | Error-detection code; CRC errors mean corrupted frames |
| **SNMP** | Simple Network Management Protocol | Standard way to collect data from network devices |
| **ID** | Identifier | A unique name or number (e.g. link ID) |

### Narration (what you say)
> It's 2 a.m. A link is down. What do you do? You don't guess. You follow the light.
>
> Start with the transceiver. It's telling you its transmit power and its receive power. That one reading splits the problem in half: is the light leaving, and is it arriving?
>
> Then the usual suspects. A dirty connector. A bend. A wrong patch. A mismatched module. And only after those, bring out the OTDR to find a break.
>
> Learn to read the symptoms. A slow fade over weeks is degradation, usually dirt or ageing. A sudden death is a cut or a disconnection.
>
> Most fibre faults are not mysterious. They're simple, if you're systematic.
>
> *Bridge to next slide:* Now let's think forward: how do we plan a new network, and buy wisely?

### Core topics (explained)
- **Most common causes: dirty connectors, bends, breaks, wrong patching, mismatched optics:**
  - **Explanation:** these five account for most faults. Dirty or damaged connectors are the most frequent. Wrong patching includes swapped Tx/Rx fibres or polarity errors on multi-fibre links. Mismatched optics means different wavelength, speed or fibre type at the two ends.
- **Check optical power (DOM/DDM) on the transceiver:**
  - **Explanation:** most modern optics report Tx power, Rx power, temperature and bias current through the switch (digital optical monitoring). Compare the readings with the datasheet limits and with the link's baseline.
- **Check Tx/Rx levels, then LOS (Loss of Signal) alarms, then run an OTDR:**
  - **Explanation:** a systematic order: (1) is the local transmitter sending light? (2) is the far end receiving it, or is there a Loss of Signal alarm? (3) clean and swap patch cords, verify port and polarity, (4) only then use an OTDR to locate a break or high-loss event.
  - **Why it matters:** the first checks are quick and fix most problems without special tools.
- **Gradual power drop means degradation; sudden loss means a cut:**
  - **Explanation:** a slow decline in Rx power over days or weeks points to dirt, ageing or a developing bend, a warning to act before failure. An abrupt drop to no light points to a fibre cut, an unplugged cable or a failed transceiver.
  - **Best practice:** monitor trends, not just alarms, to catch gradual faults early.

### Related topics
- **Alarms and terms:** LOS (loss of signal), LOF (loss of frame), link flap (up/down repeatedly), CRC (Cyclic Redundancy Check) and FEC errors, high BER.
- **Quick tests:**
  - *Loopback:* connect Tx to Rx on the same device (with attenuator if needed) to prove the optic works.
  - *Swap test:* swap fibre pair or module to isolate the faulty part.
  - *Tx/Rx crossover:* if no link on a duplex pair, try reversing the fibres.
- **Interpreting Rx power:** compare with sensitivity and overload values; too low = excess loss; too high = needs attenuation.
- **Intermittent faults:** often caused by marginal connectors, micro-bends or temperature changes; monitor trends over time.
- **Proactive monitoring:**
  - Collect DOM data via SNMP (Simple Network Management Protocol) or telemetry; alert on thresholds and trends.
  - Optical line monitoring (OTDR-in-the-box on critical routes) detects fibre changes early.
  - Record a baseline of normal Rx levels per link.
- **Escalation information to gather:** link ID, both-end levels, time of failure, recent changes, OTDR trace, suspected distance to fault.
- **Distance to fault:** the OTDR gives distance along the fibre; convert to a map location using cable slack and route records.
- **Change control:** many faults follow maintenance work nearby; record physical changes.
- **Repair process:** splice repair, new cable section, retest, update documentation.

### Troubleshooting flow (for your diagram)
```
Link down?
   │
   ├─ Check Tx/Rx power (DOM)
   │     ├─ Tx OK, Rx very low or none → fibre path issue
   │     └─ Tx low or none → faulty transceiver or port
   ├─ Inspect and clean connectors
   ├─ Swap patch cord / check polarity and port
   ├─ Verify matching optics and fibre type
   ├─ Run OTDR from one end → locate break or high-loss event
   └─ Escalate / repair → retest → update records
```

### Likely questions
- *"What do you check first?"* Optical power levels (DOM), then connector cleanliness. It is fast and fixes the majority of issues.
- *"How do you tell a cut from a dirty connector?"* A cut gives complete loss of signal and the OTDR shows a break at a distance; a dirty connector gives high loss at the connection point and often partial or intermittent signal.

---

## Slide 17: Planning a New Network and Procurement

### New abbreviations on this slide (read first)

| Abbreviation | Full form | In plain words |
|---|---|---|
| **ISO** | International Organization for Standardization | Joint cabling standards with IEC (e.g. ISO/IEC 11801) |
| **IRU** | Indefeasible Right of Use | Long-term lease of fibre capacity or strands |
| **RMA** | Return Merchandise Authorization | Process for returning a faulty item to the vendor |
| **TCO** | Total Cost of Ownership | Purchase + installation + power + maintenance + upgrades |
| **OEM** | Original Equipment Manufacturer | The brand that made the device (compared with third-party parts) |

### Narration (what you say)
> Building a network is a decision you will live with for decades. Glass in the ground can last twenty-five years or more. The electronics on top will change many times.
>
> So spend your thinking where it lasts. The route and the fibre are forever. The optics are replaceable.
>
> Start with the requirements: distance, bandwidth today, and bandwidth in ten years. Choose the fibre. Add spares, thirty to fifty percent, because digging the trench is the expensive part, and adding fibres to it is cheap.
>
> Follow standards. Compare vendors on warranty, support and compatibility, not just price. And document as if someone else will have to run this tomorrow. Because they will.
>
> *Bridge to next slide:* Let me close with where this is going, and five things to remember.

### Core topics (explained)
- **Requirements: distance, bandwidth, growth, environment:**
  - **Explanation:** write down link lengths, current and future capacity, number of sites, indoor or outdoor conditions, and availability needs. Good requirements drive every later choice.
- **Choose the fibre type and count, with spare fibres (typically 30-50% extra):**
  - **Explanation:** pick single-mode or multimode and the cable construction for the environment. Add spare fibres because the cost of the trench, duct and installation dominates; extra strands add little cost now but are very expensive to add later.
- **Standards and compliance (ITU-T, IEC, TIA, IEEE):**
  - **Explanation:** ITU-T defines fibre types (G.652 etc.), IEC covers fibre, cable and test methods, TIA/ISO (Telecommunications Industry Association / International Organization for Standardization) define structured cabling, and IEEE 802.3 defines Ethernet optics. Specifying standards makes products interoperable and testable.
- **Vendor selection: warranty, support, lead time, compatibility:**
  - **Explanation:** compare total cost of ownership, not only unit price: warranty terms, support quality, delivery time, spares, and whether optics are compatible with your switches (some devices check vendor coding).
- **Documentation, labelling, and future expansion:**
  - **Explanation:** require as-built drawings, test reports and labelling as deliverables. Good records make troubleshooting, upgrades and handover possible years later.
  - **Process to remember:** Plan → Design → Procure → Install → Test and document.

### Related topics
- **Process:** Plan → Design → Procure → Install → Test and document.
- **Route survey and design:** path selection, diversity, right of way (ROW) permissions, duct availability, crossings, building entry points.
- **Build vs lease vs buy:**
  - *Build:* own fibre, full control, high capital cost.
  - *Lease or IRU (indefeasible right of use):* lower upfront cost, reliance on provider.
  - *Dark fibre vs lit service:* you light dark fibre yourself; a lit service provides a managed capacity.
- **Structured cabling:** backbone and horizontal cabling, patch panel layout, pre-terminated trunks, cable management, separate pathways for fibre and power.
- **Capacity planning:** ports per switch, transceiver counts, upgrade path (e.g. 10G → 100G → 400G), and power/cooling for optics.
- **Procurement checklist (for transceivers and network devices):**
  - Required speed, reach, wavelength and fibre type
  - Form factor matches the switch ports
  - Vendor compatibility or coding policy
  - DOM support and monitoring integration
  - Operating temperature and power consumption
  - Warranty, RMA (Return Merchandise Authorization) process, spares strategy
  - Interoperability with existing equipment
- **Total cost of ownership (TCO):** purchase + installation + power + maintenance + spares + upgrades, not just the unit price.
- **Acceptance and handover:** test reports, OTDR files, as-built drawings, warranty documents, training.
- **Risk planning:** supplier lead times, spares stock, damage during construction, regulatory approvals.
- **Environmental and safety factors:** temperature range, UV, moisture, rodents, chemical exposure, lightning, fire codes.
- **Future-proofing:** installing more SMF fibres and larger ducts is cheap relative to re-doing the route later.

### Quick checklist
- [ ] Requirements documented (distance, bandwidth, growth)
- [ ] Fibre type and count decided, with spares
- [ ] Route and diversity verified
- [ ] Standards and test acceptance criteria defined
- [ ] Optics and device compatibility confirmed
- [ ] Vendor warranty, support and lead time reviewed
- [ ] Labelling and documentation plan agreed

### Likely questions
- *"How many spare fibres?"* Commonly 30-50% or more, because adding fibre later is far more expensive than adding it during the initial build.
- *"OEM (Original Equipment Manufacturer) or third-party optics?"* Evaluate cost, compatibility, support and warranty impact; test in a lab or pilot first.

---

## Slide 18: Future Trends and Key Takeaways

### New abbreviations on this slide (read first)

| Abbreviation | Full form | In plain words |
|---|---|---|
| **AI** | Artificial Intelligence | Source of heavy new demand for fibre in data centres |
| **C+L** | C-band plus L-band | Using both bands to roughly double usable spectrum |
| **SDM** | Space-Division Multiplexing | Multiple cores or fibres in one cable to add capacity |
| **CPO** | Co-Packaged Optics | Optics built next to the switch chip to save power |
| **GPU** | Graphics Processing Unit | Chip used in AI clusters, which need dense, fast fibre |
| **GPON** | Gigabit-capable Passive Optical Network | Common PON standard (about 2.5 Gbps downstream) |
| **XGS-PON** | 10-Gigabit-capable Symmetric Passive Optical Network | PON standard with 10 Gbps in both directions |
| **GIS** | Geographic Information System | Mapping system used to record cable routes |

### Narration (what you say)
> In a couple of decades, the speed on a single link went from 1 gigabit to 800 gigabit, and 1.6 terabit is on the way. And the glass in the ground? In many cases, it's the same glass.
>
> That's the quiet genius of fibre. The infrastructure outlives the technology that uses it.
>
> What's next? Faster optics. Coherent modules that bring long-distance power into a small plug. Denser cabling for AI-scale data centres. And a new kind of fibre with a hollow core, where light travels through air.
>
> But if you remember only five things: choose the right fibre. Do the link budget. Keep it clean. Design diverse paths. Document everything.
>
> Light is the foundation of the modern network. Now you know how it works. Thank you. I'd love your questions.

### Core topics (explained)
- **400G/800G/1.6T optics:**
  - **Explanation:** data-centre and backbone speeds keep climbing, mostly by adding lanes and using richer modulation (PAM4) in the same pluggable shapes. Higher speeds mean tighter loss budgets and more cleaning discipline.
- **Coherent pluggables:**
  - **Explanation:** coherent technology (phase and amplitude modulation with digital signal processing), once found only in large transport systems, is now available in small pluggable modules such as 400ZR. This brings long-distance DWDM into routers and switches directly.
- **Higher-density cabling:**
  - **Explanation:** AI and cloud clusters need huge numbers of fibres, so connectors with more fibres per plug (MPO and very-small-form-factor types) and high-fibre-count cables are growing in use.
- **Hollow-core fibre (emerging):**
  - **Explanation:** light travels mostly through air instead of glass, giving lower latency (roughly 30% less) and reduced non-linear effects. It is still emerging and not yet a mainstream choice, but worth knowing.
- **Key takeaways (the five things to remember):**
  1. **Choose the right fibre:** match type and cable to distance, speed and environment.
  2. **Calculate the budget:** prove the link works on paper, with margin, before you build.
  3. **Keep connectors clean:** dirt is the leading cause of faults.
  4. **Design diverse paths:** redundancy only counts if the physical routes differ.
  5. **Document everything:** test results, routes and labels are what make operation possible years later.

### Related topics
- **Hollow-core fibre:** light travels mostly through air, giving lower latency (roughly 30%) and low nonlinear effects; still emerging, with limited deployment.
- **C+L (C-band plus L-band) band and space-division multiplexing (SDM):** more spectrum or multiple cores/fibres in one cable to increase capacity.
- **Co-packaged optics (CPO):** optics integrated next to the switch chip to reduce power and increase bandwidth density.
- **AI and cloud demand:** large GPU (Graphics Processing Unit) and compute clusters need very high-density, high-bandwidth, low-latency fibre.
- **Access networks:** FTTH and PON (GPON, XGS-PON) continue to expand fibre to premises.
- **Fibre sensing:** fibre used as a sensor (e.g. distributed acoustic and temperature sensing) for monitoring pipelines, perimeters and infrastructure.
- **Automation and digital records:** fibre inventory, GIS (Geographic Information System) mapping, and automated optical monitoring.
- **Sustainability:** power per bit is a growing design factor for optics.

### Timeline for your infographic
`1G (2000s) → 10G → 40/100G → 400G → 800G → 1.6T`

### Likely questions
- *"Which trend matters most for us?"* Depends on use case. In general: the choice to install SMF and sufficient spare fibre now keeps all future upgrade paths open.

---

## Appendix A: Glossary of Abbreviations and Terms

### A1. Abbreviations (A to Z)

| Abbreviation | Full form | In plain words |
|---|---|---|
| **ADSS** | All-Dielectric Self-Supporting | Aerial cable with no metal parts, strung between poles |
| **AI** | Artificial Intelligence | Source of heavy new demand for fibre in data centres |
| **AOC** | Active Optical Cable | Fibre cable with optics built into each end (up to about 100 m) |
| **APC** | Angled Physical Contact | 8° angled polish, usually green; reflects light away; return loss about 60 dB or better |
| **APD** | Avalanche Photodiode | Photodiode with internal gain; more sensitive, needs higher voltage |
| **BER** | Bit Error Rate | Fraction of received bits that are wrong |
| **BFD** | Bidirectional Forwarding Detection | Protocol that detects link failure very quickly |
| **BiDi** | Bidirectional | Optic that sends and receives on different wavelengths over a single fibre |
| **Cat6 / Cat6a** | Category 6 / 6a | Twisted-pair copper network cable (100 m limit) |
| **C-band** | Conventional band | Wavelengths of about 1530-1565 nm; the main DWDM window |
| **CDR** | Clock and Data Recovery | Circuit that rebuilds timing and decides 0 or 1 for each bit |
| **C+L** | C-band plus L-band | Using both bands to roughly double usable spectrum |
| **CPO** | Co-Packaged Optics | Optics built next to the switch chip to save power |
| **CRC** | Cyclic Redundancy Check | Error-detection code; CRC errors mean corrupted frames |
| **CWDM** | Coarse Wavelength Division Multiplexing | 20 nm channel spacing; up to 18 channels; lower cost |
| **DAC** | Direct Attach Copper | Short copper cable with plugs built in (a few metres) |
| **DDM** | Digital Diagnostic Monitoring | Another name for DOM |
| **DFB** | Distributed Feedback laser | Laser with a built-in grating giving a very narrow, stable wavelength; used for single-mode |
| **DOM** | Digital Optical Monitoring | Transceiver readout of power, temperature and voltage |
| **DR4** | 500 m reach, 4 lanes | 400G optic using 4 parallel single-mode fibre pairs |
| **DSP** | Digital Signal Processing | Chip-based maths that cleans up a received signal |
| **DWDM** | Dense Wavelength Division Multiplexing | Tightly packed channels (40-96+); long haul; higher cost |
| **EDFA** | Erbium-Doped Fibre Amplifier | Optical amplifier that boosts all DWDM channels at once |
| **EMB** | Effective Modal Bandwidth | Bandwidth of multimode fibre, in MHz·km |
| **EMI** | Electromagnetic Interference | Electrical noise from motors, power lines, radio, lightning |
| **EML** | Externally Modulated Laser | Steady laser plus a separate modulator for a cleaner high-speed signal |
| **ER4** | 40 km reach, 4 wavelengths | 100G optic for 40 km using 4 wavelengths |
| **ER** | Extended Reach | Optics for about 40 km |
| **ERPS** | Ethernet Ring Protection Switching | Fast ring protection for Ethernet (ITU-T G.8032) |
| **FEC** | Forward Error Correction | Extra data that lets the receiver fix errors itself |
| **FR4** | 2 km reach, 4 wavelengths | 400G optic sending 4 wavelengths over one fibre pair |
| **FRR** | Fast Reroute | Pre-computed backup path that takes over in milliseconds |
| **FTTH** | Fibre To The Home | Fibre all the way to a customer's premises |
| **G.652 etc.** | ITU-T G.652 / G.654 / G.655 / G.657 | ITU-T numbers for single-mode fibre types (G.657 A1/A2 = bend-insensitive grades) |
| **G.8032** | ITU-T G.8032 | Standard for Ethernet ring protection (ERPS) |
| **GIS** | Geographic Information System | Mapping system used to record cable routes |
| **GPON** | Gigabit-capable Passive Optical Network | Common PON standard (about 2.5 Gbps downstream) |
| **GPU** | Graphics Processing Unit | Chip used in AI clusters, which need dense, fast fibre |
| **HCS** | Hard-Clad Silica | Another name for PCS (glass core with a hard polymer cladding) |
| **ID** | Identifier | A unique name or number (e.g. link ID) |
| **IEC** | International Electrotechnical Commission | Standards body for fibre, cable and test methods |
| **IEEE** | Institute of Electrical and Electronics Engineers | Standards body behind Ethernet (IEEE 802.3) |
| **InGaAs** | Indium Gallium Arsenide | Semiconductor used for photodiodes at 1310/1550 nm |
| **IP** | Internet Protocol | Layer-3 protocol that addresses and routes traffic |
| **IRU** | Indefeasible Right of Use | Long-term lease of fibre capacity or strands |
| **ISO** | International Organization for Standardization | Joint cabling standards with IEC (e.g. ISO/IEC 11801) |
| **ITU-T** | International Telecommunication Union, Telecommunication Standardization Sector | Defines fibre types such as G.652 |
| **LAG** | Link Aggregation Group | Several links bundled into one; survives a member failing |
| **L-band** | Long-wavelength band | Wavelengths of about 1565-1625 nm; added to expand capacity |
| **LC** | Lucent Connector | Small connector (1.25 mm ferrule); standard on modern transceivers |
| **LED** | Light-Emitting Diode | Cheap, wide-beam light source for short, slow links |
| **LOF** | Loss of Frame | Alarm: light arrives but data framing is not recognised |
| **LOS** | Loss of Signal | Alarm: no light detected at the receiver |
| **LR4** | 10 km reach, 4 wavelengths | 100G/400G optic using 4 wavelengths over one fibre pair |
| **LR** | Long Reach | Optics for about 10 km on single-mode |
| **LSZH** | Low Smoke Zero Halogen | Jacket material that gives little smoke and no toxic halogen gas in a fire |
| **MFD** | Mode Field Diameter | Effective width of the light beam inside single-mode fibre |
| **MMF** | Multimode Fibre | Fibre with a 50 µm core and many light paths; used for short distances |
| **MPLS** | Multiprotocol Label Switching | Technique for forwarding traffic along pre-set paths |
| **MPO** | Multi-fibre Push-On | Connector holding 12 or more fibres |
| **MSA** | Multi-Source Agreement | Industry agreement that standardises module shapes and specs |
| **MTP** | MTP (brand of MPO) | High-performance MPO connector variant from US Conec, built on the MT (Mechanical Transfer) ferrule |
| **NA** | Numerical Aperture | How wide a cone of light the fibre can accept |
| **NRZ** | Non-Return-to-Zero | Signalling with 2 levels (1 bit per symbol) |
| **OADM** | Optical Add-Drop Multiplexer | Adds or removes individual wavelengths along a route |
| **ODF** | Optical Distribution Frame | Rack or panel where cables are terminated and patched |
| **OD** | Outer Diameter | Overall thickness of a cable |
| **OEM** | Original Equipment Manufacturer | The brand that made the device (compared with third-party parts) |
| **OFC** | Optical Fibre Cable | Cable of thin glass strands that carries data as light |
| **OFNP** | Optical Fibre Nonconductive Plenum | Fire rating for cable in air-handling spaces (plenums) |
| **OFNR** | Optical Fibre Nonconductive Riser | Fire rating for cable running between floors |
| **OLTS** | Optical Loss Test Set | Light source plus power meter that measures end-to-end loss |
| **OM1** | Optical Multimode grade 1 | Legacy 62.5 µm multimode fibre |
| **OM2** | Optical Multimode grade 2 | Legacy 50 µm multimode fibre |
| **OM3** | Optical Multimode grade 3 | Laser-optimised 50 µm multimode; 10G to 300 m |
| **OM4** | Optical Multimode grade 4 | Higher-bandwidth 50 µm multimode; 10G to 400 m |
| **OM5** | Optical Multimode grade 5 | Wideband multimode that supports multi-wavelength (SWDM) use |
| **OM** | Optical Multimode | Prefix for multimode fibre grades (OM1 to OM5) |
| **OPGW** | Optical Ground Wire | Earth wire of a power line that contains fibres inside |
| **OS1** | Optical Single-mode grade 1 | Single-mode fibre in indoor tight-buffered cable; higher loss (about 1 dB/km max) |
| **OS2** | Optical Single-mode grade 2 | Single-mode fibre in outdoor/long-distance cable; low loss (about 0.4 dB/km max) |
| **OSFP** | Octal Small Form-factor Pluggable | 8-lane module for 400G/800G |
| **OSNR** | Optical Signal-to-Noise Ratio | How strong the signal is compared with noise in amplified links |
| **OS** | Optical Single-mode | Prefix for single-mode fibre grades (OS1, OS2) |
| **OTDR** | Optical Time-Domain Reflectometer | Instrument that sends pulses and reads echoes to map the fibre |
| **OTN** | Optical Transport Network | Standard way to carry data over wavelengths in transport networks |
| **PAM4** | 4-level Pulse Amplitude Modulation | Signalling with 4 light levels (2 bits per symbol) |
| **PCS** | Plastic-Clad Silica | Glass core with a plastic cladding; medium reach |
| **PIN** | P-Intrinsic-N photodiode | Standard, low-noise photodiode named for its three layers |
| **PMD** | Polarisation Mode Dispersion | Pulse spreading because two light polarisations travel at slightly different speeds |
| **PMMA** | Polymethyl methacrylate | Acrylic plastic used for the core of plastic optical fibre |
| **PoE** | Power over Ethernet | Power delivered over copper network cable (not possible over fibre) |
| **POF** | Plastic Optical Fibre | Fibre with a plastic core of about 1 mm; very short reach |
| **PON** | Passive Optical Network | One fibre shared by many users through passive splitters |
| **QPSK** | Quadrature Phase-Shift Keying | Coherent modulation that encodes data in the phase of the light |
| **QSFP28** | Quad SFP, 28 Gbps lanes | 100G version of QSFP |
| **QSFP-DD** | Quad SFP Double Density | 8-lane module for 400G and beyond |
| **QSFP** | Quad Small Form-factor Pluggable | Module with 4 lanes (40G/100G) |
| **QSFP+** | Quad SFP, enhanced | 40G version of QSFP |
| **RMA** | Return Merchandise Authorization | Process for returning a faulty item to the vendor |
| **ROADM** | Reconfigurable Optical Add-Drop Multiplexer | OADM that can be reconfigured remotely |
| **ROW** | Right of Way | Legal permission to run cable along a route |
| **RSTP** | Rapid Spanning Tree Protocol | Prevents Ethernet loops and re-converges after failures |
| **Rx** | Receive | Receiving side of a link |
| **SC** | Subscriber Connector | Push-pull connector (2.5 mm ferrule), common in telecom |
| **SDH** | Synchronous Digital Hierarchy | Telecom transport standard with built-in protection switching |
| **SDM** | Space-Division Multiplexing | Multiple cores or fibres in one cable to add capacity |
| **SFP28** | SFP, 28 Gbps lane | Same size as SFP; 25G |
| **SFP** | Small Form-factor Pluggable | Small module for 1G ports |
| **SFP+** | Enhanced Small Form-factor Pluggable | Same size as SFP; 10G |
| **Si** | Silicon | Semiconductor used for photodiodes at 850 nm |
| **SMF** | Single-Mode Fibre | Fibre with a ~9 µm core and one light path; used for long distances |
| **SNMP** | Simple Network Management Protocol | Standard way to collect data from network devices |
| **SRLG** | Shared Risk Link Group | Links that fail together because they share a duct, bridge or building |
| **SR** | Short Reach | Optics for about 100 m on multimode |
| **ST** | Straight Tip | Twist-lock connector, mostly legacy |
| **SWDM** | Shortwave Wavelength Division Multiplexing | Multiple wavelengths around 850-953 nm on OM5 fibre |
| **TCO** | Total Cost of Ownership | Purchase + installation + power + maintenance + upgrades |
| **TEC** | Thermoelectric Cooler | Small heater/cooler that keeps a laser at a stable temperature |
| **TIA-568** | Telecommunications Industry Association standard 568 | Structured cabling standard, includes fibre test tiers |
| **TIA-606** | Telecommunications Industry Association standard 606 | Labelling and administration standard |
| **TIR** | Total Internal Reflection | Effect that keeps light bouncing inside the fibre core |
| **Tx** | Transmit | Sending side of a link |
| **UPC** | Ultra Physical Contact | Standard polish, usually blue; return loss about 50 dB or better |
| **UV** | Ultraviolet | Sunlight radiation that can degrade cable jackets |
| **VCSEL** | Vertical-Cavity Surface-Emitting Laser | Low-cost 850 nm laser for multimode links |
| **VFL** | Visual Fault Locator | Red laser pen that shows breaks and bends in short fibres |
| **WAN** | Wide Area Network | Network linking distant sites |
| **WDM** | Wavelength Division Multiplexing | Many wavelengths (colours) on one fibre pair |
| **xGBASE-yy** | Ethernet naming code | Speed + BASE (baseband) + reach/medium, e.g. 10GBASE-LR = 10 Gbps, Long Reach; 100BASE-FX = 100 Mbps over fibre |
| **XGS-PON** | 10-Gigabit-capable Symmetric Passive Optical Network | PON standard with 10 Gbps in both directions |
| **ZR** | Z Reach | Longest standard class, about 80 km and beyond (the Z has no formal expansion) |
| **TIA** (in receivers) | Transimpedance Amplifier | Receiver amplifier that turns the tiny photodiode current into a voltage |
| **TIA** (in standards) | Telecommunications Industry Association | US standards body for cabling (TIA-568, TIA-606) |

### A2. Units and number shorthand

| Symbol | Meaning | In plain words |
|---|---|---|
| **dB** | decibel | Relative power ratio; 3 dB is about half or double, 10 dB is 10x |
| **dBm** | decibel-milliwatt | Absolute power; 0 dBm = 1 mW |
| **mW** | milliwatt | One-thousandth of a watt |
| **nm** | nanometre | One-billionth of a metre; used for wavelength |
| **µm** | micrometre (micron) | One-millionth of a metre; used for fibre size |
| **km** | kilometre | 1000 metres |
| **ms** | millisecond | One-thousandth of a second |
| **µs** | microsecond | One-millionth of a second |
| **Mbps** | megabits per second | Million bits per second |
| **Gbps** | gigabits per second | Billion bits per second |
| **Tbps** | terabits per second | Trillion bits per second |
| **MHz** | megahertz | Million cycles per second |
| **GHz** | gigahertz | Billion cycles per second |
| **MHz·km** | MHz times km | Modal bandwidth: usable bandwidth over one km of multimode fibre |
| **ps/(nm·km)** | picoseconds per nanometre per kilometre | Unit of chromatic dispersion |
| **1G, 10G, 400G, 1.6T** | Gigabit / Terabit per second | Shorthand for link speed: 10G = 10 Gbps, 1.6T = 1.6 Tbps |

### A3. Key terms (not abbreviations)

| Term | Meaning |
|---|---|
| **Core / Cladding** | Inner light-carrying region / surrounding layer that keeps light inside |
| **Coating / Buffer** | Protective plastic layers around the glass |
| **Mode** | A distinct path (field pattern) light can take in the core |
| **Step-index / Graded-index** | Abrupt vs smooth change of refractive index across the core |
| **Refractive index** | How much a material slows light compared with a vacuum |
| **Attenuation** | Loss of signal power (in dB or dB/km) |
| **Dispersion** | Spreading of light pulses over distance (modal, chromatic, PMD) |
| **Modal dispersion** | Pulse spreading because modes arrive at different times |
| **Chromatic dispersion** | Pulse spreading because different wavelengths travel at different speeds |
| **Modulation** | Switching or varying the light so that it carries data |
| **Link budget** | Allowed loss between transmitter and receiver |
| **Margin** | Safety reserve (about 3 dB) kept on top of the calculated loss |
| **Insertion loss / Return loss** | Light lost passing through / light reflected back toward the source |
| **Pigtail** | Fibre with a connector on one end only |
| **Patch cord** | Fibre with connectors on both ends |
| **Simplex / Duplex** | One fibre / a pair of fibres (one for each direction) |
| **Fusion splice / Mechanical splice** | Permanent melted joint / aligned joint held in a sleeve |
| **Dark fibre** | Unlit fibre you lease or own and light with your own equipment |
| **Transceiver** | Pluggable module with both a transmitter and a receiver |
| **Multiplexer / Demultiplexer** | Combines wavelengths onto one fibre / separates them again |
| **Protection switching** | Automatic move of traffic to a backup path after a failure |
| **Baseline** | Recorded normal values (loss, power, OTDR trace) used for later comparison |

---

## Appendix B: Standards Cheat Sheet

| Area | Standard | What it covers |
|---|---|---|
| Single-mode fibre | ITU-T G.652, G.654, G.655, G.657 | Fibre types and properties |
| Fibre and cable (IEC) | IEC 60793, IEC 60794 | Optical fibre and cable specifications |
| Multimode fibre | ISO/IEC 11801 (OM1-OM5), TIA-492 | Fibre classes and bandwidth |
| Structured cabling | TIA-568.3, ISO/IEC 11801 | Cabling design and performance |
| Labelling and records | TIA-606 | Administration and labelling |
| Ethernet optics | IEEE 802.3 | 1G to 800G optical interfaces |
| Connector inspection | IEC 61300-3-35 | End-face quality criteria |
| Transceiver management | SFF-8472, SFF-8636, CMIS | DOM/DDM and module interfaces |
| Laser safety | IEC 60825 | Laser classes and safety |
| Optical transport | ITU-T G.709 (OTN), G.694 (DWDM grid) | Transport and wavelength grids |

> Standards are revised periodically. Verify the current edition before using one in a purchase specification.

---

## Appendix C: Suggested Learning Order

If you are new to this topic, learn in this order:

1. **Principles first** (slides 2-8): why fibre, transmitter, fibre (TIR), receiver, fibre classification (modes, index profile, material)
2. **Physical components** (slides 9-11): cable, connectors, transceivers
3. **Calculation skill** (slide 12): practise the link budget with 3-4 examples
4. **Hands-on practice** (slides 15-16): ask a colleague to show you cleaning, a fibre scope, an OTDR trace and DOM readings on a real device
5. **Design thinking** (slides 13-14, 17): WDM, redundancy, planning and procurement
6. **Awareness** (slide 18): future trends

### Practice exercises
- Calculate the link budget for three different links (e.g. 2 km, 10 km, 40 km) and choose suitable optics.
- Read the datasheet of one SFP+ module and identify Tx power, Rx sensitivity, wavelength and reach.
- Sketch a ring and a mesh topology and mark which cuts each can survive.
- Look at one real OTDR trace and name every event.
- Write a one-page troubleshooting checklist for a "link down" case.

---

*Always verify exact specifications against vendor datasheets and the relevant standard before using them in design or procurement decisions.*
