Accessing high level .NET metadata
==================================

While AsmResolver provides low-level access to .NET metadata, often we are not interested in the raw representations in the form of tables and table entries. Therefore, AsmResolver provides a different view for the metadata, which resembles a more hierarchical view of the loaded .NET assembly.

Switching to high level mode
----------------------------
In order to switch to this mode, it is required to lock the metadata using  `MetadataHeader.LockMetadata()` which returns an instance of the `MetadataImage` class.

```csharp
var image = assembly.NetDirectory.MetadataHeader.LockMetadata();
```

Saving and committing changes 
-----------------------------
After the changes are made, it is time to unlock the metadata again to commit the changes to the metadata streams:

```csharp
var mapping = header.UnlockMetadata();
```

This will also return a mapping that maps all metadata members to their new metadata tokens. This is useful when you want to look up the created rows in the tables again. 

**NOTE:** Keep in mind this does not yet completely rebuild the assembly and write it to the disk. To rebuild the assembly, see [Basics](https://github.com/Washi1337/AsmResolver/wiki/Basics).

Accessing members
-----------------
After switching to high level mode, the declared members can be read and updated using a more familiar hierarchical approach through the returned `MetadataImage`.

```csharp
var assemblyDef = image.Assembly;
foreach (var module in assemblyDef.Modules)
{
    foreach (var type in module.TopLevelTypes)
    {
        // ...
    }
}
```

Most commonly used types:
- `AssemblyDefinition`: An assembly definition which defines modules.
- `ModuleDefinition`: A module which exposes the types defined in the assembly.
- `TypeDefinition`: A type which exposes methods, fields, properties and events.
- `MethodDefinition`: A method with a method signature, with or without parameters, with or without a method body.
- `FieldDefinition`: A field with a field signature.


Signatures
----------
A lot of members refer to signatures found in the blob stream. These signatures include for example method signatures containing parameter and return type information, or variable signatures containing the types of variables defined in a method body.

### Type signatures
Type signatures are perhaps the most commonly used signatures that build up other signatures. They all derive from the `TypeSignature` and come in various flavours such as simple array types or complex generic type instances.

The CLR also defines a few element types. These are types that represent primitive types or other commonly used reference types. AsmResolver exposes pre-defined signatures for easy-use in the `TypeSystem` property.

```csharp
TypeSignature int32Type = image.TypeSystem.Int32;
```

Editing method bodies
---------------------

### Managed method bodies
When in locked metadata mode, AsmResolver fully supports reading and editing managed method bodies using the `CilMethodBody` class. This class exposes various members that will aid in editing the contents of the method. Method bodies can be accessed through the `MethodDefinition.MethodBody` or `MethodDefinition.CilMethodBody` property.

```csharp
var myMethod = new MethodDefinition("MyMethod",
    MethodAttributes.Static, 
    new MethodSignature(image.TypeSystem.Int32));

var cilBody = new CilMethodBody(myMethod);
cilBody.Instructions.AddRange(new[] 
{
    CilInstructions.Create(CilOpCodes.Ldc_I4, 1337),
    CilInstructions.Create(CilOpCodes.Ret)
});
myMethod.CilMethodBody = cilBody;
```

### Unmanaged method bodies
AsmResolver also supports adding native method bodies, using the `X86MethodBody` class:

```csharp
var nativeMethod = new MethodDefinition("MyNativeMethod", 
    MethodAttributes.Static | MethodAttributes.PInvokeImpl, 
    new MethodSignature(image.TypeSystem.Int32));

nativeMethod.ImplAttributes = MethodImplAttributes.Native
                                | MethodImplAttributes.Unmanaged
                                | MethodImplAttributes.PreserveSig;

var nativeBody = new X86MethodBody();
// ...
nativeMethod.MethodBody = nativeBody;
```

**NOTE:** If an existing assembly contains a native method body, AsmResolver does not parse this out of the box. This is because of the inherent nature of x86, where the structure of a native method body is not well-defined. Therefore, if you want to access existing native method bodies, you either have to implement your own `IRawMethodBodyReader` (see [.NET Low Level](https://github.com/Washi1337/AsmResolver/wiki/NET%20Low%20Level)), or use the `X86Disassembler` class yourself.

Be sure to unset the ILOnly flag in the NetDirectory if your intention is to write mixed-mode applications:

```csharp
assembly.NetDirectory.Flags &= ~ImageNetDirectoryFlags.IlOnly;
```

More information on X86 method bodies, see [X86](https://github.com/Washi1337/AsmResolver/wiki/X86).

