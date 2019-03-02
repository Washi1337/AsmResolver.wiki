The absolute basics
===================
This page contains the absolute basics for reading and writing PE files.

Reading an assembly
-------------------
Opening an assembly can be done by specifying a file path:
```csharp
var assembly = WindowsAssembly.FromFile(@"C:\path\to\your\file.exe");
```

... or passing a byte array:

```csharp
var assembly = WindowsAssembly.FromBytes(File.ReadAllBytes(@"C:\path\to\your\file.exe"));
```

... or using an instance of a `IBinaryStreamReader`:

```csharp
var reader = new MemoryStreamReader(File.ReadAllBytes(@"C:\path\to\your\file.exe"));
var assembly = WindowsAssembly.FromReader(reader);
```

Writing an assembly
-------------------

Building an assembly can be done by initializing an instance of a WindowsAssemblyBuilder derived class, and using one of the `WindowsAssembly.Write` overloads:

```csharp
assembly.Write("C:\path\to\your\new\file.exe", builder);
```

```csharp
using (var stream = File.Create(@"C:\path\to\your\new\file.exe"))
{
    assembly.Write(new BinaryStreamWriter(stream), builder);
}
```

### Assembly builders
AsmResolver ships with one standard .NET assembly builder, the CompactNetAssemblyBuilder, which constructs a new assembly which layout is similar to the ones produced by standard compilers. Example:

```csharp
var builder = new CompactNetAssemblyBuilder(assembly);
```

IBinaryStreamReader and IBinaryStreamWriter
-------------------------------------------
AsmResolver fully operates on instances of `IBinaryStreamReader` and `IBinaryStreamWriter` instances. These are similar to normal `BinaryReader` or `BinaryWriter` classes, except they abstract away the actual implementation. This way, files could be read from and written to various kinds of data sources, such as a simple byte array, a physical file or from a running process' memory.

AsmResolver ships with default implementations of `IBinaryStreamReader`:
- `MemoryStreamReader`: This reader reads its data from a `byte[]`.

AsmResolver ships with default implementations of `IBinaryStreamWriter`:
- `BinaryStreamWriter`: This writer writes the data to a `Stream` object.
