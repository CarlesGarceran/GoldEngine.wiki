# ObjectManager

## **Definition**

Middle-level engine class responsible for querying and managing objects within the active scene. Provides utility methods to locate objects by name, tag, layer, UID, or type, and allows interaction with data models and parenting hierarchies. Also handles object instantiation, destruction, and attribute patching. Accessible from Lua as a singleton.

---

## **Properties**

<table>
<tr>
<th> Property </th>
<th> Definition </th>
</tr>

<tr>
<td> static ObjectManager^ self </td>
<td> Singleton instance of the ObjectManager. </td>
</tr>

<tr>
<td> Scene^ loadedScene </td>
<td> Reference to the currently loaded scene used by the object manager. </td>
</tr>

<tr>
<td> SceneTarget target </td>
<td> Target scene context for scripting (defaults to `RenderQueue`). </td>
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
<td> static ObjectManager^ singleton() </td>
<td> Returns the singleton instance of ObjectManager. </td>
</tr>

<tr>
<td> ObjectManager(Scene^ loadedScene) </td>
<td> Constructor that sets the loaded scene reference. </td>
</tr>

<tr>
<td> Scene^ GetLoadedScene() </td>
<td> Returns the current loaded scene. </td>
</tr>

<tr>
<td> GameObject^ GetDatamodel(String^ name) </td>
<td> Retrieves a data model object by name. </td>
</tr>

<tr>
<td> GameObject^ GetDatamodel(String^ name, bool createDataModel) </td>
<td> Retrieves or creates a data model object by name. </td>
</tr>

<tr>
<td> List&lt;GameObject^&gt;^ GetObjectsFromDatamodel(String^ name) </td>
<td> Returns all GameObjects under the specified data model. </td>
</tr>

<tr>
<td> List&lt;GameObject^&gt;^ GetObjectsByLayer(Layer^ layer) </td>
<td> Returns all GameObjects belonging to the specified layer. </td>
</tr>

<tr>
<td> List&lt;GameObject^&gt;^ GetObjectsByTag(String^ tag) </td>
<td> Returns all GameObjects with the given tag. </td>
</tr>

<tr>
<td> List&lt;GameObject^&gt;^ GetObjectsByName(String^ name) </td>
<td> Returns all GameObjects matching the specified name. </td>
</tr>

<tr>
<td> List&lt;GameObject^&gt;^ GetObjects() </td>
<td> Returns all GameObjects in the render queue. </td>
</tr>

<tr>
<td> List&lt;GameObject^&gt;^ GetObjectsOfType(ObjectType type) </td>
<td> Returns all GameObjects matching the specified internal object type. </td>
</tr>

<tr>
<td> List&lt;T&gt;^ GetObjectsOfType&lt;T&gt;() </td>
<td> Returns all GameObjects that match or inherit from type `T`. </td>
</tr>

<tr>
<td> GameObject^ GetFirstObjectByTag(String^ tag) </td>
<td> Returns the first GameObject matching the given tag. </td>
</tr>

<tr>
<td> GameObject^ GetFirstObjectByName(String^ name) </td>
<td> Returns the first GameObject matching the given name. </td>
</tr>

<tr>
<td> GameObject^ GetFirstObjectOfType(String^ assemblyType) </td>
<td> Returns the first script-based GameObject matching the given assembly type. </td>
</tr>

<tr>
<td> T GetFirstObjectOfType&lt;T&gt;() </td>
<td> Returns the first GameObject that is or inherits from type `T`. </td>
</tr>

<tr>
<td> GameObject^ GetFirstObjectOfType(System::Type^ type) </td>
<td> Returns the first GameObject that matches the given .NET type. </td>
</tr>

<tr>
<td> GameObject^ GetFirstObjectOfType(ObjectType type) </td>
<td> Returns the first GameObject of the specified internal type. </td>
</tr>

<tr>
<td> List&lt;GameObject^&gt;^ GetChildrenOf(GameObject^ parent) </td>
<td> Returns a list of all child GameObjects under the specified parent. </td>
</tr>

<tr>
<td> GameObject^ GetObjectByUid(String^ uid) </td>
<td> Returns the GameObject with the specified UID. </td>
</tr>

<tr>
<td> GameObject^ GetObjectFromTransform(Transform^ transform) </td>
<td> Retrieves a GameObject using its associated transform UID. </td>
</tr>

<tr>
<td> Camera^ GetMainCamera() </td>
<td> Returns the main camera in the scene. </td>
</tr>

<tr>
<td> Camera^ GetMainCamera(bool ignoreEditorCameras) </td>
<td> Returns the main camera, optionally excluding editor-only cameras. </td>
</tr>

<tr>
<td> void Instantiate(GameObject^ newObject) </td>
<td> Instantiates a new GameObject in the scene. </td>
</tr>

<tr>
<td> void Destroy(GameObject^ object) </td>
<td> Destroys the specified GameObject. </td>
</tr>

<tr>
<td> task&lt;bool&gt; WaitForDatamodel(String^ name) </td>
<td> Blocks until the specified data model is found. </td>
</tr>

<tr>
<td> Task&lt;bool&gt;^ WaitForDatamodelAsync(String^ name) </td>
<td> Asynchronously waits for the specified data model to become available. </td>
</tr>

<tr>
<td> void PatchAttributeObject(Attribute^ attribute) </td>
<td> Re-patches a GameObject attribute by UID if necessary, ensuring data validity in Lua and serialization contexts. </td>
</tr>

\#ifndef PRODUCTION\_BUILD

<tr>
<td> GameObject^ GetSelectedObject() </td>
<td> Returns the currently selected object in the editor. (Editor-only)</td>
</tr>

\#endif

</table>