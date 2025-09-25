# Fishbone Extension Framework

Fishbone is a plugin framework for serializing (saving) and deserializing (loading) extended data in character and coordinate cards, currently for SamabakeScramble and DigitalCraft.

---

## Extended Data Interfaces

A class or struct representing extended data must implement two or three of the following interfaces:

- The extension class `T` must have a parameterless constructor (`new()`).

- For character card extensions, `T` must implement `CharacterExtension<T>`, i.e., it must have the following method:

  ```csharp
  public T Merge(Character.HumanData.LoadLimited.Flags limit, T mods);
  ```

  This method is used by the framework when character data is loaded and merged in-game.  
  - The `limit` parameter corresponds to checkboxes in the character creation scene.
  - The `mods` parameter represents the loading data.
  - The implementation must merge the loading data (`mods`) with the current instance (`this`) and return the merged result.

  ![Character Merge UI](https://github.com/user-attachments/assets/b50038c4-2796-4d65-81fb-489f5c981f53)

- For coordinate card extensions, `T` must implement `CoordinateExtension<T>`, i.e., it must have the following method:

  ```csharp
  public T Merge(Character.HumanDataCoordinate.LoadLimited.Flags limit, T mods);
  ```

  This method is used by the framework when coordinate data is loaded and merged in-game.  
  - The `limit` parameter corresponds to checkboxes in the character creation scene.
  - The `mods` parameter represents the loading data.
  - The implementation must merge the loading data (`mods`) with the current instance (`this`) and return the merged result.

  ![Coordinate Merge UI](https://github.com/user-attachments/assets/4d5e2e22-a1aa-429d-bbbf-0632a1d3f439)

- Since character data contains multiple coordinate types and corresponding coordinate data, the extension class `T` for character cards and the corresponding extension class `U` for coordinate cards must implement `ComplexExtension<T, U>`, i.e., they must have the following methods:

  ```csharp
  public U Get(int coordinateType);
  ```

  Used by the framework to determine which data to save in the coordinate card or to provide the current coordinate data.  
  - The `coordinateType` parameter corresponds to the selection in the character creation scene.
  - The implementation must return the coordinate data extracted from the character data as result.

  ![Coordinate Type Selection](https://github.com/user-attachments/assets/80368ac4-9b71-4bec-87d3-ff96e59c8533)

  ```csharp
  public T Merge(int coordinateType, U mods);
  ```

  Used by the framework to apply loaded coordinate data to character data.  
  - The `coordinateType` parameter is the same as in `Get`.
  - The implementation must return the character data updated with the coordinate data.

  This interface is typically used for plugins with visual effects, such as SardineHead (MatricalEditor) or SardineTail (Softmod loader).

- If the extended data does not need to be saved in a coordinate card, the extension class `T` for character cards can implement `SimpleExtension<T>`, i.e., it must have the following method:

  ```csharp
  public T Get();
  ```

  Used by the framework to avoid unnecessary type casting.  
  - The implementation must return itself.

  This interface is typically used for plugins that modify or extend game logic and gimmicks, such as per-character configured ahegao or pregnancy progress.

---

## Extended Data Location

The location of extended data in Fishbone's zip archive storage is declared by the following attributes:

- For `ComplexExtension<T, U>`:  
  - `ExtensionAttribute<T, U>`
- For `SimpleExtension<T>`:  
  - `ExtensionAttribute<T>`

The archive entry path will be the concatenation of the attribute's parameters (e.g., `foo/bar/modifications.json` from "foo","bar","modifications.json").
**To avoid conflicts with other plugins, a plugin name prefix is strongly recommended.**

### Typical Declaration of Extended Data For Character and Coordinate

```csharp
[Extension<YourDataForCharacter, YourDataForCoordinate>("foo", "bar", "modifications.json")]
public class YourDataForCharacter : CharacterExtension<YourDataForCharacter>, ComplexExtension<YourDataForCharacter, YourDataForCoordinate>, new()
{
    public YourDataForCharacter()
    {
        //...
    }
    public YourDataForCharacter Merge(Character.HumanData.LoadLimited.Flags limit, YourDataForCharacter mods)
    {
        //...
    }
    public YourDataForCoordinate Get(int coordinateType)
    {
        //...
    }
    public YourDataForCharacter Merge(int coordinateType, YourDataForCoordinate mods)
    {
        //...
    }
}
public class YourDataForCoordinate : CoordinateExtension<YourDataForCoordinate>, new()
{
     public YourDataForCoordinate()
    {
        //...
    }
    public YourDataForCoordinate Merge(Character.HumanDataCoordinate.LoadLimited.Flags limit, YourDataForCoordinate mods)
    {
        //...
    }
}
```

**Notes:**

- The extended data location of `ComplexExtension<T, U>` is common to both character cards and coordinate cards;
- Serialized data of type `T` is saved to the character card, and data of type `U` is saved to the coordinate card.

### Typical Declaration of Extended Data Only For Character

```csharp
[Extension<YourDataForCharacter>("foo", "bar", "modifications.json")]
public class YourDataForCharacter : CharacterExtension<YourDataForCharacter>, SimpleExtension<YourDataForCharacter>
{
    public YourDataForCharacter()
    {
        //...
    }
    public YourDataForCharacter Merge(Character.HumanData.LoadLimited.Flags limit, YourDataForCharacter mods)
    {
        //...
    }
    public YourDataForCharacter Get() => this;
}
```

---

## Extended Data Contents

By default, extended data is saved to and loaded from JSON format using [System.Text.Json.JsonSerializer](https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/how-to).  

- Only public properties are saved/loaded by default.
- Plugins can override the default save/load operations by assigning alternatives to the following static fields

  - For `ComplexExtension<T, U>`:
    - `Extension<T, U>.SerializeChara`: `Action<Stream, T>`
    - `Extension<T, U>.SerializeCoord`: `Action<Stream, U>`
    - `Extension<T, U>.DeserializeChara`: `Func<Stream, T>`
    - `Extension<T, U>.DeserializeCoord`: `Func<Stream, U>`
  - For `SimpleExtension<T>`:
    - `Extension<T>.SerializeChara`: `Action<Stream, T>`
    - `Extension<T>.DeserializeChara`: `Func<Stream, T>`

---

## Registering Extended Data Types

Register extension classes using the following public static methods:

- For `ComplexExtension<T, U>`:
  - `Extension.Register<T, U>()`
- For `SimpleExtension<T>`:
  - `Extension.Register<T>()`

Call these in the `BepInEx.Plugin.Load` phase, for example:

```csharp
public class Plugin : BasePlugin
{
    public override void Load()
    {
        Extension.Register<CharaMods, CoordMods>();
    }
}
```

---

## Accessing Extended Data

After registering types, you can access extended data using the following public static methods:

- For `ComplexExtension<T, U>`:
  - `Extension.Chara<T, U>(this Character.Human)`: returns `T`
  - `Extension.Coord<T, U>(this Character.Human)`: returns `U`
  - `Extension.Chara<T, U>(this SaveData.Actor)`: returns `T` (SamabakeScramble simulation scene only)
  - `Extension.Chara<T, U>(this SaveData.Actor)`: returns `U` (SamabakeScramble simulation scene only)
  - `Extension.Chara<T, U>()`: returns `T` (SamabakeScramble character creation only)
  - `Extension.Coord<T, U>()`: returns `U` (SamabakeScramble character creation only)

- For `SimpleExtension<T>`:
  - `Extension.Chara<T>(Character.Human)`: returns `T`
  - `Extension.Chara<T>(SaveData.Actor)`: returns `T` (SamabakeScramble simulation scene only)
  - `Extension.Chara<T>`: returns `T` (SamabakeScramble character creation only)

And can overwrite extended data using the following public static methods:

- For `ComplexExtension<T, U>`:
  - `Extension.Chara<T, U>(this Character.Human, T mods)`: void
  - `Extension.Coord<T, U>(this Character.Human, U mods)`: void
  - `Extension.Chara<T, U>(this SaveData.Actor, T mods)`: void (SamabakeScramble simulation scene only)
  - `Extension.Chara<T, U>(this SaveData.Actor, U mods)`: void (SamabakeScramble simulation scene only)
  - `Extension.Chara<T, U>(T mods)`: void (SamabakeScramble character creation only)
  - `Extension.Coord<T, U>(U mods)`: void (SamabakeScramble character creation only)

- For `SimpleExtension<T>`:
  - `Extension.Chara<T>(Character.Human, T mods)`: void
  - `Extension.Chara<T>(SaveData.Actor, T mods)`: void (SamabakeScramble simulation scene only)
  - `Extension.Chara<T>(T mods)`: void (SamabakeScramble character creation only)

---

## Event Models

A plugin can access extended data at any time if either of the following conditions is met:

- `Character.Human` is available in `Character.Human.list`.
- `SaveData.Actor` is available in `Manager.Game.Charas`.

The framework also provides an event model for plugins to notify the following events:

- Extended data is about to be saved.
- Extended data is about to be loaded.
- Extended data has been loaded.
- As soon as possible after extended data has been bound to `Character.Human`.

---

### Extended Data Is About to Be Saved

**Events:**

- `Extension.PrepareSaveChara`  
  - Type: `Action`
  - Available in: SamabakeScramble, DigitalCraft

- `Extension.PrepareSaveCoord`  
  - Type: `Action`
  - Available in: SamabakeScramble

  *Description:*  
  In SamabakeScramble, Triggered when a character or coordinate card is about to be saved in Character Creation and Fishbone starts to act.
  In DigitalCraft, triggered when characters are about to saved in Scene data and Fishbone starts to act.

  *Use case:*  
  SardineTail converts hard IDs to soft IDs and stores them in extended data with this notification.

- `Extension.OnSaveChara`
  - Type: `Action<ZipArchive>`
  - Available in: SamabakeScramble, DigitalCraft

- `Extension.OnSaveCoord`  
  - Type: `Action<ZipArchive>`
  - Available in: SamabakeScramble

  *Description:*  
  In SamabakeScramble, triggered before extended data is serialized and saved to the Fishbone zip archive.  
  In DigitalCraft, triggered when a character is duplicated and Fishbone starts to copy the extension, and when scene is about to save.

  *Use case:*  
  SardineHead collects textures in use and stores them separately from extended data with this notification.

  *Notes:*
  - Callbacks hooked before extended data type registration are called **before** extended data is serialized.

- `Extension.PrepareSaveActor`  
  - Type: `Action<SaveData.Actor>`
  - Available in: SamabakeScramble

- `Extension.OnSaveActor`  
  - Type: `Action<SaveData.Actor, ZipArchive>`
  - Available in: SamabakeScramble

  *Description:*  
  Triggered before each actor's extended data is serialized and saved to the Fishbone zip archive.

  *Notes:*
  - Callbacks hooked before extended data type registration are called **before** extended data is serialized.

---

### Extended Data Is About to Be Loaded

**Events:**

- `Extension.OnPreprocessChara`  
  - Type: `Action<Character.HumanData, ZipArchive>`
  - Available in: SamabakeScramble, DigitalCraft

- `Extension.OnPreprocessCoord`  
  - Type: `Action<Character.HumanDataCoordinate, ZipArchive>`
  - Available in: SamabakeScramble, DigitalCraft

  *Description:*  
  Triggered when the Fishbone zip archive is extracted from a character/coordinate card and Fishbone starts to act.

  *Use case:*  
  SardineHead and SardineTail convert older extended data with this notification.

  *Notes:*
  - Callbacks hooked before extended data type registration are called **before** extended data is deserialized.
  - Older extended data conversion must be hooked before extended data type registration; otherwise, conversion will run after when Fishbone already tried and failed to deserialize extended data.
  - There is a helper method to generate an older extended data conversion hook:

    ```csharp
    namespace Fishbone {
        public static class Extension<T, U>
        {
            public static Action<HumanData, ZipArchive> Translate<V>(string path, Func<V, T> map) where V: new();
            public static Action<HumanDataCoordinate, ZipArchive> Translate<V>(string path, Func<V, U> map) where V: new();
        }
        public static class Extension<T>
        {
            public static Action<HumanData, ZipArchive> Translate<V>(string path, Func<V, T> map) where V: new();
        }
    }
    ```

    - Type parameter `V` represents the older extended data type.
    - Parameter `path` is the older extended data location.
    - Parameter `map` is the conversion function from older to newer data.

---

### Extended Data Has Been Loaded

**Events:**

- `Extension<T, U>.OnPreprocessChara`  
  - Type: `Action<Character.HumanData, T>`
  - Available in: SamabakeScramble, DigitalCraft

- `Extension<T, U>.OnPreprocessCoord`  
  - Type: `Action<Character.HumanDataCoordinate, U>`
  - Available in: SamabakeScramble, DigitalCraft

- `Extension<T>.OnPreprocessChara`  
  - Type: `Action<Character.HumanData, T>`
  - Available in: SamabakeScramble, DigitalCraft

  *Description:*  
  Triggered when extended data is deserialized from the Fishbone zip archive.

  *Use case:*  
  SardineTail converts soft IDs in extended data to hard IDs with this notification.

  *Notes:*  
  - Extended data is not yet bound to a human or actor in this phase.
  - Character and coordinate data may be sanitized before being bound to a human; use this to prevent that (e.g., all unavailable hard IDs are sanitized to 0).

---

### As Soon as Possible After Extended Data Has Been Bound to Character.Human

**Events:**

- `Extension.OnLoadChara`  
  - Type: `Action<Character.Human>`
  - Available in: SamabakeScramble, DigitalCraft

- `Extension.OnLoadCoord`  
  - Type: `Action<Character.Human>`
  - Available in: SamabakeScramble, DigitalCraft

- `Extension.OnLoadCustomChara`  
  - Type: `Action<Character.Human>`
  - Available in: SamabakeScramble

- `Extension.OnLoadCustomCoord`  
  - Type: `Action<Character.Human>`
  - Available in: SamabakeScramble

- `Extension.OnLoadActorChara`  
  - Type: `Action<SaveData.Actor, Character.Human>`
  - Available in: SamabakeScramble

- `Extension.OnLoadActorCoord`  
  - Type: `Action<SaveData.Actor, Character.Human>`
  - Available in: SamabakeScramble

  *Description:*  
  Triggered when extended data has been deserialized from the Fishbone ZIP archive.

  *Use case:*  
  SardineHead starts applying modifications to the human with this notification.

  *Notes:*  
  - This event is triggered as **soon as possible**; therefore, human components may not be fully loaded at this stage. The plugin receiving this event must ensure modifications are applied at the appropriate time.

---

## Partial Implementation Example (from SardineTail)

```csharp
using CharaLimit = Character.HumanData.LoadLimited.Flags;
using CoordLimit = Character.HumanDataCoordinate.LoadLimited.Flags;
using Fishbone;

namespace SardineTail
{
    public class CoordMods : CoordinateExtension<CoordMods>
    {
        public HairsMods Hairs { get; set; }
        public Dictionary<ChaFileDefine.ClothesKind, ClothMods> Clothes { get; set; }
        public Dictionary<int, AccessoryMods> Accessories { get; set; }
        public BodyMakeupMods BodyMakeup { get; set; }
        public FaceMakeupMods FaceMakeup { get; set; }

        public CoordMods Merge(CoordLimit limit, CoordMods mods) => new()
        {
            BodyMakeup = (limit & CoordLimit.BodyMakeup) == CoordLimit.None ? BodyMakeup : mods.BodyMakeup,
            FaceMakeup = (limit & CoordLimit.FaceMakeup) == CoordLimit.None ? FaceMakeup : mods.FaceMakeup,
            Accessories = (limit & CoordLimit.Accessory) == CoordLimit.None ? Accessories : mods.Accessories,
            Clothes = (limit & CoordLimit.Clothes) == CoordLimit.None ? Clothes : mods.Clothes,
            Hairs = (limit & CoordLimit.Hair) == CoordLimit.None ? Hairs : mods.Hairs,
        };
    }

    [Extension<CharaMods, CoordMods>(Plugin.Name, "modifications.json")]
    public class CharaMods : CharacterExtension<CharaMods>, ComplexExtension<CharaMods, CoordMods>
    {
        public ModInfo Figure { get; set; }
        public ModInfo Graphic { get; set; }
        public FaceMods Face { get; set; }
        public BodyMods Body { get; set; }
        public Dictionary<ChaFileDefine.CoordinateType, CoordMods> Coordinates { get; set; }

        public CharaMods Merge(CharaLimit limit, CharaMods mods) => new()
        {
            Figure = (limit & CharaLimit.Body) == CharaLimit.None ? Figure : mods.Figure,
            Body = (limit & CharaLimit.Body) == CharaLimit.None ? Body : mods.Body,
            Face = (limit & CharaLimit.Face) == CharaLimit.None ? Face : mods.Face,
            Graphic = (limit & CharaLimit.Graphic) == CharaLimit.None ? Graphic : mods.Graphic,
            Coordinates = (limit & CharaLimit.Coorde) == CharaLimit.None ? Coordinates : mods.Coordinates,
        };

        public CoordMods Get(int coordinateType) =>
            Coordinates?.GetValueOrDefault((ChaFileDefine.CoordinateType)coordinateType) ?? new();

        public CharaMods Merge(int coordinateType, CoordMods mods) => new()
        {
            Figure = Figure,
            Body = Body,
            Face = Face,
            Graphic = Graphic,
            Coordinates = (Coordinates ?? new()).Merge((ChaFileDefine.CoordinateType)coordinateType, mods)
        };
    }

    public class Plugin : BasePlugin
    {
        public override void Load()
        {
            Extension.OnPreprocessChara += Extension<CharaMods, CoordMods>
                .Translate<CharaMods>(Path.Combine(Guid, "modifications.json"), mods => mods);
            Extension.OnPreprocessCoord += Extension<CharaMods, CoordMods>
                .Translate<CoordMods>(Path.Combine(Guid, "modifications.json"), mods => mods);

            Extension.Register<CharaMods, CoordMods>();
            Extension<CharaMods, CoordMods>.OnPreprocessChara += (data, mods) => mods.Apply(data);
            Extension<CharaMods, CoordMods>.OnPreprocessCoord += (data, mods) => mods.Apply(data);

            Extension.PrepareSaveChara += IOExtension.SaveCustomChara;
            Extension.PrepareSaveCoord += IOExtension.SaveCustomCoord;

            Extension.Register<CharaMods, CoordMods>();
        }
    }
}
```

**Notes:**

- There is a helper method for dictionary-based extended data to implement `ComplexExtension<T, U>.Merge(int, U)`:

  ```csharp
  namespace Fishbone {
      public static class Extension {
          // Coordinates = (Coordinates ?? new()).Merge((ChaFileDefine.CoordinateType)coordinateType, mods)
          public Dictionary<K, V> Merge<K, V>(this Dictionary<K, V> mods, K index, V mod);
      }
  }
  ```
