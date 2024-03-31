# Logging

## **Definition**
Abstract class used for printing out messages.

## **Methods**
<table>
<tr>
<th> Method </th>
<th> Definition</th>
</tr>
<tr>
<td> void Log(string); </td>
<td> Displays an output message using the '[INFO]' Tag. </td>
</tr>

<tr>
<td> void LogDebug(string); </td>
<td> Displays an output message using the '[Debug]' Tag. </td>
</tr>

<tr>
<td> void LogWarning(string); </td>
<td> Displays an output message using the '[Warning]' Tag. (Used for messages such as deprecations) </td>
</tr>

<tr>
<td> void LogError(string); </td>
<td> Displays an output message using the '[Error]' Tag. (Used by the Lua VirtualMachine when an exception is caught) </td>
</tr>

<tr>
<td> void LogFatal(string); </td>
<td> Displays an output message using the '[Fatal]' Tag. (Using this one will cause the process to terminate.) </td>
</tr>

</table>



## Examples

### Lua
```lua
function Start()
   Logging.Log("Hello world");
end
```
### C++/CLI
```cpp
ref class NewBehaviour : public Engine::EngineObjects::Script
{
public:
	NewBehaviour(System::String^ name, Engine::Internal::Components::Transform^ transform) : Script(name, transform)
	{

	}

	void Start() override
	{
		Logging::Log("Hello world");
	}
};
```