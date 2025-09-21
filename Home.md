# Fishbone Extension Framework

Fishbone is a plugin framework to serialize(save) and deserialize(load) extended data in character card and coordinate card, currently for SamabakeScramble and DigitalCraft.

***

## Extended Data Interfaces

class or struct represents extended data must implements two or three of following interfaces.

* Extension class T must implements new(); in other word, must have constructor without parameters. 

* Extension class T for character card must implements `CharacterExtension<T>`;
  
  in other word, T must have following method.

  ```C#
  T Merge(Character.HumanData.LoadLimited.Flags limit, T mods);
  ```

  Which is used by framework when character data has loaded and merged in game.

  Parameter `limit` corresponds to following checkboxes in character creation scene, and parameter mod represents loading data, and
  implementation must return merged result; from loading data (parameter `mods`) to current (contextual `this`).

  <img width="465" height="240" alt="image" src="https://github.com/user-attachments/assets/b50038c4-2796-4d65-81fb-489f5c981f53" />


* Extension class T for coordinate card must implements `CoordinateExtension<T>`;

  in other word, T must have following method.

  ```C#
  T Merge(Character.HumanDataCoordinate.LoadLimited.Flags limit, T mods);
  ```

  Which is used by framework when coordinate data has loaded and merged in game.

  Parameter `limit` corresponds to following checkboxes in character creation scene, and parameter mod represents loading data, and
  implementation must return merged result; from loading data (parameter `mods`) to current (contextual `this`).

  <img width="470" height="233" alt="image" src="https://github.com/user-attachments/assets/4d5e2e22-a1aa-429d-bbbf-0632a1d3f439" />

* In its nature, character data has three (or more in future) coordinate type and corresponding coordinate data. So extension class T for character card and corresponding extension class U for coordinate card must implements `ComplexExtension<T,U>`;

  in other word, must have following methods.

  ```C#
  U Get(int coordinateType);
  ```

  Which is used by framework to determine data to save in coordinate card, or to provide current coordinate data.

  Parameter `coordinateType` corresponds to following selection in character creation scene, and implementation must return extracted result from extended data for character.

  <img width="458" height="83" alt="image" src="https://github.com/user-attachments/assets/80368ac4-9b71-4bec-87d3-ff96e59c8533" />

  ```C#
  T Merge(int coordinateType, U mods);
  ```

  Which is used by framework to apply loaded coordinate data to character data.

  Parameter `coordinateType` is same as `Get` and implementation must return coordinate updated character data.

  This interface is typically for plugins with visual effects; like SardineHead(MatricalEditor), SardineTail(Softmod loadeer).

* If extended data has no need for saved in coordinate card, extension class T for character card can implements `SimpleExtension<T>`

  in other word, must have following methods.

  ```C#
  T Get();
  ```

  Which is used by framework to avoid unnecessary type cast.

  Implementation must return itself.

  This interface is typically for plugins which modifies/extends game logic and gimmicks; like per character configured ahegao, per character pregnancy progress.

***

## Extended Data Location

Extended data location in fishbone's zip archive storage is declared by following attribute.

* For `ComplexExtension<T,U>`
  * `ExtensionAttribute<T,U>`
* For `SimpleExtension<T>`
  * `ExtensionAttribute<U>`

In actual codes, it will be looks like below,

```C#
[Extension<CharaMods, CoordMods>("foo", "bar", "modifications.json")]
public class CharaMods : CharacterExtension<CharaMods>, ComplexExtension<CharaMods, CoordMods>
```

and archive entry path will be concatenation of attribute's parameters, for example in above; foo/bar/modifications.json

To avoid conflicts with other plugins, prefix path of plugin name is **strongly recommended**.

***

## Extended Data Contents

By default extended data is saved to and loaded from json format text data using [System.Text.Json.JsonSerializer](https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/how-to), and what can be and cannot be saved/loaded is basically depends on its specification.

With fishbone provided default options, only public properties are saved/loaded.

Plugins can override default save/load operation by overwriting following static fields.

* For `ComplexExtension<T,U>`
  * `Extension<T,U>.SerializeChara`: type `System.Action<System.IO.Stream, T>`
  * `Extension<T,U>.SerializeCoord`: type `System.Action<System.IO.Stream, U>`
  * `Extension<T,U>.DeserializeChara`: type `System.Func<System.IO.Stream, T>`
  * `Extension<T,U>.DeserializeCoord`: type `System.Func<System.IO.Stream, U>`
