# ReadOnly
This attribute will mark the variable instance or declaration (i.e. all instances) as read only.  This is automatic done for `POINTER TO`, `REFERENCE TO`, and interfaces.

## Instance Example
```
TYPE ST_Test :
STRUCT
	{attribute 'ReadOnly'}
	SomethingToNeverWrite	: STRING;
END_STRUCT
END_TYPE
```

## Declaration Example
```
{attribute 'ReadOnly'}
TYPE ST_Test :
STRUCT
	SomethingToNeverWrite	: STRING;
END_STRUCT
END_TYPE
```

# NotBlockWritable
This attribute will mark the variable or declaration (i.e. all instances) as needing to be written to the PLC member by member.  Once Beckhoff finally fixes the bug of all Function Blocks and Programs being categorized as Struct, this will be automatic for programs and function blocks.  For now, only string arrays `ARRAY [] OF STRING` are automatically flags with this inside the interface.

## Instance Example
```
TYPE ST_Test :
STRUCT
	{attribute 'NotBlockWritable'}
	StringArray	: ARRAY [0..9] OF STRING;
END_STRUCT
END_TYPE
```

## Declaration Example
```
{attribute 'NotBlockWritable'}
FUNCTION_BLOCK FB_Test
VAR
	oldValue : BOOL;
END_VAR
```