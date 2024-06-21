# ManagedSignal\<T\> Class

The `ManagedSignal<T>` class manages generic signal handlers for various types of signals.

## Remarks

This class provides methods to bind and call signals of different types (`SimpleSignal`, `LuaSignal`, `LuaSignal_V2`, `SignalWithArgs`, `SignalWithArg`, `Signal`). It is primarily used in conjunction with `SignalManager` for managing signals within an application.

### Constructors

<table>
<tr>
<th> Constructor </th>
<th> Description </th>
</tr>

<tr>
<td> ManagedSignal(SignalManager signalManager) </td>
<td> Initializes a new instance of the `ManagedSignal` class with a provided `SignalManager`. </td>
</tr>
</table>

### Methods

<table>
<tr>
<th> Method </th>
<th> Description </th>
</tr>

<tr>
<td> void Bind(Signal<T> signal) </td>
<td> Binds a signal without arguments to the instance. </td>
</tr>

<tr>
<td> void Bind(SignalWithArg<T> signal) </td>
<td> Binds a signal with a single argument to the instance. </td>
</tr>

<tr>
<td> void Bind(SignalWithArgs<T> signal) </td>
<td> Binds a signal with multiple arguments to the instance. </td>
</tr>

<tr>
<td> void Bind(SimpleSignal signal) </td>
<td> Binds a `SimpleSignal` delegate to the instance. </td>
</tr>

<tr>
<td> void Bind(Engine::Lua::VM::LuaVM vmInstance, System::String funcName) </td>
<td> Binds a Lua function specified by `funcName` to the instance. </td>
</tr>

<tr>
<td> void Bind(Engine::Lua::VM::LuaVM vmInstance, DynValue temp) </td>
<td> Binds a Lua function specified by `temp` (DynValue) to the instance. </td>
</tr>

<tr>
<td> void Call() </td>
<td> Invokes the binded signal without arguments. </td>
</tr>

<tr>
<td> void Call(System::Object arg) </td>
<td> Invokes the binded signal with a single argument. </td>
</tr>

<tr>
<td> void Call(cli::array<System::Object> args) </td>
<td> Invokes the binded signal with multiple arguments. </td>
</tr>

<tr>
<td> void CallUsingInvoker() </td>
<td> Invokes the binded signal using the stored invoker. </td>
</tr>

<tr>
<td> void DisposeSignal() </td>
<td> Disposes of the binded signal and releases associated resources. </td>
</tr>
</table>

---

# SignalManager Class

The `SignalManager` class manages signals and signal handlers within an application.

## Remarks

This class maintains a list of signals and provides methods to create, retrieve, and remove signals of various types.

### Constructors

<table>
<tr>
<th> Constructor </th>
<th> Description </th>
</tr>

<tr>
<td> SignalManager() </td>
<td> Initializes a new instance of the `SignalManager` class (This class is instantiated by the engine, so there's no need for instantiation, just use the singleton). </td>
</tr>
</table>

### Attributes

<table>
<tr>
<th> Attribute </th>
<th> Description </th>
</tr>

<tr>
<td> Instance </td>
<td> Singleton to the `SignalManager` class. </td>
</tr>
</table>

### Methods

<table>
<tr>
<th> Method </th>
<th> Description </th>
</tr>

<tr>
<td> ManagedSignal<T> GetSignalByIndex(int index) </td>
<td> Retrieves the signal at the specified index. </td>
</tr>

<tr>
<td> int GetIndexBySignal<T>(Engine::Signals::ManagedSignal<T> signal) </td>
<td> Retrieves the index of a specified signal. </td>
</tr>

<tr>
<td> bool RemoveSignal(System::Object signal) </td>
<td> Removes a specified signal from the signal list. </td>
</tr>

<tr>
<td> ManagedSignal<T> CreateSignal<T>() </td>
<td> Creates a new signal of type `ManagedSignal<T>` and adds it to the signal list. </td>
</tr>

<tr>
<td> System::Tuple<ManagedSignal<T>, int> CreateIndexedSignal<T>() </td>
<td> Creates a new signal of type `ManagedSignal<T>` and inserts it into the signal list. </td>
</tr>
</table>