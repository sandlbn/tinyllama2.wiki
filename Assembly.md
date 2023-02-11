### Required tools
- Soldering iron, preferably one with interchangable tips. I recommend using a small conical tip for most work + a slightly larger bevel/chisel tip for SMD drag-soldering.
- Solder. Obviously. Solder containing lead is easier to use, though maybe not as healthy as lead-free.
- Flux. Either liquid, thick, pasty, pen-fed, whatever. Lots of flux equals good soldering. No flux means pain.
- IPA (isopropyl alcohol) and some lint-free paper towels + a toothbrush, to clean up any flux residue the board after you're done soldering.
- Solder wick, unless you're a soldering god and never make mistakes.
- Digital multimeter, for checking connections.

### Optional tools
- Hot air rework station. Makes soldering certain SMD components easier.
- Oscilloscope, for troubleshooting signals.

### Buying decisions
1. Buy a complete, assembled and tested system.  
Check the [Vogons thread](https://www.vogons.org/viewtopic.php?t=84880) for availability.
2. Get the PCB manufactured yourself using the gerber files included in the [kicad/fabrication](https://github.com/eivindbohler/tinyllama2/tree/main/kicad/fabrication) folder. I recommend [JLCPCB](https://jlcpcb.com). Parts can be ordered as you like. To keep the cost down and avoid having to modify the KiCad design/layout, I suggest using [LCSC](https://www.lcsc.com) for most of the components, as that's what I'm using myself ([[BOM|BOM]]).

### Assembly
Start by cleaning the TinyLlama PCB properly with IPA.  

Solder all components onto the board. As always, it's easier to start with the low-profile ones first, like resistors and capacitors. If you do the large, tall components first, it can be hard to reach the smaller ones, or get a good angle on the soldering iron.
If you're willing to spend slightly more, I recommended you let the PCB manufacturer pre-assemble most of the common components for you. Plus, some of the SMD components can be fairly tricky to solder without solderpaste and a heat gun (or even better, a reflow oven).  
Tip: [JLCPCB](https://jlcpcb.com) offers assembly and lets you pick components from the [LCSC](https://www.lcsc.com) parts library.
  
Most of the components should be fairly easy to solder with a good soldering iron, lots of flux and good eyesight or a magnifying lens. The CS4237B TQFP-100 package can be tricky, though. I recommend lining the IC up perfectly, tacking two pins on opposite corners of the package in place, and then carefully and with a small amount of solder on a beveled/chiseled tip drag-soldering each side. Triple-check that none of the pins are shorted by excess solder. Shining a bright light from behind the board makes it easier to detect bridges. Remove any bridges carefully with a solder wick and tack the pins you touched with the wick again with a small conical tip. Remember, you can never use too much flux!  
If you haven't used the drag-solering technique before, look at a few [YouTube videos](https://www.youtube.com/results?search_query=drag+soldering) first.