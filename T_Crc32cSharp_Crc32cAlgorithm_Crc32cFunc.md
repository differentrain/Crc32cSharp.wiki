# Crc32cAlgorithm.Crc32cFunc Delegate
 

\[Missing <summary> documentation for "T:Crc32cSharp.Crc32cAlgorithm.Crc32cFunc"\]

**Namespace:**&nbsp;<a href="N_Crc32cSharp">Crc32cSharp</a><br />**Assembly:**&nbsp;Crc32cSharp (in Crc32cSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
private delegate uint Crc32cFunc(
	byte* buffer,
	int count,
	uint hashValue,
	bool reversed
)
```

**VB**<br />
``` VB

```

**C++**<br />
``` C++
private delegate unsigned int Crc32cFunc(
	unsigned char* buffer, 
	int count, 
	unsigned int hashValue, 
	bool reversed
)
```

**F#**<br />
``` F#

```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>*<br /></dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br /></dd><dt>hashValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br /></dd><dt>reversed</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br /></dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>

## See Also


#### Reference
<a href="N_Crc32cSharp">Crc32cSharp Namespace</a><br />