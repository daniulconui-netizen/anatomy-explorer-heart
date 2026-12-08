# heart.glb: source and licence

`heart.glb` is a derivative of **BodyParts3D**, The Database Center for Life Science (DBCLS), Japan, https://lifesciencedb.jp/bp3d/

- Parts from release **3.0** (95% polygon reduction), licensed **CC BY-SA 2.1 Japan**: valves, papillary muscles, aorta, venae cavae, coronary arteries and cardiac veins.
- Parts from release **4.0** (99% polygon reduction), licensed **CC BY 4.0**: the four chambers, the aortic valve, the pulmonary trunk, the pulmonary arteries and veins, the small cardiac vein.
- Attribution: "BodyParts3D, © The Database Center for Life Science, licensed under CC Attribution-Share Alike 2.1 Japan / CC Attribution 4.0 International."
- Changes made: selected parts, merged them per structure, clipped distal vessel tails, added the left- and right-ventricle outer walls from the 3.0 "wall of heart" part (FMA7274, nearest-chamber subset, simplified), re-oriented axes (+X patient left, +Y superior, +Z anterior), converted to cm, welded vertices, exported as glTF. Because of the 3.0 parts, this derivative is shared under CC BY-SA 2.1 Japan terms.

Build script: `scripts/build-model.mjs` (source OBJ files are not committed).
