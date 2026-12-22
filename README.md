# LocomotionDatabase
The dataset consists of locomotion and waving motion capture of 44 people, split into eight groups of five people based on gender, height and BMI. 
40 of these were used in the paper "That's Not My Walk Motion Preferences and Recognizability on Photorealistic Avatars" published at CHI 2027. There are also four additional captures that were not used in the paper.

Each participant was given a number, ranging from S01 to S44. Originally, 44 people were recorded, each performing a range of locomotion and waving motions. 
The data from 40 people was used in the paper. The 40 were chosen to best match the desired criteria for gender, height and BMI. 
Eight body-type groups were defined with two levels per Gender (male vs. female), BMI (high vs. low), and Height (short vs. tall).
The high-BMI group targeted participants with BMI >= 30, and low-BMI < 25.
Tall males were 177.8cm (5'10") or taller and short males were 171.2cm (5'7") or less.
Tall females were above 165.1cm (5'5") and short females were below 157.4cm (5'2").
The root directory contains two files that map participants to the groups:  
GroupMap.csv specifies the group, with gender, height and BMI categories, for each participant.
DetailedAttributes.csv contains their measured height and weight as well.
Both files also specify which participants were included in the study.

Check "Releases" and click on "Data files" to few the motion files. There are two listings: c3d and fbx.  
c3d contains the raw marker position data for each recording.
fbx contains the motion solved to a skeleton using Momentum.
Under each listing, there is a zip file for each participant, labeled with the group number, group attributes, and subject number.

Each participant completed several takes of seven different motions:
1. walk-box-curved: walk straight forward and then curve to the left.  Pick up a box and walk back along the same path.
2. walk-box-curved-hurry: Same as 1, but done as if the person is in a rush.
3. walk-crosswalk: start walking at a normal pace and then rush forward as if a crosswalk signal is about to end.
4. walk-roaming: walk casually about the space, as if daydreaming.
5. sitting: walk and sit on a box.
6. walk-circle: walk around a large, marked circle.
7. wave: make a waving motion.


## License

LocomotionDatabase is [XRCIA Noncommercial Research License Agreement](./LICENSE.md) licensed, as found in the LICENSE file.
