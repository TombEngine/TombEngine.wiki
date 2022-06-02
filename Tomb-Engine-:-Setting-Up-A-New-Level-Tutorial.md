In this tutorial, I will show you how to Create a Playable level and this tutorial covers the basics for setting up everything properly for TEN. _Please note that many of these topics can be applied to TRNG projects.

Topics covered are:
* Setting up a new project in Tomb Editor
* Adding Level Objects and Textures
* Creating a new Title Sequence and Level file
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

***

# Creating a new project.

In the provided download you will see a folder called "HelloTen". This is our project folder for this project and contains all necessary files and folders to run TEN. I recommend using this folder as a basis for your own projects as a template. We will be using this specific folder for this tutorial. Please do not modify any files on your own until you know what you are doing. Believe me: its not worth the headache. 

1. In Tomb Editor _(Abbreviated as TE from now on)_ go to the top menu bar and select “Editor Settings”. Select the “General” tab and check “Enable Experimental Features” on the pop-up. Then press “Apply” to commit this change. This now enabled TE to use the new features specifically for levels built for the Tomb Engine Level (Abbreviated as TEN from now on).

2. Next, go to the top menu bar and select `Level  Settings`. Select the `Game` tab change and change the `Game Version to Target` to `Tomb Engine`. Then press “Apply” to commit this change. This has now made your project set for Tomb Engine and some new controls and options have been enabled that are specifically implemented when using TEN.

3. Next, still on the Game tab, change the file paths so that the editor knows where your runtime and game engine files are kept. Please point the editor to the following paths in the provided project files:

|  **Description** | **Local Directory To Navigate To** |
| :-------------------------------------:  | :---------------------: |
| _"Folder In Which Game Components Reside"_ | ```Hello TEN\Engine``` |
| _"Target Folder and filename for level file"_ | ```Hello TEN\Engine\Data\HelloTen.ten``` |  
| _"Target executable that is started with the "Build and Play button"_ | ```Hello TEN\Engine\TombEngine.exe``` |

# Level Textures and Objects 

### Adding Objects from a `.WAD2` file.

Next, copy your level textures into the `Hello TEN\Level Assets\Level 1\Maps\Level Textures` folder and put the WAD2 file for this tutorial in the `Hello TEN\Level Assets\Level 1\Graphics` folder. The default Tomb Engine WAD2 can be found in the TE installation folder under `Assets / WADS.` 
This default WAD2 contains the bare minimum assets needed to build a level for the TEN engine. I **highly recommend** using this as a base and making a new version of the `.WAD2` for our first level. This is covered in the next section.

### Adding in Level Textures.

TE allows you to load the most common image formats as textures for your level. You can use multiple texture files per project and also supports the alpha channel (so no more magenta colour to show transparency!). Whilst this tutorial will not cover the technicalities of textures; I wanted to make you aware that we are only scratching the surface of what can be done now. 

To load a new texture file: simply go to TE -> Top Menu Bar -> Textures -> Add Texture and point to the texture file "HelloTen.TGA" found in Hello TEN\Level Assets\Level 1\Maps\Level Textures in your supplied download folder for this tutorial.

### Saving Your Project.

Whilst this may not seem like it needs to be said: please remember to SAVE your project in somewhere meaningful. Proper file organisation and file naming will make your life easier. For this tutorial, I will show you my methodology behind saving files and will refer to project files in the same way.

In **TE**:

Go to "`File` -> `Save As`" (Shortcut `CTRL`+`SHIFT`+`S`)" and save this blank project as "`HelloTEN_Start_Blank.PRJ2`" in the "Hello TEN\Level Assets\Level 1\Maps\Project Files" directory. 

Tomb Editor has an autosave feature too which you can access from the Tomb Editor menu -> Tools -> Editor Options until you find the page shown below. 

![image](https://user-images.githubusercontent.com/84292688/171680903-0e275e23-6165-4796-86b8-69afaf78edc5.png)

Enabling this will autosave your project in the **same** directory you saved the project. 










