# Megascans Livelink v2.3 for Cinema 4D — Bug Fixes & Octane Render Customisations


### [megascans_livelink_fixed.py](megascans_livelink_fixed.py)
In the orignal script, the "Use EXRs when available" and "Enable Displacement" checkboxes are completely non-functional. Due to a Python 3 incompatibility in the texture filtering logic, all textures bypassed the filter entirely. <br>
Displacement was always imported and EXR was always used regardless of checkbox state. So I modified the orignal script and everything else is left untouched.

- Fixed by correcting bytes vs string comparisons in the texture loop (lines 206–231).

- Fixed by adding EXR support inside the Octane displacement block.

### Summary

| Checkbox | Before fix | After fix |
|---|---|---|
| Use EXRs OFF | EXR always used | JPG used |
| Use EXRs ON | EXR always used | EXR used |
| Enable Displacement OFF | Displacement always imported | Displacement skipped |
| Enable Displacement ON | Displacement imported | Displacement imported |

### [megascans_livelink_custom.py](octane_customised/megascans_livelink_custom.py)

This is custimised to fit my personal needs when using it with octane render. The above base fixes are also applied in this one but with additional modifications:

- `Diffuse BDRF Model -> Lambertian` and `BSDF Model -> Octane`

- Completely bypassed the setup for displacement channel and instead uses displacement map (JPG) in Bump channel. (displacement map looks better to me in bump channel instead of the bump map)

- Uses `Gradient Map` node instead of `Color Correction` to modify roughness map.

- Uses `AO` for all materials including metals, the original only imports `AO` for non-metal materials.


## Usage

- Download the file of your choice and place it inside the `MSLiveLink` plugins folder: <br>

    e.g `E:\Maxon\Cinema 4D 2024.4.1\Plugins\MSLiveLink`

- You don't need to replace/delete the original file. Simply rename the extension of the file you want to use to `.pyp` and rename the other to `.py` to disable it.
