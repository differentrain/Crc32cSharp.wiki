# Crc32cAlgorithm.ComputeCrc32cEx Method 
 

Hashes an array of data with CRC32C algorithm.

**Namespace:**&nbsp;<a href="N_Crc32cSharp">Crc32cSharp</a><br />**Assembly:**&nbsp;Crc32cSharp (in Crc32cSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static Crc32cAlgorithm.Crc32cError ComputeCrc32cEx(
	byte* buffer,
	int count,
	uint* hashValue,
	int reversed
)
```

**VB**<br />
``` VB

```

**C++**<br />
``` C++
public:
static Crc32cAlgorithm.Crc32cError ComputeCrc32cEx(
	[InAttribute] unsigned char* buffer, 
	int count, 
	[InAttribute] [OutAttribute] unsigned int* hashValue, 
	int reversed
)
```

**F#**<br />
``` F#

```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>*<br />A pointer to the data array.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of elements in the array.</dd><dt>hashValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a>*<br />A pointer to a <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a> receives the CRC32C hash.</dd><dt>reversed</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Indicates that whether the *hashValue* should be reversed.</dd></dl>

#### Return Value
Type: <a href="T_Crc32cSharp_Crc32cAlgorithm_Crc32cError">Crc32cAlgorithm.Crc32cError</a><br />If this function succeeds, it returns 0. Otherwise, invalid arguments is passed to the function.

## Remarks
This method is an export function(stdCall), can not be invoked by managed code.

## See Also


#### Reference
<a href="T_Crc32cSharp_Crc32cAlgorithm">Crc32cAlgorithm Class</a><br /><a href="N_Crc32cSharp">Crc32cSharp Namespace</a><br />