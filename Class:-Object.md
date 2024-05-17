# Object

## **Definition**
Gold Engine generic scene object definition.
The skeleton for making any kind of complex custom behaviour such as Daemons, model renderers, etc.

## **Properties**

<table>
<tr>
<th> Property </th>
<th> Definition </th>
</tr>

<tr>
<td> String name </td>
<td> Object name on the scene </td>
</tr>

<tr>
<td> readonly ObjectType type </td>
<td> Type of object (cannot be updated) </td>
</tr>

<tr>
<td> <a href="https://github.com/ByCGS1999/GoldEngine/wiki/Class:-Transform">Transform</a> transform </td>
<td> Transform component property </td>
</tr>

<tr>
<td> ViewSpace viewspace </td>
<td> In which pipeline will the object will be rendered (2D or 3D) Pipeline. </td>
</tr>

<tr>
<td> Layer layerMask </td>
<td> In which layer is the object located </td>
</tr>

<tr>
<td> String tag </td>
<td> Tag associated to the object </td>
</tr>

</table>


## **Methods**
<table>
<tr>
<th> Method </th>
<th> Definition</th>
</tr>
<tr>
<td> virtual void Start(); </td>
<td> Virtual method (undefined) that gets called when the object is instantiated </td>
</tr>

<tr>
<td> virtual void PhysicsUpdate(); </td>
<td> Virtual method (undefined) that gets called when the physics engine ticks. </td>
</tr>

<tr>
<td> virtual void Update(); </td>
<td> Virtual method (undefined) that gets called every frame (before Draw). </td>
</tr>

<tr>
<td> virtual void Draw(); </td>
<td> Virtual method (undefined) that gets called every frame (after Update). </td>
</tr>

<tr>
<td> virtual void DrawImGUI(); </td>
<td> Virtual method (undefined) that gets called in the ImGUI pass (last rendered feature). </td>
</tr>

<tr>
<td> virtual void DrawGizmo(); </td>
<td> Virtual method (undefined) that gets called every frame (only visible on editor). </td>
</tr>

<tr>
<td> virtual void Destroy(); </td>
<td> Virtual method (has base definition) that gets called when the object is destroyed. </td>
</tr>

<tr>
<td> T ToObjectType<T>(); </td>
<td> Casts the current Object to a specified Object Type. Useful for casting to object inherits. </td>
</tr>

<tr>
<td> String GetTag(); </td>
<td> Gets the tag associated to the current object. </td>
</tr>

<tr>
<td> void SetTag(String); </td>
<td> Sets the tag associated to the current object to the input value. </td>
</tr>

<tr>
<td> Transform GetTransform(); </td>
<td> Gets the transform component associated to the object. </td>
</tr>

<tr>
<td> void SetParent(Object); </td>
<td> Changes the parent of the current object to another. </td>
</tr>

</tr>

</table>

## Accessibility

Depending on the language chosen we'll take different approaches for accessing the properties and methods of this class.
For instance:

On Lua the self object instanced can be accessed using the keyword 'script'.<br>
On the other hand C++ and C# can access directly to the components due its OOP Nature.

## Examples

### Lua
```lua
function Start()
   Logging.Log(script.name);
end
```
### C++/CLI
```cpp
ref class NewBehaviour : public Engine::Internal::Components::Object
{
public:
	NewBehaviour(System::String^ name, Engine::Internal::Components::Transform^ transform) : Object(name, transform, ObjectType::Script, "MyTag")
	{

	}

	void Start() override
	{
		Logging::Log(this->name);
	}
};
```