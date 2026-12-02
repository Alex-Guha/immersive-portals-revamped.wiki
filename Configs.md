Immersive Portals Revamped features several new config values, in addition to an overhauled in game menu.

### Performance
- Presets: Fairly self explanatory. This is the first thing to change when experiencing portal-related performance issues.
- Portal Draw Distance: From how far away the portal stays immersive, in chunks. With a value of 8, the portal stops rendering when you are more than 64 blocks away.
  - The default of 0 uses your render distance.
  - When shaders are used, the default becomes 100 blocks away.
- View Distance Through Portals: How far you can see into the other dimension before fog fades it out and occludes terrain, requiring less rendering.
- Portal Frame Rate Target: Dynamically changes a variety of things in order when the frame rate falls below the target.
- Simple Nested Views: Draws portals seen through portals with a very light vanilla shader as opposed to the full shaderpack being used.
  - Does nothing when shaders are not used.
- Portal View Shadows: Limits shadow drawing seen through portals when shaders are used.
  - Does nothing when shaders are not used.

### Portals
- Portals on ships (Sable): Controls whether portals are allowed on ships, for game balance purposes.
  - The default is "Limited", which breaks portals after traveling more than "Ship Portal Range" (below) away.
  - When "Unlimited", portals are not restricted by this at all.
- Ship Portal Range (Chunks): How far away portals are allowed to travel from their partner when in the above "Limited" setting.