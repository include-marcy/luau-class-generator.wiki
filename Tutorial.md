<p align="center">
<img src="https://github.com/include-marcy/luau-class-generator/raw/main/Assets/LCGTextLogo3.png">
</p>

<h1 style="font-size:250;" align="center">
<font size="256">Tutorial</font>
</h1>

<p align="center">
Visual Studio Code is sometimes a confusing and perplexing piece of software, so I am writing this tutorial for you so that there is minimal confusion surrounding the tool luau-class-generator.
</p>

# The Steps
## Prerequisites
1. Ensure you have installed [Visual Studio Code](https://code.visualstudio.com).
2. Ensure you have installed and are familiar with [Rojo](https://rojo.space) and [Roblox Studio](https://create.roblox.com). Link a Rojo `project.json` to a Roblox Studio `.rbxl`.
3. Install this extension using the [Visual Studio Code Marketplace](https://marketplace.visualstudio.com/items?itemName=MarcelineCroyle.luau-class-generator)

## Project Configuration
4. Inside your repository, create a file for the type outputs, with either the `.lua` or `.luau` file extension types.
5. Right click the file, and select the option `LCG: Set Types File` (see fig. A)  to configure this file as the "Library Types" module.

<p align="center">
<img width="550" src="https://github.com/include-marcy/luau-class-generator/blob/3e0d8862e72e87b5fc3be475a0aa0a0e43489ec1/Assets/LCGSetTypesFileTutorialImage.png">
</p>

<div align="center"><sub>
Figure A.
</sub></div>

---

6. Visit the configurations page (fig. B) to change the output of the luau-class-generator to your liking.

<p align="center">
<img width="550" src="https://github.com/include-marcy/luau-class-generator/blob/0256054c3a6f897bb507ef53caeabef99f4cd15a/Assets/LCGConfigurationTutorialmage.png">
</p>

<div align="center"><sub>
Figure B.
</sub></div>

---

- Here you can configure:
    - The license name to administer in each file at the top
    - Luau Dynamic Fast Flags and Luau Fast Flags
    - Library Name
    - Library Prefix
    - Comment Detail Levels


## Using the luau-class-generator Visual Studio Code Extension
7. Right click any `.luau` or `.lua` file and select the method `LCG: New Class` to create a new Luau class with fully initialized boiler plate.

NOTE: Right click any folder and select `LCG: New File + Class` to be prompted to enter a class name and description and the extension will also create a new file and class automatically for you.

8. You may be prompted to rename the file to include the `Library Prefix` at the beginning of the name of your class. It is up to you whether you wish to include this.
9. You will be prompted to include a general description of the class at its creation.
10. Right click any file which has generated a class and select `LCG: New Method` to add a new method. You will be prompted to give your method a name and general description. It will generate boiler plate and comment descriptions (see fig. C) for you.


<p align="center">
<img width="550" src="https://github.com/include-marcy/luau-class-generator/blob/a8b5cf8b0fc959b12d9f705d5256f25118e9c9cb/Assets/LCGSampleClassOutputTutorialImage.png">
</p>

<div align="center"><sub>
Figure C.
</sub></div>

