# Crc32cAlgorithm Class
 

Represents the class which provides a implementation of the CRC32c algorithm.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/k50cye1b" target="_blank">System.Security.Cryptography.HashAlgorithm</a><br />&nbsp;&nbsp;Crc32cSharp.Crc32cAlgorithm<br />
**Namespace:**&nbsp;<a href="N_Crc32cSharp">Crc32cSharp</a><br />**Assembly:**&nbsp;Crc32cSharp (in Crc32cSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public sealed class Crc32cAlgorithm : HashAlgorithm
```

**VB**<br />
``` VB
Public NotInheritable Class Crc32cAlgorithm
	Inherits HashAlgorithm
```

**C++**<br />
``` C++
public ref class Crc32cAlgorithm sealed : public HashAlgorithm
```

**F#**<br />
``` F#
[<SealedAttribute>]
type Crc32cAlgorithm =  
    class
        inherit HashAlgorithm
    end
```

The Crc32cAlgorithm type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_Crc32cSharp_Crc32cAlgorithm__cctor">Crc32cAlgorithm</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Crc32cSharp_Crc32cAlgorithm__ctor">Crc32cAlgorithm</a></td><td>
Initializes a new instance of the Crc32cAlgorithm class.</td></tr></table>&nbsp;
<a href="#crc32calgorithm-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Crc32cSharp_Crc32cAlgorithm_LastHashUInt32">LastHashUInt32</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a> last value of hash.</td></tr></table>&nbsp;
<a href="#crc32calgorithm-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Crc32cSharp_Crc32cAlgorithm_ComputeCrc32c">ComputeCrc32c</a></td><td>
Hashes an array of data with CRC32C algorithm.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Crc32cSharp_Crc32cAlgorithm_ComputeCrc32cEx">ComputeCrc32cEx</a></td><td>
Hashes an array of data with CRC32C algorithm.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Crc32cSharp_Crc32cAlgorithm_Initialize">Initialize</a></td><td>
Initializes this instance for new hash computing.</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_Crc32cSharp_Crc32cAlgorithm_Main">Main</a></td><td /></tr></table>&nbsp;
<a href="#crc32calgorithm-class">Back to Top</a>

## Thread Safety
Any public `static` (`Shared` in Visual Basic)  members of this type are thread safe. Any instance members are not guaranteed to be thread safe.

## See Also


#### Reference
<a href="N_Crc32cSharp">Crc32cSharp Namespace</a><br />