* For `SimpleExtension<T>`
  * `Extension<T>.SerializeChara`: type `System.Action<System.IO.Stream, T>`
  * `Extension<T>.DeserializeChara`: type `System.Func<System.IO.Stream, T>`

***

## Registering Extended Data Type

Finally extension classes are registered by following public static methods.

* For `ComplexExtension<T,U>`
  * `Extension.Register<T,U>()`
* For `SimpleExtension<T>`
  * `Extension.Register<T>()`

Call them in `BepInEx.Plugin.Load` phase like below.

```C#
    public class Plugin : BasePlugin
    {
        public override void Load()
        {
            Extension.Register<CharaMods, CoordMods>();
        }
    }

```

## Accessing Extended Data

After registering types, extended data can be get/set by following public static methods.

* For `ComplexExtension<T,U>`
  * `Extension.Chara<T,U>(Character.Human)`: returns T
  * `Extension.Coord<T,U>(Character.Human)`: returns U
  * `HumanExtension<T,U>.Chara`: returns T (SamabakeScramble character creation only)
  * `HumanExtension<T,U>.Coord`: returns U (SamabakeScramble character creation only)
  * `ActorExtension<T,U>.Chara(SaveData.Actor)`: returns T (SamabakeScramble simulation scene only)
  * `ActorExtension<T,U>.Coord(SaveData.Actor)`: returns U (SamabakeScramble simulation scene only)

* For `SimpleExtension<T>`
  * `Extension.Chara<T>(Character.Human)`: returns T
  * `Extension.Chara<T>(Character.Human)`: returns T
  * `HumanExtension<T>.Chara`: returns T (SamabakeScramble character creation only)
  * `ActorExtension<T>.Chara(SaveData.Actor)`: returns T (SamabakeScramble simulation scene only)

***

## Partial Interface Implementation Example From SardinTail

