Welcome to the Betelguese Wiki!

UNDER CONSTRUCTION AS OF 1/11/2026!

Here, you can find a more succinct documentation of everything Betelguese has to offer, as well as implementation examples.

# BEFORE YOU BEGIN
It would be wise of you to look into these helpful guides and informationals prior to using Betelguese, as it will better outline what you should come to expect.

### C# Concepts of Note
***
Betelguese keeps its implementations relatively simple for users to understand and utilize. However, there are some concepts of note you should watch out for prior to putting this to use.

### The tModLoader API
***
It would be expected that users of Betelguese be aware of the tModLoader API and how it relates to the library, as well as the general development process of mods.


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


# JSON

# EXTENSIONS

# HELPER FUNCTIONS

# OTHER INCLUSIONS
`DayCounter` `ModSystem`  
`HitManager` `ModPlayer`

# EXAMPLES

# NOTABLE IMPLEMENTATIONS