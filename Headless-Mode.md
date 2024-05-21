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
- Each `<Object>` tag allows you to open an object to edit its flags. The value in `ObjectPath=` is an object reference path, similar to how the Unreal editor would export them, e.g.: `StructProperty'Actor.Rotation'`.
- Each `<Flag>` tag allows you to change the value of a flag. The value in `Name=` is an internal app identifier of a flag property, which you can see a full list of [here](https://github.com/Un-Drew/UnrealFlagEditor/wiki/Headless-Mode#a-list-of-flag-identifiers).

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
Note how the `ObjectPath=` here doesn't include a type cast, which is supported in most situations.

# Running an instruction file
***TODO...***

# A list of flag identifiers
***TODO...***