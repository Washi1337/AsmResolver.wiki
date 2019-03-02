.NET Support Overview
=====================

AsmResolver has full support for reading and editing .NET assemblies.


Low level (unlocked) vs High level (locked) mode
------------------------------------------------

In order to fully facilitate support for the .NET file format support, AsmResolver introduces two modes in which a programmer can operate in:

-   [**Low level (unlocked) mode:**](https://github.com/Washi1337/AsmResolver/wiki/NET-Low-Level) By default, AsmResolver opens assemblies in this mode. Key features include:
    - Full access (read and write) to all raw metadata structures. These include:
        - Raw metadata streams
        - Raw metadata tables, rows and columns
    - No restriction on what is being edited.
    - No verification on any of the put in values.
    - Streams are serialized "as-is" upon saving.

-   [**High level (locked) mode:**](https://github.com/Washi1337/AsmResolver/wiki/NET-High-Level) This mode is probably the most commonly used mode for inspecting .NET files and is probably the most easy to use. Key features include:
    - High level representation is exposed to the programmer, with an API similar to other APIs such as `System.Reflection`. 
        - The root is a `MetadataImage` exposing an `AssemblyDefinition`.
        - `AssemblyDefinition`s define `ModuleDefinition`s.
        - `ModuleDefinition`s define `TypeDefinition`s.
        - `TypeDefinition`s define members such as methods and fields, etc.
    - Raw metadata structures are read-only.
    - Verification is done on the values put in.
    - Metadata streams are reconstructed from the ground up upon saving.

AsmResolver is set up in such a way it is possible to switch between the two modes at any time. This includes switching before the assembly is completely rebuild and written to the disk or memory. This has various use-cases:
- Edit in high-level mode, and make final adjustments in low-level mode before saving (useful for writing obfuscators that rely on e.g. metadata tokens).
- Edit in low-level mode and reinterpret the metadata by switching back to high-level mode to observe the effects of changing the low level structures.

**Keep in mind that switching too many times might cause performance issues in your application.**
