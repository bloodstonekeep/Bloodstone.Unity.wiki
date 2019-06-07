# Bloodstone

## `DisplayNameAttribute`

Changes display name of field or auto-property
```csharp
public class Bloodstone.DisplayNameAttribute
    : SerializeAttribute, _Attribute

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DisplayName | New display name | 


## `ReadOnlyAttribute`

Makes field or property to appear disabled in inspector
```csharp
public class Bloodstone.ReadOnlyAttribute
    : SerializeAttribute, _Attribute

```

## `RequireAttribute`

Injects required component from this type's GameObject.  Required component will be created on this type's GameObject if needed.
```csharp
public class Bloodstone.RequireAttribute
    : ReadOnlyAttribute, _Attribute

```

## `SerializeAttribute`

Forces serialization of field or auto property (backing field)
```csharp
public class Bloodstone.SerializeAttribute
    : PropertyAttribute, _Attribute

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | OverrideDrawer | Should default type's drawer be overridden? | 


## `SerializedAsAttribute`

Forces field or auto-property to be deserialized with `Bloodstone.SerializedAsAttribute.OldName`  Similar to `UnityEngine.Serialization.FormerlySerializedAsAttribute`
```csharp
public class Bloodstone.SerializedAsAttribute
    : PropertyAttribute, _Attribute

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | OldName | Old name of field or auto property | 
| `Boolean` | OverrideDrawer | Should default type's drawer be overridden? | 


## `SliderAttribute`

Slider attribute similar to `UnityEngine.RangeAttribute`.  Draws slider from minimum to maximum in Unity inspector
```csharp
public class Bloodstone.SliderAttribute
    : SerializeAttribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Single` | Maximum | Maximum value of slider | 
| `Single` | Minimum | Minimum value of slider | 


