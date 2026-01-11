Welcome to the Betelguese Wiki!

UNDER CONSTRUCTION AS OF 1/11/2026!

Here, you can find a more succinct documentation of everything Betelguese has to offer, as well as implementation examples.

# BEFORE YOU BEGIN
It would be wise of you to look into these helpful guides and informationals prior to using Betelguese, as it will better outline what you should come to expect.

### C# Concepts of Note
***
Betelguese keeps its implementations relatively simple for users to understand and utilize. However, there are some concepts of note you should watch out for prior to putting this to use.  

Helpful Links:  
- **Delegates**, as the main way Betelguese edits Component data is with a delegate: [Link](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/delegates/)
- **Interfaces**, as Components inherit from Interfaces for their functions: [Link](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/interfaces)
- **Generics**, as some Global search options and accessors use generics: [Link](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types)
- **An Overview of OOP Techniques in C#**, for a better understanding of the concept: [Link](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/)
- **.NET Fiddle**, a nice online compiler for testing code snippets outside of tModLoader's contexts or experimenting with the previous concepts: [Link](https://dotnetfiddle.net)

### The tModLoader API
***
It would be expected that users of Betelguese be aware of the tModLoader API and how it relates to the library, as well as the general development process of mods.

Helpful Links:  
- **ExampleMod**, a mod which serves as a general guide of content implementations: [Link](https://github.com/tModLoader/tModLoader/tree/1.4.4/ExampleMod)
- **The tModLoader Wiki**, a relative reference of what the API has to offer: [Link](https://github.com/tModLoader/tModLoader/wiki)
- **The tModLoader Documentation**, another relative reference of every member for convenience: [Link](https://docs.tmodloader.net/docs/stable/annotated.html)

### The ECS Design Pattern
***
The regular tModLoader API works upon an Object-Oriented Programming (OOP) style of architecture where classes are inherited from to create new "types" of entity. While this works for simpler mods, more complex entities that require modularity and varied implementation do not fare well with this system.  

Instead, Betelguese offers a portmanteau of an Entity Component System (ECS), which is known for its modularity and performance benefits. Betelguese was designed with this in mind, as well as the constraints of Terraria's source code.  

- The 'Entity' in this case would be any `Item`, `NPC`, `Projectile`, etc. that would be able to inherit a Component. Unlike OOP, we do not store anything on these classes aside from what is absolutely necessary (such as the name, the texture path, etc.).    
- The 'Component' is a `struct` which simply stores data.  
- The 'Global' (or our "System" in this case) is a `GlobalX` that acts upon the data given to it when it is "enabled" (or instantiated when the Entity is spawned).  

<ins>Helpful Links</ins>:  
- **UMLBoard** ECS Informational: [Link](https://www.umlboard.com/design-patterns/entity-component-system.html)

### JSON Data Format
***
Betelguese stores and reads all of its Prefabs and Templates in the JSON data format.  
Visual Studio (2019, 2022, 20XX) have native support for JSON files.  

<ins>Helpful Links</ins>:  
- **Introducing JSON**, a small informational about the data format: [Link](https://www.json.org/json-en.html)  
- **Json Editor Online**, for formatting Json files outside of Visual Studio: [Link](https://jsoneditoronline.org)  

# SETTING UP BETELGUESE
Betelguese is a Library, and thus, we need to use it like one.

In order for your project to use Betelguese;
1. Download the mod off of the Steam Workshop and enable it. You can find the link here.
2. In your mod's `.csproj`, add the following;
```
  <PropertyGroup>
    <BetelgueseLibPath Condition="Exists('..\references\BetelgueseLib.dll')">..\references\BetelgueseLib.dll</BetelgueseLibPath>
    <BetelgueseLibPath Condition="!Exists('..\references\BetelgueseLib.dll') and Exists('..\references\1.4.4\BetelgueseLib.dll')">..\references\1.4.4\BetelgueseLib.dll</BetelgueseLibPath>
  </PropertyGroup>
  <ItemGroup>
    <Reference Include="BetelgueseLib">
      <HintPath>$(BetelgueseLibPath)</HintPath>
    </Reference>
  </ItemGroup>
```
> 2.1. Alternatively, you can download the source from this repository and build it, which should automatically copy the output to your `/references` folder.
3. In your `build.txt`, include the line ``modReferences = BetelgueseLib``.

# TEMPLATES AND PREFABS
In Betelguese, we deal with two main concepts, "Templates" and "Prefabs".

### Templates
***
Similar to how every entity has a designated "template instance", we need template instances for the entities we want to spawn as well.  
Templates are instantiated through a designated JSON file, with its path specified in the class of the ModType we're creating.  

### PREFABS
***
Prefabs, or "Prefabricated assets", are presets we can create to tell Betelguese what template, components, and tags we want on the entity we're going to spawn.  
Prefabs are also instantiated through JSON files, their paths specified in the same location for Betelguese to auto-load.  

Once Prefabs are read, they are registered in the `PrefabRegistry` for future use. You can also manually register Prefabs this way in code.  
> Future potential for user-created Prefabs to be saved as individual files!

# COMPONENTS
As addressed before, all Components in Betelguese are `struct` types, which inherit from the `interface` `IComponent`.  

`IComponent` implements `TagSerializable`, which enables Components to be saved by adding the relative Deserializer and conversions from your Component type to `TagCompound`. Information of how to implement this can be found in the example Components provided in Betelguese or on the [Intermediate Saving and Loading Guide](https://github.com/tModLoader/tModLoader/wiki/Saving-and-loading-using-TagCompound#tagserializable-examples).  

Components should only store data in the form of `{get; set;}` properties, which are set or initialized whenever the Component is parsed.

# GLOBALS
You will notice that Betelguese implements two classes, `XGlobal` and `XComponentGlobal<D>` ("X" being the Entity type).  

- `XComponentGlobal<D>` is what Betelguese uses to assign and perform logic upon Components for individual Entities, with `D` being the Component's type. This is the one you **should** be using.
- `XGlobal` is the base class for all Global types used by Betelguese, and exists for implementations outside of Betelguese's pre-defined `struct` Component system.  

With this in mind, inheriting from `XComponentGlobal<D>`, you will notice that it is quite similar to how `GlobalX` classes work, with the excpetions of our limitations.  

Here are the members implemented for you to use:  
- `public D ComponentData`, a property used to grab the Component to read its data. 
- `public void ModifyData(RefAction<D> init)`, which allows you to directly modify the data in the Component's `struct`.
- `public bool Enabled`, a property which checks if the Entity has a Component. This will always be false if `Data` is `null` or `default`.

A couple guidelines of note for implementations:  
- Do not attempt to modify `ComponentData`, as it does not actually store the data!
- Always modify data with the `ModifyData` function.
- [WIP for Global-to-Global communication].
- Always check `Enabled` prior to performing any logic in any override, as failure to do so will result in a `NullReferenceException`.

# TAGS
Within your Prefab, there will be a `string[]` property named `Tags`, which stores all of the relevant Tags for the Entity to be enabled when it's spawned.  

Tags should be stored not by the entity's name or the `TagGlobal`'s internal name, rather by the `TagName` property inside of it, as this is what Betelguese uses to search and locate the correct Tag to enable.  

For example, if you have a `WorkingTagGlobal`, and your `TagName` is `"IsWorking"`, you would place `"IsWorking"` in your `Tags` array.  

Tags can (but normally should not) store data, as they were originally designed with labelling in mind. The option does exist to do so, if needed.

# JSON
All Prefabs and Templates use JSON in order to be stored and registered when the mod (or inheriting mods) are loaded. Betelguese handles most of the implementations, however it is *crucial* to follow the explicit naming and formatting of how the JSON files are laid out. Failure to do so will result in malformed data or failure to load entirely!

Key considerations:  
* All components must specify their type via `"$type": "SomeComponentType"`, as this is the only way the JsonConverter knows what type you're parsing to!
* All components must also specify `"ModName"` and `"GlobalName"`, as these are used when searching for their type and their corresponding `GlobalX`, respectively.
* All components must *fully* include each property in its structure.
  * For example, if you have properties `DataA` and `DataB`, you must include and set a value to both in your JSON. 
  * Failure to do so can result in malformed Components and misplaced data.  

* All Entities in Prefabs must be stored by their full name. For Vanilla entities, this is just their internal names. 
  * However for modded entities, this is written as "`ModName/InternalName`". 
 
* In Templates, Entities can simply be stored by their designated internal name.
* It is recommended to store your JSON files in an organized `.../dat` or "data" folder for easier access.
* You should be storing the paths to your Templates in the designated class.
  * For example, if I have a `TestItem(EntityTemplate template)`, the path should be stored in a `public static string TemplatePath` property. 

# EXTENSIONS

# HELPER FUNCTIONS

# OTHER INCLUSIONS
`DayCounter` `ModSystem`  
`HitManager` `ModPlayer`

# EXAMPLES

# NOTABLE IMPLEMENTATIONS