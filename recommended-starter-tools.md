# Recommended Starter Tools

Start with tools that help you assemble a circuit, inspect it, and find a fault.
An oscilloscope is useful, but it will not rescue a loose jumper wire or a USB
cable that only carries power.

This list is arranged by when the tool becomes useful. You do not need to buy
all of it before the first project.

## Solderless Minimum

| Tool | What to look for | What it helps with |
|---|---|---|
| Digital multimeter | DC voltage, resistance, and audible continuity mode | Checks power rails, broken wires, shorts, and resistor values |
| Small flush cutters | Fine electronics jaws | Trims component leads, cable ties, and small wire |
| Wire stripper | Works cleanly with the wire sizes you use | Removes insulation without cutting conductors |
| Fine tweezers | Straight or angled tip | Places jumpers and handles small components |
| Small screwdriver set | Phillips and flat bits | Terminals, enclosures, and board mounting |
| Good desk light | Bright, movable, neutral light | Makes labels, solder bridges, and pin positions easier to see |
| Magnifier | Hand lens, headband, or desk lens | Helps inspect small labels and solder joints |

The multimeter is the first diagnostic tool to buy. Use continuity mode only on
an unpowered circuit. Measure current in series with the circuit, never by
placing the meter's current inputs directly across power and ground. SparkFun's
[multimeter guide](https://learn.sparkfun.com/tutorials/how-to-use-a-multimeter/)
shows both checks and explains the common current-measurement mistake.

## Soldering Essentials

You can start with pre-soldered boards and jumper wires. Add soldering tools when
you begin using modules with loose headers or moving tested circuits off the
breadboard.

| Tool or supply | What to look for | Avoid |
|---|---|---|
| Temperature-controlled soldering iron | Pencil-style iron, stable stand, replaceable fine and medium tips | Soldering guns, torches, and uncontrolled high-power tools for PCB work |
| Iron stand and tip cleaner | Stable stand with brass wool or a damp sponge | Resting a hot iron on the bench |
| Electronics solder | Thin rosin-core electronics solder; choose lead-free or leaded according to local rules and your working practices | Acid-core solder or plumbing flux |
| Electronics flux | No-clean or rosin flux intended for electronics | Acid flux |
| Fume control | Good ventilation or a filtered extractor close to the work | Breathing the visible flux fumes |
| Helping hand or small PCB vise | Stable, heat-resistant board support | Holding the joint in your fingers |
| Desoldering braid | Fine electronics braid | Pulling parts loose while solder is solid |
| Solder sucker | Spring or powered pump | Reheating one joint repeatedly without letting the board cool |

Adafruit's
[Guide to Excellent Soldering](https://learn.adafruit.com/adafruit-guide-excellent-soldering)
recommends a proper pencil-style iron, a safe stand, electronics solder,
ventilation, and diagonal cutters. It also warns against acid-core solder,
torches, and soldering guns for circuit-board work.

> [!WARNING]
> A soldering iron can burn skin, damage a work surface, and start a fire. Keep
> it in a stable stand, unplug it when finished, ventilate the work area, and
> wash your hands after handling solder and flux. Keep food and drinks away from
> the bench.

## Useful Bench Upgrades

Buy these when fault-finding or repeat builds justify them:

| Tool | When it earns its place |
|---|---|
| Adjustable bench power supply with current limiting | Testing circuits without relying on a computer's USB port and catching shorts before parts overheat |
| USB power meter | Checking whether a cable and USB supply are delivering useful voltage and current |
| Logic analyser | Inspecting I2C, UART, SPI, and other digital buses |
| USB-to-UART adapter with 3.3 V logic | Recovering or flashing boards without a working onboard USB interface |
| ESD mat and wrist strap | Regular handling of loose modules and static-sensitive components |
| Digital calliper | Measuring boards, connectors, and enclosures before drilling or printing |
| Label maker | Keeping cables, bins, and finished devices identifiable |

A low-cost logic analyser is usually more useful for ESPHome sensor buses than
an entry-level oscilloscope. Add an oscilloscope when you need to inspect analog
signals, timing edges, power noise, or faults that a multimeter and logic
analyser cannot show.

## Consumables

Keep a small supply of:

- heat-shrink tubing
- insulated hookup wire in several colours
- solid-core breadboard wire
- cable ties
- isopropyl alcohol intended for electronics cleaning
- lint-free swabs or wipes
- spare soldering tips appropriate for the station
- desoldering braid

Use colour consistently. Red for positive supply and black for ground are easy
habits that prevent avoidable mistakes. Pick another consistent colour pair for
I2C SDA and SCL.

## What Can Wait

- oscilloscope
- hot-air rework station
- microscope
- component tester
- crimping tools for connector families you do not use yet
- 3D printer
- large bench power supply

These tools are useful once your projects need them. They are poor substitutes
for a decent multimeter, a safe soldering setup, and careful wiring.

> [!CAUTION]
> The tools on this page are for low-voltage electronics. Do not use hobby
> probes, breadboards, jumper wires, or an unrated multimeter on mains voltage.
> Mains work requires correctly rated equipment, training, enclosures, and local
> electrical-safety compliance.

For the matching parts list, see
[Recommended Starter Hardware](https://github.com/homeautomatorza/ESPHome-Modules/wiki/recommended-starter-hardware).

## Further Reading

- [SparkFun: How to Use a Multimeter](https://learn.sparkfun.com/tutorials/how-to-use-a-multimeter/)
- [Adafruit: Guide to Excellent Soldering](https://learn.adafruit.com/adafruit-guide-excellent-soldering)
- [Adafruit: Breadboards for Beginners](https://learn.adafruit.com/breadboards-for-beginners)
