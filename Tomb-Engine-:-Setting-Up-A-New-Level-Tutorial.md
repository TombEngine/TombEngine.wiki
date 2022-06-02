In this tutorial, I will show you how to Create a Playable level and this tutorial covers the basics for setting up everything properly for TEN. _Please note that many of these topics can be applied to TRNG projects.

Topics covered are:
* Setting up a new project in Tomb Editor
* Adding Level Objects and Textures
* Creating a new Title Sequence and Level Block
* Scripting a new level block in Lua
* Setup the samples within Tomb Engine for TEN
* Copy over objects from legacy games that retain their sounds
* Enable custom footstep sound effects
* Create a playable level.

# Introduction.

The soundmap for TEN has been completely re-written with all sounds enabled for each of the classic games. The samples have been renamed to something more meaningful and a lot of time has been spent enabling previously hardcoded sounds for the level builder to utilise in their levels. 
All samples can be downloaded from this link [**HERE**](https://drive.google.com/open?id=1TKI_dFSasX_z7E671TGexTc43hyBotAM&authuser=danieljsmith1992%40gmail.com&usp=drive_fs).
Setup
Assets required for this tutorial: 
* Samples folder downloaded
* TEN XML’s (found in the Tomb Editor folder > Assets > Catalogs > TEN Catalogs).
* Tomb Editor suite Version 1.5.0 or above.
* Tomb Engine download.

# Creating a new project.

1. In Windows Explorer: create a folder and call it “Hello TEN”. This will be your new project folder. Within that: create subfolders as shown below.

![image](https://user-images.githubusercontent.com/84292688/169716200-fce161e2-f88a-45bc-a666-3ec7ff82d0f2.png)

2. Put the following files inside the “Hello TEN / Engine” folder (included in the download):

![image](https://user-images.githubusercontent.com/84292688/169715738-c5401df6-7efd-40ec-9bff-e16bc5941b9f.png)

3. Now let us get the new script files in place. Put the files shown below in the “Script” folder. These are the default files that are found in the "Scripts" folder in the Tomb Editor installation directory (ie: wherever you installed it)

![image](https://user-images.githubusercontent.com/84292688/171607462-057e8a6e-094f-41a3-98d7-77312b223c39.png)

4. In Tomb Editor (Abbreviated as TE from now on) go to the top menu bar and select “Editor Settings”. Select the “General” tab and check “Enable Experimental Features” on the pop-up. Then press “Apply” to commit this change. This now enabled TE to use the new features specifically for levels built for the Tomb Engine Level (Abbreviated as TEN from now on).
 
5. Next, go to the top menu bar and select `Level  Settings`. Select the `Game` tab change and change the `Game Version to Target` to `Tomb Engine`. Then press “Apply” to commit this change. This has now made your project set for Tomb Engine and some new controls and options have been enabled that are specifically implemented when using TEN.

6. Next, still on the Game tab, change the file paths so that the editor knows where your runtime and game assets are stored.

![image](https://user-images.githubusercontent.com/84292688/169715844-1df08b55-c6da-4111-bee3-262904458b90.png)

# Level Textures and Objects 

### Adding Objects from a `.WAD2` file.

Next, copy your level textures into the `Hello TEN\Level Assets\Level 1\Maps\Level Textures` folder and put the WAD2 file for this tutorial in the `Hello TEN\Level Assets\Level 1\Graphics` folder. The default Tomb Engine WAD2 can be found in the TE installation folder under `Assets / WADS.` 
This default WAD2 contains the bare minimum assets needed to build a level for the TEN engine. I **highly recommend** using this as a base and making a new version of the `.WAD2` for our first level. This is covered in the next section.

### Saving Your Project.

Whilst this may not seem like it needs to be said: please remember to SAVE your project in somewhere meaningful. Proper file organisation and file naming will make your life easier. For this tutorial I will show you my methodology behind saving files and will refer to project files in the same way.

In Tomb Editor:

Goto "`File` -> `Save As`" (Shortcut `CTRL`+`SHIFT`+`S`)" and save this blank project as "`Level1_Start_Blank.PRJ2`" in the "Hello TEN\Level Assets\Level 1\Maps\Project Files" directory. 











