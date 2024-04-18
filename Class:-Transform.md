# Transform

## **Definition**
Component related to the Object, this component manages positions, rotations, scaling and parenting in local and world space.</br>
Every object on the engine has one associated to it due its used for the object translations and positioning in 2d or 3d environment.

## **Properties**

<table>
<tr>
<th> Property </th>
<th> Definition </th>
</tr>

<tr>
<td> Transform parent </td>
<td> Parent transform component </td>
</tr>

<tr>
<td> Vector3 position </td>
<td> Position of the object in the world space, represented as a Vector3 (x,y,z) </td>
</tr>

<tr>
<td> Vector3 rotation </td>
<td> Rotation of the object in the world space, represented as a Vector3 (x,y,z) (Euler Angles) </td>
</tr>

<tr>
<td> float rotationValue </td>
<td> Weight applied to these rotations. </td>
</tr>

<tr>
<td> Vector3 localPosition </td>
<td> (Not Implemented) Object position represented on the local space </td>
</tr>

<tr>
<td> Vector3 localRotation </td>
<td> (Not Implemented) Object euler represented on the local space </td>
</tr>

<tr>
<td> constant Vector3 forward </td>
<td> returns (0,0,1) </td>
</tr>

<tr>
<td> constant Vector3 top </td>
<td> returns (0,1,0) </td>
</tr>

<tr>
<td> constant Vector3 right </td>
<td> returns (1,0,0) </td>
</tr>


<tr>
<td> constant Vector3 backward </td>
<td> returns (0,0,-1) </td>
</tr>

<tr>
<td> constant Vector3 bottom </td>
<td> returns (0,-1,0) </td>
</tr>

<tr>
<td> constant Vector3 left </td>
<td> returns (-1,0,0) </td>
</tr>

<tr>
<td> private Object gameObject </td>
<td> Reference to the linked Object. </td>
</tr>

</table>

## **Methods**
<table>
<tr>
<th> Method </th>
<th> Definition</th>
</tr>

<tr>
<td> System.Object getGameObject(void); </td>
<td> Returns the linked Object reference (as a generic clr object). </td>
</tr>

<tr>
<td> void SetReference(Object); </td>
<td> Sets the transform object reference to the passed Object. </td>
</tr>

<tr>
<td> void SetParent(Transform); </td>
<td> Changes the parent of the current transform component. </td>
</tr>

<tr>
<td> Transform GetParent(); </td>
<td> Returns the parent of the current transform component. </td>
</tr>

<tr>
<td> T GetObject<T>(); </td>
<td> Returns reference object casted as the generic type T. </td>
</tr>

<tr>
<td> String GetUID(); </td>
<td> Returns the unique identifier of the current transform component. </td>
</tr>


</tr>

</table>
