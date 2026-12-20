# Arduino Mini CNC Pen Plotter from DVD Drives

A compact DIY XY pen plotter built using Arduino, stepper motor drivers and salvaged DVD-drive mechanisms to write and draw on paper. The project reuses the optical drives' precision linear carriages, guide rails and lead screws as a low-cost two-axis motion platform.

![Assembled Arduino mini CNC pen plotter](design-visuals/assembled-mini-cnc-pen-plotter.webp)

## Hardware design

| Component | Purpose |
| --- | --- |
| Arduino | Motion control |
| Stepper motor drivers | Drive the two linear axes |
| Two DVD-drive mechanisms | Orthogonal linear movement |
| Pen holder and actuator assembly | Writing tool mount and apparent pen-lift mechanism |
| Custom frame and threaded supports | Mechanical mounting and height adjustment |
| Spiral cable wrap | Wiring organization |

## Control principle

The Arduino commands the stepper drivers to move the two perpendicular lead-screw stages. Coordinating both axes produces a two-dimensional pen path relative to the paper. A pen-lift mechanism allows movement between strokes without marking the paper.

![Stepper drive and controller assembly](design-visuals/stepper-drive-and-controller-assembly.webp)

## Documentation

- [Technical overview (PDF)](documentation/arduino-mini-cnc-pen-plotter-technical-overview.pdf) — mechanical arrangement, control architecture and commissioning considerations.
- [Prototype photographs](design-visuals/) — original photographs of the assembled hardware.

## Project status

Historical hobby prototype documented from original photographs and the builder's description. Original firmware, circuit schematics, driver part numbers, pin assignments and measured performance are not available. The control architecture is conceptual, not a reconstruction of the original wiring.

**Designer:** M Haider Iqbal | [eemhi.com](https://eemhi.com)
