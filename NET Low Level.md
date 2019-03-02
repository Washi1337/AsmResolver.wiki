
Accessing low level .NET metadata
=================================
The .NET portion of the PE file format is exposed through the `WindowsAssembly.NetDirectory` property, which resembles a `IMAGE_COR20_HEADER`, exposing data directories only present in .NET assemblies. All .NET specific classes reside in the `AsmResolver.Net` namespace and its descendants.

Most users will probably only use the `MetadataHeader`, which exposes the metadata streams. 

This document describes some key features of reading .NET assemblies in low level mode. 


Accessing .NET streams / heaps
------------------------------
Accessing the metadata streams can be done by using the `MetadataHeader` class:

```csharp
var header = assembly.NetDirectory.MetadataHeader;
var streams = header.GetStreams();
```

Getting a specific metadata stream can be done using the `GetStream(string)` method.
```csharp
var tableStream = (TableStream)header.GetStream("#~");
var blobStream = (BlobStream)header.GetStream("#Blob");
```
AsmResolver also provides an overload of the method `GetStream<TStream>`, which takes away the need of specifying the name and a type-cast.
```csharp
var tableStream = header.GetStream<TableStream>();
var blobStream = header.GetStream<BlobStream>();
```
Adding a stream can be done by using the StreamHeaders property:
```csharp
var header = assembly.NetDirectory.MetadataHeader;
var stream = new UserStringStream();
header.StreamHeaders.Add(new MetadataStreamHeader("#US", stream));
```

Accessing .NET metadata tables
------------------------------
AsmResolver exposes APIs for accessing the metadata tables using classes defined in the `AsmResolver.Net.Metadata` namespace. The metadata tables can be aquired using the `TableStream.GetTable(MetadataTokenType)` method.

```csharp
var typesTable = (TypeDefinitionTable) tableStream.GetTable(MetadataTokenType.Type);
var myTypeRow = typesTable[0];
```

AsmResolver also provides the generic overload `GetTable<TTable>()` to reduce the amount of code.
```csharp
var typesTable = tableStream.GetTable<TypeDefinitionTable>();
var myTypeRow = typesTable[0];
```

The `MetadataTable` class implements the `ICollection` interface, which makes adding and removing entries possible:
```csharp
var typesTable = tableStream.GetTable<TypeDefinitionTable>();
var myTypeRow = new MetadataRow<TypeAttributes, uint, uint, uint, uint, uint>
{
    Column1 = ...,
    Column2 = ...,
    Column3 = ...,
    // ...
};
typesTable.Add(myTypeRow);
```

### Metadata rows contaning RVAs

Some metadata tables have columns containing relative virtual addresses (RVAs) to a chunk of data within the assembly. These include tables such as `MethodDefinitionTable` containing rows defining methods, as well as `FieldRvaTable`, containing rows defining initial values for fields or parameters.

In AsmResolver, the RVA column is replaced with a column containing `FileSegment` instances instead representing the contents of the data chunk that is referenced. For example, rows in the `MethodDefinitionTable` will contain the raw method body instead of just the RVA to the method body. If you are  interested in obtaining the RVA, you can use the `FileSegment.FileOffset` property and translate it back to an RVA:

```csharp
WindowsAssembly assembly = // ...
// ...
var table = tableStream.GetTable<MethodDefinitionTable>();
var rawBody = table[0].Column1;
uint rva = assembly.FileOffsetToRva(rawBody.FileOffset);
```

Raw method bodies
------------------

Raw method bodies can be accessed by obtaining the first column of a row in the `MethodDefinitionTable`. 

### Managed method bodies

By default, AsmResolver parses raw CIL method bodies only. These method bodies come in two flavours:
- `CilRawSmallMethodBody`: representing a small method body.
- `CilRawFatMethodBody`: representing a fat method body, potentially containing variables and/or extra sections (used for exception handlers).

### Unmanaged method bodies and custom method body readers / decrypters

Some .NET assemblies define custom formats that deviate from the standard CIL format. These include method bodies written in a native language (such as x86) or are encrypted by an obfuscator and decrypted on run-time. 

To define a custom method body reader, implement the `IRawMethodBodyReader` interface and set the `MethodBodyReader` property of the `MethodDefinitionTable`:

```csharp
class MyCustomMethodBodyReader : IRawMethodBodyReader
{
    public FileSegment ReadMethodBody(
        MetadataRow<FileSegment, MethodImplAttributes, MethodAttributes, uint, uint, uint> row,
        IBinaryStreamReader reader)
    {
        // ....   
    }
}

// ...

var table = tableStream.GetTable<MethodDefinitionTable>();
table.MethodBodyReader = new MyCustomMethodBodyReader();
```

Reading and writing CIL code
-----------------------------
AsmResolver exposes APIs for encoding and decoding CIL instructions, which can be found in the `AsmResolver.Net.Cil` namespace.
### Disassembling
Decoding is done through the `CilDisassembler` class, which accepts a `IBinaryStreamReader` instance.

```csharp
IBinaryStreamReader reader = // ...
IOperandResolver resolver = // ...

var disassembler = new CilDisassembler(reader, resolver);
var instructions = disassembler.Disassemble();
```

The CilDisassembler requires an `IOperandResolver`, which attempts to resolve the raw operands to meaningful objects (such as high-level member references instead of raw tokens). In high-level mode, the `CilMethodBody` is used to resolve operands. If you do not want to resolve operands, pass on a `EmptyOperandResolver`.

### Assembling

Encoding instructions can be done through the `CilAssembler` class, which accepts a `IBinaryStreamWriter` instance.

```csharp
IBinaryStreamWriter writer = // ...
IOperandBuilder builder = // ...

var assembler = new CilAssembler(writer, builder);

var instruction = new CilInstruction(/*...*/);
assembler.Write(instruction);
```

Similar to the disassembler, the assembler requires a way to serialize operands by the means of an `IOperandBuilder` instance. In high level mode, the `DefaultOperandBuilder` is used.