# Preferences Basics
The addon preferences are used for setting default values that will apply to any assets you create (Assetize) for asset libraries.
These metedata defaults will show when an asset is selected in the asset library, in the asset data tab (visible in the N toolshelf of the asset browser).

﻿
![image](https://github.com/user-attachments/assets/42e9f488-bfe6-4b68-9a04-6fad5647c7e1)

1. This is the Author name that will appear on assets
1. This is the default license. Options are:
   - CCA
   - Royalty Free
   - Editorial
1. Custom License (custom license. Will require custom license file to be bundled with the library)
1. Master asset library location, where all your asset libraries will be created and stored for easy management

![image](https://github.com/user-attachments/assets/91dea161-107a-4f4b-9aa2-5456be94e300)

The "Blender versions" section is for when you want to run assetization in a specific Blender version. For example, you have a nodegroup that requires Blender 4.2 to work. You would use that version to run the assetization.

This is also here so assets can be tagged (in the future) with the Blender version they are compatible in, so that users can see which assets work in which versions of Blender.

![image](https://github.com/user-attachments/assets/d6dd688c-3c19-40ec-8a2e-95eb1a0f687c)

Icon Rendering defaults can be chosen here.
By default, Cycles is the chosen render engine. This is the most performant in testing (unsure why Eevee and Material are slower) and is advised to be left as default. All icons render at 256x256 resolution (this cannot be changed for now)

Options include:
* Render engine used for icons
* World lighting strength multiplier (1 is default and provides accurate HDR results. Higher values may clip images)
* Axis that assets are rendered from. This is determined by the applied XYZ rotational coordinates (If rotation is not applied, results may not align with chosen axis). X and Y will show "less" of the asset. Isometric provides more visible surface of objects.
   * Flip X,Y,Z will just rotate the object 180d on the axis toggled (these can all be toggled at the same time)
* Add a ground plane, adds a plane in the icons set to the lowest point of the object being rendered. This essentially removes the transparency in the image and adds a white background with shadows.
* Extra padding allows the user to add bigger margins in the image. This will make the object in the center smaller (Ideal if some objects exceed the image edges
* Rotate world, when enabled will rotate the world to match the camera angle. Ideal if you want lighting to align with the camera view
