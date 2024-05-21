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

You can also put it in a `*.bat` file, so you can run it later, and chain it with other commands:
```bat
Some\Path\UnrealFlagEditor.exe -HeadlessInstructions Some\Path\MyInstrFile.xml -Package Some\Path\MyPackage.u

@echo off

:: Display whether the last command was successful or not. 0 - successful, Anything else - error
echo.
if %ERRORLEVEL% NEQ 0 (
	echo The tool was not successful...
) else (
	echo The tool was successful!
)

pause
```
