To get the best graphical settings in the game, follow these instructions:

## SGSSAA anti-aliasing
**SGSSAA**, short for Sparse Grid Super-Sampling Anti-Aliasing is a improved version of SSAA (or OGSSAA), using MSAA and TrSSAA (basically using SSAA for transparent textures without alpha to coverage), to apply anti-aliasing to the image, producing better reuslt than regular MSAA with alpha to coverage. 

Enabling this method requires third-party application such as [Nvidia Profile Inspector](https://www.pcgamingwiki.com/wiki/Nvidia_Profile_Inspector), and changing the "Antialiasing - Compatibility (DX9)" flag and LOD bias to allow SGSSAA to work, produce good results and makes distant texture looks significantly sharper (compared to NVIDIA DSR), it also produces more detail than OGSSAA (or regular SSAA), and transparent textures will look better than using [alpha to coverage](https://bgolus.medium.com/anti-aliased-alpha-test-the-esoteric-alpha-to-coverage-8b177335ae4f) (which creates noticeable dithering when looking closer, and in far distance makes shimmering effect as if MSAA is disabled or looking FXAA-like).

**NOTE:** When using SGSSAA, make sure the in-game MSAA option is turned off (if you choose to override the AA settings in GPU drivers control panel/NVIDIA Profile Inspector), or if you enable transparency AA (forced through GPU drivers) while having in-game MSAA option enabled, make sure alpha to coverage is disabled (using <code>mat_alphacoverage 0</code>) to avoid some transparent textures shimmering more due to SGSSAA conflicting with alpha to coverage.

### Enabling SGSSAA on Nvidia Profile Inspector
Select "Half Life: Source" (sic) profile, this will apply to all Source games sharing "hl2.exe" executable which includes **Half-Life 2: Update** (except original Half-Life 2 itself which has it's own profile).

Use the following AA flag to enable SGSSAA: 0x000000C1
If using ReShade, use this instead: 0x004000C1

Then set Transparency Supersampling to 4x (if your GPU is weak) or 8x Sparse Grid Supersampling
and set MSAA to Override, and 4x (or 8xQ). Both must match to produce the correct result.

Next, set LOD bias to "-1.0000" (for 4x SGSSAA) or "-1.5000" (for 8x SGSSAA), then apply.

**NOTE:** Highly recommend that you export the profile, since if you update the NVIDIA drivers, it will overwrite the value in the profile and disable SGSSAA.

## Other
- Simply max your settings out (Classic Particles are optional and personal preferences), and set Shader to Very High for bicubic lightmap filtering.
- Intel HD users (or if game stuck on DX8 or having Medium shadow detail) : [Follow instructions on PCGW.](https://www.pcgamingwiki.com/wiki/Engine:Source#Game_runs_on_DirectX_8.0.2F9.0_level_.28instead_of_9.0.2B.29)
- Optional: To reduce pop-in with grass details, set cl_detaildist to 8192 or higher (note that you might need to bind this to a key or something, since some maps may change this value).