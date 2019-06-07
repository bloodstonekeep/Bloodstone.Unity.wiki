# Bloodstone.Editor

## `DisplayNamePropertyDrawer`

Custom property drawer for `Bloodstone.DisplayNameAttribute`
```csharp
public class Bloodstone.Editor.DisplayNamePropertyDrawer
    : SerializePropertyDrawer

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | OnGUI(`Rect` position, `SerializedProperty` property, `GUIContent` label) | Draws GUI content of `UnityEditor.SerializedProperty` | 


## `ReadOnlyPropertyDrawer`

Custom property drawer for `Bloodstone.ReadOnlyAttribute`
```csharp
public class Bloodstone.Editor.ReadOnlyPropertyDrawer
    : SerializePropertyDrawer

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | DrawGUI(`Rect` position, `SerializedProperty` property, `GUIContent` label) | Draws GUI content of `UnityEditor.SerializedProperty` | 


## `RequirePropertyDrawer`

Custom property drawer for `Bloodstone.Editor.RequirePropertyDrawer`
```csharp
public class Bloodstone.Editor.RequirePropertyDrawer
    : SerializePropertyDrawer

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | DrawGUI(`Rect` position, `SerializedProperty` property, `GUIContent` label) | Draws GUI content of `UnityEditor.SerializedProperty` | 
| `Single` | GetPropertyHeight(`SerializedProperty` property, `GUIContent` label) | Returns property's height | 


## `SerializePropertyDrawer`

Custom property drawer for `Bloodstone.SerializeAttribute`
```csharp
public class Bloodstone.Editor.SerializePropertyDrawer
    : PropertyDrawer

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | DrawGUI(`Rect` position, `SerializedProperty` property, `GUIContent` label) | Draws GUI content of `UnityEditor.SerializedProperty` | 
| `Single` | GetPropertyHeight(`SerializedProperty` property, `GUIContent` label) | Returns property's height | 
| `void` | OnGUI(`Rect` position, `SerializedProperty` property, `GUIContent` label) | By default this method will remove backing field's name decorations, then calls draw GUI.  Consider usage of `Bloodstone.Editor.SerializePropertyDrawer.DrawGUI(UnityEngine.Rect,UnityEditor.SerializedProperty,UnityEngine.GUIContent)` instead. | 
| `void` | ProcessBackingFieldNameStripping(`GUIContent` content) | Removes backing field decorations from currently drawed property | 


## `SliderPropertyDrawer`

Custom property drawer for `Bloodstone.SliderAttribute`
```csharp
public class Bloodstone.Editor.SliderPropertyDrawer
    : SerializePropertyDrawer

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | DrawGUI(`Rect` position, `SerializedProperty` property, `GUIContent` label) | Draws GUI content of `UnityEditor.SerializedProperty` | 
| `Single` | GetPropertyHeight(`SerializedProperty` property, `GUIContent` label) | Returns property's height | 


