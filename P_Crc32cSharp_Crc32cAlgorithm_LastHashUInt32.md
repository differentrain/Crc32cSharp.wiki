# Crc32cAlgorithm.LastHashUInt32 Property 
 

Gets the <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a> last value of hash.

**Namespace:**&nbsp;<a href="N_Crc32cSharp">Crc32cSharp</a><br />**Assembly:**&nbsp;Crc32cSharp (in Crc32cSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public uint LastHashUInt32 { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property LastHashUInt32 As UInteger
	Get
```

**C++**<br />
``` C++
public:
property unsigned int LastHashUInt32 {
	unsigned int get ();
}
```

**F#**<br />
``` F#
member LastHashUInt32 : uint32 with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/yd49e732" target="_blank">CryptographicUnexpectedOperationException</a></td><td>Hash computation has not yet completed.</td></tr></table>

## See Also


#### Reference
<a href="T_Crc32cSharp_Crc32cAlgorithm">Crc32cAlgorithm Class</a><br /><a href="N_Crc32cSharp">Crc32cSharp Namespace</a><br />