```C#
namespace SardinTail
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
            BodyMakeup = (limit & CoordLimit.BodyMakeup) is CoordLimit.None ? BodyMakeup : mods.BodyMakeup,
            FaceMakeup = (limit & CoordLimit.FaceMakeup) is CoordLimit.None ? FaceMakeup : mods.FaceMakeup,
            Accessories = (limit & CoordLimit.Accessory) is CoordLimit.None ? Accessories : mods.Accessories,
            Clothes = (limit & CoordLimit.Clothes) is CoordLimit.None ? Clothes : mods.Clothes,
            Hairs = (limit & CoordLimit.Hair) is CoordLimit.None ? Hairs : mods.Hairs,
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
            Figure = (limit & CharaLimit.Body) is CharaLimit.None ? Figure : mods.Figure,
            Body = (limit & CharaLimit.Body) is CharaLimit.None ? Body : mods.Body,
            Face = (limit & CharaLimit.Face) is CharaLimit.None ? Face : mods.Face,
            Graphic = (limit & CharaLimit.Graphic) is CharaLimit.None ? Graphic : mods.Graphic,
            Coordinates = (limit & CharaLimit.Coorde) is CharaLimit.None ? Coordinates : mods.Coordinates,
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

Notes:

* Extended data location is determined from SardineTail.CharaMods's(`ComplexExtension<CharaMods, CoordMods>`) attribute parameter; So resulting json file is stored in same path of each character card and coordinate card in different data format.
* There is helper method for Dictionary based extemded data to implements `ComplexExtension<T,U>.Merge(int, U)`.

```C#
namespace Fishbone {
    public static class Extension {
        //Coordinates = (Coordinates ?? new()).Merge((ChaFileDefine.CoordinateType)coordinateType, mods) =>
        public Dictionary<K, V> Merge<K, V>(this Dictionary<K, V> mods, K index, V mod);
    }
}
```

***

## Event Models

Plugin can access extended data any time if any of following mets;

* Character.Human is available in Character.Human.list.
* SaveData.Actor is available in Manager.Game.Charas

But framework also provide event model to notify following.

* Extended data is about to save.
* Extended data is about to load.
* Extended data is loaded.
* As soon as possible after extended data has bound to Character.Human.

***

### Extended data is about to save

Events:

* Extension.PrepareSaveChara
  * type: Action
  * Available Game: SamabakeScramble
* Extension.PrepareSaveCoord
  * type: Action
  * Available Game: SamabakeScramble

Description:

* Notified when character card or coordinate card is about to save in Character Creation and Fishbone start to action.

Use case:

* SardineTail converts hard id to soft id and stored to extended data with this notification.

Events:

* Extension.OnSaveChara
  * type: Action&lt;ZipArchive&gt;
  * Available Game: SamabakeScramble, DigitalCraft
* Extension.OnSaveCoord
  * type Action&lt;ZipArchive&gt;
  * Available Game: SamabakeScramble

Description:

* In SamabakeScramble, notified before extended data is serialized and saved to Fishbone zip archive.
* In Digital Craft, notified when character is duplicated and Fishbone start to copy extension.

Use case:

* SardineHead is collects textures in use, and stores separetely from extended data with this notification

Events:

* Extension.PrepareSaveActor
  * type: Action&lt;SaveData.Actor&gt;
  * Available Game: SamabakeScramble

Description:

* Notified before each actor is about to save in world data and Fishbone start to action.

Use case:

* Currently not used.

Events:

* Extension.OnSaveActor
  * type: Action&lt;SaveData.Actor, ZipArchive&gt;
  * Available Game: SamabakeScramble

Description:

* Notified before each actor's extended data is serialized and saved to Fishbone zip archive.

Use case:

* Currently not used.

### Extended data is about to load

Events:

* Extension.OnPreprocessChara
  * types: Action&lt;Character.HumanData, ZipArchive&gt;
  * Available Game: SamabakeScramble, DigitalCraft
* Extension.OnPreprocessCoord
  * types: Action&lt;Character.HumanDataCoordinate, ZipArchive&gt;
  * Available Game: SamabakeScramble, DigitalCraft

Description:

* Notified when Fishbone zip archive is extracted from character/coordinate card and Fishbone start to action.

Use case:

* SardineHead and SardineTail is convert older extended data with this notification

Notes:

* Older extended data conversion must be hooked before extended data type registration; If not, conversion will runs after extension data deserializing.
* There is helper method to generate older extended data conversion hook.

```C#
namespace Fishbone {
    public static class Extension<T,U>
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

* type parameter V is older extended data type
* parameter path is older extended data location
* parameter map is older to newer conversion function

### Extended data is loaded

Events:

* Extension&lt;T,U&gt;.OnPreProcessChara
  * type: Action&lt;Character.HumanData, T&gt;
  * Available Game: SamabakeScramble, DigitalCraft
* Extension&lt;T,U&gt;.OnPreProcessCoord
  * type: Action&lt;Character.HumanDataCoordinate, U&gt;
  * Available Game: SamabakeScramble, DigitalCraft
* Extension&lt;T&gt;.OnPreProcessChara
  * type: Action&lt;Character.HumanData, T&gt;
  * Available Game: SamabakeScramble, DigitalCraft

Description:

* Notified when extended data is deserialized from Fishbone zip archive.

Use case:

* SardineTail is convert soft id in extended data to hard id with this notification.

Notes:

* Extended data is not bound to human or actor in this phase.
* Character and coordinate data may be sanitized before bound to human, use this to prevent that (eg. all unavailable hard ids are sanitized to 0).

### As soon as possible after extended data has bound to Character.Human

Events:

* Extension.OnLoadChara
  * type: Action&lt;Character.Human&gt;
  * Available Game: SamabakeScramble, DigitalCraft
* Extension.OnLoadCoord
  * type: Action&lt;Character.Human&gt;
  * Available Game: SamabakeScramble, DigitalCraft
* Extension.OnLoadCustomChara
  * type: Action&lt;Character.Human&gt;
  * Available Game: SamabakeScramble
* Extension.OnLoadCustomCoord
  * type: Action&lt;Character.Human&gt;
  * Available Game: SamabakeScramble
* Extension.OnLoadActorChara
  * type: Action&lt;SaveData.Actor, Character.Human&gt;
  * Available Game: SamabakeScramble
* Extension.OnLoadActorCoord
  * type: Action&lt;SaveData.Actor, Character.Human&gt;
  * Available Game: SamabakeScramble

Description:

* Notified when extended data is deserialized from Fishbone zip archive.

Use case:

* SardineHead is start applying modifications to human with this notification.

Notes:

* This event is notified **as soon as possible**, thus human components may not be completely loaded in this phase; Notified plugin must control correct mod application timing.
