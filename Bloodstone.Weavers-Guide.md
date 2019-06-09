With this library you can easily serialize auto-properties or fields, require component with component auto-collect from field/property declaration with [`RequireAttribute`](Bloodstone.Weavers#requireattribute).

Demo usage:
[Example on YouTube](https://youtu.be/JJOfsGFYaKI)
[Another example on YouTube](https://youtu.be/hWpfnXjS7FE)

**Featured:**
- [`SerializeAttribute`](Bloodstone.Weavers#serializeattribute) forces serialization of field/auto-property.

- [`RequireAttribute`](Bloodstone.Weavers#requireattribute) auto-collects in Editor mode and adds [RequireComponent](https://docs.unity3d.com/ScriptReference/RequireComponent.html)-like behaviour to field/auto-property's owner type

https://github.com/bloodstoneteam/Bloodstone.Unity/blob/master/img/require_0.gif

Deriving from [`SerializeAttribute`](Bloodstone.Weavers#serializeattribute) makes *attribute* implicit force serialization of field/auto-property with *that attribute*.

