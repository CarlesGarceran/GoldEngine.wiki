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
<td> Displays an output message using the '[DEBUG]' Tag. </td>
</tr>

<tr>
<td> void LogWarning(string); </td>
<td> Displays an output message using the '[WARNING]' Tag. (Used for messages such as deprecations) </td>
</tr>

<tr>
<td> void LogError(string); </td>
<td> Displays an output message using the '[ERROR]' Tag. (Used by the Lua VirtualMachine when an exception is caught) </td>
</tr>

<tr>
<td> void LogFatal(string); </td>
<td> Displays an output message using the '[FATAL]' Tag. (Using this one will cause the process to terminate.) </td>
</tr>

<tr>
<td> void clearLogs(void); </td>
<td> Removes all the entries from the logging api. (Will throw a warning if ran on production (compiled game). ) </td>
</tr>

<tr>
<td> array<Log> getLogs(void); </td>
<td> Returns all the registered logs using the above methods (Log, LogError, etc.) </td>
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