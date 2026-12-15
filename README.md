# Bass Rewiring & Custom Knobs

![image](images/FinalKnobs.JPG)

After I got familiar with playing I thought the electronics on my Yamaha TRBX174 was silly, so I reworked the bass so that it made more sense for me. This repo is to document how I did so.

## Project Purpose
As I got more comfortable with playing I thought that it didn't make sense to have Volume, Volume, Tone configuration because I'd rather switch between the bridge-only, neck-only, and both pickup configurations with a toggle switch. With that I wanted a master volume and a master EQ, but since my bass is passive I could only do a cut EQ.

## The circuit
![image](circuit/guitarPickupPlan.png)
How this works is that the precision pickup is connected to left terminal of the switch and the jazz pickup on the right terminal. On selection:

- The left position outputs the precision pickup signal only.
- The middle position outputs both pickups.
- The right position outputs the jazz pickup signal only.

From there, the hot line routes into the top layer of the stacked potentiometer which has a 0.0022uF capacitor so that it acts similar to a treble cut. Then the output goes into the bottom layer that has a 0.047uF capacitor for a bass cut. Finally, the hot and ground reach the master volume then the output jack. 

### Parts
| Part | Value | Purpose |
|------|-------|---------|
| [Metric 3 Position Pickup Selector Toggle Switch](https://guitarrepairparts.com/collections/toggle-switches/products/wd-music-mslpb3w-metric-3-position-toggle-box-switch-for-les-paul-style-guitars-black-tip) | Qty. 1 | Pickup selection |
| [ALPHA 250k Potentiometer, Audio Taper, 6mm Solid-Shaft](https://guitarrepairparts.com/products/alpha-250k-potentiometer-audio-taper-6mm-solid-shaft?_pos=1&_sid=c9381761b&_ss=r) | A250k - Qty. 1 | Master Volume |
| [250k Stacked Concentric Potentiometer, Metric Shafts](https://guitarrepairparts.com/products/wd-250k-stacked-concentric-potentiometer-metric-shafts?_pos=1&_sid=0d634433f&_ss=r&_su_rec=NW5jfHAEkgMkt-rMGEhKsAiyqI93cVroD_cJIlTfG371u7XEYCWPDdh36PSi5X6gyQe-ub85j0LWwUQKqfN4v7XlYoxo2_nzG8d_X48Uj46J2ch283LoIWsZktluKLnrQ3AP2XCW-Rlr4SYpkJBALZfC5KgFb2RWwOG_7M6YRkxr9uinS36z_gwozfXT6RDbZWvoi0K2A91jA22EvT7PtstUGdv0ydThW2H-UPVnuRel1yN8pti-NpO0ZtBwgtT_802G642a3giu6Ek7GRwll9yX0MbDKqRZfgMehse9AM2H6feOkRApmPXoDpBTu0A5mT5JQOmG2Yyw6Q06owHxVZScLyLV75FVqdxIPXYearTyhaZcKjBveXpROdy0GHx7K5-58z8OVCPQH5laOg&_su_rec_id=f6aadd3e-e1c9-4829-b814-422d817e9e0a-1797326497) | A250k, A250k - Qty. 1 | EQ - Bass/Treble Cut |
| 0.0022uF Capacitor | Qty. 1 | Filters out higher frequencies with the dual-stack|
|0.047uF |Qty. 1| Filters out lower frequencies with the dual-stack|

## Designing the knobs
Measured shaft dimensions with calipers, then iterated.

| Version | Pot. | Change | Result |
|---------|-----|--------|--------|
| Single V1.a | single | Shaft diameter -> 6.1mm | Too Tight |
| Single V1.b | single | Shaft diameter -> 6.2mm | Snug fit -> used diameter |
| Single V1.c | single | Shaft diameter -> 6.3mm | Too Loose |
| [Volume Knob](cad/singleKnob/V2%20-%20Volume%20Knob.step) | single | Added slit for position indicator | Final |
| Stacked V1 | dual-stack | Lower shaft diameter -> 8.2mm | too loose |
| [Tone Knobs](cad/stackedKnob/V2%20-%20Lower%20Diameter%20-%208.15mm/) | dual-stack | Lower shaft diameter -> 8.15mm | Final |

## What I learned
From this project I was able to experience a full engineering process, from problem -> ideation -> iteration -> solution. I also learned how to solder and going from a 3D model to a 3D-printed rendition.

---
## File Directory
 - #### [Cad](cad/)
    - Contains all version files for each Knob iteration for both types of knobs
 - #### [Circuit](circuit/)
    - Contains the images of the original TRBX174 circuit, my circuit, and the DIY editor file that I used to make the schematic
 - #### [Images](images/)
    - Has all of the images I took during the making of the knobs

---
## To Do:
There are two more things that this project requires. The first of which is to change the stock pickups with the Seymour Duncan Quarter Pound PJ set. This is so I can have an initial louder sound and get more out of the toggle switch and EQ than my current pickups provides. The second task is to fully update this repo with all of the details of this project :). 
