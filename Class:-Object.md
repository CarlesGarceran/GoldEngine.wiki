# GameObject

## **Definition**

Core engine object representing all in-scene entities. A `GameObject` contains basic transform data, layer and tag metadata, and event hooks for hierarchy and property change notifications. It supports instantiation, parenting, reflection, and coroutine handling. This is the primary class used for entity management in the scene graph.

---

## **Properties**

<table>
<tr>
<th> Property </th>
<th> Definition </th>
</tr>

<tr>
<td> bool active </td>
<td> Determines if the GameObject is currently active in the scene. </td>
</tr>

<tr>
<td> System::String^ name </td>
<td> Name identifier of the GameObject. </td>
</tr>

<tr>
<td> Transform^ transform </td>
<td> Associated Transform component for position, rotation, and scale. </td>
</tr>

<tr>
<td> ViewSpace viewSpace </td>
<td> Rendering space information (2D/3D/etc). </td>
</tr>

<tr>
<td> Layer^ layerMask </td>
<td> Layer to which this GameObject belongs. </td>
</tr>

<tr>
<td> System::String^ tag </td>
<td> Tag used for object filtering and logic grouping. </td>
</tr>

<tr>
<td> List&lt;GameObject^&gt;^ childs </td>
<td> List of child GameObjects in the hierarchy. </td>
</tr>

<tr>
<td> Event^ onPropertyChanged </td>
<td> Event triggered when a property is changed. </td>
</tr>

<tr>
<td> Event^ onChildAdded </td>
<td> Event triggered when a child is added. </td>
</tr>

<tr>
<td> Event^ onChildRemoved </td>
<td> Event triggered when a child is removed. </td>
</tr>

<tr>
<td> Event^ onDescendantAdded </td>
<td> Event triggered when a descendant is added. </td>
</tr>

<tr>
<td> ReflectableType^ InstanceType </td>
<td> Runtime reflection metadata for the GameObject. </td>
</tr>

<tr>
<td> GameObject^ Parent </td>
<td> Parent GameObject in the hierarchy. </td>
</tr>

</table>

---

## **Methods**

<table>
<tr>
<th> Method </th>
<th> Definition </th>
</tr>

<tr>
<td> GameObject() </td>
<td> Default constructor. Initializes an empty GameObject. </td>
</tr>

<tr>
<td> GameObject(String^ name, Transform^ transform, ObjectType type, String^ tag, Layer^ layer) </td>
<td> Constructs a GameObject with all primary parameters. </td>
</tr>

<tr>
<td> void Init(...) </td>
<td> Overloaded initialization hooks used by the engine and reflection system. </td>
</tr>

<tr>
<td> void Setup() </td>
<td> Called during object setup phase. Can be overridden. </td>
</tr>

<tr>
<td> void Start(), Update(), PhysicsUpdate(), Draw(), DrawGUI(), DrawGizmo(), DrawImGUI() </td>
<td> Virtual lifecycle methods for different stages of simulation and rendering. </td>
</tr>

<tr>
<td> void OnActive(), OnInactive() </td>
<td> Called when the GameObject becomes active/inactive. </td>
</tr>

<tr>
<td> void OnCollisionEnter(GameObject^ other) </td>
<td> Triggered when a collision occurs. </td>
</tr>

<tr>
<td> void GameUpdate(), GameDraw(), GameDrawGizmos(), GameDrawImGUI() </td>
<td> Internal calls to trigger render and update events. </td>
</tr>

<tr>
<td> bool isProtected() </td>
<td> Returns whether the GameObject is protected from deletion. </td>
</tr>

<tr>
<td> void protectMember(), unprotectMember() </td>
<td> Protects or unprotects the GameObject. </td>
</tr>

<tr>
<td> String^ getTag(), GetTag() </td>
<td> Returns the object's tag. </td>
</tr>

<tr>
<td> void setTag(String^), SetTag(String^) </td>
<td> Sets the object's tag. </td>
</tr>

<tr>
<td> Transform^ getTransform(), GetTransform() </td>
<td> Returns the object's transform. </td>
</tr>

<tr>
<td> void setParent(GameObject^), SetParent(GameObject^) </td>
<td> Sets the object's parent in the hierarchy. </td>
</tr>

<tr>
<td> ObjectType GetObjectType() </td>
<td> Returns the engine-defined object type. </td>
</tr>

<tr>
<td> T ToGenericType&lt;T&gt;(), T ToObjectType&lt;T&gt;() </td>
<td> Converts this object to a generic or object-specific type. </td>
</tr>

<tr>
<td> System::Object^ CastToType(Type^, bool) </td>
<td> Attempts to cast this object to another .NET type. </td>
</tr>

<tr>
<td> void Destroy() </td>
<td> Destroys the current object and its resources. </td>
</tr>

<tr>
<td> System::Object^ ToDerivate() </td>
<td> Converts this object to its runtime derived type. </td>
</tr>

<tr>
<td> Type^ GetRuntimeType() </td>
<td> Returns the actual .NET type of this object at runtime. </td>
</tr>

<tr>
<td> void SetActive(bool) </td>
<td> Sets the GameObject’s active state. </td>
</tr>

<tr>
<td> void SetLayerMask(Layer^) </td>
<td> Assigns a new layer to this GameObject. </td>
</tr>

<tr>
<td> List&lt;GameObject^&gt;^ GetChildren() </td>
<td> Returns all children of this GameObject. </td>
</tr>

<tr>
<td> GameObject^ GetChild(int), GetChild(String^) </td>
<td> Gets a child by index or name. </td>
</tr>

<tr>
<td> GameObject^ InstantiateChild(GameObject^) </td>
<td> Clones and attaches a GameObject as a child. </td>
</tr>

<tr>
<td> void LaunchCoroutine(IEnumerator^), RemoveCoroutine(IEnumerator^), CleanCoroutines() </td>
<td> Manages coroutine execution on the GameObject. </td>
</tr>

<tr>
<td> static void Destroy(GameObject^) </td>
<td> Static version of object destruction. </td>
</tr>

<tr>
<td> static GameObject^ Instantiate(GameObject^) </td>
<td> Clones and instantiates a GameObject. </td>
</tr>

<tr>
<td> static GameObject^ Instantiate(GameObject^, Transform^) </td>
<td> Instantiates a GameObject with a specific parent transform. </td>
</tr>

<tr>
<td> void* getCollisionShape() </td>
<td> Returns the raw pointer to the Bullet collision shape. </td>
</tr>

<tr>
<td> void createCollisionShape() </td>
<td> Creates and initializes the Bullet collision shape. </td>
</tr>

</table>