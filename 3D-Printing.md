[[https://github.com/buzzfeed-openlab/big-picture/blob/master/assets/printers.jpg]]

## LulzBot Mini

### Overview

Pros:

- Beginner friendly
- Free CURA software to drive it
- Auto levels bed, cleans extruder, handles cool-down

Cons:

- Smaller bed
- Often less precise
- Fewer advanced settings
- Hard to find 3mm filament
- Must be plugged into computer the entire time while printing

### Quick Start

This will walk through printing a simple coaster.

### Tips and Tricks

#### Extruding too much?
<div align="left">
<img src="https://github.com/buzzfeed-openlab/big-picture/blob/master/assets/extruding-too-much.gif" alt="lulzbot extruding too much" width="512"></img>
</div>

To fix, change the "flow %" in CURA. For most things 89% seems to work pretty well, but if your print has large, solid surfaces (> 75mm by 75mm) you might need to bump it down even more (try 87%).

<div align="left">
<img src="https://github.com/buzzfeed-openlab/big-picture/blob/master/assets/change-flow-percent.png" alt="change flow percent" width="512"></img>
</div>

#### Printing flexible PLA on the Lulzbot?
It might get stuck to the bed! When it does, it's a huge pain to scrape off!

Fortunately, there's kapton tape. It's hard to get onto the bed, but will save you a lot of time in the long run.

<div align="left">
<img src="https://github.com/buzzfeed-openlab/big-picture/blob/master/assets/tape.png" alt="tape" width="512"></img>
</div>

### Known Problems

- Sometimes when you press "Control" in CURA it will fail to connect to the Lulzbot. Only known fix is to –sometimes repeatedly– flip the Lulzbot off and on, unplug / plug it back into the computer, and restart CURA.
- When the extruder moves up and down, a kind of loud and alarming clicking noise comes from gears somewhere. Ben and Wes looked at this but had no idea what was wrong.



## MakerGear M2

### Overview

Pros: 

- Larger bed
- Precise
- 1.7mm filament is easy to find
- Lots of advanced controls
- You can start a print, then unplug your computer and do other things

Cons:

- You have to manually level the bed and clean the extruder
- Simplify 3d software can be... less than simple
- More precision often means longer prints


### Quick Start

### Tips and tricks

- There's an awesome troubleshooting guide here: [https://www.simplify3d.com/support/print-quality-troubleshoting](https://www.simplify3d.com/support/print-quality-troubleshooting/)
- When printing long thin things, sometimes the first couple layers will stick fine but the print will come unstuck and become misaligned later on. This might be because the fan is cooling the thin parts of the print too quickly causing them to change shape. Try disabling fans altogether, or only turning them on well into the print.
- For large substantial things, it might be tempting to leave the fans off. Unfortunately this can cause things to cool unevenly and warp in strange ways.


### Known Problems

- Sometimes when you power the MakerGear on it starts to make a horrible grinding noise. Don't print while it's making that noise. Flip it off and on –sometimes repeatedly– until it stops making that noise.
