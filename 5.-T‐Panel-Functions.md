# Overview

These are the core workkflow functions of the tool. The functions here are not available outside of the T-Panel (Tool panel); think of it like the options you would normally find in the 3d viewport N-Panel of other addons, but due to the layout of the Asset Browser, they are instead located on the T-Panel as the N-Panel is reserved for asset data (Blender standardized).

## Add Categories to Library

This is a one-click-done button. This will add all the available categories used on Blender Market for the how products are organised, to the **ACTIVE** library:

![2024-08-12_22-02-21](https://github.com/user-attachments/assets/8f747024-3eb9-4ba0-981f-73c9d1add5a7)

Right now, you will use mostly the "Models" category and the "Modifier Setups" category.

This will allow you to now manage the assets in any given library into the catalogs supported by Blender Market/Superhive. Best done with batch-editing metadata (more on that later).

## Remove Empty Catalogs

This is again, another one-click-done button. All this does, is remove any catalog in the Library, that is not occupied by an asset.
OR, more accurately, when you use the "Add Categories" button, manage assets into those catalogs and sub-catalogs, using the "Remove Empty Catalogs" will clear any that have not had any assets added to them.

This AND "Add Categories to Library" should always be used as part of the workflow. You must always add the categories, assign assets to them, and then remove the unused catalogs.

## Export to Superhive

![2024-08-12_22-07-47](https://github.com/user-attachments/assets/51e167e0-780d-4599-ac6d-74955eace1a8)

When using this function, a pop-up menu will appear as such. You do not have many options here, however:
- Selected only: This will only export and zip the assets you have selected in a Library. If you do not check this, the entirety of the current Library you are in will be zipped and exported
- Compression
   - Type: Allows you to choose between no-compression, to Maximum compression (level 9)
   - Level: This will auto-populate based on the Type you choose. You can override this to any number between 1 and 9. 1 being the least compression, and 9 being the most compression. (More compression means more processing time both zipping and unzipping)
   - Target Size (GBs): This allows you to set a target size for zips. If you have a Library larger than 4.5GBs, then this will split the library into multiple zips to ensure it can be uploaded to Blender Market. 

>**WARNING: We do not recommend going larger than 4.5GBs as even with the limit set, depending on file sizes being zipped, some may push it over 4.5GBs**

## Import From Directory

This is a batch-import function to pull anything from a blend file, or directory of Blend files, into a library.

This will allow you to automate the process of assetizing objects, materials, worlds, actions, and nodegroups from Blend files in any given directory.

You can choose what to automate into a Library by type of asset, whether it is already an asset or not, whether it is hidden.

![2024-08-12_22-16-38](https://github.com/user-attachments/assets/de740e09-fb10-454a-b345-bcab1ccc0db5)

When using this function, a file-viewer with custom N-panel will appear. Leftside will be drive locations along with recents and favourites. Center is the Directory viewer where you will see only directories and Blend files (everything else is filtered out for better visibility). Right side:

### Catalog Info (Blue section)

#### Catalog source (dropdown) has 4 options to choose from

![2024-08-13_11-31-19](https://github.com/user-attachments/assets/0a7151be-70c8-4904-80bd-e989f213aec1)

* **"New/Search":** Allows you to create a new one, or find existing in the input box below
* **Filename:** Will automatically create catalogs based on the Blend file names and will assign any assets from those files to that catalog.
* **Directory name:** Will automatically create catalogs based on the directory that the Blend files are found in/made from. EG if you have a directory called "Trees" which has many Blend files in with Tree objects. Then the catalog made will be called "Trees" and will have assets in for all the Blend files in that directory
* **None:** Will create no catalog and will not set any assets to a catalog (Ideal if you wish to manually manage these inside the Asset Browser.

#### Catalog Name (Only available on "New/Search"

This allows the user to create new catalogs by typing characters in. It will also list all current catalogs when clicked. If you type characters that match exsiting catalogs, this will find them and will match characters:


https://github.com/user-attachments/assets/56b00a80-c8af-401a-9a35-32cc61f741b9


#### What to assetize (Red section)

https://github.com/user-attachments/assets/33248945-620f-4520-ab90-caacb362493f







