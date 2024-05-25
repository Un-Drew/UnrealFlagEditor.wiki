Aside from the user-friendly interface, this tool also provides a Headless Mode, which is a way of telling the app to apply changes to some flags automatically. As such, it's possible to ensure some flags have a certain value before compiling scripts for a mod, and optionally changing them back afterwards.

# Creating an instruction file
First you'll need an instruction file, in order to specify which flags to edit, and for what objects. This file should use the following XML format:
```xml
<HeadlessInstructions PrintEachChange="true">
  <Object ObjectPath="Type'Path'">
    <ModifyProperties>
      <Flag Name="Property.Identifier" Value="true" />
      <Flag Name="Property.Identifier" Value="false" />
    </ModifyProperties>
  </Object>
  <Object ObjectPath="Type'Path'">
    <ModifyProperties>
      <Flag Name="Property.Identifier" Value="false" />
    </ModifyProperties>
  </Object>
  <!-- ...And so on... -->
</HeadlessInstructions>
```

...where:
- Each `<Object>` tag allows you to open an object to edit its flags. The value in `ObjectPath=` should be an object reference path, similar to how the Unreal editor would export one, e.g.: `StructProperty'Actor.Rotation'`.
- Each `<Flag>` tag allows you to change the value of a flag. The value in `Name=` should be a flag property identifier, which you can obtain by simply right-clicking the checkbox in the tool's interface:

![image](https://github.com/Un-Drew/UnrealFlagEditor/assets/69184314/1b38eca1-ab68-4ba9-b337-e8756a25204a)
- It doesn't matter which file extension you use for the instruction file, as long as it's a plain text file with this format.

### Example 1 - Add the **config** flag to the `Actor.bCollideWorld` property:
```xml
<HeadlessInstructions PrintEachChange="true">
  <Object ObjectPath="BoolProperty'Actor.bCollideWorld'">
    <ModifyProperties>
      <Flag Name="Property.PropertyFlags.Config" Value="true" />
    </ModifyProperties>
  </Object>
</HeadlessInstructions>
```

### Example 2 - Remove the **const** flag from the `Actor.CreationTime` property:
```xml
<HeadlessInstructions PrintEachChange="true">
  <Object ObjectPath="Actor.CreationTime">
    <ModifyProperties>
      <Flag Name="Property.PropertyFlags.Const" Value="false" />
    </ModifyProperties>
  </Object>
</HeadlessInstructions>
```
Note how the `ObjectPath=` here doesn't include a type cast, which is supported in most situations (unless there's an ambiguity).

# Running an instruction file
Great, so we have an instruction file, but now we need to run it! In order to start the tool in Headless mode, you need to pass the instruction file via an argument in a command terminal:
```bat
Some\Path\UnrealFlagEditor.exe -HeadlessInstructions Some\Path\MyInstrFile.xml -Package Some\Path\MyPackage.u
```
You can also put this command in a `*.bat` file, so you can easily run this again later.

### A more complex `*.bat` setup
Additionally, you can also chain these flag changes with the compilation of your mod's scripts. UELib can load packages quite quickly, even those as large as, or even larger than `Engine.u`, so this will barely influence the time it takes to compile:
```bat
@echo off

:: Run some flag instructions.
Some\Path\UnrealFlagEditor.exe -HeadlessInstructions Some\Path\MyInstrFile_Do.xml -Package Some\Path\MyPackage.u

:: If applying failed, exit out early with the error.
if %ERRORLEVEL% NEQ 0 (
	echo Applying flag changes failed.
	exit /b %ERRORLEVEL%
)

[INSERT YOUR COMPILE COMMAND HERE!]

:: Now that the scripts finished compiling, run a copy of the flag instructions, but which undo the applied changes.
Some\Path\UnrealFlagEditor.exe -HeadlessInstructions Some\Path\MyInstrFile_Undo.xml -Package Some\Path\MyPackage.u

:: If undoing failed, exit out with the error.
if %ERRORLEVEL% NEQ 0 (
	echo Undoing flag changes failed.
	exit /b %ERRORLEVEL%
)

pause
```
Note the `pause` at the end, which will ask the user to press a key before closing the `*.bat` file. Depending on your use-case, this may or may not be necessary if you want to see the results before the CMD window closes.
