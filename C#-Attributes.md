# ReadOnly
This attribute will mark the variable instance or declaration (i.e. all instances) as read only.

## Instance Example
```C#
[BlockWriteNotAllowed] // Only needed if there is a ReadOnly member
public struct Foo
{
	[ReadOnly]
	public UInt64 functionPointer; // This will be skipped on a write of Foo to the PLC
}
```

## Declaration Example
```C#
[ReadOnly]
public struct Foo
{
	public uint someNumber;
}
```

# NotBlockWritable
This attribute will mark the variable or declaration (i.e. all instances) as needing to be written to the PLC member by member.

## Instance Example
```C#
public struct Foo
{
	[BlockWriteNotAllowed]
	public string[] arrayOfStrings;
}
```

## Declaration Example
```C#
[BlockWriteNotAllowed]
public struct Foo
{
	[ReadOnly]
	public UInt64 functionPointer;  // Interface will skip this when writing the variable to the PLC
	public string[] arrayOfStrings; // Interface will automatically handling writing this variable to the PLC element by element
	public ushort someNumber;       // Interface will directly write this to the PLC
}
```
