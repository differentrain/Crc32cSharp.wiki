# NativeCallableAttribute Class
 

Any method marked with NativeCallableAttribute can be directly called from native code. The function token can be loaded to a local variable using LDFTN and passed as a callback to native method.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">System.Attribute</a><br />&nbsp;&nbsp;&nbsp;&nbsp;System.Runtime.InteropServices.NativeCallableAttribute<br />
**Namespace:**&nbsp;<a href="N_System_Runtime_InteropServices">System.Runtime.InteropServices</a><br />**Assembly:**&nbsp;Crc32cSharp (in Crc32cSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
[AttributeUsageAttribute(AttributeTargets.Method)]
internal sealed class NativeCallableAttribute : Attribute
```

**VB**<br />
``` VB
<AttributeUsageAttribute(AttributeTargets.Method)>
Friend NotInheritable Class NativeCallableAttribute
	Inherits Attribute
```

**C++**<br />
``` C++
[AttributeUsageAttribute(AttributeTargets::Method)]
internal ref class NativeCallableAttribute sealed : public Attribute
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<AttributeUsageAttribute(AttributeTargets.Method)>]
type NativeCallableAttribute =  
    class
        inherit Attribute
    end
```

The NativeCallableAttribute type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_System_Runtime_InteropServices_NativeCallableAttribute__ctor">NativeCallableAttribute</a></td><td>
Initializes a new instance of the NativeCallableAttribute class</td></tr></table>&nbsp;
<a href="#nativecallableattribute-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/sa1bf03e" target="_blank">TypeId</a></td><td>
When implemented in a derived class, gets a unique identifier for this <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr></table>&nbsp;
<a href="#nativecallableattribute-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/09ds241w" target="_blank">Equals</a></td><td>
Returns a value that indicates whether this instance is equal to a specified object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/365e1bxs" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/tbkb5x6t" target="_blank">IsDefaultAttribute</a></td><td>
When overridden in a derived class, indicates whether the value of this instance is the default value for the derived class.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wy7chz44" target="_blank">Match</a></td><td>
When overridden in a derived class, returns a value that indicates whether this instance equals a specified object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#nativecallableattribute-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_System_Runtime_InteropServices_NativeCallableAttribute_CallingConvention">CallingConvention</a></td><td>
Optional. If omitted, compiler will choose one for you.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_System_Runtime_InteropServices_NativeCallableAttribute_EntryPoint">EntryPoint</a></td><td>
Optional. If omitted, then the method is native callable, but no EAT is emitted.</td></tr></table>&nbsp;
<a href="#nativecallableattribute-class">Back to Top</a>

## See Also


#### Reference
<a href="N_System_Runtime_InteropServices">System.Runtime.InteropServices Namespace</a><br />